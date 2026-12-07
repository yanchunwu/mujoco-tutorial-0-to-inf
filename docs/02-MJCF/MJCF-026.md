# MJCF-026：定义外部资产（Asset）

<!-- 知识资产登记 - 知识编号：MJCF-026 - 知识名称：定义外部资产 - 英文名称：Asset - 知识层级：L1 原子知识 - 所属模块：MJCF 仿真环境建模 - 前置知识：MJCF-001、MJCF-004、MJCF-009、MJCF-025 - 核心元素：\<asset> - 复用属性：name、type - 辅助属性：file、mesh、material、assetdir - 核心概念：资产声明、资产引用、资源复用、资源路径、资产与场景实例分离 - 示例文件：scene.xml、main.py、assets/cube.obj - 预计学习时间：15～20 分钟 - 验证状态：待本地运行验证 -->

在之前的教程中，我们使用 MuJoCo 内置的基本几何体构建了桌子、机械臂、马克杯等仿真对象。

但是，仅依靠 Box、Sphere、Cylinder 等基本几何体，很难准确描述真实世界中的复杂物体。

例如：

- 通过三维重建获得的物体模型。
- 机械臂各个连杆的 CAD 模型。
- 具有真实纹理的桌面物体。
- 木材、金属、玻璃等不同材质。
- 具有复杂地形的机器人运动环境。

这些资源通常以独立文件或者独立资源定义的形式存在。

MuJoCo 提供了 asset 元素，用于统一声明和管理这些资源，并允许场景中的多个对象引用它们。

从本节开始，我们将逐渐从基本几何建模过渡到基于外部资产的真实场景建模。

## 1. 学习目标

- 理解 MuJoCo 中 Asset 的概念。
- 掌握 asset 元素的基本使用方法。
- 理解资产声明与场景实例之间的区别。
- 掌握通过名称引用资产的方法。
- 理解多个物体如何共享同一个资产。
- 掌握外部资产文件的基本路径管理方式。

## 2. 前置知识

| 知识编号     | 知识名称       | 本节用途         |
| -------- | ---------- | ------------ |
| MJCF-001 | 认识 MJCF 文件 | 理解 XML 元素结构  |
| MJCF-004 | 创建几何物体     | 创建资产的使用者     |
| MJCF-009 | 创建刚体       | 组织场景中的物体     |
| MJCF-025 | 分离视觉体与碰撞体  | 理解外部视觉模型的用途  |
| CORE-002 | 加载仿真模型     | 加载包含资产的 MJCF |
| CORE-004 | 启动 Viewer  | 观察资产加载结果     |

## 3. 什么是 Asset

Asset 可以理解为仿真场景中的资源。

例如，一个马克杯的三维模型文件：

```text
mug.obj
```

一个木材纹理文件：

```text
wood.png
```

或者一个用于描述地形高度的文件：

```text
terrain.png
```

这些资源本身并不等价于已经存在于仿真世界中的物体。

我们需要首先将资源声明为 MuJoCo 资产，然后在场景中引用这些资产。

可以将这一过程划分为两个阶段：

1. Asset Declaration：声明资产。
2. Asset Reference：引用资产。

```mermaid
flowchart LR
    A[资源文件或资源参数] --> B[Asset 资产声明]
    B --> C[Geom 场景实例 A]
    B --> D[Geom 场景实例 B]
    B --> E[Geom 场景实例 C]
```

同一个资产可以被多个场景实例引用。

另外，Asset 并不一定来自外部文件。

例如，MuJoCo 也支持通过参数直接生成棋盘格纹理，或者直接定义一种材质。这些同样属于 Asset。

## 4. asset 元素的基本语法

asset 是 mujoco 根元素下的一个顶层元素。

基本结构为：

```xml
<mujoco model="asset_demo">

    <asset>

        <!-- 在这里声明资产 -->

    </asset>

    <worldbody>

        <!-- 在这里创建场景对象 -->

    </worldbody>

</mujoco>
```

其中：

- asset：负责声明资源。
- worldbody：负责定义仿真世界中的对象及其空间关系。

两者承担不同的功能。

在之前的教程中，我们没有使用 asset，依然可以正常构建仿真环境。

这是因为基本几何体可以直接通过 type 和 size 等属性定义，不需要额外的资产声明。

例如：

```xml
<geom type="sphere" size="0.1"/>
```

但是，如果希望使用外部三维模型、纹理或者材质，就通常需要先在 asset 中进行声明。

## 5. Asset 支持哪些资源

MuJoCo 中常见的资产类型包括：

| 资产元素     | 英文名称         | 主要用途     |
| -------- | ------------ | -------- |
| mesh     | Mesh         | 三维网格模型   |
| texture  | Texture      | 图像纹理     |
| material | Material     | 表面材质     |
| hfield   | Height Field | 高度场地形    |
| skin     | Skin         | 可变形的视觉表面 |

此外，较新版本的 MuJoCo 还支持其他资产类型，例如 model，用于模型组合与附加。

本阶段主要学习前三种资产：

- Mesh。
- Texture。
- Material。

高度场、蒙皮以及模型组合将在有实际需求时进一步介绍。

### 5.1 Mesh

Mesh 用于描述复杂的三维几何结构。

例如：

```xml
<asset>
    <mesh name="mug_mesh" file="mug.obj"/>
</asset>
```

### 5.2 Texture

Texture 用于描述表面的图像纹理。

例如：

```xml
<asset>
    <texture name="wood_texture"
             type="2d"
             file="wood.png"/>
</asset>
```

### 5.3 Material

Material 用于描述表面的视觉属性。

例如：

```xml
<asset>
    <material name="blue_material"
              rgba="0.2 0.5 0.9 1"/>
</asset>
```

本节只需要理解这些资产的声明方式，具体属性将在后续教程中逐一学习。

## 6. 理解资产声明与资产引用

假设我们拥有一个名为 cube.obj 的三维模型文件。

首先，在 asset 中声明该资源：

```xml
<asset>

    <mesh name="cube_mesh"
          file="assets/cube.obj"/>

</asset>
```

这里包含两个重要属性。

| 属性   | 作用                |
| ---- | ----------------- |
| name | 资产在 MuJoCo 模型中的名称 |
| file | 外部资源文件的路径         |

其中：

```xml
name="cube_mesh"
```

定义的是 MuJoCo 内部使用的资产名称。

而：

```xml
file="assets/cube.obj"
```

定义的是实际资源文件的位置。

完成声明后，我们可以在 worldbody 中引用该资产：

```xml
<worldbody>

    <geom name="cube_object"
          type="mesh"
          mesh="cube_mesh"
          pos="0 0 0.1"/>

</worldbody>
```

这里：

```xml
mesh="cube_mesh"
```

引用的是之前声明的资产名称，而不是 OBJ 文件路径。

因此，完整的资源引用关系为：

```mermaid
flowchart LR
    A["assets/cube.obj"] --> B["mesh asset: cube_mesh"]
    B --> C["geom: cube_object"]
```

需要区分三个不同的名称：

| 名称          | 含义           |
| ----------- | ------------ |
| cube.obj    | 外部文件名称       |
| cube_mesh   | Mesh 资产名称    |
| cube_object | 场景中的 Geom 名称 |

它们不需要相同。

## 7. 资产与场景实例的区别

假设我们需要在仿真场景中放置三个完全相同的积木。

我们不需要创建三个独立的 OBJ 文件，也不需要重复声明三份相同的 Mesh 资产。

只需要声明一次：

```xml
<asset>

    <mesh name="cube_mesh"
          file="assets/cube.obj"/>

</asset>
```

然后创建三个引用该资产的 geom：

```xml
<worldbody>

    <geom name="cube_1"
          type="mesh"
          mesh="cube_mesh"
          pos="-0.3 0 0.1"
          rgba="1 0.2 0.2 1"/>

    <geom name="cube_2"
          type="mesh"
          mesh="cube_mesh"
          pos="0 0 0.1"
          rgba="0.2 0.8 0.3 1"/>

    <geom name="cube_3"
          type="mesh"
          mesh="cube_mesh"
          pos="0.3 0 0.1"
          rgba="0.2 0.5 0.9 1"/>

</worldbody>
```

三个 geom 共享同一个 Mesh 资产，但是分别具有自己的：

- 名称。
- 空间位置。
- 空间朝向。
- 颜色。
- 碰撞属性。
- 所属刚体。

这种方式称为资产复用。

```mermaid
flowchart TD
    A[cube.obj] --> B[cube_mesh]
    B --> C[cube_1]
    B --> D[cube_2]
    B --> E[cube_3]
    C --> F[独立位置与颜色]
    D --> G[独立位置与颜色]
    E --> H[独立位置与颜色]
```

从程序设计角度来看，可以将 Asset 类比为共享资源，将 Geom 类比为引用资源的场景实例。

但 Asset 并不是面向对象编程中的类，Geom 也不是通过类继承创建的对象，这里仅用于帮助理解资源复用关系。

## 8. 完整实验：声明并复用一个外部资产

为了避免本节依赖第三方模型下载，我们直接创建一个最简单的 OBJ 文件。

这个实验的重点不是学习 OBJ 建模，而是验证 Asset 的声明和引用机制。

### 8.1 创建工程目录

```text
mjcf_026/
├── assets/
│   └── cube.obj
├── scene.xml
└── main.py
```

### 8.2 创建 cube.obj

在 assets 目录下创建 cube.obj：

```obj
# A cube with side length 0.2 m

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

其中：

- v 表示顶点（Vertex）。
- f 表示面（Face）。

该文件使用 8 个顶点和 12 个三角形面描述一个边长为 0.2 m 的立方体。

关于 Mesh 的数据结构，我们将在 MJCF-027 中详细学习。

### 8.3 创建 scene.xml

```xml
<mujoco model="asset_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <!-- MJCF-026：声明资产 -->
    <asset>

        <mesh name="cube_mesh"
              file="assets/cube.obj"/>

    </asset>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <!-- 第一个资产实例 -->
        <geom name="cube_1"
              type="mesh"
              mesh="cube_mesh"
              pos="-0.3 0 0.1"
              rgba="0.9 0.2 0.2 1"/>

        <!-- 第二个资产实例 -->
        <geom name="cube_2"
              type="mesh"
              mesh="cube_mesh"
              pos="0 0 0.1"
              rgba="0.2 0.8 0.3 1"/>

        <!-- 第三个资产实例 -->
        <geom name="cube_3"
              type="mesh"
              mesh="cube_mesh"
              pos="0.3 0 0.1"
              euler="0 0 45"
              rgba="0.2 0.5 0.9 1"/>

    </worldbody>

</mujoco>
```

在这个场景中：

- 声明了一个 Mesh 资产。
- 创建了三个引用该资产的 geom。
- 三个 geom 具有不同的颜色和位置。
- 第三个 geom 绕 Z 轴旋转了 45°。

由于三个 geom 都直接定义在 worldbody 中，因此它们是静态物体。

### 8.4 创建 main.py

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

在工程目录下运行：

```bash
python main.py
```

预期可以看到三个不同颜色的立方体排列在地面上。

虽然场景中存在三个立方体，但是它们共享同一个 Mesh 资产。

## 9. 检查资产的复用关系

我们可以通过 MjModel 检查已经加载的资产数量。

在 main.py 中加载模型之后添加：

```python
print("Number of meshes:", model.nmesh)
print("Number of geoms:", model.ngeom)
```

预期输出：

```text
Number of meshes: 1
Number of geoms: 4
```

其中：

- nmesh=1：一个 Mesh 资产。
- ngeom=4：一个地面和三个立方体。

进一步，可以通过 geom_dataid 查看每个 geom 引用的几何资源编号。

```python
for i in range(model.ngeom):

    name = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_GEOM,
        i
    )

    print(
        name,
        model.geom_dataid[i]
    )
```

预期输出：

```text
floor -1
cube_1 0
cube_2 0
cube_3 0
```

对于本节中的 Mesh 类型 geom，geom_dataid 表示其引用的 Mesh 资产编号。

三个立方体都引用编号为 0 的 Mesh 资产。

地面不依赖外部几何数据，因此对应的编号为 -1。

对于其他类型的 geom，geom_dataid 也可能表示其他几何资源，例如高度场，并不总是 Mesh 编号。

## 10. 外部资产的路径管理

随着仿真环境变得复杂，我们可能需要管理大量的资源文件。

例如：

```text
robot_scene/
├── scene.xml
├── main.py
└── assets/
    ├── meshes/
    │   ├── mug.obj
    │   ├── bottle.obj
    │   └── table.obj
    └── textures/
        ├── wood.png
        └── ceramic.png
```

### 10.1 直接使用相对路径

最直接的方法是在 file 中指定相对路径：

```xml
<asset>

    <mesh name="mug_mesh"
          file="assets/meshes/mug.obj"/>

    <mesh name="bottle_mesh"
          file="assets/meshes/bottle.obj"/>

    <texture name="wood_texture"
             type="2d"
             file="assets/textures/wood.png"/>

</asset>
```

对于本节使用 from_xml_path 加载单个 MJCF 文件的情况，这些相对资产路径通常以主 MJCF 文件所在目录为基准。

### 10.2 使用 assetdir

如果所有资产都存放在统一的 assets 目录下，可以使用 compiler 的 assetdir 属性：

```xml
<compiler assetdir="assets"/>
```

然后将资产声明简化为：

```xml
<asset>

    <mesh name="mug_mesh"
          file="meshes/mug.obj"/>

    <mesh name="bottle_mesh"
          file="meshes/bottle.obj"/>

    <texture name="wood_texture"
             type="2d"
             file="textures/wood.png"/>

</asset>
```

完整结构如下：

```xml
<mujoco model="robot_scene">

    <compiler assetdir="assets"/>

    <asset>

        <mesh name="mug_mesh"
              file="meshes/mug.obj"/>

    </asset>

    <worldbody>

        <geom type="mesh"
              mesh="mug_mesh"/>

    </worldbody>

</mujoco>
```

assetdir 用于统一设置 Mesh 和 Texture 等相关资源的默认目录。

### 10.3 分别设置 Mesh 与 Texture 路径

MuJoCo 还支持：

```xml
<compiler meshdir="assets/meshes"
          texturedir="assets/textures"/>
```

此时，可以进一步简化资源声明：

```xml
<asset>

    <mesh name="mug_mesh"
          file="mug.obj"/>

    <texture name="wood_texture"
             type="2d"
             file="wood.png"/>

</asset>
```

| 属性         | 作用              |
| ---------- | --------------- |
| assetdir   | 统一设置相关资产目录      |
| meshdir    | 设置 Mesh 文件目录    |
| texturedir | 设置 Texture 文件目录 |

如果同时指定 assetdir 和更具体的 meshdir、texturedir，则具体目录设置优先。

在本节中，只需要掌握基本的相对路径管理方式。

compiler 的其他编译配置将在 MJCF-037 中系统介绍。

## 11. Asset 在模型加载过程中的作用

当我们执行：

```python
model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)
```

MuJoCo 不仅需要读取 scene.xml，还需要处理其中声明的资产资源。

可以将模型加载过程简化为：

```mermaid
flowchart TD
    A[读取 MJCF 文件] --> B[解析 XML 元素]
    B --> C[读取 Asset 声明]
    C --> D[加载外部资源文件]
    D --> E[处理资源引用关系]
    E --> F[编译仿真模型]
    F --> G[MjModel]
    G --> H[MjData]
    G --> I[物理仿真与渲染]
```

因此，如果外部资源文件不存在，即使 XML 本身的语法完全正确，模型也可能无法成功加载。

同样，如果 geom 引用了不存在的资产名称，也会导致模型编译失败。

Asset 的声明和资源引用关系通常在模型编译阶段建立，而不是在每一次 mj_step 时重新读取资源文件。

## 12. 面向机器人仿真的资产库设计

在实际机器人研究中，我们通常不会将所有资源文件直接放在同一个目录下。

一种更合理的组织方式是根据资产类别进行管理：

```text
simulation/
├── scenes/
│   ├── tabletop.xml
│   └── manipulation.xml
│
├── assets/
│   ├── robots/
│   │   ├── franka/
│   │   └── piper/
│   │
│   ├── objects/
│   │   ├── mug/
│   │   ├── bottle/
│   │   └── bowl/
│   │
│   ├── furniture/
│   │   ├── table/
│   │   └── shelf/
│   │
│   └── textures/
│       ├── wood/
│       └── metal/
│
└── scripts/
    └── main.py
```

对于单个操作物体，还可以进一步组织为：

```text
mug/
├── visual/
│   └── mug.obj
├── collision/
│   ├── part_001.obj
│   └── part_002.obj
├── textures/
│   └── ceramic.png
├── physics.yaml
├── keypoints.json
└── mug.xml
```

其中：

| 资源                 | 作用      |
| ------------------ | ------- |
| Visual Mesh        | 描述视觉外观  |
| Collision Mesh     | 描述碰撞结构  |
| Texture            | 描述表面纹理  |
| Physics Parameters | 保存物理属性  |
| Keypoints          | 保存语义关键点 |
| MJCF               | 组织并引用资源 |

physics.yaml 和 keypoints.json 属于我们自行设计的资产管理文件，并不是 MuJoCo 的原生 asset 类型。

它们需要通过额外的程序读取，并转换为对应的 MJCF 元素或运行时数据。

这种资产组织方式能够将三维重建、物理建模和语义标注等不同工作解耦。

例如，当我们获得一个更加精确的马克杯视觉模型时，可以仅替换 Visual Mesh，而保留已经验证过的碰撞结构和语义关键点。

前提是新旧模型具有一致的尺度与局部坐标系。

## 13. 动手实验

### 实验一：只声明资产，不引用资产

保留：

```xml
<asset>
    <mesh name="cube_mesh"
          file="assets/cube.obj"/>
</asset>
```

删除三个立方体对应的 geom，仅保留地面。

重新运行仿真。

观察场景中是否还存在立方体。

这个实验用于验证：

资产声明本身不会自动创建场景中的物体。

### 实验二：增加一个资产实例

在 worldbody 中添加：

```xml
<geom name="cube_4"
      type="mesh"
      mesh="cube_mesh"
      pos="0 0.3 0.1"
      rgba="1 0.8 0.2 1"/>
```

重新运行程序，检查：

```python
print(model.nmesh)
print(model.ngeom)
```

预期：

```text
1
5
```

思考为什么增加了一个场景对象，但是 Mesh 资产数量没有增加。

### 实验三：修改资产名称

将：

```xml
<mesh name="cube_mesh"
      file="assets/cube.obj"/>
```

修改为：

```xml
<mesh name="new_cube_mesh"
      file="assets/cube.obj"/>
```

但是保持 geom 中的引用不变：

```xml
mesh="cube_mesh"
```

重新运行程序，观察模型加载错误。

然后将所有 geom 的引用修改为：

```xml
mesh="new_cube_mesh"
```

再次运行。

### 实验四：修改资源路径

将：

```xml
file="assets/cube.obj"
```

修改为一个不存在的文件路径。

观察 MuJoCo 的错误提示。

通过这个实验，学习区分资源文件不存在与资产名称引用错误这两类问题。

### 实验五：使用 assetdir

在 scene.xml 中添加：

```xml
<compiler assetdir="assets"/>
```

将 Mesh 声明修改为：

```xml
<mesh name="cube_mesh"
      file="cube.obj"/>
```

重新运行仿真，验证场景是否保持一致。

### 实验六：将静态资产实例变为动态物体

将其中一个立方体修改为：

```xml
<body name="dynamic_cube"
      pos="0 0.3 0.5">

    <freejoint/>

    <geom name="dynamic_cube_geom"
          type="mesh"
          mesh="cube_mesh"
          mass="0.5"
          rgba="0.9 0.6 0.2 1"/>

</body>
```

观察该立方体在重力作用下的运动。

理解 Asset 只负责提供几何资源，而物体是否具有运动自由度仍然由 body 和 joint 决定。

## 14. 常见问题

### asset 是必须存在的吗？

不是。

如果仿真场景只使用基本几何体，就可以不定义 asset。

### Asset 必须来自外部文件吗？

不是。

例如，Material 可以直接通过 MJCF 参数定义，Texture 也可以通过内置规则生成。

### 声明了 Mesh，为什么 Viewer 中没有显示物体？

因为 Mesh 资产本身不是场景实例。

需要通过 geom 引用该 Mesh，才能将其放置在仿真世界中。

### 一个 Mesh 能否被多个 geom 使用？

可以。

这是 Asset 资源复用机制的重要用途。

### 共享 Mesh 的两个物体可以具有不同质量吗？

可以。

Mesh 描述共享的几何资源，而质量和惯性属于具体刚体的物理属性。

### Asset 能否直接定义物体的位置？

场景实例的位置通常通过 body 或 geom 的 pos 属性定义。

某些资产具有自己的几何变换参数，但这些参数用于处理资产本身，不等同于场景实例的世界位置。

### 可以直接修改 OBJ 文件并让运行中的仿真自动更新吗？

通常不可以。

外部资源在模型加载和编译时被读取。修改文件之后，需要重新加载或重新编译模型。

### 导入 Mesh 后，是否自动具有准确的碰撞结构？

不一定。

复杂非凸 Mesh 在常规碰撞处理中可能使用凸包近似。

因此，对于马克杯、碗等具有内部空间的物体，仍然需要根据任务需求设计合适的碰撞代理。

## 15. 本节总结

本节新增的核心知识为：

```xml
<asset>
    ...
</asset>
```

Asset 的使用可以概括为两个步骤。

第一步：声明资源。

```xml
<asset>

    <mesh name="object_mesh"
          file="assets/object.obj"/>

</asset>
```

第二步：引用资源。

```xml
<geom type="mesh"
      mesh="object_mesh"/>
```

资产管理涉及三个不同层次：

| 层次             | 作用         |
| -------------- | ---------- |
| Resource File  | 保存原始资源数据   |
| Asset          | 声明并管理资源    |
| Scene Instance | 在仿真世界中使用资源 |

至此，我们已经建立了 MuJoCo 场景建模中的两个基本体系：

- 使用 worldbody、body 和 geom 组织仿真世界。
- 使用 asset 管理仿真世界所依赖的资源。

两者相互配合，使得复杂仿真场景可以通过模块化和资源复用的方式进行构建。

## 16. 掌握标准

- [ ] 理解 Asset 的基本概念。
- [ ] 掌握 asset 元素的基本结构。
- [ ] 理解资产声明与场景实例之间的区别。
- [ ] 能够通过名称引用 Mesh 资产。
- [ ] 能够让多个 geom 共享同一个资产。
- [ ] 理解资产名称与文件路径之间的区别。
- [ ] 能够使用相对路径管理外部资源。
- [ ] 理解 assetdir、meshdir 和 texturedir 的作用。
- [ ] 能够排查基本的资产加载错误。
- [ ] 能够设计简单的机器人仿真资产目录。

## 17. 参考资料

- [MuJoCo XML Reference — Asset](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset)
- [MuJoCo XML Reference — Mesh](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-mesh)
- [MuJoCo XML Reference — Compiler](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)

## 18. 后续知识

本节主要解决了一个问题：如何在 MuJoCo 中声明、管理和引用外部资源。

接下来，我们将深入学习最重要的一类外部资产——Mesh。

包括：

- 什么是三维网格模型。
- 顶点、边和面之间的关系。
- OBJ、STL、PLY、GLB 等文件格式的区别。
- MuJoCo 原生支持哪些 Mesh 格式。
- 如何将三维重建模型导入 MuJoCo。
- Mesh 坐标系与刚体坐标系之间的关系。
- Mesh 的视觉渲染与碰撞计算。

下一节：MJCF-027：导入三维网格模型（Mesh）。
