# CORE-008：判断 Viewer 窗口运行状态

<!--
知识资产登记
- 知识编号：CORE-008
- 知识名称：判断 Viewer 窗口运行状态
- 英文名称：Checking Viewer Running Status
- 知识层级：L1 原子知识
- 前置知识：CORE-006、CORE-007
- 核心 API：viewer.is_running()
- 示例文件：viewer_running.py
- 预计学习时间：5～10 分钟
- 验证状态：待本地运行验证
-->

在上一节中，我们已经掌握了如何通过 `launch_passive()` 启动被动 Viewer，从而将物理仿真与可视化窗口的运行分离。

但是，分离之后也产生了一个新的问题：当用户关闭可视化窗口时，Python 程序并不会因此自动结束物理仿真循环。

例如，如果我们使用 `while True` 持续推进物理仿真，即使关闭了 Viewer，物理仿真仍然会在后台继续执行。

因此，我们需要一种方法来判断 Viewer 窗口是否仍然处于运行状态，并将这一状态作为物理仿真循环的结束条件。

本节将学习 `viewer.is_running()`，实现可视化窗口与物理仿真循环之间的生命周期关联。

## 1. 学习目标

- 理解 Viewer 窗口运行状态的含义。
- 掌握 `viewer.is_running()` 的使用方法。
- 能够根据窗口状态控制物理仿真循环。
- 实现关闭窗口时自动结束仿真循环。

## 2. 前置知识

- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。
- CORE-005：执行单步物理仿真。
- CORE-006：构建物理仿真循环。
- CORE-007：启动被动 Viewer。

## 3. 为什么需要判断窗口运行状态？

在 CORE-006 中，我们学习了使用 `while` 循环持续推进物理仿真：

```python
while True:
    mujoco.mj_step(model, data)
```

在 CORE-007 中，我们学习了如何启动被动 Viewer：

```python
with mujoco.viewer.launch_passive(model, data) as viewer:
    input("Press Enter to exit...")
```

现在，我们可以将这两个知识进行组合：

```python
with mujoco.viewer.launch_passive(model, data) as viewer:
    while True:
        mujoco.mj_step(model, data)
```

上述程序能够同时启动可视化窗口和物理仿真循环。

但是，`while True` 的循环条件始终成立。

即使用户关闭了可视化窗口，Python 程序仍然会不断执行 `mj_step()`。

为了让物理仿真循环能够随着窗口关闭而结束，我们需要将循环条件从固定的 `True` 修改为 Viewer 的实际运行状态。

## 4. 核心 API

MuJoCo 提供了以下方法判断被动 Viewer 是否仍在运行：

```python
viewer.is_running()
```

| 属性 | 说明 |
|---|---|
| 功能 | 判断 Viewer 是否仍然处于运行状态 |
| 调用对象 | Viewer 句柄 |
| 输入参数 | 无 |
| 返回类型 | bool |
| 返回 True | Viewer 仍在运行 |
| 返回 False | Viewer 已停止运行或关闭 |

例如：

```python
running = viewer.is_running()

print(running)
```

如果 Viewer 仍然处于运行状态，预期输出：

```text
True
```

需要注意的是，`is_running()` 判断的是 Viewer 的运行状态，而不是物理仿真是否正在执行。

即使没有调用 `mj_step()`，只要 Viewer 仍然处于运行状态，该方法就可以返回 `True`。

## 5. 根据窗口状态构建仿真循环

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

创建一个名为 `viewer_running.py` 的 Python 文件：

```python
import mujoco
import mujoco.viewer

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 启动被动 Viewer
with mujoco.viewer.launch_passive(model, data) as viewer:

    # 当 Viewer 仍在运行时，持续执行物理仿真
    while viewer.is_running():
        mujoco.mj_step(model, data)

print("Simulation finished.")
```

在当前目录下执行：

```bash
python viewer_running.py
```

如果使用 macOS，则执行：

```bash
mjpython viewer_running.py
```

运行程序后，将打开 MuJoCo 可视化窗口，同时 Python 程序持续执行物理仿真。

当用户关闭窗口后，仿真循环将自动结束，终端输出：

```text
Simulation finished.
```

需要注意的是，目前窗口中的球体不一定会显示最新的运动状态，因为我们还没有进行可视化状态同步。

### 5.3 新增核心代码

与之前的教程相比，本节新增的核心代码只有：

```python
while viewer.is_running():
    mujoco.mj_step(model, data)
```

其中，`viewer.is_running()` 替代了原来的固定循环条件 `True`。

每次进入循环之前，程序都会重新判断 Viewer 是否仍在运行。

## 6. 理解程序执行流程

上述程序的执行过程如下：

1. 加载仿真模型。
2. 创建仿真数据。
3. 启动被动 Viewer。
4. 判断 Viewer 是否仍在运行。
5. 如果仍在运行，则执行一次物理仿真。
6. 返回第 4 步，重新判断 Viewer 状态。
7. 如果 Viewer 已关闭，则退出循环。
8. 离开 `with` 代码块，释放 Viewer 相关资源。
9. 继续执行后续程序。

可以使用以下流程图表示：

```mermaid
flowchart TD
    A[加载 MjModel] --> B[创建 MjData]
    B --> C[启动被动 Viewer]
    C --> D{viewer.is_running}
    D -->|True| E[执行 mj_step]
    E --> D
    D -->|False| F[退出仿真循环]
    F --> G[结束 Viewer 上下文]
    G --> H[继续执行后续程序]
```

通过这种方式，物理仿真循环的生命周期便与 Viewer 的运行状态建立了关联。

## 7. 对比不同的循环条件

在之前的教程中，我们已经接触了多种物理仿真循环的构建方式。

### 7.1 固定仿真步数

```python
for i in range(500):
    mujoco.mj_step(model, data)
```

执行指定次数的物理仿真后结束。

### 7.2 固定仿真时长

```python
while data.time < 5.0:
    mujoco.mj_step(model, data)
```

当仿真时间达到指定值后结束。

### 7.3 无限循环

```python
while True:
    mujoco.mj_step(model, data)
```

持续执行物理仿真，没有预设的退出条件。

### 7.4 根据 Viewer 状态循环

```python
while viewer.is_running():
    mujoco.mj_step(model, data)
```

当 Viewer 关闭后结束物理仿真。

### 7.5 不同循环方式的比较

| 循环方式 | 结束条件 | 典型应用 |
|---|---|---|
| `for i in range(N)` | 达到指定步数 | 固定步数实验 |
| `while data.time < T` | 达到指定仿真时间 | 定时物理仿真 |
| `while True` | 无预设条件 | 持续运行的服务程序 |
| `while viewer.is_running()` | Viewer 停止运行 | 交互式仿真 |

在需要可视化的机器人仿真程序中，`viewer.is_running()` 是一种常用的循环结束条件。

## 8. 组合多个循环条件

除了判断 Viewer 的运行状态，还可以同时设置其他结束条件。

例如，希望仿真最多运行 10 秒仿真时间，并且允许用户随时关闭窗口：

```python
with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running() and data.time < 10.0:
        mujoco.mj_step(model, data)
```

其中，`and` 是 Python 中的逻辑与运算符。

只有以下两个条件同时成立时，程序才会继续执行物理仿真：

- Viewer 仍然处于运行状态。
- 当前仿真时间小于 10 秒。

只要其中任意一个条件不成立，程序就会退出循环。

需要注意的是，这里的 10 秒指的是仿真时间，而不是真实世界中的 10 秒。

由于目前没有进行运行速度限制，程序可能在很短的真实时间内完成全部仿真计算并关闭窗口。

## 9. 参数实验

### 实验一：验证窗口关闭后的程序行为

运行以下程序：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    print("Simulation started.")

    while viewer.is_running():
        mujoco.mj_step(model, data)

    print("Viewer running:", viewer.is_running())

print("Simulation finished.")
print("Final simulation time:", data.time)
```

等待几秒钟，然后手动关闭可视化窗口。

预期输出类似于：

```text
Simulation started.
Viewer running: False
Simulation finished.
Final simulation time: 123.456
```

其中，最终仿真时间取决于程序实际执行的物理仿真步数和计算机性能。

这里的 `123.456` 仅为示例数值。

### 实验二：比较不同循环条件

将：

```python
while viewer.is_running():
    mujoco.mj_step(model, data)
```

修改为：

```python
while True:
    mujoco.mj_step(model, data)
```

重新运行程序，并尝试关闭 Viewer。

此时可以发现，关闭窗口并不会结束物理仿真循环。

需要在终端中使用 Ctrl+C 中断程序。

通过这个实验，可以更加直观地理解 `viewer.is_running()` 的作用。

## 10. 常见问题

### is_running() 会主动推进物理仿真吗？

不会。

`is_running()` 只负责查询 Viewer 的运行状态，不会执行物理计算。

推进物理仿真仍然需要调用：

```python
mujoco.mj_step(model, data)
```

### is_running() 会主动更新可视化画面吗？

不会。

`is_running()` 不负责同步物理仿真状态，也不负责将最新的物体状态传递给 Viewer。

可视化状态同步需要使用其他 API，这将在下一节介绍。

### 为什么关闭 Viewer 后，仿真循环能够自动结束？

因为关闭窗口后，`viewer.is_running()` 将返回 `False`。

当 Python 再次判断 `while` 循环条件时，条件不成立，因此退出循环。

这不是 Viewer 主动终止了 Python 程序，而是 Python 程序根据 Viewer 的状态主动结束了循环。

### 为什么程序运行时 CPU 占用率较高？

因为当前仿真循环没有设置任何运行速度限制。

计算机会尽可能快地重复执行 `mj_step()`。

后续我们将学习如何控制仿真运行速度，避免不必要的高速循环。

### 为什么球体仍然悬浮在空中？

当前程序已经在不断推进物理仿真，球体在 `MjData` 中的物理状态也在发生变化。

但是，被动 Viewer 尚未与最新的仿真状态进行显式同步。

因此，窗口中的画面可能仍然停留在初始状态。

这将在下一节中解决。

## 11. 本节总结

本节需要掌握的核心 API 只有一个：

```python
viewer.is_running()
```

将其与 `while` 循环组合：

```python
while viewer.is_running():
    mujoco.mj_step(model, data)
```

结合之前的知识，我们已经能够构建一个具有窗口退出机制的物理仿真程序：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

    while viewer.is_running():
        mujoco.mj_step(model, data)
```

至此，我们已经实现了以下功能：

- 加载仿真模型。
- 创建仿真数据。
- 启动被动 Viewer。
- 自主推进物理仿真。
- 根据窗口状态自动结束仿真循环。

## 12. 掌握标准

- [ ] 能够独立调用 viewer.is_running()。
- [ ] 理解 is_running() 的返回值。
- [ ] 能够根据 Viewer 状态构建 while 循环。
- [ ] 能够实现关闭窗口时自动退出仿真循环。
- [ ] 能够组合多个仿真循环结束条件。
- [ ] 理解 Viewer 运行状态与物理仿真状态的区别。

## 13. 参考资料

- [MuJoCo Python 官方文档 — Passive Viewer](https://mujoco.readthedocs.io/en/stable/python.html#passive-viewer)

## 14. 后续知识

目前，我们已经能够自主推进物理仿真，并根据 Viewer 的运行状态控制仿真循环。

但是，物理仿真状态与可视化画面之间仍然缺少同步机制。

虽然 `mj_step()` 不断更新 `MjData` 中的物理状态，但被动 Viewer 不会自动获取这些变化。

因此，接下来我们需要学习如何将最新的物理仿真状态同步至可视化窗口。

下一节：CORE-009：同步可视化状态（viewer.sync）。

## 15. 本节知识结构

![本节知识结构](../../assets/0-getting-started/core-008-viewer-status/structure.svg)

将 Viewer 的运行状态作为物理仿真循环的判断条件。