# 第十八章：Memory Allocators

**Part V: 平行化與低階優化篇**

---

> "Memory allocation is the dark matter of performance."
> — Anonymous

## 不是免費的 malloc

一家高頻交易公司正在除錯神秘的延遲尖峰。他們的程式碼很緊湊——沒有不必要的複製，沒有阻塞 I/O，演算法經過仔細調校。然而每隔幾秒，一筆交易就會比預期慢 10 倍。

罪魁禍首：`malloc`。在大量配置負載下，預設的 glibc allocator 偶爾需要透過 `mmap` 向 kernel 請求記憶體，造成 50-100 μs 的停頓。在微秒很重要的系統中，這是災難性的。

切換到帶有預熱 arena 的 jemalloc 完全消除了尖峰。**最快的配置是你不做的配置——但當你必須配置時，allocator 非常重要。**

## malloc 如何運作

### 配置問題

記憶體配置看起來很簡單：給我 N bytes，回傳一個指標。但 allocator 必須解決幾個困難問題：

1. **速度**：配置應該是 O(1) 或接近
2. **碎片化**：避免在間隙上浪費記憶體
3. **執行緒安全**：多個執行緒同時配置
4. **Cache 效率**：將相關配置放在一起

### 傳統 malloc (glibc ptmalloc2)

```text
Heap 結構：
┌─────────────────────────────────────────────────┐
│ Chunk │ Chunk │ Free │ Chunk │ Free │ Chunk │...│
│  16B  │  32B  │ 64B  │ 128B  │ 48B  │  24B  │   │
└─────────────────────────────────────────────────┘
         ↑
    Free list 將 free chunk 連結在一起
```

**Free list**：釋放的記憶體被連結在一起。配置時搜尋合適的 chunk。

**Coalescing**：相鄰的 free chunk 被合併以減少碎片化。

**Size classes**：小配置使用固定大小的 bin（16, 32, 48, 64... bytes）。

### 系統呼叫開銷

```text
User Space:              Kernel Space:
┌──────────────┐         ┌──────────────┐
│   malloc()   │ ──brk──→│ 擴展 heap    │  (小配置)
│              │         │              │
│   malloc()   │ ─mmap──→│ 映射 pages   │  (大配置, >128KB)
│              │         │              │
│   free()     │ ─munmap→│ 取消映射     │  (大釋放)
└──────────────┘         └──────────────┘
```

**問題**：系統呼叫很昂貴（1-10 μs）。好的 allocator 透過以下方式最小化它們：

- 快取釋放的記憶體以供重用
- 以大塊請求記憶體
- 延遲歸還給 OS

## 現代 Allocators

### jemalloc (Facebook/Meta)

最初為 FreeBSD 開發，現在廣泛使用（Firefox、Redis、Facebook 服務）。

**關鍵創新**：

- **Thread-local caches**：每個執行緒有自己的 cache，避免 lock 競爭
- **Arenas**：多個獨立的 heap 減少競爭
- **Size classes**：精心選擇以最小化內部碎片化
- **Huge page 支援**：減少大配置的 TLB miss

### tcmalloc (Google)

Google 的 thread-caching malloc，用於大多數 Google 服務。

**架構**：

```text
┌─────────────────────────────────────────────────┐
│ Thread 1 Cache │ Thread 2 Cache │ Thread N Cache│
└───────┬────────┴───────┬────────┴───────┬───────┘
        │                │                │
        └────────────────┼────────────────┘
                         ↓
              ┌─────────────────────┐
              │   Central Free List │
              └─────────────────────┘
                         ↓
              ┌─────────────────────┐
              │    Page Heap        │
              └─────────────────────┘
```

**小物件**（< 256KB）：從 thread-local cache 服務，無 locking。
**大物件**：從 central page heap 服務，有 locking。

### mimalloc (Microsoft)

Microsoft 的 allocator，設計用於最大效能。

**關鍵特性**：

- **Free list sharding**：每個 size class 多個 free list 減少競爭
- **Eager page reuse**：釋放的 page 立即可供重用
- **Segment-based**：記憶體組織在 segment 中以獲得更好的 locality

### 效能比較

| Allocator | 單執行緒 | 多執行緒 | 記憶體開銷 | 延遲一致性 |
|-----------|----------|----------|-----------|-----------|
| glibc ptmalloc2 | 基準 | 差（lock 競爭） | 中等 | 不穩定 |
| jemalloc | 1.1-1.3x | 2-5x | 低 | 良好 |
| tcmalloc | 1.1-1.2x | 2-4x | 低 | 良好 |
| mimalloc | 1.2-1.5x | 3-6x | 非常低 | 優秀 |

*相對於 glibc 在典型工作負載上的加速*

## 記憶體池和自訂 Allocators

當通用 allocator 不夠時：

### Object Pools

預配置固定數量的相同大小物件：

```cpp
template<typename T, size_t N>
class ObjectPool {
    std::array<T, N> storage;
    std::array<T*, N> free_list;
    size_t free_count = N;

public:
    T* allocate() {
        if (free_count == 0) return nullptr;
        return free_list[--free_count];
    }

    void deallocate(T* ptr) {
        free_list[free_count++] = ptr;
    }
};
```

**使用場景**：遊戲實體、網路連線、固定大小訊息。

### Arena/Bump Allocators

順序配置，一次全部釋放：

```cpp
class Arena {
    char* buffer;
    size_t offset = 0;
    size_t capacity;

public:
    void* allocate(size_t size) {
        size = align_up(size, 8);
        if (offset + size > capacity) return nullptr;
        void* ptr = buffer + offset;
        offset += size;
        return ptr;
    }

    void reset() { offset = 0; }  // 「釋放」所有東西
};
```

**使用場景**：每幀遊戲配置、請求範圍的 web server 資料、編譯器 pass。

### Stack Allocators

LIFO 配置模式：

```cpp
class StackAllocator {
    char* buffer;
    size_t offset = 0;

public:
    void* allocate(size_t size);
    void deallocate(void* ptr);  // 必須是最近的配置
};
```

## Benchmarking Allocators

### 方法論

1. **使用真實工作負載**：合成 benchmark 通常不反映真實模式
2. **測量延遲分布**：平均值不如 P99/P999 重要
3. **在競爭下測試**：單執行緒 benchmark 沒抓到重點
4. **監控記憶體使用**：快但吃記憶體不一定更好

### 工具

```bash
# heaptrack：配置 profiling
heaptrack ./program
heaptrack_gui heaptrack.program.*.gz

# Valgrind massif：Heap profiling
valgrind --tool=massif ./program
ms_print massif.out.*

# perf 用於配置相關事件
perf stat -e page-faults,minor-faults,major-faults ./program
```

### 切換 Allocators

大多數現代 allocator 可以透過 `LD_PRELOAD` 使用：

```bash
# 使用 jemalloc
LD_PRELOAD=/usr/lib/libjemalloc.so ./program

# 使用 tcmalloc
LD_PRELOAD=/usr/lib/libtcmalloc.so ./program

# 使用 mimalloc
LD_PRELOAD=/usr/lib/libmimalloc.so ./program
```

## 嵌入式和即時考量

### 確定性配置

即時系統需要**有界配置時間**。解決方案：

- **靜態配置**：在啟動時配置所有東西
- **Pool allocators**：固定大小 pool 有 O(1) 配置
- **TLSF**（Two-Level Segregated Fit）：O(1) 通用 allocator

### 記憶體預算

嵌入式系統有固定記憶體。策略：

- 預先計算最大記憶體需求
- 盡可能使用編譯時期配置
- 實作記憶體監控和警報

## Summary

- **預設 malloc 通常是瓶頸**，在多執行緒應用中
- **現代 allocators（jemalloc、tcmalloc、mimalloc）** 提供 2-6 倍更好的多執行緒效能
- **自訂 allocators**（pools、arenas）可以為特定模式提供 10-100 倍加速
- **切換前先測量**：Profile 配置模式以了解你的需求
- **考慮延遲，不只是吞吐量**：P99 延遲通常比平均值更重要
