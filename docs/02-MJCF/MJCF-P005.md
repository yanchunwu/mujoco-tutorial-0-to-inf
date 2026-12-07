# MJCF-P005：构建具有完整物理属性的操作物体（Physical Manipulation Object）

<!--
知识资产登记
- 知识编号：MJCF-P005
- 知识名称：构建具有完整物理属性的操作物体
- 英文名称：Physical Manipulation Object
- 知识层级：L2 组合知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004～MJCF-025、CORE-P001
- 新增核心 API：无
- 复用知识：body、geom、freejoint、site、mass、density、inertial、friction、contype、conaffinity、group
- 实践对象：马克杯
- 核心概念：机器人操作资产、复合几何建模、物理属性建模、语义关键点、资产验证
- 示例文件：scene.xml、main.py、inspect_object.py、record_keypoints.py
- 预计学习时间：40～60 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们已经分别学习了如何定义物体的几何结构、质量、密度、惯性、摩擦属性、碰撞规则以及语义关键点。

这些知识单独来看都比较简单，但是在实际机器人仿真中，我们需要将它们组合起来，构建一个具有完整物理意义的操作物体。

例如，对于一个马克杯，我们不仅需要知道它的外观，还需要知道：

- 它的实际尺寸是多少？
- 它的质量和质心在哪里？
- 机器人能否抓住它的把手？
- 它的内部能否容纳其他物体？
- 它与桌面之间具有怎样的摩擦属性？
- 如何获取杯口、杯底和把手的三维关键点？
- 当杯子发生移动和旋转时，这些关键点如何变化？

本节将通过一个马克杯建模项目，将前面学习的原子知识组合成一个可以复用的机器人仿真资产。

## 1. 学习目标

- 掌握完整机器人操作物体的建模流程。
- 能够根据真实物体尺寸建立仿真几何结构。
- 能够构建具有内部空间的复合碰撞体。
- 能够定义合理的质量、惯性和摩擦属性。
- 能够建立物体局部坐标系。
- 能够定义物体的语义关键点。
- 能够验证物体的几何结构与物理属性。
- 能够获取物体运动过程中的三维关键点轨迹。

## 2. 知识复用关系

本节不引入新的核心 MuJoCo API，而是组合之前已经学习的知识。

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 构建杯身和把手 |
| MJCF-005 | 定义几何物体的位置 | 确定各个组件的位置 |
| MJCF-006 | 定义几何物体的尺寸 | 根据真实尺寸建模 |
| MJCF-007 | 定义几何物体的颜色 | 设置杯子外观 |
| MJCF-008 | 定义几何物体的朝向 | 构建环形杯壁 |
| MJCF-009 | 创建刚体 | 组织马克杯结构 |
| MJCF-010 | 刚体与几何体的关系 | 构建复合刚体 |
| MJCF-011 | 创建自由关节 | 实现杯子的自由运动 |
| MJCF-019 | 定义参考位置与标记点 | 定义语义关键点 |
| MJCF-020 | 定义物体的质量 | 设置杯子总质量 |
| MJCF-021 | 定义物体的密度 | 理解材料与质量的关系 |
| MJCF-022 | 定义刚体的惯性 | 设置动力学属性 |
| MJCF-023 | 定义物体的摩擦属性 | 模拟杯子与桌面的接触 |
| MJCF-024 | 定义碰撞过滤规则 | 管理碰撞关系 |
| MJCF-025 | 分离视觉体与碰撞体 | 独立管理几何表示 |
| CORE-P001 | 构建完整仿真程序 | 运行与观察仿真 |

## 3. 项目需求

本项目需要构建一个具有以下功能的马克杯：

1. 可以在三维空间中自由移动和旋转。
2. 可以在重力作用下落到桌面。
3. 可以与其他物体发生碰撞。
4. 杯口具有真实的内部空间。
5. 把手具有可供物体穿过的内部空间。
6. 具有合理的质量和惯性。
7. 具有明确的语义关键点。
8. 可以通过 Python 获取其三维状态。

整个资产的建模流程如下：

```mermaid
flowchart TD
    A[物体尺寸与物理参数] --> B[定义局部坐标系]
    B --> C[构建几何结构]
    C --> D[定义碰撞结构]
    D --> E[定义质量与惯性]
    E --> F[定义摩擦属性]
    F --> G[定义语义关键点]
    G --> H[构建完整 MJCF]
    H --> I[几何与物理验证]
    I --> J[可复用操作物体资产]
```

## 4. 定义马克杯的物理规格

假设我们需要建模一个普通陶瓷马克杯。

采用以下教学参数：

| 参数 | 数值 |
|---|---:|
| 杯身外径 | 8 cm |
| 杯身高度 | 10 cm |
| 杯壁厚度 | 4 mm |
| 杯底厚度 | 5 mm |
| 把手外部宽度 | 3.5 cm |
| 把手外部高度 | 6 cm |
| 把手截面厚度 | 8 mm |
| 总质量 | 300 g |

将所有尺寸转换为国际单位制：

```text
外半径：0.04 m
内半径：0.036 m
高度：0.10 m
杯壁厚度：0.004 m
杯底厚度：0.005 m
总质量：0.30 kg
```

这里采用等直径圆柱形杯身，而不是具有锥度的真实马克杯。

实际建模时，应使用游标卡尺、电子秤等工具获取真实物体的参数。

## 5. 定义物体局部坐标系

在构建任何物体资产之前，都应该首先明确物体的局部坐标系。

本项目采用以下约定：

- 原点位于杯底外表面的中心。
- Z 轴沿杯身方向向上。
- X 轴指向杯柄。
- Y 轴根据右手坐标系确定。

因此：

```text
杯底中心：(0, 0, 0)
杯口中心：(0, 0, 0.10)
杯柄方向：+X
```

杯子的局部坐标系不一定与其质心坐标系重合。

例如，杯柄会使整个物体的质心向 X 轴正方向偏移。

在 MuJoCo 中：

```xml
<body name="mug" pos="0 0 0.85">

    <freejoint name="mug_joint"/>

</body>
```

这里的 pos 定义杯子局部坐标系原点在初始世界坐标系中的位置。

杯身、杯柄、惯性属性和语义关键点都可以相对于这个局部坐标系进行定义。

## 6. 构建杯底

杯底可以使用一个圆柱体进行近似。

杯底半径：

$$
R=0.04\ \mathrm{m}
$$

杯底厚度：

$$
t_b=0.005\ \mathrm{m}
$$

由于 cylinder 的第二个 size 参数表示半高度，因此：

```xml
<geom name="mug_bottom"
      type="cylinder"
      size="0.04 0.0025"
      pos="0 0 0.0025"/>
```

这样，杯底的竖直范围为：

$$
z\in[0,0.005]
$$

杯底上表面位于：

$$
z=0.005\ \mathrm{m}
$$

这也是杯子内部空间的最低位置。

## 7. 构建具有内部空间的杯壁

### 7.1 为什么不能直接使用 Cylinder

如果直接使用：

```xml
<geom type="cylinder"
      size="0.04 0.05"
      pos="0 0 0.05"/>
```

得到的是一个实心圆柱体。

虽然它具有与马克杯类似的外轮廓，但是整个杯子内部都会被碰撞几何体填充。

机器人无法将其他物体放入杯中。

因此，我们需要构建一个具有内部空间的杯身。

### 7.2 使用多个 Box 近似圆形杯壁

我们可以将圆形杯壁分解为多个沿圆周排列的长方体。

假设使用 N 个长方体。

第 i 个长方体的角度为：

$$
\theta_i=\frac{2\pi i}{N}
$$

杯壁中心半径为：

$$
r_c=\frac{R_{outer}+R_{inner}}{2}
$$

代入数值：

$$
r_c=\frac{0.04+0.036}{2}
=0.038
$$

第 i 个杯壁组件的中心位置为：

$$
x_i=r_c\cos\theta_i
$$

$$
y_i=r_c\sin\theta_i
$$

杯壁中心高度为：

$$
z_i=\frac{0.005+0.10}{2}
=0.0525
$$

杯壁半高度为：

$$
h_z=\frac{0.10-0.005}{2}
=0.0475
$$

### 7.3 定义杯壁组件的尺寸

每个 Box 的局部 X 轴沿径向，局部 Y 轴沿切向。

径向半厚度为：

$$
h_x=\frac{0.004}{2}=0.002
$$

为了减少相邻组件之间的缝隙，可以采用以下切向半长度：

$$
h_y=R_{outer}\tan\left(\frac{\pi}{N}\right)
$$

当 N=16 时：

$$
h_y\approx0.007956
$$

因此，每一个杯壁组件可以表示为：

```xml
<geom type="box"
      size="0.002 0.007956 0.0475"
      pos="0.038 0 0.0525"
      euler="0 0 0"/>
```

其他组件只需要改变位置与绕 Z 轴的旋转角度。

这种方式得到的是一个近似圆形的复合杯壁，而不是精确的圆柱形薄壁。

相邻 Box 在角部存在一定重叠。

## 8. 使用 Python 自动生成杯壁

如果手动编写 16 个 geom，会产生大量重复代码。

因此，可以使用 Python 自动生成 MJCF 文件。

```python
import math

N = 16

outer_radius = 0.04
inner_radius = 0.036

radius = (
    outer_radius + inner_radius
) / 2

half_thickness = (
    outer_radius - inner_radius
) / 2

half_width = (
    outer_radius * math.tan(math.pi / N)
)

for i in range(N):

    theta = 2 * math.pi * i / N

    x = radius * math.cos(theta)
    y = radius * math.sin(theta)

    angle = math.degrees(theta)

    print(
        f'<geom name="wall_{i:02d}" '
        f'type="box" '
        f'size="{half_thickness:.6f} '
        f'{half_width:.6f} 0.0475" '
        f'pos="{x:.6f} {y:.6f} 0.0525" '
        f'euler="0 0 {angle:.6f}"/>'
    )
```

运行后即可生成沿圆周排列的 16 个杯壁组件。

这里没有引入新的 MuJoCo API，只是通过 Python 自动生成已经掌握的 MJCF 元素。

这也是程序化仿真资产建模的基本思想。

## 9. 构建杯柄

为了保留杯柄内部的空洞，我们使用三个 Box 构建一个近似 C 形的把手。

分别为：

- 上部连接段。
- 外侧竖直段。
- 下部连接段。

杯柄位于杯身的 X 轴正方向。

### 9.1 上部连接段

```xml
<geom name="handle_top"
      type="box"
      size="0.0175 0.004 0.004"
      pos="0.0575 0 0.076"/>
```

### 9.2 外侧竖直段

```xml
<geom name="handle_outer"
      type="box"
      size="0.004 0.004 0.022"
      pos="0.071 0 0.05"/>
```

### 9.3 下部连接段

```xml
<geom name="handle_bottom"
      type="box"
      size="0.0175 0.004 0.004"
      pos="0.0575 0 0.024"/>
```

杯柄的外部范围近似为：

$$
x\in[0.04,0.075]
$$

$$
z\in[0.02,0.08]
$$

这种结构虽然不能完全还原真实马克杯的圆弧形把手，但是保留了把手内部的空间。

因此，可以用于初步验证抓取、穿入和挂杯等操作的几何可行性。

## 10. 定义视觉体与碰撞体

根据 MJCF-025，我们可以为同一个刚体建立两套几何表示。

本项目采用：

| Group | 用途 |
|---:|---|
| 0 | 桌面与环境 |
| 1 | 马克杯视觉体 |
| 2 | 马克杯碰撞体 |

视觉体：

```xml
group="1"
contype="0"
conaffinity="0"
mass="0"
rgba="0.85 0.85 0.82 1"
```

碰撞体：

```xml
group="2"
contype="1"
conaffinity="1"
rgba="1 0.3 0.2 0.4"
```

由于本节尚未学习外部 Mesh 导入，因此暂时使用相同的基本几何结构分别构建视觉体与碰撞体。

这样做的主要目的是建立资产组织方式。

后续只需要将视觉体替换为高精度 Mesh，就可以在保留原有碰撞结构的情况下提高渲染质量。

对于当前这种视觉与碰撞形状完全一致的简单模型，实际工程中也可以直接使用一套 geom，避免重复几何体。

## 11. 定义质量与惯性

### 11.1 物体总质量

设定马克杯总质量为：

$$
m=0.30\ \mathrm{kg}
$$

由于我们使用多个 Box 近似杯壁，相邻组件存在一定的重叠。

如果直接通过密度计算质量，可能会重复计算部分体积。

因此，本项目使用显式 inertial 定义整个刚体的物理属性。

### 11.2 估计质心

假设：

- 杯身质量为 0.26 kg。
- 杯柄质量为 0.04 kg。
- 杯身质心近似位于 (0, 0, 0.047)。
- 杯柄质心近似位于 (0.064, 0, 0.05)。

整体质心为：

$$
\mathbf{c}
=
\frac{
m_b\mathbf{c}_b+
m_h\mathbf{c}_h
}{
m_b+m_h
}
$$

计算得到：

$$
\mathbf{c}
\approx
(0.00853,0,0.0474)
$$

由于杯柄位于 X 轴正方向，质心也会向该方向偏移。

### 11.3 估计转动惯量

本节采用以下近似惯性参数：

$$
I_{xx}=0.00045
$$

$$
I_{yy}=0.00060
$$

$$
I_{zz}=0.00055
$$

单位为：

$$
\mathrm{kg\cdot m^2}
$$

对应的 MJCF 为：

```xml
<inertial pos="0.00853 0 0.0474"
          mass="0.30"
          diaginertia="0.00045 0.00060 0.00055"/>
```

这里的惯性参数是教学使用的近似值，并不是通过真实马克杯测量或者精确几何积分得到的结果。

对于高精度 Real2Sim，需要进一步计算完整惯性张量及其主轴方向。

## 12. 定义摩擦属性

根据 MJCF-023，我们可以为杯子的碰撞几何体设置：

```xml
friction="0.6 0.005 0.0001"
condim="4"
```

其中：

| 参数 | 数值 | 含义 |
|---|---:|---|
| Sliding Friction | 0.6 | 滑动摩擦 |
| Torsional Friction | 0.005 | 扭转摩擦 |
| Rolling Friction | 0.0001 | 滚动摩擦 |

这里使用 condim="4"，启用法向接触、两个切向摩擦方向以及扭转摩擦。

滚动摩擦参数虽然已经定义，但在 condim="4" 的接触中不会被启用。

如果需要同时考虑滚动摩擦，可以使用：

```xml
condim="6"
```

这些数值只是初始仿真参数。

真实陶瓷杯与桌面之间的摩擦属性需要根据接触材料和实际实验进行校准。

## 13. 定义马克杯的语义关键点

对于机器人操作任务，我们不仅关心杯子的整体位姿，还关心与操作相关的局部结构。

本项目定义 13 个语义关键点。

### 13.1 杯口关键点

杯口中心以及四个沿外圆周均匀分布的关键点：

| 编号 | 名称 | 局部坐标 |
|---|---|---|
| 1 | top_center | (0, 0, 0.10) |
| 2 | top_x_positive | (0.04, 0, 0.10) |
| 3 | top_y_positive | (0, 0.04, 0.10) |
| 4 | top_x_negative | (-0.04, 0, 0.10) |
| 5 | top_y_negative | (0, -0.04, 0.10) |

### 13.2 杯底关键点

| 编号 | 名称 | 局部坐标 |
|---|---|---|
| 6 | bottom_center | (0, 0, 0) |
| 7 | bottom_x_positive | (0.04, 0, 0) |
| 8 | bottom_y_positive | (0, 0.04, 0) |
| 9 | bottom_x_negative | (-0.04, 0, 0) |
| 10 | bottom_y_negative | (0, -0.04, 0) |

### 13.3 杯柄关键点

| 编号 | 名称 | 局部坐标 |
|---|---|---|
| 11 | handle_top | (0.0575, 0, 0.076) |
| 12 | handle_center | (0.071, 0, 0.05) |
| 13 | handle_bottom | (0.0575, 0, 0.024) |

这里的杯柄中心指外侧竖直段的中心，而不是杯柄空洞的中心。

这些关键点通过 site 进行定义：

```xml
<site name="kp_01_top_center"
      type="sphere"
      size="0.003"
      pos="0 0 0.10"
      rgba="1 0 0 1"/>
```

所有关键点都定义在马克杯的局部坐标系中。

当马克杯发生运动时，MuJoCo 会自动计算这些 site 在世界坐标系下的位置。

需要注意，这些点是基于理想杯子结构定义的语义参考点，不要求每一个点都恰好位于离散碰撞几何体的表面。

## 14. 创建完整工程

创建以下工程目录：

```text
mjcf_p005/
├── generate_scene.py
├── scene.xml
├── main.py
├── inspect_object.py
└── record_keypoints.py
```

其中：

- generate_scene.py：程序化生成马克杯与仿真场景。
- scene.xml：生成的完整 MJCF 模型。
- main.py：运行交互式仿真。
- inspect_object.py：检查物体物理属性。
- record_keypoints.py：记录三维关键点轨迹。

## 15. 编写 generate_scene.py

由于杯壁具有大量重复结构，本项目使用 Python 自动生成完整 MJCF。

```python
import math
from pathlib import Path
import xml.etree.ElementTree as ET


ROOT = Path(__file__).resolve().parent

# =====================================
# 1. 定义物体尺寸
# =====================================

N = 16

OUTER_RADIUS = 0.04
INNER_RADIUS = 0.036
HEIGHT = 0.10
BOTTOM_THICKNESS = 0.005

WALL_RADIUS = (
    OUTER_RADIUS + INNER_RADIUS
) / 2

HALF_THICKNESS = (
    OUTER_RADIUS - INNER_RADIUS
) / 2

HALF_WIDTH = (
    OUTER_RADIUS * math.tan(math.pi / N)
)

HALF_HEIGHT = (
    HEIGHT - BOTTOM_THICKNESS
) / 2

WALL_Z = (
    HEIGHT + BOTTOM_THICKNESS
) / 2


# =====================================
# 2. 创建 MJCF 根节点
# =====================================

root = ET.Element(
    "mujoco",
    model="physical_mug"
)

ET.SubElement(
    root,
    "compiler",
    angle="degree"
)

ET.SubElement(
    root,
    "option",
    timestep="0.002",
    gravity="0 0 -9.81"
)

world = ET.SubElement(
    root,
    "worldbody"
)


# =====================================
# 3. 创建地面与桌面
# =====================================

ET.SubElement(
    world,
    "geom",
    name="floor",
    type="plane",
    size="3 3 0.1",
    group="0",
    rgba="0.8 0.8 0.8 1"
)

table = ET.SubElement(
    world,
    "body",
    name="table",
    pos="0 0 0.74"
)

ET.SubElement(
    table,
    "geom",
    name="tabletop",
    type="box",
    size="0.8 0.4 0.02",
    pos="0 0 -0.02",
    group="0",
    friction="0.6 0.005 0.0001",
    rgba="0.55 0.38 0.25 1"
)

for i, (x, y) in enumerate([
    (-0.72, -0.32),
    (-0.72,  0.32),
    ( 0.72, -0.32),
    ( 0.72,  0.32)
]):

    ET.SubElement(
        table,
        "geom",
        name=f"table_leg_{i}",
        type="box",
        size="0.025 0.025 0.35",
        pos=f"{x} {y} -0.39",
        group="0",
        rgba="0.3 0.3 0.3 1"
    )


# =====================================
# 4. 创建马克杯刚体
# =====================================

mug = ET.SubElement(
    world,
    "body",
    name="mug",
    pos="0 0 0.85"
)

ET.SubElement(
    mug,
    "freejoint",
    name="mug_joint"
)

ET.SubElement(
    mug,
    "inertial",
    pos="0.00853 0 0.0474",
    mass="0.30",
    diaginertia="0.00045 0.00060 0.00055"
)


# =====================================
# 5. 创建视觉体与碰撞体
# =====================================

def add_geometry(
    name,
    geom_type,
    size,
    pos,
    euler="0 0 0"
):

    common = {
        "type": geom_type,
        "size": size,
        "pos": pos,
        "euler": euler
    }

    # 视觉几何体
    ET.SubElement(
        mug,
        "geom",
        name=f"visual_{name}",
        group="1",
        contype="0",
        conaffinity="0",
        mass="0",
        rgba="0.85 0.85 0.82 1",
        **common
    )

    # 碰撞几何体
    ET.SubElement(
        mug,
        "geom",
        name=f"collision_{name}",
        group="2",
        contype="1",
        conaffinity="1",
        friction="0.6 0.005 0.0001",
        condim="4",
        rgba="1 0.3 0.2 0.4",
        **common
    )


# =====================================
# 6. 创建杯底
# =====================================

add_geometry(
    name="bottom",
    geom_type="cylinder",
    size="0.04 0.0025",
    pos="0 0 0.0025"
)


# =====================================
# 7. 创建环形杯壁
# =====================================

for i in range(N):

    theta = 2 * math.pi * i / N

    x = WALL_RADIUS * math.cos(theta)
    y = WALL_RADIUS * math.sin(theta)

    angle = math.degrees(theta)

    add_geometry(
        name=f"wall_{i:02d}",
        geom_type="box",
        size=(
            f"{HALF_THICKNESS:.8f} "
            f"{HALF_WIDTH:.8f} "
            f"{HALF_HEIGHT:.8f}"
        ),
        pos=f"{x:.8f} {y:.8f} {WALL_Z:.8f}",
        euler=f"0 0 {angle:.8f}"
    )


# =====================================
# 8. 创建杯柄
# =====================================

add_geometry(
    name="handle_top",
    geom_type="box",
    size="0.0175 0.004 0.004",
    pos="0.0575 0 0.076"
)

add_geometry(
    name="handle_outer",
    geom_type="box",
    size="0.004 0.004 0.022",
    pos="0.071 0 0.05"
)

add_geometry(
    name="handle_bottom",
    geom_type="box",
    size="0.0175 0.004 0.004",
    pos="0.0575 0 0.024"
)


# =====================================
# 9. 定义语义关键点
# =====================================

keypoints = [
    ("top_center",        0,     0,     0.10),
    ("top_x_positive",    0.04,  0,     0.10),
    ("top_y_positive",    0,     0.04,  0.10),
    ("top_x_negative",   -0.04,  0,     0.10),
    ("top_y_negative",    0,    -0.04,  0.10),

    ("bottom_center",     0,     0,     0),
    ("bottom_x_positive", 0.04,  0,     0),
    ("bottom_y_positive", 0,     0.04,  0),
    ("bottom_x_negative",-0.04,  0,     0),
    ("bottom_y_negative", 0,    -0.04,  0),

    ("handle_top",        0.0575, 0, 0.076),
    ("handle_center",     0.071,  0, 0.05),
    ("handle_bottom",     0.0575, 0, 0.024)
]

for i, (name, x, y, z) in enumerate(
    keypoints,
    start=1
):

    if i <= 5:
        color = "1 0.2 0.2 1"
    elif i <= 10:
        color = "0.2 0.8 0.3 1"
    else:
        color = "0.2 0.5 1 1"

    ET.SubElement(
        mug,
        "site",
        name=f"kp_{i:02d}_{name}",
        type="sphere",
        size="0.0025",
        pos=f"{x} {y} {z}",
        group="1",
        rgba=color
    )


# =====================================
# 10. 创建测试小球
# =====================================

ball = ET.SubElement(
    world,
    "body",
    name="test_ball",
    pos="0 0 1.15"
)

ET.SubElement(
    ball,
    "freejoint",
    name="ball_joint"
)

ET.SubElement(
    ball,
    "geom",
    name="ball_geom",
    type="sphere",
    size="0.015",
    mass="0.02",
    group="0",
    rgba="0.9 0.3 0.2 1"
)


# =====================================
# 11. 保存 MJCF 文件
# =====================================

tree = ET.ElementTree(root)

ET.indent(tree, space="    ")

output_path = ROOT / "scene.xml"

tree.write(
    output_path,
    encoding="utf-8",
    xml_declaration=True
)

print(f"Scene generated: {output_path}")
```

运行：

```bash
python generate_scene.py
```

程序将自动生成完整的 scene.xml。

这里使用的 xml.etree.ElementTree 是 Python 标准库中的 XML 处理工具，不需要额外安装。

ET.indent 需要 Python 3.9 或更高版本。

## 16. 编写仿真程序 main.py

```python
import time
from pathlib import Path

import mujoco
import mujoco.viewer


ROOT = Path(__file__).resolve().parent

# CORE-002：加载模型
model = mujoco.MjModel.from_xml_path(
    str(ROOT / "scene.xml")
)

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-007：启动被动 Viewer
with mujoco.viewer.launch_passive(
    model, data
) as viewer:

    with viewer.lock():

        # 显示环境
        viewer.opt.geomgroup[0] = 1

        # 显示视觉体
        viewer.opt.geomgroup[1] = 1

        # 隐藏碰撞体
        viewer.opt.geomgroup[2] = 0

        # 显示关键点
        viewer.opt.sitegroup[1] = 1

        # 调整观察视角
        viewer.cam.lookat[:] = [0, 0, 0.8]
        viewer.cam.distance = 1.2
        viewer.cam.azimuth = 135
        viewer.cam.elevation = -25

    # CORE-008：判断窗口运行状态
    while viewer.is_running():

        step_start = time.perf_counter()

        # CORE-005：推进物理仿真
        mujoco.mj_step(model, data)

        # CORE-009：同步可视化
        viewer.sync()

        # CORE-010：控制仿真速度
        remaining = (
            model.opt.timestep
            - (time.perf_counter() - step_start)
        )

        if remaining > 0:
            time.sleep(remaining)
```

Windows 和 Linux：

```bash
python main.py
```

macOS：

```bash
mjpython main.py
```

预期可以观察到：

- 马克杯在重力作用下落到桌面。
- 红色小球从杯子上方落下。
- 小球能够进入杯子内部。
- 杯口、杯底与杯柄关键点跟随杯子运动。

具体接触和稳定状态需要通过实际仿真进行验证。

## 17. 验证模型的基本属性

创建 inspect_object.py：

```python
from pathlib import Path

import mujoco
import numpy as np


ROOT = Path(__file__).resolve().parent

model = mujoco.MjModel.from_xml_path(
    str(ROOT / "scene.xml")
)

data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

mug_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_BODY,
    "mug"
)

print("===== Model Information =====")

print("Number of bodies:", model.nbody)
print("Number of geoms:", model.ngeom)
print("Number of joints:", model.njnt)
print("Number of sites:", model.nsite)
print("nq:", model.nq)
print("nv:", model.nv)

print("\n===== Mug Physics =====")

print("Mass:", model.body_mass[mug_id])
print("Local COM:", model.body_ipos[mug_id])
print("Principal inertia:", model.body_inertia[mug_id])

geom_ids = np.flatnonzero(
    model.geom_bodyid == mug_id
)

visual_ids = [
    i for i in geom_ids
    if model.geom_group[i] == 1
]

collision_ids = [
    i for i in geom_ids
    if model.geom_group[i] == 2
]

print("\n===== Mug Geometry =====")

print("Visual geoms:", len(visual_ids))
print("Collision geoms:", len(collision_ids))

assert np.isclose(
    model.body_mass[mug_id],
    0.30
)

assert len(visual_ids) == 20
assert len(collision_ids) == 20

assert all(
    model.geom_contype[i] == 0
    and model.geom_conaffinity[i] == 0
    for i in visual_ids
)

assert model.nsite == 13

print("\nAll basic checks passed.")
```

根据当前模型结构，预期结果为：

```text
Number of bodies: 4
Number of geoms: 47
Number of joints: 2
Number of sites: 13
nq: 14
nv: 12

Mass: 0.3
Local COM: [0.00853 0. 0.0474]

Visual geoms: 20
Collision geoms: 20

All basic checks passed.
```

其中：

- 4 个 body 包括 world、table、mug 和 test_ball。
- 马克杯包含 20 个视觉 geom 和 20 个碰撞 geom。
- 环境包含 6 个 geom。
- 测试小球包含 1 个 geom。
- 马克杯和测试小球各自具有一个自由关节。

因此：

$$
n_q=7+7=14
$$

$$
n_v=6+6=12
$$

## 18. 获取物体的三维关键点

在 MJCF-019 中，我们已经学习过 site 的基本使用方法。

对于马克杯的第 i 个局部关键点：

$$
{}^B\mathbf{p}_i
$$

设马克杯在世界坐标系中的位姿为：

$$
{}^W\mathbf{T}_B(t)
=
\begin{bmatrix}
\mathbf{R}(t)&\mathbf{t}(t)\\
0&1
\end{bmatrix}
$$

则该关键点在世界坐标系中的位置为：

$$
{}^W\mathbf{p}_i(t)
=
\mathbf{R}(t){}^B\mathbf{p}_i
+
\mathbf{t}(t)
$$

MuJoCo 已经自动完成了这一坐标变换。

我们可以直接通过：

```python
data.site_xpos
```

获取所有 site 的世界坐标。

例如：

```python
top_center = data.site(
    "kp_01_top_center"
).xpos.copy()

bottom_center = data.site(
    "kp_06_bottom_center"
).xpos.copy()

print("Top center:", top_center)
print("Bottom center:", bottom_center)
```

这里获得的是仿真中的三维真实值（Ground Truth），而不是通过图像检测或者三角化估计得到的关键点。

## 19. 记录三维关键点轨迹

创建 record_keypoints.py：

```python
from pathlib import Path

import mujoco
import numpy as np


ROOT = Path(__file__).resolve().parent

model = mujoco.MjModel.from_xml_path(
    str(ROOT / "scene.xml")
)

data = mujoco.MjData(model)

mug_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_BODY,
    "mug"
)

# 获取属于马克杯的所有关键点
site_ids = [
    i for i in range(model.nsite)
    if model.site_bodyid[i] == mug_id
]

site_names = [
    mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_SITE,
        i
    )
    for i in site_ids
]

local_keypoints = model.site_pos[
    site_ids
].copy()

trajectory = []
timestamps = []
body_positions = []
body_rotations = []

duration = 3.0

num_steps = int(
    round(duration / model.opt.timestep)
)

for step in range(num_steps + 1):

    # 更新当前状态对应的空间坐标
    mujoco.mj_forward(model, data)

    trajectory.append(
        data.site_xpos[site_ids].copy()
    )

    timestamps.append(data.time)

    body_positions.append(
        data.xpos[mug_id].copy()
    )

    body_rotations.append(
        data.xmat[mug_id].reshape(3, 3).copy()
    )

    if step < num_steps:
        mujoco.mj_step(model, data)

trajectory = np.asarray(trajectory)
timestamps = np.asarray(timestamps)

body_positions = np.asarray(body_positions)
body_rotations = np.asarray(body_rotations)

np.savez(
    ROOT / "mug_trajectory.npz",
    keypoints=trajectory,
    local_keypoints=local_keypoints,
    timestamps=timestamps,
    names=np.asarray(site_names),
    body_positions=body_positions,
    body_rotations=body_rotations
)

print("Trajectory shape:", trajectory.shape)
print("Trajectory saved.")
```

运行：

```bash
python record_keypoints.py
```

由于仿真时间步长为 0.002 秒，记录时间为 3 秒，因此预期输出：

```text
Trajectory shape: (1501, 13, 3)
Trajectory saved.
```

对应的数据结构为：

$$
\mathcal{P}
\in
\mathbb{R}^{T\times K\times3}
$$

其中：

- T=1501：记录的时间帧数。
- K=13：物体关键点数量。
- 3：每个关键点的三维坐标。

## 20. 验证关键点的刚体一致性

对于刚体上的两个固定关键点，它们之间的欧氏距离应该保持不变。

例如，杯口中心与杯底中心之间的距离为：

$$
d=
\left\|
\mathbf{p}_{top}
-
\mathbf{p}_{bottom}
\right\|_2
$$

理论上：

$$
d=0.10\ \mathrm{m}
$$

无论杯子发生平移还是旋转，这个距离都应该保持不变。

在 record_keypoints.py 末尾添加：

```python
top_index = site_names.index(
    "kp_01_top_center"
)

bottom_index = site_names.index(
    "kp_06_bottom_center"
)

distances = np.linalg.norm(
    trajectory[:, top_index]
    - trajectory[:, bottom_index],
    axis=-1
)

errors = np.abs(distances - 0.10)

print("Mean distance:", distances.mean())
print("Maximum error:", errors.max())

assert np.allclose(
    distances,
    0.10,
    atol=1e-8,
    rtol=0
)
```

还可以进一步验证所有关键点之间的距离矩阵：

```python
pairwise_distances = np.linalg.norm(
    trajectory[:, :, None, :]
    - trajectory[:, None, :, :],
    axis=-1
)

reference = pairwise_distances[0]

max_error = np.max(
    np.abs(
        pairwise_distances - reference
    )
)

print("Rigid consistency error:", max_error)
```

如果关键点均正确绑定在同一个刚体上，那么不同时间帧之间的距离矩阵应该保持一致，误差仅来自数值计算。

这种验证方式对于后续构建三维关键点数据集非常重要。

## 21. 从物体建模到 Point-Based World Model

通过本节的建模，我们已经能够将一个马克杯表示为固定数量的三维关键点。

定义物体在时刻 t 的状态：

$$
\mathbf{P}_t
=
\{
\mathbf{p}_{t,1},
\mathbf{p}_{t,2},
\ldots,
\mathbf{p}_{t,K}
\}
$$

对于刚体运动，可以进一步定义 Point Flow：

$$
\Delta\mathbf{P}_t
=
\mathbf{P}_{t+1}-\mathbf{P}_t
$$

其中每个关键点的运动为：

$$
\Delta\mathbf{p}_{t,i}
=
\mathbf{p}_{t+1,i}
-
\mathbf{p}_{t,i}
$$

因此，MuJoCo 不仅能够提供传统的刚体位姿和机器人关节状态，还能够提供结构化的物体三维运动表示。

例如：

```mermaid
flowchart LR
    A[物体初始关键点] --> B[物理交互]
    C[机器人动作] --> B
    B --> D[物体未来关键点]
    A --> E[Point Flow]
    D --> E
```

对于后续机器人学习任务，可以进一步研究：

$$
\mathbf{P}_{t+1}
=
f_\theta(\mathbf{P}_t,\mathbf{a}_t)
$$

其中：

- $\mathbf{P}_t$：当前物体关键点状态。
- $\mathbf{a}_t$：机器人动作。
- $\mathbf{P}_{t+1}$：未来物体关键点状态。

不过，仅使用物体关键点位置通常不足以完整描述动力学状态。

如果需要预测接触后的运动，还可能需要引入速度、机器人状态、接触信息以及物理属性。

本节完成的是这种结构化状态表示的仿真基础。

## 22. 物体资产验证流程

在将一个物体资产用于机器人学习之前，建议进行以下几类验证。

### 22.1 几何验证

- 杯子的尺寸是否正确？
- 杯口是否保持开放？
- 杯柄内部是否存在可用空间？
- 视觉体与碰撞体是否对齐？
- 是否存在不合理的碰撞缝隙？

### 22.2 物理验证

- 总质量是否正确？
- 质心位置是否合理？
- 惯性参数是否有效？
- 杯子是否能够稳定放置？
- 杯子受到外力时是否表现出合理的运动？

### 22.3 接触验证

- 小球是否能够进入杯子？
- 杯壁是否能够阻挡内部物体？
- 杯底是否能够支撑内部物体？
- 杯柄是否保留可操作的空洞？

### 22.4 语义验证

- 关键点数量是否正确？
- 关键点顺序是否固定？
- 关键点是否与物体局部坐标系一致？
- 关键点之间的距离是否保持不变？
- 物体旋转时，关键点是否正确跟随？

这些验证不应该仅依赖视觉观察，还应该尽可能通过数值计算和自动化测试完成。

## 23. 动手实验

### 实验一：改变杯壁分辨率

分别设置：

```python
N = 8
```

```python
N = 16
```

```python
N = 32
```

重新生成 scene.xml。

观察：

- 杯身外观的变化。
- 碰撞结构的变化。
- 几何体数量的变化。
- 仿真计算开销的变化。

思考是否有必要无限增加杯壁组件数量。

### 实验二：将杯子替换为实心圆柱体

使用一个实心圆柱体代替杯底和杯壁。

观察测试小球是否仍然能够进入杯子。

理解视觉轮廓与真实可操作空间之间的区别。

### 实验三：改变摩擦属性

分别使用：

```xml
friction="0.1 0.005 0.0001"
```

以及：

```xml
friction="1.0 0.005 0.0001"
```

在相同的初始水平速度或者外力条件下，比较杯子在桌面上的滑动距离。

### 实验四：改变杯子质量

将质量分别修改为：

```text
0.1 kg
0.3 kg
0.6 kg
```

如果假设物体几何结构和质量分布比例保持不变，则应该同时按照质量比例调整惯性参数。

比较相同外力作用下的运动响应。

### 实验五：改变杯子的初始朝向

在 mug body 中添加：

```xml
euler="0 30 0"
```

观察杯子的倾倒过程，并重新记录三维关键点轨迹。

验证关键点之间的距离是否保持不变。

### 实验六：构建自己的物体资产

选择一个真实物体，例如：

- 矿泉水瓶。
- 碗。
- 易拉罐。
- 积木。
- 其他具有特殊操作结构的物体。

按照本节的流程完成尺寸测量、坐标系定义、几何建模、物理属性定义和关键点标记。

## 24. 可复用的物体资产建模模板

通过本节实践，可以将机器人操作物体抽象为以下 MJCF 结构：

```xml
<body name="object" pos="0 0 1">

    <!-- 运动自由度 -->
    <freejoint/>

    <!-- 质量、质心与惯性 -->
    <inertial pos="0 0 0"
              mass="0.5"
              diaginertia="0.001 0.001 0.001"/>

    <!-- 视觉几何 -->
    <geom name="visual"
          type="box"
          size="0.05 0.05 0.05"
          group="1"
          contype="0"
          conaffinity="0"
          mass="0"
          rgba="0.8 0.8 0.8 1"/>

    <!-- 碰撞几何 -->
    <geom name="collision"
          type="box"
          size="0.05 0.05 0.05"
          group="2"
          contype="1"
          conaffinity="1"
          friction="0.6 0.005 0.0001"
          condim="4"/>

    <!-- 语义关键点 -->
    <site name="object_center"
          type="sphere"
          size="0.003"
          pos="0 0 0"/>

</body>
```

对于不同物体，只需要替换：

- 几何结构。
- 质量与惯性。
- 摩擦属性。
- 关键点定义。

就可以建立不同的机器人操作资产。

该模板是一个 body 片段，需要放置在完整 MJCF 文件的 worldbody 中。

## 25. 本节总结

通过本节实践，我们完成了一个包含以下信息的机器人操作物体：

| 信息模块 | 建模方式 |
|---|---|
| 物体坐标系 | body |
| 自由运动 | freejoint |
| 视觉外观 | Visual Geoms |
| 碰撞结构 | Collision Geoms |
| 质量 | inertial mass |
| 质心 | inertial pos |
| 转动惯量 | diaginertia |
| 摩擦属性 | friction |
| 接触维度 | condim |
| 碰撞过滤 | contype、conaffinity |
| 可视化分组 | group |
| 语义关键点 | site |
| 三维关键点轨迹 | data.site_xpos |

一个完整的机器人操作资产，不再只是一个三维模型，而是视觉信息、几何信息、物理信息和语义信息的组合。

可以将其概念性地表示为：

$$
\mathcal{O}
=
(
\mathcal{F},
\mathcal{G}_v,
\mathcal{G}_c,
\mathcal{I},
\mathcal{M},
\mathcal{K}
)
$$

其中：

- $\mathcal{F}$：物体局部坐标系。
- $\mathcal{G}_v$：视觉几何。
- $\mathcal{G}_c$：碰撞几何。
- $\mathcal{I}$：惯性属性。
- $\mathcal{M}$：接触与摩擦属性。
- $\mathcal{K}$：语义关键点集合。

这也是后续构建机器人仿真资产库的基本组织方式。

## 26. 掌握标准

- [ ] 能够根据真实物体尺寸建立仿真模型。
- [ ] 能够独立定义物体局部坐标系。
- [ ] 能够构建复合几何体。
- [ ] 能够保留物体内部的可操作空间。
- [ ] 能够通过 Python 自动生成 MJCF。
- [ ] 能够分离视觉体与碰撞体。
- [ ] 能够设置物体质量、质心与惯性。
- [ ] 能够定义物体摩擦属性。
- [ ] 能够建立具有固定顺序的语义关键点。
- [ ] 能够读取物体三维关键点轨迹。
- [ ] 能够验证关键点的刚体一致性。
- [ ] 能够独立构建新的机器人操作物体资产。

## 27. 参考资料

- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo XML Reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)

## 28. 后续知识

到目前为止，我们已经完成了基本几何建模、刚体与关节建模以及物理属性建模。

但是，目前构建的马克杯仍然是通过基本几何体进行近似的。

如果希望将真实物体的三维重建模型直接导入 MuJoCo，就需要进一步学习：

- 如何管理外部资产。
- 如何导入 OBJ、STL 等三维模型。
- 如何调整 Mesh 的尺度。
- 如何定义纹理与材质。
- 如何设置光照与相机。

下一节：MJCF-026：定义外部资产（Asset）。