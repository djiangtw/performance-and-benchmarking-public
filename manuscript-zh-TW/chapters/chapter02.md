# 第二章：建立測量環境

**Part I: 基礎篇**

---

> "Measure what is measurable, and make measurable what is not so."
> — Galileo Galilei

## 那個無法重現的 Bug

「我跑了十次，結果都不一樣。」

這是我第一次帶新人 Jason 做效能分析時，他說的第一句話。他正在測量一個 sorting algorithm 的效能，每次跑出來的時間差異高達 40%。

「你的測量環境是什麼？」我問。

「就是我的筆電啊。」

我看了一眼他的螢幕 — Slack 開著，Chrome 有二十幾個 tab，Spotify 在播音樂，還有一個 Docker container 在背景跑。

「這就是問題所在，」我說，「你不是在測量你的程式，你是在測量你的程式加上 Slack、Chrome、Spotify、Docker，還有你筆電的心情。」

## 系統雜訊：隱形的敵人

現代作業系統是 time-sharing 的。就算你只跑一個程式，OS 仍然在背景做很多事：

- **Kernel threads**: 記憶體管理、I/O scheduling、網路處理
- **Interrupts**: 硬體中斷（網卡、USB、timer）
- **Background daemons**: cron jobs、logging、indexing
- **Power management**: CPU frequency scaling、thermal throttling

這些「雜訊」會偷走你的 CPU cycles，而且是不可預測的。

讓我展示一個簡單的實驗。這是在「忙碌」的系統上跑 100 次相同的 benchmark：

```text
Run    Time (μs)    Notes
1      1,234        
2      1,198        
3      5,678        ← Context switch?
4      1,201        
5      1,245        
...
47     8,901        ← Interrupt storm?
...
100    1,199        
```

Mean: 1,456 μs，但 median 只有 1,215 μs。那些 outliers 完全扭曲了平均值。

## 第一步：減少系統雜訊

要得到可重現的測量結果，首先要減少雜訊來源。

### 關閉不必要的程式

這是最基本的，但很多人忽略：

```bash
# 檢查在跑什麼
ps aux | head -20

# 特別注意這些 CPU 殺手
pkill chrome
pkill slack
pkill spotify
pkill docker
```

### 禁用背景服務

```bash
# 暫時停止 cron
sudo systemctl stop cron

# 停止 logging daemon（小心，這會停止系統 log）
sudo systemctl stop rsyslog

# 停止 indexing service
sudo systemctl stop tracker-miner-fs  # GNOME
sudo systemctl stop mlocate           # updatedb
```

### 設定 CPU Isolation

Linux 可以把某些 CPU cores 保留給你的 benchmark，不讓 kernel 在上面跑其他東西：

```bash
# 在 boot parameters 加入（需要重開機）
isolcpus=2,3

# 或者用 cgroups 動態隔離
sudo cset shield -c 2,3 -k on
```

然後把你的 benchmark 綁到這些 isolated cores：

```bash
taskset -c 2 ./my_benchmark
```

## CPU Frequency：測量的隱形變數

現代 CPU 不會用固定頻率運作。這是為了省電和控制溫度，但對 benchmarking 來說是災難。

### Turbo Boost / Turbo Core

當 CPU 負載低時，它可以暫時超頻。但隨著溫度上升，頻率會降回來。

```text
Time (s)    Frequency    Benchmark Time
0           4.2 GHz      952 μs
10          4.0 GHz      1,000 μs
30          3.6 GHz      1,111 μs
60          3.2 GHz      1,250 μs
```

同一個 benchmark，因為 thermal throttling，後面的 runs 比前面慢 30%。

### 解決方案：鎖定 CPU 頻率

```bash
# 查看目前的 frequency governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# 設定為 performance（固定在最高頻率）
sudo cpupower frequency-set -g performance

# 或者設定固定頻率
sudo cpupower frequency-set -f 2.0GHz

# 禁用 turbo boost
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost
# 或者（Intel）
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo
```

**重要提醒**：鎖定在「最高頻率」不一定是最好的選擇。如果你的 benchmark 會跑很久，CPU 可能會因為過熱而被強制降頻。選擇一個系統可以穩定維持的頻率更重要。

### 驗證頻率是否穩定

```bash
# 監控 CPU 頻率
watch -n 0.5 "cat /proc/cpuinfo | grep MHz"

# 或者用 turbostat
sudo turbostat --interval 1
```

## Cache 狀態：冷與熱

CPU cache 是另一個隱形變數。同樣的程式，在 cold cache 和 warm cache 下，效能可以差 10 倍。

### 問題展示

考慮這個簡單的 array sum：

```c
long sum_array(int *arr, size_t n) {
    long sum = 0;
    for (size_t i = 0; i < n; i++) {
        sum += arr[i];
    }
    return sum;
}
```

第一次執行時，資料不在 cache 裡，每次 access 都要去 main memory：

```text
First run (cold cache):   5,234 μs
Second run (warm cache):  523 μs
```

差了 10 倍！如果你只測一次，你測到的是哪一個？

### 解決方案：明確選擇 Cold 或 Warm

**Option 1: 測量 warm cache（穩定狀態）**

這通常是你想要的 — 程式在正常運作時的效能：

```c
// Warm-up runs（丟掉結果）
for (int i = 0; i < WARMUP; i++) {
    sum_array(arr, n);
}

// Measurement runs（記錄結果）
for (int i = 0; i < RUNS; i++) {
    times[i] = measure(sum_array, arr, n);
}
```

**Option 2: 測量 cold cache（最壞情況）**

有時候你需要知道「第一次」執行的效能，例如 startup latency：

```c
for (int i = 0; i < RUNS; i++) {
    // 清除 cache
    flush_cache();

    // 測量 cold cache performance
    times[i] = measure(sum_array, arr, n);
}
```

清除 cache 的方法：

```c
// Method 1: 用 clflush 指令（需要知道地址）
void flush_array(void *ptr, size_t size) {
    char *p = (char *)ptr;
    for (size_t i = 0; i < size; i += 64) {  // 64 = cache line size
        _mm_clflush(p + i);
    }
    _mm_mfence();
}

// Method 2: 存取一個大的「垃圾」array 把舊資料擠出 cache
void evict_cache(void) {
    static char trash[32 * 1024 * 1024];  // 32MB > L3 cache
    volatile char sum = 0;
    for (size_t i = 0; i < sizeof(trash); i += 64) {
        sum += trash[i];
    }
}
```

**關鍵原則**：不管你選擇哪種方式，一定要**明確**且**一致**。不要在不同的 runs 之間混用。

## ASLR 和記憶體配置

Address Space Layout Randomization (ASLR) 是一個安全機制，每次執行程式時，stack、heap、shared libraries 的位置都會隨機化。

這對效能測量有什麼影響？

### Cache Conflicts

CPU cache 用地址的某些 bits 來決定資料放在哪個 cache set。如果你的資料結構碰巧落在會互相衝突的地址，cache 效率會大幅降低。

因為 ASLR，同一個程式每次執行可能有不同的 cache 行為。

### 解決方案

**Option 1: 禁用 ASLR**

```bash
# 暫時禁用（只影響當前 shell）
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# 只對特定程式禁用
setarch $(uname -m) -R ./my_benchmark
```

**Option 2: 跑足夠多次取平均**

如果你跑夠多次，ASLR 的影響會被平均掉。但這需要更多 runs，而且 variance 會比較大。

**我的建議**：禁用 ASLR。Benchmarking 時我們要的是可重現性，不是安全性。

## NUMA：多 Socket 系統的陷阱

如果你在多 socket 的伺服器上做 benchmark，還有一個陷阱：NUMA (Non-Uniform Memory Access)。

在 NUMA 系統上，每個 CPU socket 有自己的「本地」記憶體。存取本地記憶體快，存取遠端記憶體慢。

```text
CPU 0 accessing local memory:   100 ns
CPU 0 accessing remote memory:  300 ns
```

如果你的程式在 CPU 0 上跑，但資料被分配在 CPU 1 的記憶體上，效能會大幅降低。

### 解決方案：綁定 CPU 和記憶體

```bash
# 綁定到 node 0 的 CPU 和記憶體
numactl --cpunodebind=0 --membind=0 ./my_benchmark

# 或者用 interleave 模式（平均分配）
numactl --interleave=all ./my_benchmark
```

## 把它們組合起來：Benchmark 環境 Checklist

根據以上討論，這是我的 benchmark 環境 checklist：

```bash
#!/bin/bash
# benchmark_setup.sh - 設定可重現的 benchmark 環境

echo "=== Setting up benchmark environment ==="

# 1. 檢查是否有 root 權限
if [ "$EUID" -ne 0 ]; then
    echo "Please run as root"
    exit 1
fi

# 2. 停止背景服務
echo "Stopping background services..."
systemctl stop cron
systemctl stop rsyslog
systemctl stop NetworkManager  # 如果不需要網路

# 3. 設定 CPU frequency
echo "Setting CPU frequency..."
cpupower frequency-set -g performance
echo 0 > /sys/devices/system/cpu/cpufreq/boost

# 4. 禁用 ASLR
echo "Disabling ASLR..."
echo 0 > /proc/sys/kernel/randomize_va_space

# 5. 設定 CPU isolation（如果有設定 isolcpus）
echo "CPU isolation: $(cat /sys/devices/system/cpu/isolated)"

# 6. 顯示目前狀態
echo ""
echo "=== Current status ==="
echo "CPU frequency: $(cat /proc/cpuinfo | grep MHz | head -1)"
echo "Turbo boost: $(cat /sys/devices/system/cpu/cpufreq/boost 2>/dev/null || echo 'N/A')"
echo "ASLR: $(cat /proc/sys/kernel/randomize_va_space)"
echo "Isolated CPUs: $(cat /sys/devices/system/cpu/isolated)"

echo ""
echo "Ready for benchmarking!"
echo "Remember to run: taskset -c <isolated_cpu> ./your_benchmark"
```

## 回到 Jason 的問題

還記得 Jason 的 40% variance 嗎？

我讓他做了以下改變：

1. 關閉所有不必要的程式
2. 鎖定 CPU 頻率
3. 加入 warm-up runs
4. 綁定到固定的 CPU core

結果：

```text
Before:
  Mean: 1,234 μs
  Std Dev: 512 μs (41.5%)

After:
  Mean: 1,198 μs
  Std Dev: 12 μs (1.0%)
```

Variance 從 41.5% 降到 1.0%。這才是可以信任的測量。

「原來不是我的程式有問題，」Jason 說，「是我的測量環境有問題。」

「對，」我說，「你現在學到了效能分析最重要的一課：**在你測量程式之前，先測量你的測量環境。**」

## Summary

建立可靠的測量環境是正確 benchmarking 的基礎。本章涵蓋了：

**系統雜訊**
- 關閉不必要的程式和背景服務
- 使用 CPU isolation 減少 kernel 干擾
- 用 taskset 綁定 benchmark 到固定的 CPU core

**CPU Frequency**
- 鎖定頻率，避免 turbo boost 和 thermal throttling
- 選擇系統可以穩定維持的頻率
- 驗證頻率在整個測試過程中保持穩定

**Cache 狀態**
- 明確選擇測量 cold cache 還是 warm cache
- 保持一致，不要混用

**ASLR 和 NUMA**

- Benchmarking 時禁用 ASLR 以提高可重現性
- 在 NUMA 系統上綁定 CPU 和記憶體

