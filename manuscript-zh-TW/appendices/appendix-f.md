# 附錄 F：環境設定指南

---

> "A good setup is half the battle."
> — Engineering Proverb

## 平台概覽

本書的範例和練習支援多種平台。

### 支援的平台

```text
平台              架構          備註
─────────────────────────────────────────────────────
Linux x86-64      x86-64        最完整的工具支援
macOS             aarch64       Apple Silicon (M1/M2/M3)
Windows           x86-64        建議使用 WSL2
RISC-V 硬體       riscv64       SiFive, StarFive, Milk-V
RISC-V 模擬器     riscv64       QEMU, Spike
ARM 開發板        aarch64       Raspberry Pi, Jetson
```

## Linux x86-64 設定

### 基本工具

```bash
# 更新系統
sudo apt update && sudo apt upgrade -y

# 編譯工具
sudo apt install -y build-essential cmake ninja-build

# 效能工具
sudo apt install -y linux-tools-common linux-tools-generic
sudo apt install -y perf

# 其他工具
sudo apt install -y git wget curl htop
```

### 效能分析工具

```bash
# perf
sudo apt install -y linux-tools-$(uname -r)

# Valgrind
sudo apt install -y valgrind

# FlameGraph
git clone https://github.com/brendangregg/FlameGraph.git

# sysstat (iostat, mpstat)
sudo apt install -y sysstat
```

### Benchmark 工具

```bash
# fio
sudo apt install -y fio

# iperf3
sudo apt install -y iperf3

# stress-ng
sudo apt install -y stress-ng

# sysbench
sudo apt install -y sysbench
```

### 權限設定

```bash
# 允許非 root 使用 perf
echo 0 | sudo tee /proc/sys/kernel/perf_event_paranoid

# 永久設定
echo 'kernel.perf_event_paranoid = 0' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Linux Baseline 環境（Benchmarking 專用）

```bash
# 1. 停止不必要的服務
sudo systemctl stop cron
sudo systemctl stop snapd
sudo systemctl stop unattended-upgrades

# 2. 設定 CPU 頻率（禁用 frequency scaling）
sudo cpupower frequency-set -g performance

# 3. 禁用 Turbo Boost
# Intel:
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo
# AMD:
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost

# 4. 禁用 ASLR
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# 5. 綁定到特定 CPU 執行
sudo nice -n -20 taskset -c 2 ./benchmark
```

### 恢復系統設定

```bash
# 恢復 CPU governor
sudo cpupower frequency-set -g ondemand

# 恢復 Turbo
echo 0 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# 恢復 ASLR
echo 2 | sudo tee /proc/sys/kernel/randomize_va_space

# 恢復服務
sudo systemctl start cron
```

## macOS 設定

### Homebrew 安裝

```bash
# 安裝 Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 基本工具
brew install cmake ninja git wget

# Benchmark 工具
brew install fio iperf3 stress-ng
```

### Xcode Command Line Tools

```bash
xcode-select --install
```

### 效能分析

```bash
# Instruments（隨 Xcode 安裝）
# 使用 GUI 或命令列

# 使用 sample
sudo sample <pid> 10 -file output.txt

# 使用 dtrace（需要停用 SIP）
sudo dtrace -n 'profile-997 { @[ustack()] = count(); }'
```

### 注意事項

```text
macOS 限制：

1. 無 perf
   - 使用 Instruments 替代
   - 或使用 dtrace

2. SIP (System Integrity Protection)
   - 某些工具需要停用
   - 生產環境不建議

3. Apple Silicon
   - 某些工具尚未支援
   - 使用 Rosetta 2 執行 x86 工具
```

## Windows 設定

### WSL2 安裝

```powershell
# 以管理員身份執行 PowerShell
wsl --install

# 安裝 Ubuntu
wsl --install -d Ubuntu-22.04

# 進入 WSL
wsl
```

### WSL2 內設定

```bash
# 與 Linux 相同
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential cmake git

# 注意：某些核心功能受限
# perf 需要特殊設定
```

### 原生 Windows 工具

```text
Windows 效能工具：

1. Windows Performance Toolkit
   - xperf
   - Windows Performance Analyzer

2. Visual Studio Profiler
   - CPU 使用率
   - 記憶體分析

3. Intel VTune
   - 支援 Windows
   - 詳細的 CPU 分析
```

## 跨平台工具對照表

### Linux → Windows

| Linux 工具/命令 | Windows 對應 | 說明 |
|-----------------|--------------|------|
| `taskset` | `start /affinity` | CPU affinity |
| `nice` | Process priority in Task Manager | 優先權設定 |
| `cpupower` | Power Options / ThrottleStop | CPU 頻率控制 |
| `perf` | Windows Performance Analyzer | Profiling |
| `top` / `htop` | Task Manager / Process Explorer | 程序監控 |
| `clock_gettime` | `QueryPerformanceCounter` | 高精度計時 |

### Linux → macOS

| Linux 工具/命令 | macOS 對應 | 說明 |
|-----------------|------------|------|
| `taskset` | 不直接支援 | CPU affinity |
| `cpupower` | 不支援（macOS 自動管理） | CPU 頻率控制 |
| `perf` | Instruments / `sample` | Profiling |
| `/proc/cpuinfo` | `sysctl -a` / `system_profiler` | 系統資訊 |
| `clock_gettime` | `mach_absolute_time` | 高精度計時 |

## 跨平台計時器

```c
// cross_platform_timer.h
#ifndef CROSS_PLATFORM_TIMER_H
#define CROSS_PLATFORM_TIMER_H

#include <stdint.h>

#if defined(_WIN32)
    #include <windows.h>
#elif defined(__APPLE__)
    #include <mach/mach_time.h>
#else
    #include <time.h>
#endif

static inline uint64_t get_time_ns(void) {
#if defined(_WIN32)
    static LARGE_INTEGER freq = {0};
    if (freq.QuadPart == 0) QueryPerformanceFrequency(&freq);
    LARGE_INTEGER counter;
    QueryPerformanceCounter(&counter);
    return (uint64_t)(counter.QuadPart * 1000000000ULL / freq.QuadPart);
#elif defined(__APPLE__)
    static mach_timebase_info_data_t timebase = {0};
    if (timebase.denom == 0) mach_timebase_info(&timebase);
    return mach_absolute_time() * timebase.numer / timebase.denom;
#else
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (uint64_t)ts.tv_sec * 1000000000ULL + ts.tv_nsec;
#endif
}

#endif // CROSS_PLATFORM_TIMER_H
```

使用方式：

```c
#include "cross_platform_timer.h"

uint64_t start = get_time_ns();
// ... code to benchmark ...
uint64_t end = get_time_ns();
printf("Elapsed: %.3f ms\n", (end - start) / 1000000.0);
```

## RISC-V 環境設定

### QEMU 模擬器

```bash
# 安裝 QEMU
sudo apt install -y qemu-system-riscv64 qemu-user

# 測試
qemu-system-riscv64 --version
qemu-riscv64 --version
```

### 工具鏈

```bash
# 預編譯工具鏈
sudo apt install -y gcc-riscv64-linux-gnu

# 或從原始碼編譯
git clone https://github.com/riscv-collab/riscv-gnu-toolchain.git
cd riscv-gnu-toolchain
./configure --prefix=/opt/riscv
make linux -j$(nproc)
```

### Spike 模擬器

```bash
# 安裝依賴
sudo apt install -y device-tree-compiler

# 編譯 Spike
git clone https://github.com/riscv-software-src/riscv-isa-sim.git
cd riscv-isa-sim
mkdir build && cd build
../configure --prefix=/opt/riscv
make -j$(nproc)
sudo make install
```

### 執行範例

```bash
# 編譯程式
riscv64-linux-gnu-gcc -static -o hello hello.c

# 在 QEMU 執行
qemu-riscv64 ./hello

# 在 Spike 執行（需要 pk）
spike pk ./hello
```

## ARM 環境設定

### 交叉編譯

```bash
# 安裝工具鏈
sudo apt install -y gcc-aarch64-linux-gnu
sudo apt install -y gcc-arm-none-eabi  # 裸機

# 安裝 QEMU
sudo apt install -y qemu-system-arm qemu-user
```

### Raspberry Pi 設定

```bash
# 在 Raspberry Pi 上
sudo apt update && sudo apt upgrade -y

# 效能工具
sudo apt install -y linux-tools-generic
sudo apt install -y perf

# 注意：某些工具可能需要從原始碼編譯
```

## Docker 環境

### 使用 Docker 隔離環境

```dockerfile
# Dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    linux-tools-generic \
    perf \
    fio \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
```

### 執行

```bash
# 建立映像
docker build -t benchmark-env .

# 執行（需要特權模式使用 perf）
docker run --privileged -it benchmark-env
```

## 環境驗證

### 驗證腳本

```bash
#!/bin/bash
# verify_environment.sh

echo "=== Environment Verification ==="

# 編譯器
echo -n "GCC: "
gcc --version | head -1

# perf
echo -n "perf: "
perf --version 2>/dev/null || echo "Not available"

# fio
echo -n "fio: "
fio --version 2>/dev/null || echo "Not available"

# Python
echo -n "Python: "
python3 --version

# 核心版本
echo -n "Kernel: "
uname -r

# CPU 資訊
echo "CPU:"
lscpu | grep "Model name"
lscpu | grep "CPU(s):"

echo "=== Verification Complete ==="
```

## 常見問題

### perf 權限問題

```bash
# 問題：perf 需要 root 權限
# 解決：
echo 0 | sudo tee /proc/sys/kernel/perf_event_paranoid

# 或使用 sudo
sudo perf stat ./benchmark
```

### 頻率不穩定

```bash
# 問題：CPU 頻率變化影響結果
# 解決：固定頻率
sudo cpupower frequency-set -g performance

# 或停用 turbo boost
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo
```

### 記憶體不足

```bash
# 問題：大型 benchmark 記憶體不足
# 解決：增加 swap
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## Summary

環境設定要點：

### 平台選擇

- **Linux x86-64**: 最完整支援
- **macOS**: 需要替代工具
- **Windows**: 建議使用 WSL2
- **RISC-V/ARM**: 使用模擬器或實體硬體

### 必要工具

- 編譯器（GCC/Clang）
- 效能分析（perf/Instruments）
- Benchmark 工具（fio, iperf3）

### 環境準備

- 固定 CPU 頻率
- 設定適當權限
- 驗證工具可用性

### 隔離環境

- Docker 容器
- 虛擬機器
- 專用 benchmark 機器

## Benchmark 環境 Checklist

### 必要項目

- [ ] 記錄硬體規格（CPU、RAM、storage）
- [ ] 記錄 OS 版本和 kernel 版本
- [ ] 記錄編譯器版本和優化旗標
- [ ] 關閉不必要的背景程式
- [ ] 確認足夠的可用記憶體
- [ ] 確認電源供應（筆電插電）

### 建議項目（Linux）

- [ ] 固定 CPU 頻率
- [ ] 禁用 Turbo Boost
- [ ] 禁用 ASLR
- [ ] 使用 CPU isolation
- [ ] 設定 real-time priority

### 建議項目（Windows/macOS）

- [ ] 關閉 antivirus 即時掃描
- [ ] 關閉 Windows Update / macOS 自動更新
- [ ] 關閉 Spotlight indexing（macOS）
- [ ] 使用「高效能」電源計畫（Windows）

### 執行時

- [ ] 跑足夠的 warm-up iterations
- [ ] 跑足夠多次取統計值
- [ ] 記錄所有原始數據
- [ ] 監控系統狀態（CPU 溫度、頻率）
