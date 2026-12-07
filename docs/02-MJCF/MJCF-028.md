# MJCF-028：调整三维模型尺度（Mesh Scale）

<!--
知识资产登记
- 知识编号：MJCF-028
- 知识名称：调整三维模型尺度
- 英文名称：Mesh Scale
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-006、MJCF-019、MJCF-020、MJCF-021、MJCF-022、MJCF-026、MJCF-027
- 核心属性：scale
- 复用属性：mesh、file、pos、size、mass、density
- 核心概念：物理尺度、单位转换、等比例缩放、非等比例缩放、AABB、尺度校准
- 示例文件：scene.xml、main.py、assets/cube.obj、inspect_scale.py、calibrate_scale.py
- 预计学习时间：20～25 分钟
- 验证状态：待本地运行验证
-->

在上一节中，我们已经掌握了如何将外部三维网格模型导入 MuJoCo。

然而，在实际使用外部三维模型时，经常会遇到一个问题：模型的几何结构是正确的，但是物理尺寸不正确。

例如，一个通过三维重建获得的马克杯模型，其高度可能为 1.0 个坐标单位，但是我们并不知道这个坐标单位对应现实世界中的多少米。

又或者，一个使用毫米作为长度单位的 CAD 模型，在直接导入 MuJoCo 后，可能会比真实物体大 1000 倍。

为了让机器人能够在仿真环境中正确执行抓取、放置、插入等操作，我们不仅需要正确的几何结构，还需要正确的物理尺度。

本节将学习如何通过 scale 属性调整 Mesh 的尺寸，并建立从原始三维模型到真实物理尺度的校准方法。

## 1. 学习目标

- 理解三维模型的坐标单位与物理尺度之间的关系。
- 掌握 mesh 的 scale 属性。
- 理解等比例缩放与非等比例缩放。
- 能够通过 AABB 测量三维模型的尺寸。
- 能够根据真实物体尺寸计算缩放系数。
- 理解尺度变化对质量、惯性和碰撞结构的影响。
- 能够对三维重建模型进行真实尺度校准。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-006 | 定义几何物体的尺寸 | 理解几何尺度 |
| MJCF-019 | 定义参考位置与标记点 | 同步调整语义关键点 |
| MJCF-020 | 定义物体的质量 | 理解缩放后的质量 |
| MJCF-021 | 定义物体的密度 | 理解体积与质量关系 |
| MJCF-022 | 定义刚体的惯性 | 理解缩放后的惯性 |
| MJCF-026 | 定义外部资产 | 声明 Mesh 资产 |
| MJCF-027 | 导入三维网格模型 | 加载和读取 Mesh |

## 3. 为什么需要调整 Mesh 的尺度

### 3.1 坐标值不等于物理尺寸

假设一个 OBJ 文件包含以下两个顶点：

```obj
v 0 0 0
v 0 0 100
```

这两个顶点之间的距离为 100 个坐标单位。

但是，仅根据 OBJ 文件中的坐标值，我们无法确定这个距离究竟表示：

- 100 m。
- 100 cm。
- 100 mm。
- 三维重建算法定义的 100 个无量纲单位。

OBJ 文件本身没有统一的物理长度单位约定。

MuJoCo 通常采用国际单位制进行机器人仿真，即：

| 物理量 | 单位 |
|---|---|
| 长度 | m |
| 质量 | kg |
| 时间 | s |
| 力 | N |
| 力矩 | N·m |

因此，在导入外部模型之前，需要确保其坐标尺度与仿真环境的单位体系一致。

### 3.2 常见的尺度问题

| 模型来源 | 可能存在的尺度问题 |
|---|---|
| CAD 软件 | 使用毫米作为长度单位 |
| Blender | 对象缩放尚未应用或导出单位不一致 |
| 网络三维资产 | 缺少明确的物理尺寸 |
| 单目三维重建 | 缺少绝对物理尺度 |
| RGB-D 三维重建 | 深度单位或坐标转换错误 |
| 机器人 URDF | Mesh 文件单位与引用尺度不一致 |

因此，三维模型导入和三维模型尺度校准是两个不同的知识点。

## 4. scale 属性的基本语法

MuJoCo 提供了 mesh 的 scale 属性，用于对网格顶点进行缩放。

```xml
<asset>

    <mesh name="object_mesh"
          file="assets/object.obj"
          scale="1 1 1"/>

</asset>
```

scale 包含三个数值：

```xml
scale="sx sy sz"
```

分别表示 Mesh 坐标系中三个坐标轴方向上的缩放系数。

| 参数 | 含义 |
|---|---|
| sx | X 轴方向的缩放系数 |
| sy | Y 轴方向的缩放系数 |
| sz | Z 轴方向的缩放系数 |

默认值为：

```xml
scale="1 1 1"
```

表示保持原始网格尺度。

例如：

```xml
scale="2 2 2"
```

表示将模型三个方向上的尺寸扩大为原来的 2 倍。

而：

```xml
scale="0.5 0.5 0.5"
```

表示将模型三个方向上的尺寸缩小为原来的一半。

需要注意，scale 是无量纲的乘法系数，而不是模型缩放后的目标尺寸。

## 5. Mesh 缩放的数学原理

假设原始 Mesh 中的一个顶点为：

$$
\mathbf{v}_i=
\begin{bmatrix}
x_i\\
y_i\\
z_i
\end{bmatrix}
$$

定义缩放矩阵：

$$
\mathbf{S}=
\begin{bmatrix}
s_x&0&0\\
0&s_y&0\\
0&0&s_z
\end{bmatrix}
$$

则缩放后的顶点为：

$$
\mathbf{v}'_i=\mathbf{S}\mathbf{v}_i
$$

即：

$$
\mathbf{v}'_i=
\begin{bmatrix}
s_xx_i\\
s_yy_i\\
s_zz_i
\end{bmatrix}
$$

例如，原始顶点坐标为：

$$
\mathbf{v}_i=(0.1,0.2,0.3)
$$

设置：

```xml
scale="2 1 0.5"
```

则缩放后的顶点坐标为：

$$
\mathbf{v}'_i=(0.2,0.2,0.15)
$$

Mesh 的缩放可以理解为对所有顶点执行相同的坐标变换。

这里暂时不考虑 refpos、refquat 以及 MuJoCo 编译过程中的内部坐标补偿。

## 6. 等比例缩放与非等比例缩放

### 6.1 等比例缩放（Uniform Scaling）

当三个方向上的缩放系数相同时：

$$
s_x=s_y=s_z=s
$$

称为等比例缩放。

例如：

```xml
scale="0.5 0.5 0.5"
```

等比例缩放具有以下特点：

- 改变物体的整体尺寸。
- 保持物体原有的长宽高比例。
- 保持物体内部的角度关系。
- 保持物体的几何相似性。

对于三维重建模型的真实尺度恢复，通常优先采用等比例缩放。

### 6.2 非等比例缩放（Non-uniform Scaling）

当三个方向上的缩放系数不完全相同时，称为非等比例缩放。

例如：

```xml
scale="2 1 0.5"
```

假设原始模型为边长 0.2 m 的立方体，则缩放后的尺寸为：

| 方向 | 原始尺寸 | 缩放系数 | 最终尺寸 |
|---|---:|---:|---:|
| X | 0.2 m | 2 | 0.4 m |
| Y | 0.2 m | 1 | 0.2 m |
| Z | 0.2 m | 0.5 | 0.1 m |

原来的立方体将变成长方体。

非等比例缩放不仅改变物体尺寸，还可能改变：

- 物体形状。
- 表面角度。
- 曲率。
- 抓取位置。
- 接触几何结构。

例如，对球体执行非等比例缩放后，球体会变成椭球体。

### 6.3 两种缩放方式的使用场景

| 使用场景 | 推荐方式 |
|---|---|
| 毫米转换为米 | 等比例缩放 |
| 单目重建尺度恢复 | 等比例缩放 |
| 创建不同尺寸的同类物体 | 等比例缩放 |
| 生成不同长宽比的积木 | 非等比例缩放 |
| 修正已知的轴向几何畸变 | 非等比例缩放 |
| 物体形状随机化 | 根据任务选择 |

本节主要讨论正数缩放系数。负数缩放涉及镜像和网格朝向变化，不作为基础尺度校准方法。

## 7. 完整实验：比较不同尺度的 Mesh

本节继续使用 MJCF-026 中创建的 cube.obj。

原始模型是一个边长为 0.2 m 的立方体。

### 7.1 工程目录

```text
mjcf_028/
├── assets/
│   └── cube.obj
├── scene.xml
├── main.py
├── inspect_scale.py
└── calibrate_scale.py
```

### 7.2 创建 cube.obj

可以直接复用 MJCF-026 中的文件。

```obj
# Cube with side length 0.2

v -0.1 -0.1 -0.1
v  0.1 -0.1 -0.1
v  0.1  0.1 -0.1
v -0.1  0.1 -0.1

v -0.1 -0.1  0.1
v  0.1 -0.1  0.1
v  0.1  0.1  0.1
v -0.1  0.1  0.1

f 1 3 2
f 1 4 3

f 5 6 7
f 5 7 8

f 1 2 6
f 1 6 5

f 2 3 7
f 2 7 6

f 3 4 8
f 3 8 7

f 4 1 5
f 4 5 8
```

### 7.3 创建 scene.xml

```xml
<mujoco model="mesh_scale_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <asset>

        <!-- 原始尺度 -->
        <mesh name="cube_original"
              file="assets/cube.obj"
              scale="1 1 1"/>

        <!-- 缩小为原来的一半 -->
        <mesh name="cube_small"
              file="assets/cube.obj"
              scale="0.5 0.5 0.5"/>

        <!-- 放大为原来的两倍 -->
        <mesh name="cube_large"
              file="assets/cube.obj"
              scale="2 2 2"/>

        <!-- 非等比例缩放 -->
        <mesh name="cube_stretched"
              file="assets/cube.obj"
              scale="2 1 0.5"/>

    </asset>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <geom name="small_object"
              type="mesh"
              mesh="cube_small"
              pos="-0.6 0 0.05"
              rgba="0.2 0.8 0.3 1"/>

        <geom name="original_object"
              type="mesh"
              mesh="cube_original"
              pos="-0.25 0 0.1"
              rgba="0.2 0.5 0.9 1"/>

        <geom name="large_object"
              type="mesh"
              mesh="cube_large"
              pos="0.2 0 0.2"
              rgba="0.9 0.3 0.2 1"/>

        <geom name="stretched_object"
              type="mesh"
              mesh="cube_stretched"
              pos="0.75 0 0.05"
              rgba="0.9 0.7 0.2 1"/>

    </worldbody>

</mujoco>
```

在这个场景中，我们使用同一个 OBJ 文件声明了四个具有不同尺度的 Mesh 资产。

| 物体 | scale | 最终尺寸 |
|---|---|---|
| small_object | 0.5 0.5 0.5 | 0.1 × 0.1 × 0.1 m |
| original_object | 1 1 1 | 0.2 × 0.2 × 0.2 m |
| large_object | 2 2 2 | 0.4 × 0.4 × 0.4 m |
| stretched_object | 2 1 0.5 | 0.4 × 0.2 × 0.1 m |

由于原始立方体的坐标系原点位于几何中心，因此需要根据缩放后的高度调整每个 geom 的 Z 坐标，使其底部与地面接触。

### 7.4 创建 main.py

```python
import mujoco
import mujoco.viewer

# CORE-002：加载模型
model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-004：启动 Viewer
mujoco.viewer.launch(model, data)
```

运行：

```bash
python main.py
```

预期可以观察到四个具有不同尺寸和形状的物体。

其中，前三个物体保持立方体形状，第四个物体变成长方体。

## 8. scale 与 size 的区别

在 MJCF-006 中，我们已经学习了 size 属性。

对于基本几何体，可以直接通过 size 定义物体尺寸。

例如：

```xml
<geom type="box"
      size="0.1 0.1 0.1"/>
```

表示一个边长为 0.2 m 的立方体。

但是对于 Mesh 类型的 geom，其几何尺寸由 Mesh 顶点及资产的 scale 决定，而不是通过 geom 的 size 进行缩放。

正确的方式是：

```xml
<asset>

    <mesh name="cube_mesh"
          file="assets/cube.obj"
          scale="2 2 2"/>

</asset>

<worldbody>

    <geom type="mesh"
          mesh="cube_mesh"/>

</worldbody>
```

| 对比项目 | size | scale |
|---|---|---|
| 所属元素 | geom | mesh |
| 主要作用对象 | 基本几何体 | 三维网格资产 |
| 参数含义 | 半尺寸、半径等 | 缩放系数 |
| 是否依赖原始网格 | 否 | 是 |
| 是否改变共享资产 | 否 | 是 |

因此：

- 对于 Box、Sphere、Cylinder 等基本几何体，使用 size。
- 对于外部 Mesh 模型，使用 scale。

## 9. 理解 AABB

如果我们获得了一个未知尺寸的三维模型，首先需要测量其几何范围。

一种简单的方法是计算 AABB。

### 9.1 什么是 AABB

AABB 的全称为 Axis-Aligned Bounding Box，即轴对齐包围盒。

假设 Mesh 包含 N 个顶点。

分别计算所有顶点在三个方向上的最小值：

$$
\mathbf{v}_{\min}=
(x_{\min},y_{\min},z_{\min})
$$

以及最大值：

$$
\mathbf{v}_{\max}=
(x_{\max},y_{\max},z_{\max})
$$

则 AABB 的尺寸为：

$$
\mathbf{d}
=
\mathbf{v}_{\max}
-
\mathbf{v}_{\min}
$$

即：

$$
\begin{aligned}
L_x&=x_{\max}-x_{\min}\\
L_y&=y_{\max}-y_{\min}\\
L_z&=z_{\max}-z_{\min}
\end{aligned}
$$

AABB 的中心为：

$$
\mathbf{c}
=
\frac{\mathbf{v}_{\min}+\mathbf{v}_{\max}}{2}
$$

需要注意，AABB 中心是几何包围盒的中心，并不一定等于物体质心。

### 9.2 使用 NumPy 计算 AABB

假设 vertices 是一个形状为 N×3 的数组：

```python
import numpy as np

vertices = np.array([
    [-0.1, -0.1, -0.1],
    [ 0.1,  0.1,  0.1]
])

vmin = vertices.min(axis=0)
vmax = vertices.max(axis=0)

dimensions = vmax - vmin
center = (vmin + vmax) / 2

print("Minimum:", vmin)
print("Maximum:", vmax)
print("Dimensions:", dimensions)
print("Center:", center)
```

输出：

```text
Minimum: [-0.1 -0.1 -0.1]
Maximum: [0.1 0.1 0.1]
Dimensions: [0.2 0.2 0.2]
Center: [0. 0. 0.]
```

通过这种方式，可以从 Mesh 的顶点数据直接计算其坐标范围。

### 9.3 AABB 与坐标系的关系

AABB 的尺寸依赖于计算时使用的坐标系。

例如，一个长方体绕 Z 轴旋转 45° 后，其实际长度和宽度没有改变，但是世界坐标系下的 AABB 尺寸可能发生变化。

因此，在进行真实尺度校准时，应优先在已经对齐物体语义方向的局部坐标系中测量尺寸。

例如：

- X 轴对应物体长度。
- Y 轴对应物体宽度。
- Z 轴对应物体高度。

如果原始模型的坐标轴尚未对齐，就不能直接将 Z 方向的 AABB 尺寸解释为物体的真实高度。

## 10. 检查 MuJoCo 中缩放后的模型尺寸

在上一节中，我们已经学习了如何读取编译后的 Mesh 顶点。

这里进一步计算每个 Mesh 实例在世界坐标系中的 AABB。

创建 inspect_scale.py：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

geom_names = [
    "small_object",
    "original_object",
    "large_object",
    "stretched_object"
]

for geom_name in geom_names:

    geom_id = mujoco.mj_name2id(
        model,
        mujoco.mjtObj.mjOBJ_GEOM,
        geom_name
    )

    mesh_id = model.geom_dataid[geom_id]

    start = model.mesh_vertadr[mesh_id]
    count = model.mesh_vertnum[mesh_id]

    # 编译后的 Mesh 顶点
    vertices = model.mesh_vert[
        start:start + count
    ]

    # Geom 的世界位姿
    position = data.geom_xpos[geom_id]

    rotation = data.geom_xmat[
        geom_id
    ].reshape(3, 3)

    # 转换到世界坐标系
    vertices_world = (
        vertices @ rotation.T
        + position
    )

    # 计算世界坐标系下的 AABB
    vmin = vertices_world.min(axis=0)
    vmax = vertices_world.max(axis=0)

    dimensions = vmax - vmin

    print(geom_name)
    print(
        "Dimensions:",
        np.round(dimensions, 6)
    )
    print()
```

运行：

```bash
python inspect_scale.py
```

预期输出：

```text
small_object
Dimensions: [0.1 0.1 0.1]

original_object
Dimensions: [0.2 0.2 0.2]

large_object
Dimensions: [0.4 0.4 0.4]

stretched_object
Dimensions: [0.4 0.2 0.1]
```

这里没有直接使用编译后的 Mesh 顶点计算最终尺寸，是因为 MuJoCo 可能对 Mesh 执行内部中心化和主轴对齐。

通过编译后的顶点和对应 geom 的世界位姿，可以恢复实际放置在场景中的几何结构。

由于本实验中的物体没有额外旋转，因此世界坐标系下的 AABB 尺寸与预期的物体长宽高一致。

## 11. 长度单位转换

### 11.1 毫米转换为米

假设一个 CAD 模型使用毫米作为长度单位。

一个真实长度为 200 mm 的物体，在 Mesh 中可能具有 200 个坐标单位的长度。

由于：

$$
1\ \mathrm{mm}=0.001\ \mathrm{m}
$$

因此可以设置：

```xml
<mesh name="cad_mesh"
      file="assets/object.stl"
      scale="0.001 0.001 0.001"/>
```

缩放后的长度为：

$$
200\times0.001=0.2\ \mathrm{m}
$$

### 11.2 厘米转换为米

由于：

$$
1\ \mathrm{cm}=0.01\ \mathrm{m}
$$

因此可以设置：

```xml
scale="0.01 0.01 0.01"
```

### 11.3 常见单位转换

| 原始坐标单位 | 目标单位 | 缩放系数 |
|---|---|---:|
| m | m | 1 |
| dm | m | 0.1 |
| cm | m | 0.01 |
| mm | m | 0.001 |
| μm | m | 0.000001 |
| inch | m | 0.0254 |

需要注意，文件格式并不能直接决定模型的坐标单位。

例如，不能因为一个模型是 STL 文件，就默认其单位一定是毫米。

应根据模型来源、导出设置或者真实物体尺寸进行判断。

## 12. 根据真实尺寸计算缩放系数

对于通过三维重建获得的模型，我们可能不知道其原始坐标单位。

但是，如果能够测量真实物体的一个物理尺寸，就可以估计模型的绝对尺度。

### 12.1 单一参考尺寸校准

假设一个马克杯的真实高度为：

$$
H_{\mathrm{real}}=0.1\ \mathrm{m}
$$

而原始 Mesh 的高度为：

$$
H_{\mathrm{mesh}}=1.25
$$

则等比例缩放系数为：

$$
s=
\frac{H_{\mathrm{real}}}
{H_{\mathrm{mesh}}}
$$

代入数值：

$$
s=\frac{0.1}{1.25}=0.08
$$

因此，在 MJCF 中设置：

```xml
<mesh name="mug_mesh"
      file="assets/mug.obj"
      scale="0.08 0.08 0.08"/>
```

缩放后的模型高度为：

$$
1.25\times0.08=0.1\ \mathrm{m}
$$

这种方法假设原始模型的几何比例是正确的，仅缺少绝对尺度。

### 12.2 多个参考尺寸校准

如果能够同时测量物体的多个真实尺寸，例如：

- 长度。
- 宽度。
- 高度。

可以利用多个尺寸共同估计缩放系数。

假设原始 Mesh 尺寸为：

$$
\mathbf{d}_{\mathrm{mesh}}
=
(1.02,0.98,1.25)
$$

真实物体尺寸为：

$$
\mathbf{d}_{\mathrm{real}}
=
(0.08,0.08,0.10)
$$

三个方向分别计算得到：

$$
s_x=\frac{0.08}{1.02}
\approx0.07843
$$

$$
s_y=\frac{0.08}{0.98}
\approx0.08163
$$

$$
s_z=\frac{0.10}{1.25}
=0.08
$$

三个缩放系数并不完全一致。

这可能是由以下因素造成的：

- 三维重建存在几何误差。
- 真实物体测量存在误差。
- 模型坐标轴没有正确对齐。
- 测量的几何范围不完全对应。

如果希望保持原始物体的几何比例，可以通过最小二乘方法估计统一的缩放系数。

定义优化目标：

$$
s^*
=
\arg\min_{s>0}
\left\|
s\mathbf{d}_{\mathrm{mesh}}
-
\mathbf{d}_{\mathrm{real}}
\right\|_2^2
$$

其解析解为：

$$
s^*
=
\frac{
\mathbf{d}_{\mathrm{mesh}}^\top
\mathbf{d}_{\mathrm{real}}
}{
\mathbf{d}_{\mathrm{mesh}}^\top
\mathbf{d}_{\mathrm{mesh}}
}
$$

对于上述数据，得到：

$$
s^*\approx0.079982
$$

因此可以近似设置：

```xml
scale="0.079982 0.079982 0.079982"
```

这种方法能够在保持原始形状的同时，尽量减小多个方向上的绝对尺寸误差。

如果不同方向的测量精度差异较大，还可以进一步使用加权最小二乘方法。

### 12.3 是否应该直接使用非等比例缩放

如果设置：

```xml
scale="0.07843 0.08163 0.08"
```

就能够使模型三个方向上的 AABB 尺寸分别接近目标值。

但是，这种方法可能改变原始物体的几何比例。

因此，对于真实物体的 Real2Sim 建模，建议：

1. 首先检查模型坐标轴是否正确对齐。
2. 优先使用等比例缩放恢复物理尺度。
3. 检查缩放后的尺寸残差。
4. 如果确认存在轴向几何畸变，再考虑非等比例缩放或重新进行三维重建。

不能仅仅为了让 AABB 尺寸完全匹配，就认为物体的真实几何结构已经得到准确恢复。

## 13. 编写一个自动尺度校准工具

创建 calibrate_scale.py。

这个程序能够：

- 读取 OBJ 文件中的顶点。
- 计算原始 Mesh 的 AABB。
- 根据真实物体尺寸估计缩放系数。
- 输出可以直接用于 MJCF 的 scale 属性。

```python
import numpy as np


def load_obj_vertices(file_path):

    vertices = []

    with open(file_path, "r") as file:

        for line in file:

            parts = line.split()

            if len(parts) >= 4 and parts[0] == "v":

                vertex = [
                    float(parts[1]),
                    float(parts[2]),
                    float(parts[3])
                ]

                vertices.append(vertex)

    if not vertices:
        raise ValueError(
            "No vertices found in OBJ file."
        )

    return np.array(vertices)


def get_dimensions(vertices):

    vmin = vertices.min(axis=0)
    vmax = vertices.max(axis=0)

    return vmax - vmin


def estimate_uniform_scale(
    mesh_dimensions,
    real_dimensions
):

    denominator = np.dot(
        mesh_dimensions,
        mesh_dimensions
    )

    if denominator <= 0:
        raise ValueError(
            "Invalid mesh dimensions."
        )

    return (
        np.dot(
            mesh_dimensions,
            real_dimensions
        )
        / denominator
    )


# 读取原始 Mesh
vertices = load_obj_vertices(
    "assets/cube.obj"
)

mesh_dimensions = get_dimensions(
    vertices
)

# 目标物理尺寸，单位为 m
real_dimensions = np.array([
    0.1,
    0.1,
    0.1
])

if np.any(mesh_dimensions <= 0):
    raise ValueError(
        "Mesh must have positive extent on all axes."
    )

if np.any(real_dimensions <= 0):
    raise ValueError(
        "Target dimensions must be positive."
    )

# 等比例缩放
uniform_scale = estimate_uniform_scale(
    mesh_dimensions,
    real_dimensions
)

# 非等比例缩放
axis_scale = (
    real_dimensions
    / mesh_dimensions
)

# 缩放后的尺寸
scaled_dimensions = (
    mesh_dimensions
    * uniform_scale
)

# 尺寸残差
error = (
    scaled_dimensions
    - real_dimensions
)

print("Original dimensions:")
print(mesh_dimensions)

print("\nTarget dimensions:")
print(real_dimensions)

print("\nUniform scale:")
print(uniform_scale)

print("\nAxis-wise scale:")
print(axis_scale)

print("\nScaled dimensions:")
print(scaled_dimensions)

print("\nDimension error:")
print(error)

print("\nMJCF attribute:")

print(
    f'scale="{uniform_scale:.8g} '
    f'{uniform_scale:.8g} '
    f'{uniform_scale:.8g}"'
)
```

运行：

```bash
python calibrate_scale.py
```

对于本节使用的立方体，预期输出：

```text
Original dimensions:
[0.2 0.2 0.2]

Target dimensions:
[0.1 0.1 0.1]

Uniform scale:
0.5

Axis-wise scale:
[0.5 0.5 0.5]

Scaled dimensions:
[0.1 0.1 0.1]

Dimension error:
[0. 0. 0.]

MJCF attribute:
scale="0.5 0.5 0.5"
```

该程序是一个可以独立复用的 Mesh 尺度校准工具。

后续可以将其集成到自动化 Real2Sim 资产构建流程中。

需要注意，该程序仅适用于已经完成坐标轴对齐的 OBJ 模型。它不会自动识别物体的语义朝向，也不会处理 GLB 中的场景节点变换。

## 14. 缩放对模型原点的影响

Mesh 的缩放是针对顶点坐标执行的。

在不考虑其他资产变换的情况下，它以原始坐标系原点为缩放中心。

例如，上一节的四棱锥模型具有以下高度范围：

$$
z_{\min}=0
$$

$$
z_{\max}=0.2
$$

设置：

```xml
scale="2 2 2"
```

缩放后的高度范围为：

$$
z'_{\min}=0
$$

$$
z'_{\max}=0.4
$$

由于四棱锥的原点位于底面中心，因此缩放后底面仍然位于 Z=0 的平面上。

但是，如果模型的原点位于几何中心，缩放后的底面位置也会发生变化。

例如，原始立方体的高度范围为：

$$
[-0.1,0.1]
$$

放大两倍后：

$$
[-0.2,0.2]
$$

如果仍然使用原来的场景位置：

```xml
pos="0 0 0.1"
```

则立方体底部会进入地面。

因此，应该调整为：

```xml
pos="0 0 0.2"
```

这说明，在调整模型尺度之后，还需要检查其场景放置位置。

## 15. 缩放对物理属性的影响

在机器人仿真中，改变物体尺寸不仅是一个视觉问题，也可能是一个动力学问题。

### 15.1 体积变化

对于等比例缩放：

$$
s_x=s_y=s_z=s
$$

物体体积变化为：

$$
V'=s^3V
$$

对于非等比例缩放，正数缩放系数下：

$$
V'=s_xs_ys_zV
$$

### 15.2 密度不变时的质量变化

根据 MJCF-021：

$$
m=\rho V
$$

如果保持物体密度不变，则等比例缩放后的质量为：

$$
m'=s^3m
$$

例如，一个质量为 0.2 kg 的物体放大两倍后，如果材料密度保持不变，其质量为：

$$
m'=2^3\times0.2=1.6\ \mathrm{kg}
$$

### 15.3 密度不变时的惯性变化

对于具有相同质量分布比例的等比例缩放物体，绕对应质心轴的转动惯量满足：

$$
I'=s^5I
$$

这是因为：

$$
I\propto mr^2
$$

而：

$$
m'=s^3m
$$

$$
r'=sr
$$

因此：

$$
I'\propto s^3m\cdot s^2r^2
$$

最终得到：

$$
I'=s^5I
$$

### 15.4 质量不变时的惯性变化

如果保持总质量不变，并且质量分布保持几何相似，则：

$$
m'=m
$$

$$
I'=s^2I
$$

例如，我们将一个物体放大两倍，但是仍然指定：

```xml
mass="0.2"
```

在上述假设下，其转动惯量将变为原来的 4 倍，而不是 32 倍。

### 15.5 缩放规律总结

| 物理量 | 等比例缩放关系 |
|---|---|
| 长度 | s |
| 表面积 | s² |
| 体积 | s³ |
| 质量（密度不变） | s³ |
| 惯性（密度不变） | s⁵ |
| 惯性（质量不变） | s² |

例如：

| 缩放系数 | 体积倍率 | 固定密度质量倍率 | 固定密度惯性倍率 |
|---:|---:|---:|---:|
| 0.5 | 0.125 | 0.125 | 0.03125 |
| 1 | 1 | 1 | 1 |
| 1.5 | 3.375 | 3.375 | 7.59375 |
| 2 | 8 | 8 | 32 |
| 3 | 27 | 27 | 243 |

这也是为什么物体尺度随机化可能对机器人控制策略产生显著影响。

### 15.6 MuJoCo 是否会自动更新质量和惯性

这取决于刚体的物理属性定义方式。

如果刚体的质量和惯性由 Mesh geom 的密度和几何结构推断，那么修改 scale 并重新编译模型后，MuJoCo 会根据新的几何结构进行相应的惯性推断。

如果 geom 显式指定了 mass，则质量保持指定值，推断出的惯性仍可能随几何结构变化。

但是，如果刚体显式定义了 inertial：

```xml
<inertial pos="0 0 0.05"
          mass="0.2"
          diaginertia="0.001 0.001 0.001"/>
```

仅修改 Mesh 的 scale，并不会自动将这些显式指定的惯性参数同步缩放。

| 物理属性定义方式 | 修改 scale 并重新编译后的行为 |
|---|---|
| geom density | 根据新几何推断质量和惯性 |
| geom mass | 保持指定质量，重新推断相关惯性 |
| 显式 inertial | 保持显式指定的参数 |

以上规律以正常的惯性推断配置为前提。

对于显式惯性建模的物体，需要自行更新质心、质量和惯性参数。

## 16. 缩放对碰撞体和语义关键点的影响

在 MJCF-025 和 MJCF-027 中，我们已经建立了视觉网格与碰撞体分离的建模方式。

例如，一个物体可以包含：

```xml
<body name="object">

    <freejoint/>

    <geom type="mesh"
          mesh="visual_mesh"
          contype="0"
          conaffinity="0"
          mass="0"/>

    <geom type="box"
          size="0.04 0.04 0.05"/>

    <site name="top_center"
          pos="0 0 0.05"
          size="0.003"/>

</body>
```

假设现在将视觉 Mesh 放大两倍：

```xml
<mesh name="visual_mesh"
      file="assets/object.obj"
      scale="2 2 2"/>
```

这只会改变引用该 Mesh 资产的几何体。

不会自动修改：

- 独立定义的 Box 碰撞体。
- Site 的局部坐标。
- Body 的位置。
- 显式指定的质心与惯性参数。

因此，如果希望将整个物体等比例放大两倍，还需要将碰撞体修改为：

```xml
<geom type="box"
      size="0.08 0.08 0.1"/>
```

并将顶部关键点修改为：

```xml
<site name="top_center"
      pos="0 0 0.1"
      size="0.003"/>
```

这里保留 site 的显示尺寸，仅调整其语义位置。

如果希望标记点的显示大小也随物体变化，则可以进一步修改 site 的 size。

对于在统一物体坐标系下定义的关键点集合：

$$
\mathcal{K}
=
\{\mathbf{k}_1,\mathbf{k}_2,\ldots,\mathbf{k}_N\}
$$

其缩放后的坐标为：

$$
\mathbf{k}'_i=\mathbf{S}\mathbf{k}_i
$$

这一公式成立的前提是关键点和 Mesh 使用相同的参考坐标系与缩放中心。

因此，一个完整的物体尺度变换应该考虑：

```mermaid
flowchart TD
    A[物体尺度变换] --> B[视觉 Mesh]
    A --> C[碰撞几何]
    A --> D[语义关键点]
    A --> E[质心与惯性]
    A --> F[场景放置位置]
    B --> G[尺度一致的仿真物体]
    C --> G
    D --> G
    E --> G
    F --> G
```

仅修改视觉 Mesh 的尺度，并不等价于修改整个仿真物体的尺度。

## 17. Real2Sim 中的物体尺度校准

假设我们希望将一个真实马克杯重建为 MuJoCo 仿真资产。

已知真实物体的测量尺寸为：

| 属性 | 真实尺寸 |
|---|---:|
| 杯口外径 | 0.08 m |
| 杯底外径 | 0.05 m |
| 杯身高度 | 0.10 m |

假设通过三维重建得到的模型具有以下测量结果：

| 属性 | Mesh 尺寸 |
|---|---:|
| 杯口外径 | 0.80 |
| 杯底外径 | 0.50 |
| 杯身高度 | 1.00 |

分别计算：

$$
s_{\mathrm{top}}
=
\frac{0.08}{0.80}
=0.1
$$

$$
s_{\mathrm{bottom}}
=
\frac{0.05}{0.50}
=0.1
$$

$$
s_{\mathrm{height}}
=
\frac{0.10}{1.00}
=0.1
$$

三个参考尺寸具有一致的缩放系数。

因此可以设置：

```xml
<mesh name="mug_mesh"
      file="assets/mug.obj"
      scale="0.1 0.1 0.1"/>
```

需要注意，马克杯的整体 AABB 宽度可能包含杯柄，因此不能直接使用整个 Mesh 的 X 方向尺寸作为杯口直径。

杯口直径、杯底直径等语义尺寸，需要通过对应的局部几何区域或语义关键点进行测量。

例如，假设已经获得杯口圆周上两个相对的关键点：

$$
\mathbf{k}_1,\mathbf{k}_2
$$

则可以通过以下公式计算杯口直径：

$$
D_{\mathrm{mesh}}
=
\left\|
\mathbf{k}_1-\mathbf{k}_2
\right\|_2
$$

进而得到尺度系数：

$$
s=
\frac{D_{\mathrm{real}}}
{D_{\mathrm{mesh}}}
$$

这种基于语义几何结构的尺度校准方法，比直接使用整体 AABB 更适合马克杯、碗、瓶子等具有明确结构的操作物体。

## 18. 面向强化学习的物体尺度随机化

在机器人强化学习中，我们通常希望策略能够操作不同尺寸的物体，而不是只适应某一个固定尺寸的物体。

一种常见的方法是 Object Scale Randomization，即物体尺度随机化。

假设基准物体的尺度系数为：

$$
s_0=1
$$

训练时可以从指定范围内随机采样：

$$
s\sim\mathcal{U}(0.8,1.2)
$$

这意味着每次生成环境时，物体尺寸可以在原始尺寸的 80%～120% 之间变化。

例如：

```python
import numpy as np

rng = np.random.default_rng(42)

scale = rng.uniform(0.8, 1.2)

scale_string = (
    f"{scale} {scale} {scale}"
)

print(scale_string)
```

进一步可以通过 Python 动态生成 MJCF：

```python
import mujoco
import numpy as np

rng = np.random.default_rng(42)

s = rng.uniform(0.8, 1.2)

xml = f"""
<mujoco model="random_scale">

    <asset>

        <mesh name="object_mesh"
              file="assets/cube.obj"
              scale="{s} {s} {s}"/>

    </asset>

    <worldbody>

        <geom type="plane"
              size="2 2 0.1"/>

        <body name="object"
              pos="0 0 {0.1 * s}">

            <freejoint/>

            <geom type="mesh"
                  mesh="object_mesh"
                  density="600"/>

            <site name="top_center"
                  pos="0 0 {0.1 * s}"
                  size="0.005"/>

        </body>

    </worldbody>

</mujoco>
"""

model = mujoco.MjModel.from_xml_string(
    xml
)

data = mujoco.MjData(model)

print("Scale:", s)
print(
    "Object mass:",
    model.body("object").mass
)
```

在工程目录下运行该程序。

这个示例同时调整了：

- Mesh 的尺度。
- 物体的初始放置高度。
- 顶部语义关键点的位置。

由于使用同一个 Mesh geom 进行碰撞和惯性推断，因此碰撞几何和推断出的质量、惯性也会随模型重新编译而变化。

需要注意，Mesh 的 scale 主要属于模型编译阶段的资产参数。

对于大规模并行强化学习，不建议在每一个物理仿真步中重新编译 Mesh。可以根据训练框架的能力，采用预生成多尺度资产、初始化时随机化或者其他受支持的模型参数修改方式。

## 19. 动手实验

### 实验一：毫米单位转换

将 cube.obj 中的所有顶点坐标乘以 1000。

例如：

```obj
v -100 -100 -100
```

然后设置：

```xml
scale="0.001 0.001 0.001"
```

重新运行仿真，验证模型是否恢复为原始的 0.2 m 边长。

### 实验二：非等比例缩放

设置：

```xml
scale="3 1 0.5"
```

预测模型的最终尺寸，再使用 inspect_scale.py 进行验证。

预期尺寸为：

```text
[0.6 0.2 0.1]
```

同时调整物体的位置，避免与其他物体重叠。

### 实验三：比较不同尺度下的质量

创建一个具有自由关节的 Mesh 刚体，设置：

```xml
density="600"
```

分别使用：

```xml
scale="0.5 0.5 0.5"
```

```xml
scale="1 1 1"
```

```xml
scale="2 2 2"
```

通过以下代码读取质量：

```python
print(model.body("object").mass)
```

对于本节边长为 0.2 m 的封闭立方体，理论质量分别为：

| scale | 质量 |
|---:|---:|
| 0.5 | 0.6 kg |
| 1 | 4.8 kg |
| 2 | 38.4 kg |

验证质量是否符合三次方缩放规律。

### 实验四：固定质量下的尺度变化

将 density 替换为：

```xml
mass="1"
```

分别使用不同的缩放系数。

观察：

```python
print(model.body("object").mass)
print(model.body("object").inertia)
```

验证质量是否保持不变，以及惯性是否按照对应的几何尺度变化。

### 实验五：验证关键点尺度一致性

为一个 Mesh 物体定义顶部 site。

将 Mesh 放大两倍，但是不修改 site 的 pos。

观察 site 是否仍然位于物体顶部。

然后将 site 的局部坐标也放大两倍，再次观察。

### 实验六：校准一个真实物体

选择一个已经获得的真实物体 Mesh。

完成以下步骤：

1. 使用真实物体测量工具获取物理尺寸。
2. 检查 Mesh 的坐标轴方向。
3. 计算原始 Mesh 的几何尺寸。
4. 估计等比例缩放系数。
5. 将 scale 写入 MJCF。
6. 验证缩放后的模型尺寸。
7. 检查碰撞体和语义关键点是否仍然正确。

## 20. 常见问题

### scale 是否表示模型最终的长宽高？

不是。

scale 表示原始 Mesh 顶点坐标的乘法缩放系数。

最终尺寸取决于原始模型尺寸和 scale。

### 为什么设置 scale="0.1 0.1 0.1" 后，物体不是 10 cm？

因为 scale=0.1 表示将模型缩小为原来的十分之一，而不是将物体设置为 0.1 m。

### 能否使用 geom 的 size 调整 Mesh 尺寸？

不能将其作为 Mesh 的缩放方式。

Mesh 的尺寸应该通过 mesh 资产的 scale 属性进行调整。

### 同一个 Mesh 资产能否被不同尺度的物体共享？

同一个已声明的 Mesh 资产具有统一的 scale。

如果需要从同一个 OBJ 文件创建多个不同尺度的物体，可以声明多个 Mesh 资产，并分别设置 scale。

### 修改 scale 会改变 Mesh 的顶点数量吗？

缩放操作本身不会改变网格拓扑，也不会增加或减少顶点和三角面的数量。

但是，MuJoCo 的其他网格编译处理可能影响最终保存的数据结构。

### 修改 scale 会改变碰撞结构吗？

如果碰撞体直接使用该 Mesh，则其碰撞几何尺度会相应变化。

如果使用独立定义的碰撞代理，则需要单独调整碰撞代理。

### AABB 能否准确表示任意物体的长宽高？

不一定。

AABB 的尺寸依赖于坐标轴方向，并且可能包含杯柄等突出结构。

对于复杂物体，应结合语义关键点、局部几何区域或者定向包围盒进行测量。

### 是否可以在运行过程中直接修改 Mesh 的 scale？

不应将 scale 当作普通的运行时控制变量。

它涉及 Mesh 资产编译、碰撞结构和惯性相关数据。基础使用方式是修改 MJCF 或模型规格后重新编译。

### 缩放能否解决三维重建中的所有几何误差？

不能。

等比例缩放只能恢复统一的尺度。

非等比例缩放可以调整三个轴向的整体比例，但不能修复局部几何错误、拓扑错误或者复杂的非线性形变。

## 21. 本节总结

本节新增的核心知识为：

```xml
<mesh name="object_mesh"
      file="assets/object.obj"
      scale="sx sy sz"/>
```

Mesh 的尺度校准可以概括为三个步骤。

第一步：测量原始模型尺寸。

$$
\mathbf{d}_{\mathrm{mesh}}
=
\mathbf{v}_{\max}
-
\mathbf{v}_{\min}
$$

第二步：根据真实物体尺寸估计缩放系数。

$$
s=
\frac{L_{\mathrm{real}}}
{L_{\mathrm{mesh}}}
$$

第三步：将缩放系数写入 Mesh 资产。

```xml
scale="s s s"
```

对于完整的仿真物体，还需要保证以下信息之间的尺度一致性：

| 组成部分 | 是否需要检查尺度 |
|---|---|
| Visual Mesh | 是 |
| Collision Geometry | 是 |
| Semantic Keypoints | 是 |
| Center of Mass | 是 |
| Mass and Inertia | 是 |
| Scene Placement | 是 |

至此，我们已经具备将外部三维模型导入 MuJoCo，并将其调整为合理物理尺寸的能力。

## 22. 掌握标准

- [ ] 理解 Mesh 坐标单位与物理尺寸的区别。
- [ ] 掌握 scale 属性的基本语法。
- [ ] 理解等比例缩放与非等比例缩放。
- [ ] 能够区分 size 与 scale。
- [ ] 能够完成毫米、厘米与米之间的单位转换。
- [ ] 能够通过 NumPy 计算 Mesh 的 AABB。
- [ ] 能够根据真实尺寸计算缩放系数。
- [ ] 理解 AABB 对坐标系的依赖。
- [ ] 理解尺度变化对质量和惯性的影响。
- [ ] 能够同步调整碰撞体和语义关键点。
- [ ] 能够编写简单的物体尺度随机化程序。
- [ ] 能够独立完成一个真实物体的尺度校准。

## 23. 参考资料

- [MuJoCo XML Reference — Mesh](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-mesh)
- [MuJoCo XML Reference — Geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — Inertial](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-inertial)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 24. 后续知识

目前，我们已经能够通过 Mesh 描述复杂物体的几何结构，并通过 scale 恢复物体的真实物理尺度。

但是，几何结构正确并不意味着物体的视觉外观真实。

例如，一张木质桌子可能具有准确的几何尺寸，但是如果仅仅使用 rgba 设置棕色，它仍然缺少真实的木纹细节。

接下来，我们将学习如何为几何体添加图像纹理。

包括：

- Texture 的基本概念。
- UV 纹理坐标。
- 内置纹理生成。
- 外部图像纹理导入。
- 棋盘格纹理。
- 纹理与 Material 的引用关系。
- 纹理平铺与重复。

下一节：MJCF-029：定义纹理（Texture）。