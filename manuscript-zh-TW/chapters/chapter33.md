# 第三十三章：How to Benchmark

**Part IX: 綜合篇**

---

> "The only thing worse than no data is bad data."
> — W. Edwards Deming (attributed)

## 那份完美的檢查清單

故事發生在一個週五下午。

我的同事 Emily 剛加入效能分析團隊，她花了一整週跑 benchmark，準備了一份看起來很專業的報告：圖表精美、數據詳盡、結論清晰。

「這是新版本的效能分析，」她自信地說，「比舊版本快了 23%。」

我看了看她的報告，問了一個問題：「妳跑了幾次？」

「一次，」她說，「結果很穩定，圖表也很漂亮。」

「Warm-up 跑了嗎？」

「什麼是 warm-up？」

我嘆了口氣。這是每個新人都會犯的錯誤。不是因為他們不聰明，而是因為 benchmarking 看起來太簡單了——跑一次程式，記錄時間，完成。

但實際上，**正確的 benchmarking 是一門科學**，需要嚴謹的方法論。

這一章，我將整理我們在前 15 章學到的一切，提供一份完整的「How to Benchmark」指南。

## The Benchmarking Checklist

多年經驗告訴我，好的 benchmark 需要回答以下問題：

```text
┌─────────────────────────────────────────────────────────────────┐
│                   Benchmarking Checklist                        │
├─────────────────────────────────────────────────────────────────┤
│ □ 1. 你在測量什麼？（明確定義 metric）                          │
│ □ 2. 環境是否受控？（固定頻率、關閉 turbo、隔離 CPU）          │
│ □ 3. 有沒有 warm-up？（讓 cache、branch predictor 穩定）       │
│ □ 4. 跑了幾次？（N ≥ 10，最好 ≥ 30）                           │
│ □ 5. 統計數據完整嗎？（median、stddev、confidence interval）    │
│ □ 6. 結果可重現嗎？（另一個人能得到相同數據嗎）                │
│ □ 7. 比較是公平的嗎？（相同環境、相同負載、相同測量方法）      │
└─────────────────────────────────────────────────────────────────┘
```

讓我們逐一分析。

## 第一步：明確定義你要測量什麼

這聽起來像廢話，但卻是最常被忽略的一步。

**錯誤範例**：

```text
「我要測試我的程式有多快。」
```

這句話毫無意義。「快」是什麼意思？

**正確範例**：

```text
「我要測量在 10,000 個 key-value pair 的情況下，
 單次 hash table lookup 的平均 latency（以 nanoseconds 為單位）。」
```

明確的 metric 定義應該包含：

| 要素 | 範例 |
|------|------|
| **操作** | Hash table lookup |
| **規模** | 10,000 entries |
| **單位** | Nanoseconds per lookup |
| **統計量** | Median with 95% confidence interval |

## 第二步：控制測試環境

測試環境的變異是 benchmark 結果不穩定的主要來源。

### Linux 環境設定

```bash
# 1. 固定 CPU 頻率
sudo cpupower frequency-set -g performance
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# 2. 隔離 CPU cores（避免 scheduler 干擾）
# 在 grub 設定: isolcpus=2,3
taskset -c 2 ./benchmark  # 綁定到隔離的 core

# 3. 關閉 ASLR（減少地址隨機化帶來的 variance）
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# 4. 清除 page cache（如果測試 I/O）
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches
```

### 環境檢查清單

```text
□ CPU frequency: 固定 (不用 powersave/ondemand)
□ Turbo boost: 關閉
□ Hyperthreading: 根據測試目的決定
□ Background processes: 最小化
□ NUMA: 確認 memory affinity
□ Temperature: 穩定（避免 thermal throttling）
```

## 第三步：Warm-up — 最常被忘記的步驟

第一次執行任何程式碼時，會發生很多「冷啟動」開銷：

- **Instruction cache miss**: 程式碼還沒載入 cache
- **Data cache miss**: 資料還沒載入 cache
- **Branch predictor**: 還沒學會分支模式
- **Page fault**: 記憶體頁面還沒映射
- **JIT compilation**: 如果是 VM 語言，第一次需要編譯

如果你測量的是第一次執行的時間，你測到的是「冷啟動效能」，不是「穩態效能」。

### Warm-up 策略

```c
#define WARMUP_ITERATIONS 1000
#define MEASURED_ITERATIONS 10000

void benchmark(void) {
    // Phase 1: Warm-up (丟棄這些結果)
    for (int i = 0; i < WARMUP_ITERATIONS; i++) {
        operation_under_test();
    }
    
    // Phase 2: Measurement
    uint64_t times[MEASURED_ITERATIONS];
    for (int i = 0; i < MEASURED_ITERATIONS; i++) {
        uint64_t start = get_cycles();
        operation_under_test();
        uint64_t end = get_cycles();
        times[i] = end - start;
    }
    
    // Phase 3: Statistical analysis
    analyze_results(times, MEASURED_ITERATIONS);
}
```

### 如何知道 warm-up 夠了？

繪製「iteration number vs latency」的圖：

```text
Latency
   ^
   │  ***
   │    ***
   │      ****************************  <- 穩態
   │
   └──────────────────────────────────> Iteration
       ^
       └── warm-up 結束點
```

當曲線變平，就是 warm-up 完成了。通常 100-1000 次就足夠，但這取決於你的 workload。

## 第四步：統計 — 不是跑一次就夠了

這是 Emily 犯的錯誤：只跑一次。

**為什麼一次不夠？**

即使在完美控制的環境下，測量結果仍有變異：

- OS scheduler 的微小干擾
- Cache 狀態的差異
- Hardware timer 的精度限制
- 電源管理的微調

### 最小樣本數

| 目的 | 建議樣本數 (N) |
| ---- | -------------- |
| 快速檢查 | N ≥ 10 |
| 正式報告 | N ≥ 30 |
| 發表論文 | N ≥ 100 |

### 選擇正確的統計量

```text
❌ 只報告平均值
   「平均 latency: 150 ns」

✅ 報告完整統計
   「Latency: median = 145 ns, mean = 152 ns
    stddev = 23 ns, 95% CI = [141, 163] ns
    min = 120 ns, max = 310 ns」
```

**為什麼用 median 而不是 mean？**

Outliers 對 mean 影響極大。如果 99 次測量是 100 ns，但有 1 次是 10,000 ns（因為 context switch），mean 會被嚴重拉高。Median 對 outliers 免疫。

### 實作範例

```c
void analyze_results(uint64_t *times, int n) {
    // Sort for median and percentiles
    qsort(times, n, sizeof(uint64_t), compare_uint64);

    // Basic statistics
    uint64_t min = times[0];
    uint64_t max = times[n-1];
    uint64_t median = times[n/2];

    // Mean and stddev
    double sum = 0;
    for (int i = 0; i < n; i++) {
        sum += times[i];
    }
    double mean = sum / n;

    double variance = 0;
    for (int i = 0; i < n; i++) {
        double diff = times[i] - mean;
        variance += diff * diff;
    }
    double stddev = sqrt(variance / (n - 1));

    // 95% confidence interval
    double ci = 1.96 * stddev / sqrt(n);

    printf("Median: %lu cycles\n", median);
    printf("Mean: %.1f cycles (stddev: %.1f)\n", mean, stddev);
    printf("95%% CI: [%.1f, %.1f]\n", mean - ci, mean + ci);
    printf("Range: [%lu, %lu]\n", min, max);
}
```

## 第五步：Variance 太大怎麼辦？

如果你的 coefficient of variation (CV = stddev / mean) 超過 5%，結果可能不可信。

### 診斷步驟

```text
1. 檢查環境
   - CPU frequency 有沒有變動？
   - 有沒有背景程序在跑？
   - 是不是發生了 thermal throttling？

2. 檢查程式
   - 有沒有動態記憶體分配？(malloc/free 變異大)
   - 有沒有 I/O 操作？
   - 有沒有系統呼叫？

3. 檢查測量方法
   - Timer resolution 夠嗎？
   - 有沒有 timer wrap-around？
```

### 減少 variance 的技巧

```c
// 1. 使用 inline assembly barrier 防止編譯器重排
#define COMPILER_BARRIER() asm volatile("" ::: "memory")

// 2. 使用 CPU cycle counter 而非 wall clock
static inline uint64_t rdtsc(void) {
    uint32_t lo, hi;
    asm volatile("rdtscp" : "=a"(lo), "=d"(hi) :: "rcx");
    return ((uint64_t)hi << 32) | lo;
}

// 3. Pin thread to specific CPU
cpu_set_t cpuset;
CPU_ZERO(&cpuset);
CPU_SET(2, &cpuset);  // Use CPU 2
pthread_setaffinity_np(pthread_self(), sizeof(cpuset), &cpuset);
```

## 第六步：公平比較

比較兩個系統或演算法時，必須確保「其他條件相同」。

### 常見的不公平比較

| 陷阱 | 問題 |
| ---- | ---- |
| 不同編譯器 | GCC vs Clang 優化不同 |
| 不同優化等級 | `-O0` vs `-O3` 差異巨大 |
| 不同資料大小 | 小資料 fit in cache，大資料不會 |
| 不同硬體 | 比較不同 CPU 需要標準化 |
| 不同 warm-up | 一個有 warm-up，一個沒有 |

### 正確做法

```bash
# 確保相同編譯環境
gcc --version  # 記錄版本
CFLAGS="-O3 -march=native"  # 相同優化選項

# 確保相同執行環境
uname -r       # 記錄 kernel 版本
cat /proc/cpuinfo | grep "model name"  # 記錄 CPU

# 確保相同測試資料
sha256sum test_data.bin  # 驗證資料完整性
```

## 第七步：記錄一切

你的報告應該讓另一個人能夠重現你的結果。

### 報告模板

```text
## 測試環境

### 硬體
- CPU: Intel Core i7-12700K @ 3.6 GHz (fixed, turbo disabled)
- Memory: 32 GB DDR5-4800
- Storage: Samsung 980 Pro NVMe

### 軟體
- OS: Ubuntu 22.04 LTS (kernel 6.5.0)
- Compiler: GCC 12.3.0
- Flags: -O3 -march=native -flto

### 環境設定
- CPU governor: performance
- Turbo boost: disabled
- Hyperthreading: disabled
- ASLR: disabled
- Isolated cores: 2-3

## 方法論
- Warm-up: 1,000 iterations
- Measured: 10,000 iterations
- Repetitions: 30 independent runs
- Statistics: median with 95% CI

## 結果

| Metric | Value | 95% CI |
|--------|-------|--------|
| Latency | 145 ns | ±8 ns |
| Throughput | 6.9 M ops/s | ±0.3 M |

## 重現步驟
git clone <repo> && cd benchmark
./setup_env.sh    # 設定環境
./run_benchmark.sh  # 執行測試
```

## The Anti-Patterns — 絕對不要做的事

### 1. Cherry-picking

```text
❌ 跑了 10 次，只報告最好的那次
✅ 報告所有結果的統計摘要
```

### 2. 隱藏 variance

```text
❌ 「快了 5%」(實際上 variance 是 20%)
✅ 「快了 5% ± 3%，統計上顯著」
```

### 3. 不公平基準

```text
❌ 比較自己優化過的程式 vs 對手的預設配置
✅ 兩邊都用預設配置，或都進行優化
```

### 4. 忽略冷啟動

```text
❌ 測量包含第一次執行（cache miss、page fault）
✅ 明確區分冷啟動和穩態效能
```

## Emily 的故事結局

我幫 Emily 重新設計了她的 benchmark：

1. **加入 warm-up**：1000 次 iteration
2. **增加樣本數**：從 1 次變成 30 次
3. **修正環境**：固定 CPU 頻率、關閉 turbo
4. **計算統計**：median、stddev、CI

新結果：

```text
舊結論：「新版本快 23%」

新結論：「新版本 median latency 降低 18%
        (95% CI: 15% - 21%)
        在 N=30 次測量中，所有結果一致
        效能提升統計上顯著 (p < 0.001)」
```

數字變小了，但更可信。

## Summary

**The Benchmarking Checklist**:

1. **Define clearly**: What metric, what scale, what unit
2. **Control environment**: Fixed frequency, isolated cores, minimal noise
3. **Warm up**: Don't measure cold start unless that's what you want
4. **Run enough times**: N ≥ 30 for serious work
5. **Report statistics**: Median, stddev, confidence interval
6. **Compare fairly**: Same environment, same workload, same methodology
7. **Document everything**: Make it reproducible

**The Golden Rule**:

> If someone cannot reproduce your benchmark results, your benchmark is worthless.

下一章，我們將討論在你有了正確的數據之後，如何系統性地進行效能優化。

