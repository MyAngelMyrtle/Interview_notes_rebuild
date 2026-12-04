# FreeRTOS 内核机制

本文以本地 FreeRTOS V10.5.1 单核 Cortex-M3 移植为例。栈布局、临界区和调度细节以具体版本和端口为准。

## 1 列表

### 1.1 列表分类

| 大类 | 回答的问题 | 包含内容 |
| --- | --- | --- |
| State List（状态链表） | 任务现在处于什么状态？ | Ready、Delayed、Overflow Delayed、Suspended、Termination |
| Event List（事件链表） | 任务正在等什么事件？ | Queue、Semaphore、Mutex 等对象内部的等待链表 |

它们分别对应 TCB 的两个列表项：

```c
xStateListItem   // 挂 State List：管理任务状态
xEventListItem   // 用于事件等待链表，也可挂入待就绪链表
```

### 1.2 State List

| 分类                                         | 典型变量                                                                                    | 作用                               |
| --- | --- | --- |
| Ready List（就绪链表）                           | `pxReadyTasksLists[ configMAX_PRIORITIES ]`                                             | 存放已就绪、可运行的任务                     |
| Delayed / Overflow Delayed List（延时/溢出延时链表） | `xDelayedTaskList1`、`xDelayedTaskList2`；`pxDelayedTaskList`、`pxOverflowDelayedTaskList` | 两个实际容器；两个指针分别标识当前周期与跨 Tick 溢出的任务 |
| Suspended List（挂起链表）                       | `xSuspendedTaskList`                                                                    | 存放没有确定唤醒时间的任务                    |
| Termination List（待删除链表）                    | `xTasksWaitingTermination`                                                              | 存放等待 Idle Task 回收资源的已删除任务        |

### 1.3 Event List

事件等待链表通常属于 Queue、Semaphore、Mutex 等内核对象：

```c
xTasksWaitingToSend
xTasksWaitingToReceive
```

一个在内核对象上等待且有超时的任务可同时挂在两个链表中：

```text
Task TCB
├── xStateListItem → Delayed List    // 管理超时
└── xEventListItem → Event List      // 管理事件唤醒
```

`xStateListItem` 与 `xEventListItem` 是两个独立节点，因此任务可以同时处于一个状态链表和一个事件链表中；但同一个 `ListItem_t` 在同一时刻只能属于一个 `List_t`。
调度暂停时，某些唤醒路径把 `xEventListItem` 挂入 `xPendingReadyList`，原 `xStateListItem` 此时留在原链表。`xTaskResumeAll()` 取出待就绪节点，再移除原状态节点并加入 Ready List。见本地 [tasks.c](D:/Users/86137/Desktop/2027秋招/FreeRTOS/Despacito/006/FreeRTOS/src/tasks.c:2198)。

## 2 任务创建

### 2.1 xTaskCreate（动态）

```c
BaseType_t xTaskCreate(
    TaskFunction_t pxTaskCode,          // 任务函数（函数指针）
    const char * const pcName,          // 任务名字（调试用）
    const configSTACK_DEPTH_TYPE usStackDepth, // 栈深度，单位为 StackType_t 个数
    void * const pvParameters,          // 传给任务函数的参数
    UBaseType_t uxPriority,             // 优先级
    TaskHandle_t * const pxCreatedTask  // 任务句柄存这里
);
```

内核使用 `pvPortMalloc()` 分配 TCB，使用 `pvPortMallocStack()` 分配栈。后者默认映射到 `pvPortMalloc()`，也可独立配置。实际内存来源由所选分配器决定。此版本默认 `configSTACK_DEPTH_TYPE` 为 `uint16_t`。

### 2.2 xTaskCreateStatic（静态）

```c
TaskHandle_t xTaskCreateStatic(
    TaskFunction_t pxTaskCode,
    const char * const pcName,
    const uint32_t ulStackDepth,
    void * const pvParameters,
    UBaseType_t uxPriority,
    StackType_t * const puxStackBuffer,   // 栈内存
    StaticTask_t * const pxTaskBuffer     // TCB内存
);
```

静态创建由调用者提供任务栈缓冲区和 TCB 缓冲区，它们须在任务存活期间保持有效。

> [!warning] 本端口的任务栈深度以 `StackType_t` 元素数表示，每个元素 4 字节。使用其他端口或 CMSIS-RTOS 等封装时，核对接口单位。

## 3 关闭调度器与临界区的区别

以下针对本地单核 Cortex-M3 端口，且调度器正常运行。

| 对比项 | `vTaskSuspendAll()` | `taskENTER_CRITICAL()` |
| --- | --- | --- |
| 机制 | 增加 `uxSchedulerSuspended`，暂不切换任务 | 提升 `BASEPRI` 屏蔽一部分异常，由嵌套计数控制退出 |
| ISR | 照常运行，某些唤醒通过待就绪链表延后处理 | 优先级达到屏蔽阈值的 ISR 暂缓，更紧急的 ISR 仍可进入 |
| Tick | 实际进入的 SysTick ISR 累计 `xPendedTicks`，恢复时处理 | SysTick 可先挂起。屏蔽期间若多次到零，单个挂起位无法记录每次事件 |
| 保护共享数据 | 可阻止任务切换，ISR 仍可访问 | 只隔离任务和被屏蔽的 ISR |
| 阻塞操作 | 不调用可能阻塞或需要调度的 API，按各接口约束使用 | 临界区应短且不阻塞 |
| 恢复 | `xTaskResumeAll()` 处理待就绪任务和待处理节拍 | 最外层退出解除 `BASEPRI` 屏蔽，已挂起的异常随后可被受理 |

### 3.1 BASEPRI 屏蔽谁

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
#define configMAX_SYSCALL_INTERRUPT_PRIORITY ( 5 << 4 )    /* 0x50 → BASEPRI */
#define configKERNEL_INTERRUPT_PRIORITY      ( 15 << 4 )   /* 0xF0 → SysTick/PendSV */
```

| 数值 | 临界区内 | 能否调 API |
| --- | --- | --- |
| 0~4 | ✅ 能打断 | ❌ 禁止 |
| 5~15 | 被屏蔽（含 5） | 可使用对应的 `FromISR` API |
| NMI / HardFault | 可进入 | 禁止 |

**数值越小优先级越高**，在此 4 位优先级示例中，`BASEPRI` 屏蔽数值 5～15 的可配置异常，数值 0～4 的可配置异常仍可进入。`PRIMASK`（`cpsid i`）屏蔽所有可配置优先级的异常，NMI 和 HardFault 仍可进入。Cortex-M0 没有 `BASEPRI`，常用 `PRIMASK` 实现临界区。

临界区靠嵌套计数，最外层退出才开中断：

```c
/* vPortEnterCritical() 的核心操作 */
portDISABLE_INTERRUPTS();
uxCriticalNesting++;

/* vPortExitCritical() 的核心操作 */
if (--uxCriticalNesting == 0) {
    portENABLE_INTERRUPTS();
}
```

本例将已实现的优先级位用于抢占优先级。写 `BASEPRI` 时使用寄存器编码 `5 << 4`，通过 CMSIS 设置 IRQ 优先级时使用未移位的逻辑值。`BASEPRI = 0` 解除该寄存器的屏蔽。

### 3.2 怎么选

| 场景 | 选择依据 |
| --- | --- |
| 任务间共享资源 | 需要等待或操作较长时优先考虑互斥量。短且不阻塞的操作可用临界区 |
| 与 ISR 共享数据 | 先检查该 ISR 是否会被 `BASEPRI` 屏蔽。仍可进入的 ISR 需要单独的同步或所有权设计 |
| 短时间暂停任务切换 | `vTaskSuspendAll()` 保持 ISR 可运行。允许执行哪些操作须遵守内核 API 约束 |
| ISR 内短时屏蔽可屏蔽异常 | 将 `portSET_INTERRUPT_MASK_FROM_ISR()` 返回的旧值传给 `portCLEAR_INTERRUPT_MASK_FROM_ISR()` 恢复。遵守端口优先级约束 |

### 3.3 代价

临界区会延迟被屏蔽的 ISR。单个 SysTick 事件可在解除屏蔽后服务。屏蔽期间多个 SysTick 事件合并为一个挂起请求时，RTOS 可能少计节拍。暂停调度器让实际 Tick ISR 继续记账，恢复时处理待就绪任务和节拍的成本取决于积累的工作量。

## 4 SysTick

```c
void xPortSysTickHandler( void )
{
    portDISABLE_INTERRUPTS();
    {
        /* 处理一个节拍，并判断是否需要请求调度。 */
        if( xTaskIncrementTick() != pdFALSE )
        {
            /* 进行上下文切换。将 PendSV 中断设置为挂起状态。 */
            portNVIC_INT_CTRL_REG = portNVIC_PENDSVSET_BIT;
        }
    }
    /* 清零 BASEPRI，解除本 ISR 临时设置的中断屏蔽； */
    portENABLE_INTERRUPTS();
}
```

### 4.1 硬件原理

SysTick 是 24 位递减计数器。从 1 计到 0 时置位 `COUNTFLAG`。若 `TICKINT` 使能，同一次事件会请求 SysTick 异常。下一计数周期从 `LOAD` 重装。

| 特性   | 意义                     |
| --- | --- |
| 独立计数 | 由所选时钟驱动，低功耗期间是否继续计数取决于时钟与睡眠模式 |
| 自动重装 | 正常启用且重装值有效时，事件周期为 `LOAD + 1` 个 SysTick 时钟 |
| 硬件触发 | 硬件计数独立于任务执行。SysTick ISR 和 RTOS 节拍更新可能因中断屏蔽或抢占而延迟 |

`LOAD = 时钟频率 / 节拍频率 - 1`（例如 SysTick 时钟 72 MHz、节拍频率 1 kHz 时，`LOAD = 71999`）。
## 5 PendSV，SVC

### 5.1 三个专用异常

| 异常 | 作用 | 触发 | 优先级 |
| --- | --- | --- | --- |
| SVC (11) | 本端口用来启动第一个任务 | `svc 0` | 可配置，本端口启动函数未显式设置 |
| PendSV (14) | **上下文切换** | 写 ICSR | 最低 |
| SysTick (15) | 时基 | 计数器到 0 | 最低 |

### 5.2 PendSV 是什么

向 `SCB->ICSR.PENDSVSET`（bit 28）写 1 可挂起 PendSV，向 `PENDSVCLR`（bit 27）写 1 可清除挂起。`taskYIELD()` 的本地实现置位后执行 `DSB` 和 `ISB`。SysTick ISR 在退出前直接置位。

```c
portNVIC_SHPR3_REG |= portNVIC_PENDSV_PRI;   /* 15 << 4 = 0xF0，最低 */
```

### 5.3 为什么要优先级最低

1. **让切换发生在适合切换任务上下文的时机**。Handler 用 MSP，任务用 PSP。其他 ISR 退出到可受理 PendSV 的时机后，PendSV 才处理待切换的任务上下文。
2. **合并切换请求**：PendSV有多个唤醒源，但 pending 只有一位，从而最终只执行一次 PendSV（惰性切换，执行前同时存在的挂起请求合并为一次）
3. **不抬高中断延迟**：PendSV 优先级最低，避免多个切换拉长中断响应时间。

同优先级防的是抢占。从Systick 到 PendSV，返回时使用尾链，可以复用当前任务已经保存在 PSP 上的异常帧，不经一次完整出栈再压栈

### 5.4 切换时序

```text
① A 运行（Thread / PSP）
② SysTick：硬件压 R0-R3/R12/LR/PC/xPSR 到 A 的栈；返回真 → 置 PENDSVSET
③ SysTick 退出 → 尾链进入 PendSV
④ PendSV：保存 r4-r11 → 栈顶写回 TCB → vTaskSwitchContext 选 B
⑤ 恢复 B 的 r4-r11 → msr psp → bx r14
⑥ 硬件弹出 B 的 8 个寄存器 → B 继续运行
```

> [!note] 压栈归属
> 由**第一个打断任务的异常**完成（这里是 SysTick），不是 PendSV；压到 PSP（任务栈）。不切换也照压、退出时弹回 —— Cortex-M3/M4 在理想条件下的异常进入延迟典型为约 12 个周期，其中包含多项异常进入操作。尾链进入 PendSV 时**复用同一份帧**。

**这个细节其实还挺重要，很多八股说当前任务的PSP压栈在PendSV完成，其实不是，这取决于哪个异常最先从 Thread 进入 Handler**
### 5.5 汇编

```asm
mrs   r0, psp                /* 取任务栈顶 */
isb
ldr   r3, =pxCurrentTCB
ldr   r2, [r3]
stmdb r0!, {r4-r11}          /* 在旧任务栈保存寄存器 */
str   r0, [r2]               /* 将任务栈顶写回 TCB */
stmdb sp!, {r3, r14}         /* 在 MSP 上保护地址和 EXC_RETURN */
mov   r0, #0x50              /* 本例的系统调用屏蔽阈值 */
msr   basepri, r0
bl    vTaskSwitchContext
movs  r0, #0
msr   basepri, r0
ldmia sp!, {r3, r14}
ldr   r1, [r3]
ldr   r0, [r1]
ldmia r0!, {r4-r11}
msr   psp, r0
isb
bx    r14
```

见本地 [port.c](D:/Users/86137/Desktop/2027秋招/FreeRTOS/Despacito/006/FreeRTOS/port/port.c:400)。

### 5.6 硬件压栈的 8 个寄存器 + 软件压栈的 8 个寄存器

**这里不举例带FPU的情况，想了解自己去搜**

| 保存者 | 寄存器                  | 原因                |
| --- | --- | --- |
| 硬件  | R0-R3、R12、LR、PC、xPSR | 异常进入自动压栈          |
| 软件  | R4-R11               | callee-saved，硬件不压 |

```text
高地址  [xPSR PC LR R12 R3 R2 R1 R0]   ← 硬件帧（SysTick 进入时）
         [R4~R11                   ]   ← 软件追加，SP 指这里
```

尾链时两者**共用同一份硬件帧**，不会压两次。若 PendSV 由 `taskYIELD()` 直接从任务触发，压栈就发生在 PendSV 进入时 —— 规则始终是"第一个打断任务的异常负责压栈"。实际切换开销依端口、存储器和调度配置而变。支持 FPU 的端口还需考虑任务是否使用浮点以及浮点上下文保存方式。

### 5.7 SVC：只做一次"进门"

调度器启动的最后一步：

```asm
ldr r0, =0xE000ED08
ldr r0, [r0]
ldr r0, [r0]
msr msp, r0
cpsie i
cpsie f
dsb
isb
svc 0
```

SVC Handler 的上下文恢复路径。

```asm
ldr   r3, =pxCurrentTCB
ldr   r1, [r3]
ldr   r0, [r1]
ldmia r0!, {r4-r11}
msr   psp, r0
isb
movs  r0, #0
msr   basepri, r0
orr   r14, #0xd
bx    r14
```

**本质：把"进入第一个任务"伪造成一次异常返回**，栈上的 8 个寄存器帧由 `pxPortInitialiseStack` 提前摆好。

**本端口为什么用 SVC 启动首任务**：SVC 进入 Handler 后恢复软件保存的寄存器，并设置 PSP。通过 `EXC_RETURN` 异常返回时，硬件切到 Thread 模式、使用 PSP 并弹出预置异常帧。普通跳转不会执行这些异常返回动作。

| EXC_RETURN | 返回 | 栈 | FP |
| --- | --- | --- | --- |
| 0xFFFFFFF1 | Handler | MSP | 无 |
| 0xFFFFFFF9 | Thread | MSP | 无 |
| 0xFFFFFFFD | Thread | PSP | 无 |
| …E1 / E9 / ED | 同上 | 同上 | 有 |

### 5.8 一次切换的完整链路

```text
① 请求：某处写 ICSR（PENDSVSET）        ← 只登记，不切换
② 受理：PendSV handler 执行（5.5 的汇编）
③ 决策：bl vTaskSwitchContext() → 选下一个任务
④ 恢复：新任务 r4-r11、PSP → bx r14
```

### 5.9 请求方：谁写 ICSR

| 场景 | 入口 |
| --- | --- |
| 任务主动让出 | `taskYIELD()` |
| API 内部触发 | `portYIELD_WITHIN_API()` |
| ISR 唤醒更高优先级任务 | `portYIELD_FROM_ISR()` |
| SysTick 节拍到期 | `xPortSysTickHandler`（条件见 5.11） |
| 调度器恢复 | `xTaskResumeAll()` 处理 `xYieldPending` |

这张表**只负责"请求"**，不会立刻切换到PendSV中

### 5.10 为什么"请求"与"执行"要分两段

假设让 SysTick 直接切：

1. 切换代码写进 ISR → ISR 变长，其他中断延迟增大
2. 中断嵌套时切换点不确定 → 可能在中断链中间切栈
3. 多个唤醒源无法合并 → 每来一个请求就切一次
4. 没有统一切换点 → 调试钩子、运行时统计都难做

本端口通过写 `PENDSVSET` 请求切换。PendSV 在异常优先级允许时执行，已有多个请求可合并处理。

### 5.11 SysTick → PendSV 的触发条件

`xTaskIncrementTick()` 返回真只有三种情况：

```c
/* 1. 到期任务优先级严格高于当前任务 */
if( pxTCB->uxPriority > pxCurrentTCB->uxPriority ) xSwitchRequired = pdTRUE;
/* 2. 当前优先级就绪任务 > 1（时间片轮转） */
if( listCURRENT_LIST_LENGTH( &pxReadyTasksLists[ pxCurrentTCB->uxPriority ] ) > 1U ) ...
/* 3. 存在欠账 */
if( xYieldPending != pdFALSE ) ...
```

| 场景 | 返回 | PendSV |
| --- | --- | --- |
| 无任务到期，且无轮转或待切换请求 | FALSE | ❌ |
| 有待切换请求，且已启用抢占、调度器未暂停 | TRUE | ✅ |
| 只有更低优先级任务到期，且无其他切换条件 | FALSE | ❌ |
| 更高优先级任务到期 | TRUE | ✅ |
| 同优先级且开时间片 | TRUE | ✅ |
| 调度器挂起 | FALSE | ❌（记 `xPendedTicks`） |
| 协作式（`PREEMPTION=0`） | FALSE | ❌ |

上表描述本版本的 Tick 路径。超时解阻塞分支使用 `>`，同优先级 Tick 轮转由时间片分支处理。恢复调度器处理待就绪链表时使用 `>=`。PendSV 挂起请求不绑定某个任务，`vTaskSwitchContext()` 运行时按就绪列表选择。

### 5.12 面试速答

| 问题               | 答案                                  |
| --- | --- |
| PendSV 是什么       | 可软件挂起的异常，专用于切换，优先级最低                |
| 为什么不在 SysTick 里切 | 延迟到所有 ISR 之后、合并请求、避免中断中切栈           |
| 硬件保存哪些           | R0-R3、R12、LR、PC、xPSR                |
| 为何软件还要存 r4-r11   | callee-saved，硬件不压                   |
| `0xFFFFFFFD`     | Thread + PSP + 无 FP                 |
| 尾链               | 退出时不回任务，直接进下一个 pending 异常           |
| SysTick 何时请求切换   | 更高优先级到期 / 同优先级可轮转 / `xYieldPending` |
| `xYieldPending`  | 记录"该切但当时不能切"的欠账                     |

*callee-saved是啥？*


*简单解释一下，通用寄存器分为两组，R0-R3、R12、LR、标志位是**caller-saved**（调用者保存）**R4-R11**、SP属于**callee-saved**（被调用者保存），caller-saved被调用函数可以随意破坏；调用者若想保留，**需要自己提前存**，而callee-saved被调用函数若要用，**必须先保存、返回前恢复**，保证调用前后值不变。为什么这么干呢？因为 **R0-R3、R12**用于传参、返回值、临时计算 —— 每个函数都在用，若由被调用者保存，几乎每个函数都要多存 5 个寄存器，代价巨大。所以约定「谁要跨调用保留，谁自己存」- **R4-R11**被编译器用来放**长期变量**（循环计数器、跨调用的局部变量）。这类变量一旦调用发生就得保留，交给被调用者保存最划算 —— 它只在**真的用到**时才压栈。对于普通中断来说，如果编译器生成的序言使用了**R4-R11**，会自己完成push/pop，但是**在沟槽的任务切换中，没有被调用者能恢复callee-saved**（切换后不会返回原处），所以只能显式地切换。*


**这一大坨可以简单了解，我觉得正常人不会问这个**

## 6 xPendedTicks

调度器挂起时 SysTick 仍中断，但只记账：

```c
if( uxSchedulerSuspended == pdFALSE ) { /* 正常处理 */ }
else                                  { ++xPendedTicks; }
```

`xTaskResumeAll()` 逐拍回放：

```c
do { if( xTaskIncrementTick() != pdFALSE ) xYieldPending = pdTRUE; } while( --xPendedCounts );
xPendedTicks = 0;
```

| 内容 | 本版本恢复调度器时的处理 |
| --- | --- |
| Tick 计数与回绕 | 每次递增并在计数归零时交换延时链表。直接加 N 可能越过回绕点 |
| 到期任务 | 依次处理已到期任务，按对应条件记录切换请求 |
| Tick Hook | 启用时在实际 Tick ISR 中执行，包含暂停调度期间。恢复时逐拍处理不会重复调用它。本工程的 Hook 配置为关闭 |

恢复过程在临界区内处理这些推迟的工作。见本地 [tasks.c](D:/Users/86137/Desktop/2027秋招/FreeRTOS/Despacito/006/FreeRTOS/src/tasks.c:2852)。

## 7 调度方式

### 7.1 三种调度方式简述

- 抢占式：高优先级任务就绪时在最近的调度点抢占当前任务
- 时间片轮转：同优先级任务按tick轮流运行
- 协作式：任务不让出CPU，高优先级任务就绪也不能自动抢占，必须等待当前任务阻塞或者主动让出（`taskYIELD()`）

### 7.2 抢占式

每个优先级维护一条`Ready`链表，调度时先找到最高优先级的非空链表
- 抢占主要在内核调度点发生，场景如下
- [1]内核API改变任务状态/优先级
- [2]Systick到期，处理延时超时/时间片
- [3]任务主动阻塞，删除，挂起或调用`taskYIELD()`
- [4]ISR唤醒任务后显式调用`portYIELD_FROM_ISR()`
具体举例：

| 场景                                      | 内核立即动作                                  | 实际切换时机                          |
| --- | --- | --- |
| 任务主动阻塞、延时、删除、挂起                         | 通常调用 `portYIELD_WITHIN_API()`，请求 PendSV | 临界区退出后进入 PendSV                 |
| 用户调用 `taskYIELD()`                      | 立即请求 PendSV                             | 进入 PendSV 后重新选择任务；可能仍选当前任务      |
| 任务中队列、信号量、通知唤醒高优先级任务                    | 抢占开启时自动请求 PendSV                        | 内核临界区退出后进入 PendSV               |
| 任务创建、恢复、优先级改变 | 依 API 和优先级条件请求切换。恢复同优先级任务、降低当前任务优先级也可能请求切换 | PendSV 可受理后执行 |
| SysTick 判断需要切换                          | SysTick Handler 直接写 `PENDSVSET`         | SysTick 退出后进入 PendSV            |
| ISR 调用 `portYIELD_FROM_ISR(pdTRUE)`     | ISR 内请求 PendSV                          | 当前 ISR 退出后进入 PendSV             |
| ISR 唤醒高优先级任务但没调用 `portYIELD_FROM_ISR()` | 只设置 `xYieldPending`                     | 通常等下一次 SysTick 或其他调度点才请求 PendSV |
| 调度器被挂起时发生上述调度                           | 记录 `xYieldPending` 或 Pending Ready 任务   | `xTaskResumeAll()` 后处理          |

#### 7.2.1 调度器请求延后
- **临界区通过BASEPRI屏蔽PendSV等低优先级异常**，即使用户在内核API请求Yield，PendSV也需要临界区推出后才能执行
- **调度器挂起**后不会让任务发生上下文切换，此时PendSV即使执行，也会恢复原任务，等调度器恢复后再处理调度请求
`vTaskSwitchContext()`源码如下：

```c
if( uxSchedulerSuspended != pdFALSE )
{
    xYieldPending = pdTRUE;
}
```

- 如果不想记上面那个表格，可以记这个：

```text
任务上下文中的阻塞、删除、挂起和 `taskYIELD()` 会主动请求 PendSV；状态或优先级改变时按各 API 的条件决定是否请求；SysTick 只在判定需要切换时请求；ISR 则必须在退出前显式调用 `portYIELD_FROM_ISR()`，否则只留下待调度标志，通常等到下一次 SysTick 才处理。
```
### 7.3 时间片轮转

抢占与时间片都启用时，Tick 发现当前优先级有多个就绪任务，便请求在同优先级就绪任务中轮转。新任务开始运行和 Tick 边界可能错开，也可能提前阻塞或被更高优先级任务抢占，因此每次实际运行时间未必等于 1 tick。

### 7.4 协作式

任务一旦开始运行，会一直占着CPU，直到它自己主动调用`taskYIELD()`让出，或自己进入阻塞（等信号量等），调度器才有机会切换。**即使有更高优先级的任务已就绪，只要当前任务不主动让，调度器也无法打断它。**

## 8 队列

### 8.1 队列结构

```c
typedef struct QueueDefinition
{
    int8_t *pcHead;          // 队列存储区起始地址
    int8_t *pcWriteTo;       // 下一个要写入的位置
    union
    {
	    //如果是队列，环形缓冲区
        struct
        {
            int8_t *pcTail;      // 存储区末尾之后的位置，内存哨兵，防止溢出
            int8_t *pcReadFrom;  // 上一次读取的位置
        } xQueue;
        
        //信号量/互斥量，记录互斥量携带者，递归互斥量数
        struct
        {
            TaskHandle_t xMutexHolder;
            UBaseType_t uxRecursiveCallCount;
        } xSemaphore;
    } u;
    List_t xTasksWaitingToSend;     // 谁等着发的列表
    List_t xTasksWaitingToReceive;  // 谁等着收的列表
    volatile UBaseType_t uxMessagesWaiting; // 当前队列中有效 item个数
    UBaseType_t uxLength;                   // 队列容量
    UBaseType_t uxItemSize;                 // 每个 item 大小
    
    volatile int8_t cRxLock;
    volatile int8_t cTxLock;
} Queue_t;
```

### 8.2 信号量

信号量，互斥量本质都是`Queue_t`，区别主要在于以下字段

- `uxLength`：最大容量；
- `uxMessagesWaiting`：当前可用计数；
- `uxItemSize`：三者都为 0，不复制用户数据；
- 此版本内部用 `pcHead == queueQUEUE_IS_MUTEX` 识别 mutex。源码里的 `uxQueueType` 是 `pcHead` 的宏别名。
- `xMutexHolder`：只有 mutex 使用，记录当前持有者；
- `uxRecursiveCallCount`：只有递归 mutex 使用。

|对象|`uxLength`|`uxMessagesWaiting`|`uxItemSize`|特殊字段|创建时计数|
| --- | --- | --- | --- | --- | --- |
|二值信号量|1|0 或 1|0|无所有者|通常为 0|
|计数信号量|配置的最大计数 N|0～N|0|无所有者|可指定初始值|
|普通互斥量|1|0 或 1|0|`xMutexHolder`|1|
|递归互斥量|1|0 或 1|0|`xMutexHolder`、`uxRecursiveCallCount`|1|

它们共用同一组等待链表。
`xTasksWaitingToSend`
`xTasksWaitingToReceive`

信号量 Take 失败时，任务进入 `xTasksWaitingToReceive`。互斥量 Take 失败时使用同一套等待链表。

| 属性 | 二值信号量 | 计数信号量 |
| --- | --- | --- |
| 队列长度                  | 1      | max_count     |
| `uxMessagesWaiting`范围 | 只能是0或1 | 0 ~ max_count |


> 二值信号量保存 0 或 1，计数信号量可保存 0 至最大计数。两者在 `Queue_t` 中用 `uxMessagesWaiting` 保存计数，无需为用户数据分配队列存储。任务版 `xSemaphoreGive()` 映射到 `xQueueGenericSend()`，`xSemaphoreTake()` 映射到 `xQueueSemaphoreTake()`。互斥量还通过这些路径处理持有者和优先级继承。ISR 释放信号量使用 `xSemaphoreGiveFromISR()`。见本地 [semphr.h](D:/Users/86137/Desktop/2027秋招/FreeRTOS/Despacito/006/FreeRTOS/inc/semphr.h:298)。

### 8.2.1 二值信号量

- 任意任务或合法 ISR 都能 Give；
- Give 和 Take 不需要是同一任务；
- 已经为 1 时再次 Give，返回 `errQUEUE_FULL`。

*现代`xSemaphoreCreateBinary()`创建后是空的（uxMessagesWaiting = 0），需要手动Give后才为1*

应用：

|场景|使用方式|
| --- | --- |
|ISR 通知任务|ISR Give，任务 Take|
|一次性事件|任务或 ISR Give，任务 Take|
|中断下半部触发|ISR 唤醒处理任务|
|两个任务简单同步|一方 Give，另一方 Take|
|表示“条件已经满足”|不传递实际数据|

### 8.2.2 计数信号量

- 每次成功 Give/Take 增加或消耗一个计数；
- 一次计数只能唤醒一个等待任务；
- 达到最大计数后再次 Give，返回 `errQUEUE_FULL`。

初始化时直接保存初始计数`uxMessagesWaiting = uxInitialCount;`

|场景|例子|
| --- | --- |
|管理 N 个相同资源|5 个 DMA buffer、4 个连接槽位|
|生产者/消费者计数|生产者 Give，消费者 Take|
|统计事件数量|每发生一次事件增加一个 token|
|限制并发数量|创建 N 个许可，每个任务 Take 一个|
|ISR 脉冲计数|多次中断累计为多个 token|

### 8.3 互斥量

- 创建后计数`uxMessagesWaiting`为 1，表示锁可用；
- `xMutexHolder` 记录当前持有者；
- TCB 的 `uxMutexesHeld` 记录任务持有多少把 mutex；
- 获取成功后设置持有者；
- 释放时清除持有者；
- 支持优先级继承；
- 不能用于 ISR；
- 不能把一个任务获取的 mutex 交给另一个任务 Give。

| 场景         | 例子                |
| --- | --- |
| 保护共享变量     | 全局配置结构体           |
| 保护外设访问     | SPI、I2C、串口总线      |
| 保护状态机      | 多个任务修改同一状态        |
| 保护文件或协议上下文 | 网络连接状态、Modbus 上下文 |
| 任务间互斥访问资源  | 同一资源的读写保护         |

### 8.4 三个对象从Give到Take的内核路径

```text
Give
    -> 修改 uxMessagesWaiting
    -> 检查等待者
    -> 唤醒最高优先级等待者
    -> 加入 Ready List
    -> 必要时(即唤醒的任务优先级更高时) PendSV

Take
    -> 检查 uxMessagesWaiting
    -> 有 token 则消耗（否则进入Delay链表或者Suspend链表）
    -> 返回成功

```

总结：

|问题|二值信号量|计数信号量|互斥量|
| --- | --- | --- | --- |
|是否保存数据|否|否|否|
|token 最大数量|1|N|1|
|是否记录所有者|否|否|是|
|Give/Take 是否需同一任务|否|否|必须由持有者释放|
|是否支持优先级继承|否|否|是|
|是否可用于 ISR|可以|可以|不可以|
|Give 已满时|失败|失败|正常持有者不应重复 Give|
|主要用途|事件同步|资源计数|共享资源保护 |

### 8.5 递归互斥量(Recursive Mutex)

同一任务重复获取普通互斥量会失败或等待。零超时立即失败，有限超时在期限内等待，无限等待可能造成自死锁。递归互斥量须用 `xSemaphoreTakeRecursive()` 和 `xSemaphoreGiveRecursive()`，且释放次数要与获取次数匹配。

典型触发场景:**驱动层函数自带加锁**,而**业务层又想把多次驱动调用包成一个原子操作**,导致同一个任务对同一把锁嵌套 take。

- 普通互斥量的语义是:**"锁是否空闲"决定能不能拿**,不关心请求者是谁。
- 递归互斥量的语义是:**"锁是否空闲,或者持有者是不是我自己"决定能不能拿**——多了一层"身份识别"。

## 9.任务通知

任务通知是 FreeRTOS 中最轻量的任务间同步机制。它没有独立内核对象，通知值和通知状态直接嵌在目标任务 TCB 中，适合点对点通知、轻量计数和携带 32 位状态值。

- `ulNotifiedValue`:一个(或多个,新版支持多组通知)32位整数,存"通知的内容"
- `ucNotifyState`:三态标记,`taskNOT_WAITING_NOTIFICATION` / `taskWAITING_NOTIFICATION` / `taskNOTIFICATION_RECEIVED`

- 一个通知索引只能有一个接收任务
- 不能排队保存多个数据项
- 覆盖可能丢数据
- 通知计数可能回绕
- 依赖目标任务生命周期

| 场景           | 是否适合         |
| --- | --- |
| ISR 通知指定任务   | 非常适合         |
| 任务给另一个任务发命令码 | 非常适合         |
| 一个消费者统计事件数量  | 适合           |
| 降低 RAM 和切换开销 | 适合           |

## 10.从SVC到FreeRTOS第一次启动

### 10.1 启动过程

#### 1. 创建 Idle Task，进入移植层启动函数

`vTaskStartScheduler()` 至少会创建 Idle Task。如果启用了软件定时器，还会创建 Timer Task。

然后通过端口宏设置中断屏蔽并调用：

```c
xPortStartScheduler();
```

#### 2. 配置 PendSV、SysTick，启动节拍

`xPortStartScheduler()` 会：

1. 把 PendSV 和 SysTick 设为最低中断优先级；
2. 配置 SysTick；
3. 初始化临界区嵌套计数；
4. 调用 `prvPortStartFirstTask()`。

源码：

```c
portNVIC_SHPR3_REG |= portNVIC_PENDSV_PRI;
portNVIC_SHPR3_REG |= portNVIC_SYSTICK_PRI;

vPortSetupTimerInterrupt();

uxCriticalNesting = 0;

prvPortStartFirstTask();
```

见 [port.c (line 335)](D:/Users/86137/Desktop/2027秋招/FreeRTOS/Despacito/006/FreeRTOS/port/port.c:335)。

#### 3. 执行 `svc 0`

`prvPortStartFirstTask()` 的关键汇编：

```asm
ldr r0, =0xE000ED08
ldr r0, [r0]
ldr r0, [r0]
msr msp, r0
cpsie i
cpsie f
dsb
isb
svc 0
```

含义：

|指令|作用|
| --- | --- |
|`0xE000ED08`|VTOR，异常向量表地址|
|两次 `ldr`|取得复位时保存的初始 MSP|
|`msr msp, r0`|恢复 MSP|
|`cpsie i/f`|分别清除 PRIMASK 和 FAULTMASK，BASEPRI 另由 SVC Handler 清除|
|`svc 0`|主动触发 SVC 异常|

#### 4. SVC Handler 设置任务栈

SVC Handler 的上下文恢复路径。

```asm
ldr   r3, =pxCurrentTCB
ldr   r1, [r3]
ldr   r0, [r1]
ldmia r0!, {r4-r11}
msr   psp, r0
isb
movs  r0, #0
msr   basepri, r0
orr   r14, #0xd
bx    r14
```

主要动作：

1. 从 `pxCurrentTCB` 取得第一个任务的 TCB；
2. 从 TCB 取得任务栈顶；
3. 恢复 `r4-r11`；
4. 让 PSP 指向任务栈；
5. 清零 BASEPRI，重新允许系统调用中断；
6. 构造 `EXC_RETURN = 0xFFFFFFFD`；
7. 执行异常返回。

#### 5. 异常返回进入第一个任务

```asm
orr r14, #0xd
bx r14
```

`0xFFFFFFFD` 表示：

|项目|值|
| --- | --- |
|返回模式|Thread Mode|
|使用栈|PSP|
|FPU 扩展帧|无|

异常返回时，硬件从 PSP 指向的任务栈弹出：

```text
R0-R3、R12、LR、PC、xPSR
```

其中 PC 已经被 `pxPortInitialiseStack()` 预先设置为任务函数入口，因此 CPU 开始执行第一个任务函数。

#### 初始任务栈是谁准备的

创建任务时，`pxPortInitialiseStack()` 会手工构造一份“看起来像异常栈帧”的初始栈：

```c
--pxTopOfStack;
*pxTopOfStack = portINITIAL_XPSR;
--pxTopOfStack;
*pxTopOfStack = ((StackType_t)pxCode) & portSTART_ADDRESS_MASK;
--pxTopOfStack;
*pxTopOfStack = (StackType_t)portTASK_RETURN_ADDRESS;
pxTopOfStack -= 5; /* 为 R12、R3、R2、R1 留位，移到 R0 */
*pxTopOfStack = (StackType_t)pvParameters;
pxTopOfStack -= 8; /* 为 R4～R11 留位 */
```


所以任务函数并不是被普通 C 调用进入的，而是被“异常返回”进入的。

### 10.2 首任务为何经由 SVC 启动

如果直接执行：

```c
firstTask();
```

会有几个问题：

- 仍使用启动时的 MSP，而不是任务自己的 PSP；
- 不是从异常返回路径进入任务；
- 无法利用预先构造的硬件栈帧；
- 后续上下文切换的约定不统一。

SVC Handler 故意设置 PSP 和 `EXC_RETURN=0xFFFFFFFD`，让硬件把进入第一个任务伪造成一次异常返回。
参考：[Arm Cortex-M 中断优先级说明](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/cutting-through-the-confusion-with-arm-cortex-m-interrupt-priorities) · [Arm Cortex-M 异常进入延迟](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors)。
