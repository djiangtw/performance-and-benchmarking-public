# 第六章：Memory Benchmarks

**Part II: 工具篇**

---

> "Memory is the new disk, and disk is the new tape."
> — Jim Gray

## 那個「O(1) 比 O(n) 慢」的下午

「這不可能。」

我盯著螢幕上的數字，確認我沒有看錯。我們的 hash table lookup（理論上 O(1)）比 linear search（O(n)）還慢。在一個只有 64 個元素的 array 上。

這是幾年前的事。當時我正在優化一個嵌入式系統的 lookup table。原本的實作是簡單的 linear search，我「改進」成 hash table，期待看到巨大的效能提升。

結果：

```text
Linear search (64 elements): 180 cycles
Hash table lookup:           340 cycles
```

Hash table 幾乎慢了一倍。

當時我很困惑。後來我學會了用 memory benchmark 來理解這種現象。問題不在演算法，而在 memory access pattern。

## Memory 才是現代系統的瓶頸

讓我們看一些數字。這是一個典型現代處理器的 memory hierarchy：

```text
Level        Size        Latency      Bandwidth
─────────────────────────────────────────────────
Register     ~1 KB       0 cycles     N/A
L1 Cache     32-64 KB    3-4 cycles   ~1 TB/s
L2 Cache     256-512 KB  10-14 cycles ~500 GB/s
L3 Cache     8-32 MB     30-50 cycles ~200 GB/s
DRAM         16-128 GB   100-300 cycles ~50 GB/s
─────────────────────────────────────────────────
```

從 L1 cache 到 DRAM，latency 差了將近 100 倍。這意味著：

- 一次 cache miss 可能浪費 100 個 CPU cycles
- 在這 100 cycles 裡，CPU 可以執行數百條指令
- 如果你的演算法 memory access pattern 不好，CPU 大部分時間都在等待 memory

回到我的 hash table 問題。Linear search 在 64 個連續元素上操作，全部在 L1 cache 裡。Hash table 的 access pattern 是隨機的，每次 lookup 可能 cache miss。

```text
Linear search: 64 × 3 cycles (L1 hit) = 192 cycles
Hash table:    1 hash + 1-2 random access × 150 cycles = 300+ cycles
```

這就是為什麼了解 memory 效能如此重要。

## LMbench：經典的 Memory Benchmark

LMbench 是 1990 年代 Larry McVoy 開發的 benchmark suite。雖然老舊，但它測量的基本概念仍然重要。

### Memory Latency 測量

LMbench 用 pointer chasing 來測量 memory latency：

```c
// Pointer chasing: 每個節點指向下一個（隨機位置）
struct node {
    struct node *next;
    char padding[STRIDE - sizeof(void*)];
};

// 測量 latency
void measure_latency(struct node *head, int count) {
    struct node *p = head;
    for (int i = 0; i < count; i++) {
        p = p->next;  // 每次都要等上一次完成
    }
}
```

這個技巧的關鍵是：每次 memory access 都依賴上一次的結果，所以 CPU 無法 prefetch 或 parallelize。這測量的是真正的 latency，不是 bandwidth。

### Memory Bandwidth 測量

Bandwidth 的測量方式不同：

```c
// Sequential read - 測量 bandwidth
void measure_bandwidth(char *buffer, size_t size) {
    volatile int sum = 0;
    for (size_t i = 0; i < size; i += 64) {  // 每個 cache line
        sum += buffer[i];
    }
}
```

這裡的 access 是連續的，CPU 可以 prefetch，我們測量的是系統能多快「餵飽」CPU。

## STREAM Benchmark

STREAM 是 John McCalpin 開發的 memory bandwidth benchmark，專門測量 sustained memory bandwidth。

### 四個核心測試

```c
// STREAM 的四個操作
// 假設 a, b, c 是大 array，scalar 是常數

// 1. Copy: c = a
for (int i = 0; i < N; i++)
    c[i] = a[i];

// 2. Scale: b = scalar * c  
for (int i = 0; i < N; i++)
    b[i] = scalar * c[i];

// 3. Add: c = a + b
for (int i = 0; i < N; i++)
    c[i] = a[i] + b[i];

// 4. Triad: a = b + scalar * c
for (int i = 0; i < N; i++)
    a[i] = b[i] + scalar * c[i];
```

### 為什麼是這四個？

每個操作測量不同的 memory access pattern：

| Operation | Reads | Writes | Bytes/Element |
|-----------|-------|--------|---------------|
| Copy      | 1     | 1      | 16 (read 8 + write 8) |
| Scale     | 1     | 1      | 16 |
| Add       | 2     | 1      | 24 |
| Triad     | 2     | 1      | 24 |

Triad 是最常被引用的，因為它代表了典型科學計算的 memory access pattern。

### 執行 STREAM

```bash
# 編譯（需要大 array 避免 cache）
gcc -O3 -fopenmp -DSTREAM_ARRAY_SIZE=100000000 stream.c -o stream

# 執行
./stream
```

典型輸出：

```text
Function    Best Rate MB/s  Avg time     Min time     Max time
Copy:           45000.0     0.035556     0.035556     0.035556
Scale:          44500.0     0.035955     0.035955     0.035956
Add:            48000.0     0.050000     0.050000     0.050001
Triad:          47500.0     0.050526     0.050526     0.050527
```

## Pointer Chasing：測量真正的 Latency

STREAM 測量 bandwidth，但有時候你需要知道 latency。Pointer chasing 是標準方法。

### 基本原理

```c
// 建立一個隨機連結的 array
void setup_pointer_chase(void **array, size_t count) {
    // 先順序初始化
    for (size_t i = 0; i < count - 1; i++) {
        array[i] = &array[i + 1];
    }
    array[count - 1] = &array[0];

    // 然後 shuffle（Fisher-Yates）
    for (size_t i = count - 1; i > 0; i--) {
        size_t j = rand() % (i + 1);
        void *temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
}

// 測量
uint64_t measure_latency(void **array, size_t iterations) {
    void **p = array;
    uint64_t start = rdtsc();

    for (size_t i = 0; i < iterations; i++) {
        p = (void **)*p;  // 依賴上一次的結果
    }

    uint64_t end = rdtsc();

    // 防止被優化掉
    volatile void *sink = p;
    (void)sink;

    return (end - start) / iterations;
}
```

### 為什麼要 Shuffle？

如果不 shuffle，access pattern 是 sequential 的，CPU prefetcher 會預先載入下一個位置。Shuffle 之後，access 是隨機的，每次都是真正的 memory access。

### 測量不同大小的 Working Set

```c
// 測量 L1, L2, L3, DRAM latency
size_t sizes[] = {
    8 * 1024,        // 8 KB - 應該在 L1
    64 * 1024,       // 64 KB - 可能在 L2
    512 * 1024,      // 512 KB - 應該在 L2/L3
    4 * 1024 * 1024, // 4 MB - 應該在 L3
    64 * 1024 * 1024 // 64 MB - 應該在 DRAM
};

for (int i = 0; i < 5; i++) {
    size_t count = sizes[i] / sizeof(void*);
    void **array = malloc(sizes[i]);
    setup_pointer_chase(array, count);

    uint64_t latency = measure_latency(array, 10000000);
    printf("%8zu KB: %3lu cycles\n", sizes[i] / 1024, latency);

    free(array);
}
```

典型結果：

```text
Working Set    Latency
      8 KB:    4 cycles   (L1)
     64 KB:   12 cycles   (L2)
    512 KB:   35 cycles   (L3)
   4096 KB:   45 cycles   (L3)
  65536 KB:  150 cycles   (DRAM)
```

這就是 memory hierarchy 的視覺化。你可以清楚看到每一層的 latency 差異。

## TLB 的影響

Memory access 不只受 cache 影響，還有 TLB (Translation Lookaside Buffer)。

### TLB 是什麼

現代系統用 virtual memory，每次 memory access 都需要 address translation。TLB 是 page table 的 cache：

```text
Virtual Address → TLB lookup → Physical Address → Cache/Memory
                     ↓
                 TLB miss?
                     ↓
              Page table walk
              (很慢，可能需要多次 memory access)
```

### 測量 TLB 的影響

```c
// 每隔一個 page 存取一次
#define PAGE_SIZE 4096

void measure_tlb(char *buffer, size_t pages) {
    volatile int sum = 0;
    for (size_t i = 0; i < pages; i++) {
        sum += buffer[i * PAGE_SIZE];  // 每個 page 一次
    }
}
```

如果 `pages` 超過 TLB entries 數量，你會開始看到 TLB miss 的成本。

典型結果：

```text
Pages accessed    Latency per access
         16:      4 cycles    (TLB hit)
         64:      4 cycles    (TLB hit)
        256:      5 cycles    (開始有 TLB miss)
       1024:     25 cycles    (大量 TLB miss)
       4096:     35 cycles    (TLB thrashing)
```

### Huge Pages

一個解決 TLB 問題的方法是使用 huge pages（2MB 或 1GB）：

```bash
# 檢查 huge pages
cat /proc/meminfo | grep Huge

# 分配 huge pages
echo 100 | sudo tee /proc/sys/vm/nr_hugepages

# 在程式中使用
#include <sys/mman.h>
void *ptr = mmap(NULL, size, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB, -1, 0);
```

使用 2MB huge pages，你只需要 1/512 的 TLB entries 來覆蓋相同的記憶體範圍。

## 實作一個簡單的 Memory Benchmark

結合以上概念，這是一個完整的 memory benchmark：

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <time.h>

// 取得高精度時間（nanoseconds）
static inline uint64_t get_ns(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1000000000ULL + ts.tv_nsec;
}

// Sequential read bandwidth
double measure_seq_bandwidth(char *buf, size_t size, int iterations) {
    volatile int sum = 0;
    uint64_t start = get_ns();

    for (int iter = 0; iter < iterations; iter++) {
        for (size_t i = 0; i < size; i += 64) {
            sum += buf[i];
        }
    }

    uint64_t elapsed = get_ns() - start;
    double seconds = elapsed / 1e9;
    double bytes = (double)size * iterations;
    return bytes / seconds / 1e9;  // GB/s
}

// Random access latency (pointer chasing)
double measure_random_latency(void **array, size_t count, size_t iterations) {
    void **p = array;
    uint64_t start = get_ns();

    for (size_t i = 0; i < iterations; i++) {
        p = (void **)*p;
    }

    uint64_t elapsed = get_ns() - start;
    volatile void *sink = p;  // 防止優化
    (void)sink;

    return (double)elapsed / iterations;  // ns per access
}

int main(void) {
    printf("=== Memory Benchmark ===\n\n");

    // Bandwidth test
    printf("Sequential Read Bandwidth:\n");
    size_t bw_sizes[] = {32*1024, 256*1024, 4*1024*1024, 64*1024*1024};
    for (int i = 0; i < 4; i++) {
        char *buf = malloc(bw_sizes[i]);
        memset(buf, 1, bw_sizes[i]);
        double bw = measure_seq_bandwidth(buf, bw_sizes[i], 100);
        printf("  %8zu KB: %.2f GB/s\n", bw_sizes[i]/1024, bw);
        free(buf);
    }

    // Latency test
    printf("\nRandom Access Latency:\n");
    size_t lat_sizes[] = {8*1024, 64*1024, 512*1024, 4*1024*1024, 64*1024*1024};
    for (int i = 0; i < 5; i++) {
        size_t count = lat_sizes[i] / sizeof(void*);
        void **array = malloc(lat_sizes[i]);

        // Setup pointer chase (simplified - not truly random)
        for (size_t j = 0; j < count; j++) {
            array[j] = &array[(j + 127) % count];  // 跳躍存取
        }

        double latency = measure_random_latency(array, count, 10000000);
        printf("  %8zu KB: %.1f ns\n", lat_sizes[i]/1024, latency);
        free(array);
    }

    return 0;
}
```

## 常見陷阱

### 陷阱 1: Array 太小

如果你的 test array 完全在 L1 cache，你測量的不是 memory 效能：

```c
// Bad: 只測量 L1 cache
char buffer[4096];
measure_bandwidth(buffer, 4096);

// Good: 確保超過 cache 大小
char *buffer = malloc(100 * 1024 * 1024);  // 100 MB
measure_bandwidth(buffer, 100 * 1024 * 1024);
```

### 陷阱 2: 編譯器優化

編譯器可能把你的 memory access 優化掉：

```c
// Bad: 編譯器可能優化掉
int sum = 0;
for (int i = 0; i < N; i++) {
    sum += array[i];
}

// Good: 用 volatile 防止優化
volatile int sum = 0;
for (int i = 0; i < N; i++) {
    sum += array[i];
}
```

### 陷阱 3: 沒有考慮 Prefetcher

現代 CPU 的 prefetcher 很聰明。Sequential access 會被 prefetch，latency 會比較低：

```c
// 這會被 prefetch，不是真正的 memory latency
for (int i = 0; i < N; i++) {
    sum += array[i];
}

// 用 pointer chasing 測量真正的 latency
p = *p;  // 每次都要等上一次完成
```

### 陷阱 4: NUMA 效應

在多 socket 系統上，memory 位置很重要：

```bash
# 檢查 NUMA topology
numactl --hardware

# 綁定到特定 node
numactl --cpunodebind=0 --membind=0 ./benchmark
```

## 回到那個 Hash Table

現在讓我們用這些知識重新分析我的 hash table 問題。

**Linear search (64 elements)**：

- Array 大小: 64 × 8 bytes = 512 bytes
- 完全在 L1 cache
- Sequential access，prefetcher 有效
- 每次比較: ~3 cycles
- 平均查找 32 次: 32 × 3 = 96 cycles
- 加上一些 overhead: ~180 cycles ✓

**Hash table lookup**：

- Hash 計算: ~20 cycles
- Bucket access: 可能 cache miss，~100 cycles
- 如果有 collision，再一次 random access
- 總計: ~200-400 cycles ✓

**教訓**：在小數據集上，cache-friendly 的簡單演算法往往比「聰明」的演算法更快。

## Summary

Memory 效能往往是現代系統的瓶頸：

**Memory Hierarchy**

- L1 → L2 → L3 → DRAM，latency 可差 100 倍
- 了解你的 working set 在哪一層很重要

**Benchmark 工具**

- LMbench: 經典的 latency 和 bandwidth 測量
- STREAM: 標準的 bandwidth benchmark
- Pointer chasing: 測量真正的 random access latency

**測量技巧**

- 用夠大的 array 避免只測 cache
- 用 volatile 防止編譯器優化
- 用 pointer chasing 測量 latency
- 考慮 TLB 和 NUMA 效應

**實務建議**

- 在小數據集上，cache locality 比 Big-O 更重要
- 隨機 access 比 sequential access 慢 10-100 倍
- 先 profile 再優化，別猜

