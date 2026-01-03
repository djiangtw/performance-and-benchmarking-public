# 第十六章：SIMD & Vectorization

**Part V: 平行化與低階優化篇**

---

> "The free lunch is over."
> — Herb Sutter

## 零成本的 10 倍加速

一家遊戲工作室正在優化他們的物理引擎。碰撞偵測程式碼乾淨、結構良好、演算法最優——但它消耗了 40% 的 frame time。一位資深工程師花了一個下午在內層迴圈加入 SIMD intrinsics。結果：**8 倍加速**，將碰撞偵測降到 5% 的 frame time。

沒有演算法改變。沒有架構重新設計。只是告訴 CPU 一次做 8 個操作而不是 1 個。

這就是 SIMD 的承諾：**對資料平行工作負載的大幅加速，通常只需最小的程式碼改動**。但它也是對齊要求、指令集變化和微妙正確性問題的雷區。

## 什麼是 SIMD？

**S**ingle **I**nstruction, **M**ultiple **D**ata：用一條指令處理多個資料元素。

```text
純量運算：
  A[0] + B[0] = C[0]
  A[1] + B[1] = C[1]
  A[2] + B[2] = C[2]
  A[3] + B[3] = C[3]
  → 4 條指令

SIMD 運算 (256-bit AVX)：
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │A[0]│A[1]│A[2]│A[3]│A[4]│A[5]│A[6]│A[7]│  (8 個 float)
  └────┴────┴────┴────┴────┴────┴────┴────┘
                    +
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │B[0]│B[1]│B[2]│B[3]│B[4]│B[5]│B[6]│B[7]│
  └────┴────┴────┴────┴────┴────┴────┴────┘
                    ↓
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │C[0]│C[1]│C[2]│C[3]│C[4]│C[5]│C[6]│C[7]│
  └────┴────┴────┴────┴────┴────┴────┴────┘
  → 1 條指令
```

### 理論 vs 實際加速

用 256-bit 暫存器處理 8 個 float，你可能期望 8 倍加速。現實更微妙：

| 因素 | 影響 |
|------|------|
| 記憶體頻寬 | 通常是瓶頸，不是計算 |
| 對齊開銷 | 未對齊載入較慢 |
| 餘數處理 | N 不能被向量寬度整除 |
| 暫存器壓力 | SIMD 暫存器有限 |
| 指令延遲 | 某些 SIMD 操作有較高延遲 |

**典型真實世界加速**：記憶體受限工作負載 2-6 倍，計算受限 4-8 倍。

## SIMD 指令集

### x86/x64 演進

| 世代 | 寬度 | 年份 | 主要特性 |
|------|------|------|----------|
| SSE | 128-bit | 1999 | 4x float |
| SSE2 | 128-bit | 2001 | 2x double, 整數操作 |
| AVX | 256-bit | 2011 | 8x float, 3 運算元 |
| AVX2 | 256-bit | 2013 | 256-bit 整數 |
| AVX-512 | 512-bit | 2017 | Masking, scatter/gather |

### ARM

- **NEON**：128-bit，在 ARM 上無處不在（手機、平板、M 系列 Mac）
- **SVE/SVE2**：Scalable Vector Extension（128-2048 bit），一次編寫到處執行

### RISC-V

- **RVV (Vector Extension)**：可變長度 VLEN（128-65536 bits），向量長度無關（VLA）程式設計模型。一套程式碼可以在不同硬體寬度上執行而無需重新編譯。

### 可攜性挑戰

為 AVX 寫的程式碼不能在 ARM 上執行。為 AVX-512 寫的程式碼不能在舊 x86 上執行。解決方案：

1. **執行時期分派**：偵測 CPU 特性，呼叫適當的實作
2. **可攜式函式庫**：Highway, XSIMD, std::simd (C++23)
3. **編譯器自動向量化**：讓編譯器處理

## 自動向量化

現代編譯器可以自動向量化簡單迴圈。這是**獲得 SIMD 好處的最簡單路徑**。

### 幫助編譯器

```cpp
// ✓ 容易向量化：簡單迴圈，無依賴
void add_arrays(float* a, float* b, float* c, int n) {
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}

// ✗ 難以向量化：潛在的 aliasing
void add_arrays_bad(float* a, float* b, float* c, int n) {
    // 編譯器不知道 a, b, c 是否重疊
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}

// ✓ 用 restrict (C) 或 __restrict (C++) 修復
void add_arrays_good(float* __restrict a,
                     float* __restrict b,
                     float* __restrict c, int n) {
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}
```

### 編譯器旗標

```bash
# GCC/Clang：啟用向量化
-O3 -march=native -ffast-math

# 檢查什麼被向量化了
-fopt-info-vec-optimized      # GCC：顯示成功的向量化
-fopt-info-vec-missed         # GCC：顯示失敗的嘗試
-Rpass=loop-vectorize         # Clang：顯示成功
-Rpass-missed=loop-vectorize  # Clang：顯示失敗
```

### 當自動向量化失敗時

常見阻礙：

- **指標 aliasing**：使用 `restrict`/`__restrict`
- **Loop-carried dependencies**：`a[i] = a[i-1] + 1` 無法平行化
- **迴圈中的函式呼叫**：除非被 inline
- **複雜控制流**：迴圈內的 `if` 語句
- **非連續存取**：跨步或間接索引

## 手動 SIMD 程式設計

當自動向量化不夠時，你有選擇：

### Intel Intrinsics 範例

```cpp
#include <immintrin.h>

void add_arrays_avx(float* a, float* b, float* c, int n) {
    int i = 0;
    // 一次處理 8 個 float
    for (; i + 7 < n; i += 8) {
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

### 用 Highway 的可攜式 SIMD

```cpp
#include "hwy/highway.h"

void add_arrays_highway(float* a, float* b, float* c, int n) {
    namespace hn = hwy::HWY_NAMESPACE;
    using D = hn::ScalableTag<float>;
    D d;

    for (int i = 0; i < n; i += hn::Lanes(d)) {
        auto va = hn::LoadU(d, a + i);
        auto vb = hn::LoadU(d, b + i);
        hn::StoreU(hn::Add(va, vb), d, c + i);
    }
}
```

Highway 自動使用目標平台可用的最佳 SIMD。

## 記憶體對齊

SIMD 效能對記憶體對齊敏感：

```cpp
// 對齊配置 (C++17)
float* data = static_cast<float*>(
    std::aligned_alloc(32, n * sizeof(float)));  // AVX 用 32-byte

// 對齊載入（較快）
__m256 v = _mm256_load_ps(aligned_ptr);   // 需要 32-byte 對齊

// 未對齊載入（任何地方都能用，稍慢）
__m256 v = _mm256_loadu_ps(any_ptr);
```

**經驗法則**：對齊到向量寬度（SSE 16 bytes，AVX 32，AVX-512 64）。

## 測量 SIMD 效能

### 驗證向量化發生了

```bash
# 檢查組合語言中的向量指令
objdump -d binary | grep -E 'vmov|vadd|vmul'  # AVX
objdump -d binary | grep -E 'movaps|addps'    # SSE
```

### Benchmark 方法論

1. **暖機**：第一次迭代可能有冷 cache/code 效應
2. **足夠大的 N**：小陣列可能看不出 SIMD 好處
3. **測量吞吐量**：每秒處理的元素數
4. **檢查記憶體頻寬**：如果記憶體受限，SIMD 幫不了

## 常見陷阱

### 1. 假設線性加速

8-wide SIMD ≠ 8 倍加速。記憶體頻寬、對齊和餘數處理都會減少收益。

### 2. 忽略水平操作

對向量求和需要「水平」操作，這些較慢：

```cpp
// AVX 中 8 個 float 的水平求和 - 多條指令
float hsum(__m256 v) {
    __m128 lo = _mm256_castps256_ps128(v);
    __m128 hi = _mm256_extractf128_ps(v, 1);
    lo = _mm_add_ps(lo, hi);
    // ... 更多 shuffle 和 add
}
```

### 3. AVX-512 頻率節流

在某些 Intel CPU 上，大量使用 AVX-512 會導致**頻率降低**（最多 20%）。更寬的操作可能無法補償較低的時脈速度。

### 4. 忘記純量餘數

當 N 不能被向量寬度整除時，你需要純量清理程式碼。

## Summary

- **SIMD 為資料平行工作負載提供 2-8 倍加速**
- **從自動向量化開始**：使用 `-O3 -march=native`，檢查編譯器輸出
- **幫助編譯器**：使用 `restrict`，避免 aliasing，保持迴圈簡單
- **需要時用手動 SIMD**：Intrinsics 獲得最大控制，可攜式函式庫用於跨平台
- **仔細測量**：驗證向量化發生了，考慮記憶體頻寬
