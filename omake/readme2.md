# Nginx Access Log → Iceberg 取り込み手順

## 概要

既存の `hive_prod.logs.syslog_iceberg` に格納された nginx コンテナの JSON ログを解析し、

```text
hive_prod.logs.syslog_iceberg
    ↓
hive_prod.logs.nginx_access_curated
```

へ日次バッチで取り込む。

---

## Iceberg テーブル作成

```bash
sudo -u spark /usr/local/bin/spark-sql-iceberg <<'EOF'
CREATE TABLE hive_prod.logs.nginx_access_curated (
  event_time timestamp,
  host string,
  container_name string,
  client_ip string,
  method string,
  uri string,
  status int,
  body_bytes_sent bigint,
  request_time double,
  upstream_addr string,
  user_agent string,
  raw_msg string,
  dt date,
  hr int
)
USING iceberg
LOCATION 'hdfs://cluster1/warehouse/iceberg/logs/nginx_access_curated'
PARTITIONED BY (dt)
TBLPROPERTIES (
  'format-version'='2',
  'write.distribution-mode'='hash'
);
EOF
```

---

## Nginx JSONログ例

```json
{
  "time":"2026-06-20T23:23:09+00:00",
  "remote_addr":"192.168.11.128",
  "method":"GET",
  "uri":"/api/php/articles?page=1&size=1",
  "status":200,
  "body_bytes_sent":10550,
  "request_time":0.010,
  "upstream_addr":"172.25.0.5:5000",
  "user_agent":"Mozilla/5.0"
}
```

---

## 取り込みシェル

ファイル:

```text
/opt/iceberg/bin/load_nginx_access_to_iceberg.sh
```

```bash
sudo tee /opt/iceberg/bin/load_nginx_access_to_iceberg.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

DT="${1:-$(date -d 'yesterday' +%F)}"
PROGRAM_LIKE="${2:-%qiita-search-frontend%}"
SPARK_SQL="${SPARK_SQL:-sudo -u spark /usr/local/bin/spark-sql-iceberg}"

SRC_TABLE="${SRC_TABLE:-hive_prod.logs.syslog_iceberg}"
DST_TABLE="${DST_TABLE:-hive_prod.logs.nginx_access_curated}"

log() {
  echo "[INFO] $(date '+%F %T') $*"
}

err() {
  echo "[ERROR] $(date '+%F %T') $*" >&2
}

extract_last_integer() {
  awk '
    {
      gsub(/^[[:space:]]+|[[:space:]]+$/, "", $0)
      if ($0 ~ /^[0-9]+$/) {
        val=$0
      }
    }
    END {
      if (val == "") {
        exit 1
      }
      print val
    }
  '
}

run_spark_count() {
  local sql="$1"
  local out
  local rc

  set +e
  out=$(${SPARK_SQL} 2>&1 <<SQL
${sql}
SQL
)
  rc=$?
  set -e

  if [ "${rc}" -ne 0 ]; then
    printf '%s\n' "${out}" >&2
    err "spark-sql failed"
    return 1
  fi

  printf '%s\n' "${out}" | extract_last_integer
}

log "nginx access reload start"
log "source_dt=${DT}"
log "program_like=${PROGRAM_LIKE}"
log "src_table=${SRC_TABLE}"
log "dst_table=${DST_TABLE}"

${SPARK_SQL} <<SQL
REFRESH TABLE ${SRC_TABLE};

CREATE TABLE IF NOT EXISTS ${DST_TABLE} (
  event_time timestamp,
  host string,
  container_name string,
  remote_addr string,
  method string,
  uri string,
  status int,
  body_bytes_sent bigint,
  request_time double,
  upstream_addr string,
  user_agent string,
  raw_msg string,
  dt date,
  hr int
)
USING iceberg
PARTITIONED BY (dt);

DELETE FROM ${DST_TABLE}
WHERE dt = DATE '${DT}'
  AND container_name LIKE '${PROGRAM_LIKE}';

INSERT INTO ${DST_TABLE}
WITH parsed AS (
  SELECT
    host,
    program AS container_name,
    msg AS raw_msg,

    get_json_object(trim(msg), '$.time') AS json_time,
    get_json_object(trim(msg), '$.remote_addr') AS remote_addr,
    get_json_object(trim(msg), '$.method') AS method,
    get_json_object(trim(msg), '$.uri') AS uri,
    get_json_object(trim(msg), '$.status') AS status,
    get_json_object(trim(msg), '$.body_bytes_sent') AS body_bytes_sent,
    get_json_object(trim(msg), '$.request_time') AS request_time,
    get_json_object(trim(msg), '$.upstream_addr') AS upstream_addr,
    get_json_object(trim(msg), '$.user_agent') AS user_agent
  FROM ${SRC_TABLE}
  WHERE dt = DATE '${DT}'
    AND program LIKE '${PROGRAM_LIKE}'
    AND get_json_object(trim(msg), '$.time') IS NOT NULL
),
converted AS (
  SELECT
    *,
    to_timestamp(json_time) AS event_time_fixed
  FROM parsed
),
src AS (
  SELECT *
  FROM converted
  WHERE event_time_fixed IS NOT NULL

    -- syslog側の日付とアクセスログ内timeの日付が同じものだけ採用
    AND CAST(event_time_fixed AS DATE) = DATE '${DT}'
)
SELECT
  event_time_fixed AS event_time,
  host,
  container_name,
  remote_addr,
  method,
  uri,
  CAST(status AS INT) AS status,
  CAST(body_bytes_sent AS BIGINT) AS body_bytes_sent,
  CAST(request_time AS DOUBLE) AS request_time,
  upstream_addr,
  user_agent,
  raw_msg,
  CAST(event_time_fixed AS DATE) AS dt,
  HOUR(event_time_fixed) AS hr
FROM src;
SQL

log "nginx access reload done dt=${DT}"
log "start count check dt=${DT}"

SRC_COUNT="$(run_spark_count "
WITH parsed AS (
  SELECT
    to_timestamp(
      get_json_object(trim(msg), '\$.time')
    ) AS event_time_fixed
  FROM ${SRC_TABLE}
  WHERE dt = DATE '${DT}'
    AND program LIKE '${PROGRAM_LIKE}'
    AND get_json_object(trim(msg), '\$.time') IS NOT NULL
)
SELECT COUNT(*)
FROM parsed
WHERE event_time_fixed IS NOT NULL
  AND CAST(event_time_fixed AS DATE) = DATE '${DT}';
")"

DST_COUNT="$(run_spark_count "
SELECT COUNT(*)
FROM ${DST_TABLE}
WHERE dt = DATE '${DT}'
  AND container_name LIKE '${PROGRAM_LIKE}';
")"

EXCLUDED_CROSS_DAY_COUNT="$(run_spark_count "
WITH parsed AS (
  SELECT
    to_timestamp(
      get_json_object(trim(msg), '\$.time')
    ) AS event_time_fixed
  FROM ${SRC_TABLE}
  WHERE dt = DATE '${DT}'
    AND program LIKE '${PROGRAM_LIKE}'
    AND get_json_object(trim(msg), '\$.time') IS NOT NULL
)
SELECT COUNT(*)
FROM parsed
WHERE event_time_fixed IS NOT NULL
  AND CAST(event_time_fixed AS DATE) <> DATE '${DT}';
")"

EXCLUDED_INVALID_TIME_COUNT="$(run_spark_count "
WITH parsed AS (
  SELECT
    to_timestamp(
      get_json_object(trim(msg), '\$.time')
    ) AS event_time_fixed
  FROM ${SRC_TABLE}
  WHERE dt = DATE '${DT}'
    AND program LIKE '${PROGRAM_LIKE}'
    AND get_json_object(trim(msg), '\$.time') IS NOT NULL
)
SELECT COUNT(*)
FROM parsed
WHERE event_time_fixed IS NULL;
")"

DIFF=$((DST_COUNT - SRC_COUNT))

log "src_count=${SRC_COUNT}"
log "dst_count=${DST_COUNT}"
log "diff=${DIFF}"
log "excluded_cross_day_count=${EXCLUDED_CROSS_DAY_COUNT}"
log "excluded_invalid_time_count=${EXCLUDED_INVALID_TIME_COUNT}"

if [ "${SRC_COUNT}" != "${DST_COUNT}" ]; then
  err "nginx access count mismatch dt=${DT} src=${SRC_COUNT} dst=${DST_COUNT}"
  exit 1
fi

log "OK nginx access count matched dt=${DT}"
log "nginx access reload finished dt=${DT}"
EOF

sudo chmod 755 /opt/iceberg/bin/load_nginx_access_to_iceberg.sh
```

---

## 実行例

```bash
TARGET_DATE="2026-06-20"

/opt/iceberg/bin/load_nginx_access_to_iceberg.sh "${TARGET_DATE}" qiita-search-frontend
/opt/iceberg/bin/load_nginx_access_to_iceberg.sh "${TARGET_DATE}" elastic-search-frontend
/opt/iceberg/bin/load_nginx_access_to_iceberg.sh "${TARGET_DATE}" trino-search-frontend
/opt/iceberg/bin/load_nginx_access_to_iceberg.sh "${TARGET_DATE}" access-elastic-frontend
/opt/iceberg/bin/load_nginx_access_to_iceberg.sh "${TARGET_DATE}" tubu-frontend
/opt/iceberg/bin/load_nginx_access_to_iceberg.sh "${TARGET_DATE}" tubustg-frontend
```

---

## Zeppelin / Trino 件数確認

```sql
SELECT 'syslog_nginx' AS src, count(*) AS cnt
FROM iceberg.logs.syslog_iceberg
WHERE dt = current_date - INTERVAL '1' day
  AND program LIKE '%qiita-search-frontend%'
  AND try(json_parse(msg)) IS NOT NULL

UNION ALL

SELECT 'nginx_access' AS src, count(*) AS cnt
FROM iceberg.logs.nginx_access_curated
WHERE dt = current_date - INTERVAL '1' day
  AND container_name LIKE '%qiita-search-frontend%';
```

---

## Grafana SQL例

```bash
SELECT
  CAST(date_trunc('day', at_timezone(event_time, 'Asia/Tokyo')) AS timestamp) AS time,
  COUNT(*) AS value
FROM iceberg.logs.nginx_access_curated
WHERE dt BETWEEN CAST(from_iso8601_timestamp('${__from:date:iso}') AS date)
             AND CAST(from_iso8601_timestamp('${__to:date:iso}') AS date)
    AND event_time BETWEEN from_iso8601_timestamp('${__from:date:iso}')
               AND from_iso8601_timestamp('${__to:date:iso}')
GROUP BY 1
ORDER BY 1
```

```bash
SELECT
  CAST(date_trunc('day', at_timezone(event_time, 'Asia/Tokyo')) AS timestamp) AS time,
  concat('site:', container_name) AS metric,
  COUNT(*) AS value
FROM iceberg.logs.nginx_access_curated
WHERE dt BETWEEN CAST(from_iso8601_timestamp('${__from:date:iso}') AS date)
             AND CAST(from_iso8601_timestamp('${__to:date:iso}') AS date)
    AND event_time BETWEEN from_iso8601_timestamp('${__from:date:iso}')
               AND from_iso8601_timestamp('${__to:date:iso}')
GROUP BY 1, 2
ORDER BY 1, 2
```

```bash
SELECT
  CAST(date_trunc('day', at_timezone(event_time, 'Asia/Tokyo')) AS timestamp) AS time,
  concat('client:', client_ip) AS metric,
  COUNT(*) AS value
FROM iceberg.logs.nginx_access_curated
WHERE dt BETWEEN CAST(from_iso8601_timestamp('${__from:date:iso}') AS date)
             AND CAST(from_iso8601_timestamp('${__to:date:iso}') AS date)
    AND event_time BETWEEN from_iso8601_timestamp('${__from:date:iso}')
               AND from_iso8601_timestamp('${__to:date:iso}')
GROUP BY 1, 2
ORDER BY 1, 2
```

---

## データ確認

```sql
SELECT *
FROM iceberg.logs.nginx_access_curated
WHERE dt = current_date - INTERVAL '1' day
ORDER BY event_time DESC
LIMIT 20;
```

---

## cron例

```cron
30 1 * * * /opt/iceberg/bin/load_nginx_access_to_iceberg.sh $(date -d 'yesterday' +\%F) qiita-search-frontend
35 1 * * * /opt/iceberg/bin/load_nginx_access_to_iceberg.sh $(date -d 'yesterday' +\%F) elastic-search-frontend
40 1 * * * /opt/iceberg/bin/load_nginx_access_to_iceberg.sh $(date -d 'yesterday' +\%F) trino-search-frontend
```

---

## メンテナンスシェル更新

```bash
tee /opt/iceberg/bin/compact_iceberg.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

SPARK_SQL="${SPARK_SQL:-sudo -u spark /usr/local/bin/spark-sql-iceberg}"
CATALOG="${CATALOG:-hive_prod}"
DB="${DB:-logs}"
LOG_DIR="${LOG_DIR:-/tmp}"
LOG_FILE="${LOG_DIR}/compact_iceberg.log"

TABLES=(
  "syslog_iceberg"
  "authlog_iceberg"
  "authlog_events"
  "syslog_events"
  "syslog_host_1m"
  "authlog_host_1m"
  "nginx_access_curated"
)

mkdir -p "${LOG_DIR}"

log() {
  local msg="[INFO] $(date '+%F %T') $*"
  echo "${msg}"
  echo "${msg}" >> "${LOG_FILE}" 2>/dev/null || true
}

err() {
  local msg="[ERROR] $(date '+%F %T') $*"
  echo "${msg}" >&2
  echo "${msg}" >> "${LOG_FILE}" 2>/dev/null || true
}

run_sql() {
  local sql="$1"
  bash -lc "${SPARK_SQL} <<SQL
${sql}
SQL
"
}

log "START compact iceberg tables"

for tbl in "${TABLES[@]}"; do
  log "rewrite_data_files start: ${CATALOG}.${DB}.${tbl}"
  if run_sql "
CALL ${CATALOG}.system.rewrite_data_files(
  table => '${DB}.${tbl}'
);
" >> "${LOG_FILE}" 2>&1; then
    log "rewrite_data_files done : ${CATALOG}.${DB}.${tbl}"
  else
    err "rewrite_data_files failed: ${CATALOG}.${DB}.${tbl}"
  fi
done

log "END compact iceberg tables"
EOF

chmod 755 /opt/iceberg/bin/compact_iceberg.sh
```

```bash
tee /opt/iceberg/bin/expire_iceberg.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

DT="${1:-$(date -d '14 days ago' '+%F')}"
SNAP="${SNAP:-$(date -d '1 days ago' '+%F 00:00:00')}"

SPARK_SQL="${SPARK_SQL:-sudo -u spark /usr/local/bin/spark-sql-iceberg}"
CATALOG="${CATALOG:-hive_prod}"
DB="${DB:-logs}"

TABLES=(
  "syslog_iceberg"
  "authlog_iceberg"
  "nginx_access_curated"
)

run_sql() {
  local sql="$1"

  bash -lc "${SPARK_SQL} <<SQL
${sql}
SQL
"
}

echo "[INFO] daily cleanup start dt=${DT} snap=${SNAP}"

for tbl in "${TABLES[@]}"; do
  echo "[INFO] DELETE ${CATALOG}.${DB}.${tbl}"

  run_sql "
DELETE FROM ${CATALOG}.${DB}.${tbl}
WHERE dt < DATE '${DT}';
"

  echo "[INFO] expire_snapshots ${CATALOG}.${DB}.${tbl}"

  run_sql "
CALL ${CATALOG}.system.expire_snapshots(
  table => '${DB}.${tbl}',
  older_than => TIMESTAMP '${SNAP}',
  clean_expired_metadata => true
);
"

done

echo "[INFO] daily cleanup done dt=${DT} snap=${SNAP}"
EOF

chmod 755 /opt/iceberg/bin/expire_iceberg.sh
```

```bash
tee /opt/iceberg/bin/remove_orphan_iceberg.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

# true : 削除候補の確認のみ
# false: 実際に削除
DRY_RUN="${DRY_RUN:-true}"

# 何日前より古い orphan ファイルを対象にするか
ORPHAN_DAYS="${ORPHAN_DAYS:-1}"
ORPHAN_TS="$(date -d "${ORPHAN_DAYS} days ago" '+%F %T')"

SPARK_SQL="${SPARK_SQL:-sudo -u spark /usr/local/bin/spark-sql-iceberg}"
CATALOG="${CATALOG:-hive_prod}"
DB="${DB:-logs}"

TABLES=(
  "syslog_iceberg"
  "authlog_iceberg"
  "nginx_access_curated"
)

run_sql() {
  local sql="$1"

  bash -lc "${SPARK_SQL} <<SQL
${sql}
SQL
"
}

case "${DRY_RUN}" in
  true|false)
    ;;
  *)
    echo "[ERROR] DRY_RUN must be true or false: ${DRY_RUN}" >&2
    exit 1
    ;;
esac

if ! [[ "${ORPHAN_DAYS}" =~ ^[0-9]+$ ]]; then
  echo "[ERROR] ORPHAN_DAYS must be a non-negative integer: ${ORPHAN_DAYS}" >&2
  exit 1
fi

echo "[INFO] orphan cleanup start dry_run=${DRY_RUN} orphan_ts=${ORPHAN_TS}"

for tbl in "${TABLES[@]}"; do
  FULL_TABLE="${CATALOG}.${DB}.${tbl}"

  if [[ "${DRY_RUN}" == "true" ]]; then
    echo "[INFO] orphan dry-run start: ${FULL_TABLE}"

    run_sql "
CALL ${CATALOG}.system.remove_orphan_files(
  table => '${DB}.${tbl}',
  older_than => TIMESTAMP '${ORPHAN_TS}',
  dry_run => true
);
"

    echo "[INFO] orphan dry-run done : ${FULL_TABLE}"
  else
    echo "[INFO] orphan delete start: ${FULL_TABLE}"

    run_sql "
CALL ${CATALOG}.system.remove_orphan_files(
  table => '${DB}.${tbl}',
  older_than => TIMESTAMP '${ORPHAN_TS}'
);
"

    echo "[INFO] orphan delete done : ${FULL_TABLE}"
  fi
done

echo "[INFO] orphan cleanup done dry_run=${DRY_RUN} orphan_ts=${ORPHAN_TS}"
EOF

chmod 755 /opt/iceberg/bin/remove_orphan_iceberg.sh
```

```bash
tee /opt/iceberg/bin/cleanup_empty_hdfs_dirs_recursive.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

echo "[INFO] $(date '+%F %T') cleanup start"

CUTOFF_14="$(date -d '14 days ago' +%F)"
echo "[INFO] cutoff_14=${CUTOFF_14}"

sudo -u hadoop bash -s -- "$CUTOFF_14" <<'EOS'
set -euo pipefail

CUTOFF_14="$1"

for base in \
  /warehouse/iceberg/logs/authlog_events/data \
  /warehouse/iceberg/logs/authlog_host_1m/data \
  /warehouse/iceberg/logs/syslog_events/data \
  /warehouse/iceberg/logs/syslog_host_1m/data \
  /warehouse/iceberg/logs/authlog_iceberg/data \
  /warehouse/iceberg/logs/syslog_iceberg/data \
  /warehouse/iceberg/logs/nginx_access_curated/data
do
  echo "[INFO] base=$base"

  # ディレクトリが存在しない場合は次へ
  if ! hdfs dfs -test -d "$base"; then
    echo "[INFO] skip: directory does not exist: $base"
    continue
  fi

  # ディレクトリ一覧の取得に失敗しても次へ
  if ! dir_list="$(hdfs dfs -ls "$base" 2>/dev/null)"; then
    echo "[WARN] failed to list directory: $base"
    continue
  fi

  while read -r dt_dir; do
    [ -n "$dt_dir" ] || continue

    echo "[INFO] dt_dir=$dt_dir"

    dir_name="$(basename "$dt_dir")"

    # Iceberg系は直近14日を対象外にする
    if [ "$base" = "/warehouse/iceberg/logs/authlog_iceberg/data" ] || \
       [ "$base" = "/warehouse/iceberg/logs/syslog_iceberg/data" ] || \
       [ "$base" = "/warehouse/iceberg/logs/nginx_access_curated/data" ]; then

      case "$dir_name" in
        dt=????-??-??)
          part_date="${dir_name#dt=}"
          if [[ "$part_date" > "$CUTOFF_14" || "$part_date" == "$CUTOFF_14" ]]; then
            echo "[INFO] skip recent iceberg dir=$dt_dir"
            continue
          fi
          ;;
      esac
    fi

    # サブディレクトリの取得
    if subdir_list="$(hdfs dfs -ls "$dt_dir" 2>/dev/null)"; then
      while read -r subdir; do
        [ -n "$subdir" ] || continue
        hdfs dfs -rmdir "$subdir" 2>/dev/null || true
      done < <(printf '%s\n' "$subdir_list" | awk '$1 ~ /^d/ {print $8}')
    else
      echo "[INFO] no subdirectories or unable to list: $dt_dir"
    fi

    # 空の場合だけ削除。空でなければそのまま残す
    hdfs dfs -rmdir "$dt_dir" 2>/dev/null || true

  done < <(printf '%s\n' "$dir_list" | awk '$1 ~ /^d/ {print $8}')

done
EOS

echo "[INFO] $(date '+%F %T') cleanup done"
EOF

chmod 755 /opt/iceberg/bin/cleanup_empty_hdfs_dirs_recursive.sh
```
