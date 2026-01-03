# 附錄 C：I/O 與儲存效能

---

> "Storage is the new memory."
> — Jim Gray

## 儲存效能基礎

### 關鍵指標

```text
儲存效能指標：

1. 頻寬 (Bandwidth/Throughput)
   - 單位：MB/s, GB/s
   - 順序讀寫的最大速度

2. IOPS (I/O Operations Per Second)
   - 單位：ops/s
   - 隨機讀寫的操作數

3. 延遲 (Latency)
   - 單位：μs, ms
   - 單次 I/O 操作的時間

4. 佇列深度 (Queue Depth)
   - 同時進行的 I/O 請求數
   - 影響 IOPS 和延遲
```

### 儲存層級

```text
儲存層級與典型效能：

層級          延遲           頻寬
─────────────────────────────────────────────
CPU Cache     1-10 ns        100+ GB/s
DRAM          50-100 ns      50-100 GB/s
NVMe SSD      10-100 μs      3-7 GB/s
SATA SSD      50-200 μs      500-600 MB/s
HDD           5-10 ms        100-200 MB/s
網路儲存      1-100 ms       1-10 GB/s
```

## fio (Flexible I/O Tester)

fio 是最常用的儲存 benchmark 工具。

### 安裝

```bash
# Ubuntu/Debian
sudo apt install fio

# macOS
brew install fio

# 從原始碼編譯
git clone https://github.com/axboe/fio.git
cd fio && ./configure && make && sudo make install
```

### 基本用法

```bash
# 順序寫入測試
fio --name=seq_write \
    --ioengine=libaio \
    --direct=1 \
    --bs=1M \
    --size=1G \
    --numjobs=1 \
    --rw=write \
    --filename=/tmp/fio_test

# 隨機讀取測試
fio --name=rand_read \
    --ioengine=libaio \
    --direct=1 \
    --bs=4K \
    --size=1G \
    --numjobs=4 \
    --iodepth=32 \
    --rw=randread \
    --filename=/tmp/fio_test
```

### 常用參數

```text
fio 參數說明：

--ioengine    I/O 引擎（libaio, io_uring, sync）
--direct      繞過 page cache（1=是）
--bs          區塊大小（4K, 1M 等）
--size        測試檔案大小
--numjobs     並行任務數
--iodepth     佇列深度
--rw          讀寫模式（read, write, randread, randwrite, randrw）
--runtime     執行時間（秒）
--time_based  基於時間而非大小
```

### Job 檔案

```ini
; fio_test.fio - 完整測試配置

[global]
ioengine=libaio
direct=1
size=1G
runtime=60
time_based
group_reporting

[seq_read]
rw=read
bs=1M
numjobs=1

[seq_write]
rw=write
bs=1M
numjobs=1

[rand_read]
rw=randread
bs=4K
numjobs=4
iodepth=32

[rand_write]
rw=randwrite
bs=4K
numjobs=4
iodepth=32

[mixed]
rw=randrw
rwmixread=70
bs=4K
numjobs=4
iodepth=32
```

### 執行與輸出

```bash
# 執行 job 檔案
fio fio_test.fio

# JSON 輸出
fio fio_test.fio --output-format=json --output=results.json

# 輸出範例
seq_read: (g=0): rw=read, bs=(R) 1024KiB-1024KiB
  read: IOPS=3245, BW=3245MiB/s (3403MB/s)
    slat (usec): min=2, max=45, avg=5.2
    clat (usec): min=280, max=1234, avg=302.5
     lat (usec): min=285, max=1240, avg=307.7
```

## ioping

ioping 用於測量 I/O 延遲，類似 ping。

### 安裝與使用

```bash
# 安裝
sudo apt install ioping

# 測量延遲
ioping -c 10 /tmp

# 輸出範例
4 KiB <<< /tmp (ext4 /dev/sda1): request=1 time=234.5 us
4 KiB <<< /tmp (ext4 /dev/sda1): request=2 time=198.3 us
...
--- /tmp (ext4 /dev/sda1) ioping statistics ---
10 requests completed in 2.15 ms, 40 KiB read, 4.65 k iops, 18.6 MiB/s
min/avg/max/mdev = 156.2 us / 215.0 us / 312.4 us / 45.2 us
```

### 進階用法

```bash
# 直接 I/O（繞過 cache）
ioping -D /dev/sda

# 指定大小
ioping -s 1M /tmp

# 連續測試
ioping -c 100 -i 0 /tmp
```

## 網路 I/O

### iperf3

iperf3 是網路頻寬測試的標準工具。

```bash
# 安裝
sudo apt install iperf3

# 伺服器端
iperf3 -s

# 客戶端
iperf3 -c server_ip

# 輸出範例
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-10.00  sec  11.0 GBytes  9.42 Gbits/sec
```

### iperf3 進階用法

```bash
# UDP 測試
iperf3 -c server_ip -u -b 1G

# 多連線
iperf3 -c server_ip -P 4

# 雙向測試
iperf3 -c server_ip --bidir

# JSON 輸出
iperf3 -c server_ip -J > results.json
```

### netperf

netperf 專注於延遲測試。

```bash
# 安裝
sudo apt install netperf

# 伺服器端
netserver

# TCP 請求/回應延遲
netperf -H server_ip -t TCP_RR

# 輸出範例
TCP REQUEST/RESPONSE TEST
Local /Remote
Socket Size   Request  Resp.   Elapsed  Trans.
Send   Recv   Size     Size    Time     Rate
bytes  bytes  bytes    bytes   secs.    per sec
16384  131072 1        1       10.00    45678.90
```

## dd 測試

dd 是最簡單的 I/O 測試方法。

```bash
# 寫入測試
dd if=/dev/zero of=/tmp/test bs=1M count=1024 conv=fdatasync

# 讀取測試
dd if=/tmp/test of=/dev/null bs=1M

# 清除 cache 後讀取
sync; echo 3 | sudo tee /proc/sys/vm/drop_caches
dd if=/tmp/test of=/dev/null bs=1M
```

### dd 的限制

```text
dd 的問題：

1. 單執行緒
   - 無法測試並行效能

2. 無佇列深度控制
   - 無法測試 NVMe 的真實效能

3. 無統計資訊
   - 只有平均值，無延遲分布

建議：
  - 快速測試用 dd
  - 正式測試用 fio
```

## 檔案系統效能

### 不同檔案系統比較

```bash
# 建立測試環境
for fs in ext4 xfs btrfs; do
    mkfs.$fs /dev/sdb1
    mount /dev/sdb1 /mnt/test

    fio --name=test --filename=/mnt/test/file \
        --size=10G --bs=4K --rw=randread \
        --iodepth=32 --numjobs=4 \
        --output-format=json > ${fs}_results.json

    umount /mnt/test
done
```

### 掛載選項影響

```bash
# 預設掛載
mount /dev/sdb1 /mnt/test

# 效能優化掛載
mount -o noatime,nodiratime,discard /dev/sdb1 /mnt/test

# 比較效能差異
```

## I/O 排程器

### 查看與設定

```bash
# 查看當前排程器
cat /sys/block/sda/queue/scheduler
# [mq-deadline] kyber bfq none

# 設定排程器
echo "none" | sudo tee /sys/block/sda/queue/scheduler
```

### 排程器比較

```text
I/O 排程器特性：

排程器      適用場景              特點
─────────────────────────────────────────────────────
none        NVMe SSD              最低延遲
mq-deadline 通用                  平衡延遲和吞吐量
kyber       低延遲需求            自動調整
bfq         桌面/互動             公平性優先
```

## 效能分析工具

### iostat

```bash
# 安裝
sudo apt install sysstat

# 基本用法
iostat -x 1

# 輸出範例
Device   r/s     w/s     rkB/s   wkB/s   await  %util
sda      125.00  45.00   5000.0  1800.0  0.85   12.5
nvme0n1  3500.0  1200.0  14000.0 4800.0  0.12   45.2
```

### blktrace

```bash
# 追蹤 I/O
sudo blktrace -d /dev/sda -o trace

# 分析
blkparse -i trace.blktrace.0

# 視覺化
btt -i trace.blktrace.0
```

## Summary

I/O 效能測試的關鍵工具：

### 儲存測試

- **fio**: 完整的儲存 benchmark
- **ioping**: I/O 延遲測試
- **dd**: 快速簡單測試

### 網路測試

- **iperf3**: 頻寬測試
- **netperf**: 延遲測試

### 分析工具

- **iostat**: 即時監控
- **blktrace**: 詳細追蹤

### 測試要點

- 使用 direct I/O 繞過 cache
- 測試不同區塊大小
- 測試不同佇列深度
- 多次執行取統計值
