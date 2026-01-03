# 第三十章：Case Study: Web Server Optimization

**Part VIII: 實戰案例篇**

---

> "Premature optimization is the root of all evil. But premature pessimization is the root of all slowness."
> — Adapted from Donald Knuth

## 那個「明明 SSD 很快」但還是慢的故事

我們的 API server 處理靜態檔案請求。用了最新的 NVMe SSD，標稱讀取速度 7 GB/s、IOPS 100 萬。

但實測：平均回應時間 50ms，峰值 throughput 只有 2000 req/s。

「SSD 這麼快，怎麼可能這麼慢？」

花了一週 debug，最後發現問題不在 SSD，而是：

1. **Sync I/O**：每個 request 都 block 等待 I/O 完成
2. **小檔案**：大量 4KB 請求，IOPS 才是瓶頸
3. **系統呼叫開銷**：每次 read() 都是 syscall
4. **Context switch**：thread-per-request 模式

這章我們會從頭到尾分析一個 web server 的效能，使用我們學過的所有工具。

## 場景設定

### 系統規格

```text
Server:
- CPU: AMD EPYC 7543 (32 cores, 64 threads)
- RAM: 256 GB DDR4-3200
- Storage: Samsung PM9A3 NVMe SSD (7.68 TB)
  - Sequential Read: 6.9 GB/s
  - Random Read IOPS: 1,000,000 (4KB)
- Network: Mellanox ConnectX-6 (100 Gbps)
- OS: Ubuntu 22.04, Kernel 5.15

Application:
- Nginx + upstream API server
- 主要 workload: 靜態檔案 + JSON API
- Target: 50,000 req/s, P99 < 10ms
```

### 初始狀態

```bash
# 使用 wrk 進行 benchmark
wrk -t12 -c400 -d30s http://server/api/users

Running 30s test @ http://server/api/users
  12 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    45.23ms   67.89ms 523.12ms   87.65%
    Req/Sec   912.34    234.56    1.89k    72.34%
  328234 requests in 30.01s, 1.23GB read
Requests/sec:  10937.23
Transfer/sec:     42.01MB
```

問題：
- Throughput: 10,937 req/s（目標 50,000）
- P99 latency: 估計 > 200ms（目標 < 10ms）
- 差距：5x

## 第一步：找出瓶頸

### CPU 還是 I/O？

```bash
# 檢查 CPU 使用率
mpstat -P ALL 1

# 結果
CPU    %usr   %sys   %iowait   %idle
all    12.3   18.7     3.2     65.8

# CPU 只用了 ~31%，大量 idle
# 這不是 CPU-bound
```

```bash
# 檢查 I/O
iostat -x 1

Device         r/s     rkB/s   await  %util
nvme0n1     8234.00  32936.00    0.12   8.2%

# SSD 只用了 8.2%，這也不是 I/O-bound
```

```bash
# 檢查網路
sar -n DEV 1

IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s
eth0     11234     10987    12345.6    43210.1

# 網路 ~350 Mbps，遠低於 100 Gbps
```

**結論**：CPU、I/O、Network 都沒飽和。問題在「軟體層」。

### 用 perf 找 CPU 時間去哪了

```bash
perf record -g -p $(pgrep -f "api_server") -- sleep 30
perf report

# 結果
  35.2%  api_server  libc.so.6       [.] __GI___poll
  18.7%  api_server  [kernel]        [k] system_call_fastpath
  12.3%  api_server  libc.so.6       [.] malloc
   8.9%  api_server  api_server      [.] json_serialize
   6.5%  api_server  libc.so.6       [.] __GI___read
   ...
```

**發現**：
- 35% 時間在 poll()——等待 I/O 事件
- 18.7% 在 syscall——系統呼叫太多
- 12.3% 在 malloc——記憶體分配頻繁

### 用 strace 看 syscall pattern

```bash
strace -c -p $(pgrep -f "api_server") -f

% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 32.15    1.234567         2.1    587654           poll
 24.89    0.956789         1.8    531234           read
 18.76    0.721234         2.3    313567           write
 12.34    0.474123         3.2    148234           open
  8.21    0.315678         2.9    108876           close
  3.65    0.140234         1.5     93489           fstat
```

每個 request 大約：
- 1 個 poll
- 1 個 open
- 1+ 個 read
- 1+ 個 write
- 1 個 close
- 1 個 fstat

**每個 request 至少 6 個 syscall**。10,000 req/s = 60,000 syscall/s。

### 用 bpftrace 追蹤 latency 分布

```bash
# 追蹤 read() latency
bpftrace -e '
tracepoint:syscalls:sys_enter_read { @start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_read /@start[tid]/ {
    @us = hist((nsecs - @start[tid]) / 1000);
    delete(@start[tid]);
}
'

# 結果
@us:
[0]                  123456 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
[1]                   45678 |@@@@@@@@@@@@@@@                         |
[2, 4)                12345 |@@@@                                    |
[4, 8)                 3456 |@                                       |
[8, 16)                1234 |                                        |
[16, 32)                567 |                                        |
[32, 64)                234 |                                        |
[64, 128)              1234 |                                        |  ← 長尾
[128, 256)              567 |                                        |
```

大部分 read < 1μs（cache hit），但有長尾到 100+μs。

## 第二步：逐一優化

### 優化 1：減少 syscall（sendfile）

原本的流程：

```c
// 原始：read + write
int fd = open("file.json", O_RDONLY);
char buffer[4096];
ssize_t n = read(fd, buffer, sizeof(buffer));
write(socket_fd, buffer, n);
close(fd);

// 4 個 syscall，資料要經過 user space
```

優化：使用 sendfile()

```c
// 優化：sendfile（zero-copy）
int fd = open("file.json", O_RDONLY);
struct stat st;
fstat(fd, &st);
sendfile(socket_fd, fd, NULL, st.st_size);
close(fd);

// 3 個 syscall，資料直接從 page cache 到 socket
```

更進一步：如果檔案常用，keep fd open

```c
// 最佳：預開檔案 + sendfile
// 在啟動時開啟常用檔案
static int cached_fd = open("file.json", O_RDONLY);

// 處理 request 時
sendfile(socket_fd, cached_fd, &offset, size);

// 1 個 syscall！
```

### 效果

```text
Before: 10,937 req/s
After:  18,234 req/s (+67%)
```

### 優化 2：io_uring 替代 epoll

傳統 epoll 模式：

```c
while (1) {
    int n = epoll_wait(epfd, events, MAX_EVENTS, -1);  // syscall
    for (int i = 0; i < n; i++) {
        if (events[i].events & EPOLLIN) {
            read(fd, buf, size);   // syscall
            process(buf);
            write(fd, response, len);  // syscall
        }
    }
}
```

每個 I/O 操作都是獨立的 syscall。

使用 io_uring：

```c
// 設置 io_uring
struct io_uring ring;
io_uring_queue_init(256, &ring, 0);

// 批次提交多個 I/O
struct io_uring_sqe *sqe;
for (int i = 0; i < batch_size; i++) {
    sqe = io_uring_get_sqe(&ring);
    io_uring_prep_read(sqe, fds[i], bufs[i], sizes[i], 0);
    io_uring_sqe_set_data(sqe, &requests[i]);
}

// 一個 syscall 提交所有 I/O
io_uring_submit(&ring);  // 1 syscall for N operations!

// 收割完成的 I/O
struct io_uring_cqe *cqe;
while (io_uring_peek_cqe(&ring, &cqe) == 0) {
    struct request *req = io_uring_cqe_get_data(cqe);
    process_completion(req, cqe->res);
    io_uring_cqe_seen(&ring, cqe);
}
```

io_uring 優勢：
- 批次提交，減少 syscall
- 共享記憶體，避免 copy
- 支援 zero-copy（IORING_OP_SEND_ZC）

### 效果

```text
Before: 18,234 req/s
After:  32,456 req/s (+78%)
```

### 優化 3：記憶體池（減少 malloc）

原本每個 request 都 malloc/free：

```c
void handle_request(int fd) {
    char *buffer = malloc(4096);  // 每次都 malloc
    read(fd, buffer, 4096);
    char *response = malloc(response_size);  // 又 malloc
    build_response(buffer, response);
    write(fd, response, response_size);
    free(response);
    free(buffer);
}
```

使用 memory pool：

```c
// Thread-local buffer pool
static __thread struct {
    char request_buf[4096];
    char response_buf[65536];
} buffers;

void handle_request(int fd) {
    read(fd, buffers.request_buf, 4096);  // 重用 buffer
    build_response(buffers.request_buf, buffers.response_buf);
    write(fd, buffers.response_buf, response_size);
    // 不需要 free
}
```

對於更複雜的場景，使用 arena allocator：

```c
// Per-request arena
struct arena {
    char *base;
    size_t offset;
    size_t capacity;
};

void *arena_alloc(struct arena *a, size_t size) {
    if (a->offset + size > a->capacity) return NULL;
    void *ptr = a->base + a->offset;
    a->offset += (size + 7) & ~7;  // 8-byte aligned
    return ptr;
}

void arena_reset(struct arena *a) {
    a->offset = 0;  // O(1) 清除所有分配
}
```

### 效果

```text
Before: 32,456 req/s
After:  41,234 req/s (+27%)
```

### 優化 4：連接池和 Keep-Alive

每個新連接的成本：

```text
TCP 三次握手:     ~1 RTT
TLS 握手:         ~2 RTT (TLS 1.2) 或 1 RTT (TLS 1.3)
Connection setup: ~100μs

對於短請求，這個 overhead 可能比處理本身還長
```

啟用 HTTP Keep-Alive：

```nginx
# nginx.conf
http {
    keepalive_timeout 65;
    keepalive_requests 1000;  # 每個連接最多 1000 請求

    upstream backend {
        server 127.0.0.1:8080;
        keepalive 128;  # 對 upstream 也保持連接
    }
}
```

### 效果

```text
Before: 41,234 req/s
After:  48,567 req/s (+18%)
```

### 優化 5：SSD 特性優化

NVMe SSD 的特性：

```text
Sequential Read: 7 GB/s
Random Read:     1M IOPS @ 4KB = 4 GB/s

但是：
- 每個 I/O 有固定 overhead（~10μs for submission）
- 小 I/O 效率低
- Queue depth 影響性能
```

優化策略：

**1. 增加 Queue Depth**

```c
// 原本：同步 I/O，queue depth = 1
read(fd, buf, size);  // 等待完成

// 優化：async I/O，queue depth = 32+
for (int i = 0; i < 32; i++) {
    io_uring_prep_read(sqe, fds[i], bufs[i], sizes[i], 0);
}
io_uring_submit(&ring);
```

**2. 合併小 I/O**

```c
// 原本：每個小檔案獨立 I/O
for (int i = 0; i < n_files; i++) {
    read(fds[i], bufs[i], sizes[i]);
}

// 優化：如果檔案相鄰，合併成大 I/O
// 使用 readv() 或 preadv2()
struct iovec iovs[n_files];
// ... 設置 iovs
readv(fd, iovs, n_files);
```

**3. Direct I/O 避開 Page Cache（大檔案）**

```c
int fd = open("large_file", O_RDONLY | O_DIRECT);
// 資料直接從 SSD 到 user buffer，不經過 page cache
// 適用於不會重複讀取的大檔案
```

**4. 對齊 I/O**

```c
// SSD 內部以 4KB page 為單位
// 未對齊的 I/O 可能導致 read-modify-write

// 確保 buffer 對齊
char *buf;
posix_memalign((void**)&buf, 4096, size);

// 確保 offset 對齊
pread(fd, buf, size, offset & ~4095);
```

### 效果

```text
Before: 48,567 req/s
After:  52,345 req/s (+8%)
```

## 第三步：系統層調優

### TCP 調優

```bash
# /etc/sysctl.conf

# 增加 socket buffer
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216

# 增加 connection backlog
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535

# 快速回收 TIME_WAIT
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15

# 啟用 TCP Fast Open
net.ipv4.tcp_fastopen = 3
```

### 檔案描述符限制

```bash
# /etc/security/limits.conf
* soft nofile 1000000
* hard nofile 1000000

# 或在 systemd service 中
[Service]
LimitNOFILE=1000000
```

### CPU 親和性

```bash
# 綁定 nginx worker 到特定 CPU
# nginx.conf
worker_processes 16;
worker_cpu_affinity auto;

# 或手動綁定
taskset -c 0-15 ./api_server
```

### NUMA 優化

```bash
# 檢查 NUMA 拓撲
numactl --hardware

# 綁定到特定 NUMA node
numactl --membind=0 --cpunodebind=0 ./api_server

# 確保網卡 IRQ 在同一 NUMA node
# 查看網卡在哪個 NUMA node
cat /sys/class/net/eth0/device/numa_node
```

## 最終結果

```text
優化階段                     Throughput      改善
────────────────────────────────────────────────────
初始狀態                     10,937 req/s    baseline
+ sendfile                   18,234 req/s    +67%
+ io_uring                   32,456 req/s    +78%
+ memory pool                41,234 req/s    +27%
+ keep-alive                 48,567 req/s    +18%
+ SSD 優化                   52,345 req/s    +8%
+ 系統調優                   56,789 req/s    +8%
────────────────────────────────────────────────────
總計                         56,789 req/s    +419%
```

P99 latency：從 200+ms 降到 8ms。

**超過目標** (50,000 req/s, P99 < 10ms)。

## 關鍵教訓

### 1. 瓶頸可能不在你想的地方

```text
最初假設：SSD 太慢
實際問題：syscall overhead, 同步 I/O, 頻繁 malloc

工具很重要：perf, strace, bpftrace
```

### 2. Syscall 是昂貴的

```text
一個 syscall ~100-1000 cycles
高 throughput 系統必須減少 syscall：
- 批次處理 (io_uring)
- Zero-copy (sendfile)
- 避免不必要的呼叫 (keep fd open)
```

### 3. 記憶體分配是隱藏成本

```text
malloc/free 本身不慢
但會導致：
- Lock contention (多執行緒)
- Cache pollution
- Memory fragmentation

解法：memory pool, arena allocator
```

### 4. SSD 不是萬能的

```text
SSD 很快，但：
- 每個 I/O 有固定 overhead
- Queue depth 很重要
- 小 I/O 效率低
- 需要對齊

要充分發揮 SSD 性能，需要：
- Async I/O
- 高 queue depth
- I/O 合併
- Direct I/O（某些場景）
```

### 5. 層層優化，積少成多

```text
沒有單一的「銀彈」
每個優化可能只有 10-30% 改善
但累積起來可以有 4-5x 改善
```

## 延伸閱讀

**工具**：
- `io_uring`: 現代 Linux async I/O
- `wrk` / `wrk2`: HTTP benchmark 工具
- `fio`: Storage benchmark 工具

**概念**：
- C10K / C10M problem
- Zero-copy networking
- Kernel bypass (DPDK, io_uring)

## Summary

**診斷流程**

1. 確認瓶頸類型（CPU/IO/Network）
2. 用 perf 找 CPU 時間去向
3. 用 strace 分析 syscall pattern
4. 用 bpftrace 看 latency 分布

**優化技巧**

| 問題 | 解法 |
|------|------|
| Syscall 太多 | sendfile, io_uring, 批次處理 |
| 同步 I/O | io_uring, async I/O |
| 頻繁 malloc | Memory pool, arena allocator |
| 連接 overhead | Keep-alive, 連接池 |
| SSD 效率低 | 高 queue depth, I/O 合併 |

**系統調優**

- TCP buffer size
- File descriptor limits
- CPU affinity
- NUMA awareness

**記住**

```text
"Fast" SSD + slow software = slow system
"Slow" HDD + good software = acceptable system

Software architecture 決定了能否發揮硬體潛力
```

