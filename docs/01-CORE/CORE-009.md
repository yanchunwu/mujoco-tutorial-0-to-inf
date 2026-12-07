# CORE-009：同步可视化状态

<!--
知识资产登记
- 知识编号：CORE-009
- 知识名称：同步可视化状态
- 英文名称：Synchronizing Viewer State
- 知识层级：L1 原子知识
- 前置知识：CORE-005、CORE-006、CORE-007、CORE-008
- 核心 API：viewer.sync()
- 示例文件：viewer_sync.py
- 预计学习时间：10～15 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经能够启动被动 Viewer、自主推进物理仿真，并根据窗口的运行状态控制仿真循环的结束。

但是，目前的程序仍然存在一个问题：虽然物理仿真在不断推进，物体的位置和速度也在不断变化，但是可视化窗口中的画面可能仍然停留在初始状态。

这是因为在被动 Viewer 模式下，物理仿真状态与可视化状态并不会自动保持同步。

我们需要主动将更新后的物理仿真状态同步至 Viewer，同时处理 Viewer 中的相关交互状态。

本节将学习 `viewer.sync()`，建立物理仿真与可视化之间的状态同步机制。

## 1. 学习目标

- 理解物理仿真状态与可视化状态的区别。
- 理解被动 Viewer 为什么需要显式同步。
- 掌握 `viewer.sync()` 的使用方法。
- 能够在物理仿真循环中更新可视化状态。
- 理解物理仿真频率与可视化同步频率之间的区别。

## 2. 前置知识

- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。
- CORE-005：执行单步物理仿真。
- CORE-006：构建物理仿真循环。
- CORE-007：启动被动 Viewer。
- CORE-008：判断 Viewer 窗口运行状态。

## 3. 为什么需要同步可视化状态？

回顾上一节中的仿真程序：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running():
        mujoco.mj_step(model, data)
```

在这个程序中，每一次调用：

```python
mujoco.mj_step(model, data)
```

都会推进物理仿真，并更新 `MjData` 中的物理状态，例如：

- 物体的位置。
- 物体的速度。
- 系统的仿真时间。

然而，被动 Viewer 在独立的线程中运行，不会自动获取 Python 程序对仿真状态所做的全部修改。

因此，即使球体已经在物理仿真中落到了地面，可视化窗口也可能仍然显示球体悬浮在空中的初始状态。

为了解决这个问题，我们需要在物理仿真之后调用：

```python
viewer.sync()
```

通过该函数，Viewer 可以与当前的仿真状态进行同步。

## 4. 核心 API

```python
viewer.sync()
```

| 属性 | 说明 |
|---|---|
| 功能 | 同步物理仿真与 Viewer 的相关状态 |
| 调用对象 | Viewer 句柄 |
| 必需输入参数 | 无 |
| 返回值 | None |
| 是否推进物理仿真 | 否 |
| 是否更新可视化所需状态 | 是 |

需要注意的是，`viewer.sync()` 并不是一个单纯的图像渲染函数。

它负责在用户程序与 Viewer 之间进行状态交换，主要包括两个方向：

### 4.1 从仿真程序到 Viewer

将用户程序更新后的模型与仿真状态同步至 Viewer，使其能够显示最新的物理状态。

例如：

- 物体位置变化。
- 机器人关节状态变化。
- 仿真模型参数变化。

### 4.2 从 Viewer 到仿真程序

将 Viewer 中产生的相关交互状态同步至仿真程序。

例如：

- 用户通过图形界面修改的控制输入。
- 用户对物体施加的扰动力。
- 部分物理仿真选项的修改。

因此，`viewer.sync()` 更准确的含义是仿真程序与 Viewer 之间的状态同步，而不仅仅是刷新画面。

## 5. 实现物理仿真与可视化同步

### 5.1 准备仿真场景

继续使用之前教程中的 `scene.xml`：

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

### 5.2 编写仿真程序

创建一个名为 `viewer_sync.py` 的 Python 文件：

```python
import mujoco
import mujoco.viewer

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 启动被动 Viewer
with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running():

        # 推进物理仿真
        mujoco.mj_step(model, data)

        # 同步可视化状态
        viewer.sync()
```

在当前目录下执行：

```bash
python viewer_sync.py
```

如果使用 macOS，则执行：

```bash
mjpython viewer_sync.py
```

运行程序后，Viewer 将能够获取不断更新的物理仿真状态。

此时，球体可以在重力作用下落到地面，窗口也能够显示更新后的球体位置。

但是，由于目前没有对仿真速度进行限制，球体的下落过程可能非常快，甚至在窗口打开后就已经落到了地面。

### 5.3 新增核心代码

与上一节相比，本节只增加了一行代码：

```python
viewer.sync()
```

完整的仿真循环变为：

```python
while viewer.is_running():

    mujoco.mj_step(model, data)

    viewer.sync()
```

现在，每一次循环都会执行两个操作：

1. 推进一次物理仿真。
2. 同步更新后的仿真状态。

## 6. 理解程序执行流程

在引入 `viewer.sync()` 之后，仿真程序的执行流程如下：

```mermaid
flowchart TD
    A[加载 MjModel] --> B[创建 MjData]
    B --> C[启动被动 Viewer]
    C --> D{viewer.is_running}
    D -->|True| E[执行 mj_step]
    E --> F[更新 MjData]
    F --> G[执行 viewer.sync]
    G --> H[同步仿真与 Viewer 状态]
    H --> D
    D -->|False| I[退出仿真循环]
```

其中，`mj_step()` 和 `viewer.sync()` 分别承担不同的职责。

| 函数 | 主要职责 |
|---|---|
| `mujoco.mj_step()` | 物理计算与状态推进 |
| `viewer.sync()` | 仿真程序与 Viewer 之间的状态同步 |

这两个函数相互独立，但可以通过仿真循环进行组合。

## 7. 理解同步操作的执行顺序

在本节的仿真循环中，我们首先执行：

```python
mujoco.mj_step(model, data)
```

然后执行：

```python
viewer.sync()
```

这样可以在物理仿真状态更新之后，将最新状态同步至 Viewer。

如果交换两个函数的执行顺序：

```python
while viewer.is_running():

    viewer.sync()

    mujoco.mj_step(model, data)
```

程序通常也能够正常运行。

但是，本次同步发生在本次物理仿真之前，因此刚刚计算得到的新状态需要等到后续同步操作才能传递给 Viewer。

对于当前的基础仿真程序，我们统一采用先执行物理仿真、再同步可视化状态的方式：

```python
mujoco.mj_step(model, data)
viewer.sync()
```

需要注意的是，由于 `sync()` 也会处理来自 Viewer 的交互输入，因此在更加复杂的控制程序中，同步操作的执行顺序可以根据控制逻辑进行调整。

## 8. 物理仿真频率与可视化同步频率

在之前的教程中，我们已经学习了物理仿真步长：

```python
model.opt.timestep
```

假设物理仿真步长为：

```python
model.opt.timestep = 0.002
```

那么每秒仿真时间对应的物理仿真步数为：

$$
f_{\mathrm{physics}} = \frac{1}{0.002} = 500\ \mathrm{Hz}
$$

但是，我们并不一定需要在每一个物理仿真步之后都进行可视化状态同步。

例如，可以连续执行 10 次物理仿真，然后执行一次同步：

```python
while viewer.is_running():

    for i in range(10):
        mujoco.mj_step(model, data)

    viewer.sync()
```

此时，每经过 10 个物理仿真步，才会进行一次可视化状态同步。

对应的仿真时间间隔为：

$$
\Delta t_{\mathrm{sync}} = 10 \times 0.002 = 0.02\ \mathrm{s}
$$

即每秒仿真时间对应 50 次同步操作。

一般而言，如果每执行 N 次物理仿真进行一次同步，则：

$$
f_{\mathrm{sync}} = \frac{f_{\mathrm{physics}}}{N}
$$

假设物理仿真步长始终为 0.002 秒：

| 每次同步对应的仿真步数 | 同步时间间隔 | 每秒仿真时间的同步次数 |
|---:|---:|---:|
| 1 | 0.002 s | 500 |
| 5 | 0.010 s | 100 |
| 10 | 0.020 s | 50 |
| 20 | 0.040 s | 25 |
| 50 | 0.100 s | 10 |

需要特别注意，这里的同步频率是基于仿真时间计算的，并不代表真实世界中的显示帧率（FPS）。

Viewer 的实际渲染帧率还受到渲染线程、计算机性能、显示设备和运行速度等因素的影响。

物理仿真频率、状态同步频率和图像渲染帧率是三个不同的概念。

## 9. 参数实验

### 实验一：不执行状态同步

运行以下程序：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    for i in range(500):
        mujoco.mj_step(model, data)

    print("Simulation time:", data.time)
    print("Ball height:", data.qpos[2])

    input("Press Enter to exit...")
```

此时，终端输出的仿真时间约为 1 秒，球体高度也已经发生变化。

但是，Viewer 中的球体可能仍然显示在初始位置。

这说明物理状态已经更新，但可视化状态尚未完成同步。

### 实验二：执行一次状态同步

在上一个实验中增加一行代码：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    for i in range(500):
        mujoco.mj_step(model, data)

    print("Simulation time:", data.time)
    print("Ball height:", data.qpos[2])

    viewer.sync()

    input("Press Enter to exit...")
```

此时，Viewer 将能够显示球体经过 500 次物理仿真之后的位置。

通过对比两个实验，可以直观地理解 `viewer.sync()` 的作用。

### 实验三：改变同步间隔

分别尝试以下三种仿真循环。

每执行一次物理仿真进行一次同步：

```python
while viewer.is_running():

    mujoco.mj_step(model, data)

    viewer.sync()
```

每执行 10 次物理仿真进行一次同步：

```python
while viewer.is_running():

    for i in range(10):
        mujoco.mj_step(model, data)

    viewer.sync()
```

每执行 50 次物理仿真进行一次同步：

```python
while viewer.is_running():

    for i in range(50):
        mujoco.mj_step(model, data)

    viewer.sync()
```

观察不同同步间隔下的可视化效果和程序运行情况。

减少同步次数可以降低状态同步带来的额外开销，但也可能降低可视化状态更新和交互响应的及时性。

由于本节尚未限制仿真运行速度，三种方式的视觉差异可能并不明显。后续引入实时运行机制后，可以重新进行该实验。

## 10. 常见问题

### viewer.sync() 会推进物理仿真吗？

不会。

即使不断调用：

```python
viewer.sync()
```

也不会因此自动增加仿真时间。

物理仿真仍然需要通过 `mj_step()` 主动推进。

### 每次 mj_step() 之后都必须调用 viewer.sync() 吗？

不需要。

物理仿真可以独立运行。

如果不需要可视化，例如进行大规模离线仿真或强化学习训练，则可以完全不使用 Viewer。

如果需要可视化，也可以根据实际需求降低同步频率。

### viewer.sync() 是否等价于渲染一帧图像？

不等价。

`viewer.sync()` 负责状态同步，而实际的图像渲染由 Viewer 内部的渲染线程负责。

调用一次 `viewer.sync()` 并不意味着一定会立即生成一帧新的图像。

### 调用 viewer.sync() 时需要使用 viewer.lock() 吗？

对于本节展示的标准仿真循环，不需要额外使用 `viewer.lock()` 包裹 `viewer.sync()`。

同步函数会处理其自身所需的线程同步。

在后续直接修改 Viewer 的相机、可视化选项和其他共享资源时，我们再单独学习线程锁的使用方法。

### 为什么球体瞬间就落到了地面？

因为当前程序没有设置仿真运行速度限制。

计算机会尽可能快地执行物理仿真和状态同步，因此仿真时间可能比真实时间推进得更快。

这一问题将在下一节中解决。

## 11. 本节总结

本节新增的核心 API 为：

```python
viewer.sync()
```

将其与之前学习的知识组合：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running():

        mujoco.mj_step(model, data)

        viewer.sync()
```

至此，我们已经能够实现：

- 加载仿真模型。
- 创建仿真数据。
- 启动被动 Viewer。
- 自主推进物理仿真。
- 根据窗口状态结束仿真循环。
- 同步物理仿真与可视化状态。

这已经构成了一个最小的、具有可视化功能的自主物理仿真程序。

## 12. 掌握标准

- [ ] 能够独立调用 viewer.sync()。
- [ ] 理解物理仿真状态与可视化状态的区别。
- [ ] 理解 mj_step() 与 viewer.sync() 的不同职责。
- [ ] 能够在仿真循环中同步可视化状态。
- [ ] 知道 viewer.sync() 包含双向状态同步。
- [ ] 能够通过调整同步间隔减少同步次数。
- [ ] 能够区分物理仿真频率、状态同步频率与渲染帧率。

## 13. 参考资料

- [MuJoCo Python 官方文档 — Passive Viewer](https://mujoco.readthedocs.io/en/stable/python.html#passive-viewer)
- [MuJoCo 官方文档 — Simulation](https://mujoco.readthedocs.io/en/stable/programming/simulation.html)

## 14. 后续知识

目前，我们已经能够自主控制物理仿真，并将物理仿真状态同步至可视化窗口。

但是，当前程序仍然存在一个问题：仿真时间与真实时间并不一定保持一致。

例如，真实世界中需要一秒钟才能完成的运动，在仿真程序中可能只需要几毫秒就已经计算完成。

为了使仿真过程更加接近真实世界中的运动速度，我们需要对仿真循环的运行速度进行控制。

下一节：CORE-010：控制仿真运行速度（Real-Time Simulation）。

## 15. 本节知识结构

1. 物理仿真与可视化之间的状态交换

![本节知识结构](../../assets/0-getting-started/core-009-view-sync/view-sync.svg)

viewer.sync() 是物理仿真程序与被动 Viewer 之间的状态交换桥梁。

2. 不同同步间隔的区别

每 1 个物理仿真步同步一次

![本节知识结构](../../assets/0-getting-started/core-009-view-sync/sync-step-1.svg)

每 2 个物理仿真步同步一次

![本节知识结构](../../assets/0-getting-started/core-009-view-sync/sync-step-2.svg)

每 5 个物理仿真步同步一次

![本节知识结构](../../assets/0-getting-started/core-009-view-sync/sync-step-5.svg)

物理仿真可以高频执行，而可视化状态可以低频同步。