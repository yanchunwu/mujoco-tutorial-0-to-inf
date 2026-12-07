# MJCF-021：定义物体的密度（Density）

<!--
知识资产登记
- 知识编号：MJCF-021
- 知识名称：定义物体的密度
- 英文名称：Density
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-006、MJCF-009、MJCF-010、MJCF-020
- 核心属性：density
- 复用属性：geom、body、size、mass、freejoint
- 核心概念：材料密度、几何体积、质量推断、尺度变化、等效密度
- 示例文件：scene.xml、main.py、test_density.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在上一节中，我们学习了如何通过 `mass` 属性直接指定物体的质量。

然而，在实际机器人仿真环境中，我们可能需要构建大量具有相同材料、不同尺寸的物体。

例如，我们希望生成一组大小不同的木块，用于训练机器人对不同尺寸物体的抓取能力。如果逐个计算并指定每一个木块的质量，建模过程就会变得非常繁琐。

更加合理的方法是指定木块的材料密度，让 MuJoCo 根据几何尺寸自动计算物体质量。

这也是本节需要学习的核心知识：`density`。

## 1. 学习目标

- 理解密度、质量和体积之间的关系。
- 掌握 `density` 属性的基本使用方法。
- 理解 MuJoCo 如何根据几何尺寸推断物体质量。
- 理解 `mass` 与 `density` 之间的优先级关系。
- 能够构建具有不同材料属性的仿真物体。
- 理解物体尺度变化对质量和惯性的影响。
- 为后续物理属性随机化和 Real-to-Sim 建模建立基础。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 定义物体形状 |
| MJCF-006 | 定义几何物体的尺寸 | 计算几何体积 |
| MJCF-009 | 创建刚体 | 定义物理实体 |
| MJCF-010 | 理解刚体与几何体的关系 | 理解质量推断 |
| MJCF-011 | 创建自由关节 | 构建动态物体 |
| MJCF-020 | 定义物体的质量 | 理解密度与质量的关系 |

## 3. 什么是密度

密度（Density）描述单位体积内所包含的质量。

其定义为：

$$
\boxed{\rho=\frac{m}{V}}
$$

其中：

- ρ：密度。
- m：质量。
- V：体积。

在国际单位制中：

| 物理量 | 单位 |
|---|---|
| 质量 | kg |
| 体积 | m³ |
| 密度 | kg/m³ |

根据密度定义，可以进一步得到：

$$
\boxed{m=\rho V}
$$

这意味着，一个均匀物体的质量可以由其材料密度和几何体积共同确定。

例如，两个体积均为 0.001 m³ 的物体：

| 物体 | 密度 | 质量 |
|---|---:|---:|
| 木块 | 600 kg/m³ | 0.6 kg |
| 铝块 | 2700 kg/m³ | 2.7 kg |

虽然两个物体的几何尺寸完全相同，但由于材料密度不同，其质量存在明显差异。

## 4. 使用 density 定义物体密度

在 MJCF 中，可以通过 geom 的 `density` 属性定义物体密度。

基本语法：

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      density="600"/>
```

上述代码定义了一个：

- 长度为 0.1 m 的立方体。
- 宽度为 0.1 m 的立方体。
- 高度为 0.1 m 的立方体。
- 密度为 600 kg/m³ 的物体。

由于 MuJoCo 中 box 的 size 使用半尺寸，因此其实际体积为：

$$
V=0.1\times0.1\times0.1
$$

即：

$$
V=0.001\ \mathrm{m^3}
$$

MuJoCo 推断出的几何体质量为：

$$
m=600\times0.001
$$

因此：

$$
\boxed{m=0.6\ \mathrm{kg}}
$$

如果该 geom 是一个刚体中唯一参与惯性推断的几何体，那么该刚体的质量也为 0.6 kg。

## 5. 常见材料的密度

在构建仿真物体时，可以根据材料类型设置近似密度。

| 材料 | 典型密度（kg/m³） |
|---|---:|
| 泡沫塑料 | 20～100 |
| 软木 | 120～250 |
| 普通木材 | 400～800 |
| 聚丙烯 PP | 900～920 |
| 水 | 1000 |
| ABS 塑料 | 1040～1070 |
| 亚克力 | 1180 |
| 普通玻璃 | 2500 |
| 铝合金 | 2700 |
| 钢 | 7850 |
| 铜 | 8960 |
| 铅 | 11340 |

这些数值属于常见材料的近似参考值，并不是所有具体材料的精确密度。

例如，不同种类木材的密度可能存在很大差异，不同配方的塑料也可能具有不同的密度。

需要注意，MuJoCo 中的 `density` 只是一个数值属性。

设置：

```xml
density="2700"
```

并不会自动让物体具备铝合金的所有物理特性。

物体的颜色、纹理、摩擦系数和接触属性仍然需要分别设置。

## 6. 不同几何体的体积计算

由于 MuJoCo 可以根据几何体积和密度推断质量，因此有必要理解不同几何体的体积计算方法。

### 6.1 球体（Sphere）

```xml
<geom type="sphere"
      size="0.1"
      density="1000"/>
```

其中 size 表示球体半径 r。

球体体积为：

$$
V=\frac{4}{3}\pi r^3
$$

质量为：

$$
m=\rho\frac{4}{3}\pi r^3
$$

代入参数：

$$
m=1000\times\frac{4}{3}\pi(0.1)^3
$$

得到：

$$
\boxed{m\approx4.18879\ \mathrm{kg}}
$$

### 6.2 长方体（Box）

```xml
<geom type="box"
      size="0.1 0.05 0.02"
      density="600"/>
```

设三个半尺寸分别为 a、b、c。

实际尺寸为：

$$
2a,\quad 2b,\quad 2c
$$

因此：

$$
V=8abc
$$

质量为：

$$
m=8\rho abc
$$

代入参数：

$$
m=8\times600\times0.1\times0.05\times0.02
$$

得到：

$$
\boxed{m=0.48\ \mathrm{kg}}
$$

### 6.3 圆柱体（Cylinder）

```xml
<geom type="cylinder"
      size="0.03 0.06"
      density="1000"/>
```

其中：

- 第一个参数为半径 r。
- 第二个参数为半高度 h。

圆柱体实际高度为 2h。

体积为：

$$
V=2\pi r^2h
$$

质量为：

$$
m=2\rho\pi r^2h
$$

代入参数：

$$
\boxed{m\approx0.33929\ \mathrm{kg}}
$$

### 6.4 胶囊体（Capsule）

```xml
<geom type="capsule"
      size="0.03 0.1"
      density="1000"/>
```

胶囊体由一个圆柱体和两个半球组成。

其中：

- r 为半径。
- h 为中间圆柱部分的半长度。

总体积为：

$$
V=2\pi r^2h+\frac{4}{3}\pi r^3
$$

质量为：

$$
m=\rho
\left(
2\pi r^2h+\frac{4}{3}\pi r^3
\right)
$$

代入参数：

$$
\boxed{m\approx0.67858\ \mathrm{kg}}
$$

### 6.5 椭球体（Ellipsoid）

```xml
<geom type="ellipsoid"
      size="0.1 0.05 0.03"
      density="1000"/>
```

设三个半轴长度分别为 a、b、c。

椭球体体积为：

$$
V=\frac{4}{3}\pi abc
$$

质量为：

$$
m=\frac{4}{3}\rho\pi abc
$$

代入参数：

$$
\boxed{m\approx0.62832\ \mathrm{kg}}
$$

### 6.6 体积公式总结

| geom 类型 | size 参数 | 体积公式 |
|---|---|---|
| sphere | r | 4πr³/3 |
| box | a, b, c | 8abc |
| cylinder | r, h | 2πr²h |
| capsule | r, h | 2πr²h + 4πr³/3 |
| ellipsoid | a, b, c | 4πabc/3 |

以上公式针对对应的均匀实心基础几何体。

对于 mesh 等复杂几何体，其质量和惯性推断还涉及网格结构以及相关编译配置，将在后续教程中学习。

## 7. MuJoCo 的默认密度

如果没有显式设置 `mass` 或 `density`，并且没有其他默认配置覆盖，MuJoCo 的 geom 默认密度为：

$$
\boxed{\rho_{default}=1000\ \mathrm{kg/m^3}}
$$

因此：

```xml
<geom type="box"
      size="0.05 0.05 0.05"/>
```

在默认惯性推断条件下，其质量等效于：

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      density="1000"/>
```

该立方体的体积为：

$$
V=0.001\ \mathrm{m^3}
$$

因此质量为：

$$
m=1.0\ \mathrm{kg}
$$

这解释了为什么我们在之前的教程中没有指定物体质量，MuJoCo 依然能够正常进行动力学仿真。

但是，默认密度并不一定符合真实物体的材料属性。

例如，一个相同尺寸的泡沫块，其真实质量可能只有几十克。

因此，在需要进行真实机器人操作研究时，不应当无条件地使用默认密度。

## 8. mass 与 density 的关系

在 MJCF 中，存在两种常见的几何体质量定义方式。

### 8.1 直接指定质量

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      mass="0.6"/>
```

这种方法直接指定质量，不需要根据密度计算。

### 8.2 通过密度推断质量

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      density="600"/>
```

这种方法根据几何体积自动推断质量。

对于当前尺寸，两种方法得到的质量完全相同。

### 8.3 同时设置 mass 和 density

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      mass="0.6"
      density="2700"/>
```

当显式指定 `mass` 时，MuJoCo 使用指定的质量，而不是根据 `density` 推断质量。

因此，该 geom 的质量为：

$$
m=0.6\ \mathrm{kg}
$$

而不是：

$$
m=2.7\ \mathrm{kg}
$$

可以将其理解为以下质量推断逻辑：

```mermaid
flowchart TD
    A[读取 geom 属性] --> B{是否显式指定有效 mass}
    B -->|是| C[使用指定质量]
    B -->|否| D[计算几何体积]
    D --> E[读取 density]
    E --> F[计算质量 m = ρV]
    C --> G[参与刚体惯性推断]
    F --> G
```

该流程针对参与刚体惯性推断的 geom。

如果刚体已经通过 `inertial` 显式指定质量和惯性，默认编译规则下将直接使用刚体惯性参数。

### 8.4 两种方法的适用场景

| 应用场景 | 推荐方式 |
|---|---|
| 已经测量真实物体质量 | mass |
| 已知均匀物体的材料密度 | density |
| 批量生成不同尺寸的同类物体 | density |
| 空心杯子、空瓶等简化模型 | mass 或显式 inertial |
| 根据材料生成仿真资产 | density |
| 精确标定机器人连杆动力学 | inertial |

## 9. 完整实验：构建不同密度的立方体

本节构建三个几何尺寸完全相同，但材料密度不同的立方体。

### 9.1 实验参数

| 物体 | 边长 | 密度 | 理论质量 |
|---|---:|---:|---:|
| 木块 | 0.1 m | 600 kg/m³ | 0.6 kg |
| 铝块 | 0.1 m | 2700 kg/m³ | 2.7 kg |
| 钢块 | 0.1 m | 7850 kg/m³ | 7.85 kg |

### 9.2 创建工程目录

```text
mjcf_021/
├── scene.xml
├── main.py
└── test_density.py
```

### 9.3 编写 scene.xml

```xml
<mujoco model="density_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 木块 -->
        <body name="wood_block"
              pos="-0.3 0 0.5">

            <freejoint/>

            <geom name="wood_geom"
                  type="box"
                  size="0.05 0.05 0.05"
                  density="600"
                  rgba="0.65 0.4 0.2 1"/>

        </body>

        <!-- 铝块 -->
        <body name="aluminum_block"
              pos="0 0 0.5">

            <freejoint/>

            <geom name="aluminum_geom"
                  type="box"
                  size="0.05 0.05 0.05"
                  density="2700"
                  rgba="0.75 0.75 0.8 1"/>

        </body>

        <!-- 钢块 -->
        <body name="steel_block"
              pos="0.3 0 0.5">

            <freejoint/>

            <geom name="steel_geom"
                  type="box"
                  size="0.05 0.05 0.05"
                  density="7850"
                  rgba="0.3 0.35 0.4 1"/>

        </body>

    </worldbody>

</mujoco>
```

这里没有为任何动态 geom 显式指定 mass。

MuJoCo 将根据各自的几何体积和密度推断刚体质量与惯性。

### 9.4 编写 main.py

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

### 9.5 运行程序

```bash
python main.py
```

预期可以观察到三个尺寸相同、颜色不同的立方体。

虽然三个立方体具有不同的质量，但在自由落体阶段，它们具有相同的重力加速度。

因此，仅仅观察自由落体过程，并不能直观地区分它们的密度。

接下来通过读取模型参数验证质量推断结果。

## 10. 验证 MuJoCo 的质量推断

创建 `test_density.py`：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

objects = [
    ("wood_block", 600),
    ("aluminum_block", 2700),
    ("steel_block", 7850)
]

# 立方体实际边长
length = 0.1

# 计算体积
volume = length ** 3

for body_name, density in objects:

    # 理论质量
    expected_mass = density * volume

    # MuJoCo 编译后的刚体质量
    actual_mass = float(
        model.body(body_name).mass[0]
    )

    error = abs(
        expected_mass - actual_mass
    )

    print("Object:", body_name)
    print("Density:", density)
    print("Expected mass:", expected_mass)
    print("Actual mass:", actual_mass)
    print("Error:", error)
    print("-" * 40)

    assert error < 1e-8
```

运行：

```bash
python test_density.py
```

预期结果：

```text
Object: wood_block
Density: 600
Expected mass: 0.6
Actual mass: 0.6

Object: aluminum_block
Density: 2700
Expected mass: 2.7
Actual mass: 2.7

Object: steel_block
Density: 7850
Expected mass: 7.85
Actual mass: 7.85
```

实际浮点数输出可能存在极小的数值误差。

需要注意，`density` 主要是 MJCF 模型编译阶段使用的属性。

MuJoCo 编译后会保存刚体的质量、质心和惯性等参数，但并没有与 `model.body_mass` 对应的常规 `model.geom_density` 数组供我们直接读取和修改。

如果需要改变密度并重新推断惯性，可以修改 MJCF 后重新加载模型，或者使用后续学习的模型编辑接口。

## 11. 相同材料、不同尺寸的物体

使用 density 的一个重要优势，是能够自动处理几何尺度变化。

假设我们希望构建三个不同尺寸的木块。

所有木块的密度均为：

$$
\rho=600\ \mathrm{kg/m^3}
$$

### 11.1 小木块

```xml
<body name="small_block"
      pos="-0.3 0 0.025">

    <freejoint/>

    <geom type="box"
          size="0.025 0.025 0.025"
          density="600"
          rgba="0.65 0.4 0.2 1"/>

</body>
```

实际边长：

$$
L=0.05\ \mathrm{m}
$$

质量：

$$
m=600\times0.05^3
$$

即：

$$
m=0.075\ \mathrm{kg}
$$

### 11.2 中等木块

```xml
<body name="medium_block"
      pos="0 0 0.05">

    <freejoint/>

    <geom type="box"
          size="0.05 0.05 0.05"
          density="600"
          rgba="0.65 0.4 0.2 1"/>

</body>
```

质量为：

$$
m=600\times0.1^3
$$

即：

$$
m=0.6\ \mathrm{kg}
$$

### 11.3 大木块

```xml
<body name="large_block"
      pos="0.3 0 0.1">

    <freejoint/>

    <geom type="box"
          size="0.1 0.1 0.1"
          density="600"
          rgba="0.65 0.4 0.2 1"/>

</body>
```

质量为：

$$
m=600\times0.2^3
$$

即：

$$
m=4.8\ \mathrm{kg}
$$

### 11.4 对比结果

| 物体 | 实际边长 | 体积 | 质量 |
|---|---:|---:|---:|
| 小木块 | 5 cm | 0.000125 m³ | 0.075 kg |
| 中等木块 | 10 cm | 0.001 m³ | 0.6 kg |
| 大木块 | 20 cm | 0.008 m³ | 4.8 kg |

虽然木块边长每次只增加一倍，但质量每次都会增加到原来的八倍。

这是因为质量与物体的三维体积有关，而不是与单个方向的长度成正比。

## 12. 理解物体尺度变化规律

假设一个物体的所有几何尺寸同时乘以尺度因子 s，并保持材料密度不变。

### 12.1 长度变化

$$
L'=sL
$$

### 12.2 表面积变化

$$
A'=s^2A
$$

### 12.3 体积变化

$$
V'=s^3V
$$

### 12.4 质量变化

由于密度保持不变：

$$
m'=\rho V'
$$

因此：

$$
\boxed{m'=s^3m}
$$

### 12.5 转动惯量变化（进阶预览）

转动惯量不仅与质量有关，还与质量相对于旋转轴的距离有关。

其基本形式为：

$$
I=\int r^2\,dm
$$

当物体均匀缩放、密度保持不变，并且旋转轴也按照相同几何关系缩放时：

- 质量增加为原来的 s³ 倍。
- 距离平方增加为原来的 s² 倍。

因此：

$$
\boxed{I'=s^5I}
$$

这意味着物体尺寸变化会对旋转动力学产生更加显著的影响。

| 尺度因子 | 长度倍数 | 表面积倍数 | 质量倍数 | 转动惯量倍数 |
|---:|---:|---:|---:|---:|
| 0.5 | 0.5 | 0.25 | 0.125 | 0.03125 |
| 1.0 | 1 | 1 | 1 | 1 |
| 1.5 | 1.5 | 2.25 | 3.375 | 7.59375 |
| 2.0 | 2 | 4 | 8 | 32 |
| 3.0 | 3 | 9 | 27 | 243 |

例如，当一个均匀实心物体的尺寸扩大两倍时，其质量增加到原来的八倍，而对应转动惯量增加到原来的三十二倍。

这对于机器人操作中的物体尺度泛化具有重要意义。

尺寸泛化并不只是几何泛化，也可能涉及动力学泛化。

完整的转动惯量定义将在下一节 MJCF-022 中学习。

## 13. 多几何体刚体的密度定义

一个刚体可以由多个具有不同密度的几何体组成。

例如，一个简化的锤子可以由木质手柄和钢制锤头组成。

```xml
<body name="hammer"
      pos="0 0 0.5">

    <freejoint/>

    <!-- 木质手柄 -->
    <geom name="handle"
          type="box"
          size="0.015 0.015 0.15"
          density="600"
          rgba="0.65 0.4 0.2 1"/>

    <!-- 钢制锤头 -->
    <geom name="head"
          type="box"
          size="0.06 0.025 0.025"
          pos="0 0 0.175"
          density="7850"
          rgba="0.3 0.35 0.4 1"/>

</body>
```

### 13.1 手柄质量

手柄实际尺寸为：

$$
0.03\times0.03\times0.3
$$

体积为：

$$
V_{handle}=0.00027\ \mathrm{m^3}
$$

质量为：

$$
m_{handle}=600\times0.00027
$$

即：

$$
m_{handle}=0.162\ \mathrm{kg}
$$

### 13.2 锤头质量

锤头实际尺寸为：

$$
0.12\times0.05\times0.05
$$

体积为：

$$
V_{head}=0.0003\ \mathrm{m^3}
$$

质量为：

$$
m_{head}=7850\times0.0003
$$

即：

$$
m_{head}=2.355\ \mathrm{kg}
$$

### 13.3 刚体总质量

在默认惯性推断规则下：

$$
m_{hammer}
=
m_{handle}+m_{head}
$$

因此：

$$
\boxed{m_{hammer}=2.517\ \mathrm{kg}}
$$

对于由多个不同材料组成的刚体，可以将质量推断过程抽象为：

$$
\boxed{
m_{body}=\sum_{i=1}^{N}\rho_iV_i
}
$$

前提是这些 geom 均参与惯性推断，且没有通过 mass 覆盖密度推断，也没有通过 inertial 覆盖刚体惯性。

需要注意，如果多个几何体存在体积重叠，MuJoCo 的几何体惯性累加并不等价于对整个几何并集计算质量，重叠区域可能被重复计入。

## 14. 真实材料密度与等效密度

在机器人仿真中，一个非常容易出现的问题是：将真实材料密度直接应用到简化几何模型中。

例如，我们希望构建一个玻璃杯。

假设其外部尺寸为：

- 外部半径：0.04 m。
- 高度：0.1 m。
- 真实质量：0.2 kg。

如果直接使用实心圆柱体近似：

```xml
<geom type="cylinder"
      size="0.04 0.05"
      density="2500"/>
```

其体积为：

$$
V=\pi(0.04)^2\times0.1
$$

即：

$$
V\approx0.00050265\ \mathrm{m^3}
$$

推断质量为：

$$
m=2500\times0.00050265
$$

因此：

$$
m\approx1.25664\ \mathrm{kg}
$$

这个质量远大于真实玻璃杯的 0.2 kg。

为什么会出现这种情况？

因为真实玻璃杯是空心结构，而当前仿真模型是实心圆柱体。

### 14.1 真实材料密度

真实材料密度描述玻璃材料本身的质量与材料体积之间的关系。

$$
\rho_{glass}\approx2500\ \mathrm{kg/m^3}
$$

### 14.2 等效密度

如果暂时使用实心圆柱体作为简化模型，可以根据真实质量和简化模型体积计算等效密度：

$$
\boxed{
\rho_{effective}
=
\frac{m_{real}}{V_{model}}
}
$$

代入参数：

$$
\rho_{effective}
=
\frac{0.2}{0.00050265}
$$

得到：

$$
\boxed{
\rho_{effective}\approx397.89\ \mathrm{kg/m^3}
}
$$

因此，可以修改为：

```xml
<geom type="cylinder"
      size="0.04 0.05"
      density="397.887"/>
```

也可以直接指定质量：

```xml
<geom type="cylinder"
      size="0.04 0.05"
      mass="0.2"/>
```

两种方法都可以使简化模型的质量接近真实玻璃杯的质量。

但是，需要特别注意：

**质量一致不代表质心、转动惯量和碰撞结构一致。**

如果任务涉及向杯中放置物体、杯口接触、抓取杯柄或者旋转杯子，那么实心圆柱体可能不是合适的物理模型。

此时需要更加准确的几何结构、碰撞体和惯性参数。

## 15. 实际应用：物体尺度随机化

在机器人策略学习中，我们经常希望机器人能够操作不同尺寸的物体。

例如，训练机器人抓取大小不同的木块。

可以定义一个尺度因子：

$$
s\sim U(0.7,1.3)
$$

然后根据该尺度因子调整物体的几何尺寸。

设原始木块边长为：

$$
L_0=0.1\ \mathrm{m}
$$

材料密度为：

$$
\rho=600\ \mathrm{kg/m^3}
$$

随机化后的尺寸为：

$$
L=sL_0
$$

质量为：

$$
m=\rho(sL_0)^3
$$

即：

$$
m=s^3m_0
$$

### 15.1 使用 Python 生成随机物体

创建 `random_object.py`：

```python
import mujoco
import mujoco.viewer
import numpy as np

# 随机数生成器
rng = np.random.default_rng()

# 原始物体参数
base_length = 0.1
density = 600

# 随机采样尺度
scale = rng.uniform(0.7, 1.3)

# 计算随机化后的尺寸
length = base_length * scale
half_size = length / 2

# 计算理论质量
expected_mass = density * length ** 3

# 构建 MJCF
xml = f"""
<mujoco model="random_block">

    <worldbody>

        <geom type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <body name="block"
              pos="0 0 {half_size}">

            <freejoint/>

            <geom type="box"
                  size="{half_size} {half_size} {half_size}"
                  density="{density}"
                  rgba="0.65 0.4 0.2 1"/>

        </body>

    </worldbody>

</mujoco>
"""

# CORE-002：从 XML 字符串加载模型
model = mujoco.MjModel.from_xml_string(xml)

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

actual_mass = float(
    model.body("block").mass[0]
)

print("Scale:", scale)
print("Length:", length)
print("Expected mass:", expected_mass)
print("Actual mass:", actual_mass)

# CORE-004：启动 Viewer
mujoco.viewer.launch(model, data)
```

运行：

```bash
python random_object.py
```

每次运行程序时，都会生成一个不同尺寸的木块。

由于 density 保持不变，MuJoCo 会根据新的几何尺寸自动推断质量和惯性。

### 15.2 两种不同的尺度随机化方式

| 随机化方式 | 几何尺寸 | 质量 | 密度 |
|---|---|---|---|
| 固定 mass | 变化 | 不变 | 等效密度变化 |
| 固定 density | 变化 | 随体积变化 | 不变 |

两种方法具有不同的实验意义。

如果希望研究机器人策略对几何尺寸变化的鲁棒性，可以采用固定质量的受控实验。

如果希望模拟由相同均匀材料制成、尺寸不同的真实物体，则固定密度通常更加合理。

还可以进一步将尺寸和密度作为两个独立的随机变量：

$$
s\sim p(s)
$$

$$
\rho\sim p(\rho)
$$

从而得到：

$$
m=\rho s^3V_0
$$

这是一种基础的物理属性随机化方法。

## 16. 从几何泛化到动力学泛化

对于机器人操作任务，物体可以具有相同的几何表示，却具有不同的物理属性。

例如，两个外观完全相同的立方体，其质量可能分别为：

$$
m_1=0.1\ \mathrm{kg}
$$

$$
m_2=1.0\ \mathrm{kg}
$$

如果机器人只能观测物体的三维几何关键点，那么这两个物体的初始点集可能完全相同：

$$
\mathcal{P}_1=\mathcal{P}_2
$$

但在相同外力作用下，它们的未来运动可能不同：

$$
\mathcal{P}_{1,t+1}
\neq
\mathcal{P}_{2,t+1}
$$

因此，仅仅知道物体的几何结构，并不一定足以准确预测物体的动力学行为。

可以将物体状态进一步表示为：

$$
\mathcal{O}
=
(\mathcal{P},\boldsymbol{\theta}_{phys})
$$

其中：

- P：物体的几何关键点。
- θphys：物体的物理属性。

物理属性可以包括：

$$
\boldsymbol{\theta}_{phys}
=
(m,\mathbf{c},\mathbf{I},\mu,\ldots)
$$

分别对应质量、质心、惯性、摩擦等属性。

进一步，物体的状态演化可以抽象为：

$$
\mathcal{P}_{t+1}
=
f(
\mathcal{P}_t,
\mathbf{a}_t,
\boldsymbol{\theta}_{phys},
\mathbf{z}_t
)
$$

其中 z 表示速度、接触状态、环境条件等其他影响动力学演化的变量。

这一表达说明，在构建基于三维关键点或 Point Flow 的机器人世界模型时，几何表示和物理属性表示是两个相互关联但并不等价的部分。

密度随机化可以作为后续研究机器人动力学泛化能力的一种基础实验手段。

## 17. 动手实验

### 实验一：修改材料密度

将木块的密度从：

```xml
density="600"
```

修改为：

```xml
density="1200"
```

保持几何尺寸不变。

重新读取刚体质量。

预期质量从 0.6 kg 增加至 1.2 kg。

### 实验二：删除 density 属性

删除木块的：

```xml
density="600"
```

重新加载模型。

根据默认密度：

$$
\rho=1000\ \mathrm{kg/m^3}
$$

预期质量为：

$$
m=1.0\ \mathrm{kg}
$$

### 实验三：同时设置 mass 和 density

将木块修改为：

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      density="600"
      mass="2.0"/>
```

重新读取刚体质量。

预期结果为：

$$
m=2.0\ \mathrm{kg}
$$

验证 mass 对 density 推断的覆盖关系。

### 实验四：扩大物体尺寸

将木块的 size 从：

```xml
size="0.05 0.05 0.05"
```

修改为：

```xml
size="0.1 0.1 0.1"
```

保持：

```xml
density="600"
```

预期质量从 0.6 kg 增加至 4.8 kg。

同时可以读取：

```python
print(model.body("wood_block").inertia)
```

比较缩放前后的主转动惯量。

对于这个均匀实心立方体，理论惯量应增加至原来的 32 倍。

### 实验五：固定质量扩大尺寸

将木块修改为：

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      mass="0.6"/>
```

此时物体尺寸扩大两倍，但质量保持不变。

对于几何相似、均匀质量分布的物体，转动惯量增加至原来的四倍，而不是三十二倍。

通过该实验理解固定质量与固定密度缩放的区别。

### 实验六：测量真实物体的等效密度

选择一个真实物体，例如：

- 木块。
- 马克杯。
- 矿泉水瓶。

测量真实质量，并构建简化几何模型。

根据：

$$
\rho_{effective}
=
\frac{m_{real}}{V_{model}}
$$

计算其等效密度。

将该密度设置到 MuJoCo 模型中，并验证编译后的刚体质量。

## 18. 常见问题

### density 应该定义在 body 还是 geom 中？

density 是 geom 的属性。

MuJoCo 可以根据同一刚体内部符合条件的几何体推断刚体质量和惯性。

### density 的单位是什么？

在采用国际单位制的情况下，密度单位为 kg/m³。

### 为什么默认密度是 1000？

这是 MuJoCo 为 geom 提供的默认数值，数值上接近水的密度，并不意味着默认物体具有水的材料特性。

### mass 和 density 可以同时设置吗？

可以，但显式指定的有效 mass 会覆盖 density 的质量推断作用。

### density 设置为零会怎样？

如果没有通过 mass 覆盖，该 geom 不会贡献推断质量和惯性。

但它仍然可能产生碰撞。

动态刚体整体仍需要满足有效质量和惯性要求。

### density 会影响物体颜色吗？

不会。

颜色由 rgba、material、texture 等视觉属性决定。

### density 会影响摩擦系数吗？

不会自动改变摩擦系数。

密度可能通过改变物体质量和接触法向力间接影响摩擦力，但摩擦系数本身需要单独设置。

### density 能够表示液体吗？

不能。

将一个刚体的密度设置为 1000 kg/m³，只是赋予它与水相近的密度，并不会使其具备液体流动特性。

### 为什么真实杯子使用玻璃密度后质量不正确？

因为简化几何体可能没有正确描述杯子的空心结构，导致计算体积过大。

可以直接指定真实质量、使用等效密度，或者构建更加准确的物理模型。

### 修改 model.geom_size 会自动重新计算质量吗？

不会自动按照原始 density 重新推断质量和惯性。

本节推荐通过修改 MJCF 并重新编译模型实现尺寸变化，避免几何属性与动力学参数不一致。

## 19. 本节总结

本节新增的核心知识只有一个：

```xml
density="600"
```

它用于定义几何体的密度，并在适用的惯性推断规则下，根据几何体积自动计算质量和惯性。

最核心的关系为：

$$
\boxed{m=\rho V}
$$

对于多个参与密度推断的几何体组成的刚体：

$$
\boxed{
m_{body}=\sum_i\rho_iV_i
}
$$

对于保持密度不变的均匀尺度缩放：

$$
\boxed{
m'=s^3m
}
$$

$$
\boxed{
I'=s^5I
}
$$

目前，我们已经掌握了两种质量建模方式：

```xml
<!-- 直接指定质量 -->
<geom type="box"
      size="0.05 0.05 0.05"
      mass="0.6"/>
```

```xml
<!-- 根据密度推断质量 -->
<geom type="box"
      size="0.05 0.05 0.05"
      density="600"/>
```

两种方式的选择取决于我们已经掌握的真实物体信息，以及希望研究的仿真实验问题。

## 20. 掌握标准

- [ ] 理解密度的物理含义。
- [ ] 掌握 density 属性的基本使用方法。
- [ ] 理解 MuJoCo 的默认密度。
- [ ] 能够计算基础几何体的体积。
- [ ] 能够根据体积和密度计算质量。
- [ ] 理解 mass 与 density 的优先级关系。
- [ ] 能够构建不同材料的仿真物体。
- [ ] 理解物体尺度与质量之间的三次方关系。
- [ ] 初步理解尺度与转动惯量之间的五次方关系。
- [ ] 理解真实材料密度与等效密度之间的区别。
- [ ] 能够实现基础的物体尺度和物理属性随机化。

## 21. 参考资料

- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — inertial](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-inertial)
- [MuJoCo XML Reference — compiler](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)

## 22. 后续知识

通过前面两节教程，我们已经能够通过 mass 和 density 定义物体的质量。

但是，两个质量完全相同的物体，其旋转动力学行为仍然可能存在很大差异。

例如：

- 一个实心球体。
- 一个空心球壳。
- 一个质量集中在两端的长杆。
- 一个质量集中在中心的长杆。

即使它们具有相同的总质量，也可能需要不同大小的力矩才能产生相同的角加速度。

这是因为旋转运动不仅取决于质量，还取决于质量在空间中的分布。

因此，接下来需要学习刚体动力学中另一个非常重要的物理属性：惯性。

下一节：MJCF-022：定义刚体的惯性（Inertial）。