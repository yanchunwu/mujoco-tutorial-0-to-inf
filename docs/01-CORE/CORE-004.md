<!-- 知识资产登记
属性	内容
知识编号	CORE-004
知识名称	可视化仿真环境
英文名称	Visualizing Simulation
知识层级	L1 原子知识
前置知识	CORE-002、CORE-003
核心模块	mujoco.viewer
核心 API	mujoco.viewer.launch()
示例文件	visualize.py
预计学习时间	10～15 分钟
验证状态	待本地运行验证 -->

# CORE-004：可视化 MuJoCo 仿真环境

接下来是第四项技能：可视化 MuJoCo 仿真环境（Visualization）。

前面三篇教程已经完成了 MuJoCo 的安装、模型加载和仿真数据创建。这一节只需要引入 Viewer，就能够第一次真正看到我们所构建的仿真场景。

MuJoCo 提供了两种主要的 Viewer 使用模式：
- launch()：托管模式，由 Viewer 管理仿真循环。
- launch_passive()：被动模式，由用户编写程序控制仿真循环。
为了保持低学习坡度，本节只介绍 launch()，被动模式留到后续学习自主控制仿真循环时再介绍。

## 1. 学习目标

- 了解 MuJoCo Viewer 的基本作用。
- 掌握启动 MuJoCo 可视化窗口的方法。
- 掌握可视化窗口的基本交互操作。
- 理解模型加载与场景可视化之间的关系。

## 2. 前置知识

- CORE-001：安装 MuJoCo。
- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。

## 3. 什么是 Viewer？

在前面的教程中，我们已经创建了两个核心对象：

- `MjModel`：保存仿真模型的结构与参数。
- `MjData`：保存仿真运行状态与计算结果。

但是，这两个对象本身只是计算机内存中的数据，并不会自动以图形界面的形式呈现出来。

为了直观地观察仿真场景，MuJoCo 提供了一个可视化工具——Viewer。

通过 Viewer，我们可以观察场景中的物体、机器人及其运动，并通过鼠标、键盘和图形界面与仿真环境进行交互。

## 4. 启动可视化窗口

### 4.1 准备模型文件

继续使用之前教程中的 `scene.xml` 文件：

```xml
<mujoco>
    <worldbody>
        <geom type="plane" size="1 1 0.1"/>
        <geom type="sphere" size="0.1" pos="0 0 0.5"/>
    </worldbody>
</mujoco>
```

该场景包含一个地面和一个静态球体。

### 4.2 编写可视化程序

创建一个名为 `visualize.py` 的 Python 文件：

```python
import mujoco
import mujoco.viewer

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 启动可视化窗口
mujoco.viewer.launch(model, data)
```

与上一节相比，我们只增加了两行代码：

```python
import mujoco.viewer
```

```python
mujoco.viewer.launch(model, data)
```

第一行用于导入 MuJoCo 的可视化模块，第二行用于启动可视化窗口。

### 4.3 运行程序

当前文件目录结构为：

```text
CORE-004/
├── scene.xml
└── visualize.py
```

在该目录下执行：

```bash
python visualize.py
```

如果运行成功，将弹出 MuJoCo 的可视化窗口，并显示我们之前定义的地面和球体。

## 5. 核心 API

```python
mujoco.viewer.launch(model, data)
```

| 属性 | 说明 |
|---|---|
| 功能 | 启动托管模式的可视化窗口 |
| 输入参数 1 | model |
| 参数类型 | mujoco.MjModel |
| 输入参数 2 | data |
| 参数类型 | mujoco.MjData |
| 返回值 | None |
| 执行方式 | 阻塞式 |

其中：

- `model` 提供场景的几何结构和物理参数。
- `data` 提供场景当前的仿真状态。

Viewer 根据这两个对象展示仿真环境。

## 6. Viewer 的基本交互操作

打开可视化窗口之后，可以通过鼠标和键盘观察场景。

| 操作 | 功能 |
|---|---|
| 鼠标左键拖动 | 旋转观察视角 |
| 鼠标右键拖动 | 平移观察视角 |
| 鼠标滚轮 | 缩放观察视角 |
| Space | 暂停或继续仿真 |
| Tab | 切换侧边面板的显示状态 |
| F1 | 查看帮助信息 |

这里的旋转、平移和缩放操作改变的是观察场景的视角，而不是场景中物体本身的位置。

建议通过 F1 查看当前版本 Viewer 支持的完整快捷键。

## 7. 理解阻塞式运行

在程序末尾添加一行输出：

```python
mujoco.viewer.launch(model, data)

print("Viewer closed.")
```

运行程序后，会发现终端不会立即输出：

```text
Viewer closed.
```

只有关闭可视化窗口之后，才会看到这行输出。

这是因为 `mujoco.viewer.launch()` 是一个阻塞式函数。

在 Viewer 运行期间，当前 Python 程序的主执行流程会停留在 `launch()` 调用处。关闭窗口后，程序才会继续执行后面的代码。

在这种模式下，Viewer 会负责推进仿真、处理交互和更新画面，我们暂时不需要自己编写仿真循环。

## 8. 参数实验

尝试修改 `scene.xml` 中球体的颜色。

将原来的球体定义：

```xml
<geom type="sphere" size="0.1" pos="0 0 0.5"/>
```

修改为：

```xml
<geom type="sphere"
      size="0.1"
      pos="0 0 0.5"
      rgba="1 0 0 1"/>
```

重新运行程序：

```bash
python visualize.py
```

此时，球体将显示为红色。

其中，`rgba` 表示红色、绿色、蓝色和不透明度四个分量，取值范围为 0 到 1。

目前只需要通过这个实验感受模型描述与可视化结果之间的关系。关于 MJCF 属性的详细定义，将在后续建模教程中介绍。

## 9. 常见问题

### 为什么球体悬浮在空中，没有下落？

当前球体直接定义在 `worldbody` 中，没有独立的可运动 body 和 joint，因此它是静态几何体。

即使仿真正在运行，球体也不会自由下落。

后续学习物体建模和物理仿真时，我们会将其修改为可运动的球体。

### 为什么加载模型后没有弹出窗口？

仅执行以下代码不会打开窗口：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)
```

必须显式调用 Viewer：

```python
mujoco.viewer.launch(model, data)
```

### 为什么关闭窗口后程序才继续运行？

这是 `launch()` 的阻塞式运行机制，属于正常现象。

### 为什么远程服务器无法打开 Viewer？

Viewer 需要可用的图形显示环境和相应的 OpenGL 支持。

如果在没有图形桌面的远程服务器上运行，可能会出现 GLFW 或 OpenGL 相关错误。

这种情况下，可以使用离屏渲染（Offscreen Rendering），相关内容将在后续渲染模块中介绍。

## 10. 本节总结

本节需要掌握的核心代码为：

```python
import mujoco.viewer

mujoco.viewer.launch(model, data)
```

结合前面几节的知识，我们已经能够编写一个最小的 MuJoCo 可视化程序：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

mujoco.viewer.launch(model, data)
```

至此，我们已经完成了从模型描述文件到可交互仿真窗口的完整过程。

## 11. 掌握标准

- [ ] 能够独立启动 MuJoCo Viewer。
- [ ] 能够使用鼠标调整观察视角。
- [ ] 能够暂停和继续仿真。
- [ ] 理解 Viewer 为什么需要 MjModel 和 MjData。
- [ ] 理解 launch() 的阻塞式运行机制。
- [ ] 能够修改模型描述文件并观察可视化结果。

## 12. 参考资料

- [MuJoCo Python 官方文档 — Interactive Viewer](https://mujoco.readthedocs.io/en/stable/python.html#interactive-viewer)

## 13. 后续知识

目前，仿真循环由 Viewer 自动管理。但是，在实际的机器人研究中，我们往往需要自主控制物理仿真的执行过程，例如在每一个仿真步读取机器人状态、计算控制指令或采集相机数据。

因此，接下来我们将学习如何通过 Python 代码主动推进物理仿真。

下一节：CORE-005：执行单步物理仿真（mj_step）。

## 14. 本节知识结构

![本节知识结构](../../assets/0-getting-started/4-visualization/本节知识结构.svg)

从模型描述、仿真状态到可视化窗口的完整流程。

## 15. 补充知识

两种 Viewer 模式，这一部分暂时只需要了解区别，不需要学习被动模式的具体代码。

1. 托管模式 launch()

   ![本节知识结构](../../assets/0-getting-started/4-visualization/托管模式.svg)

   **本节学习内容**：适合快速查看模型、调试场景和入门学习。

2. 被动模式 launch_passive()

   ![本节知识结构](../../assets/0-getting-started/4-visualization/被动模式.svg)

   *后续学习内容*：适合机器人控制、策略推理和自主数据采集。