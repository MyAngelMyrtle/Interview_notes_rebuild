# 1 共同基础（两种架构一致的部分）

## 1.1 异常 vs 中断

ARM术语体系中，**异常（Exception）是大概念，中断（Interrupt/IRQ）是异常的子集**：

- 异常编号 1–15：系统异常（Reset、NMI、HardFault、SVC、PendSV、SysTick…）
- 异常编号 ≥16：外设中断 IRQ，由NVIC管理
- 换算关系：`IRQn = 异常编号 - 16`，所以CMSIS里系统异常的IRQn是负数（SysTick_IRQn = -1，PendSV_IRQn = -2）
- 压栈、取向量、EXC_RETURN返回机制，两者完全相同

### 1.1.1 向量表布局（架构硬性规定，所有Cortex-M一致）

| 偏移    | 内容                       | 异常编号  | 优先级         |
| ----- | ------------------------ | ----- | ----------- |
| 0x00  | **MSP初始值**（不是异常入口！）      | —     | —           |
| 0x04  | Reset_Handler            | 1     | -3（固定，最高）   |
| 0x08  | NMI_Handler              | 2     | -2（固定，不可屏蔽） |
| 0x0C  | **HardFault_Handler**    | 3     | **-1（固定）**  |
| 0x10  | MemManage（仅Mainline有独立项） | 4     | 可配置         |
| 0x14  | BusFault（仅Mainline）      | 5     | 可配置         |
| 0x18  | UsageFault（仅Mainline）    | 6     | 可配置         |
| ...   | SVC / PendSV / SysTick 等 | 11–15 | 可配置         |
| 0x40起 | IRQ0, IRQ1, ...          | 16起   | 可配置         |
|       |                          |       |             |

复位流程：硬件从0x00读MSP初始值装入MSP → 从0x04读Reset入口跳转执行。

注意区分**异常编号**和**优先级**：编号只是表内位置，优先级决定抢占关系。IAP跳APP前重定位SCB->VTOR，本质是告诉CPU新表的基址，表内布局不变。

## 1.2 硬件自动压栈的栈帧

异常发生时，硬件把8个word压入**当时正在使用的栈**（MSP或PSP）：

```
[SP+0]  R0
[SP+4]  R1
[SP+8]  R2
[SP+12] R3
[SP+16] R12
[SP+20] LR   ← 调用者返回地址
[SP+24] PC   ← 出错指令地址（核心信息！）
[SP+28] xPSR
```

用哪个栈看EXC_RETURN（进handler时LR的值）的**bit2**：0=MSP，1=PSP。

| EXC_RETURN      | 含义                                                           |
| --------------- | ------------------------------------------------------------ |
| 0xFFFFFFF1      | Handler模式发生fault（中断嵌套中出错）→ 栈帧必在MSP                           |
| 0xFFFFFFF9      | 线程模式，栈帧在MSP                                                  |
| 0xFFFFFFFD      | 线程模式，栈帧在PSP                                                  |
| 0xFFFFFFE9 / ED | （M4F/M7带FPU）lazy stacking扩展帧，多压S0-S15+FPSCR，但前8字顺序不变，PC仍在+24 |

---

# 2 M3 / M4 / M7 的完整Fault体系

## 2.1 三个可配置Fault + 升级机制

| Fault      | 触发场景          | 使能位（SHCSR, 0xE000ED24） |
| ---------- | ------------- | ---------------------- |
| MemManage  | 违反MPU权限       | MEMFAULTENA            |
| BusFault   | 总线访问错误        | BUSFAULTENA            |
| UsageFault | 未定义指令、除0、非对齐等 | USGFAULTENA            |

这就是HardFault固定-1优先级的原因：保证系统任何状态下都有兜底。

### 2.1.1 诊断寄存器

CFSR三段 = 三类fault可以看到错误类型：

- **MMF （内存权限）：违反MPU权限，如踩了栈guard region
- **BF**（总线）：访问不存在/不响应的地址，典型：外设时钟没开就读寄存器
- **UF**（用法）：指令本身有问题——未定义指令、除0、没FPU用浮点

根据出错类型，去找出错地址，

BFAR和MMFAR里面存出错地址


---

# 3 Baseline：M0 / M0+ / M23 的"极简"Fault体系

## 3.1 核心差异：只有HardFault

- **没有**独立的MemManage / BusFault / UsageFault 异常
- **没有** CFSR / MMFAR / BFAR —— 无精细分类，无出错地址寄存器
- 空指针、非法指令、总线错误……**一切直接进HardFault**
- 诊断基本只剩一条路：**栈上取PC → 反汇编/.map 反查**

## 3.2 排查流程

1. 停在handler入口，看LR末位（9/D/1）判断栈
2. 读对应MSP/PSP，取栈帧+24处的PC
3. 反汇编/.map/addr2line反查源码

---

### 3.3.1 通用步骤

1. LR末位：`9`→MSP，`D`→PSP，`1`→Handler模式出错、必在MSP
2. 读对应栈指针指向的8个word：R0-R3, R12, LR, PC, xPSR

### 3.3.2 Keil (MDK)

1. 调试模式 → `Peripherals → Core Peripherals → Fault Reports`：自动解码CFSR/UFSR/MMSR/BFSR
2. Register窗口看LR → Memory窗口输入MSP/PSP值看栈帧
3. 拿到PC → 反汇编窗口右键 `Show Code at Address` 输入PC跳转

# 4.中断屏蔽

## 4.1 三个异常屏蔽寄存器

**NVIC 优先级决定谁先执行，屏蔽寄存器决定此刻允许谁进入。** Cortex-M 的可配置优先级数值越小，优先级越高。

| 寄存器                | 设置后的效果                                                                   | 使用场景                                                                                                    |
| ------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `PRIMASK`（优先级屏蔽）   | 置 `1` 后，所有可配置优先级的异常都不能进入，包括外设 IRQ、SysTick、PendSV 等。NMI 和 HardFault 仍可进入。 | 裸机中很短的临界区，例如主循环更新一组与 ISR 共享的数据。用 `__disable_irq()` 置位，退出时恢复进入前的 `PRIMASK`。                              |
| `BASEPRI`（优先级屏蔽阈值） | 写入非零阈值后，屏蔽与阈值同级和优先级更低的可配置异常。写 `0` 解除这项屏蔽，优先级 0 无法用它屏蔽。                   | FreeRTOS 在 Cortex-M4/M7 的临界区用它保护内核数据，同时保留高紧急度的中断，例如电流采样。能越过此阈值的 ISR 不能调用 FreeRTOS 的 `...FromISR()` API。 |
| `FAULTMASK`（故障屏蔽）  | 置 `1` 后，连 HardFault 也被屏蔽，NMI 仍可进入，复位仍然有效。                                | 少数底层故障恢复流程会使用。若这时发生必须进入 HardFault 的故障，内核可能进入 Lockup。普通临界区用 `PRIMASK` 或 `BASEPRI`。                       |

以上以 Cortex-M3/M4/M7 为例。Cortex-M0/M0+/M23 提供 `PRIMASK`，没有 `BASEPRI` 和 `FAULTMASK`。屏蔽期间 IRQ 仍可能进入 pending，解除屏蔽后，优先级条件满足时 CPU 才会处理。

## 4.2 抢占优先级、子优先级和阈值怎么用

- **抢占优先级**决定能否打断正在运行的 ISR。比如电机采样 IRQ 的抢占优先级数值为 `2`，UART IRQ 为 `5`，采样 IRQ 可以抢占 UART ISR。
- **子优先级**也叫响应优先级。两个 IRQ 都在等待且抢占优先级相同时，子优先级数值小的先执行。同一抢占级的 IRQ 不能互相打断。`PRIGROUP` 决定可用优先级位怎么分给这两项。
- **`BASEPRI` 编码示例**。STM32G474 有 4 个优先级位。假设全用于抢占，阈值设为逻辑优先级 `5` 时，写 `__set_BASEPRI(5U << 4)`，即 `0x50`。此时屏蔽数值 `5` 到 `15`，保留 `0` 到 `4`。用 CMSIS 的 `NVIC_SetPriority(IRQn, 5)` 时直接传 `5`，函数会移位。

> **面试速答**。`PRIMASK` 屏蔽全部可配置异常，适合很短的裸机临界区。`BASEPRI` 按阈值屏蔽，FreeRTOS 用它保留高紧急度中断。`FAULTMASK` 连 HardFault 也会屏蔽，主要用于少数底层故障恢复流程。

[Arm CMSIS 内核寄存器](https://arm-software.github.io/CMSIS_6/latest/Core/group__Core__Register__gr.html) · [Arm CMSIS NVIC 优先级](https://arm-software.github.io/CMSIS_6/main/Core/group__NVIC__gr.html) · [FreeRTOS Cortex-M 优先级与临界区](https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/04-Demos/ARM-Cortex/RTOS-Cortex-M3-M4)

## 4.3 NMI（不可屏蔽中断）的作用

**NMI（Non-Maskable Interrupt）是给必须立即响应的系统事件预留的异常入口。** 以 Cortex-M4/M7 为例，NMI 的优先级固定为 `-2`，高于 HardFault（`-1`）和所有可配置中断。`PRIMASK`、`BASEPRI`、`FAULTMASK` 都屏蔽不了 NMI，所以 CPU 即使正在执行临界区或 `HardFault_Handler`，也能进入 `NMI_Handler`。

- **典型场景**。STM32G474 启用时钟安全系统（CSS）后，外部高速时钟 HSE 失效会触发 NMI。如果系统时钟直接或经 PLL 依赖 HSE，硬件会自动切到内部 HSI16。软件可在 `NMI_Handler` 里记录故障，并将系统切到安全状态。
- **处理要点**。先确认触发源，做必要的处理。以时钟故障为例，处理后要清除 CSS 中断标志，否则返回后会再次进入 NMI。

[ST Cortex-M4 编程手册](https://www.st.com/resource/en/programming_manual/DM00046982-.pdf#page=37) · [STM32G4 参考手册 RM0440 §7.2.9](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=280)
