# CORE-010：控制仿真运行速度

<!--
知识资产登记
- 知识编号：CORE-010
- 知识名称：控制仿真运行速度
- 英文名称：Real-Time Simulation
- 知识层级：L1 基础知识
- 前置知识：CORE-005、CORE-006、CORE-007、CORE-008、CORE-009
- 核心 API：time.sleep()、time.perf_counter()
- 复用属性：model.opt.timestep、data.time
- 示例文件：real_time_simulation.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在上一节中，我们已经能够自主推进物理仿真，并通过 `viewer.sync()` 将物理仿真状态同步至可视化窗口。

但是，如果运行之前的程序，我们可能会发现，球体几乎在窗口打开的一瞬间就落到了地面。

这是因为 MuJoCo 默认不会要求仿真时间与真实时间保持一致。在没有额外限制的情况下，计算机会尽可能快地执行物理仿真。

对于大规模强化学习训练、离线数据生成等任务，我们通常希望仿真运行得越快越好。

但是，对于机器人遥操作、交互式仿真以及实时控制实验，我们往往希望仿真中的一秒钟与真实世界中的一秒钟基本一致。

本节将学习如何通过 Python 的时间管理函数控制仿真运行速度，实现近似实时仿真（Real-Time Simulation）。

## 1. 学习目标

- 理解仿真时间与真实时间之间的区别。
- 理解实时仿真的基本概念。
- 掌握 `time.sleep()` 的使用方法。
- 掌握 `time.perf_counter()` 的使用方法。
- 能够根据每次循环的实际耗时控制仿真运行速度。
- 理解实时仿真与加速仿真的适用场景。

## 2. 前置知识

- CORE-005：执行单步物理仿真。
- CORE-006：构建物理仿真循环。
- CORE-007：启动被动 Viewer。
- CORE-008：判断 Viewer 窗口运行状态。
- CORE-009：同步可视化状态。

## 3. 仿真时间与真实时间

在 MuJoCo 中，存在两种不同的时间概念。

### 3.1 仿真时间（Simulation Time）

仿真时间表示虚拟物理世界中已经经过的时间。

可以通过以下代码读取：

```python
data.time
```

每执行一次：

```python
mujoco.mj_step(model, data)
```

仿真时间就会向前推进一个物理仿真步长：

```python
model.opt.timestep
```

假设物理仿真步长为 0.002 秒，那么执行 500 次物理仿真后，仿真时间就会推进约 1 秒。

### 3.2 真实时间（Wall-Clock Time）

真实时间表示程序在现实世界中实际运行所经过的时间。

例如，计算机可能只需要 0.05 秒，就能够完成 500 次物理仿真计算。

此时：

- 仿真时间：1.0 秒。
- 真实时间：0.05 秒。

也就是说，虚拟世界中的时间推进速度是真实世界的 20 倍。

### 3.3 两种时间的区别

| 对比项 | 仿真时间 | 真实时间 |
|---|---|---|
| 英文名称 | Simulation Time | Wall-Clock Time |
| 含义 | 虚拟世界经过的时间 | 现实世界经过的时间 |
| 获取方式 | `data.time` | 通过 Python 计时函数计算 |
| 决定因素 | 仿真步长与仿真步数 | 计算性能与程序运行过程 |
| 是否必须保持一致 | 否 | 否 |

物理仿真器负责推进仿真时间，而程序运行速度决定了仿真时间与真实时间之间的关系。

## 4. 什么是实时仿真？

实时仿真是指仿真时间的推进速度与真实时间的推进速度基本一致。

例如：

- 真实世界经过 1 秒，仿真世界也经过约 1 秒。
- 真实世界经过 10 秒，仿真世界也经过约 10 秒。

为了描述仿真运行速度，我们可以定义实时因子（Real-Time Factor，RTF）：

$$
\mathrm{RTF} =
\frac{\Delta t_{\mathrm{sim}}}
{\Delta t_{\mathrm{wall}}}
$$

其中：

- $\Delta t_{\mathrm{sim}}$：经过的仿真时间。
- $\Delta t_{\mathrm{wall}}$：经过的真实时间。

根据实时因子的大小，可以将仿真运行划分为三种情况。

| 实时因子 | 运行状态 |
|---|---|
| RTF > 1 | 仿真运行速度快于真实世界 |
| RTF = 1 | 仿真运行速度与真实世界一致 |
| RTF < 1 | 仿真运行速度慢于真实世界 |

例如：

| 仿真时间 | 真实时间 | RTF |
|---:|---:|---:|
| 10 s | 1 s | 10 |
| 10 s | 10 s | 1 |
| 10 s | 20 s | 0.5 |

本节的目标是使实时因子尽可能接近 1。

这里的实时仿真指运行速度上的近似实时，而不是具有严格计算截止时间保证的硬实时系统。

## 5. 使用 time.sleep() 暂停程序

Python 的标准库 `time` 提供了一个用于暂停程序执行的函数：

```python
time.sleep(seconds)
```

例如：

```python
import time

print("Start")

time.sleep(2.0)

print("End")
```

运行程序后，将首先输出：

```text
Start
```

等待约 2 秒后，再输出：

```text
End
```

### 核心 API

```python
time.sleep(seconds)
```

| 属性 | 说明 |
|---|---|
| 所属模块 | time |
| 功能 | 暂停当前线程的执行 |
| 输入参数 | 暂停时长 |
| 时间单位 | 秒 |
| 返回值 | None |
| 是否推进物理仿真 | 否 |

例如：

```python
# 暂停 1 秒
time.sleep(1.0)

# 暂停 10 毫秒
time.sleep(0.01)

# 暂停 2 毫秒
time.sleep(0.002)
```

需要注意的是，实际暂停时间可能受到操作系统调度的影响，因此 `time.sleep()` 并不能保证绝对精确的等待时间。

## 6. 使用固定等待时间控制仿真速度

### 6.1 准备仿真场景

继续使用之前教程中的动态球体场景 `scene.xml`：

```xml
<mujoco>
    <worldbody>
        <geom type="plane" size="1 1 0.1"/>

        <body name="ball" pos="0 0 0.5">
            <freejoint/>
            <geom type="sphere" size="0.1"/>
        </body>
    </worldbody>
</mujoco>
```

本节不需要修改仿真模型。

### 6.2 编写仿真程序

创建一个名为 `real_time_simulation.py` 的 Python 文件：

```python
import time

import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running():

        # 推进物理仿真
        mujoco.mj_step(model, data)

        # 同步可视化状态
        viewer.sync()

        # 暂停一个物理仿真步长
        time.sleep(model.opt.timestep)
```

运行程序：

```bash
python real_time_simulation.py
```

如果使用 macOS，则执行：

```bash
mjpython real_time_simulation.py
```

与上一节相比，本节新增了一行代码：

```python
time.sleep(model.opt.timestep)
```

假设物理仿真步长为 0.002 秒，那么每次循环都会额外等待约 0.002 秒。

此时，球体的下落过程将更加容易观察。

### 6.3 固定等待时间存在的问题

上述程序虽然能够降低仿真运行速度，但是并不能准确实现实时仿真。

这是因为物理仿真和可视化状态同步本身也需要消耗时间。

假设：

| 操作 | 真实耗时 |
|---|---:|
| `mj_step()` | 0.3 ms |
| `viewer.sync()` | 0.2 ms |
| `time.sleep()` | 2.0 ms |
| 总耗时 | 2.5 ms |

每次循环推进了 2 毫秒的仿真时间，但是消耗了约 2.5 毫秒的真实时间。

此时：

$$
\mathrm{RTF} = \frac{2}{2.5} = 0.8
$$

因此，仿真运行速度会慢于真实世界。

为了更加准确地控制仿真速度，我们需要将物理计算和状态同步的实际耗时考虑进去。

## 7. 使用 time.perf_counter() 测量程序耗时

Python 的 `time` 模块还提供了一个高精度计时函数：

```python
time.perf_counter()
```

该函数适合用于测量程序执行所经过的时间。

例如：

```python
import time

start_time = time.perf_counter()

time.sleep(0.1)

end_time = time.perf_counter()

elapsed_time = end_time - start_time

print(elapsed_time)
```

预期输出类似于：

```text
0.1002
```

实际输出取决于操作系统和程序运行情况。

### 核心 API

```python
time.perf_counter()
```

| 属性 | 说明 |
|---|---|
| 所属模块 | time |
| 功能 | 获取高分辨率性能计时器的当前值 |
| 输入参数 | 无 |
| 返回类型 | float |
| 时间单位 | 秒 |
| 典型用途 | 测量程序执行耗时 |

需要注意的是，`time.perf_counter()` 的返回值并不表示当前的日期或时钟时间。

它的参考起点没有实际意义，我们通常只关心两次调用之间的差值：

```python
elapsed_time = end_time - start_time
```

此外，该计时器具有单调性，不会因为系统时钟被手动调整而倒退，因此适合用于仿真循环的耗时测量。

## 8. 根据计算耗时动态调整等待时间

### 8.1 基本原理

假设每次物理仿真推进的时间为：

$$
\Delta t_{\mathrm{sim}}
$$

每次循环中，物理计算与可视化同步消耗的真实时间为：

$$
\Delta t_{\mathrm{compute}}
$$

那么，为了使仿真时间与真实时间尽可能保持一致，理论上需要等待：

$$
\Delta t_{\mathrm{sleep}} =
\max(0,\Delta t_{\mathrm{sim}}-\Delta t_{\mathrm{compute}})
$$

例如，当物理仿真步长为 2 毫秒时：

| 计算耗时 | 所需等待时间 |
|---:|---:|
| 0.2 ms | 1.8 ms |
| 0.5 ms | 1.5 ms |
| 1.0 ms | 1.0 ms |
| 1.8 ms | 0.2 ms |
| 2.0 ms | 0 ms |
| 3.0 ms | 0 ms |

如果计算耗时已经超过物理仿真步长，则不再额外等待。

### 8.2 完整代码

修改 `real_time_simulation.py`：

```python
import time

import mujoco
import mujoco.viewer

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 启动被动 Viewer
with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running():

        # 记录当前循环的开始时间
        step_start = time.perf_counter()

        # 推进物理仿真
        mujoco.mj_step(model, data)

        # 同步可视化状态
        viewer.sync()

        # 计算本次循环的耗时
        elapsed = time.perf_counter() - step_start

        # 计算剩余等待时间
        time_until_next_step = model.opt.timestep - elapsed

        # 如果还有剩余时间，则暂停程序
        if time_until_next_step > 0:
            time.sleep(time_until_next_step)
```

现在，每次循环都会根据实际计算耗时动态调整等待时间。

如果计算过程消耗了 0.5 毫秒，而物理仿真步长为 2 毫秒，那么程序就只需要额外等待约 1.5 毫秒。

### 8.3 核心代码拆解

第一步：记录循环开始时间。

```python
step_start = time.perf_counter()
```

第二步：执行需要计时的操作。

```python
mujoco.mj_step(model, data)

viewer.sync()
```

第三步：计算已经消耗的时间。

```python
elapsed = time.perf_counter() - step_start
```

第四步：计算剩余等待时间。

```python
time_until_next_step = model.opt.timestep - elapsed
```

第五步：如果还有剩余时间，则暂停程序。

```python
if time_until_next_step > 0:
    time.sleep(time_until_next_step)
```

以上五个步骤共同构成了一个基础的仿真循环限速模块。

## 9. 理解程序执行流程

```mermaid
flowchart TD
    A[初始化仿真环境] --> B[启动被动 Viewer]
    B --> C{Viewer 是否仍在运行}
    C -->|True| D[记录循环开始时间]
    D --> E[执行 mj_step]
    E --> F[执行 viewer.sync]
    F --> G[计算循环耗时]
    G --> H[计算剩余等待时间]
    H --> I{剩余时间是否大于 0}
    I -->|Yes| J[执行 time.sleep]
    J --> C
    I -->|No| C
    C -->|False| K[结束仿真]
```

与 CORE-009 相比，我们并没有修改物理仿真本身，而是在仿真循环中增加了时间管理模块。

因此，运行速度控制与物理仿真计算也是两个相对独立的知识模块。

## 10. 测量实际仿真运行速度

为了验证实时仿真的效果，我们可以分别记录经过的仿真时间和真实时间，并计算实时因子。

创建一个名为 `measure_rtf.py` 的 Python 文件：

```python
import time

import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    # 记录初始时间
    wall_start = time.perf_counter()
    sim_start = data.time

    while viewer.is_running():

        step_start = time.perf_counter()

        mujoco.mj_step(model, data)

        viewer.sync()

        elapsed = time.perf_counter() - step_start

        remaining = model.opt.timestep - elapsed

        if remaining > 0:
            time.sleep(remaining)

    # 计算经过的时间
    wall_elapsed = time.perf_counter() - wall_start
    sim_elapsed = data.time - sim_start

# 计算实时因子
rtf = sim_elapsed / wall_elapsed

print(f"Simulation time: {sim_elapsed:.3f} s")
print(f"Wall-clock time: {wall_elapsed:.3f} s")
print(f"Real-Time Factor: {rtf:.3f}")
```

运行程序，等待几秒钟后关闭 Viewer。

可能得到类似的输出：

```text
Simulation time: 9.652 s
Wall-clock time: 10.000 s
Real-Time Factor: 0.965
```

以上数值仅为示例，并非实际测试结果。

如果实时因子接近 1，则说明仿真运行速度已经比较接近真实世界。

由于操作系统调度、计时误差、同步开销以及循环本身的额外开销，实际实时因子不一定严格等于 1。

## 11. 参数实验

### 实验一：不限制仿真运行速度

```python
while viewer.is_running():

    mujoco.mj_step(model, data)

    viewer.sync()
```

观察球体下落速度，并记录实时因子。

### 实验二：使用固定等待时间

```python
while viewer.is_running():

    mujoco.mj_step(model, data)

    viewer.sync()

    time.sleep(model.opt.timestep)
```

观察仿真运行速度与实验一的区别。

### 实验三：使用动态等待时间

```python
while viewer.is_running():

    step_start = time.perf_counter()

    mujoco.mj_step(model, data)

    viewer.sync()

    remaining = (
        model.opt.timestep
        - (time.perf_counter() - step_start)
    )

    if remaining > 0:
        time.sleep(remaining)
```

比较三种方式的实时因子。

一般情况下，如果计算机性能足够，动态等待时间的方式会比固定等待时间更加接近实时运行。

### 实验四：实现不同倍数的仿真速度

除了实时仿真，我们还可以主动设置目标运行速度。

例如：

```python
target_rtf = 2.0
```

表示希望仿真运行速度达到真实世界的 2 倍。

此时，每次循环对应的目标真实时间为：

```python
target_step_time = model.opt.timestep / target_rtf
```

将等待时间的计算修改为：

```python
remaining = target_step_time - elapsed
```

可以尝试以下参数：

| target_rtf | 目标运行速度 |
|---:|---|
| 0.25 | 四分之一倍速 |
| 0.5 | 半速 |
| 1.0 | 实时运行 |
| 2.0 | 二倍速 |
| 5.0 | 五倍速 |

其中，`target_rtf` 必须大于 0。

需要注意的是，这里设置的是目标运行速度，而不是计算机一定能够达到的实际运行速度。

## 12. 常见问题

### 为什么不直接修改 model.opt.timestep 控制仿真速度？

物理仿真步长决定了每一次物理计算推进多少仿真时间，同时也会影响数值积分精度、接触计算和仿真稳定性。

而运行速度控制决定的是程序在真实世界中的执行节奏。

两者承担不同的职责。

因此，如果只是希望加快或减慢仿真播放速度，通常应该优先调整仿真循环的等待时间，而不是修改物理仿真步长。

### 为什么计算耗时超过仿真步长时，不再调用 time.sleep()？

因为此时程序的运行速度已经慢于目标速度。

例如，物理仿真步长为 2 毫秒，但是完成一次物理计算需要 3 毫秒。

即使完全不等待，程序也无法在 2 毫秒内完成计算。

此时需要考虑减少计算开销、降低可视化同步频率或者优化程序。

### 为什么实时因子仍然不能严格等于 1？

因为 `time.sleep()` 的实际等待时间可能大于请求的等待时间。

此外，循环判断、函数调用和操作系统线程调度也会产生额外开销。

本节采用的是逐步限速方法，长期运行时还可能出现累计时间偏差。

更加精确的实时同步机制可以通过全局时间基准和绝对时间调度实现，这将在后续仿真工程教程中介绍。

### 强化学习训练需要实时仿真吗？

通常不需要。

对于强化学习训练、离线数据生成和批量物理仿真实验，我们通常希望在尽可能短的真实时间内完成更多的仿真步。

此时可以移除 `time.sleep()`，并根据需要关闭 Viewer。

### 实时仿真是否意味着渲染帧率为 500 FPS？

不意味着。

假设物理仿真步长为 0.002 秒，在实时运行时，每秒需要执行约 500 次物理仿真。

但是，物理仿真频率、可视化同步频率和实际渲染帧率仍然是不同的概念。

例如，一个仿真系统可以采用：

- 物理仿真频率：500 Hz。
- 可视化同步频率：50 Hz。
- 实际渲染帧率：约 50 FPS。

具体渲染帧率取决于实际运行环境。

## 13. 本节总结

本节新增了两个 Python 时间管理 API：

```python
# 获取高精度计时器的当前值
time.perf_counter()

# 暂停当前线程
time.sleep(seconds)
```

通过组合这两个函数，可以构建一个基础的实时仿真循环：

```python
while viewer.is_running():

    step_start = time.perf_counter()

    mujoco.mj_step(model, data)

    viewer.sync()

    remaining = (
        model.opt.timestep
        - (time.perf_counter() - step_start)
    )

    if remaining > 0:
        time.sleep(remaining)
```

至此，我们已经能够自主控制物理仿真的执行、可视化状态同步以及仿真运行速度。

## 14. 掌握标准

- [ ] 理解仿真时间与真实时间之间的区别。
- [ ] 理解实时因子 RTF 的含义。
- [ ] 能够使用 time.sleep() 暂停程序。
- [ ] 能够使用 time.perf_counter() 测量程序耗时。
- [ ] 理解固定等待时间存在的问题。
- [ ] 能够根据计算耗时动态调整等待时间。
- [ ] 能够测量仿真程序的实际运行速度。
- [ ] 能够设置不同的目标仿真运行速度。
- [ ] 理解实时仿真与硬实时系统之间的区别。
- [ ] 理解不同仿真任务对运行速度的不同需求。

## 15. 参考资料

- [MuJoCo Python 官方文档 — Passive Viewer](https://mujoco.readthedocs.io/en/stable/python.html#passive-viewer)
- [Python 官方文档 — time.sleep](https://docs.python.org/3/library/time.html#time.sleep)
- [Python 官方文档 — time.perf_counter](https://docs.python.org/3/library/time.html#time.perf_counter)

## 16. 后续知识

至此，我们已经完成了 MuJoCo 基础仿真运行相关的十个知识单元。

接下来，我们将不再引入新的 API，而是将之前学习的知识进行组合，构建一个完整的、能够自主推进物理仿真、实时显示画面、控制运行速度并正常退出的 MuJoCo 仿真程序。

下一节：CORE-P001：构建完整的交互式 MuJoCo 仿真程序。

## 17. 本节知识结构

1. 三种仿真运行速度控制方式

假设物理仿真步长为 2 ms，物理计算与可视化同步共消耗 0.5 ms。

不限制运行速度

![本节知识结构](../../assets/0-getting-started/core-010-real-time/no-limit.svg)

固定等待时间

![本节知识结构](../../assets/0-getting-started/core-010-real-time/fix-limit.svg)

动态等待时间

![本节知识结构](../../assets/0-getting-started/core-010-real-time/dynamic-limit.svg)

蓝色：计算耗时

绿色：等待时间

橘色：目标时间

动态等待时间会扣除已经消耗的计算时间。以上为忽略额外调度开销的理论示意。

2. 仿真时间与真实时间的关系

![本节知识结构](../../assets/0-getting-started/core-010-real-time/rtf.svg)

曲线斜率表示实时因子 RTF。斜率越大，仿真时间推进得越快。