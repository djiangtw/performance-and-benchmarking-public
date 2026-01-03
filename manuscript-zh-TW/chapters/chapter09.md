# 第九章：Embedded & RTOS Benchmarks

**Part II: 工具篇**

---

> "In embedded systems, the worst case is the only case that matters."
> — Jack Ganssle

## 那個「平均 1ms，但偶爾 100ms」的災難

「平均延遲 1ms，完全符合規格。」

這是供應商給我們的 benchmark 報告。我們要用這顆 MCU 做馬達控制，規格要求每 1ms 更新一次 PWM 輸出。平均 1ms？完美。

系統上線後，馬達開始抖動。不是每次，而是「偶爾」。

我們花了三天 debug，最後發現：那個「平均 1ms」的背後，有 0.1% 的機率會跳到 50-100ms。在一般的 benchmark 報告裡，這些 outliers 被平均掉了，根本看不到。

但對馬達控制來說，0.1% 的 100ms 延遲 = 每秒抖動一次。

這就是 embedded/RTOS benchmarking 和 GPOS benchmarking 的根本差異：**我們關心的是 worst case，不是 average case**。

## GPOS vs RTOS vs Bare-metal

先釐清這三種環境的差異：

| 特性 | GPOS | RTOS | Bare-metal |
| ---- | ---- | ---- | ---------- |
| 例子 | Linux, Windows, macOS | FreeRTOS, Zephyr, RT-Linux | 直接跑在硬體上 |
| 排程 | 時間片、優先級可變 | 固定優先級、可搶占 | 無（或 super loop） |
| 記憶體 | Virtual memory, paging | 通常 flat memory | Flat memory |
| 中斷延遲 | 不保證（可能 ms 級） | 保證上限（通常 μs 級） | 最小（cycles 級） |
| Jitter | 高（背景程式影響） | 低（確定性） | 最低 |
| 工具支援 | 豐富（perf, VTune） | 中等（trace, SEGGER） | 基本（GPIO toggle） |

### 為什麼這很重要

在 GPOS 上，如果某個操作「通常」1ms，「偶爾」10ms，大多數應用可以接受。

在 RTOS/bare-metal 上：

- 馬達控制：100ms 延遲 = 馬達失控
- 汽車 ABS：10ms 延遲 = 煞車失效
- 醫療設備：延遲 = 可能致命

**RTOS 的 benchmark 必須報告 worst-case，不只是 average。**

## 時間測量：沒有 OS 怎麼辦？

在 GPOS 上，我們用 `clock_gettime()` 或 `rdtsc`。在 bare-metal 上，沒有這些 API。

### ARM Cortex-M：DWT Cycle Counter

Data Watchpoint and Trace (DWT) 單元提供 cycle counter：

```c
// 啟用 DWT cycle counter（需要先啟用 trace）
CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
DWT->CYCCNT = 0;
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;

// 讀取 cycle count
static inline uint32_t get_cycles(void) {
    return DWT->CYCCNT;
}

// 使用
uint32_t start = get_cycles();
my_function();
uint32_t end = get_cycles();
uint32_t elapsed = end - start;  // cycles
```

**注意**：

- DWT->CYCCNT 是 32-bit，在高頻 MCU 上會溢出（168MHz 約 25 秒）
- 需要處理溢出，或確保測量時間夠短

### ARM Cortex-M：SysTick

SysTick 是另一個選擇，但解析度較低：

```c
// SysTick 設定（假設已初始化）
static inline uint32_t get_systick(void) {
    return SysTick->VAL;
}

// 注意：SysTick 是 down counter
uint32_t start = get_systick();
my_function();
uint32_t end = get_systick();
uint32_t elapsed = start - end;  // 要處理 wrap-around
```

### RISC-V：mcycle/minstret CSRs

RISC-V 有標準的 cycle 和 instruction counters：

```c
// 讀取 cycle counter
static inline uint64_t get_mcycle(void) {
    uint64_t cycle;
    asm volatile ("rdcycle %0" : "=r"(cycle));
    return cycle;
}

// 讀取 instruction counter
static inline uint64_t get_minstret(void) {
    uint64_t instret;
    asm volatile ("rdinstret %0" : "=r"(instret));
    return instret;
}

// 計算 CPI
uint64_t cycles_start = get_mcycle();
uint64_t instr_start = get_minstret();

my_function();

uint64_t cycles = get_mcycle() - cycles_start;
uint64_t instrs = get_minstret() - instr_start;
double cpi = (double)cycles / instrs;
```

### 在 QEMU 上模擬

```bash
# ARM Cortex-M3 (lm3s6965evb)
qemu-system-arm -M lm3s6965evb -nographic -kernel firmware.elf

# RISC-V (sifive_e - FE310)
qemu-system-riscv32 -M sifive_e -nographic -kernel firmware.elf
```

QEMU 的 cycle counter 是「functional」的，不是 cycle-accurate。數字可以用來驗證程式邏輯，但不代表真實硬體的 cycle count。

## 移植開源 Benchmarks 到 Bare-metal

好消息是，大部分 CPU/memory benchmarks 可以輕鬆移植：

| Benchmark | 移植難度 | 依賴 | 備註 |
| --------- | -------- | ---- | ---- |
| Dhrystone | 簡單 | 僅 libc | 需要移除 time() 呼叫 |
| CoreMark | 簡單 | 僅 libc | 官方支援 bare-metal |
| Embench | 簡單 | 無 | 專為 embedded 設計 |
| Whetstone | 簡單 | libm | 需要浮點支援 |
| STREAM | 中等 | 無 | 需要足夠大的 memory |
| lmbench | 困難 | POSIX | 核心演算法可移植 |

### CoreMark Bare-metal 移植

CoreMark 官方支援 bare-metal，只需實作幾個 porting 函數：

#### ARM Cortex-M 版本

```c
// core_portme.c - ARM Cortex-M 實作

// 1. 計時開始/結束
void start_time(void) {
    start_cycles = DWT->CYCCNT;
}

void stop_time(void) {
    end_cycles = DWT->CYCCNT;
}

CORE_TICKS get_time(void) {
    return end_cycles - start_cycles;
}

// 2. 時間轉換
secs_ret time_in_secs(CORE_TICKS ticks) {
    return (secs_ret)ticks / CPU_FREQ;
}

// 3. 輸出（可用 semihosting 或 UART）
void uart_send_char(char c) {
    while (!(USART1->SR & USART_SR_TXE));
    USART1->DR = c;
}
```

#### RISC-V 版本

```c
// core_portme.c - RISC-V 實作

static uint64_t start_cycles, end_cycles;

// 讀取 mcycle CSR
static inline uint64_t rdcycle(void) {
    uint64_t cycle;
    asm volatile ("rdcycle %0" : "=r"(cycle));
    return cycle;
}

void start_time(void) {
    start_cycles = rdcycle();
}

void stop_time(void) {
    end_cycles = rdcycle();
}

CORE_TICKS get_time(void) {
    return (CORE_TICKS)(end_cycles - start_cycles);
}

secs_ret time_in_secs(CORE_TICKS ticks) {
    return (secs_ret)ticks / CPU_FREQ;
}

// UART 輸出（以 SiFive FE310 為例）
#define UART0_BASE  0x10013000
#define UART_TXDATA 0x00
#define UART_TXFULL (1 << 31)

void uart_send_char(char c) {
    volatile uint32_t *txdata = (uint32_t *)(UART0_BASE + UART_TXDATA);
    while (*txdata & UART_TXFULL);
    *txdata = c;
}
```

#### 編譯並執行

```bash
# Cross-compile for ARM Cortex-M4
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -O3 \
    -DITERATIONS=10000 \
    core_main.c core_list_join.c core_matrix.c \
    core_state.c core_util.c core_portme.c \
    -T linker.ld -o coremark_arm.elf

# Cross-compile for RISC-V (RV32IMAC)
riscv32-unknown-elf-gcc -march=rv32imac -mabi=ilp32 -O3 \
    -DITERATIONS=10000 \
    core_main.c core_list_join.c core_matrix.c \
    core_state.c core_util.c core_portme.c \
    -T linker.ld -o coremark_riscv.elf

# 在 QEMU 上執行 ARM
qemu-system-arm -M lm3s6965evb -nographic \
    -semihosting -kernel coremark_arm.elf

# 在 QEMU 上執行 RISC-V
qemu-system-riscv32 -M sifive_e -nographic \
    -kernel coremark_riscv.elf
```

### Dhrystone Bare-metal 移植

Dhrystone 是 1984 年發布的經典 benchmark，雖然有其限制（見 Chapter 5），但仍被廣泛用於嵌入式系統的快速效能比較。

#### 移植要點

Dhrystone 原始碼需要幾個修改才能在 bare-metal 上執行：

```c
// dhry_port.h - Bare-metal 移植層

#ifndef DHRY_PORT_H
#define DHRY_PORT_H

// 1. 移除對 time.h 的依賴，改用 cycle counter
// 原始: #include <time.h>
// 改為:
#ifdef __ARM_ARCH
    // ARM Cortex-M
    #define get_time_cycles() (DWT->CYCCNT)
#else
    // RISC-V
    static inline unsigned long get_time_cycles(void) {
        unsigned long cycles;
        asm volatile ("rdcycle %0" : "=r"(cycles));
        return cycles;
    }
#endif

// 2. 定義 HZ（每秒 cycles）
#define HZ  CPU_FREQ  // 例如 168000000 for 168MHz

// 3. 替換 printf（使用 UART 或 semihosting）
extern void uart_print(const char *s);
extern void uart_print_int(int n);

#endif
```

#### ARM Cortex-M Dhrystone

```c
// dhry_1.c 修改
#include "dhry_port.h"

static unsigned long Begin_Time, End_Time;
static unsigned long User_Time;

void main(void) {
    // ... Dhrystone 初始化 ...

    Begin_Time = get_time_cycles();

    for (Run_Index = 1; Run_Index <= Number_Of_Runs; ++Run_Index) {
        // ... Dhrystone 主迴圈 ...
    }

    End_Time = get_time_cycles();
    User_Time = End_Time - Begin_Time;

    // 計算 DMIPS
    // Dhrystones per second = Number_Of_Runs / (User_Time / HZ)
    // DMIPS = Dhrystones_Per_Second / 1757
    unsigned long dhrystones_per_sec = (Number_Of_Runs * HZ) / User_Time;
    unsigned long dmips = dhrystones_per_sec / 1757;
    unsigned long dmips_per_mhz = (dmips * 1000) / (HZ / 1000000);

    uart_print("Dhrystones/sec: ");
    uart_print_int(dhrystones_per_sec);
    uart_print("\nDMIPS: ");
    uart_print_int(dmips);
    uart_print("\nDMIPS/MHz: ");
    uart_print_int(dmips_per_mhz);
    uart_print("\n");
}
```

#### RISC-V Dhrystone

```c
// RISC-V 版本的主要差異在 cycle counter 讀取
#include "dhry_port.h"

// RISC-V 64-bit cycle counter（處理 32-bit 系統）
#if __riscv_xlen == 32
static inline unsigned long long get_time_cycles_64(void) {
    unsigned long hi, lo, hi2;
    do {
        asm volatile ("rdcycleh %0" : "=r"(hi));
        asm volatile ("rdcycle  %0" : "=r"(lo));
        asm volatile ("rdcycleh %0" : "=r"(hi2));
    } while (hi != hi2);
    return ((unsigned long long)hi << 32) | lo;
}
#else
static inline unsigned long long get_time_cycles_64(void) {
    unsigned long long cycles;
    asm volatile ("rdcycle %0" : "=r"(cycles));
    return cycles;
}
#endif
```

#### 編譯與執行

```bash
# ARM Cortex-M4
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -O3 \
    -DNUMBER_OF_RUNS=10000000 \
    dhry_1.c dhry_2.c dhry_port.c \
    -T linker.ld -o dhrystone_arm.elf

# RISC-V (RV32IMAC)
riscv32-unknown-elf-gcc -march=rv32imac -mabi=ilp32 -O3 \
    -DNUMBER_OF_RUNS=10000000 \
    dhry_1.c dhry_2.c dhry_port.c \
    -T linker.ld -o dhrystone_riscv.elf

# QEMU 執行
qemu-system-arm -M lm3s6965evb -nographic \
    -semihosting -kernel dhrystone_arm.elf

qemu-system-riscv32 -M sifive_e -nographic \
    -kernel dhrystone_riscv.elf
```

#### 典型結果

```text
Platform                  DMIPS/MHz    Notes
──────────────────────────────────────────────────
ARM Cortex-M0             0.9          No barrel shifter
ARM Cortex-M3             1.25         3-stage pipeline
ARM Cortex-M4             1.25         Same as M3 for integer
ARM Cortex-M7             2.14         6-stage, dual-issue
RISC-V RV32I (in-order)   1.0-1.5      Implementation dependent
RISC-V RV32IMC            1.2-1.8      With multiply extension
SiFive E31 (RV32IMAC)     1.61         Reference core
SiFive E76 (RV32IMAFC)    2.36         With FPU
```

**注意**：DMIPS 分數高度依賴編譯器優化。使用相同編譯器版本和 flags 才能公平比較。

### Embench：專為 Embedded 設計

Embench 是 EEMBC 和學術界合作開發的現代 embedded benchmark：

```bash
# 下載
git clone https://github.com/embench/embench-iot.git
cd embench-iot

# 建立 ARM 版本
python3 build_all.py --arch arm --chip cortex-m4 \
    --board qemu-arm

# 執行（需要適當的 runner）
python3 benchmark_speed.py --target-module run_qemu
```

Embench 包含 19 個真實應用的 kernel：

```text
aha-mont64     Montgomery multiplication
crc32          CRC calculation
cubic          Cubic root solver
edn            FIR filter
huffbench      Huffman encoding
matmult-int    Integer matrix multiply
md5sum         MD5 hash
minver         Matrix inversion
nbody          N-body simulation
nettle-aes     AES encryption
...
```

### Memory Benchmark 移植

STREAM 需要大 array，在 MCU 上可能受限。簡化版本：

```c
#define N 1024  // 根據可用 RAM 調整

static volatile int a[N], b[N], c[N];

void stream_copy(void) {
    for (int i = 0; i < N; i++)
        c[i] = a[i];
}

void stream_scale(int scalar) {
    for (int i = 0; i < N; i++)
        b[i] = scalar * c[i];
}

void stream_add(void) {
    for (int i = 0; i < N; i++)
        c[i] = a[i] + b[i];
}

void stream_triad(int scalar) {
    for (int i = 0; i < N; i++)
        a[i] = b[i] + scalar * c[i];
}

// 測量
uint32_t start = get_cycles();
for (int iter = 0; iter < 1000; iter++) {
    stream_triad(3);
}
uint32_t cycles = get_cycles() - start;
printf("Triad: %lu cycles/element\n", cycles / (1000 * N));
```

## RTOS Benchmarks：測量 OS 本身

當你使用 RTOS，除了應用效能，還需要測量 OS overhead。

### Context Switch Time

```c
// FreeRTOS context switch benchmark
static TaskHandle_t task1, task2;
static volatile uint32_t switch_start, switch_end;
static volatile int switch_count = 0;

void Task1(void *pvParameters) {
    for (;;) {
        switch_start = get_cycles();
        xTaskNotifyGive(task2);  // 喚醒 Task2
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);  // 等待
    }
}

void Task2(void *pvParameters) {
    for (;;) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        switch_end = get_cycles();

        uint32_t elapsed = switch_end - switch_start;
        // 記錄或累計 elapsed

        xTaskNotifyGive(task1);
    }
}
```

典型結果（取決於 MCU 和 RTOS）：

```text
RTOS            MCU              Context Switch
─────────────────────────────────────────────────
FreeRTOS        Cortex-M4@168MHz     ~200 cycles
Zephyr          Cortex-M4@168MHz     ~300 cycles
RT-Thread       Cortex-M4@168MHz     ~250 cycles
```

### Interrupt Latency

從中斷觸發到 ISR 開始執行的時間：

#### ARM Cortex-M 中斷延遲

```c
// 設置 GPIO 中斷 (STM32)
void EXTI0_IRQHandler(void) {
    uint32_t entry_time = get_cycles();  // ISR 第一行

    // 計算延遲
    uint32_t latency = entry_time - trigger_time;
    record_latency(latency);

    // 清除中斷 flag
    EXTI->PR = EXTI_PR_PR0;
}

// 在主程式中觸發
trigger_time = get_cycles();
// 透過軟體觸發或外部 GPIO
EXTI->SWIER = EXTI_SWIER_SWIER0;
```

#### RISC-V 版本 (PLIC)

```c
// RISC-V 使用 PLIC (Platform-Level Interrupt Controller)
// 以 SiFive FE310 為例

#define PLIC_BASE       0x0C000000
#define PLIC_PENDING    (PLIC_BASE + 0x001000)
#define PLIC_ENABLE     (PLIC_BASE + 0x002000)
#define PLIC_THRESHOLD  (PLIC_BASE + 0x200000)
#define PLIC_CLAIM      (PLIC_BASE + 0x200004)

static volatile uint64_t trigger_time;

// 外部中斷處理
void external_interrupt_handler(void) {
    uint64_t entry_time = rdcycle();  // ISR 第一行

    // 讀取中斷號
    uint32_t irq = *(volatile uint32_t *)PLIC_CLAIM;

    // 計算延遲
    uint64_t latency = entry_time - trigger_time;
    record_latency(latency);

    // Complete interrupt
    *(volatile uint32_t *)PLIC_CLAIM = irq;
}

// 觸發測量
void measure_interrupt_latency(void) {
    trigger_time = rdcycle();
    // 透過 GPIO 或 software interrupt 觸發
    // ...
}
```

**重要**：測量多次，報告分布！

```text
Interrupt Latency Distribution (10000 samples):
  Min:    12 cycles
  Max:    89 cycles
  Avg:    15 cycles
  P99:    45 cycles
  P99.9:  78 cycles
```

那個 P99.9 的 78 cycles 才是設計時要考慮的數字。

### Semaphore/Mutex Overhead

```c
static SemaphoreHandle_t sem;

void measure_semaphore_overhead(void) {
    uint32_t total = 0;

    for (int i = 0; i < 10000; i++) {
        uint32_t start = get_cycles();
        xSemaphoreTake(sem, portMAX_DELAY);
        xSemaphoreGive(sem);
        uint32_t end = get_cycles();
        total += (end - start);
    }

    printf("Semaphore take+give: %lu cycles avg\n", total / 10000);
}
```

## Determinism 測量

RTOS 的關鍵特性是 determinism（確定性）。如何量化？

### Jitter 測量

```c
#define SAMPLES 10000
static uint32_t latencies[SAMPLES];

// 週期性任務
void PeriodicTask(void *pvParameters) {
    TickType_t last_wake = xTaskGetTickCount();
    int idx = 0;

    for (;;) {
        uint32_t expected = last_wake * CYCLES_PER_TICK;
        uint32_t actual = get_cycles();

        if (idx < SAMPLES) {
            latencies[idx++] = actual - expected;
        }

        vTaskDelayUntil(&last_wake, pdMS_TO_TICKS(1));
    }
}

// 分析 jitter
void analyze_jitter(void) {
    uint32_t min = UINT32_MAX, max = 0;
    uint64_t sum = 0;

    for (int i = 0; i < SAMPLES; i++) {
        if (latencies[i] < min) min = latencies[i];
        if (latencies[i] > max) max = latencies[i];
        sum += latencies[i];
    }

    printf("Jitter: min=%lu, max=%lu, avg=%lu, range=%lu\n",
           min, max, (uint32_t)(sum/SAMPLES), max-min);
}
```

### WCET 估算

Worst-Case Execution Time (WCET) 是 real-time 系統設計的關鍵：

```c
#define WCET_SAMPLES 100000

uint32_t measure_wcet(void (*func)(void)) {
    uint32_t max_time = 0;

    for (int i = 0; i < WCET_SAMPLES; i++) {
        uint32_t start = get_cycles();
        func();
        uint32_t elapsed = get_cycles() - start;

        if (elapsed > max_time) {
            max_time = elapsed;
        }
    }

    return max_time;
}
```

**警告**：測量的 WCET 只是觀察到的最大值，真正的 WCET 可能更大。嚴格的 WCET 分析需要靜態分析工具（如 aiT、Bound-T）。

## 在模擬器上執行

### QEMU + Semihosting

Semihosting 讓 bare-metal 程式可以使用 host 的 I/O：

#### ARM Semihosting

```c
// ARM semihosting
static inline void semihosting_write(const char *s) {
    asm volatile (
        "mov r0, #0x04\n"  // SYS_WRITE0
        "mov r1, %0\n"
        "bkpt #0xAB\n"
        :
        : "r"(s)
        : "r0", "r1"
    );
}
```

#### RISC-V Semihosting

```c
// RISC-V semihosting (使用 ebreak 指令)
#define SEMIHOSTING_SYS_WRITE0  0x04
#define SEMIHOSTING_SYS_EXIT    0x18

static inline long semihosting_call(long op, long arg) {
    register long a0 asm("a0") = op;
    register long a1 asm("a1") = arg;

    // Semihosting 魔數序列
    asm volatile (
        ".option push\n"
        ".option norvc\n"
        "slli zero, zero, 0x1f\n"  // Entry NOP
        "ebreak\n"                  // Breakpoint
        "srai zero, zero, 0x07\n"  // Exit NOP
        ".option pop\n"
        : "+r"(a0)
        : "r"(a1)
        : "memory"
    );
    return a0;
}

static inline void semihosting_write(const char *s) {
    semihosting_call(SEMIHOSTING_SYS_WRITE0, (long)s);
}

static inline void semihosting_exit(int code) {
    semihosting_call(SEMIHOSTING_SYS_EXIT, code);
}
```

#### 執行

```bash
# ARM
qemu-system-arm -M lm3s6965evb -nographic \
    -semihosting-config enable=on,target=native \
    -kernel firmware_arm.elf

# RISC-V
qemu-system-riscv32 -M sifive_e -nographic \
    -semihosting-config enable=on,target=native \
    -kernel firmware_riscv.elf
```

### Renode：更進階的模擬

Renode 提供更好的週邊模擬和 multi-node 支援：

```bash
# 安裝
# https://renode.io/

# 執行
renode --console

# 在 Renode console 中
(machine) mach create
(machine) machine LoadPlatformDescription @platforms/cpus/stm32f4.repl
(machine) sysbus LoadELF @firmware.elf
(machine) start
```

Renode 可以模擬 FreeRTOS 並追蹤 task switch：

```text
(machine) cpu LogLevel 3
(machine) showAnalyzer sysbus.uart1
```

## 功耗考量（理論）

在嵌入式系統，功耗往往和效能同樣重要：

### 常見指標

| 指標 | 意義 |
| ---- | ---- |
| CoreMark/mA | 每毫安的 CoreMark 分數 |
| DMIPS/mW | 每毫瓦的 DMIPS |
| μA/MHz | 每 MHz 的電流消耗 |
| ULPMark | EEMBC 的超低功耗 benchmark |

### 理論計算

```text
Energy = Power × Time
       = (Dynamic + Static) × Execution_Time

Dynamic Power ∝ C × V² × f
Static Power ∝ Leakage current
```

優化選項：

1. **降頻** — 降低 dynamic power（線性）
2. **降壓** — 降低 dynamic power（平方）
3. **休眠** — 執行完立即進入 sleep mode
4. **減少 memory access** — Memory 比 CPU 更耗電

**注意**：模擬器無法測量功耗。需要真實硬體 + 電流探針（如 Nordic PPK2）。

## 常見陷阱

### 陷阱 1: 只報告平均值

```text
Bad:  "平均延遲 1ms"
Good: "延遲: avg=1ms, max=15ms, P99=3ms, P99.9=12ms"
```

### 陷阱 2: 忽略中斷影響

在測量期間，如果有其他中斷，結果會被污染：

```c
// 測量時禁用中斷
__disable_irq();
uint32_t start = get_cycles();
my_function();
uint32_t end = get_cycles();
__enable_irq();
```

但這不代表真實情況。真實系統有中斷，應該分別測量「有中斷」和「無中斷」的情況。

### 陷阱 3: 模擬器 ≠ 真實硬體

```text
QEMU cycle count:  1000 cycles
Real hardware:     3500 cycles
```

QEMU 是 functional simulator，不是 cycle-accurate。用來驗證程式正確性，不要用來做效能評估。

### 陷阱 4: Cache 在嵌入式也很重要

很多人以為 MCU 沒有 cache。錯了：

- Cortex-M7 有 I-cache 和 D-cache
- 現代 RISC-V MCU 也可能有 cache
- Flash 到 RAM 的存取速度差異

```c
// Cortex-M7 cache 控制
SCB_EnableICache();
SCB_EnableDCache();

// 測量前 invalidate
SCB_InvalidateDCache();
```

## Summary

Embedded/RTOS benchmarking 和 GPOS 有本質差異：

### 核心差異

- GPOS 關心 average case
- RTOS/bare-metal 關心 worst case
- Determinism 比 throughput 更重要

### 時間測量

- ARM: DWT cycle counter, SysTick
- RISC-V: mcycle/minstret CSRs
- 注意溢出處理

### 可移植的 Benchmarks

- CoreMark, Dhrystone, Embench: 容易移植
- STREAM: 需要足夠 memory
- lmbench: 核心演算法可移植

### RTOS 測量

- Context switch time
- Interrupt latency（報告分布！）
- Semaphore/mutex overhead
- Jitter 和 WCET

### 模擬器使用

- QEMU: 功能驗證，非效能評估
- Renode: 更好的週邊和 RTOS 支援
- 模擬器無法測量功耗
