# 第三章：測量方法論

**Part I: 基礎篇**

---

> "Not everything that can be counted counts, and not everything that counts can be counted."
> — William Bruce Cameron

## 兩個 Timer 的故事

那是一個看似簡單的任務：測量一個函數的執行時間。

我的同事 Lisa 用了 `gettimeofday()`：

```c
struct timeval start, end;
gettimeofday(&start, NULL);
do_something();
gettimeofday(&end, NULL);
long elapsed = (end.tv_sec - start.tv_sec) * 1000000 + 
               (end.tv_usec - start.tv_usec);
printf("Time: %ld μs\n", elapsed);
```

我用了 `clock_gettime(CLOCK_MONOTONIC)`：

```c
struct timespec start, end;
clock_gettime(CLOCK_MONOTONIC, &start);
do_something();
clock_gettime(CLOCK_MONOTONIC, &end);
long elapsed = (end.tv_sec - start.tv_sec) * 1000000000L + 
               (end.tv_nsec - start.tv_nsec);
printf("Time: %ld ns\n", elapsed);
```

我們測量同一個函數，但得到了不同的結果。

Lisa 的結果顯示函數執行時間在 1,000 到 1,200 微秒之間跳動。我的結果穩定在 1,050 微秒左右。

更奇怪的是，當系統管理員調整了 NTP（網路時間同步）之後，Lisa 的測量結果出現了一個「負數」— 函數結束時間比開始時間還早。

「這不可能，」她說，「時間不會倒流。」

但她用的 timer 確實可以「倒流」。

## Wall Clock vs Monotonic Clock

這是理解 timer 的第一課：**不是所有的 clock 都適合用來測量時間間隔。**

### Wall Clock（`gettimeofday`, `CLOCK_REALTIME`）

Wall clock 代表「現在是幾點」。它會被 NTP 調整、被使用者手動更改、被夏令時間影響。

```text
12:00:00.000  - 開始測量
12:00:01.000  - NTP 把時間調回 11:59:59.500
11:59:59.600  - 結束測量

Elapsed time = -0.4 秒（負數！）
```

Wall clock 適合用來記錄「這件事發生在什麼時候」，不適合用來測量「這件事花了多久」。

### Monotonic Clock（`CLOCK_MONOTONIC`）

Monotonic clock 保證**只會往前走**。它不會被 NTP 調整（或者只會用 slewing 方式微調，不會跳躍）。

```text
Monotonic: 1000.000 - 開始測量
Monotonic: 1001.050 - 結束測量

Elapsed time = 1.050 秒（永遠是正數）
```

**規則**：測量時間間隔，永遠用 monotonic clock。

## Timer 精度 vs Timer 解析度

另一個常見的混淆是精度（precision）和解析度（resolution）。

### 解析度：最小可測量單位

```c
struct timespec res;
clock_getres(CLOCK_MONOTONIC, &res);
printf("Resolution: %ld ns\n", res.tv_nsec);
// 通常輸出: 1 ns
```

這告訴你 timer 可以報告的最小單位是 1 奈秒。但這**不代表**你可以準確測量 1 奈秒的時間間隔。

### 精度：實際可信的測量

Timer 本身有 overhead。呼叫 `clock_gettime()` 需要時間：

```c
// 測量 timer overhead
struct timespec t1, t2;
clock_gettime(CLOCK_MONOTONIC, &t1);
clock_gettime(CLOCK_MONOTONIC, &t2);
printf("Timer overhead: %ld ns\n", 
       (t2.tv_sec - t1.tv_sec) * 1000000000L + t2.tv_nsec - t1.tv_nsec);
```

在我的系統上，這個 overhead 大約是 20-50 奈秒。這代表：

- 測量 1 微秒的事件：誤差 2-5%
- 測量 100 奈秒的事件：誤差 20-50%
- 測量 10 奈秒的事件：**完全不可信**

**規則**：你要測量的時間間隔至少要是 timer overhead 的 100 倍，才能得到 1% 以內的誤差。

## CPU Cycles：最精確的計時器

如果你需要測量非常短的時間間隔（幾十到幾百個 CPU cycles），可以直接讀取 CPU 的 cycle counter。

### x86: RDTSC

```c
#include <x86intrin.h>

uint64_t start = __rdtsc();
do_something_very_fast();
uint64_t end = __rdtsc();

printf("Cycles: %lu\n", end - start);
```

### ARM: CNTVCT_EL0

```c
uint64_t read_cycles(void) {
    uint64_t val;
    asm volatile("mrs %0, cntvct_el0" : "=r" (val));
    return val;
}
```

### RISC-V: rdcycle

```c
uint64_t read_cycles(void) {
    uint64_t val;
    asm volatile("rdcycle %0" : "=r" (val));
    return val;
}
```

**注意事項**：

1. **Out-of-order execution**: CPU 可能會重排指令。在 x86 上，用 `__rdtscp()` 或加入 memory barrier。
2. **Frequency scaling**: 如果 CPU 頻率改變，cycles 和 wall time 的對應關係也會改變。
3. **跨 core 不一致**: 不同的 CPU core 可能有不同的 cycle counter 值。確保測量在同一個 core 上完成。

## CPU Time vs Wall Time

另一個重要的區分是 CPU time 和 wall time。

### Wall Time

Wall time 是「真實世界」經過的時間。如果你的程式跑了 10 秒，wall time 就是 10 秒。

```c
clock_gettime(CLOCK_MONOTONIC, &start);
do_something();
clock_gettime(CLOCK_MONOTONIC, &end);
// 這是 wall time
```

### CPU Time

CPU time 是你的程式實際使用 CPU 的時間。如果你的程式有一半時間在等 I/O，CPU time 會比 wall time 少。

```c
clock_gettime(CLOCK_PROCESS_CPUTIME_ID, &start);
do_something();
clock_gettime(CLOCK_PROCESS_CPUTIME_ID, &end);
// 這是 CPU time
```

或者用 `getrusage()`：

```c
struct rusage usage;
getrusage(RUSAGE_SELF, &usage);
// usage.ru_utime: user CPU time
// usage.ru_stime: system CPU time
```

### 什麼時候用哪個？

| Scenario | 用什麼 |
|----------|--------|
| 使用者關心的延遲 | Wall time |
| I/O-bound workload | 兩個都看 |
| CPU-bound computation | CPU time |
| 找出 CPU 使用率 | CPU time / Wall time |

**例子**：你的程式 wall time 是 10 秒，CPU time 是 2 秒。

```text
CPU utilization = 2s / 10s = 20%
```

這表示你的程式有 80% 的時間在等待（I/O、lock、sleep）。優化 CPU 效率不會有太大幫助；你應該找出它在等什麼。

## 處理 Outliers

真實的 benchmark 數據會有 outliers — 極端的高值或低值。問題是：要不要把它們去掉？

### 為什麼會有 Outliers

1. **Interrupt**: 系統中斷打斷了你的程式
2. **Context switch**: OS 把你的程式換出去
3. **Page fault**: 第一次存取新頁面
4. **GC pause**: 如果你用的語言有 garbage collection
5. **Thermal throttling**: CPU 過熱降頻

### 兩種處理方式

**保守方式：保留所有數據**

如果你的目標是理解「真實世界」的行為，outliers 是真實的一部分。

```python
# 報告完整的 percentiles
p50 = np.percentile(data, 50)
p90 = np.percentile(data, 90)
p99 = np.percentile(data, 99)
p999 = np.percentile(data, 99.9)
```

這種方式常用於 latency SLA（「99% 的 request 在 10ms 內完成」）。

**激進方式：去除 outliers**

如果你的目標是理解「演算法」的效能，outliers 是雜訊。

```python
# 去除超過 3 個標準差的 outliers
mean = np.mean(data)
std = np.std(data)
filtered = [x for x in data if abs(x - mean) < 3 * std]
```

或者用更穩健的方法：

```python
# 用 IQR (Interquartile Range) 方法
q1 = np.percentile(data, 25)
q3 = np.percentile(data, 75)
iqr = q3 - q1
filtered = [x for x in data if q1 - 1.5*iqr <= x <= q3 + 1.5*iqr]
```

**我的建議**：兩個都做。報告 filtered 的結果作為主要數據，但也報告完整的 percentiles 讓讀者知道 outliers 的情況。

## 統計顯著性：你的改進是真的嗎？

你做了一個優化，before 是 1,000 μs，after 是 980 μs。這是 2% 的改進嗎？

不一定。這可能只是 noise。

### Hypothesis Testing

正式的做法是用 hypothesis testing：

1. **Null hypothesis (H0)**: 兩組數據沒有差異
2. **Alternative hypothesis (H1)**: 有差異
3. **跑 statistical test**（例如 t-test）
4. **看 p-value**：如果 p < 0.05，拒絕 H0

```python
from scipy import stats

before = [1000, 1020, 980, 1010, 990, ...]
after = [980, 970, 990, 960, 985, ...]

t_stat, p_value = stats.ttest_ind(before, after)
print(f"p-value: {p_value}")

if p_value < 0.05:
    print("Difference is statistically significant")
else:
    print("Difference might be noise")
```

### Effect Size

即使差異是「統計顯著」的，也不代表它是「重要」的。如果你跑了 10,000 次測試，0.1% 的差異也可能是「顯著」的。

Effect size 告訴你差異有多大：

```python
# Cohen's d
def cohens_d(before, after):
    pooled_std = np.sqrt((np.std(before)**2 + np.std(after)**2) / 2)
    return (np.mean(after) - np.mean(before)) / pooled_std

d = cohens_d(before, after)
# |d| < 0.2: 小
# 0.2 <= |d| < 0.8: 中
# |d| >= 0.8: 大
```

### Practical Significance

最後，問自己：這個改進對使用者有意義嗎？

- 從 1,000 μs 改進到 980 μs（2%）：可能沒人會注意
- 從 100 ms 改進到 50 ms（50%）：使用者會感受到
- 從 10 秒改進到 5 秒（50%）：使用者會很感謝你

**規則**：Statistical significance 是必要條件，但不是充分條件。你還需要 practical significance。

## Warm-up 再探

在 Chapter 1 我們提過 warm-up。這裡深入討論如何決定 warm-up 的次數。

### 視覺方法：畫圖

最直觀的方法是畫出每次 run 的時間：

```text
Run#  Time (μs)
1     5,234    **********************
2     3,891    ****************
3     2,456    **********
4     1,334    *****
5     1,256    *****
6     1,243    *****
7     1,238    *****
...
50    1,241    *****
```

你可以看到前 4 次是 warm-up，從第 5 次開始穩定。

### 自動方法：變異係數收斂

計算 running coefficient of variation (CV)，當它穩定下來時，就是 warm-up 結束：

```python
def find_warmup(times, threshold=0.05, window=10):
    """
    找到 warm-up 結束的位置。
    當 rolling CV 低於 threshold 時，認為已經穩定。
    """
    for i in range(window, len(times)):
        recent = times[i-window:i]
        cv = np.std(recent) / np.mean(recent)
        if cv < threshold:
            return i - window
    return len(times) // 2  # fallback
```

### 我的經驗法則

1. **CPU-bound computation**: 通常 3-5 次 warm-up 就夠了（JIT、cache warming）
2. **Memory-intensive workload**: 可能需要 10-20 次（page table、TLB）
3. **有 JIT 的語言**（Java、JavaScript）: 可能需要幾百到幾千次

**重要**：永遠驗證你的假設。畫圖看看，不要盲目相信經驗法則。

## 測量 Framework

把以上所有概念整合成一個簡單的 framework：

```c
#include <time.h>
#include <stdlib.h>
#include <stdio.h>
#include <math.h>

typedef struct {
    double *samples;
    size_t count;
    size_t capacity;
    double mean;
    double std;
    double median;
    double p95;
    double p99;
} BenchmarkResult;

double get_time_ns(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1e9 + ts.tv_nsec;
}

int compare_double(const void *a, const void *b) {
    double da = *(const double *)a;
    double db = *(const double *)b;
    return (da > db) - (da < db);
}

void analyze_result(BenchmarkResult *r) {
    // Sort for percentiles
    qsort(r->samples, r->count, sizeof(double), compare_double);

    // Mean
    double sum = 0;
    for (size_t i = 0; i < r->count; i++) {
        sum += r->samples[i];
    }
    r->mean = sum / r->count;

    // Standard deviation
    double sq_sum = 0;
    for (size_t i = 0; i < r->count; i++) {
        sq_sum += (r->samples[i] - r->mean) * (r->samples[i] - r->mean);
    }
    r->std = sqrt(sq_sum / r->count);

    // Percentiles
    r->median = r->samples[r->count / 2];
    r->p95 = r->samples[(size_t)(r->count * 0.95)];
    r->p99 = r->samples[(size_t)(r->count * 0.99)];
}

void print_result(BenchmarkResult *r, const char *name) {
    printf("%s:\n", name);
    printf("  Mean:   %.2f ns (σ = %.2f ns, CV = %.2f%%)\n",
           r->mean, r->std, (r->std / r->mean) * 100);
    printf("  Median: %.2f ns\n", r->median);
    printf("  P95:    %.2f ns\n", r->p95);
    printf("  P99:    %.2f ns\n", r->p99);
    printf("  N:      %zu\n", r->count);
}

// Usage example
#define WARMUP 100
#define RUNS 1000

void benchmark_example(void) {
    BenchmarkResult result;
    result.samples = malloc(RUNS * sizeof(double));
    result.count = RUNS;

    // Warm-up
    for (int i = 0; i < WARMUP; i++) {
        do_something();  // 丟掉結果
    }

    // Measurement
    for (int i = 0; i < RUNS; i++) {
        double start = get_time_ns();
        do_something();
        double end = get_time_ns();
        result.samples[i] = end - start;
    }

    analyze_result(&result);
    print_result(&result, "do_something()");

    free(result.samples);
}
```

## 回到 Lisa 的問題

還記得 Lisa 用 `gettimeofday()` 得到負數的故事嗎？

那天她學到了幾件事：

1. **用對的 timer**: `CLOCK_MONOTONIC` 不會因為 NTP 而倒退
2. **理解 timer overhead**: 不要試圖測量太短的時間間隔
3. **CPU time vs wall time**: 根據目的選擇

一週後，她寫了一個完整的 benchmark framework，成為了我們團隊的標準工具。

「原來 timer 這麼複雜，」她說。

「是的，」我說，「但一旦你理解了這些陷阱，你就能寫出任何人都可以信任的 benchmark。」

## Summary

正確的測量方法論是可靠 benchmarking 的核心。本章涵蓋了：

**Timer 選擇**
- 用 `CLOCK_MONOTONIC`，不要用 wall clock
- 理解 timer overhead，不要測量太短的時間
- 需要 cycle-level 精度時，用 CPU cycle counter

**CPU Time vs Wall Time**
- Wall time：使用者感受到的延遲
- CPU time：程式實際使用 CPU 的時間
- 兩者的比值告訴你 CPU utilization

**Outliers 處理**
- 保守方式：保留所有數據，報告 percentiles
- 激進方式：去除 outliers，但要說明方法
- 建議：兩個都做

**統計顯著性**
- 用 hypothesis testing 確認差異是真的
- 看 effect size 確認差異有多大
- 考慮 practical significance

**Warm-up**

- 丟掉前面不穩定的 runs
- 用視覺或自動方法決定 warm-up 次數
- 永遠驗證你的假設

