# 第二十六章：GPU Benchmarking

**Part VII: AI/HPC 篇**

---

> "The GPU is the new CPU."
> — Jensen Huang

## 當一切看起來都不對

Carlos 做了八年的 CPU 效能工程師。當他的公司轉向 AI 時，他被指派優化訓練基礎設施。「GPU 能有多不一樣？」他想。「Cores 就是 cores。Memory 就是 memory。」

他的第一次 profiling session 讓他謙卑了。

他習慣性地跑 Intel VTune——幾乎沒有顯示任何有用的資料。他試了 perf——GPU 是看不見的。他看了 nvidia-smi，看到「GPU Utilization: 73%」。這是好還是壞？另外 27% 在做什麼？

當 Carlos 終於讓 Nsight Compute 跑起來時，那些指標完全陌生。「SM Occupancy: 42%。」「Warp Stall: Memory。」「L2 Hit Rate: 31%。」沒有任何東西對應到他建立在 branch prediction、instruction-level parallelism 和 cache hierarchies 上的心智模型。

「我感覺像從零開始，」他告訴他的新隊友 Wei，一位 GPU 專家。

「某種程度上確實是，」Wei 承認。「但好消息是，基礎知識是可以轉移的。你仍然關心記憶體存取模式、指令吞吐量和利用率。只是一切都放大了 1000 倍，而且詞彙不一樣。」

這一章會幫助你完成這個過渡。

---

## 為什麼 GPU Profiling 不一樣

GPU 效能分析與 CPU 分析有三個根本性的不同：

**1. 前所未有規模的平行度**

當 Carlos 做 CPU 時，「高平行度」意味著 32 個 cores 上的 64 個 threads。像 NVIDIA H100 這樣的 GPU 同時運行超過 270,000 個 threads。在 64-thread 規模有效的優化策略——仔細的負載平衡、避免競爭——在 270,000-thread 規模變得更關鍵也更難推理。

| 系統 | 平行單元 | Threads | 比例 |
|-----|---------|---------|------|
| Xeon 8490H | 60 cores | 120 threads | 1x |
| H100 SXM5 | 132 SMs | 270,336 threads | 2,250x |

**2. 記憶體頻寬主導**

CPU 設計用於低延遲存取少量資料。GPU 設計用於高頻寬存取大量資料。H100 可以維持 3 TB/s 記憶體頻寬——比高階 CPU 高 30 倍。但這個頻寬是由所有 270,000 個 threads 共享的，所以每個 thread 的頻寬實際上*更低*。

**3. 不同的執行模型**

CPU 獨立執行 threads。GPU 以稱為 *warps*（NVIDIA）或 *wavefronts*（AMD）的群組執行 threads。一個 warp 中的所有 32 個 threads 同時執行相同的指令。當 threads 發散（不同的分支）時，效能崩潰。

### 記憶體階層

```text
GPU 記憶體階層：

┌─────────────────────────────────────────────────────────┐
│                    HBM (80 GB)                          │
│                    ~3 TB/s                              │
├─────────────────────────────────────────────────────────┤
│                    L2 Cache (50 MB)                     │
│                    ~12 TB/s                             │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ Shared Mem  │  │ Shared Mem  │  │ Shared Mem  │ ... │
│  │  (228 KB)   │  │  (228 KB)   │  │  (228 KB)   │     │
│  │  ~20 TB/s   │  │  ~20 TB/s   │  │  ~20 TB/s   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Registers  │  │  Registers  │  │  Registers  │ ... │
│  │  (256 KB)   │  │  (256 KB)   │  │  (256 KB)   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### 執行模型

```text
CUDA 執行模型：

Grid
 └── Block (最多 1024 執行緒)
      └── Warp (32 執行緒，SIMT)
           └── Thread

關鍵概念：
  - Warp 是最小調度單位
  - 同一 Warp 的執行緒執行相同指令
  - Warp divergence 會降低效率
```

## CUDA 效能分析工具

### nvidia-smi

最基本的 GPU 監控工具：

```bash
# 即時監控
nvidia-smi

# 持續監控（每秒更新）
nvidia-smi -l 1

# 查詢特定指標
nvidia-smi --query-gpu=utilization.gpu,memory.used,power.draw \
           --format=csv -l 1
```

輸出範例：

```text
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 535.86.10    Driver Version: 535.86.10    CUDA Version: 12.2     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  NVIDIA H100 80GB    On   | 00000000:3B:00.0 Off |                    0 |
| N/A   32C    P0   115W / 700W |   1024MiB / 81559MiB |     45%      Default |
+-------------------------------+----------------------+----------------------+
```

### nvprof（舊版）

```bash
# 基本 profiling
nvprof ./my_cuda_app

# 詳細指標
nvprof --metrics all ./my_cuda_app

# 輸出到檔案
nvprof -o profile.nvvp ./my_cuda_app
```

### Nsight Compute

現代 CUDA kernel 分析工具：

```bash
# 基本分析
ncu ./my_cuda_app

# 詳細分析（所有 sections）
ncu --set full ./my_cuda_app

# 分析特定 kernel
ncu --kernel-name "myKernel" ./my_cuda_app

# 輸出報告
ncu -o report ./my_cuda_app
```

### Nsight Systems

系統級 profiling：

```bash
# 基本 trace
nsys profile ./my_cuda_app

# 包含 CUDA API 和 kernel
nsys profile --trace=cuda,nvtx ./my_cuda_app

# 輸出報告
nsys profile -o timeline ./my_cuda_app
```

## 關鍵效能指標

### SM Occupancy

```text
Occupancy = Active Warps / Maximum Warps per SM

影響因素：
  - 每個執行緒使用的暫存器數量
  - 每個 block 使用的 shared memory
  - Block 大小

典型目標：50-100%
注意：高 occupancy 不一定代表高效能
```

### Memory Throughput

```text
測量記憶體效能：

Global Memory Throughput:
  讀取 + 寫入的總頻寬

Shared Memory Throughput:
  SM 內部的資料交換

L2 Cache Hit Rate:
  快取命中率，影響有效頻寬
```

### Compute Throughput

```text
不同運算單元的利用率：

FP32 Throughput:  單精度浮點
FP64 Throughput:  雙精度浮點
Tensor Core:      矩陣運算
INT32 Throughput: 整數運算
```

## Tensor Cores

### 什麼是 Tensor Core

Tensor Core 是 NVIDIA GPU 中專門用於矩陣運算的硬體單元：

```text
Tensor Core 運算：
  D = A × B + C

其中：
  A: m×k 矩陣
  B: k×n 矩陣
  C: m×n 矩陣（累加器）
  D: m×n 矩陣（結果）

一次運算完成整個矩陣乘加
```

### Tensor Core 世代

```text
世代        GPU          支援精度              矩陣大小
─────────────────────────────────────────────────────────────
V1 (Volta)  V100         FP16                  4×4×4
V2 (Turing) RTX 20xx     FP16, INT8, INT4      8×8×4
V3 (Ampere) A100         FP16, BF16, TF32,     8×8×4
                         FP64, INT8
V4 (Hopper) H100         FP16, BF16, TF32,     16×8×16
                         FP8, FP64, INT8
```

### 測量 Tensor Core 效能

```bash
# 使用 Nsight Compute 分析 Tensor Core 使用
ncu --metrics \
    sm__inst_executed_pipe_tensor.sum,\
    sm__pipe_tensor_cycles_active.avg.pct_of_peak_sustained_active \
    ./my_cuda_app
```

### cuBLAS 與 Tensor Core

```c
// 啟用 Tensor Core 的 GEMM
cublasSetMathMode(handle, CUBLAS_TENSOR_OP_MATH);

// 或使用 cublasGemmEx 明確指定
cublasGemmEx(handle,
    CUBLAS_OP_N, CUBLAS_OP_N,
    m, n, k,
    &alpha,
    A, CUDA_R_16F, lda,
    B, CUDA_R_16F, ldb,
    &beta,
    C, CUDA_R_16F, ldc,
    CUBLAS_COMPUTE_16F,
    CUBLAS_GEMM_DEFAULT_TENSOR_OP);
```

### Tensor Core 效率

```text
達到高 Tensor Core 效率的條件：

1. 矩陣維度對齊
   - m, n, k 應該是 8 或 16 的倍數
   - 取決於精度和 GPU 世代

2. 記憶體對齊
   - 矩陣起始位址對齊到 16 bytes
   - Leading dimension 對齊

3. 足夠的平行度
   - 需要足夠多的 tile 來填滿 GPU
   - 小矩陣效率低

典型效率：
  大矩陣 (4096+):  80-95% of peak
  中矩陣 (1024):   50-80% of peak
  小矩陣 (256):    20-50% of peak
```

## GPU Benchmark 套件

### gpu-burn

壓力測試和穩定性驗證：

```bash
# 下載和編譯
git clone https://github.com/wilicc/gpu-burn.git
cd gpu-burn
make

# 執行 60 秒壓力測試
./gpu_burn 60
```

輸出範例：

```text
GPU 0: NVIDIA H100 80GB HBM3 (UUID: GPU-xxx)
Initialized device 0 with 81559 MB of memory (80513 MB available)
...
GPU 0: 98% proc'd: 12345 (12345 errors) - 520.3 Gflop/s - temp: 65 C
```

### mixbench

測量計算/記憶體混合效能：

```bash
# 編譯
git clone https://github.com/ekondis/mixbench.git
cd mixbench/mixbench-cuda
make

# 執行
./mixbench-cuda
```

輸出提供 Roofline 分析所需的資料。

### SHOC (Scalable HeterOgeneous Computing)

```bash
# 包含多種 GPU benchmark
./shocdriver -benchmark BusSpeedDownload
./shocdriver -benchmark BusSpeedReadback
./shocdriver -benchmark DeviceMemory
./shocdriver -benchmark MaxFlops
```

## 實務 Profiling 流程

### 步驟 1：系統級分析

```bash
# 使用 Nsight Systems 獲得整體視圖
nsys profile -o overview ./my_app

# 查看報告
nsys-ui overview.nsys-rep
```

識別：

- CPU vs GPU 時間分布
- Kernel 執行時間
- 資料傳輸開銷
- 同步等待

### 步驟 2：識別熱點

```text
從 Nsight Systems 報告中找出：

1. 執行時間最長的 kernel
2. 頻繁呼叫的 kernel
3. 資料傳輸瓶頸
4. 不必要的同步
```

### 步驟 3：深入分析

```bash
# 對特定 kernel 進行詳細分析
ncu --set full \
    --kernel-name "hotKernel" \
    -o detailed_report \
    ./my_app
```

### 步驟 4：瓶頸診斷

```text
Nsight Compute 會提供瓶頸分析：

Memory Bound:
  - 高記憶體吞吐量
  - 低計算吞吐量
  - 解決：優化存取模式、使用 shared memory

Compute Bound:
  - 高計算吞吐量
  - 低記憶體吞吐量
  - 解決：演算法優化、使用 Tensor Core

Latency Bound:
  - 低 occupancy
  - 高 stall 比例
  - 解決：增加平行度、減少依賴

Instruction Bound:
  - 指令發射成為瓶頸
  - 解決：減少指令數、使用向量化
```

## 常見效能問題

### Warp Divergence

```cuda
// 問題程式碼
__global__ void divergent(float* data, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx % 2 == 0) {
        // 偶數執行緒走這條路
        data[idx] = expensive_function_a(data[idx]);
    } else {
        // 奇數執行緒走這條路
        data[idx] = expensive_function_b(data[idx]);
    }
}

// 同一 warp 的執行緒走不同分支
// 導致序列化執行
```

### Memory Coalescing

```cuda
// 問題：非合併存取
__global__ void strided(float* data, int stride) {
    int idx = (blockIdx.x * blockDim.x + threadIdx.x) * stride;
    data[idx] = 1.0f;  // 跨步存取，效率低
}

// 解決：合併存取
__global__ void coalesced(float* data) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    data[idx] = 1.0f;  // 連續存取，效率高
}
```

### Bank Conflicts

```cuda
// 問題：Shared memory bank conflict
__shared__ float smem[32][32];

// 同一 warp 的執行緒存取同一 bank
float val = smem[threadIdx.x][0];  // 32-way bank conflict

// 解決：Padding
__shared__ float smem[32][33];  // 加一列 padding
float val = smem[threadIdx.x][0];  // 無 conflict
```

### Occupancy 過低

```text
診斷：
  ncu --metrics sm__warps_active.avg.pct_of_peak_sustained_active

原因和解決：
  1. 暫存器使用過多
     - 減少每執行緒的變數
     - 使用 __launch_bounds__

  2. Shared memory 使用過多
     - 減少 shared memory 大小
     - 使用動態分配

  3. Block 大小不適合
     - 調整 block 維度
     - 確保是 32 的倍數
```

## AMD GPU Profiling

### ROCm 工具

```bash
# rocprof - 類似 nvprof
rocprof --stats ./my_hip_app

# 收集硬體計數器
rocprof --hc-trace ./my_hip_app

# 輸出 CSV
rocprof -o output.csv ./my_hip_app
```

### Omniperf

AMD 的進階 profiling 工具：

```bash
# 收集資料
omniperf profile -n my_profile ./my_hip_app

# 分析
omniperf analyze -p my_profile/
```

## Carlos 的第一次優化勝利

進入 GPU 領域三個月後，Carlos 達成了他的第一個重大優化勝利。

團隊的 attention kernel 只跑到理論 peak 的 35%。經過用 Nsight Compute 仔細分析後，他找到了瓶頸：softmax 計算期間 shared memory 的 bank conflicts。

「用 CPU 的術語來說，」他向團隊解釋，「就像八個 cores 都試圖存取同一個 cache line。在 GPU 上，那是 32 個 threads 爭奪同一個 memory bank，它們必須輪流。」

他重新結構了資料佈局以消除 conflicts。Kernel 跳到了 peak 的 68%——吞吐量幾乎翻倍。

「奇怪的是，」Carlos 承認，「一旦你理解了 GPU 執行模型，這些東西就變得顯而易見。工具會準確地告訴你問題在哪裡。困難的部分是學會閱讀它們告訴你的東西。」

Wei 點點頭。「歡迎來到 GPU 效能。工具很強大。瓶頸是可見的。優化策略有完善的文件。你只需要先忘掉你的 CPU 直覺。」

**GPU benchmarking 不比 CPU benchmarking 更難——它是不同的。** 同樣的原則適用：優化前先測量，理解硬體模型，讓資料引導你的決策。詞彙和工具是新的，但紀律是一樣的。

---

## Summary

GPU Benchmarking 需要理解 GPU 的獨特架構：

### 關鍵工具

- **nvidia-smi**: 基本監控
- **Nsight Systems**: 系統級分析
- **Nsight Compute**: Kernel 級分析
- **rocprof/Omniperf**: AMD GPU

### 關鍵指標

- **Occupancy**: Warp 利用率
- **Memory Throughput**: 記憶體頻寬利用
- **Compute Throughput**: 計算單元利用
- **Tensor Core Utilization**: 矩陣運算效率

### 常見瓶頸

- Warp divergence
- 非合併記憶體存取
- Bank conflicts
- Occupancy 過低

### 最佳實踐

- 先用 Nsight Systems 獲得整體視圖
- 識別熱點 kernel
- 用 Nsight Compute 深入分析
- 根據瓶頸類型選擇優化策略
