# MJCF-P006：构建真实桌面操作场景（Tabletop Scene）

<!--
知识资产登记
- 知识编号：MJCF-P006
- 知识名称：构建真实桌面操作场景
- 英文名称：Tabletop Scene
- 知识层级：L2 组合知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-P001、MJCF-P005、MJCF-026～MJCF-033
- 新增核心元素：无
- 复用元素：asset、mesh、texture、material、body、geom、freejoint、light、camera、visual
- 核心概念：场景组织、资产复用、物理属性配置、视觉场景建模
- 示例文件：scene.xml、main.py、assets/cube.obj
- 预计学习时间：25～30 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们分别学习了几何结构、物理属性、外部资产、纹理、材质、光源和相机的定义方法。

这些知识单独来看都比较简单，而一个完整的机器人仿真环境，实际上就是这些基础知识的组合。

本节不再引入新的核心元素，而是通过构建一个完整的桌面操作场景，学习如何将已经掌握的知识组织起来。

## 1. 学习目标

- 能够独立规划桌面操作场景。
- 能够组合几何结构与物理属性。
- 能够复用外部三维模型。
- 能够配置材质、纹理、光源和相机。
- 能够构建具有基本物理交互能力的仿真环境。

## 2. 场景设计

本节构建一个简化的室内桌面操作环境，包括：

| 场景元素 | 规格 |
|---|---|
| 地面 | 灰色棋盘格纹理 |
| 桌子 | 160 × 80 × 74 cm |
| 木块 | 边长 6 cm，质量 120 g |
| 球体 | 直径 8 cm，质量 80 g |
| 圆柱体 | 直径 6 cm，高 12 cm，质量 150 g |
| 光源 | 主光源、辅助光源 |
| 相机 | 俯视、正面、斜视相机 |

其中，桌子和地面为静态物体，桌面上的三个操作物体为动态刚体。

世界坐标系约定：

- X 轴：桌面长度方向。
- Y 轴：桌面宽度方向。
- Z 轴：竖直向上。
- 原点：桌面中心正下方的地面。

因此，桌面中心的世界坐标为：

$$
\mathbf{p}_{table}=(0,0,0.74)
$$

## 3. 工程目录

```text
mjcf_p006/
├── assets/
│   └── cube.obj
├── scene.xml
└── main.py
```

其中，cube.obj 复用 MJCF-026 中创建的立方体模型。

该模型的原始边长为 0.2 m，因此需要通过 mesh 的 scale 属性将其缩放为边长 0.06 m 的木块。

$$
s=\frac{0.06}{0.2}=0.3
$$

## 4. 构建完整的 MJCF 场景

创建 scene.xml：

```xml
<mujoco model="tabletop_scene">

    <compiler angle="degree"/>

    <!-- MJCF-002：全局物理参数 -->
    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <!-- MJCF-033：全局视觉属性 -->
    <visual>
        <global offwidth="1280"
                offheight="720"
                azimuth="135"
                elevation="-25"/>

        <quality shadowsize="2048"
                 offsamples="4"/>

        <headlight active="0"/>

        <map znear="0.01"
             zfar="50"/>
    </visual>

    <!-- 外部资产与视觉资源 -->
    <asset>

        <!-- MJCF-027、028：网格与尺度 -->
        <mesh name="block_mesh"
              file="assets/cube.obj"
              scale="0.3 0.3 0.3"/>

        <!-- MJCF-029：纹理 -->
        <texture name="floor_texture"
                 type="2d"
                 builtin="checker"
                 rgb1="0.25 0.25 0.25"
                 rgb2="0.35 0.35 0.35"
                 width="512"
                 height="512"/>

        <!-- MJCF-030：材质 -->
        <material name="floor_material"
                  texture="floor_texture"
                  texrepeat="2 2"
                  texuniform="true"
                  reflectance="0"/>

        <material name="table_material"
                  rgba="0.65 0.48 0.32 1"
                  specular="0.1"
                  shininess="0.2"/>

        <material name="block_material"
                  rgba="0.8 0.25 0.2 1"
                  specular="0.1"/>

        <material name="ball_material"
                  rgba="0.2 0.5 0.8 1"
                  specular="0.3"/>

        <material name="cylinder_material"
                  rgba="0.25 0.65 0.35 1"
                  specular="0.2"/>

    </asset>

    <worldbody>

        <!-- MJCF-031：主光源 -->
        <light name="key_light"
               directional="true"
               pos="-1 -1 3"
               dir="1 1 -2.26"
               ambient="0.15 0.15 0.15"
               diffuse="0.65 0.65 0.65"
               specular="0.2 0.2 0.2"
               castshadow="true"/>

        <!-- 辅助光源 -->
        <light name="fill_light"
               directional="true"
               pos="1 1 2"
               dir="-1 -1 -1.26"
               diffuse="0.2 0.2 0.2"
               specular="0 0 0"
               castshadow="false"/>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="3 3 0.1"
              material="floor_material"
              friction="0.8 0.005 0.0001"/>

        <!-- 静态桌子 -->
        <body name="table"
              pos="0 0 0.74">

            <!-- 桌面 -->
            <geom name="tabletop"
                  type="box"
                  size="0.8 0.4 0.02"
                  pos="0 0 -0.02"
                  material="table_material"
                  friction="0.6 0.005 0.0001"/>

            <!-- 四条桌腿 -->
            <geom name="leg_1"
                  type="box"
                  size="0.025 0.025 0.35"
                  pos="0.72 0.32 -0.39"
                  material="table_material"/>

            <geom name="leg_2"
                  type="box"
                  size="0.025 0.025 0.35"
                  pos="0.72 -0.32 -0.39"
                  material="table_material"/>

            <geom name="leg_3"
                  type="box"
                  size="0.025 0.025 0.35"
                  pos="-0.72 0.32 -0.39"
                  material="table_material"/>

            <geom name="leg_4"
                  type="box"
                  size="0.025 0.025 0.35"
                  pos="-0.72 -0.32 -0.39"
                  material="table_material"/>

        </body>

        <!-- 动态木块 -->
        <body name="block"
              pos="-0.35 0 0.85">

            <freejoint name="block_joint"/>

            <!-- MJCF-025：视觉体 -->
            <geom name="block_visual"
                  type="mesh"
                  mesh="block_mesh"
                  material="block_material"
                  group="1"
                  contype="0"
                  conaffinity="0"
                  mass="0"/>

            <!-- MJCF-025：碰撞体 -->
            <geom name="block_collision"
                  type="box"
                  size="0.03 0.03 0.03"
                  group="2"
                  rgba="1 0.5 0.1 0.4"
                  mass="0.12"
                  friction="0.6 0.005 0.0001"/>

        </body>

        <!-- 动态球体 -->
        <body name="ball"
              pos="0 0 0.85">

            <freejoint name="ball_joint"/>

            <geom name="ball_geom"
                  type="sphere"
                  size="0.04"
                  material="ball_material"
                  mass="0.08"
                  friction="0.5 0.005 0.0001"/>

        </body>

        <!-- 动态圆柱体 -->
        <body name="cylinder"
              pos="0.35 0 0.9">

            <freejoint name="cylinder_joint"/>

            <geom name="cylinder_geom"
                  type="cylinder"
                  size="0.03 0.06"
                  material="cylinder_material"
                  mass="0.15"
                  friction="0.6 0.005 0.0001"/>

        </body>

        <!-- MJCF-032：俯视相机 -->
        <camera name="top_camera"
                pos="0 0 2.5"
                quat="1 0 0 0"
                fovy="45"/>

        <!-- 正面相机 -->
        <camera name="front_camera"
                pos="0 -2 1"
                euler="90 0 0"
                fovy="45"/>

        <!-- 斜视相机 -->
        <camera name="oblique_camera"
                pos="0 -1.5 2.24"
                euler="45 0 0"
                fovy="45"/>

    </worldbody>

</mujoco>
```

## 5. 启动仿真环境

创建 main.py。

这里直接复用 CORE-P001 中构建的交互式仿真程序。

```python
import time
import mujoco
import mujoco.viewer

# CORE-002：加载模型
model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-007：启动 Passive Viewer
with mujoco.viewer.launch_passive(
    model, data
) as viewer:

    # 隐藏碰撞体，显示视觉体
    with viewer.lock():

        viewer.opt.geomgroup[0] = 1
        viewer.opt.geomgroup[1] = 1
        viewer.opt.geomgroup[2] = 0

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

运行：

```bash
python main.py
```

macOS 用户使用 Passive Viewer 时，通常需要通过以下命令启动：

```bash
mjpython main.py
```

预期可以观察到三个操作物体在重力作用下落到桌面，并逐渐稳定。

## 6. 理解场景的组织结构

虽然完整的 MJCF 文件比较长，但是其结构可以拆解为几个已经学习过的知识模块。

```mermaid
flowchart TD
    A[Tabletop Scene] --> B[Option]
    A --> C[Visual]
    A --> D[Asset]
    A --> E[Worldbody]

    D --> F[Mesh]
    D --> G[Texture]
    D --> H[Material]

    E --> I[Light]
    E --> J[Camera]
    E --> K[Static Geometry]
    E --> L[Dynamic Body]

    L --> M[Freejoint]
    L --> N[Visual Geometry]
    L --> O[Collision Geometry]
```

各模块的职责如下：

| 模块 | 负责内容 |
|---|---|
| option | 物理仿真参数 |
| visual | 全局视觉配置 |
| asset | 可复用的外部资源 |
| worldbody | 场景空间结构 |
| body | 刚体及其局部坐标系 |
| geom | 视觉与碰撞几何 |
| light | 场景照明 |
| camera | 场景观察视角 |

复杂的场景并不意味着需要学习大量新的语法，而是需要合理组织已经掌握的基础元素。

## 7. 验证场景的物理属性

可以通过以下代码检查三个动态物体的质量。

```python
for name in ["block", "ball", "cylinder"]:

    mass = model.body(name).mass[0]

    print(name, mass)
```

预期输出：

```text
block 0.12
ball 0.08
cylinder 0.15
```

同时，可以检查模型的基本结构。

```python
print("Bodies:", model.nbody)
print("Geometries:", model.ngeom)
print("Joints:", model.njnt)
print("Cameras:", model.ncam)
print("Lights:", model.nlight)
print("nq:", model.nq)
print("nv:", model.nv)
```

预期结果：

| 属性 | 数值 |
|---|---:|
| nbody | 5 |
| ngeom | 10 |
| njnt | 3 |
| ncam | 3 |
| nlight | 2 |
| nq | 21 |
| nv | 18 |

其中，nbody 包含世界刚体。

三个动态物体均使用自由关节，每个自由关节具有 7 个位置状态分量和 6 个速度状态分量。

## 8. 动手实验

### 实验一：修改桌面尺寸

将桌面长度从 160 cm 修改为 180 cm。

注意同时调整桌腿的位置，使桌子的整体结构保持合理。

### 实验二：检查视觉体与碰撞体

将 main.py 中的配置修改为：

```python
viewer.opt.geomgroup[1] = 0
viewer.opt.geomgroup[2] = 1
```

观察木块的碰撞几何。

比较视觉模型与碰撞模型的尺寸是否一致。

### 实验三：调整场景光照

分别修改主光源的：

```xml
diffuse="0.4 0.4 0.4"
```

```xml
diffuse="0.8 0.8 0.8"
```

观察场景亮度和物体表面的变化。

### 实验四：切换相机

在 Viewer 中分别选择：

- top_camera
- front_camera
- oblique_camera

观察同一个场景在不同视角下的视觉表现。

### 实验五：添加新的操作物体

尝试在桌面上添加一个新的动态物体，并独立完成以下配置：

- 几何形状与尺寸。
- 初始位置与朝向。
- 质量与摩擦属性。
- 自由关节。
- 视觉材质。

## 9. 本节总结

通过本节实践，我们已经具备了构建一个完整桌面仿真环境的基础能力。

场景构建过程可以概括为：

1. 确定场景尺寸与坐标系。
2. 创建静态环境。
3. 加载外部资产。
4. 创建动态操作物体。
5. 配置物理属性。
6. 配置材质与纹理。
7. 配置光源与相机。
8. 配置全局视觉属性。
9. 启动仿真并验证结果。

这些步骤可以作为后续构建其他 MuJoCo 仿真场景的通用流程。

## 10. 掌握标准

- [ ] 能够独立规划场景尺寸与坐标系。
- [ ] 能够构建静态桌面环境。
- [ ] 能够添加具有物理属性的动态物体。
- [ ] 能够加载和缩放外部三维模型。
- [ ] 能够分离视觉体与碰撞体。
- [ ] 能够配置纹理、材质、光源和相机。
- [ ] 能够启动完整的交互式仿真程序。
- [ ] 能够独立修改和扩展场景。

## 11. 参考资料

- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo XML Reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)

## 12. 后续知识

目前，我们已经能够构建较为完整的仿真场景。

但是，随着场景中的物体数量增加，MJCF 文件会越来越长，并且会出现大量重复的属性配置。

因此，接下来将学习如何通过默认属性、类别继承和文件拆分，实现更加简洁、模块化的场景建模。

下一节：MJCF-034：定义默认属性（Default）。
