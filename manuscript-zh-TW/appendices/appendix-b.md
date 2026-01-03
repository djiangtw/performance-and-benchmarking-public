# 附錄 B：嵌入式與 RTOS 實作

---

> "In embedded systems, every cycle counts."
> — Embedded Systems Proverb

## 模擬器環境設定

由於本書不假設讀者有實體硬體，所有練習都使用模擬器。

### QEMU ARM 設定

```bash
# 安裝 QEMU
sudo apt install qemu-system-arm

# 安裝 ARM 工具鏈
sudo apt install gcc-arm-none-eabi

# 測試 QEMU
qemu-system-arm -M help | grep lm3s
# lm3s6965evb    Stellaris LM3S6965EVB (Cortex-M3)
```

### QEMU RISC-V 設定

```bash
# 安裝 QEMU
sudo apt install qemu-system-riscv32 qemu-system-riscv64

# 安裝 RISC-V 工具鏈
sudo apt install gcc-riscv64-unknown-elf

# 測試 QEMU
qemu-system-riscv32 -M help | grep sifive
# sifive_e       RISC-V Board compatible with SiFive E SDK
# sifive_u       RISC-V Board compatible with SiFive U SDK
```

### Renode 設定

```bash
# 下載 Renode
wget https://github.com/renode/renode/releases/download/v1.14.0/renode_1.14.0_amd64.deb
sudo dpkg -i renode_1.14.0_amd64.deb

# 測試
renode --version
```

## 練習 1：ARM Cortex-M 週期計數

### 目標

使用 DWT (Data Watchpoint and Trace) 週期計數器測量函數執行時間。

### 程式碼

```c
// cycle_count.c - ARM Cortex-M3 週期計數範例

#include <stdint.h>

// DWT 暫存器定義
#define DWT_CTRL   (*(volatile uint32_t*)0xE0001000)
#define DWT_CYCCNT (*(volatile uint32_t*)0xE0001004)
#define DEMCR      (*(volatile uint32_t*)0xE000EDFC)

// 啟用 DWT
void dwt_init(void) {
    DEMCR |= (1 << 24);  // TRCENA
    DWT_CYCCNT = 0;
    DWT_CTRL |= 1;       // CYCCNTENA
}

// 測量函數
uint32_t measure_cycles(void (*func)(void)) {
    uint32_t start = DWT_CYCCNT;
    func();
    uint32_t end = DWT_CYCCNT;
    return end - start;
}

// 測試函數
void test_function(void) {
    volatile int sum = 0;
    for (int i = 0; i < 1000; i++) {
        sum += i;
    }
}

int main(void) {
    dwt_init();
    
    uint32_t cycles = measure_cycles(test_function);
    
    // 使用 semihosting 輸出
    // printf("Cycles: %u\n", cycles);
    
    while (1);
    return 0;
}
```

### 編譯與執行

```bash
# 編譯
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb \
    -specs=nosys.specs -specs=nano.specs \
    -T linker.ld -o cycle_count.elf cycle_count.c

# 在 QEMU 執行
qemu-system-arm -M lm3s6965evb -nographic \
    -kernel cycle_count.elf -semihosting
```

## 練習 2：RISC-V mcycle/minstret

### 目標

使用 RISC-V CSR 讀取週期數和指令數。

### 程式碼

```c
// riscv_counters.c - RISC-V 效能計數器範例

#include <stdint.h>

// 讀取 mcycle
static inline uint64_t read_mcycle(void) {
    uint32_t lo, hi;
    asm volatile (
        "csrr %0, mcycle\n"
        "csrr %1, mcycleh\n"
        : "=r"(lo), "=r"(hi)
    );
    return ((uint64_t)hi << 32) | lo;
}

// 讀取 minstret
static inline uint64_t read_minstret(void) {
    uint32_t lo, hi;
    asm volatile (
        "csrr %0, minstret\n"
        "csrr %1, minstreth\n"
        : "=r"(lo), "=r"(hi)
    );
    return ((uint64_t)hi << 32) | lo;
}

// 計算 CPI
void measure_cpi(void (*func)(void)) {
    uint64_t cycles_start = read_mcycle();
    uint64_t instrs_start = read_minstret();
    
    func();
    
    uint64_t cycles_end = read_mcycle();
    uint64_t instrs_end = read_minstret();
    
    uint64_t cycles = cycles_end - cycles_start;
    uint64_t instrs = instrs_end - instrs_start;
    
    // CPI = cycles / instructions
    // 使用整數除法
    uint32_t cpi_int = cycles / instrs;
    uint32_t cpi_frac = (cycles * 100 / instrs) % 100;
    
    // 輸出：CPI = cpi_int.cpi_frac
}

int main(void) {
    // 測試...
    return 0;
}
```

## 練習 3：FreeRTOS Context Switch 測量

### 目標

測量 FreeRTOS 的 context switch 時間。

### 方法

```text
測量方法：

1. 建立兩個任務
2. 任務 A 記錄時間，然後 yield
3. 任務 B 記錄時間，然後 yield
4. 計算時間差

時間差 = Context Switch 時間
```

### FreeRTOS 程式碼

```c
// context_switch.c - FreeRTOS context switch 測量

#include "FreeRTOS.h"
#include "task.h"

volatile uint32_t timestamp_a, timestamp_b;
volatile uint32_t switch_time;

void TaskA(void *pvParameters) {
    while (1) {
        timestamp_a = DWT_CYCCNT;
        taskYIELD();

        // 計算從 B 切換回來的時間
        switch_time = DWT_CYCCNT - timestamp_b;
    }
}

void TaskB(void *pvParameters) {
    while (1) {
        timestamp_b = DWT_CYCCNT;
        taskYIELD();
    }
}

int main(void) {
    dwt_init();

    xTaskCreate(TaskA, "TaskA", 128, NULL, 1, NULL);
    xTaskCreate(TaskB, "TaskB", 128, NULL, 1, NULL);

    vTaskStartScheduler();

    while (1);
}
```

### 在 Renode 執行

```bash
# 建立 Renode 腳本
cat > freertos_test.resc << 'EOF'
mach create
machine LoadPlatformDescription @platforms/cpus/stm32f4.repl
sysbus LoadELF @context_switch.elf
showAnalyzer sysbus.uart1
start
EOF

# 執行
renode freertos_test.resc
```

## 練習 4：中斷延遲測量

測量從中斷觸發到 ISR 開始執行的時間。

### 測量方法說明

```text
測量步驟：

1. 在觸發中斷前記錄時間
2. 在 ISR 開頭記錄時間
3. 計算差值

注意：
  - 需要考慮中斷優先級
  - 需要考慮其他中斷的影響
  - 多次測量取統計值
```

### 中斷延遲程式碼

```c
// interrupt_latency.c

volatile uint32_t trigger_time;
volatile uint32_t isr_start_time;
volatile uint32_t latency;

void SysTick_Handler(void) {
    isr_start_time = DWT_CYCCNT;
    latency = isr_start_time - trigger_time;
}

void measure_interrupt_latency(void) {
    // 設定 SysTick
    SysTick->LOAD = 1000;  // 短週期
    SysTick->VAL = 0;
    SysTick->CTRL = 7;     // 啟用，使用處理器時鐘，啟用中斷

    // 等待中斷
    trigger_time = DWT_CYCCNT;
    __WFI();  // 等待中斷

    // latency 現在包含中斷延遲
}
```

## 練習 5：記憶體存取模式分析

分析不同記憶體存取模式對效能的影響。

### 記憶體存取程式碼

```c
// memory_access.c

#define ARRAY_SIZE 1024

volatile uint32_t array[ARRAY_SIZE];

// 順序存取
uint32_t sequential_access(void) {
    uint32_t start = DWT_CYCCNT;

    for (int i = 0; i < ARRAY_SIZE; i++) {
        array[i] = i;
    }

    return DWT_CYCCNT - start;
}

// 跳躍存取（stride = 16）
uint32_t strided_access(void) {
    uint32_t start = DWT_CYCCNT;

    for (int s = 0; s < 16; s++) {
        for (int i = s; i < ARRAY_SIZE; i += 16) {
            array[i] = i;
        }
    }

    return DWT_CYCCNT - start;
}

// 隨機存取
uint32_t random_access(uint32_t *indices) {
    uint32_t start = DWT_CYCCNT;

    for (int i = 0; i < ARRAY_SIZE; i++) {
        array[indices[i]] = i;
    }

    return DWT_CYCCNT - start;
}
```

## 功耗測量（理論）

由於沒有實體硬體，功耗測量只能理論討論。

### 測量設備

```text
功耗測量設備：

1. 電流探棒
   - 串聯在電源線上
   - 測量電流波形
   - 例：Keysight N2820A

2. 功率分析儀
   - 高精度功率測量
   - 例：Keysight N6705C

3. 開發板內建
   - STM32 Nucleo 的 IDD 跳線
   - Nordic PPK2
```

### 測量方法

```text
功耗測量步驟：

1. 基準測量
   - 測量 idle 狀態功耗
   - 測量各種 sleep 模式功耗

2. 動態測量
   - 執行 benchmark
   - 記錄功耗波形
   - 計算平均功耗

3. 能量計算
   Energy = ∫ Power(t) dt
         ≈ Σ Power[i] × Δt
```

### 模擬功耗估算

```python
# 簡化的功耗模型
def estimate_power(cycles, frequency_mhz, voltage_v):
    """
    估算動態功耗
    P = C × V² × f

    假設：
    - 每週期切換電容 C ≈ 10 pF
    - 活動因子 α ≈ 0.3
    """
    C = 10e-12  # 10 pF
    alpha = 0.3
    f = frequency_mhz * 1e6

    dynamic_power = alpha * C * (voltage_v ** 2) * f

    # 加上靜態功耗（假設 1 mW）
    static_power = 1e-3

    return dynamic_power + static_power

# 範例
power = estimate_power(1000000, 100, 1.8)
print(f"Estimated power: {power * 1000:.2f} mW")
```

## Summary

嵌入式效能測量的關鍵技術：

### 時間測量

- ARM: DWT Cycle Counter
- RISC-V: mcycle/minstret CSR
- 通用: SysTick, 硬體計時器

### RTOS 測量

- Context switch 時間
- 中斷延遲
- 任務切換開銷

### 記憶體分析

- 存取模式影響
- Cache 效果（如果有）
- 對齊影響

### 功耗測量

- 需要專用設備
- 動態 vs 靜態功耗
- 能量效率指標
