# MJCF-027：导入三维网格模型（Mesh）

<!--
知识资产登记
- 知识编号：MJCF-027
- 知识名称：导入三维网格模型
- 英文名称：Mesh
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-005、MJCF-008、MJCF-009、MJCF-025、MJCF-026
- 核心元素：<mesh>
- 核心属性：name、file、vertex、face
- 复用属性：type、mesh、pos、quat、rgba
- 辅助属性：refpos、refquat
- 核心概念：三维网格、顶点、三角面、网格坐标系、凸包、视觉网格、碰撞网格
- 示例文件：scene.xml、main.py、assets/pyramid.obj、inspect_mesh.py
- 预计学习时间：20～30 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们主要使用 MuJoCo 内置的基本几何体构建仿真环境。

例如，使用 Box 构建桌面，使用 Cylinder 构建瓶子，使用多个 Box 近似马克杯的杯壁和把手。

然而，真实世界中的物体往往具有更加复杂的几何结构。如果希望将通过 CAD 软件、Blender 或者三维重建算法获得的模型导入 MuJoCo，就需要使用 Mesh。

Mesh 是连接三维建模、计算机视觉与机器人仿真的重要数据表示。

通过本节学习，我们将具备把外部三维模型转换为 MuJoCo 场景对象的基本能力。

## 1. 学习目标

- 理解三维网格模型的基本数据结构。
- 理解顶点、边和面之间的关系。
- 了解常见三维模型文件格式。
- 掌握 mesh 元素的基本使用方法。
- 能够将 OBJ、STL 模型导入 MuJoCo。
- 理解 Mesh 坐标系与刚体坐标系之间的关系。
- 理解视觉网格与碰撞网格之间的区别。
- 能够排查常见的 Mesh 导入问题。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 使用 Mesh 类型的 geom |
| MJCF-005 | 定义几何物体的位置 | 放置三维模型 |
| MJCF-008 | 定义几何物体的朝向 | 调整模型朝向 |
| MJCF-009 | 创建刚体 | 将 Mesh 绑定到刚体 |
| MJCF-011 | 创建自由关节 | 实现 Mesh 物体的自由运动 |
| MJCF-025 | 分离视觉体与碰撞体 | 设计复杂物体的碰撞结构 |
| MJCF-026 | 定义外部资产 | 声明和引用 Mesh 资源 |

## 3. 什么是 Mesh

### 3.1 基本几何体的局限性

对于一个球体，我们只需要定义半径：

```xml
<geom type="sphere" size="0.1"/>
```

对于一个长方体，我们只需要定义三个方向上的半尺寸：

```xml
<geom type="box" size="0.1 0.2 0.3"/>
```

这些几何体都可以通过简单的数学参数进行描述。

但是，对于一个马克杯、一把剪刀或者一个机械臂连杆，很难使用少量参数准确描述其表面结构。

一种通用的解决方案是将物体表面离散为大量的小三角形。

这些三角形共同组成物体的三维网格。

### 3.2 Mesh 的基本组成

一个三维网格主要包含以下三个概念：

| 元素 | 英文名称 | 含义 |
|---|---|---|
| 顶点 | Vertex | 三维空间中的一个点 |
| 边 | Edge | 两个顶点之间的连接 |
| 面 | Face | 由多个顶点构成的表面 |

对于三角网格，每一个面由三个顶点构成。

一个 Mesh 可以表示为：

$$
\mathcal{M}=(\mathcal{V},\mathcal{F})
$$

其中，顶点集合为：

$$
\mathcal{V}
=
\{\mathbf{v}_1,\mathbf{v}_2,\ldots,\mathbf{v}_N\}
$$

每个顶点具有三维坐标：

$$
\mathbf{v}_i=(x_i,y_i,z_i)
$$

面集合为：

$$
\mathcal{F}
=
\{\mathbf{f}_1,\mathbf{f}_2,\ldots,\mathbf{f}_M\}
$$

每个三角面由三个顶点的索引组成：

$$
\mathbf{f}_j=(i_1,i_2,i_3)
$$

因此，一个三角网格的核心数据可以表示为两个矩阵：

$$
\mathbf{V}\in\mathbb{R}^{N\times3}
$$

$$
\mathbf{F}\in\mathbb{Z}^{M\times3}
$$

其中：

- N 表示顶点数量。
- M 表示三角面数量。

复杂的三维模型还可以包含法向量、纹理坐标等附加信息。

## 4. Point Cloud 与 Mesh 的区别

在三维视觉和三维重建中，我们经常接触点云和网格模型。

虽然两者都能够描述三维物体，但是它们的数据结构不同。

### 4.1 Point Cloud

点云由一系列三维点组成：

$$
\mathcal{P}
=
\{\mathbf{p}_1,\mathbf{p}_2,\ldots,\mathbf{p}_N\}
$$

点云本身通常不包含明确的表面连接关系。

它可以描述物体表面采样点的位置，但是不能直接确定哪些点共同构成一个连续的表面。

### 4.2 Mesh

Mesh 不仅包含顶点，还包含顶点之间的连接关系。

因此，Mesh 可以显式描述物体的表面结构。

| 对比项目 | Point Cloud | Mesh |
|---|---|---|
| 三维坐标 | 支持 | 支持 |
| 表面连接关系 | 通常没有 | 有 |
| 连续表面表示 | 需要进一步重建 | 支持 |
| 表面法向量 | 可以估计或存储 | 可以计算或存储 |
| 表面渲染 | 点渲染或表面重建 | 三角面渲染 |
| MuJoCo Mesh 导入 | 通常需要转换 | 支持特定格式 |
| 碰撞几何构建 | 需要进一步处理 | 可以作为几何输入 |

例如，通过 RGB-D 相机获得的物体点云，通常需要经过表面重建，才能得到适合导入 MuJoCo 的 Mesh。

需要注意，Mesh 也不一定是封闭的。只有具有适当封闭性和拓扑结构的 Mesh，才能可靠地用于体积和惯性计算。

## 5. 常见的三维模型文件格式

不同的三维模型文件格式能够保存不同类型的信息。

| 格式 | 几何信息 | 外观信息 | MuJoCo 原生 Mesh 导入 |
|---|---|---|---|
| OBJ | 顶点、面、法向量、UV | 可关联 MTL 和纹理 | 支持 |
| STL | 三角面及法向量 | 通常不包含标准材质 | 支持二进制 STL |
| PLY | 点云或网格 | 可包含顶点颜色 | 需要转换 |
| GLB | 网格、节点等 | 支持材质和纹理 | 需要转换 |
| GLTF | 网格、节点等 | 支持材质和纹理 | 需要转换 |
| MSH | MuJoCo 专用网格数据 | 有限的网格附加信息 | 支持 |

### 5.1 OBJ

OBJ 是一种常见的三维网格文件格式。

它通常以文本形式保存数据，可以直接使用文本编辑器打开。

OBJ 文件中常见的标识包括：

| 标识 | 含义 |
|---|---|
| v | 顶点坐标 |
| vn | 顶点法向量 |
| vt | 纹理坐标 |
| f | 面的顶点索引 |
| mtllib | 关联的材质文件 |
| usemtl | 使用的材质名称 |

OBJ 是本教程主要使用的三维模型格式。

需要注意，MuJoCo 不会自动将 OBJ 关联的 MTL 材质完整转换为 MJCF 材质。纹理和材质通常需要在 MJCF 中单独声明。

### 5.2 STL

STL 广泛应用于 CAD 建模和三维打印。

STL 主要描述物体表面的三角形几何结构，通常不包含标准的纹理和材质信息。

机器人 URDF 文件中经常使用 STL 描述机械臂连杆。

MuJoCo 支持二进制 STL。如果获得的是 ASCII STL，可以通过 Blender 等工具转换为二进制 STL 或 OBJ。

### 5.3 PLY

PLY 可以用于保存点云，也可以用于保存具有面连接关系的网格。

因此，获得一个 PLY 文件，并不意味着已经获得了 Mesh。

如果 PLY 文件只包含顶点而没有面，则通常还需要进行表面重建。

如果 PLY 文件已经包含面，则可以通过格式转换得到 OBJ。

### 5.4 GLB

GLB 是 glTF 的二进制封装格式，可以在一个文件中保存三维网格、纹理、材质以及场景节点等信息。

一些三维重建模型会使用 GLB 保存重建结果。

如果需要将 GLB 导入 MuJoCo，通常需要先提取或者转换其中的 Mesh，并单独处理纹理、材质以及坐标变换。

## 6. mesh 元素的基本语法

在 MJCF-026 中，我们已经学习了如何声明外部资产。

Mesh 是 asset 的一种子元素。

基本语法为：

```xml
<asset>

    <mesh name="object_mesh"
          file="assets/object.obj"/>

</asset>
```

然后通过 geom 引用 Mesh：

```xml
<worldbody>

    <geom name="object_geom"
          type="mesh"
          mesh="object_mesh"/>

</worldbody>
```

其中：

| 属性 | 所属元素 | 作用 |
|---|---|---|
| name | mesh | 定义网格资产名称 |
| file | mesh | 指定网格文件路径 |
| type | geom | 指定几何体类型为 mesh |
| mesh | geom | 引用指定名称的网格资产 |

整个导入过程可以表示为：

```mermaid
flowchart LR
    A[OBJ 或 STL 文件] --> B[Mesh 资产]
    B --> C[Mesh Geom]
    C --> D[仿真场景]
```

需要特别注意：

```xml
<mesh name="object_mesh"
      file="assets/object.obj"/>
```

负责定义几何资源。

而：

```xml
<geom type="mesh"
      mesh="object_mesh"/>
```

负责在场景中创建使用该几何资源的实例。

## 7. 完整实验：导入一个金字塔模型

为了理解 Mesh 的基本结构，本节首先手动创建一个四棱锥模型。

与上一节使用的立方体相比，四棱锥具有不对称的竖直几何结构，更适合用于观察 Mesh 的原点、朝向和编译后的坐标变化。

### 7.1 创建工程目录

```text
mjcf_027/
├── assets/
│   └── pyramid.obj
├── scene.xml
├── main.py
└── inspect_mesh.py
```

### 7.2 定义金字塔的顶点

假设四棱锥具有以下尺寸：

- 底面长度：0.2 m。
- 底面宽度：0.2 m。
- 高度：0.2 m。
- 局部坐标系原点：底面中心。

其五个顶点为：

| 顶点 | X | Y | Z |
|---|---:|---:|---:|
| V1 | -0.1 | -0.1 | 0 |
| V2 | 0.1 | -0.1 | 0 |
| V3 | 0.1 | 0.1 | 0 |
| V4 | -0.1 | 0.1 | 0 |
| V5 | 0 | 0 | 0.2 |

底面由两个三角形构成，四个侧面分别由一个三角形构成。

因此，该模型具有：

$$
N=5
$$

$$
M=6
$$

即五个顶点和六个三角面。

### 7.3 创建 pyramid.obj

```obj
# Pyramid mesh
# Base: 0.2 m x 0.2 m
# Height: 0.2 m

# Vertices
v -0.1 -0.1 0
v  0.1 -0.1 0
v  0.1  0.1 0
v -0.1  0.1 0
v  0.0  0.0 0.2

# Bottom faces
f 1 3 2
f 1 4 3

# Side faces
f 1 2 5
f 2 3 5
f 3 4 5
f 4 1 5
```

例如：

```obj
f 1 2 5
```

表示使用第 1、第 2 和第 5 个顶点构建一个三角面。

OBJ 文件中的顶点索引从 1 开始，而 Python 数组中的索引通常从 0 开始。

### 7.4 创建 scene.xml

```xml
<mujoco model="mesh_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <!-- MJCF-026：声明资产 -->
    <asset>

        <!-- MJCF-027：导入 Mesh -->
        <mesh name="pyramid_mesh"
              file="assets/pyramid.obj"/>

    </asset>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <!-- 静态 Mesh -->
        <geom name="static_pyramid"
              type="mesh"
              mesh="pyramid_mesh"
              pos="-0.3 0 0"
              rgba="0.2 0.5 0.9 1"/>

        <!-- 动态 Mesh -->
        <body name="dynamic_pyramid"
              pos="0.3 0 0.5">

            <freejoint name="pyramid_joint"/>

            <geom name="dynamic_pyramid_geom"
                  type="mesh"
                  mesh="pyramid_mesh"
                  mass="0.3"
                  rgba="0.9 0.5 0.2 1"/>

            <site name="body_origin"
                  type="sphere"
                  size="0.008"
                  pos="0 0 0"
                  rgba="1 0 0 1"/>

            <site name="pyramid_tip"
                  type="sphere"
                  size="0.008"
                  pos="0 0 0.2"
                  rgba="0 1 0 1"/>

        </body>

    </worldbody>

</mujoco>
```

这个场景包含两个共享相同 Mesh 资产的物体：

- 蓝色四棱锥：静态物体。
- 橙色四棱锥：具有自由关节的动态物体。

两个 site 分别标记动态四棱锥的局部坐标系原点和顶部顶点。

### 7.5 创建 main.py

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

预期可以观察到：

- 蓝色四棱锥固定在地面上。
- 橙色四棱锥在重力作用下落到地面。
- 两个标记点始终跟随动态四棱锥运动。

这个实验说明，Mesh 与之前学习的基本几何体一样，可以被绑定到具有运动自由度的刚体上。

## 8. 直接在 MJCF 中定义 Mesh

除了通过 file 导入外部模型，MuJoCo 还支持直接使用 vertex 和 face 属性定义网格。

例如，前面的四棱锥可以写成：

```xml
<asset>

    <mesh name="pyramid_mesh"

          vertex="
              -0.1 -0.1 0
               0.1 -0.1 0
               0.1  0.1 0
              -0.1  0.1 0
               0.0  0.0 0.2
          "

          face="
              0 2 1
              0 3 2
              0 1 4
              1 2 4
              2 3 4
              3 0 4
          "/>

</asset>
```

其中：

- vertex：定义所有顶点的三维坐标。
- face：定义每个三角面对应的顶点索引。

需要注意，MJCF 中 face 属性的顶点索引从 0 开始，与 OBJ 文件中的索引规则不同。

| 定义方式 | 第一个顶点的索引 |
|---|---:|
| OBJ 文件 | 1 |
| MJCF face | 0 |
| Python 数组 | 0 |

直接定义 Mesh 适合简单几何体、程序化生成的几何结构以及小规模实验。

对于具有大量顶点的真实物体模型，通常使用独立的外部文件进行管理。

## 9. 理解 Mesh 的坐标系

这是导入三维模型时非常重要的一个知识点。

### 9.1 原始 Mesh 坐标系

OBJ 文件中的每一个顶点都具有自己的三维坐标：

$$
{}^M\mathbf{v}_i
=
(x_i,y_i,z_i)
$$

这些坐标共同定义了原始 Mesh 坐标系。

OBJ 文件通常不会通过一个独立字段指定物体原点。

坐标值为：

$$
(0,0,0)
$$

的位置就是该网格坐标系的原点。

这个原点可能位于：

- 物体底部中心。
- 物体几何中心。
- 物体质心附近。
- CAD 软件定义的参考位置。
- 三维重建算法定义的任意位置。

因此，获得一个 Mesh 文件，并不意味着它的原点已经符合机器人仿真的需求。

### 9.2 Geom 坐标系

在 MJCF 中，可以通过 geom 的 pos 和 quat 属性定义几何体相对于所属刚体的位置与朝向。

```xml
<geom type="mesh"
      mesh="pyramid_mesh"
      pos="0.1 0 0"
      euler="0 0 45"/>
```

这里定义的是 Mesh 实例相对于父级刚体的放置方式。

在不考虑额外资产预处理的情况下，可以将原始 Mesh 顶点到刚体坐标系的变换表示为：

$$
{}^B\mathbf{v}_i
=
{}^B\mathbf{R}_M
{}^M\mathbf{v}_i
+
{}^B\mathbf{t}_M
$$

### 9.3 Body 坐标系

如果 Mesh 被绑定到一个刚体上：

```xml
<body name="object" pos="0.3 0 0.5">

    <freejoint/>

    <geom type="mesh"
          mesh="pyramid_mesh"/>

</body>
```

刚体具有自己的局部坐标系。

当刚体发生运动时，绑定在该刚体上的 Mesh 也会随之运动。

从概念上，可以将坐标变换链表示为：

$$
{}^W\mathbf{T}_M
=
{}^W\mathbf{T}_B
{}^B\mathbf{T}_M
$$

其中：

- M：原始 Mesh 坐标系。
- B：刚体坐标系。
- W：世界坐标系。

```mermaid
flowchart LR
    A[原始 Mesh 坐标系] --> B[Body 局部坐标系]
    B --> C[World 世界坐标系]
```

对于机器人操作任务，建议明确规定物体的局部坐标系，而不是完全依赖外部模型文件的默认原点。

## 10. MuJoCo 对 Mesh 的内部处理

MuJoCo 在编译 Mesh 时，并不一定直接保留原始文件中的顶点坐标。

它可能执行以下处理：

- 处理顶点与三角面数据。
- 计算表面法向量。
- 构建碰撞所需的凸包等数据。
- 计算网格的几何和惯性相关属性。
- 对网格进行中心化与主轴对齐。
- 保存相应的平移和旋转补偿信息。

因此，需要区分：

1. 原始 OBJ 文件中的顶点坐标。
2. MuJoCo 编译后的内部 Mesh 顶点坐标。
3. Mesh 实例在世界坐标系中的实际位置。

MuJoCo 会对 Mesh 类型 geom 的内部位姿进行相应补偿，使其保持预期的场景放置关系。

例如，在本节的四棱锥模型中，原始 OBJ 的原点位于底面中心。

但是，MuJoCo 内部保存的 Mesh 顶点不一定仍然以底面中心为原点。

这并不意味着四棱锥在场景中发生了错误移动。

相关的补偿信息可以通过以下属性读取：

```python
model.mesh_pos
model.mesh_quat
```

编译后的 Mesh 顶点可以通过：

```python
model.mesh_vert
```

获取。

需要注意，mesh_pos 和 mesh_quat 是资产编译相关的变换信息，不是物体当前在世界坐标系中的位姿。

## 11. 读取 Mesh 的几何数据

创建 inspect_mesh.py：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

mesh_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_MESH,
    "pyramid_mesh"
)

# Mesh 顶点在全局数组中的起始位置
vertex_start = model.mesh_vertadr[mesh_id]

# Mesh 顶点数量
vertex_count = model.mesh_vertnum[mesh_id]

# Mesh 三角面在全局数组中的起始位置
face_start = model.mesh_faceadr[mesh_id]

# Mesh 三角面数量
face_count = model.mesh_facenum[mesh_id]

# 获取当前 Mesh 的顶点
vertices = model.mesh_vert[
    vertex_start:
    vertex_start + vertex_count
].copy()

# 获取当前 Mesh 的三角面
faces = model.mesh_face[
    face_start:
    face_start + face_count
].copy()

print("Mesh ID:", mesh_id)

print("\nNumber of vertices:")
print(vertex_count)

print("\nNumber of faces:")
print(face_count)

print("\nCompiled vertices:")
print(vertices)

print("\nFaces:")
print(faces)

print("\nMesh position offset:")
print(model.mesh_pos[mesh_id])

print("\nMesh rotation offset:")
print(model.mesh_quat[mesh_id])
```

运行：

```bash
python inspect_mesh.py
```

对于本节的简单模型，预期顶点数量为 5，三角面数量为 6。

但是，打印出的顶点坐标不一定与原始 OBJ 文件中的坐标完全一致。

### 11.1 常用 Mesh 数据属性

| 属性 | 含义 |
|---|---|
| model.nmesh | Mesh 资产数量 |
| model.mesh_vertadr | 每个 Mesh 的顶点起始索引 |
| model.mesh_vertnum | 每个 Mesh 的顶点数量 |
| model.mesh_vert | 所有 Mesh 的内部顶点坐标 |
| model.mesh_faceadr | 每个 Mesh 的三角面起始索引 |
| model.mesh_facenum | 每个 Mesh 的三角面数量 |
| model.mesh_face | 所有 Mesh 的三角面索引 |
| model.mesh_pos | Mesh 编译相关的平移补偿 |
| model.mesh_quat | Mesh 编译相关的旋转补偿 |

MuJoCo 将多个 Mesh 的顶点和面存储在统一的数组中。

因此，需要通过对应的起始索引和数量获取指定 Mesh 的数据。

这些属性属于后续仿真状态读取与几何数据处理的知识，本节只需要了解基本使用方法。

## 12. 获取 Mesh 顶点的世界坐标

如果我们希望获得一个 Mesh 在当前时刻的所有三维顶点，可以直接使用编译后的 Mesh 顶点和对应 geom 的世界位姿。

首先，获取动态四棱锥的 geom 编号：

```python
geom_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_GEOM,
    "dynamic_pyramid_geom"
)
```

然后获取 geom 的世界位置与旋转矩阵：

```python
position = data.geom_xpos[
    geom_id
].copy()

rotation = data.geom_xmat[
    geom_id
].reshape(3, 3).copy()
```

对于编译后的第 i 个 Mesh 顶点：

$$
{}^G\mathbf{v}_i
$$

其世界坐标为：

$$
{}^W\mathbf{v}_i
=
{}^W\mathbf{R}_G
{}^G\mathbf{v}_i
+
{}^W\mathbf{t}_G
$$

使用 NumPy 实现：

```python
vertices_world = (
    vertices @ rotation.T
    + position
)

print("\nWorld vertices:")
print(vertices_world)
```

这里的 vertices 来自上一节读取的 model.mesh_vert。

由于使用的是编译后的 Mesh 顶点与编译后的 geom 位姿，因此不需要再次手动应用 mesh_pos 和 mesh_quat。

否则可能导致重复的坐标变换。

### 12.1 验证世界坐标

在初始状态下，动态四棱锥的 body 位于：

$$
(0.3,0,0.5)
$$

其顶部顶点在原始 Mesh 坐标系中的坐标为：

$$
(0,0,0.2)
$$

因此，顶部顶点的预期世界坐标为：

$$
(0.3,0,0.7)
$$

可以通过以下代码验证：

```python
expected_tip = np.array([
    0.3, 0.0, 0.7
])

distances = np.linalg.norm(
    vertices_world - expected_tip,
    axis=1
)

print("Tip error:", distances.min())

assert distances.min() < 1e-6
```

这个实验能够帮助我们理解原始 Mesh、编译后 Mesh 和世界坐标之间的关系。

## 13. Mesh 的视觉渲染与碰撞计算

这是机器人仿真中使用 Mesh 时必须理解的问题。

### 13.1 视觉网格

视觉网格用于描述物体的外观。

例如：

- 马克杯的圆形杯壁。
- 杯柄的内部空洞。
- 机械臂连杆的复杂外壳。
- 剪刀的复杂几何轮廓。

对于视觉渲染，我们希望尽可能保留原始三角网格的细节。

### 13.2 碰撞网格

碰撞网格用于计算物体之间的接触。

对于常规 Mesh 类型 geom，MuJoCo 的碰撞处理基于凸几何表示。

这意味着，复杂的非凸网格通常会按照其凸包进行碰撞计算，而不是直接使用所有原始三角面精确计算非凸接触。

### 13.3 什么是凸包

假设我们有一个点集合：

$$
\mathcal{P}
=
\{\mathbf{p}_1,\ldots,\mathbf{p}_N\}
$$

其凸包可以表示为：

$$
\operatorname{Conv}(\mathcal{P})
=
\left\{
\sum_{i=1}^{N}\lambda_i\mathbf{p}_i
\;\middle|\;
\lambda_i\geq0,
\sum_{i=1}^{N}\lambda_i=1
\right\}
$$

直观地理解，凸包就是能够包围所有点的最小凸集合。

例如，使用一张具有弹性的薄膜包裹一个马克杯，薄膜会跨过杯口和把手的空洞。

这种外部包络可以帮助理解凸包近似。

### 13.4 非凸物体的碰撞问题

假设我们导入一个具有内部空间的马克杯：

```xml
<asset>
    <mesh name="mug_mesh"
          file="assets/mug.obj"/>
</asset>

<worldbody>

    <body name="mug" pos="0 0 0.5">

        <freejoint/>

        <geom type="mesh"
              mesh="mug_mesh"/>

    </body>

</worldbody>
```

虽然渲染出来的马克杯具有杯口和把手，但是其常规 Mesh 碰撞表示可能会填充这些非凸空间。

因此，可能出现以下现象：

- 小球无法进入杯子内部。
- 机器人手指无法穿过杯柄。
- 挂杯任务无法正确执行。
- 两个碗无法按照真实几何结构进行嵌套。

这些问题并不一定是原始 Mesh 建模错误，而可能是碰撞表示方式造成的。

### 13.5 解决方案

对于复杂非凸物体，可以使用多个凸几何体组合近似真实碰撞结构。

例如：

```mermaid
flowchart TD
    A[原始非凸 Mesh] --> B[视觉 Mesh]
    A --> C[凸分解或人工碰撞建模]
    C --> D[凸碰撞体 1]
    C --> E[凸碰撞体 2]
    C --> F[凸碰撞体 N]
    B --> G[完整物体 Body]
    D --> G
    E --> G
    F --> G
```

常见方案包括：

| 方法 | 特点 |
|---|---|
| 基本几何体组合 | 简单、可控、容易调试 |
| 单个凸包 | 计算方便，但无法保留非凸空间 |
| 多个凸网格 | 能够近似复杂非凸结构 |
| 自动凸分解 | 适合批量处理复杂 Mesh |
| SDF 碰撞 | 可用于更复杂的几何，但需要额外配置 |

例如，CoACD 和 V-HACD 可以用于将复杂非凸网格分解为多个近似凸网格。

本节不展开这些算法的具体使用方法。

## 14. 将真实 Mesh 与碰撞体组合

在 MJCF-P005 中，我们已经使用多个 Box 和 Cylinder 构建了具有内部空间的马克杯。

现在，如果获得了一个更加真实的马克杯 Mesh，就可以用它替换之前的视觉几何体，同时保留原来的碰撞结构。

首先声明视觉 Mesh：

```xml
<asset>

    <mesh name="mug_visual_mesh"
          file="assets/mug.obj"/>

</asset>
```

然后将其绑定到马克杯刚体：

```xml
<body name="mug" pos="0 0 0.85">

    <freejoint/>

    <inertial pos="0.00853 0 0.0474"
              mass="0.30"
              diaginertia="0.00045 0.00060 0.00055"/>

    <!-- 高精度视觉 Mesh -->
    <geom name="mug_visual"
          type="mesh"
          mesh="mug_visual_mesh"
          contype="0"
          conaffinity="0"
          mass="0"
          group="1"
          rgba="0.85 0.85 0.82 1"/>

    <!-- 杯底碰撞体 -->
    <geom name="collision_bottom"
          type="cylinder"
          size="0.04 0.0025"
          pos="0 0 0.0025"
          group="2"/>

    <!-- 此处继续添加 MJCF-P005 中的
         16 个杯壁碰撞体和 3 个杯柄碰撞体 -->

    <!-- 语义关键点 -->
    <site name="top_center"
          pos="0 0 0.1"
          size="0.003"
          rgba="1 0 0 1"/>

</body>
```

这里展示的是资产组织片段，而不是完整的马克杯碰撞模型。

实际使用时，需要保留 MJCF-P005 中完整的杯壁和杯柄碰撞结构。

同时，需要确保新导入的视觉 Mesh 与原有碰撞体具有一致的：

- 物理尺度。
- 局部坐标系原点。
- 坐标轴方向。
- 几何结构。

通过这种方式，我们可以在提高视觉真实性的同时，保留经过验证的物理交互结构。

## 15. 调整 Mesh 的参考坐标系

MuJoCo 的 mesh 元素还提供了两个用于调整参考坐标系的属性：

```xml
<mesh name="object_mesh"
      file="assets/object.obj"
      refpos="0 0 0"
      refquat="1 0 0 0"/>
```

| 属性 | 作用 |
|---|---|
| refpos | 指定 Mesh 的参考位置偏移 |
| refquat | 指定 Mesh 的参考坐标系朝向 |

例如，假设一个原始 Mesh 的底面位于：

$$
z=-0.05
$$

如果希望将底面中心重新定义为参考原点，可以设置：

```xml
<mesh name="object_mesh"
      file="assets/object.obj"
      refpos="0 0 -0.05"/>
```

在没有其他缩放和旋转的情况下，MuJoCo 会从原始顶点坐标中减去 refpos，使原本位于 z=-0.05 的底面移动到 z=0。

refquat 则通过其逆旋转调整网格的参考朝向。

需要区分以下三个层次：

| 属性 | 作用对象 |
|---|---|
| mesh refpos、refquat | 网格资产的参考坐标系 |
| geom pos、quat | 网格实例相对于刚体的位姿 |
| body pos、quat | 刚体相对于父级坐标系的位姿 |

修改 mesh 的参考坐标系会影响所有引用该资产的 geom。

修改某个 geom 的位姿，则只影响对应的场景实例。

对于同时具有缩放、旋转和参考位置调整的复杂资产，需要进一步验证完整的变换关系。

## 16. 从三维重建模型到 MuJoCo

假设我们使用三维重建算法获得了一个真实物体的三维模型。

一个典型的资产处理流程如下：

```mermaid
flowchart TD
    A[真实物体 RGB 或 RGB-D 图像]
    A --> B[三维重建]
    B --> C[Point Cloud 或 Mesh]
    C --> D[表面重建与网格清理]
    D --> E[坐标系对齐]
    E --> F[物理尺度校准]
    F --> G[导出 OBJ 或 STL]
    G --> H[构建视觉 Mesh]
    G --> I[构建碰撞代理]
    H --> J[MJCF 物体资产]
    I --> J
    K[质量与惯性参数] --> J
    L[语义关键点] --> J
```

其中，三维重建并不等价于完整的仿真资产构建。

三维重建主要解决几何与外观问题，而仿真资产还需要解决：

- 物体尺度是否准确。
- 网格是否具有合理的表面结构。
- 局部坐标系是否统一。
- 碰撞结构是否符合操作需求。
- 质量、惯性与摩擦是否合理。
- 语义关键点是否正确绑定。

这些步骤共同构成了 Real2Sim 物体资产构建流程。

## 17. 使用 Blender 进行格式转换

如果获得的三维模型是 GLB 或者具有网格面的 PLY 文件，可以使用 Blender 将其转换为 OBJ。

基本操作流程如下：

1. 打开 Blender。
2. 删除默认场景中的立方体。
3. 选择 File → Import。
4. 导入对应的 GLB 或 PLY 文件。
5. 检查模型的几何结构。
6. 检查模型的原点、朝向和尺寸。
7. 根据需要处理对象变换。
8. 选择需要导出的物体。
9. 选择 File → Export → Wavefront OBJ。
10. 将导出的文件放入 MuJoCo 的 assets 目录。

需要注意：

- 格式转换不保证坐标系保持不变。
- Blender 的对象变换可能尚未应用到网格顶点。
- 导入和导出时的轴向设置可能改变模型朝向。
- OBJ 不具有统一的物理长度单位约定。
- GLB 中的复杂材质不一定能够完整转换到 OBJ。
- 只有点而没有面的 PLY 文件不能通过简单格式转换自动变成有效的三角网格。

因此，格式转换完成后，应该重新检查模型的尺寸、朝向、原点和外观。

关于 Mesh 的物理尺度校准，将在下一节中详细介绍。

## 18. Mesh 导入常见问题

| 问题 | 可能原因 | 解决方法 |
|---|---|---|
| 找不到模型文件 | file 路径错误 | 检查相对路径与 assetdir |
| 找不到 Mesh 资产 | 引用名称错误 | 检查 mesh name 与 geom mesh |
| 模型尺寸异常 | 长度单位不一致 | 使用 scale 校准 |
| 模型朝向错误 | 坐标轴约定不同 | 检查导出设置或调整旋转 |
| 模型位置偏移 | 原始 Mesh 原点不合理 | 调整参考坐标系 |
| 模型没有颜色 | 材质没有正确导入 | 设置 rgba 或 material |
| 模型没有纹理 | 缺少纹理或 UV | 单独声明纹理与材质 |
| 杯口无法放入物体 | 凸包填充非凸空间 | 使用复合碰撞体 |
| 仿真速度下降 | 网格或碰撞结构过于复杂 | 简化网格与碰撞代理 |
| 惯性计算异常 | 网格退化或质量属性不合理 | 修复网格或显式定义 inertial |

对于复杂 Mesh，建议先验证其视觉显示，再验证碰撞结构，最后验证物理属性。

不要在模型刚导入时就同时引入机器人控制、传感器和强化学习等其他模块，否则很难定位问题来源。

## 19. 动手实验

### 实验一：比较外部 Mesh 与内联 Mesh

将 scene.xml 中的：

```xml
<mesh name="pyramid_mesh"
      file="assets/pyramid.obj"/>
```

替换为第 8 节使用 vertex 和 face 定义的 Mesh。

重新运行仿真，观察两个模型是否具有相同的几何结构。

### 实验二：改变 Mesh 的实例朝向

为静态四棱锥添加：

```xml
euler="0 0 45"
```

观察模型绕 Z 轴旋转后的效果。

然后尝试：

```xml
euler="0 90 0"
```

观察模型的竖直方向如何变化。

此时模型可能与地面发生几何重叠，可以进一步调整 pos，使其处于合理的位置。

### 实验三：修改原始 Mesh 顶点

将 pyramid.obj 中的顶部顶点：

```obj
v 0.0 0.0 0.2
```

修改为：

```obj
v 0.0 0.0 0.4
```

重新加载模型。

观察：

- 四棱锥高度的变化。
- 两个 Mesh 实例是否同时变化。
- 原有 pyramid_tip 标记点是否仍然位于顶部。
- 编译后的 Mesh 顶点坐标是否发生变化。

这个实验说明，修改 Mesh 资产并不会自动更新我们手动定义的语义关键点。

### 实验四：验证 Mesh 的参考原点

为 Mesh 添加：

```xml
refpos="0 0 0.1"
```

观察 Mesh 相对于 body_origin 标记点的位置变化。

思考为什么修改 Mesh 的参考原点不会自动修改 body 或 site 的局部坐标。

### 实验五：获取运动中的 Mesh 顶点

在 inspect_mesh.py 中添加：

```python
for step in range(500):

    mujoco.mj_step(model, data)

mujoco.mj_forward(model, data)

position = data.geom_xpos[
    geom_id
].copy()

rotation = data.geom_xmat[
    geom_id
].reshape(3, 3).copy()

vertices_world = (
    vertices @ rotation.T
    + position
)

print(vertices_world)
```

比较初始状态与运动后状态的 Mesh 顶点世界坐标。

理解同一个局部 Mesh 如何通过刚体运动生成不同时间的三维几何状态。

### 实验六：导入一个真实物体

选择一个已经获得的 OBJ 或 STL 文件，例如：

- 马克杯。
- 矿泉水瓶。
- 机械臂连杆。
- 碗。
- 其他桌面操作物体。

按照本节的流程完成资产声明、场景实例创建和视觉验证。

暂时不要求完成精确的碰撞和物理属性建模。

## 20. 本节总结

本节新增的核心知识为：

```xml
<mesh name="object_mesh"
      file="assets/object.obj"/>
```

以及：

```xml
<geom type="mesh"
      mesh="object_mesh"/>
```

通过这两个元素，我们已经能够将外部三维模型引入 MuJoCo。

目前已经掌握两类几何表示方式：

| 几何表示 | 建模方式 | 特点 |
|---|---|---|
| Primitive Geometry | box、sphere、cylinder 等 | 简单、高效、易于控制 |
| Mesh Geometry | mesh | 能够描述复杂几何结构 |

一个完整的机器人操作物体，通常不是仅仅使用一个高精度 Mesh，而是组合以下信息：

$$
\mathcal{O}
=
(
\mathcal{M}_v,
\mathcal{G}_c,
\mathcal{I},
\mathcal{K}
)
$$

其中：

- $\mathcal{M}_v$：视觉网格。
- $\mathcal{G}_c$：碰撞几何。
- $\mathcal{I}$：惯性与其他物理属性。
- $\mathcal{K}$：语义关键点。

通过 Mesh，我们可以将三维视觉和三维重建获得的几何信息进一步应用于机器人仿真。

## 21. 掌握标准

- [ ] 理解 Mesh 的顶点与三角面结构。
- [ ] 理解 Point Cloud 与 Mesh 的区别。
- [ ] 能够区分 OBJ、STL、PLY 和 GLB 文件。
- [ ] 能够使用 mesh 元素导入外部三维模型。
- [ ] 能够使用 vertex 和 face 定义简单网格。
- [ ] 能够将 Mesh 绑定到动态刚体。
- [ ] 理解原始 Mesh 坐标系与刚体坐标系的区别。
- [ ] 理解 MuJoCo 对 Mesh 的内部坐标处理。
- [ ] 能够读取编译后的 Mesh 顶点与三角面。
- [ ] 能够计算 Mesh 顶点的世界坐标。
- [ ] 理解凸包对非凸物体碰撞计算的影响。
- [ ] 能够分离视觉 Mesh 与碰撞几何。
- [ ] 能够独立导入一个真实物体模型。

## 22. 参考资料

- [MuJoCo XML Reference — Mesh](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-mesh)
- [MuJoCo XML Reference — Geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)
- [Blender Manual](https://docs.blender.org/manual/en/latest/)
- [CoACD](https://github.com/SarahWeiii/CoACD)
- [V-HACD](https://github.com/kmammou/v-hacd)

## 23. 后续知识

通过本节学习，我们已经能够将外部三维网格模型导入 MuJoCo。

但是，在实际导入过程中，经常会遇到一个问题：模型的物理尺寸不正确。

例如，一个真实高度为 10 cm 的马克杯，在导入 MuJoCo 后可能变成一个高度为 100 m 的巨大物体，也可能变成一个只有几毫米的小物体。

这是因为不同三维建模软件、CAD 文件以及三维重建算法可能采用不同的长度单位和尺度约定。

下一节将重点学习：

- Mesh 的尺度表示。
- scale 属性。
- 等比例缩放与非等比例缩放。
- 基于 AABB 的模型尺寸测量。
- 毫米、厘米与米之间的转换。
- 三维重建模型的真实尺度校准。
- 尺度变化对质量与惯性的影响。

下一节：MJCF-028：调整三维模型尺度（Mesh Scale）。