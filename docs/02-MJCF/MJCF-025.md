# MJCF-025：分离视觉体与碰撞体（Visual and Collision Geometry）

<!--
知识资产登记
- 知识编号：MJCF-025
- 知识名称：分离视觉体与碰撞体
- 英文名称：Visual and Collision Geometry
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-007、MJCF-009、MJCF-010、MJCF-020、MJCF-022、MJCF-024
- 核心属性：group
- 复用属性：rgba、mass、contype、conaffinity
- 辅助属性：inertiagrouprange
- 核心概念：视觉几何、碰撞几何、复合碰撞体、几何代理、惯性解耦
- 示例文件：scene.xml、main.py、inspect_model.py
- 预计学习时间：20～25 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们使用 geom 同时描述了物体的外观和物理属性。

例如，一个球体既能够被相机观察到，也能够与地面发生碰撞，同时还可以用于推断刚体的质量和惯性。

然而，在实际机器人仿真中，这三个功能并不一定需要由同一个几何体实现。

假设我们希望在 MuJoCo 中构建一个真实的马克杯。

为了获得真实的视觉效果，我们可能需要一个包含数万个三角面的高精度三维模型。但是，为了高效地计算机器人夹爪与杯子之间的接触，我们可能只需要几个简单的几何体。

因此，我们可以为同一个物体构建不同的几何表示：

- Visual Geometry：用于描述物体的视觉外观。
- Collision Geometry：用于描述物体的碰撞结构。
- Inertial Properties：用于描述物体的质量、质心和转动惯性。

这种将视觉表示与物理表示分离的思想，是构建复杂机器人仿真环境以及 Real2Sim 三维资产的重要基础。

## 1. 学习目标

- 理解视觉体与碰撞体的区别。
- 掌握视觉体与碰撞体的分离方法。
- 掌握 geom 的 group 属性。
- 理解视觉、碰撞和惯性属性之间的关系。
- 能够使用多个简单几何体构建复合碰撞体。
- 能够为机器人操作物体设计独立的视觉表示和物理表示。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 构建不同几何表示 |
| MJCF-007 | 定义几何物体的颜色 | 控制几何体可见性 |
| MJCF-009 | 创建刚体 | 组织视觉体和碰撞体 |
| MJCF-010 | 理解刚体与几何体的关系 | 实现多几何体组合 |
| MJCF-020 | 定义物体的质量 | 避免重复计算质量 |
| MJCF-022 | 定义刚体的惯性 | 独立定义惯性属性 |
| MJCF-024 | 定义碰撞过滤规则 | 控制几何体碰撞行为 |

## 3. 为什么需要分离视觉体与碰撞体？

### 3.1 视觉体（Visual Geometry）

视觉体主要用于描述物体在渲染图像中的外观。

通常关注：

- 几何细节。
- 颜色。
- 材质。
- 纹理。
- 表面结构。
- 视觉真实性。

例如，一个机械臂的视觉模型可能包含螺丝、散热孔、接缝和品牌标识。

这些细节对于视觉感知模型具有一定价值，但是不一定需要参与物理碰撞计算。

### 3.2 碰撞体（Collision Geometry）

碰撞体主要用于描述物体与其他物体发生接触时的几何结构。

通常关注：

- 接触位置的准确性。
- 碰撞检测效率。
- 接触求解稳定性。
- 与真实物体物理边界的一致性。

常见的碰撞表示包括：

| 几何类型 | 常见用途 |
|---|---|
| sphere | 球形物体、关节区域 |
| box | 桌面、方块、夹爪 |
| cylinder | 瓶子、圆柱形零件 |
| capsule | 机械臂连杆 |
| ellipsoid | 近似椭球形物体 |
| mesh | 复杂凸几何碰撞模型 |
| 多个 geom | 复杂非凸物体的近似 |

碰撞模型并不是越简单越好，而是需要在计算效率与任务所需的几何精度之间取得平衡。

## 4. 一个物体的三种表示

可以将一个仿真物体抽象为：

$$
\mathcal{O}
=
\left(
\mathcal{G}_{visual},
\mathcal{G}_{collision},
\mathcal{I}
\right)
$$

其中：

- $\mathcal{G}_{visual}$：视觉几何表示。
- $\mathcal{G}_{collision}$：碰撞几何表示。
- $\mathcal{I}$：质量与惯性属性。

在 MJCF 中，这三种表示可以统一组织在同一个 body 中。

```mermaid
flowchart TD
    A[Body 刚体] --> B[Visual Geometry]
    A --> C[Collision Geometry]
    A --> D[Inertial Properties]

    B --> E[渲染与相机观测]
    C --> F[碰撞检测与接触求解]
    D --> G[刚体动力学]

    F --> H[更新刚体状态]
    G --> H
    H --> E
```

由于视觉体和碰撞体属于同一个刚体，因此它们会随着刚体一起运动，不需要分别计算运动轨迹。

## 5. 创建视觉体

通过上一节学习的碰撞过滤规则，我们已经能够创建不参与普通自动碰撞的几何体。

```xml
<geom name="visual"
      type="box"
      size="0.1 0.1 0.1"
      rgba="0.2 0.5 0.9 1"
      contype="0"
      conaffinity="0"
      mass="0"/>
```

各个属性的作用如下：

| 属性 | 数值 | 作用 |
|---|---|---|
| rgba | 0.2 0.5 0.9 1 | 显示蓝色外观 |
| contype | 0 | 不声明碰撞类别 |
| conaffinity | 0 | 不接受碰撞类别 |
| mass | 0 | 不贡献推断质量与惯性 |

这样，一个 geom 就可以只承担视觉表示的功能。

这里假设没有额外定义显式 contact pair。

需要特别注意：

**关闭碰撞并不会自动关闭质量和惯性贡献。**

因此，当视觉体和碰撞体同时存在时，应明确规划质量和惯性的来源。

## 6. 创建碰撞体

碰撞体可以设置为参与碰撞，但不显示在渲染图像中。

```xml
<geom name="collision"
      type="box"
      size="0.1 0.1 0.1"
      rgba="0.8 0.2 0.2 0"
      contype="1"
      conaffinity="1"
      mass="1"/>
```

这里：

- Alpha 为 0，因此碰撞体不可见。
- contype 和 conaffinity 均为 1，因此可以参与普通自动碰撞。
- mass 为 1，因此可以为刚体提供质量和惯性。

虽然我们无法直接看到这个 geom，但是它仍然可以与地面、夹爪以及其他物体发生接触。

视觉可见性与物理碰撞是两个独立的属性。

## 7. 使用 group 管理几何体

当一个场景包含大量视觉体和碰撞体时，如果只能通过修改 rgba 来控制可见性，会非常不方便。

MuJoCo 提供了 group 属性，用于对几何体进行分组。

```xml
<geom group="1"/>
```

group 是一个整数属性，默认值为 0。

MuJoCo 的标准可视化机制提供了编号为 0～5 的六个几何体显示组。

我们可以人为约定：

| group | 用途 |
|---:|---|
| 0 | 场景环境 |
| 1 | 视觉几何体 |
| 2 | 碰撞几何体 |
| 3 | 调试辅助几何体 |
| 4 | 其他自定义几何体 |
| 5 | 其他自定义几何体 |

这只是本教程采用的分组规范，并不是 MuJoCo 强制规定的语义。

### 7.1 视觉体分组

```xml
<geom name="visual"
      type="box"
      size="0.1 0.1 0.1"
      group="1"
      contype="0"
      conaffinity="0"
      mass="0"
      rgba="0.2 0.5 0.9 1"/>
```

### 7.2 碰撞体分组

```xml
<geom name="collision"
      type="box"
      size="0.1 0.1 0.1"
      group="2"
      contype="1"
      conaffinity="1"
      mass="1"
      rgba="0.9 0.2 0.2 0.5"/>
```

这里将碰撞体设置为半透明，而不是完全透明。

这样可以通过 Viewer 的显示组开关控制碰撞体是否可见，便于调试。

需要注意：

**group 本身不会决定几何体是否参与碰撞。**

碰撞行为仍然由 contype、conaffinity 以及其他碰撞规则决定。

## 8. 完整实验：分离视觉体与碰撞体

本实验构建一个球形外观的物体，但是使用一个立方体作为其碰撞模型。

这样做是为了直观观察视觉几何与碰撞几何之间的区别。

这不是一个合理的真实球体碰撞模型，而是一个用于理解机制的教学实验。

### 8.1 创建工程目录

```text
mjcf_025/
├── scene.xml
├── main.py
└── inspect_model.py
```

### 8.2 编写 scene.xml

```xml
<mujoco model="visual_collision_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              group="0"
              rgba="0.8 0.8 0.8 1"/>

        <!-- 动态物体 -->
        <body name="object"
              pos="0 0 0.8"
              euler="20 30 10">

            <freejoint/>

            <!-- 视觉体：球形 -->
            <geom name="visual_geom"
                  type="sphere"
                  size="0.1"
                  group="1"
                  contype="0"
                  conaffinity="0"
                  mass="0"
                  rgba="0.2 0.5 0.9 1"/>

            <!-- 碰撞体：立方体 -->
            <geom name="collision_geom"
                  type="box"
                  size="0.12 0.12 0.12"
                  group="2"
                  contype="1"
                  conaffinity="1"
                  mass="1"
                  rgba="0.9 0.3 0.2 0.35"/>

        </body>

    </worldbody>

</mujoco>
```

该物体包含：

- 一个自由刚体。
- 一个球形视觉体。
- 一个立方体碰撞体。
- 由立方体碰撞体推断得到的质量和惯性。

### 8.3 编写 main.py

```python
import time

import mujoco
import mujoco.viewer

# CORE-002：加载模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-007：启动被动 Viewer
with mujoco.viewer.launch_passive(model, data) as viewer:

    # 默认显示视觉体，隐藏碰撞体
    with viewer.lock():
        viewer.opt.geomgroup[0] = 1
        viewer.opt.geomgroup[1] = 1
        viewer.opt.geomgroup[2] = 0

    # CORE-008：判断窗口状态
    while viewer.is_running():

        step_start = time.perf_counter()

        # CORE-005：推进物理仿真
        mujoco.mj_step(model, data)

        # CORE-009：同步可视化状态
        viewer.sync()

        # CORE-010：控制仿真速度
        remaining = (
            model.opt.timestep
            - (time.perf_counter() - step_start)
        )

        if remaining > 0:
            time.sleep(remaining)
```

Linux 和 Windows：

```bash
python main.py
```

macOS：

```bash
mjpython main.py
```

### 8.4 预期实验现象

虽然我们看到的是一个蓝色球体，但是它在物理上表现得更像一个立方体。

例如：

- 下落时按照立方体的碰撞边界接触地面。
- 不会像普通球体一样自由滚动。
- 稳定后球体底部与地面之间可能存在明显间隙。

原因是 MuJoCo 使用立方体碰撞体计算接触，而不是使用球形视觉体计算接触。

当立方体以一个面水平稳定在地面上时，其中心高度近似为：

$$
z_c=0.12\ \mathrm{m}
$$

视觉球体的半径为：

$$
r=0.10\ \mathrm{m}
$$

因此，理想情况下球体底部与地面之间的间隙为：

$$
d=z_c-r=0.02\ \mathrm{m}
$$

实际数值可能受到软接触和求解误差的影响。

## 9. 切换视觉体与碰撞体的显示

MuJoCo Viewer 中可以通过 geom group 的显示选项切换不同组的可见性。

在 Python 中，可以通过：

```python
viewer.opt.geomgroup
```

访问对应的显示选项。

### 9.1 仅显示视觉体

```python
with viewer.lock():
    viewer.opt.geomgroup[1] = 1
    viewer.opt.geomgroup[2] = 0
```

适合正常渲染和视觉数据采集。

### 9.2 仅显示碰撞体

```python
with viewer.lock():
    viewer.opt.geomgroup[1] = 0
    viewer.opt.geomgroup[2] = 1
```

适合检查物体的物理碰撞边界。

### 9.3 同时显示两种几何体

```python
with viewer.lock():
    viewer.opt.geomgroup[1] = 1
    viewer.opt.geomgroup[2] = 1
```

适合检查视觉体与碰撞体之间的空间对齐关系。

| 显示模式 | Visual | Collision |
|---|---:|---:|
| 正常渲染 | 1 | 0 |
| 碰撞调试 | 0 | 1 |
| 几何对齐检查 | 1 | 1 |

改变这些显示选项不会改变物理碰撞行为。

另外，如果 geom 的 Alpha 已经设置为 0，仅开启对应的显示组并不能使其重新可见。因此，在调试碰撞模型时，通常使用非零 Alpha，再通过 group 控制是否显示。

## 10. 视觉体与碰撞体的坐标关系

视觉体和碰撞体应当组织在同一个刚体坐标系下。

```xml
<body name="object" pos="0 0 0.8">

    <freejoint/>

    <geom name="visual"
          pos="0 0 0"
          .../>

    <geom name="collision"
          pos="0 0 0"
          .../>

</body>
```

上述代码是结构示意，省略号需要替换为实际属性。

假设刚体在世界坐标系下的位姿为：

$$
{}^W\mathbf{T}_B
$$

视觉体在刚体坐标系下的局部位姿为：

$$
{}^B\mathbf{T}_V
$$

碰撞体在刚体坐标系下的局部位姿为：

$$
{}^B\mathbf{T}_C
$$

那么视觉体的世界位姿为：

$$
{}^W\mathbf{T}_V
=
{}^W\mathbf{T}_B
{}^B\mathbf{T}_V
$$

碰撞体的世界位姿为：

$$
{}^W\mathbf{T}_C
=
{}^W\mathbf{T}_B
{}^B\mathbf{T}_C
$$

两个几何体共享同一个刚体运动。

因此，它们之间的相对位姿保持不变：

$$
{}^V\mathbf{T}_C
=
({}^B\mathbf{T}_V)^{-1}
{}^B\mathbf{T}_C
$$

这也是为什么我们不需要分别跟踪视觉模型和碰撞模型。

对于从 Blender、SAM3D 或其他三维重建工具导入的模型，需要特别检查：

- 模型原点是否一致。
- 模型尺度是否一致。
- 坐标轴方向是否一致。
- 碰撞体是否与视觉模型正确对齐。

这些内容将在后续 mesh 资产建模教程中进一步学习。

## 11. 避免重复计算质量和惯性

假设我们定义：

```xml
<body name="object">

    <freejoint/>

    <geom name="visual"
          type="sphere"
          size="0.1"
          mass="1"
          contype="0"
          conaffinity="0"/>

    <geom name="collision"
          type="sphere"
          size="0.1"
          mass="1"/>

</body>
```

如果没有显式惯性配置，并且两个 geom 都参与惯性推断，那么刚体质量为：

$$
m=1+1=2\ \mathrm{kg}
$$

虽然我们只想构建一个质量为 1 kg 的物体，但是由于视觉体和碰撞体都贡献了质量，最终得到了错误的质量。

可以通过以下三种方式解决这个问题。

### 11.1 方法一：视觉体质量设置为 0

```xml
<geom name="visual"
      type="sphere"
      size="0.1"
      mass="0"
      contype="0"
      conaffinity="0"/>

<geom name="collision"
      type="sphere"
      size="0.1"
      mass="1"/>
```

此时：

$$
m=0+1=1\ \mathrm{kg}
$$

这是比较直观的处理方法。

### 11.2 方法二：显式定义刚体惯性

可以复用 MJCF-022 中学习的 inertial 元素。

```xml
<body name="object">

    <freejoint/>

    <inertial pos="0 0 0"
              mass="1"
              diaginertia="0.004 0.004 0.004"/>

    <geom name="visual"
          type="sphere"
          size="0.1"
          group="1"
          contype="0"
          conaffinity="0"
          rgba="0.2 0.5 0.9 1"/>

    <geom name="collision"
          type="box"
          size="0.1 0.1 0.1"
          group="2"
          rgba="0.9 0.2 0.2 0.3"/>

</body>
```

在默认惯性推断配置下，显式 inertial 优先于 geom 推断得到的惯性。

这里采用的是质量为 1 kg、半径为 0.1 m 的均匀实心球体惯性：

$$
I=\frac{2}{5}mr^2=0.004\ \mathrm{kg\cdot m^2}
$$

这样就实现了视觉几何、碰撞几何和惯性属性的独立定义。

对于已经获得真实质量、质心和惯性参数的机器人资产，这种方式更加明确。

### 11.3 方法三：使用 inertiagrouprange

MuJoCo 还可以通过 compiler 的 inertiagrouprange 属性，限制哪些 group 中的 geom 可以用于推断刚体惯性。

```xml
<compiler inertiagrouprange="2 2"/>
```

这里表示只有 group 为 2 的 geom 才能参与基于几何体的惯性推断。

配合：

```xml
<geom name="visual"
      group="1"
      .../>

<geom name="collision"
      group="2"
      .../>
```

即可在模型编译阶段排除视觉组的惯性贡献。

需要注意，inertiagrouprange 是全局编译配置，会影响整个模型中需要通过 geom 推断惯性的刚体。

如果其他动态刚体没有有效的 group 2 几何体，也没有显式惯性定义，就可能出现质量或惯性无效的问题。

因此，在复杂机器人模型中使用该属性时，需要统一规划几何体分组。

## 12. 验证刚体的质量和惯性

创建 inspect_model.py：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

body_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_BODY,
    "object"
)

print("Body mass:")
print(model.body_mass[body_id])

print("Center of mass:")
print(model.body_ipos[body_id])

print("Principal inertia:")
print(model.body_inertia[body_id])

print("Geometry groups:")
print(model.geom_group)

print("Contact types:")
print(model.geom_contype)

print("Contact affinities:")
print(model.geom_conaffinity)
```

运行：

```bash
python inspect_model.py
```

对于第 8 节中的实验模型，预期刚体质量为：

```text
1.0
```

碰撞立方体的边长为：

$$
a=2\times0.12=0.24\ \mathrm{m}
$$

均匀实心立方体绕质心的转动惯量为：

$$
I_x=I_y=I_z
=
\frac{1}{6}ma^2
$$

代入数值：

$$
I=\frac{1}{6}\times1\times0.24^2
=0.0096\ \mathrm{kg\cdot m^2}
$$

因此，预期惯性输出为：

```text
[0.0096 0.0096 0.0096]
```

这说明物体的质量和惯性来自立方体碰撞模型，而不是球形视觉模型。

## 13. 复合碰撞体（Compound Collision Geometry）

对于结构比较复杂的物体，一个简单的 geom 往往无法准确描述其碰撞结构。

例如：

- 马克杯具有杯口和把手。
- 碗具有内部空腔。
- 托盘具有底板和边缘。
- 夹爪具有多个接触表面。

我们可以使用多个简单 geom 共同构建一个刚体的碰撞模型。

```mermaid
flowchart TD
    A[Object Body] --> B[Visual Geometry]
    A --> C[Collision Geom 1]
    A --> D[Collision Geom 2]
    A --> E[Collision Geom 3]
    A --> F[Collision Geom N]

    C --> G[Compound Collision Geometry]
    D --> G
    E --> G
    F --> G
```

从几何角度，可以将复合碰撞体表示为多个几何区域的并集：

$$
\mathcal{G}_{collision}
=
\bigcup_{i=1}^{N}
\mathcal{G}_i
$$

在 MuJoCo 中，这些 geom 仍然是独立的碰撞几何体，但由于属于同一个 body，它们共同描述该刚体的物理边界。

需要注意，这种几何并集并不意味着 MuJoCo 会自动对重叠部分的质量和惯性进行去重。

## 14. 实践案例：构建具有内部空腔的容器

假设我们希望构建一个方形容器，其外部尺寸为：

- 长度：20 cm。
- 宽度：20 cm。
- 高度：10 cm。
- 壁厚：1 cm。

如果直接使用一个 box：

```xml
<geom type="box"
      size="0.1 0.1 0.05"/>
```

得到的是一个实心立方体结构。

机器人无法将其他物体放入其内部。

为了构建具有内部空腔的容器，我们可以使用五个 box：

- 一个底板。
- 左侧壁。
- 右侧壁。
- 前侧壁。
- 后侧壁。

### 14.1 定义局部坐标系

将容器底面中心定义为 body 坐标系原点。

Z 轴向上。

底板位于：

$$
z=0.005
$$

四个侧壁从底板上表面开始，延伸至容器顶部。

侧壁中心高度为：

$$
z=\frac{0.01+0.10}{2}=0.055
$$

### 14.2 计算各部分几何尺寸

| 部件 | size | pos |
|---|---|---|
| 底板 | 0.1 0.1 0.005 | 0 0 0.005 |
| 左侧壁 | 0.005 0.1 0.045 | -0.095 0 0.055 |
| 右侧壁 | 0.005 0.1 0.045 | 0.095 0 0.055 |
| 前侧壁 | 0.09 0.005 0.045 | 0 -0.095 0.055 |
| 后侧壁 | 0.09 0.005 0.045 | 0 0.095 0.055 |

前后侧壁的 X 方向半尺寸设置为 0.09 m，以避免与左右侧壁发生体积重叠。

最终得到的内部空间尺寸为：

$$
0.18\times0.18\times0.09\ \mathrm{m}
$$

### 14.3 完整 scene.xml

```xml
<mujoco model="compound_container">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              group="0"
              rgba="0.8 0.8 0.8 1"/>

        <!-- 固定容器 -->
        <body name="container"
              pos="0 0 0">

            <!-- 底板 -->
            <geom name="bottom"
                  type="box"
                  size="0.1 0.1 0.005"
                  pos="0 0 0.005"
                  group="2"
                  rgba="0.2 0.5 0.9 0.7"/>

            <!-- 左侧壁 -->
            <geom name="left_wall"
                  type="box"
                  size="0.005 0.1 0.045"
                  pos="-0.095 0 0.055"
                  group="2"
                  rgba="0.2 0.5 0.9 0.7"/>

            <!-- 右侧壁 -->
            <geom name="right_wall"
                  type="box"
                  size="0.005 0.1 0.045"
                  pos="0.095 0 0.055"
                  group="2"
                  rgba="0.2 0.5 0.9 0.7"/>

            <!-- 前侧壁 -->
            <geom name="front_wall"
                  type="box"
                  size="0.09 0.005 0.045"
                  pos="0 -0.095 0.055"
                  group="2"
                  rgba="0.2 0.5 0.9 0.7"/>

            <!-- 后侧壁 -->
            <geom name="back_wall"
                  type="box"
                  size="0.09 0.005 0.045"
                  pos="0 0.095 0.055"
                  group="2"
                  rgba="0.2 0.5 0.9 0.7"/>

        </body>

        <!-- 放入容器中的球体 -->
        <body name="ball"
              pos="0 0 0.4">

            <freejoint/>

            <geom name="ball_geom"
                  type="sphere"
                  size="0.03"
                  mass="0.05"
                  group="0"
                  rgba="0.9 0.3 0.2 1"/>

        </body>

    </worldbody>

</mujoco>
```

使用以下程序运行：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

mujoco.viewer.launch(model, data)
```

本实验直接显示复合碰撞体，暂时不引入独立的 mesh 视觉模型。

### 14.4 预期实验现象

球体在重力作用下进入容器内部，并与容器底板发生接触。

容器底板上表面高度为：

$$
z_{bottom}=0.01
$$

球体半径为：

$$
r=0.03
$$

因此，球体稳定后的中心高度近似为：

$$
z_{ball}=0.01+0.03=0.04\ \mathrm{m}
$$

如果将容器替换为一个实心 box，那么球体将无法进入容器内部，而是停留在容器顶部附近。

这就是复合碰撞体对于机器人操作任务的重要意义。

## 15. 如何为马克杯设计碰撞模型？

考虑一个真实的马克杯。

视觉模型可以使用高精度 mesh 表示：

- 杯口。
- 杯壁。
- 杯底。
- 把手。
- 表面纹理。

碰撞模型则需要根据机器人执行的任务进行设计。

### 15.1 方案一：单圆柱近似

```xml
<geom type="cylinder"
      size="0.04 0.05"/>
```

优点：

- 几何结构简单。
- 碰撞计算成本较低。
- 适合部分杯身外侧接触任务。

缺点：

- 无法表达杯子内部空腔。
- 无法表达把手。
- 不适合向杯中放置物体。
- 不适合抓取杯把手。

### 15.2 方案二：复合基本几何体

使用：

- 一个圆柱形底板。
- 多个沿圆周分布的薄 box 近似杯壁。
- 多个 capsule 或 box 近似把手。

这种方式可以保留杯子的内部空腔以及把手的部分几何结构。

但是，杯壁和把手的曲面会存在一定近似误差。

### 15.3 方案三：凸分解（Convex Decomposition）

将复杂的非凸三维模型分解为多个凸几何模型。

$$
\mathcal{G}
\approx
\bigcup_{i=1}^{N}
\mathcal{H}_i
$$

其中每一个 $\mathcal{H}_i$ 都是凸几何体。

这种方式能够在保留更多复杂几何结构的同时，使用适合凸几何体的碰撞检测机制。

对于普通 mesh 碰撞，MuJoCo 通常使用其凸包进行碰撞计算，而不是直接按照任意非凸三角网格的内部结构进行接触求解。

因此，即使一个视觉 mesh 具有真实的杯口和内部空腔，也不能直接假设其碰撞模型具有相同的空腔。

对于需要保留非凸结构的物体，通常需要使用多个凸碰撞体、复合基本几何体，或者其他适合的碰撞表示。

## 16. 根据机器人任务选择碰撞精度

不同任务对于碰撞模型的要求并不相同。

| 操作任务 | 关键碰撞结构 | 推荐建模方式 |
|---|---|---|
| 推动方块 | 外部平面 | box |
| 抓取瓶身 | 圆柱形外表面 | cylinder |
| 抓取马克杯杯身 | 杯身外轮廓 | 圆柱近似或凸分解 |
| 抓取马克杯把手 | 把手及内部开口 | 复合几何体或凸分解 |
| 将物体放入杯中 | 杯口、杯壁、杯底 | 保留空腔的复合碰撞体 |
| 叠放碗 | 内外曲面与接触边缘 | 高精度复合碰撞体 |
| 插孔任务 | 孔径、边缘、间隙 | 高精度局部碰撞模型 |
| 机械臂避障 | 连杆外部边界 | capsule、box 或凸模型 |

因此，碰撞模型的设计不仅取决于物体本身，也取决于机器人需要如何操作该物体。

可以将碰撞模型选择抽象为一个任务相关的优化问题：

$$
\mathcal{G}_{collision}^{*}
=
\arg\min_{\mathcal{G}}
\left[
\lambda_1 E_{task}(\mathcal{G})
+
\lambda_2 C_{compute}(\mathcal{G})
\right]
$$

其中：

- $E_{task}$：碰撞近似对任务相关接触结构造成的误差。
- $C_{compute}$：碰撞检测与接触求解的计算成本。
- $\lambda_1,\lambda_2$：两个目标之间的权重。

这是一种概念性的建模目标，并不是 MuJoCo 内置的碰撞模型优化算法。

## 17. 可复用的物体建模模板

在后续机器人仿真环境中，可以采用以下结构组织操作物体。

```xml
<body name="object"
      pos="0 0 0.5">

    <!-- 运动自由度 -->
    <freejoint/>

    <!-- 独立惯性属性 -->
    <inertial pos="0 0 0"
              mass="1"
              diaginertia="0.004 0.004 0.004"/>

    <!-- 视觉模型 -->
    <geom name="object_visual"
          type="sphere"
          size="0.1"
          group="1"
          contype="0"
          conaffinity="0"
          rgba="0.2 0.5 0.9 1"/>

    <!-- 碰撞模型 -->
    <geom name="object_collision"
          type="sphere"
          size="0.1"
          group="2"
          contype="1"
          conaffinity="1"
          friction="0.8 0.005 0.0001"
          rgba="0.9 0.2 0.2 0.3"/>

    <!-- 语义关键点 -->
    <site name="top_center"
          pos="0 0 0.1"
          size="0.005"
          rgba="1 0 0 1"/>

    <site name="bottom_center"
          pos="0 0 -0.1"
          size="0.005"
          rgba="0 1 0 1"/>

</body>
```

这里，一个物体已经包含四种不同的表示：

| 表示 | MJCF 元素 | 用途 |
|---|---|---|
| 视觉表示 | geom | 渲染与视觉感知 |
| 碰撞表示 | geom | 物理接触 |
| 动力学表示 | inertial | 刚体运动 |
| 语义表示 | site | 关键点与任务参考位置 |

这种结构特别适合后续构建具有语义关键点的机器人操作物体。

当物体发生平移或旋转时，视觉体、碰撞体和关键点都会随同一个 body 一起运动。

## 18. 动手实验

### 实验一：改变碰撞体形状

将第 8 节中的立方体碰撞体修改为：

```xml
type="sphere"
size="0.1"
```

保持视觉体不变。

观察物体的滚动行为以及与地面的接触位置是否发生变化。

### 实验二：改变视觉体尺寸

将视觉球体的半径修改为：

```xml
size="0.18"
```

保持碰撞立方体不变。

观察视觉模型是否出现穿过地面的现象。

由于视觉体不参与碰撞且质量为 0，其尺寸变化不会改变本实验中的刚体动力学参数。

### 实验三：验证质量重复计算

将视觉体的质量由：

```xml
mass="0"
```

修改为：

```xml
mass="1"
```

重新加载模型，并运行 inspect_model.py。

观察刚体质量是否由 1 kg 变为 2 kg。

### 实验四：改变碰撞体显示状态

分别显示：

- 视觉体。
- 碰撞体。
- 视觉体和碰撞体。

验证显示组的切换不会改变碰撞配置。

### 实验五：构建具有空腔的容器

将第 14 节中的五个 box 替换为一个实心 box：

```xml
<geom type="box"
      size="0.1 0.1 0.05"
      pos="0 0 0.05"/>
```

比较球体最终停止的位置。

### 实验六：设计马克杯碰撞结构

假设一个马克杯具有以下尺寸：

- 外径：8 cm。
- 高度：10 cm。
- 杯壁厚度：4 mm。
- 杯底厚度：6 mm。

尝试使用多个基本几何体构建具有内部空腔的杯身。

进一步考虑如何添加具有可抓取空间的把手。

## 19. 常见问题

### MuJoCo 是否存在专门的 visual 和 collision 元素？

在 MJCF 中，通常使用 geom 元素配合不同属性实现视觉体和碰撞体。

visual geom 和 collision geom 是建模功能上的区分，而不是两种独立的 MJCF geom 类型。

### group="2" 是否意味着该 geom 是碰撞体？

不是。

group 的语义由建模者自行定义。

是否参与普通自动碰撞，主要由 contype 和 conaffinity 等碰撞规则决定。

### 是否所有视觉体都需要设置 mass="0"？

不一定。

如果刚体已经具有显式 inertial，或者视觉体已经被排除在惯性推断范围之外，就不必依赖 mass="0" 来避免重复计算。

但对于初学者，明确设置视觉体的质量贡献通常更容易理解和检查。

### 碰撞体一定要比视觉体简单吗？

不一定。

对于插孔、叠放、精细抓取等任务，碰撞模型可能需要保留非常精细的局部几何结构。

### 一个物体可以包含多个碰撞体吗？

可以。

多个 geom 可以共同描述同一个刚体的复杂碰撞结构。

### 碰撞体之间可以存在重叠吗？

可以。

同一刚体内部的 geom 通常不会相互产生自动碰撞。

但是，重叠部分可能造成基于 geom 的质量和惯性重复计算，也可能使物体与外部几何体产生冗余接触。

### 为什么导入的杯子模型无法放入其他物体？

一种常见原因是普通 mesh 碰撞使用了凸包，导致原本的内部空腔在碰撞表示中被填充。

需要检查实际碰撞几何，而不仅仅是渲染出来的视觉模型。

### 隐藏碰撞体能提高物理仿真速度吗？

隐藏碰撞体主要影响渲染，不会直接减少物理碰撞检测。

如果希望优化物理仿真性能，需要优化碰撞几何、碰撞过滤规则以及接触求解配置。

## 20. 本节总结

本节新增的核心属性为：

```xml
group="1"
```

通过组合此前学习的属性，我们可以分别构建：

**视觉体：**

```xml
<geom group="1"
      contype="0"
      conaffinity="0"
      mass="0"/>
```

**碰撞体：**

```xml
<geom group="2"
      contype="1"
      conaffinity="1"/>
```

**独立惯性：**

```xml
<inertial pos="0 0 0"
          mass="1"
          diaginertia="0.004 0.004 0.004"/>
```

一个完整的机器人操作物体可以抽象为：

$$
\boxed{
\mathcal{O}
=
\left(
\mathcal{G}_{visual},
\mathcal{G}_{collision},
\mathcal{I},
\mathcal{K}
\right)
}
$$

其中：

- $\mathcal{G}_{visual}$：视觉表示。
- $\mathcal{G}_{collision}$：碰撞表示。
- $\mathcal{I}$：惯性表示。
- $\mathcal{K}$：语义关键点表示。

四种表示共享同一个刚体坐标系，但是分别服务于不同的机器人仿真功能。

## 21. 掌握标准

- [ ] 理解视觉体与碰撞体的区别。
- [ ] 能够创建不参与碰撞的视觉体。
- [ ] 能够创建不可见或半透明的碰撞体。
- [ ] 掌握 group 属性。
- [ ] 能够切换不同几何体组的显示状态。
- [ ] 理解视觉体与碰撞体之间的坐标关系。
- [ ] 能够避免质量和惯性的重复计算。
- [ ] 理解 inertiagrouprange 的作用。
- [ ] 能够使用多个 geom 构建复合碰撞体。
- [ ] 理解凸包对于非凸物体碰撞建模的局限性。
- [ ] 能够根据机器人操作任务选择碰撞模型。

## 22. 参考资料

- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — inertial](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-inertial)
- [MuJoCo XML Reference — compiler](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler)
- [MuJoCo Computation — Collision Detection](https://mujoco.readthedocs.io/en/stable/computation/index.html#collision-detection)
- [MuJoCo Visualization](https://mujoco.readthedocs.io/en/stable/programming/visualization.html)
- [MuJoCo Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)

## 23. 后续知识

至此，我们已经完成了物体物理属性建模阶段的全部原子知识。

接下来，将质量、密度、惯性、摩擦、碰撞过滤以及视觉体与碰撞体分离等知识组合起来，构建一组能够被机器人实际操作的仿真物体。

下一节：MJCF-P005：构建具有物理属性的操作物体（Physical Manipulation Objects）。