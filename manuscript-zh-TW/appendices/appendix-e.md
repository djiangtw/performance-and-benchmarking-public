# 附錄 E：練習題與解答

---

> "The best way to learn is by doing."
> — Richard Feynman

本附錄提供每章的實作練習，包含詳細的問題描述、解題方法和關鍵程式碼片段。

---

## Part I：基礎篇（第 1-4 章）

### 練習 1.1：陣列遍歷統計分析

**難度**：簡單 | **語言**：C

**問題**：執行簡單的陣列遍歷 100 次，計算統計指標以了解測量的變異性。

**目標**：

1. 使用 `clock_gettime(CLOCK_MONOTONIC)` 測量執行時間
2. 計算平均值、標準差和 95% 信賴區間
3. 使用變異係數（CV）評估結果穩定性

**關鍵程式碼**：

```c
#include <time.h>
#include <math.h>

#define ARRAY_SIZE (1024 * 1024)  // 1M 元素
#define NUM_RUNS 100

static inline uint64_t get_time_ns(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (uint64_t)ts.tv_sec * 1000000000ULL + ts.tv_nsec;
}

volatile int sink;  // 防止死碼消除

void traverse_array(int *arr, size_t size) {
    int sum = 0;
    for (size_t i = 0; i < size; i++) {
        sum += arr[i];
    }
    sink = sum;
}
```

**統計計算**：

```c
// 平均值
double mean = sum / NUM_RUNS;

// 標準差
double std_dev = sqrt(sq_diff_sum / (NUM_RUNS - 1));

// 95% 信賴區間（df=99 時 t 值約 1.984）
double margin = 1.984 * std_dev / sqrt(NUM_RUNS);

// 變異係數
double cv = (std_dev / mean) * 100.0;
```

**預期輸出**：

```text
Array size: 1048576 elements (4 MB)
Number of runs: 100

Results:
  Mean:              0.892 ms
  Std Dev:           0.045 ms
  95% CI:            [0.883, 0.901] ms
  CV (variability):  5.04%
```

**解讀**：

- CV < 5%：結果穩定
- CV 5-15%：有些波動，可接受
- CV > 15%：變異性高，需穩定環境

---

### 練習 2.2：計時器 Overhead 測量

**難度**：簡單 | **語言**：C

**問題**：連續呼叫 `clock_gettime` 1000 次，測量計時器本身的 overhead。

**目標**：

1. 了解計時器解析度限制
2. 確定最小可測量時間
3. 分析 overhead 分佈

**關鍵程式碼**：

```c
#define NUM_SAMPLES 1000

// 測量計時器 overhead
for (int i = 0; i < NUM_SAMPLES; i++) {
    uint64_t t1 = get_time_ns();
    uint64_t t2 = get_time_ns();
    overhead[i] = t2 - t1;
}

// 排序以計算百分位數
qsort(overhead, NUM_SAMPLES, sizeof(uint64_t), compare_uint64);
uint64_t p50 = overhead[NUM_SAMPLES / 2];
uint64_t p95 = overhead[(int)(NUM_SAMPLES * 0.95)];
```

**預期輸出**：

```text
Statistics (nanoseconds):
  Mean:    25.3 ns
  Std Dev: 8.2 ns
  Min:     18 ns
  Max:     156 ns

Percentiles:
  P50 (median): 23 ns
  P95:          42 ns
  P99:          78 ns
```

**實務意義**：對於 25ns 的計時器 overhead，應測量至少 2500ns（100 倍 overhead）的操作，誤差才會 < 1%。

---

### 練習 3.3：演算法比較的 T 檢定

**難度**：中等 | **語言**：C

**問題**：使用 Welch's t-test 判斷兩個演算法實作是否有統計顯著的效能差異。

**目標**：

1. 收集兩個演算法的 benchmark 樣本
2. 實作 Welch's t-test（處理不等變異數）
3. 解讀 p 值的顯著性

**關鍵程式碼**：

```c
// 演算法 A：簡單加總
void algo_a(int *arr, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += arr[i];
    }
    sink = sum;
}

// 演算法 B：展開加總（4x）
void algo_b(int *arr, int n) {
    int sum0 = 0, sum1 = 0, sum2 = 0, sum3 = 0;
    for (int i = 0; i <= n - 4; i += 4) {
        sum0 += arr[i];
        sum1 += arr[i + 1];
        sum2 += arr[i + 2];
        sum3 += arr[i + 3];
    }
    sink = sum0 + sum1 + sum2 + sum3;
}
```

**Welch's T-Test**：

```c
// t 統計量
double se = sqrt(var_a / na + var_b / nb);
double t = (mean_a - mean_b) / se;

// 自由度（Welch-Satterthwaite）
double df = (v1 + v2) * (v1 + v2) /
            (v1 * v1 / (na - 1) + v2 * v2 / (nb - 1));
```

**解讀**：

- p < 0.05：統計顯著差異
- p >= 0.05：無顯著差異（可能是雜訊）

---

### 練習 4.2：Box Plot 視覺化

**難度**：簡單 | **語言**：Python

**問題**：建立 box plot 來視覺化 benchmark 結果分佈並識別離群值。

**關鍵程式碼**：

```python
import matplotlib.pyplot as plt
import numpy as np

def create_boxplot(data_dict, title, ylabel):
    fig, ax = plt.subplots(figsize=(10, 6))

    labels = list(data_dict.keys())
    data = [data_dict[k] for k in labels]

    bp = ax.boxplot(data, labels=labels, patch_artist=True)

    # 著色
    colors = ['lightblue', 'lightgreen', 'lightyellow', 'lightcoral']
    for patch, color in zip(bp['boxes'], colors):
        patch.set_facecolor(color)

    ax.set_ylabel(ylabel)
    ax.set_title(title)
    ax.grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('boxplot.png', dpi=150)
```

**Box Plot 顯示內容**：

- 箱體：Q1 到 Q3（50% 的資料）
- 箱中線：中位數
- 鬚：距箱體邊緣 1.5×IQR
- 箱外的點：離群值

---

## Part II：Benchmark 工具篇（第 5-9 章）

### 練習 5.1：CoreMark 測試

**難度**：簡單 | **語言**：Shell

**問題**：使用不同編譯器優化等級建置並執行 CoreMark。

**關鍵程式碼**：

```bash
#!/bin/bash

git clone https://github.com/eembc/coremark.git
cd coremark

for opt in O0 O1 O2 O3 Ofast; do
    echo "=== Testing -$opt ==="
    make clean
    make PORT_DIR=linux XCFLAGS="-$opt"
    ./coremark.exe 2>&1 | grep -E "CoreMark|Iterations"
done
```

**預期結果**：

| 優化等級 | CoreMark 分數 | 提升比例 |
|----------|---------------|----------|
| -O0      | ~5,000        | 基準     |
| -O1      | ~15,000       | 3x       |
| -O2      | ~22,000       | 4.4x     |
| -O3      | ~24,000       | 4.8x     |
| -Ofast   | ~25,000       | 5x       |

---

### 練習 6.1：STREAM 記憶體頻寬分析

**難度**：簡單 | **語言**：C

**問題**：測量不同陣列大小的記憶體頻寬，觀察 cache 層級效應。

**關鍵程式碼**：

```c
// 變化陣列大小以命中不同 cache 層級
size_t sizes[] = {
    8 * 1024,        // 8 KB  - L1
    64 * 1024,       // 64 KB - L2
    512 * 1024,      // 512 KB - L3
    8 * 1024 * 1024, // 8 MB  - L3/DRAM
    64 * 1024 * 1024 // 64 MB - DRAM
};

for (int s = 0; s < 5; s++) {
    double *a = aligned_alloc(64, sizes[s]);
    double *b = aligned_alloc(64, sizes[s]);

    // STREAM Copy: b[i] = a[i]
    uint64_t start = get_time_ns();
    for (size_t i = 0; i < sizes[s] / sizeof(double); i++) {
        b[i] = a[i];
    }
    uint64_t elapsed = get_time_ns() - start;

    double bw = (2.0 * sizes[s]) / elapsed;  // GB/s
    printf("Size: %6zu KB, Bandwidth: %.2f GB/s\n",
           sizes[s] / 1024, bw);
}
```

---

### 練習 9.2：CPU Cycle Counter

**難度**：中等 | **語言**：C

**問題**：使用架構特定的 cycle counter 進行精確計時。

**關鍵程式碼（x86）**：

```c
#include <x86intrin.h>

static inline uint64_t rdtsc(void) {
    return __rdtsc();
}

// 更精確：RDTSCP 會序列化
static inline uint64_t rdtscp(void) {
    unsigned int aux;
    return __rdtscp(&aux);
}

// 使用方式
uint64_t start = rdtscp();
// ... 操作 ...
uint64_t end = rdtscp();
uint64_t cycles = end - start;
```

**關鍵程式碼（ARM）**：

```c
static inline uint64_t read_cycles(void) {
    uint64_t val;
    asm volatile("mrs %0, cntvct_el0" : "=r"(val));
    return val;
}
```

---

## Part III：分析理論篇（第 10-12 章）

### 練習 10.1：Roofline Model

**難度**：中等 | **語言**：Python

**問題**：為你的系統產生 roofline model 圖表。

**關鍵程式碼**：

```python
import matplotlib.pyplot as plt
import numpy as np

# 系統參數（需實測）
peak_flops = 100  # GFLOPS
peak_bw = 50      # GB/s

# 計算 ridge point
ridge_point = peak_flops / peak_bw  # FLOP/byte

# Operational intensity 範圍
oi = np.logspace(-2, 2, 100)

# Roofline
memory_bound = peak_bw * oi
compute_bound = np.full_like(oi, peak_flops)
roofline = np.minimum(memory_bound, compute_bound)

plt.figure(figsize=(10, 6))
plt.loglog(oi, roofline, 'b-', linewidth=2, label='Roofline')
plt.axvline(x=ridge_point, color='r', linestyle='--',
            label=f'Ridge Point ({ridge_point:.1f})')

plt.xlabel('Operational Intensity (FLOP/byte)')
plt.ylabel('Performance (GFLOPS)')
plt.title('Roofline Model')
plt.legend()
plt.grid(True, alpha=0.3)
plt.savefig('roofline.png', dpi=150)
```

---

### 練習 12.3：Branch Prediction 實驗

**難度**：中等 | **語言**：C

**問題**：比較排序與未排序陣列處理，觀察 branch prediction 效應。

**關鍵程式碼**：

```c
#define ARRAY_SIZE (32 * 1024)

// 測試排序與未排序資料
void process_array(int *arr, int n, int threshold) {
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (arr[i] < threshold) {  // 分支！
            count++;
        }
    }
    sink = count;
}

int main(void) {
    int *arr = malloc(ARRAY_SIZE * sizeof(int));

    // 填入隨機資料
    for (int i = 0; i < ARRAY_SIZE; i++) {
        arr[i] = rand() % 256;
    }

    // 測試未排序
    uint64_t start = rdtscp();
    for (int iter = 0; iter < 1000; iter++) {
        process_array(arr, ARRAY_SIZE, 128);
    }
    uint64_t unsorted_cycles = rdtscp() - start;

    // 排序陣列
    qsort(arr, ARRAY_SIZE, sizeof(int), compare_int);

    // 測試已排序
    start = rdtscp();
    for (int iter = 0; iter < 1000; iter++) {
        process_array(arr, ARRAY_SIZE, 128);
    }
    uint64_t sorted_cycles = rdtscp() - start;

    printf("Unsorted: %lu cycles\n", unsorted_cycles);
    printf("Sorted:   %lu cycles\n", sorted_cycles);
    printf("Speedup:  %.2fx\n",
           (double)unsorted_cycles / sorted_cycles);
}
```

**預期結果**：由於 branch prediction 較佳，排序陣列快 2-5 倍。

---

## Part IV：資料結構篇（第 13-15 章）

### 練習 13.1：Array vs Linked List

**難度**：簡單 | **語言**：C

**問題**：比較陣列與 linked list 的循序存取效能。

**關鍵程式碼**：

```c
// 陣列遍歷
void sum_array(int *arr, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += arr[i];
    }
    sink = sum;
}

// Linked list 遍歷
struct Node {
    int value;
    struct Node *next;
};

void sum_list(struct Node *head) {
    int sum = 0;
    while (head) {
        sum += head->value;
        head = head->next;
    }
    sink = sum;
}
```

**預期結果**：由於 cache-friendly 的循序存取，陣列快 5-20 倍。

---

### 練習 14.1：Hash Table vs Tree

**難度**：中等 | **語言**：C++

**問題**：比較 hash table 與 balanced tree 的查詢效能。

**關鍵程式碼**：

```cpp
#include <unordered_map>
#include <map>

void benchmark_hash(int n) {
    std::unordered_map<int, int> hash;
    for (int i = 0; i < n; i++) hash[i] = i;

    auto start = now();
    for (int i = 0; i < n; i++) {
        sink = hash[rand() % n];
    }
    auto elapsed = now() - start;
}

void benchmark_tree(int n) {
    std::map<int, int> tree;
    for (int i = 0; i < n; i++) tree[i] = i;

    auto start = now();
    for (int i = 0; i < n; i++) {
        sink = tree[rand() % n];
    }
    auto elapsed = now() - start;
}
```

**預期結果**：

- Hash：平均 O(1)，每次查詢約 50-100ns
- Tree：O(log n)，n=1M 時每次查詢約 200-500ns

---

### 練習 15.1：排序演算法比較

**難度**：中等 | **語言**：C++

**問題**：比較 quicksort、mergesort 和 heapsort 的效能。

**關鍵程式碼**：

```cpp
#include <algorithm>

void benchmark_sort(std::vector<int>& data,
                    void (*sort_fn)(int*, int*)) {
    auto start = now();
    sort_fn(data.data(), data.data() + data.size());
    auto elapsed = now() - start;
}

// 測試不同資料模式：
// 1. 隨機
// 2. 幾乎排序
// 3. 反向排序
// 4. 大量重複
```

---

## Part V：平行化篇（第 16-18 章）

### 練習 16.1：SIMD 向量加法

**難度**：進階 | **語言**：C

**問題**：使用 SIMD intrinsics 實作向量加法。

**關鍵程式碼（AVX2）**：

```c
#include <immintrin.h>

void vector_add_scalar(float *a, float *b, float *c, int n) {
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}

void vector_add_avx(float *a, float *b, float *c, int n) {
    int i;
    for (i = 0; i <= n - 8; i += 8) {
        __m256 va = _mm256_loadu_ps(&a[i]);
        __m256 vb = _mm256_loadu_ps(&b[i]);
        __m256 vc = _mm256_add_ps(va, vb);
        _mm256_storeu_ps(&c[i], vc);
    }
    // 處理餘數
    for (; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}
```

**預期加速**：float 4-8 倍，int8 8-16 倍。

---

### 練習 17.2：False Sharing 偵測

**難度**：進階 | **語言**：C

**問題**：展示並修復多執行緒程式中的 false sharing。

**關鍵程式碼**：

```c
// 不良：False sharing
struct Counter {
    int count;  // 4 bytes，多個 counter 在同一 cache line
};

struct Counter counters[NUM_THREADS];

// 良好：Padding 避免 false sharing
struct PaddedCounter {
    int count;
    char padding[60];  // Pad 到 64-byte cache line
};

struct PaddedCounter padded_counters[NUM_THREADS];

void *thread_func(void *arg) {
    int id = *(int*)arg;
    for (int i = 0; i < ITERATIONS; i++) {
        counters[id].count++;  // False sharing!
    }
    return NULL;
}
```

**預期結果**：多執行緒時，padded 版本快 5-10 倍。

---

## Part VI：嵌入式限制篇（第 19-22 章）

### 練習 19.1：Binary Footprint 分析

**難度**：中等 | **語言**：C/Shell

**問題**：分析二進位檔大小並識別最大貢獻者。

**關鍵程式碼**：

```bash
#!/bin/bash

# 使用不同選項編譯
gcc -Os -o prog_Os prog.c
gcc -O2 -o prog_O2 prog.c
gcc -O3 -o prog_O3 prog.c

# 大小比較
size prog_Os prog_O2 prog_O3

# Symbol 大小分析
nm --size-sort -S prog_Os | tail -20

# Section 細分
objdump -h prog_Os | grep -E "\.text|\.data|\.bss|\.rodata"
```

---

### 練習 21.1：Stack 使用量分析

**難度**：中等 | **語言**：C

**問題**：測量並分析函式 stack 使用量。

**關鍵程式碼**：

```bash
# 編譯時產生 stack 使用資訊
gcc -fstack-usage -O2 -c program.c

# 輸出：program.su 檔案
# 格式：function_name:line:col:size qualifier
```

```c
// GCC 擴展：執行時期 stack 檢查
void check_stack_usage(void) {
    void *sp;
    asm volatile("mov %%rsp, %0" : "=r"(sp));
    printf("Current SP: %p\n", sp);
}
```

---

## Part VII：AI/HPC 篇（第 23-29 章）

### 練習 26.1：CUDA 向量加法

**難度**：進階 | **語言**：CUDA

**問題**：在 GPU 上實作平行向量加法。

**關鍵程式碼**：

```cuda
__global__ void vector_add(float *a, float *b, float *c, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        c[idx] = a[idx] + b[idx];
    }
}

int main(void) {
    int n = 1 << 20;  // 1M 元素
    size_t bytes = n * sizeof(float);

    float *d_a, *d_b, *d_c;
    cudaMalloc(&d_a, bytes);
    cudaMalloc(&d_b, bytes);
    cudaMalloc(&d_c, bytes);

    int threads = 256;
    int blocks = (n + threads - 1) / threads;

    vector_add<<<blocks, threads>>>(d_a, d_b, d_c, n);
    cudaDeviceSynchronize();

    cudaFree(d_a); cudaFree(d_b); cudaFree(d_c);
    return 0;
}
```

---

### 練習 27.1：LLM 推論 Benchmark

**難度**：進階 | **語言**：Python

**問題**：測量 LLM 推論吞吐量和延遲。

**關鍵程式碼**：

```python
import torch
import time
from transformers import AutoModelForCausalLM, AutoTokenizer

def benchmark_inference(model, tokenizer, prompt, num_tokens=100):
    inputs = tokenizer(prompt, return_tensors="pt").to(model.device)

    # Warm up
    with torch.no_grad():
        model.generate(**inputs, max_new_tokens=10)

    # Benchmark
    torch.cuda.synchronize()
    start = time.perf_counter()

    with torch.no_grad():
        outputs = model.generate(**inputs, max_new_tokens=num_tokens)

    torch.cuda.synchronize()
    elapsed = time.perf_counter() - start

    tokens_generated = outputs.shape[1] - inputs['input_ids'].shape[1]
    throughput = tokens_generated / elapsed

    print(f"Tokens: {tokens_generated}")
    print(f"Time: {elapsed:.2f}s")
    print(f"Throughput: {throughput:.1f} tokens/s")
```

---

---

## 額外練習（無提供解答）

以下練習專為獨立探索設計。它們刻意保持開放性，以鼓勵更深入的研究。

### Part I：基礎篇

**練習 1.2：環境變異性研究**

在不同背景條件下於你的系統上執行相同的 benchmark：

- 在病毒掃描或系統備份期間
- 有開瀏覽器分頁 vs 關閉
- 使用電池 vs 插電（筆電）
- 剛開機 vs 使用數小時後

記錄每種條件引入多少測量變異性。你系統的「雜訊底線」是多少？

**練習 2.3：計時器比較**

比較你系統上不同計時方法的 overhead 和解析度：

- `clock_gettime(CLOCK_MONOTONIC)`
- `clock_gettime(CLOCK_MONOTONIC_RAW)`
- `gettimeofday()`
- `rdtsc/rdtscp`（x86）或 `cntvct_el0`（ARM）

哪一個最適合亞微秒測量？哪一個最具可移植性？

**練習 4.3：離群值調查**

拿一個會產生離群值的 benchmark。不要移除它們，而是調查：

- 離群值何時發生？（第一次執行？每 N 次執行？）
- 什麼系統事件與離群值相關？
- 你能預測離群值何時會發生嗎？

---

### Part II：Benchmark 工具篇

**練習 7.1：Geekbench 深入分析**

在你的系統上執行 Geekbench 6 並分析：

- 哪些子 benchmark 相對於參考值得分最高/最低？
- 你的單核到多核縮放與參考值相比如何？
- 執行 5 次——每個子 benchmark 的 CV 是多少？

**練習 8.1：SPEC CPU 代理**

在沒有 SPEC CPU 的情況下，使用開源替代品建立一個「代理 benchmark 套件」：

- 為 5 個 SPEC workload 找到開源替代品
- 測量與已發布的 SPEC 分數的相關性（如果有的話）
- 記錄你的代理方法的限制

**練習 9.3：自定義 Microbenchmark**

設計一個 microbenchmark 來測量特定 CPU 功能：

- L1 cache 延遲（不是頻寬）
- TLB miss 懲罰
- Memory prefetcher 效果

該 benchmark 必須將該功能與其他效應隔離。

---

### Part III：分析理論篇

**練習 10.2：你的應用程式的 Roofline 位置**

拿一個你正在使用的計算密集型應用程式：

- 計算其理論 operational intensity
- 測量實際達到的 FLOPS
- 將其繪製在 roofline 上——它是 memory bound 還是 compute bound？
- 什麼優化最有幫助？

**練習 11.1：Amdahl's Law 現實檢驗**

Profile 一個真實應用程式並識別：

- 串列部分（無法平行化的程式碼）
- 計算使用 4、8、16 核心的理論加速
- 測量實際加速
- 解釋理論與實際之間的差距

**練習 12.4：Prefetch 模式探索**

實驗不同的記憶體存取模式：

- 順向循序
- 反向循序
- Stride-2、Stride-4、Stride-8 等
- 隨機

在什麼 stride 時硬體 prefetcher 停止有幫助？這在不同 CPU 世代間有何變化？

---

### Part IV：資料結構篇

**練習 13.2：Cache-Oblivious vs Cache-Aware**

用兩種方式實作矩陣轉置：

- Naive（逐行）
- Cache-oblivious（遞迴）
- Cache-aware（分塊，針對你的 L1 調整）

比較不同矩陣大小的效能。在什麼大小時分塊開始重要？

**練習 14.2：真實世界的 Hash Table Benchmarking**

用實際 workload 比較 hash table 實作：

- 不同長度的字串 key（5-100 字元）
- 混合讀寫（90/10、50/50、10/90）
- 有和沒有刪除操作
- 測量記憶體 overhead，不只是速度

**練習 15.2：Sorting 在壓力下的穩定性**

用對抗性輸入 benchmark 排序演算法：

- Quicksort killer 序列
- 觸發每個演算法最差情況的資料
- 測量不只是平均情況，還有實際的最差情況

---

### Part V：平行化篇

**練習 16.2：Auto-vectorization 調查**

拿一個應該要向量化的迴圈：

- 用 `-O3 -march=native` 編譯並檢查是否向量化
- 如果沒有，找出什麼阻止了向量化
- 不使用 intrinsics 修復問題
- 測量加速

**練習 17.3：Lock-Free vs Locking**

用三種方式實作併發計數器：

- Mutex 保護
- Spinlock
- Atomic（lock-free）

測量不同執行緒數量（1、2、4、8、16、32）的吞吐量。在什麼點每種方法開始崩潰？

**練習 18.1：OpenMP Scheduling 實驗**

拿一個每次迭代工作量不同的平行迴圈。比較：

- static scheduling
- dynamic scheduling（chunk=1、10、100）
- guided scheduling

最佳 scheduling 如何取決於工作分佈和迭代次數？

---

### Part VI：嵌入式限制篇

**練習 20.1：電源狀態特徵化**

如果你有一塊可以測量功耗的嵌入式板子：

- 測量不同睡眠狀態的功耗
- 測量從每個狀態喚醒的延遲
- 計算每個狀態的損益平衡時間
- 為週期性 workload 設計一個睡眠策略

**練習 21.2：Stack High-Water Mark**

實作一個 stack painting 技術：

- 在啟動時用已知模式填充 stack
- 在各種負載下執行你的應用程式
- 檢查有多少模式被覆寫
- 報告 peak stack 使用量

**練習 22.1：記憶體受限的演算法設計**

拿一個需要 O(n) 輔助空間的演算法。修改它以在 O(1) 空間執行：

- 時間懲罰是多少？
- 是否有時間-空間 trade-off 曲線？
- 在什麼記憶體預算下 in-place 版本變得更快？

---

### Part VII：AI/HPC 篇

**練習 23.1：重要的指標**

Profile 一個 AI inference workload 並報告：

- 達到的 FLOPS vs 理論 peak
- 達到的記憶體頻寬 vs 理論 peak
- 哪個是瓶頸？
- 什麼指標最能預測使用者感知的效能？

**練習 24.1：MLPerf 結果分析**

下載特定 benchmark 的 MLPerf 結果：

- 繪製各提交的效能 vs 功耗
- 識別 Pareto frontier
- 什麼硬體特性預測在 frontier 上的位置？

**練習 25.1：HPCG vs HPL 相關性**

使用 TOP500 和 HPCG 排名的已發布資料：

- 繪製相同系統的 HPCG 效率 vs HPL 效率
- 相關性是多少？
- 你能識別在一個 benchmark 中是離群值但在另一個不是的系統嗎？

**練習 28.1：ML Compiler 比較**

拿一個模型（例如 ResNet-50）並用以下方式編譯：

- PyTorch（eager mode）
- TorchScript
- ONNX Runtime
- TensorRT（如果有 NVIDIA GPU）
- TVM with auto-tuning

報告延遲、吞吐量和編譯時間。哪個最適合你的使用案例？

**練習 29.1：量化影響研究**

拿一個模型並量化到 INT8：

- 測量在你的驗證集上的準確度下降
- 測量在你的目標硬體上的加速
- 嘗試 quantization-aware training——是否有幫助？
- 找出準確度-速度的 Pareto frontier

---

### 挑戰問題

這些是開放式的研究級問題：

**挑戰 1：完美的 Benchmark**

設計一個 benchmark：

- 執行時間少於 10 秒
- 在一般硬體上 CV < 1%
- 與「真實應用程式」效能相關（定義這個）
- 抵抗投機取巧/過度優化

記錄你的設計決策和 trade-offs。

**挑戰 2：自動瓶頸偵測**

建立一個工具：

- 接受任何程式作為輸入
- 自動 profile 它
- 識別前 3 個效能瓶頸
- 建議具體的優化

在 5 個不同的程式上測試它。它多常是對的？

**挑戰 3：效能回歸偵測**

設計一個 CI/CD 效能測試系統：

- 可靠地偵測 2% 的回歸
- 最小化 false positives
- 執行時間少於 5 分鐘
- 在雜訊較多的雲端 VM 上運作

需要的最少執行次數是多少？什麼統計檢定最有效？

---

## 總結

### 練習難度指南

| 等級 | 練習 | 先備知識 |
|------|------|----------|
| 簡單 | 1.1, 2.2, 4.2, 5.1, 6.1, 13.1 | 基礎 C、Python |
| 中等 | 3.3, 7.1-9.2, 10.1-15.1, 18-22, 29 | 統計、Linux 工具 |
| 進階 | 16.1, 17.2, 26.1-28.1, 30-34 | SIMD、CUDA、ML |
| 開放式 | 額外練習 | 不定 |

### 核心要點

1. **Always measure**：絕不假設效能特性
2. **Statistics matter**：單一測量沒有意義
3. **Understand variance**：CV 告訴你結果是否穩定
4. **Hardware awareness**：Cache、branch prediction、memory 都很重要
5. **Reproducibility**：記錄環境、自動化測試
