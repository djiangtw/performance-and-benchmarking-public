# 第三十一章：Case Study: Database Query Optimization

**Part VIII: 實戰案例篇**

---

> "The fastest query is the one you don't have to make."
> — Unknown DBA

## 那個「跨機房查詢」每秒只能跑 10 次的故事

我們的服務需要從另一個機房的 MySQL 讀取資料。網路延遲約 20ms（光速限制）。

簡單的程式碼：

```python
def get_user_orders(user_id):
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user_id)
    for order in orders:
        items = db.query("SELECT * FROM items WHERE order_id = ?", order.id)
        order.items = items
    return user, orders
```

一個使用者有 10 個訂單，每個訂單 5 個品項。

總共：1 + 1 + 10 = 12 次查詢。

每次查詢 20ms RTT → 總延遲 240ms。

**每秒只能處理 4 個請求**（單 thread）。

這就是經典的 **N+1 查詢問題**，加上網路延遲的放大效應。

## 網路延遲：被低估的殺手

### 光速的限制

```text
地點              距離        光纖延遲（單程）  RTT
───────────────────────────────────────────────────
同機房            < 1 km      ~0.005 ms        ~0.01 ms
同城市            ~50 km      ~0.25 ms         ~0.5 ms
跨城市（台北-高雄）~350 km     ~1.75 ms         ~3.5 ms
跨國（台灣-日本）  ~2000 km    ~10 ms           ~20 ms
跨洲（台灣-美西）  ~10000 km   ~50 ms           ~100 ms
```

這是**物理極限**，無法優化。唯一的解法是減少 round trip 次數。

### Little's Law 再次出現

```text
Throughput = Concurrency / Latency

如果 RTT = 20ms，單連接：
Throughput = 1 / 0.02 = 50 queries/sec

要達到 1000 queries/sec：
Concurrency = 1000 × 0.02 = 20 個並行連接
```

## 問題分析

### 原始程式碼的問題

```python
# N+1 問題的典型案例
users = db.query("SELECT * FROM users LIMIT 100")
for user in users:
    # 每個 user 一次額外查詢
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user.id)
    user.orders = orders

# 總共 101 次查詢！
```

### 使用 EXPLAIN 分析

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 12345;

+----+-------------+--------+------+---------------+------+---------+------+------+-------------+
| id | select_type | table  | type | possible_keys | key  | key_len | ref  | rows | Extra       |
+----+-------------+--------+------+---------------+------+---------+------+------+-------------+
|  1 | SIMPLE      | orders | ALL  | NULL          | NULL | NULL    | NULL | 1000000 | Using where |
+----+-------------+--------+------+---------------+------+---------+------+------+-------------+

type = ALL → 全表掃描！沒有使用索引。
```

### 監控慢查詢

```sql
-- MySQL 慢查詢日誌
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.1;  -- 100ms 以上
SET GLOBAL log_queries_not_using_indexes = 'ON';
```

```bash
# 分析慢查詢日誌
mysqldumpslow -s t /var/log/mysql/slow.log

Count: 1234  Time=0.25s  Lock=0.00s  Rows=10.0
  SELECT * FROM orders WHERE user_id = N
```

## 優化策略

### 優化 1：加索引

最基本但最有效：

```sql
-- 檢查現有索引
SHOW INDEX FROM orders;

-- 加入缺失的索引
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- 驗證
EXPLAIN SELECT * FROM orders WHERE user_id = 12345;

+----+-------------+--------+------+-------------------+-------------------+---------+-------+------+-------+
| id | select_type | table  | type | possible_keys     | key               | key_len | ref   | rows | Extra |
+----+-------------+--------+------+-------------------+-------------------+---------+-------+------+-------+
|  1 | SIMPLE      | orders | ref  | idx_orders_user_id| idx_orders_user_id| 4       | const | 10   |       |
+----+-------------+--------+------+-------------------+-------------------+---------+-------+------+-------+

type = ref → 使用索引，掃描 10 行（而非 1M 行）
```

### 優化 2：解決 N+1 問題

**方法 A：JOIN**

```sql
-- 原本：N+1 查詢
SELECT * FROM users WHERE id = ?;
SELECT * FROM orders WHERE user_id = ?;

-- 優化：1 次 JOIN
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.id = ?;
```

**方法 B：批次查詢**

```python
# 原本：N+1
users = db.query("SELECT * FROM users LIMIT 100")
for user in users:
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user.id)

# 優化：2 次查詢
users = db.query("SELECT * FROM users LIMIT 100")
user_ids = [u.id for u in users]
orders = db.query("SELECT * FROM orders WHERE user_id IN (?)", user_ids)

# 在應用層組合
orders_by_user = group_by(orders, 'user_id')
for user in users:
    user.orders = orders_by_user.get(user.id, [])
```

**方法 C：ORM 的 Eager Loading**

```python
# SQLAlchemy
users = session.query(User).options(
    joinedload(User.orders).joinedload(Order.items)
).limit(100).all()

# Django
users = User.objects.prefetch_related('orders__items')[:100]
```

### 優化 3：減少 Round Trip

**Pipelining**（對支援的協議）

```python
# Redis pipeline 範例
pipe = redis.pipeline()
for key in keys:
    pipe.get(key)
results = pipe.execute()  # 一次 round trip 取得所有結果
```

**多語句查詢**（MySQL）

```python
# 多語句一次送出
cursor.execute("""
    SELECT * FROM users WHERE id = 1;
    SELECT * FROM orders WHERE user_id = 1;
    SELECT * FROM items WHERE order_id IN (SELECT id FROM orders WHERE user_id = 1);
""")

# 取得多個結果集
users = cursor.fetchall()
cursor.nextset()
orders = cursor.fetchall()
cursor.nextset()
items = cursor.fetchall()
```

**Stored Procedure**

```sql
DELIMITER //
CREATE PROCEDURE GetUserWithOrders(IN uid INT)
BEGIN
    SELECT * FROM users WHERE id = uid;
    SELECT * FROM orders WHERE user_id = uid;
    SELECT i.* FROM items i
    JOIN orders o ON i.order_id = o.id
    WHERE o.user_id = uid;
END //
DELIMITER ;

-- 一次呼叫，一次 round trip
CALL GetUserWithOrders(12345);
```

### 優化 4：連接池

```python
# 原本：每次查詢都建立連接
def query(sql):
    conn = mysql.connect(host='db.server.com', ...)  # TCP + TLS 握手
    cursor = conn.cursor()
    cursor.execute(sql)
    result = cursor.fetchall()
    conn.close()
    return result

# 優化：連接池
from sqlalchemy import create_engine
engine = create_engine(
    'mysql://user:pass@db.server.com/mydb',
    pool_size=20,           # 保持 20 個連接
    max_overflow=10,        # 最多額外 10 個
    pool_recycle=3600,      # 1 小時回收
    pool_pre_ping=True      # 使用前測試連接
)
```

連接建立成本：

```text
TCP 三次握手:     1 RTT (~20ms)
TLS 握手:         2 RTT (~40ms) for TLS 1.2
MySQL 認證:       1 RTT (~20ms)
──────────────────────────────────
總計:             ~80ms per new connection
```

使用連接池，這個成本只付一次。

## 儲存層優化

### 了解 Storage I/O Pattern

```bash
# 使用 blktrace 追蹤 I/O
blktrace -d /dev/nvme0n1 -o trace
blkparse trace.blktrace.* > trace.txt

# 分析 I/O pattern
btt -i trace.txt
```

```text
典型 OLTP workload:
- 大量隨機讀（索引查找）
- 小量隨機寫（更新）
- 寫入通常是順序（WAL/redo log）

典型 OLAP workload:
- 大量順序讀（全表掃描）
- 少量寫入
```

### Buffer Pool 調優

```sql
-- MySQL InnoDB buffer pool
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

-- 建議：可用記憶體的 70-80%
SET GLOBAL innodb_buffer_pool_size = 200 * 1024 * 1024 * 1024;  -- 200GB

-- 監控 buffer pool 命中率
SHOW STATUS LIKE 'Innodb_buffer_pool_read%';

Innodb_buffer_pool_reads        = 12345    -- 從磁碟讀取
Innodb_buffer_pool_read_requests = 98765432 -- 總請求

Hit rate = 1 - (12345 / 98765432) = 99.98%
```

命中率 < 99% 通常表示 buffer pool 太小。

### SSD 優化

```sql
-- 對 SSD 的特殊設定
SET GLOBAL innodb_flush_neighbors = 0;  -- SSD 不需要合併相鄰頁
SET GLOBAL innodb_io_capacity = 10000;  -- SSD 可以處理更多 IOPS
SET GLOBAL innodb_io_capacity_max = 20000;
```

### 分區（Partitioning）

```sql
-- 按時間分區，加速範圍查詢
CREATE TABLE orders (
    id BIGINT,
    user_id INT,
    created_at DATETIME,
    ...
) PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);

-- 查詢只掃描相關分區
SELECT * FROM orders
WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';
```

## 網路層優化

### 壓縮

```python
# MySQL 連接壓縮
engine = create_engine(
    'mysql://user:pass@db.server.com/mydb?compress=true'
)
```

壓縮的 trade-off：

```text
優點：
- 減少網路傳輸量
- 降低延遲（傳輸時間）

缺點：
- 增加 CPU 使用
- 對小查詢可能反而更慢

建議：
- 高延遲網路（跨機房）：開啟
- 低延遲網路（同機房）：關閉
- 大結果集：開啟
```

### 連接多工（Connection Multiplexing）

使用 proxy 如 ProxySQL：

```text
Application → ProxySQL → MySQL

ProxySQL 功能：
- 連接池（減少 MySQL 連接數）
- 讀寫分離
- 查詢快取
- 查詢路由
```

```bash
# ProxySQL 配置
INSERT INTO mysql_servers(hostgroup_id, hostname, port) VALUES
    (0, 'mysql-primary.server.com', 3306),
    (1, 'mysql-replica1.server.com', 3306),
    (1, 'mysql-replica2.server.com', 3306);

# 讀寫分離規則
INSERT INTO mysql_query_rules(rule_id, match_pattern, destination_hostgroup) VALUES
    (1, '^SELECT', 1),   -- SELECT 去 replica
    (2, '.*', 0);        -- 其他去 primary
```

### TCP 調優（跨機房場景）

```bash
# /etc/sysctl.conf

# 增加 TCP buffer（高 BDP 場景）
net.ipv4.tcp_rmem = 4096 1048576 16777216
net.ipv4.tcp_wmem = 4096 1048576 16777216

# 啟用 TCP BBR（更好的擁塞控制）
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# 減少重傳超時
net.ipv4.tcp_retries2 = 8
```

## 快取策略

### 多層快取架構

```text
┌─────────────┐
│ Application │
│   Cache     │ ← L1: 進程內快取（最快，容量小）
└──────┬──────┘
       │
┌──────▼──────┐
│   Redis /   │ ← L2: 分散式快取（快，容量中）
│  Memcached  │
└──────┬──────┘
       │
┌──────▼──────┐
│   Database  │ ← L3: 資料庫（慢，容量大）
│ Buffer Pool │
└─────────────┘
```

### Cache-Aside Pattern

```python
def get_user(user_id):
    # 1. 先查快取
    cache_key = f"user:{user_id}"
    cached = redis.get(cache_key)
    if cached:
        return deserialize(cached)

    # 2. 快取未命中，查資料庫
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # 3. 寫入快取
    redis.setex(cache_key, 3600, serialize(user))  # 1 小時過期

    return user
```

### 快取失效策略

```python
# 更新時失效
def update_user(user_id, data):
    db.execute("UPDATE users SET ... WHERE id = ?", user_id)
    redis.delete(f"user:{user_id}")  # 刪除快取

# 或者：更新時更新快取
def update_user_with_cache(user_id, data):
    db.execute("UPDATE users SET ... WHERE id = ?", user_id)
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    redis.setex(f"user:{user_id}", 3600, serialize(user))
```

### 快取穿透/擊穿/雪崩

```python
# 快取穿透：查詢不存在的資料
# 解法：快取空值
def get_user_safe(user_id):
    cached = redis.get(f"user:{user_id}")
    if cached == "NULL":
        return None
    if cached:
        return deserialize(cached)

    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if user is None:
        redis.setex(f"user:{user_id}", 300, "NULL")  # 短期快取空值
        return None

    redis.setex(f"user:{user_id}", 3600, serialize(user))
    return user

# 快取擊穿：熱點 key 過期
# 解法：互斥鎖
def get_hot_data(key):
    cached = redis.get(key)
    if cached:
        return cached

    # 嘗試獲取鎖
    lock_key = f"lock:{key}"
    if redis.setnx(lock_key, "1"):
        redis.expire(lock_key, 10)
        try:
            data = db.query(...)
            redis.setex(key, 3600, data)
            return data
        finally:
            redis.delete(lock_key)
    else:
        # 等待並重試
        time.sleep(0.1)
        return get_hot_data(key)

# 快取雪崩：大量 key 同時過期
# 解法：隨機化過期時間
def cache_with_jitter(key, value, base_ttl):
    jitter = random.randint(0, 300)  # 0-5 分鐘隨機
    redis.setex(key, base_ttl + jitter, value)
```

## 實戰：優化跨機房查詢

回到開頭的問題：

```python
# 原始：12 次查詢，240ms
def get_user_orders(user_id):
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user_id)
    for order in orders:
        items = db.query("SELECT * FROM items WHERE order_id = ?", order.id)
        order.items = items
    return user, orders
```

### 優化後

```python
def get_user_orders_optimized(user_id):
    # 1. 先查快取
    cache_key = f"user_orders:{user_id}"
    cached = redis.get(cache_key)
    if cached:
        return deserialize(cached)

    # 2. 一次查詢取得所有資料
    result = db.execute("""
        SELECT u.*, o.*, i.*
        FROM users u
        LEFT JOIN orders o ON u.id = o.user_id
        LEFT JOIN items i ON o.id = i.order_id
        WHERE u.id = ?
    """, user_id)

    # 3. 在應用層組裝
    user, orders = assemble_result(result)

    # 4. 寫入快取
    redis.setex(cache_key, 1800, serialize((user, orders)))

    return user, orders
```

### 結果

```text
原始：
- 12 次查詢 × 20ms = 240ms
- Throughput: 4 req/s (單 thread)

優化後：
- 快取命中：< 1ms (Redis 在同機房)
- 快取未命中：1 次查詢 × 20ms = 20ms
- Throughput: 50+ req/s (單 thread)
- 快取命中率 90%：平均 ~3ms
```

## Benchmark 工具

### sysbench

```bash
# 準備測試資料
sysbench oltp_read_write \
    --mysql-host=db.server.com \
    --mysql-user=bench \
    --mysql-password=xxx \
    --mysql-db=sbtest \
    --tables=10 \
    --table-size=1000000 \
    prepare

# 執行測試
sysbench oltp_read_write \
    --mysql-host=db.server.com \
    --threads=16 \
    --time=60 \
    --report-interval=10 \
    run
```

```text
SQL statistics:
    queries performed:
        read:    1234567
        write:   345678
        other:   234567
        total:   1814812
    transactions:        90740  (1512.33 per sec.)
    queries:             1814812 (30246.55 per sec.)
    latency (ms):
         min:    2.34
         avg:   10.56
         max:  234.56
         95th:  21.34
```

### pgbench (PostgreSQL)

```bash
# 初始化
pgbench -i -s 100 mydb

# 執行
pgbench -c 32 -j 4 -T 60 mydb
```

### 自定義 Benchmark

```python
import time
import threading
import statistics

def benchmark_query(n_threads, n_requests, query_func):
    latencies = []
    lock = threading.Lock()

    def worker():
        for _ in range(n_requests // n_threads):
            start = time.perf_counter()
            query_func()
            elapsed = (time.perf_counter() - start) * 1000
            with lock:
                latencies.append(elapsed)

    threads = [threading.Thread(target=worker) for _ in range(n_threads)]

    start = time.perf_counter()
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    total_time = time.perf_counter() - start

    latencies.sort()
    print(f"Throughput: {n_requests / total_time:.2f} req/s")
    print(f"Latency avg: {statistics.mean(latencies):.2f} ms")
    print(f"Latency p50: {latencies[len(latencies)//2]:.2f} ms")
    print(f"Latency p99: {latencies[int(len(latencies)*0.99)]:.2f} ms")
```

## Summary

**網路延遲是硬限制**

```text
20ms RTT = 最多 50 queries/sec（單連接）
解法：減少 round trip、增加並行
```

**N+1 問題**

```text
症狀：N+1 次查詢
解法：JOIN、批次查詢、ORM eager loading
```

**優化層次**

| 層次 | 優化方法 |
|------|----------|
| 查詢 | 索引、JOIN、批次 |
| 連接 | 連接池、多工 |
| 協議 | Pipeline、壓縮 |
| 快取 | L1/L2 快取、Cache-Aside |
| 儲存 | Buffer pool、分區、SSD 調優 |
| 網路 | TCP 調優、BBR |

**快取策略**

```text
Cache-Aside: 讀取時填充
Write-Through: 寫入時更新
Write-Behind: 異步寫入

注意：穿透、擊穿、雪崩
```

**Benchmark 工具**

- sysbench (MySQL)
- pgbench (PostgreSQL)
- 自定義腳本

**記住**

```text
Query 次數 × RTT = 最小延遲

1 次好查詢 > 10 次簡單查詢
在高延遲網路上，這個差距更明顯
```

