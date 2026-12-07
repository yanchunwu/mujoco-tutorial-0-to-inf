# CORE-P001：构建完整的交互式 MuJoCo 仿真程序

<!--
知识资产登记
- 知识编号：CORE-P001
- 知识名称：构建完整的交互式 MuJoCo 仿真程序
- 英文名称：Building an Interactive MuJoCo Simulation Program
- 知识层级：L2 组合知识
- 所属模块：CORE 基础仿真运行
- 前置知识：CORE-001 至 CORE-010
- 新增核心 API：无
- 组合知识：模型加载、数据创建、被动 Viewer、物理仿真循环、状态同步、时间管理
- 示例文件：scene.xml、main.py
- 预计学习时间：20～30 分钟
- 知识资产产出：可复用的 MuJoCo 基础仿真程序模板
- 验证状态：待本地运行验证
-->

在前面的十篇教程中，我们将 MuJoCo 基础仿真程序拆解成了十个相对独立的知识单元。

每一个知识单元只负责解决一个具体的问题，例如如何加载模型、如何推进物理仿真、如何启动可视化窗口以及如何控制仿真运行速度。

本节不再学习新的核心 API，而是将这些已经掌握的知识重新组合起来，构建一个完整的交互式 MuJoCo 仿真程序。

这个程序将作为后续所有仿真实验的基础模板。无论是构建机械臂操作环境、实现机器人遥操作，还是进行传感器数据采集，都可以在这个模板的基础上进行扩展。

## 1. 学习目标

- 理解完整 MuJoCo 仿真程序的组成结构。
- 能够将独立的基础知识组合成完整程序。
- 能够独立构建具有可视化功能的实时仿真环境。
- 理解不同代码模块之间的依赖关系。
- 建立一个可以长期复用的基础仿真程序模板。

## 2. 前置知识

本节涉及之前学习的全部基础知识。

| 知识编号 | 知识名称 | 核心代码 |
|---|---|---|
| CORE-001 | 安装 MuJoCo | `pip install mujoco` |
| CORE-002 | 加载仿真模型 | `MjModel.from_xml_path()` |
| CORE-003 | 创建仿真数据 | `MjData()` |
| CORE-004 | 托管 Viewer | `viewer.launch()` |
| CORE-005 | 单步物理仿真 | `mj_step()` |
| CORE-006 | 构建仿真循环 | `for`、`while` |
| CORE-007 | 启动被动 Viewer | `launch_passive()` |
| CORE-008 | 判断窗口运行状态 | `viewer.is_running()` |
| CORE-009 | 同步可视化状态 | `viewer.sync()` |
| CORE-010 | 控制仿真运行速度 | `time.perf_counter()`、`time.sleep()` |

其中，CORE-004 提供了另一种可视化运行方式，本节采用被动 Viewer，因此不需要在最终程序中调用 `viewer.launch()`。

## 3. 明确程序需求

在编写一个完整的仿真程序之前，首先需要明确程序应该具备哪些功能。

本节希望实现以下功能：

- 从 XML 文件加载仿真环境。
- 创建并维护物理仿真状态。
- 启动交互式可视化窗口。
- 持续推进物理仿真。
- 实时更新可视化状态。
- 使仿真运行速度接近真实世界。
- 在用户关闭窗口后正常退出程序。

这些需求并不需要我们重新学习新的知识。

每一个需求都可以直接对应之前已经学习过的知识单元。

| 功能需求 | 对应知识 |
|---|---|
| 加载仿真环境 | CORE-002 |
| 创建物理状态 | CORE-003 |
| 启动可视化窗口 | CORE-007 |
| 推进物理仿真 | CORE-005 |
| 持续执行仿真 | CORE-006 |
| 判断程序退出条件 | CORE-008 |
| 更新可视化状态 | CORE-009 |
| 控制仿真运行速度 | CORE-010 |

因此，构建完整程序的过程，本质上就是选择合适的知识模块，并按照正确的顺序将它们组合起来。

## 4. 创建工程目录

创建一个名为 `core_p001` 的工程目录：

```text
core_p001/
├── scene.xml
└── main.py
```

其中：

| 文件 | 功能 |
|---|---|
| `scene.xml` | 描述仿真环境的结构与物理属性 |
| `main.py` | 加载环境并管理仿真运行过程 |

这里采用最简单的工程组织方式，暂时不引入复杂的类封装、配置文件或其他第三方框架。

## 5. 创建仿真环境

在 `scene.xml` 中写入以下内容：

```xml
<mujoco model="falling_ball">

    <option timestep="0.002" gravity="0 0 -9.81"/>

    <worldbody>

        <geom type="plane"
              size="1 1 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <body name="ball" pos="0 0 0.5">

            <freejoint/>

            <geom type="sphere"
                  size="0.1"
                  rgba="0.2 0.5 0.9 1"/>

        </body>

    </worldbody>

</mujoco>
```

该仿真环境包含一个静态地面和一个可以自由运动的球体。

环境的基本参数如下：

| 参数 | 数值 |
|---|---|
| 球体半径 | 0.1 m |
| 球体初始中心高度 | 0.5 m |
| 重力加速度 | 9.81 m/s² |
| 物理仿真步长 | 0.002 s |
| 理论物理仿真频率 | 500 Hz |

目前只需要使用这个 XML 文件，不需要完全理解其中的每一个标签。

关于如何独立编写 MJCF 文件，将在下一阶段的教程中系统学习。

## 6. 组合完整的仿真程序

在 `main.py` 中写入以下代码：

```python
import time

import mujoco
import mujoco.viewer


# CORE-002：加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# CORE-003：创建仿真数据
data = mujoco.MjData(model)


# CORE-007：启动被动 Viewer
with mujoco.viewer.launch_passive(model, data) as viewer:

    # CORE-006 + CORE-008：构建仿真循环
    while viewer.is_running():

        # CORE-010：记录循环开始时间
        step_start = time.perf_counter()

        # CORE-005：推进物理仿真
        mujoco.mj_step(model, data)

        # CORE-009：同步可视化状态
        viewer.sync()

        # CORE-010：控制仿真运行速度
        elapsed = time.perf_counter() - step_start

        remaining = model.opt.timestep - elapsed

        if remaining > 0:
            time.sleep(remaining)


print("Simulation finished.")
```

至此，一个完整的基础 MuJoCo 仿真程序就已经构建完成。

可以发现，程序中的每一个核心操作都来自之前已经学习过的知识。

代码中的知识编号可以作为知识索引。当我们忘记某一行代码的作用时，可以直接根据编号回到对应的基础教程。

## 7. 运行仿真程序

进入工程目录：

```bash
cd core_p001
```

如果尚未安装 MuJoCo，则执行：

```bash
pip install mujoco
```

在 Windows 或 Linux 的图形桌面环境下运行：

```bash
python main.py
```

如果使用 macOS，则执行：

```bash
mjpython main.py
```

运行成功后，将弹出 MuJoCo 可视化窗口。

预期可以观察到以下现象：

- 球体在重力作用下自由下落。
- 球体与地面发生碰撞。
- 球体最终在地面附近趋于稳定。
- 用户可以通过鼠标调整观察视角。
- 在默认交互设置下，可以通过 Viewer 对球体施加扰动。
- 关闭窗口后，Python 程序正常结束。

终端最终输出：

```text
Simulation finished.
```

## 8. 完整程序的模块化拆解

虽然当前程序已经包含多个功能，但是仍然可以将其划分为六个相对独立的模块。

### 8.1 模块一：仿真环境初始化

对应知识：CORE-002、CORE-003。

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)
```

该模块负责创建物理仿真所需要的两个核心对象。

- `model`：描述仿真世界的结构与物理参数。
- `data`：保存仿真过程中不断变化的物理状态及相关计算结果。

这是后续所有仿真操作的基础。

### 8.2 模块二：可视化初始化

对应知识：CORE-007。

```python
with mujoco.viewer.launch_passive(model, data) as viewer:
```

该模块负责启动被动 Viewer，并管理可视化窗口的生命周期。

### 8.3 模块三：仿真循环管理

对应知识：CORE-006、CORE-008。

```python
while viewer.is_running():
```

该模块决定仿真程序何时继续运行，以及何时退出。

### 8.4 模块四：物理仿真计算

对应知识：CORE-005。

```python
mujoco.mj_step(model, data)
```

该模块负责根据当前物理状态、控制输入和物理模型推进仿真。

每调用一次 `mj_step()`，仿真时间向前推进一个物理仿真步长。

### 8.5 模块五：可视化状态同步

对应知识：CORE-009。

```python
viewer.sync()
```

该模块负责在仿真程序与 Viewer 之间交换相关状态，使用户能够观察最新的仿真结果，并将相关交互输入传递给仿真程序。

### 8.6 模块六：时间管理

对应知识：CORE-010。

```python
step_start = time.perf_counter()

# 执行物理仿真与状态同步

elapsed = time.perf_counter() - step_start

remaining = model.opt.timestep - elapsed

if remaining > 0:
    time.sleep(remaining)
```

该模块负责测量每次循环的耗时，并根据物理仿真步长计算需要等待的时间。

它不会改变物理仿真步长，而是控制程序在真实世界中的执行节奏。

## 9. 理解完整程序的执行流程

```mermaid
flowchart TD
    A[加载仿真模型] --> B[创建仿真数据]
    B --> C[启动被动 Viewer]
    C --> D{Viewer 是否仍在运行}
    D -->|True| E[记录循环开始时间]
    E --> F[推进物理仿真]
    F --> G[同步可视化状态]
    G --> H[计算剩余等待时间]
    H --> I{剩余时间是否大于 0}
    I -->|Yes| J[暂停程序]
    J --> D
    I -->|No| D
    D -->|False| K[释放 Viewer 资源]
    K --> L[结束程序]
```

从程序的执行流程来看，可以将整个仿真程序进一步概括为三个阶段：

| 阶段 | 主要职责 |
|---|---|
| 初始化阶段 | 创建仿真模型、仿真数据和 Viewer |
| 循环运行阶段 | 物理计算、状态同步和时间管理 |
| 结束阶段 | 退出循环并释放相关资源 |

这种程序结构并不局限于 MuJoCo，在其他机器人仿真器中也可以找到类似的设计思想。

## 10. 知识组合实验

为了进一步理解每一个知识模块的作用，可以通过移除或者修改部分代码，观察程序行为的变化。

每次实验只修改一个模块，其他代码保持不变。

### 实验一：移除物理仿真模块

注释以下代码：

```python
# mujoco.mj_step(model, data)
```

预期现象：

- Viewer 仍然能够正常打开。
- 用户仍然可以调整观察视角。
- 球体不会在重力作用下自由下落。
- 仿真时间不会通过物理步进增加。

说明可视化窗口的运行并不依赖于持续推进物理仿真。

### 实验二：移除状态同步模块

恢复 `mj_step()`，然后注释：

```python
# viewer.sync()
```

预期现象：

- 物理仿真仍然持续运行。
- 球体的物理状态仍然发生变化。
- Viewer 中的球体可能仍然停留在初始位置。

说明物理仿真状态与可视化状态需要显式同步。

### 实验三：移除时间管理模块

恢复 `viewer.sync()`，然后移除时间管理代码，使循环变为：

```python
while viewer.is_running():

    mujoco.mj_step(model, data)

    viewer.sync()
```

预期现象：

- 物理仿真仍然能够正常运行。
- 可视化状态仍然能够正常同步。
- 仿真运行速度不再受到主动限制。
- 如果计算性能足够，球体可能很快落到地面。

说明时间管理模块负责控制运行节奏，而不是决定物理仿真是否能够运行。

### 实验四：修改仿真运行速度

在初始化阶段增加：

```python
target_rtf = 0.5
```

将等待时间计算修改为：

```python
remaining = (
    model.opt.timestep / target_rtf
    - elapsed
)
```

分别尝试以下参数：

| target_rtf | 目标运行速度 |
|---:|---|
| 0.25 | 四分之一倍速 |
| 0.5 | 半速 |
| 1.0 | 实时运行 |
| 2.0 | 二倍速 |

观察球体运动速度的变化。

在计算性能允许的情况下，调整 `target_rtf` 可以改变仿真运行速度，而不需要修改物理仿真步长。

## 11. 将仿真程序作为可复用模板

在后续学习中，我们会不断构建新的仿真环境。

例如：

- 单摆仿真环境。
- 双摆仿真环境。
- 桌面物体操作环境。
- Franka 机械臂仿真环境。
- 双臂机器人仿真环境。

对于这些环境，我们并不需要每次重新编写完整的仿真运行程序。

只需要修改模型加载路径：

```python
model = mujoco.MjModel.from_xml_path("new_scene.xml")
```

就可以使用相同的基础仿真循环运行新的、能够被 MuJoCo 正常加载的模型。

因此，可以将当前的 `main.py` 保存为一个独立的知识资产：

```text
mujoco_simulation_template.py
```

后续需要新的仿真程序时，可以直接复用该模板。

当然，复杂机器人模型可能还需要额外的初始化、控制器和传感器处理模块，这些功能将在后续教程中逐步加入。

## 12. 为后续机器人仿真预留扩展位置

目前，我们的仿真循环只包含物理计算、状态同步和时间管理。

在未来的机器人仿真程序中，还需要加入其他功能。

例如：

```python
while viewer.is_running():

    step_start = time.perf_counter()

    # 1. 读取机器人与环境状态
    # TODO: Read observations

    # 2. 计算机器人控制指令
    # TODO: Compute actions

    # 3. 将控制指令写入仿真器
    # TODO: Apply actions

    # 4. 推进物理仿真
    mujoco.mj_step(model, data)

    # 5. 读取更新后的状态或采集数据
    # TODO: Collect data

    # 6. 同步可视化状态
    viewer.sync()

    # 7. 控制仿真运行速度
    remaining = (
        model.opt.timestep
        - (time.perf_counter() - step_start)
    )

    if remaining > 0:
        time.sleep(remaining)
```

这里的 `TODO` 只是预留的功能位置，并没有实际实现对应功能。

后续我们将分别学习这些功能所需要的原子知识。

| 待扩展模块 | 对应后续知识体系 |
|---|---|
| 环境构建 | MJCF |
| 状态读取与修改 | STATE |
| 空间坐标变换 | MATH |
| 机器人运动学 | KIN |
| 物理动力学 | DYN |
| 机器人控制 | CTRL |
| 相机与传感器 | SENSOR |
| 数据采集与工程化 | ENG |
| 机器人策略学习 | LEARN |

随着知识体系的不断扩展，这个基础程序也将逐渐演化为一个完整的机器人仿真系统。

需要注意的是，在更加复杂的工程中，物理仿真、机器人控制、传感器采集以及可视化同步通常具有不同的运行频率。当前模板采用单循环结构，暂时不考虑多频率调度。

## 13. 常见问题

### 为什么本节没有学习新的 API？

因为本节属于组合式实践教程，而不是原子知识教程。

原子知识教程解决的是如何使用某一个 API。

组合式实践教程解决的是如何将多个已经掌握的知识组织起来，实现一个完整的功能。

### 更换仿真环境后，需要修改仿真循环吗？

对于简单的物理仿真，通常不需要。

只要新的 MJCF 模型能够正常加载，就可以复用当前的基础仿真循环。

如果需要控制机器人、读取传感器或实现特殊的初始化逻辑，则需要增加相应的功能模块。

### 当前程序能够直接控制机械臂吗？

还不能主动实现机械臂运动控制。

当前程序具备加载机械臂模型、推进物理仿真和显示仿真状态的基础能力，但尚未实现控制指令计算与执行。

后续需要学习关节、执行器、运动学以及控制器等知识。

### 当前程序适合强化学习训练吗？

可以作为理解仿真运行机制的基础，但不适合作为高性能强化学习训练的最终实现。

强化学习训练通常不需要持续开启 Viewer，也不需要限制仿真运行速度。

后续需要进一步学习环境封装、状态重置、观测空间、动作空间以及批量仿真等知识。

### 为什么程序没有封装成 Python 类？

本阶段的目标是理解仿真程序的基本运行机制。

如果过早引入类、继承、配置管理等工程结构，会增加额外的学习成本。

在掌握基础仿真机制之后，再学习模块化封装和工程化管理会更加容易。

## 14. 本节总结

一个基础的交互式 MuJoCo 仿真程序可以概括为以下六个功能模块：

1. 仿真环境初始化。
2. 可视化初始化。
3. 仿真循环管理。
4. 物理仿真计算。
5. 可视化状态同步。
6. 仿真时间管理。

去除知识索引和解释性注释之后，完整的基础程序如下：

```python
import time

import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:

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

这段代码虽然包含多个功能，但是其中并不存在尚未学习的核心 API。

复杂程序是简单知识按照一定规则组合后的结果。

## 15. 掌握标准

- [ ] 能够不参考完整示例，独立编写基础仿真程序。
- [ ] 能够解释程序中每一个核心 API 的作用。
- [ ] 能够将完整程序拆解为六个功能模块。
- [ ] 能够根据知识编号找到对应的基础教程。
- [ ] 能够更换 XML 文件并运行新的仿真环境。
- [ ] 能够通过移除不同模块分析程序行为。
- [ ] 能够修改目标仿真运行速度。
- [ ] 能够理解后续机器人控制与数据采集模块的插入位置。
- [ ] 能够将当前程序保存为可复用的仿真代码模板。

## 16. 知识资产归档

完成本节学习后，建议归档以下知识资产：

| 资产名称 | 资产类型 | 主要用途 |
|---|---|---|
| `scene.xml` | 仿真环境资产 | 最小动态物理场景 |
| `main.py` | 可运行代码 | 完整交互式仿真程序 |
| `mujoco_simulation_template.py` | 可复用代码模板 | 后续仿真工程初始化 |
| 仿真程序执行流程图 | 结构化知识 | 理解仿真运行机制 |
| CORE-001 至 CORE-010 | 原子知识文档 | 基础知识检索与复用 |

本节的最终产出不仅是一段能够运行的代码，更是一套可以持续复用和扩展的基础仿真知识模块。

## 17. 参考资料

- [MuJoCo Python 官方文档](https://mujoco.readthedocs.io/en/stable/python.html)
- [MuJoCo Simulation 官方文档](https://mujoco.readthedocs.io/en/stable/programming/simulation.html)
- [MuJoCo XML Reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html)

## 18. 后续知识

至此，第一阶段的基础仿真运行知识体系已经完成。

我们已经掌握了如何加载一个仿真环境，以及如何让这个环境按照自己的程序逻辑运行起来。

但是，目前我们所使用的仿真环境仍然是预先提供的 XML 文件。

接下来需要解决一个新的问题：如何从零开始构建一个属于自己的仿真世界？

为此，我们将进入第二阶段——MJCF 仿真环境建模，从认识 MJCF 文件的基本结构开始，逐步学习几何体、刚体、关节、物理属性、三维资产以及机器人模型的构建方法。

下一节：MJCF-001：认识 MJCF 文件。

## 19. 本节知识结构

![本节知识结构](../../assets/0-getting-started/core-p001-complete-simulation/structure.svg)

完整程序中的每个功能模块，都可以回溯至对应的原子知识教程。