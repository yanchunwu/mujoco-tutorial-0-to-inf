# MJCF-020：定义物体的质量（Mass）

<!--
知识资产登记
- 知识编号：MJCF-020
- 知识名称：定义物体的质量
- 英文名称：Mass
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-006、MJCF-009、MJCF-010、MJCF-011
- 核心属性：mass
- 复用属性：geom、body、size、freejoint
- 核心概念：质量、惯性、重力、质量分布、刚体质量推断
- 示例文件：scene.xml、main.py、test_mass.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们已经能够构建具有完整几何结构和运动结构的仿真物体，甚至能够构建双关节机械臂。

但是，两个外观、尺寸完全相同的物体，其物理行为可能完全不同。

例如，一个塑料杯和一个金属杯，即使具有相同的几何结构，机器人抓取和移动它们时所需要施加的力也可能不同。

这是因为几何结构描述的是物体的空间形态，而质量描述的是物体的一项基本物理属性。

从本节开始，我们将逐步为仿真物体赋予更加准确的物理属性，使仿真环境从几何建模进一步走向物理建模。

## 1. 学习目标

- 理解质量的物理含义。
- 掌握 `mass` 属性的基本使用方法。
- 理解几何体质量与刚体质量之间的关系。
- 理解质量如何影响物体的动力学行为。
- 能够读取并验证 MuJoCo 中的刚体质量。
- 能够根据真实物体的质量构建仿真模型。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 定义质量属性的载体 |
| MJCF-006 | 定义几何物体的尺寸 | 理解几何体积 |
| MJCF-009 | 创建刚体 | 理解质量所属的物理实体 |
| MJCF-010 | 理解刚体与几何体的关系 | 理解刚体质量推断 |
| MJCF-011 | 创建自由关节 | 观察不同质量物体的运动 |
| CORE-005 | 推进物理仿真 | 验证动力学行为 |

## 3. 什么是质量

质量（Mass）是描述物体惯性的一项基本物理量。

在经典力学中，根据牛顿第二定律：

$$
\mathbf{F}=m\mathbf{a}
$$

其中：

- F：物体受到的合力。
- m：物体的质量。
- a：物体的加速度。

进一步可以得到：

$$
\mathbf{a}=\frac{\mathbf{F}}{m}
$$

这意味着，当两个物体受到相同的合力时，质量越大的物体，其加速度越小。

例如，对三个不同质量的物体分别施加 1 N 的水平合力：

| 物体质量 | 合力 | 加速度 |
|---:|---:|---:|
| 0.1 kg | 1 N | 10 m/s² |
| 0.5 kg | 1 N | 2 m/s² |
| 1.0 kg | 1 N | 1 m/s² |

对于机器人操作任务，质量会影响：

- 推动物体所需要的力。
- 抓取物体时需要克服的重力。
- 搬运物体时机械臂的负载。
- 物体受到碰撞后的运动。
- 机器人控制系统的动力学响应。

## 4. 使用 mass 定义质量

在 MJCF 中，可以通过 geom 的 `mass` 属性指定几何体的质量。

基本语法：

```xml
<geom type="sphere"
      size="0.1"
      mass="0.5"/>
```

上述代码定义了一个：

- 半径为 0.1 m 的球体。
- 质量为 0.5 kg 的球体。

MuJoCo 通常采用国际单位制进行建模，因此质量使用 kg 作为单位。

例如：

```xml
mass="0.1"
```

表示 100 g。

```xml
mass="0.25"
```

表示 250 g。

```xml
mass="2.0"
```

表示 2 kg。

需要注意，MuJoCo 不会自动识别克和千克之间的区别。

如果真实物体的质量为 250 g，应当填写：

```xml
mass="0.25"
```

而不是：

```xml
mass="250"
```

## 5. 几何尺寸与质量是不同的属性

考虑以下两个球体：

```xml
<geom name="light_ball"
      type="sphere"
      size="0.1"
      mass="0.1"/>
```

```xml
<geom name="heavy_ball"
      type="sphere"
      size="0.1"
      mass="1.0"/>
```

它们具有完全相同的几何尺寸，但质量相差 10 倍。

| 属性 | light_ball | heavy_ball |
|---|---:|---:|
| 半径 | 0.1 m | 0.1 m |
| 直径 | 0.2 m | 0.2 m |
| 质量 | 0.1 kg | 1.0 kg |

这说明，物体的几何属性与物理属性可以分别定义。

```text
物体模型
├── 几何属性
│   ├── type
│   ├── size
│   ├── pos
│   └── euler / quat
├── 外观属性
│   └── rgba
└── 物理属性
    └── mass
```

在真实物体建模过程中，通常需要分别获取物体的几何尺寸和质量。

## 6. 几何体质量与刚体质量

在 MJCF-010 中，我们已经学习了 body 和 geom 之间的区别。

- body 描述刚体及其运动结构。
- geom 描述附属于刚体的几何形状。

虽然我们可以在 geom 中设置质量，但在运行时，MuJoCo 的刚体动力学主要使用 body 的质量和惯性参数。

### 6.1 一个刚体包含一个几何体

```xml
<body name="ball"
      pos="0 0 1">

    <freejoint/>

    <geom type="sphere"
          size="0.1"
          mass="0.5"/>

</body>
```

在默认惯性推断规则下，该刚体的质量为：

$$
m_{body}=0.5\ \mathrm{kg}
$$

### 6.2 一个刚体包含多个几何体

例如，构建一个简化的锤子：

```xml
<body name="hammer"
      pos="0 0 1">

    <freejoint/>

    <geom name="handle"
          type="box"
          size="0.02 0.02 0.15"
          mass="0.1"/>

    <geom name="head"
          type="box"
          size="0.1 0.04 0.04"
          pos="0 0 0.19"
          mass="0.4"/>

</body>
```

该锤子由两个几何体组成。

| 几何体 | 质量 |
|---|---:|
| handle | 0.1 kg |
| head | 0.4 kg |
| 总质量 | 0.5 kg |

在没有显式定义刚体惯性、且两个 geom 均参与惯性推断的情况下：

$$
\boxed{
m_{body}=\sum_{i=1}^{N}m_i
}
$$

因此：

$$
m_{hammer}=0.1+0.4=0.5\ \mathrm{kg}
$$

需要注意，这里计算的是同一个 body 所包含的几何体质量之和，而不是整个子刚体树的质量之和。

如果后续通过 `inertial` 显式定义刚体质量和惯性，则不再简单地使用上述几何体质量求和规则。

## 7. 不设置 mass 会发生什么

在之前的教程中，我们经常使用以下代码：

```xml
<geom type="box"
      size="0.1 0.1 0.1"/>
```

虽然没有指定质量，但物体依然可以正常参与动力学仿真。

这是因为 MuJoCo 可以根据几何体积和密度推断质量。

基本关系为：

$$
\boxed{
m=\rho V
}
$$

其中：

- m：质量。
- ρ：密度。
- V：体积。

在没有其他配置覆盖时，MuJoCo 的默认 geom 密度为：

$$
\rho=1000\ \mathrm{kg/m^3}
$$

对于上述长方体，其实际尺寸为：

$$
0.2\times0.2\times0.2\ \mathrm{m}
$$

因此：

$$
V=0.008\ \mathrm{m^3}
$$

推断质量为：

$$
m=1000\times0.008=8\ \mathrm{kg}
$$

这也是为什么即使没有显式设置质量，之前构建的动态物体依然具有惯性。

当显式指定 geom 的 `mass` 时，该 geom 的质量推断将使用指定质量，而不是根据 `density` 计算质量。

关于密度的详细使用方法，将在下一节 MJCF-021 中学习。

## 8. 质量与重力的关系

质量和重力不是同一个概念。

质量描述物体的惯性，而重力是物体在重力场中受到的力。

重力可以表示为：

$$
\mathbf{F}_g=m\mathbf{g}
$$

在地球重力环境下：

$$
\mathbf{g}
=
\begin{bmatrix}
0\\
0\\
-9.81
\end{bmatrix}
$$

不同质量的物体受到的重力不同：

| 质量 | 重力大小 |
|---:|---:|
| 0.1 kg | 0.981 N |
| 0.5 kg | 4.905 N |
| 1.0 kg | 9.810 N |
| 2.0 kg | 19.620 N |

但是，根据牛顿第二定律：

$$
m\mathbf{a}=m\mathbf{g}
$$

消去质量：

$$
\boxed{
\mathbf{a}=\mathbf{g}
}
$$

因此，在没有空气阻力和其他外力的理想自由落体过程中，不同质量的物体具有相同的重力加速度。

质量更大的物体并不会仅仅因为质量更大而下落得更快。

## 9. 完整实验：构建三个不同质量的球体

### 9.1 创建工程目录

```text
mjcf_020/
├── scene.xml
├── main.py
└── test_mass.py
```

### 9.2 编写 scene.xml

```xml
<mujoco model="mass_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 轻质量球体 -->
        <body name="light_ball"
              pos="-0.4 0 1">

            <freejoint/>

            <geom name="light_ball_geom"
                  type="sphere"
                  size="0.1"
                  mass="0.1"
                  rgba="0.9 0.2 0.2 1"/>

        </body>

        <!-- 中等质量球体 -->
        <body name="medium_ball"
              pos="0 0 1">

            <freejoint/>

            <geom name="medium_ball_geom"
                  type="sphere"
                  size="0.1"
                  mass="0.5"
                  rgba="0.2 0.8 0.3 1"/>

        </body>

        <!-- 重质量球体 -->
        <body name="heavy_ball"
              pos="0.4 0 1">

            <freejoint/>

            <geom name="heavy_ball_geom"
                  type="sphere"
                  size="0.1"
                  mass="1.0"
                  rgba="0.2 0.5 0.9 1"/>

        </body>

    </worldbody>

</mujoco>
```

三个球体具有相同的半径和初始高度，仅质量和用于区分它们的颜色不同。

### 9.3 编写 main.py

```python
import mujoco
import mujoco.viewer

# CORE-002：加载模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-004：启动 Viewer
mujoco.viewer.launch(model, data)
```

### 9.4 运行程序

```bash
python main.py
```

预期可以观察到：

- 红色球体质量为 0.1 kg。
- 绿色球体质量为 0.5 kg。
- 蓝色球体质量为 1.0 kg。
- 三个球体以相同的重力加速度下落。
- 三个球体基本同时首次接触地面。

接触地面后的运动则还受到接触模型、惯性和数值求解等因素的影响。

## 10. 读取 MuJoCo 中的刚体质量

MJCF 文件描述的是模型配置。

当 MJCF 文件被加载后，MuJoCo 会将相关物理属性编译到 `MjModel` 中。

刚体质量保存在：

```python
model.body_mass
```

创建 `test_mass.py`：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

for body_id in range(model.nbody):

    body_name = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_BODY,
        body_id
    )

    mass = model.body_mass[body_id]

    print(body_name, mass)
```

运行：

```bash
python test_mass.py
```

预期输出：

```text
world 0.0
light_ball 0.1
medium_ball 0.5
heavy_ball 1.0
```

其中，world 是固定的世界刚体，其质量为 0。

也可以通过名称直接读取指定刚体的质量：

```python
print(model.body("light_ball").mass)
```

这里提前使用了模型属性读取和名称索引相关知识，后续将在 STATE 模块中详细学习。

## 11. 实验：对不同质量的物体施加相同的力

自由落体实验中，不同质量的球体具有相同的加速度。

那么，如何更加直观地观察质量对运动的影响？

可以关闭重力，并对三个球体施加相同的水平外力。

### 11.1 理论分析

对三个球体分别沿 Y 轴正方向施加 1 N 的力。

根据：

$$
a=\frac{F}{m}
$$

得到：

| 球体 | 质量 | Y 轴加速度 |
|---|---:|---:|
| 红色球体 | 0.1 kg | 10 m/s² |
| 绿色球体 | 0.5 kg | 2 m/s² |
| 蓝色球体 | 1.0 kg | 1 m/s² |

假设初始速度为零，持续施加外力 0.2 秒。

根据匀加速运动公式：

$$
s=\frac{1}{2}at^2
$$

可以得到理论位移：

| 球体 | 理论位移 |
|---|---:|
| 红色球体 | 0.20 m |
| 绿色球体 | 0.04 m |
| 蓝色球体 | 0.02 m |

### 11.2 编写实验程序

创建 `force_test.py`：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 关闭重力
model.opt.gravity[:] = [0, 0, 0]

body_names = [
    "light_ball",
    "medium_ball",
    "heavy_ball"
]

body_ids = [
    mujoco.mj_name2id(
        model,
        mujoco.mjtObj.mjOBJ_BODY,
        name
    )
    for name in body_names
]

# 更新初始空间状态
mujoco.mj_forward(model, data)

initial_positions = data.xpos[body_ids].copy()

# 对三个刚体施加相同的 Y 轴外力
for body_id in body_ids:

    data.xfrc_applied[body_id, :3] = [
        0, 1, 0
    ]

# 仿真持续 0.2 秒
duration = 0.2

steps = round(
    duration / model.opt.timestep
)

for _ in range(steps):

    mujoco.mj_step(model, data)

# 更新最终空间状态
mujoco.mj_forward(model, data)

final_positions = data.xpos[body_ids].copy()

displacements = (
    final_positions - initial_positions
)

for name, displacement in zip(
    body_names,
    displacements
):

    print(name, displacement)
```

运行：

```bash
python force_test.py
```

预期三个球体沿 Y 轴正方向产生不同的位移。

质量越小，位移越大。

由于 MuJoCo 使用离散时间数值积分，实际结果可能与连续时间理论结果存在小幅差异。

这里使用的 `data.xfrc_applied` 用于对刚体施加外部笛卡尔力和力矩，属于后续动力学模块的知识。本节只将其作为验证质量物理意义的实验工具。

## 12. 质量如何影响质心

对于由多个几何体组成的刚体，质量分布不仅影响总质量，还会影响刚体的质心位置。

质心（Center of Mass，CoM）可以表示为：

$$
\boxed{
\mathbf{c}
=
\frac{\sum_{i=1}^{N}m_i\mathbf{c}_i}
{\sum_{i=1}^{N}m_i}
}
$$

其中：

- mᵢ：第 i 个组成部分的质量。
- cᵢ：第 i 个组成部分的质心。
- c：整个刚体的质心。

假设一个刚体由两个几何体组成：

| 几何体 | 质量 | 局部质心 X 坐标 |
|---|---:|---:|
| geom_1 | 0.1 kg | -0.2 m |
| geom_2 | 0.4 kg | 0.2 m |

整个刚体的质量为：

$$
m=0.1+0.4=0.5\ \mathrm{kg}
$$

质心的 X 坐标为：

$$
c_x=
\frac{0.1(-0.2)+0.4(0.2)}
{0.5}
$$

因此：

$$
\boxed{
c_x=0.12\ \mathrm{m}
}
$$

虽然两个几何体在空间中对称分布，但是由于质量不同，整个刚体的质心偏向质量较大的一侧。

在 MuJoCo 中，可以通过：

```python
model.body_ipos
```

读取刚体惯性坐标系原点相对于刚体坐标系的位置，即局部质心位置。

质心和惯性坐标系将在 MJCF-022 中详细学习。

## 13. 质量为零的几何体

在某些情况下，我们希望一个几何体只用于辅助显示，而不参与刚体质量和惯性的推断。

例如，为一个球体添加红色方向标记：

```xml
<body name="ball"
      pos="0 0 1">

    <freejoint/>

    <geom name="ball_geom"
          type="sphere"
          size="0.1"
          mass="0.5"
          rgba="0.2 0.5 0.9 1"/>

    <geom name="marker"
          type="sphere"
          size="0.02"
          pos="0.1 0 0"
          mass="0"
          contype="0"
          conaffinity="0"
          rgba="1 0 0 1"/>

</body>
```

其中：

```xml
mass="0"
```

表示 marker 不贡献推断质量和惯性。

而：

```xml
contype="0"
conaffinity="0"
```

用于关闭该标记的常规碰撞匹配。

需要特别注意：

**质量为零不等于没有碰撞。**

质量属性和碰撞属性是不同的配置。

如果只是为了定义参考点，更推荐使用之前学习过的 `site`。

另外，不能简单地将具有运动自由度的刚体的所有质量和惯性都设置为零。动态刚体需要满足 MuJoCo 对质量和惯性的有效性要求。

## 14. 实际应用：构建具有真实质量的桌面物体

假设我们希望在机器人仿真环境中构建以下操作物体。

| 物体 | 几何尺寸 | 示例质量 |
|---|---|---:|
| 木块 | 6 × 6 × 6 cm | 120 g |
| 苹果近似模型 | 直径 8 cm | 180 g |
| 饮料罐近似模型 | 直径 6 cm，高 12 cm | 350 g |

可以分别进行建模。

### 14.1 木块

```xml
<body name="wooden_block"
      pos="-0.3 0 0.03">

    <freejoint/>

    <geom type="box"
          size="0.03 0.03 0.03"
          mass="0.12"
          rgba="0.65 0.4 0.2 1"/>

</body>
```

### 14.2 苹果近似模型

```xml
<body name="apple"
      pos="0 0 0.04">

    <freejoint/>

    <geom type="sphere"
          size="0.04"
          mass="0.18"
          rgba="0.9 0.15 0.1 1"/>

</body>
```

### 14.3 饮料罐近似模型

```xml
<body name="drink_can"
      pos="0.3 0 0.06">

    <freejoint/>

    <geom type="cylinder"
          size="0.03 0.06"
          mass="0.35"
          rgba="0.2 0.5 0.9 1"/>

</body>
```

以上代码片段可以添加到包含地面的 worldbody 中。

对于真实物体的 Real-to-Sim 建模，可以采用以下流程：

```text
真实物体
    ↓
测量物体几何尺寸
    ↓
使用电子秤测量质量
    ↓
构建仿真几何模型
    ↓
设置 mass 属性
    ↓
验证仿真物体质量
    ↓
进一步标定质心、惯性和摩擦
```

仅仅还原物体的几何尺寸和视觉外观，并不能保证其动力学行为与真实物体一致。

质量是缩小物理 Sim-to-Real Gap 的基础参数之一。

## 15. 动手实验

### 实验一：改变球体质量

将红色球体的质量从：

```xml
mass="0.1"
```

修改为：

```xml
mass="2.0"
```

分别运行：

```bash
python main.py
python force_test.py
```

观察自由落体和相同外力作用下的运动差异。

### 实验二：删除 mass 属性

删除蓝色球体的：

```xml
mass="1.0"
```

重新运行：

```bash
python test_mass.py
```

球体半径为 0.1 m，根据默认密度计算：

$$
m=\rho\frac{4}{3}\pi r^3
$$

因此：

$$
m\approx4.18879\ \mathrm{kg}
$$

验证 MuJoCo 推断出的质量是否与理论计算一致。

### 实验三：改变尺寸但保持质量不变

将蓝色球体修改为：

```xml
<geom type="sphere"
      size="0.15"
      mass="1.0"/>
```

重新读取刚体质量。

观察以下属性的变化：

- 球体尺寸发生变化。
- 球体质量保持不变。
- 球体的推断惯性发生变化。

这说明质量相同并不意味着物体的旋转动力学行为相同。

### 实验四：构建质量不对称的刚体

```xml
<body name="asymmetric_object"
      pos="0 0 1">

    <freejoint/>

    <geom type="sphere"
          size="0.08"
          pos="-0.2 0 0"
          mass="0.1"
          rgba="1 0 0 1"/>

    <geom type="sphere"
          size="0.08"
          pos="0.2 0 0"
          mass="0.4"
          rgba="0 0 1 1"/>

    <site name="body_origin"
          pos="0 0 0"
          size="0.015"
          rgba="1 1 0 1"/>

    <site name="expected_com"
          pos="0.12 0 0"
          size="0.015"
          rgba="0 1 0 1"/>

</body>
```

该模型虽然由两个不相连的球体组成，但它们属于同一个刚体，因此相对位置保持不变。

读取该刚体的质量和局部质心：

```python
print(model.body("asymmetric_object").mass)
print(model.body("asymmetric_object").ipos)
```

预期质量为 0.5 kg，局部质心坐标为：

```text
[0.12, 0.0, 0.0]
```

### 实验五：测量真实物体

选择三个日常物体：

- 马克杯。
- 矿泉水瓶。
- 木块。

使用电子秤测量它们的质量，并使用尺子测量其几何尺寸。

分别构建对应的 MuJoCo 模型。

最后通过 `model.body_mass` 验证仿真质量是否与真实测量结果一致。

## 16. 常见问题

### mass 应该定义在 body 还是 geom 中？

本节使用的是 geom 的 `mass` 属性。

如果需要直接定义刚体的质量、质心和惯性，应当使用 body 内部的 `inertial` 元素，而不是直接在 body 标签中添加 mass 属性。

### 质量越大的物体下落越快吗？

不会。在理想自由落体条件下，重力加速度与物体质量无关。

### 为什么没有设置 mass，物体依然具有质量？

因为 MuJoCo 可以根据几何体积和密度推断质量。

### mass 和 density 同时设置时使用哪个？

对于参与惯性推断的 geom，显式指定的 mass 优先于 density。

### mass 为零的 geom 会产生碰撞吗？

可能会。质量和碰撞是独立的属性。

### 修改 size 后，mass 会发生变化吗？

如果显式指定了 mass，修改尺寸不会改变该指定质量。

如果使用密度推断质量，修改尺寸会改变体积，进而改变质量。

### 两个质量相同的物体，其动力学行为一定相同吗？

不一定。物体的质量分布、惯性、几何形状、摩擦和接触条件都可能不同。

### 质量设置得越大，仿真越稳定吗？

不一定。不合理的质量以及过大的质量比例可能增加动力学数值求解的难度。

应当尽量使用符合真实物理条件的质量参数。

## 17. 本节总结

本节新增的核心知识只有一个：

```xml
mass="0.5"
```

它用于显式指定 geom 的质量。

目前，我们已经能够使用以下属性描述一个基础仿真物体：

```xml
<geom name="object"
      type="box"
      size="0.1 0.1 0.1"
      pos="0 0 0"
      rgba="0.2 0.5 0.9 1"
      mass="0.5"/>
```

从知识模块的角度来看：

| 属性 | 描述内容 |
|---|---|
| name | 物体名称 |
| type | 几何类型 |
| size | 几何尺寸 |
| pos | 空间位置 |
| euler / quat | 空间朝向 |
| rgba | 视觉外观 |
| mass | 物理质量 |

至此，我们开始从单纯的几何描述扩展到物理描述。

需要掌握的三个核心物理关系为：

$$
\boxed{\mathbf{F}=m\mathbf{a}}
$$

$$
\boxed{\mathbf{F}_g=m\mathbf{g}}
$$

$$
\boxed{m_{body}=\sum_i m_i}
$$

最后一个关系适用于根据同一刚体内符合条件的 geom 推断刚体质量的情况。

## 18. 掌握标准

- [ ] 理解质量与惯性之间的关系。
- [ ] 能够使用 mass 定义几何体质量。
- [ ] 能够正确进行 g 与 kg 的单位转换。
- [ ] 理解 geom 质量与 body 质量之间的关系。
- [ ] 理解为什么不同质量的物体具有相同的自由落体加速度。
- [ ] 理解相同外力下不同质量物体的运动差异。
- [ ] 能够使用 model.body_mass 读取刚体质量。
- [ ] 理解质量分布对质心的影响。
- [ ] 理解质量为零不等于关闭碰撞。
- [ ] 能够根据真实测量结果设置仿真物体质量。

## 19. 参考资料

- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — inertial](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-inertial)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)

## 20. 后续知识

本节采用 mass 直接指定物体质量。

然而，如果我们希望构建一组由相同材料制成、但具有不同尺寸的物体，逐个指定质量可能并不是最合理的方法。

例如，一个木块的边长增加一倍，其体积将增加到原来的八倍。如果材料保持不变，其质量也应该增加到原来的八倍。

这就需要引入另一个物理属性：密度。

下一节：MJCF-021：定义物体的密度（Density）。