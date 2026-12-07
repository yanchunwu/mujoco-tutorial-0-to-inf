# CORE-007：启动被动 Viewer

<!--
知识资产登记
- 知识编号：CORE-007
- 知识名称：启动被动 Viewer
- 英文名称：Launching a Passive Viewer
- 知识层级：L1 原子知识
- 前置知识：CORE-002、CORE-003、CORE-004、CORE-006
- 核心 API：mujoco.viewer.launch_passive()
- 示例文件：passive_viewer.py
- 预计学习时间：10～15 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经掌握了两项相互独立的技能：

- 通过 `mujoco.viewer.launch()` 启动可视化窗口。
- 通过循环调用 `mujoco.mj_step()` 自主推进物理仿真。

然而，`launch()` 是一个阻塞式函数，并且由 Viewer 自己管理物理仿真循环。因此，我们无法直接将它与自己编写的仿真循环组合起来。

在实际的机器人研究中，我们通常需要在仿真循环中读取机器人状态、执行控制指令、运行策略模型以及采集传感器数据，同时实时观察仿真过程。

为此，MuJoCo 提供了另一种可视化模式——被动 Viewer（Passive Viewer）。

本节将学习如何通过 `launch_passive()` 启动被动 Viewer，将物理仿真的控制权交还给 Python 程序。

## 1. 学习目标

- 理解什么是被动 Viewer。
- 理解阻塞式与非阻塞式运行的区别。
- 掌握 `mujoco.viewer.launch_passive()` 的使用方法。
- 理解托管 Viewer 与被动 Viewer 的区别。
- 掌握被动 Viewer 的基本生命周期管理方法。

## 2. 前置知识

- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。
- CORE-004：可视化仿真环境。
- CORE-006：构建物理仿真循环。

## 3. 什么是被动 Viewer？

在 CORE-004 中，我们使用以下代码启动可视化窗口：

```python
mujoco.viewer.launch(model, data)
```

在这种模式下，Viewer 负责管理物理仿真、用户交互以及画面渲染。

Python 程序会停留在 `launch()` 函数处，直到窗口关闭。

而被动 Viewer 采用不同的运行机制：

```python
viewer = mujoco.viewer.launch_passive(model, data)
```

该函数启动可视化窗口后，会返回一个 Viewer 句柄（Handle），允许 Python 程序继续执行后续代码。

在这种模式下：

- Python 程序负责推进物理仿真。
- Python 程序负责计算机器人控制指令。
- Python 程序负责读取和记录仿真状态。
- Viewer 负责可视化和用户交互，并通过显式同步与仿真程序交换状态。

被动 Viewer 不会自动调用 `mj_step()` 推进物理仿真。

## 4. 准备仿真场景

继续使用 CORE-005 和 CORE-006 中的动态球体场景 `scene.xml`：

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

## 5. 启动被动 Viewer

### 5.1 最小代码

创建一个名为 `passive_viewer.py` 的 Python 文件：

```python
import mujoco
import mujoco.viewer

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 启动被动 Viewer
viewer = mujoco.viewer.launch_passive(model, data)

# 等待用户输入，防止程序立即退出
input("Press Enter to exit...")

# 关闭 Viewer
viewer.close()
```

在当前目录下执行：

```bash
python passive_viewer.py
```

如果使用 macOS，需要通过 `mjpython` 启动被动 Viewer：

```bash
mjpython passive_viewer.py
```

运行成功后，将弹出 MuJoCo 可视化窗口。

此时，球体不会自由下落，因为我们还没有主动执行物理仿真。

### 5.2 核心代码

本节新增的核心代码为：

```python
viewer = mujoco.viewer.launch_passive(model, data)
```

与之前的 `launch()` 不同，`launch_passive()` 会返回一个 Viewer 句柄。

通过这个句柄，我们可以在后续程序中访问和管理可视化窗口。

## 6. 核心 API

```python
mujoco.viewer.launch_passive(model, data)
```

| 属性 | 说明 |
|---|---|
| 功能 | 启动被动模式的可视化窗口 |
| 输入参数 1 | model |
| 参数类型 | mujoco.MjModel |
| 输入参数 2 | data |
| 参数类型 | mujoco.MjData |
| 返回值 | Viewer 句柄 |
| 执行方式 | 非阻塞式 |
| 物理仿真管理者 | 用户程序 |

返回的 Viewer 句柄可以用于管理窗口生命周期、同步仿真状态以及访问可视化配置。

这些功能将在后续教程中分别介绍。

## 7. 理解非阻塞式运行

为了验证 `launch_passive()` 的非阻塞特性，我们可以在启动 Viewer 后添加一行输出：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

print("Before launching viewer")

viewer = mujoco.viewer.launch_passive(model, data)

print("After launching viewer")

input("Press Enter to exit...")

viewer.close()
```

预期输出：

```text
Before launching viewer
After launching viewer
Press Enter to exit...
```

可以发现，即使可视化窗口仍然处于打开状态，Python 程序也能够继续执行后面的代码。

这就是非阻塞式运行。

对比之前学习的托管 Viewer：

```python
mujoco.viewer.launch(model, data)

print("After launching viewer")
```

在这种情况下，只有关闭窗口后，才会执行 `print()`。

## 8. 使用 with 管理 Viewer

在实际工程中，更推荐使用 Python 的 `with` 语句管理被动 Viewer。

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:
    input("Press Enter to exit...")
```

其中，核心代码为：

```python
with mujoco.viewer.launch_passive(model, data) as viewer:
    # 在这里执行其他程序
    pass
```

`with` 是 Python 中用于管理资源的语句，也称为上下文管理器（Context Manager）的使用方式。

在这里：

- 进入 `with` 代码块时，启动 Viewer 并获得句柄。
- 在 `with` 代码块内部，可以使用 Viewer。
- 离开 `with` 代码块时，自动关闭 Viewer。

因此，使用 `with` 后，不再需要手动调用：

```python
viewer.close()
```

后续教程将统一采用这种方式管理被动 Viewer。

## 9. 托管 Viewer 与被动 Viewer 的区别

| 对比项 | 托管 Viewer | 被动 Viewer |
|---|---|---|
| 启动函数 | `launch()` | `launch_passive()` |
| 执行方式 | 阻塞式 | 非阻塞式 |
| 返回 Viewer 句柄 | 否 | 是 |
| 自动推进物理仿真 | 是 | 否 |
| 自主编写仿真循环 | 不适合 | 支持 |
| 自动同步外部程序的状态变化 | 不适用 | 需要显式同步 |
| 适用场景 | 模型查看、快速调试 | 机器人控制、策略推理、数据采集 |

两种模式并不存在绝对的优劣，而是适用于不同的使用场景。

如果只是希望快速查看机器人模型，可以使用 `launch()`。

如果希望自主控制机器人和物理仿真过程，则更适合使用 `launch_passive()`。

## 10. 参数实验

### 实验一：验证物理仿真是否自动推进

运行以下程序：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:
    print("Before:", data.time)

    input("Wait a few seconds, then press Enter...")

    print("After:", data.time)
```

等待几秒钟后，在终端按下 Enter。

预期输出：

```text
Before: 0.0
After: 0.0
```

虽然真实世界中的时间已经过去了几秒，但是仿真时间仍然为 0。

这说明被动 Viewer 不会自动推进物理仿真。

### 实验二：主动推进物理仿真

将 CORE-006 中学习的仿真循环与被动 Viewer 进行简单组合：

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

此时，仿真时间将推进约 1 秒，球体的物理状态也会发生变化。

但是，可视化窗口中的画面不一定会反映最新的仿真状态。

这是因为被动 Viewer 需要通过额外的同步操作获取更新后的仿真状态。

关于如何同步物理仿真与可视化画面，将在 CORE-009 中单独介绍。

## 11. 常见问题

### 为什么启动被动 Viewer 后，窗口立即关闭？

例如，以下程序：

```python
viewer = mujoco.viewer.launch_passive(model, data)
```

如果后面没有其他代码，Python 程序可能很快执行结束，导致窗口随之关闭。

本节使用 `input()` 暂时阻止程序退出。

后续将使用仿真循环维持程序的运行。

### 为什么球体没有自由下落？

因为 `launch_passive()` 不会自动执行物理仿真。

需要主动调用：

```python
mujoco.mj_step(model, data)
```

### 为什么执行了 mj_step()，画面却没有更新？

因为物理仿真状态与 Viewer 的可视化状态需要显式同步。

这一问题将在 CORE-009 中解决。

### 为什么 macOS 下无法正常启动被动 Viewer？

macOS 对图形界面的线程管理存在特殊要求。

MuJoCo 官方提供了 `mjpython` 启动器，用于支持 macOS 下的被动 Viewer。

使用以下命令运行程序：

```bash
mjpython passive_viewer.py
```

### 为什么关闭窗口后，Python 程序仍然没有结束？

被动 Viewer 与 Python 主程序具有相对独立的运行流程。

关闭 Viewer 不代表 Python 程序会自动停止。

例如，当程序正在等待 `input()` 时，即使关闭 Viewer，程序仍然会等待终端输入。

后续需要通过窗口状态判断来控制仿真循环的退出。

## 12. 本节总结

本节需要掌握的核心 API 只有一个：

```python
mujoco.viewer.launch_passive(model, data)
```

推荐使用 `with` 语句管理 Viewer：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:
    input("Press Enter to exit...")
```

通过被动 Viewer，我们实现了物理仿真控制与可视化窗口运行的分离。

Python 程序不再需要等待可视化窗口关闭，而是可以在窗口运行期间继续执行自己的代码。

## 13. 掌握标准

- [ ] 能够独立启动被动 Viewer。
- [ ] 理解阻塞式与非阻塞式运行的区别。
- [ ] 知道 launch_passive() 会返回 Viewer 句柄。
- [ ] 能够使用 with 语句管理 Viewer。
- [ ] 知道被动 Viewer 不会自动推进物理仿真。
- [ ] 理解托管 Viewer 与被动 Viewer 的适用场景。
- [ ] 知道物理仿真状态与可视化状态需要同步。

## 14. 参考资料

- [MuJoCo Python 官方文档 — Passive Viewer](https://mujoco.readthedocs.io/en/stable/python.html#passive-viewer)

## 15. 后续知识

目前，我们已经能够启动一个不阻塞 Python 主程序的可视化窗口。

但是，我们还无法判断窗口是否处于打开状态，也无法在用户关闭窗口时自动结束仿真循环。

因此，接下来需要学习如何获取 Viewer 的运行状态，并将其作为仿真循环的结束条件。

下一节：CORE-008：判断窗口运行状态（viewer.is_running）。

## 16. 本节知识结构

1. 托管 Viewer：launch()

![本节知识结构](../../assets/0-getting-started/core-007-passive-viewer/launch.svg)

窗口关闭后，主程序才能继续。

2. 被动 Viewer：launch_passive()

![本节知识结构](../../assets/0-getting-started/core-007-passive-viewer/launch_passive.svg)

主程序与可视化窗口可以同时运行。