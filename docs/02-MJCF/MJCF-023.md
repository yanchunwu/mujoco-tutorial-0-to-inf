# MJCF-023：定义物体的摩擦属性（Friction）

<!--
知识资产登记
- 知识编号：MJCF-023
- 知识名称：定义物体的摩擦属性
- 英文名称：Friction
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-010、MJCF-018、MJCF-020、MJCF-021、MJCF-022
- 核心属性：friction
- 辅助属性：condim、priority
- 核心概念：滑动摩擦、静摩擦、动摩擦、扭转摩擦、滚动摩擦、摩擦锥、接触力
- 示例文件：scene.xml、main.py、test_friction.py
- 预计学习时间：20～30 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经能够通过质量、密度和惯性描述一个刚体自身的动力学属性。

然而，在机器人操作任务中，物体通常不是孤立运动的，而是通过接触与其他物体发生相互作用。

例如：

- 将木块放置在倾斜的桌面上，木块是否会滑动？
- 使用机械臂推动一个杯子，需要施加多大的力？
- 使用夹爪抓取一个物体，物体是否会从夹爪中滑落？
- 将一个球放在桌面上，球为什么会逐渐停止滚动？
- 机器人抓住瓶子之后，瓶子是否会在夹爪中发生旋转？

这些现象都与摩擦有关。

如果说质量和惯性决定了物体如何响应外力，那么摩擦则在很大程度上决定了物体之间如何传递接触力。

本节学习 MuJoCo 中用于定义摩擦属性的 `friction`。

## 1. 学习目标

- 理解摩擦产生的物理原因。
- 理解静摩擦与动摩擦的区别。
- 掌握 MuJoCo 中 friction 属性的使用方法。
- 理解滑动摩擦、扭转摩擦和滚动摩擦。
- 理解两个几何体接触时摩擦参数的确定规则。
- 理解 condim 对接触模型的影响。
- 能够构建不同摩擦属性的仿真实验。
- 理解摩擦对于机器人抓取任务的重要性。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 定义接触表面 |
| MJCF-008 | 定义几何物体的朝向 | 构建倾斜平面 |
| MJCF-010 | 理解刚体与几何体的关系 | 理解碰撞与接触 |
| MJCF-011 | 创建自由关节 | 构建自由运动物体 |
| MJCF-018 | 定义关节阻尼 | 区分阻尼与摩擦 |
| MJCF-020 | 定义物体的质量 | 计算重力与接触力 |
| MJCF-022 | 定义刚体的惯性 | 理解旋转运动 |

## 3. 什么是摩擦

当两个物体发生接触，并且存在相对运动或者相对运动趋势时，接触表面可能产生抵抗这种运动的作用。

这种作用称为摩擦（Friction）。

例如，一个木块放在水平桌面上。

木块受到重力：

$$
F_g=mg
$$

桌面对木块产生法向支持力：

$$
F_n=N
$$

当我们沿水平方向推动木块时，桌面可能产生与运动趋势相反的摩擦力。

在经典库仑摩擦模型中，摩擦力的大小与法向支持力有关。

$$
F_f\leq \mu N
$$

其中：

- Ff：摩擦力大小。
- μ：摩擦系数。
- N：法向接触力。

摩擦系数越大，在相同法向接触力下，接触表面通常能够提供更大的切向摩擦力。

## 4. 静摩擦与动摩擦

### 4.1 静摩擦（Static Friction）

当两个接触表面没有发生相对滑动时，摩擦力可以抵抗相对运动趋势。

静摩擦力满足：

$$
0\leq F_s\leq\mu_s N
$$

最大静摩擦力为：

$$
\boxed{F_{s,max}=\mu_s N}
$$

例如，一个质量为 1 kg 的木块放置在水平桌面上。

假设：

$$
\mu_s=0.5
$$

则最大静摩擦力为：

$$
F_{s,max}=0.5\times1\times9.81
$$

即：

$$
F_{s,max}=4.905\ \mathrm{N}
$$

当施加的水平推力为 2 N 时，静摩擦力可以达到 2 N，使木块保持静止。

因此，静摩擦力并不是始终等于最大静摩擦力。

### 4.2 动摩擦（Kinetic Friction）

当两个接触表面发生相对滑动时，会产生抵抗滑动的摩擦力。

在理想库仑摩擦模型中：

$$
F_k=\mu_k N
$$

摩擦力方向与接触表面的相对滑动方向相反。

真实材料通常具有更加复杂的摩擦行为，摩擦系数可能受到速度、温度、表面状态等因素影响。

### 4.3 MuJoCo 中的摩擦模型

需要注意，MuJoCo 的 geom.friction 并没有分别提供静摩擦系数和动摩擦系数两个参数。

MuJoCo 使用基于接触约束和摩擦锥的摩擦模型，通过求解接触力描述静止、滑动以及其他接触行为。

因此，不能将 friction 的三个参数理解为：

```text
静摩擦系数 动摩擦系数 滚动摩擦系数
```

它们实际上对应三种不同形式的接触摩擦。

## 5. 使用 friction 定义摩擦属性

在 MuJoCo 中，可以通过 geom 的 friction 属性定义接触摩擦参数。

基本语法：

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      friction="1.0 0.005 0.0001"/>
```

三个参数依次表示：

```text
friction="滑动摩擦 扭转摩擦 滚动摩擦"
```

也可以表示为：

$$
\boldsymbol{\mu}
=
(\mu_s,\mu_t,\mu_r)
$$

这里的下标 s 表示 sliding，而不是 static。

| 参数 | 英文名称 | 物理含义 | 单位 |
|---|---|---|---|
| 第一个参数 | Sliding friction | 抵抗接触表面的相对滑动 | 无量纲 |
| 第二个参数 | Torsional friction | 抵抗绕接触法向的相对旋转 | m |
| 第三个参数 | Rolling friction | 抵抗绕接触切向轴的相对滚动 | m |

MuJoCo 中 geom.friction 的默认值为：

```xml
friction="1 0.005 0.0001"
```

但是，是否实际启用后两个摩擦分量，还取决于接触维度 condim。

## 6. 滑动摩擦（Sliding Friction）

滑动摩擦是机器人桌面操作中最常见的摩擦形式。

例如：

- 木块在桌面上滑动。
- 夹爪与杯子表面发生相对滑动。
- 机器人推动箱子。
- 机器人脚掌与地面接触。

滑动摩擦主要抵抗接触切平面内的相对运动。

可以通过 friction 的第一个参数控制：

```xml
friction="0.1 0.005 0.0001"
```

或者：

```xml
friction="1.0 0.005 0.0001"
```

在其他接触条件相同的情况下，第二种设置允许接触产生更大的切向摩擦力。

### 6.1 摩擦力与接触力的关系

对于理想各向同性库仑摩擦模型：

$$
\|\mathbf{F}_t\|\leq\mu F_n
$$

其中：

- Ft：接触切向力。
- Fn：接触法向力。
- μ：滑动摩擦系数。

例如：

| 法向接触力 | 摩擦系数 | 理想最大切向力 |
|---:|---:|---:|
| 10 N | 0.1 | 1 N |
| 10 N | 0.3 | 3 N |
| 10 N | 0.5 | 5 N |
| 10 N | 1.0 | 10 N |

这也是机器人可以通过增加夹持力来提高抓取稳定性的原因之一。

## 7. 扭转摩擦（Torsional Friction）

假设一个瓶子竖直放置在桌面上。

如果我们保持瓶子底部的位置不变，并使瓶子绕竖直轴旋转，那么瓶子与桌面之间会发生绕接触法向的相对旋转。

抵抗这种旋转的接触摩擦力矩称为扭转摩擦。

可以通过 friction 的第二个参数定义：

```xml
friction="0.5 0.01 0.0001"
```

其中：

```text
0.01
```

表示扭转摩擦参数。

扭转摩擦可以近似理解为接触区域内分布的摩擦力所产生的合力矩。

对于单个接触，在仅考虑该摩擦分量的理想情况下，其力矩上限可以表示为：

$$
|\tau_n|\leq\mu_t F_n
$$

由于力矩单位为 N·m，因此 μt 具有长度单位。

它可以理解为一种与有效接触区域尺度有关的参数，但并不一定等于真实接触区域的半径。

扭转摩擦对于以下任务尤其重要：

- 夹爪抓取圆柱形物体。
- 防止物体在夹爪中旋转。
- 机器人手指与物体接触。
- 机器人足底与地面接触。

需要注意，即使没有显式启用扭转摩擦，多个空间分布的接触点也可能通过滑动摩擦产生抵抗旋转的合力矩。

## 8. 滚动摩擦（Rolling Friction）

考虑一个在桌面上滚动的球体。

如果只有理想刚体接触和无滑动滚动，那么滑动摩擦并不一定会使球体逐渐停止。

真实物体在滚动过程中，还可能由于材料变形、接触区域变化等原因产生能量损失。

MuJoCo 可以通过滚动摩擦近似描述这种阻力。

滚动摩擦抵抗绕接触切平面内两个轴的相对旋转。

可以通过 friction 的第三个参数定义：

```xml
friction="0.5 0.005 0.001"
```

其中：

```text
0.001
```

表示滚动摩擦参数，其单位同样为 m。

对于单独的滚动摩擦分量，可以使用以下理想关系辅助理解：

$$
\|\boldsymbol{\tau}_r\|
\leq
\mu_r F_n
$$

滚动摩擦对于以下任务具有重要意义：

- 球体滚动。
- 轮式机器人运动。
- 圆柱形物体在桌面上滚动。
- 机器人推动或拨动物体。

## 9. 三种摩擦的统一理解

假设两个物体之间存在一个接触点。

在该接触点建立局部坐标系：

- n：接触法向。
- t1：第一个接触切向。
- t2：第二个接触切向。

三种摩擦分别对应不同的相对运动形式。

| 摩擦类型 | 抵抗的运动 | 对应作用 |
|---|---|---|
| 滑动摩擦 | 沿 t1、t2 平移 | 切向力 |
| 扭转摩擦 | 绕 n 旋转 | 法向摩擦力矩 |
| 滚动摩擦 | 绕 t1、t2 旋转 | 切向摩擦力矩 |

因此，一个完整的接触作用可以表示为：

$$
\mathbf{w}_c=
\begin{bmatrix}
F_n\\
F_{t_1}\\
F_{t_2}\\
\tau_n\\
\tau_{t_1}\\
\tau_{t_2}
\end{bmatrix}
$$

其中前三个分量为接触力，后三个分量为接触力矩。

MuJoCo 可以通过 condim 属性决定启用哪些接触分量。

## 10. 使用 condim 定义接触维度

基本语法：

```xml
<geom type="sphere"
      size="0.1"
      condim="6"
      friction="0.5 0.005 0.001"/>
```

condim 是 Contact Dimension 的缩写。

它用于指定接触模型的维度。

MuJoCo 支持以下四种取值：

| condim | 法向力 | 滑动摩擦 | 扭转摩擦 | 滚动摩擦 |
|---:|---|---|---|---|
| 1 | 是 | 否 | 否 | 否 |
| 3 | 是 | 是 | 否 | 否 |
| 4 | 是 | 是 | 是 | 否 |
| 6 | 是 | 是 | 是 | 是 |

### 10.1 condim = 1

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      condim="1"/>
```

表示该几何体请求仅包含法向接触力的接触模型。

如果最终接触维度为 1，则该接触不产生切向摩擦力。

### 10.2 condim = 3

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      condim="3"
      friction="0.5 0.005 0.0001"/>
```

接触模型包含：

- 一个法向力分量。
- 两个切向摩擦力分量。

这是 geom 默认使用的接触维度。

### 10.3 condim = 4

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      condim="4"
      friction="0.5 0.01 0.0001"/>
```

在 condim = 3 的基础上，增加绕接触法向的扭转摩擦力矩。

### 10.4 condim = 6

```xml
<geom type="sphere"
      size="0.1"
      condim="6"
      friction="0.5 0.01 0.001"/>
```

在 condim = 4 的基础上，增加两个滚动摩擦力矩分量。

需要注意：

如果最终接触维度为 3，那么即使设置了很大的扭转摩擦和滚动摩擦参数，这两个额外摩擦分量也不会被启用。

实际接触维度需要结合参与接触的两个 geom 共同确定。

## 11. 两个物体接触时，摩擦系数如何确定

这是 MuJoCo 摩擦建模中非常重要的一个问题。

假设桌面的摩擦属性为：

```xml
<geom name="table"
      friction="0.8 0.005 0.0001"/>
```

木块的摩擦属性为：

```xml
<geom name="block"
      friction="0.2 0.005 0.0001"/>
```

那么木块与桌面接触时，实际滑动摩擦系数是多少？

在没有显式 contact pair 覆盖参数的情况下，MuJoCo 会根据两个 geom 的 priority 属性确定接触参数。

### 11.1 相同 priority

当两个 geom 的 priority 相同时，摩擦参数逐分量取最大值。

$$
\boxed{
\boldsymbol{\mu}_{contact}
=
\max(\boldsymbol{\mu}_A,\boldsymbol{\mu}_B)
}
$$

这里的 max 表示逐元素取最大值。

对于滑动摩擦：

$$
\mu_{contact}=\max(0.8,0.2)=0.8
$$

接触维度同样取两者的最大值：

$$
d_{contact}=\max(d_A,d_B)
$$

因此，如果地面的摩擦系数为 1.0，仅将木块的摩擦系数降低为 0.1，并不一定能够得到低摩擦接触。

### 11.2 不同 priority

如果两个 geom 的 priority 不同，则摩擦参数和接触维度使用优先级较高的 geom 的设置。

例如：

```xml
<geom name="table"
      priority="0"
      friction="0.8 0.005 0.0001"/>
```

```xml
<geom name="block"
      priority="1"
      friction="0.2 0.005 0.0001"/>
```

此时滑动摩擦系数为：

$$
\mu_{contact}=0.2
$$

priority 的默认值为 0。

### 11.3 显式定义接触对

MuJoCo 还支持通过 contact pair 为指定的两个 geom 单独定义接触参数。

例如：

```xml
<contact>

    <pair geom1="table"
          geom2="block"
          condim="3"
          friction="0.3 0.3 0.005 0.0001 0.0001"/>

</contact>
```

需要注意，pair 的 friction 包含五个参数，而 geom 的 friction 包含三个参数。

五个参数分别对应：

```text
切向1滑动摩擦
切向2滑动摩擦
扭转摩擦
切向1滚动摩擦
切向2滚动摩擦
```

这允许为两个切向方向设置不同的摩擦属性。

显式接触对的完整使用方法将在后续接触动力学模块中学习。

## 12. 完整实验：不同摩擦系数的倾斜平面

为了观察摩擦对于物体运动的影响，我们构建一个倾斜平面，并在平面上放置三个具有不同摩擦系数的木块。

### 12.1 实验参数

| 参数 | 数值 |
|---|---|
| 平面倾角 | 20° |
| 木块质量 | 0.2 kg |
| 木块尺寸 | 10 × 10 × 10 cm |
| 红色木块摩擦系数 | 0.1 |
| 绿色木块摩擦系数 | 0.3 |
| 蓝色木块摩擦系数 | 0.8 |

三个木块具有相同的几何尺寸、质量和初始朝向，仅改变滑动摩擦系数。

### 12.2 理论分析

假设倾斜平面的倾角为 θ。

重力沿平面方向的分量为：

$$
F_{\parallel}=mg\sin\theta
$$

垂直于平面的重力分量为：

$$
F_n=mg\cos\theta
$$

最大静摩擦力为：

$$
F_{s,max}=\mu mg\cos\theta
$$

物体保持静止的理想条件为：

$$
mg\sin\theta
\leq
\mu mg\cos\theta
$$

化简得到：

$$
\boxed{\mu\geq\tan\theta}
$$

因此，临界摩擦系数为：

$$
\boxed{\mu_{critical}=\tan\theta}
$$

当倾角为 20° 时：

$$
\mu_{critical}\approx0.364
$$

由此得到理想预测：

| 木块 | 摩擦系数 | 理论行为 |
|---|---:|---|
| 红色 | 0.1 | 向下滑动 |
| 绿色 | 0.3 | 向下滑动 |
| 蓝色 | 0.8 | 保持静止 |

MuJoCo 使用数值接触约束模型，因此实际仿真可能出现轻微沉降、漂移或其他数值误差。

### 12.3 创建工程目录

```text
mjcf_023/
├── scene.xml
├── main.py
└── test_friction.py
```

### 12.4 编写 scene.xml

```xml
<mujoco model="friction_demo">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="3 3 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 倾斜平面 -->
        <body name="ramp"
              pos="0 0 0.6"
              euler="0 -20 0">

            <geom name="ramp_geom"
                  type="box"
                  size="1.0 0.6 0.03"
                  friction="0.01 0.005 0.0001"
                  condim="3"
                  rgba="0.65 0.65 0.65 1"/>

        </body>

        <!-- 低摩擦木块 -->
        <body name="low_friction"
              pos="0.3485 -0.35 0.8120"
              euler="0 -20 0">

            <freejoint/>

            <geom name="low_geom"
                  type="box"
                  size="0.05 0.05 0.05"
                  mass="0.2"
                  friction="0.1 0.005 0.0001"
                  condim="3"
                  rgba="0.9 0.2 0.2 1"/>

        </body>

        <!-- 中等摩擦木块 -->
        <body name="medium_friction"
              pos="0.3485 0 0.8120"
              euler="0 -20 0">

            <freejoint/>

            <geom name="medium_geom"
                  type="box"
                  size="0.05 0.05 0.05"
                  mass="0.2"
                  friction="0.3 0.005 0.0001"
                  condim="3"
                  rgba="0.2 0.8 0.3 1"/>

        </body>

        <!-- 高摩擦木块 -->
        <body name="high_friction"
              pos="0.3485 0.35 0.8120"
              euler="0 -20 0">

            <freejoint/>

            <geom name="high_geom"
                  type="box"
                  size="0.05 0.05 0.05"
                  mass="0.2"
                  friction="0.8 0.005 0.0001"
                  condim="3"
                  rgba="0.2 0.5 0.9 1"/>

        </body>

    </worldbody>

</mujoco>
```

这里将倾斜平面的滑动摩擦系数设置为 0.01。

由于所有 geom 的 priority 相同，因此三个木块与倾斜平面的实际滑动摩擦系数分别为：

$$
\max(0.01,0.1)=0.1
$$

$$
\max(0.01,0.3)=0.3
$$

$$
\max(0.01,0.8)=0.8
$$

从而保证实验能够正确比较三个不同的摩擦参数。

### 12.5 初始位置如何计算

倾斜平面的刚体原点为：

$$
\mathbf{p}_r=
\begin{bmatrix}
0\\0\\0.6
\end{bmatrix}
$$

平面绕 Y 轴旋转 -20°。

三个木块沿平面局部 X 轴放置在 0.4 m 的位置。

考虑平面的半厚度、木块的半高度以及 0.001 m 的初始间隙：

$$
z_{local}=0.03+0.05+0.001=0.081
$$

因此，木块的世界坐标可以通过以下关系计算：

$$
\mathbf{p}_{block}
=
\mathbf{p}_r
+
\mathbf{R}_y(-20^\circ)
\begin{bmatrix}
0.4\\y\\0.081
\end{bmatrix}
$$

计算得到近似结果：

$$
\mathbf{p}_{block}
\approx
\begin{bmatrix}
0.3485\\y\\0.8120
\end{bmatrix}
$$

三个木块仅在 Y 方向的位置不同。

这也是前面学习的局部坐标系与刚体位姿变换的实际应用。

### 12.6 编写 main.py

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

运行：

```bash
python main.py
```

预期可以观察到：

- 红色木块快速沿倾斜平面滑动。
- 绿色木块以较慢的速度滑动。
- 蓝色木块基本保持在初始位置。

## 13. 计算倾斜平面上的滑动加速度

对于已经发生滑动的物体，在简化库仑摩擦模型下：

$$
ma=mg\sin\theta-\mu mg\cos\theta
$$

因此：

$$
\boxed{
a=g(\sin\theta-\mu\cos\theta)
}
$$

该公式适用于物体沿斜面向下滑动，并且没有发生翻转等其他运动的情况。

对于 20° 的倾斜平面：

### 红色木块

$$
a=9.81(\sin20^\circ-0.1\cos20^\circ)
$$

得到：

$$
a\approx2.433\ \mathrm{m/s^2}
$$

### 绿色木块

$$
a=9.81(\sin20^\circ-0.3\cos20^\circ)
$$

得到：

$$
a\approx0.590\ \mathrm{m/s^2}
$$

对于蓝色木块，其摩擦系数大于临界值。

如果初始处于静止状态，则理想情况下可以保持静止。

需要注意，不能简单地将负加速度解释为静止木块会主动向斜面上方运动。

## 14. 读取 MuJoCo 中的摩擦参数

### 14.1 读取几何体的摩擦属性

MuJoCo 编译模型之后，geom 的摩擦属性保存在：

```python
model.geom_friction
```

其形状为：

```text
(ngeom, 3)
```

例如：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

geom = model.geom("low_geom")

print("Friction:", geom.friction)
```

预期输出：

```text
Friction: [0.1    0.005  0.0001]
```

### 14.2 读取实际接触摩擦参数

几何体的摩擦参数与实际接触使用的摩擦参数并不是同一个概念。

实际接触信息保存在：

```python
data.contact
```

当前接触数量为：

```python
data.ncon
```

每个接触的 friction 包含五个摩擦参数。

编写 test_friction.py：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 推进仿真，使木块与平面发生接触
for _ in range(100):
    mujoco.mj_step(model, data)

# 更新当前状态对应的接触信息
mujoco.mj_forward(model, data)

print("Number of contacts:", data.ncon)

for i in range(data.ncon):

    contact = data.contact[i]

    geom1 = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_GEOM,
        contact.geom1
    )

    geom2 = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_GEOM,
        contact.geom2
    )

    print("Contact:", i)
    print("Geom 1:", geom1)
    print("Geom 2:", geom2)
    print("Contact dimension:", contact.dim)
    print("Contact friction:", contact.friction)
    print("-" * 40)
```

运行：

```bash
python test_friction.py
```

对于红色木块与倾斜平面之间的接触，预期可以看到类似结果：

```text
Geom 1: ramp_geom
Geom 2: low_geom
Contact dimension: 3
Contact friction: [0.1 0.1 0.005 0.0001 0.0001]
```

实际接触数量、接触顺序和 geom 的排列顺序可能不同。

尽管 contact.friction 中包含五个参数，但是当 contact.dim 为 3 时，只有两个滑动摩擦分量参与该接触的摩擦约束。

相关接触数据结构将在后续 DYN 模块中详细学习。

## 15. 实验：滚动摩擦对于球体运动的影响

接下来构建三个具有不同滚动摩擦参数的球体。

为了控制变量：

- 三个球体具有相同质量。
- 三个球体具有相同半径。
- 三个球体具有相同初始线速度。
- 三个球体具有相同初始角速度。
- 三个球体具有相同滑动摩擦系数。
- 仅改变滚动摩擦参数。

### 15.1 创建 rolling.xml

```xml
<mujoco model="rolling_friction_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="10 3 0.1"
              condim="6"
              friction="0.8 0.005 0"
              rgba="0.85 0.85 0.85 1"/>

        <body name="ball_low"
              pos="0 -0.4 0.1">

            <freejoint name="joint_low"/>

            <geom type="sphere"
                  size="0.1"
                  mass="0.5"
                  condim="6"
                  friction="0.8 0.005 0.00001"
                  rgba="0.9 0.2 0.2 1"/>

            <site pos="0 0 0.1"
                  size="0.012"
                  rgba="1 1 1 1"/>

        </body>

        <body name="ball_medium"
              pos="0 0 0.1">

            <freejoint name="joint_medium"/>

            <geom type="sphere"
                  size="0.1"
                  mass="0.5"
                  condim="6"
                  friction="0.8 0.005 0.001"
                  rgba="0.2 0.8 0.3 1"/>

            <site pos="0 0 0.1"
                  size="0.012"
                  rgba="1 1 1 1"/>

        </body>

        <body name="ball_high"
              pos="0 0.4 0.1">

            <freejoint name="joint_high"/>

            <geom type="sphere"
                  size="0.1"
                  mass="0.5"
                  condim="6"
                  friction="0.8 0.005 0.01"
                  rgba="0.2 0.5 0.9 1"/>

            <site pos="0 0 0.1"
                  size="0.012"
                  rgba="1 1 1 1"/>

        </body>

    </worldbody>

</mujoco>
```

这里使用 site 标记球体表面的参考位置，从而更加直观地观察球体旋转。

### 15.2 设置球体的初始速度

对于沿 X 轴正方向无滑动滚动的球体：

$$
v=r\omega
$$

假设：

$$
v=0.5\ \mathrm{m/s}
$$

$$
r=0.1\ \mathrm{m}
$$

则绕 Y 轴的初始角速度为：

$$
\omega=\frac{v}{r}=5\ \mathrm{rad/s}
$$

创建 rolling.py：

```python
import time
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("rolling.xml")
data = mujoco.MjData(model)

joint_names = [
    "joint_low",
    "joint_medium",
    "joint_high"
]

# 设置每个球体的初始速度
for name in joint_names:

    joint_id = model.joint(name).id
    adr = model.jnt_dofadr[joint_id]

    # 沿世界 X 轴平移
    data.qvel[adr] = 0.5

    # 初始刚体朝向为单位旋转
    # 绕局部 Y 轴旋转
    data.qvel[adr + 4] = 5.0

mujoco.mj_forward(model, data)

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

Windows 或 Linux：

```bash
python rolling.py
```

macOS：

```bash
mjpython rolling.py
```

预期现象：

- 红色球体滚动距离较长。
- 绿色球体逐渐减速。
- 蓝色球体受到更大的滚动阻力，通常更早停止。

上述现象还会受到接触求解器、摩擦锥和时间步长等因素影响。

本节提前使用 qvel 设置初始速度，完整的状态变量知识将在 STATE 模块中学习。

## 16. 摩擦锥（Friction Cone）

在三维空间中，接触切向摩擦力可以分解为两个分量：

$$
\mathbf{F}_t=
\begin{bmatrix}
F_{t_1}\\
F_{t_2}
\end{bmatrix}
$$

对于理想各向同性库仑摩擦：

$$
\sqrt{F_{t_1}^2+F_{t_2}^2}
\leq\mu F_n
$$

同时要求：

$$
F_n\geq0
$$

因此，所有允许的接触力在三维力空间中形成一个圆锥区域。

这个区域称为摩擦锥。

摩擦锥的半角为：

$$
\boxed{\phi=\arctan\mu}
$$

摩擦系数越大，摩擦锥越宽，接触所能够提供的切向力范围也越大。

| 摩擦系数 | 摩擦锥半角 |
|---:|---:|
| 0.1 | 5.71° |
| 0.3 | 16.70° |
| 0.5 | 26.57° |
| 0.8 | 38.66° |
| 1.0 | 45.00° |

MuJoCo 支持两种摩擦锥模型：

```xml
<option cone="pyramidal"/>
```

以及：

```xml
<option cone="elliptic"/>
```

其中：

- pyramidal：使用多面体形式描述摩擦锥。
- elliptic：使用椭圆锥形式描述摩擦约束。

MuJoCo 默认使用 pyramidal 摩擦锥。

摩擦锥模型会影响接触约束的表达方式和数值求解行为。

完整的摩擦锥、接触约束及其求解方法将在后续 DYN 模块中学习。

## 17. 实际应用：机器人夹爪的抓取稳定性

假设一个平行夹爪从物体左右两侧夹住一个质量为 m 的物体。

两个手指分别向物体施加大小为 N 的法向夹持力。

假设：

- 两个接触面的摩擦系数均为 μ。
- 接触法向均为水平方向。
- 物体质心位于对称位置。
- 物体没有额外的旋转趋势。
- 机器人处于准静态状态。

那么每个手指能够提供的最大向上摩擦力为：

$$
F_{f,max}=\mu N
$$

两个手指共同提供的最大向上摩擦力为：

$$
F_{total}=2\mu N
$$

为了使物体不发生竖直滑落，需要满足：

$$
2\mu N\geq mg
$$

因此，每个手指需要提供的理想最小法向夹持力为：

$$
\boxed{
N_{min}=\frac{mg}{2\mu}
}
$$

假设物体质量为 0.5 kg。

| 摩擦系数 | 单侧最小夹持力 |
|---:|---:|
| 0.1 | 24.525 N |
| 0.3 | 8.175 N |
| 0.5 | 4.905 N |
| 0.8 | 3.066 N |
| 1.0 | 2.453 N |

这说明，夹爪表面的摩擦属性对于抓取稳定性具有重要影响。

但是，这只是理想准静态条件下防止竖直滑动的必要分析，并不能保证任意三维抓取的稳定性。

实际机器人还需要考虑：

- 接触点位置。
- 物体质心偏移。
- 物体转动惯量。
- 夹爪运动加速度。
- 接触力矩。
- 接触区域形状。
- 夹爪驱动力限制。
- 物体是否容易变形。

### 17.1 MuJoCo 中的夹爪接触表面

可以为夹爪接触垫设置如下属性：

```xml
<geom name="finger_pad"
      type="box"
      size="0.005 0.02 0.03"
      friction="0.8 0.01 0.0001"
      condim="4"
      rgba="0.15 0.15 0.15 1"/>
```

其中：

- 滑动摩擦用于抵抗物体滑落。
- 扭转摩擦用于抵抗接触法向上的相对旋转。
- condim = 4 允许接触模型包含扭转摩擦分量。

这里的参数仅用于说明建模方法，并不是经过真实夹爪实验标定的参数。

## 18. 摩擦与关节阻尼的区别

在 MJCF-018 中，我们已经学习了关节阻尼。

```xml
<joint type="hinge"
       damping="0.1"/>
```

关节阻尼产生与关节速度相关的广义阻力：

$$
\tau_d=-b\dot{q}
$$

而本节学习的 geom.friction 描述几何体之间的接触摩擦。

两者具有不同的物理意义。

| 属性 | 所属元素 | 作用对象 | 主要作用 |
|---|---|---|---|
| damping | joint | 关节运动 | 抵抗关节速度 |
| frictionloss | joint | 关节运动 | 描述干摩擦式关节阻力 |
| friction | geom | 几何体接触 | 抵抗接触相对运动 |

例如，一个具有自由关节的球体在桌面上滚动。

可以通过滚动摩擦描述球体与桌面之间的滚动阻力。

也可以通过其他阻力模型使球体减速，但它们不一定具有相同的物理意义。

因此，不应仅仅为了让仿真中的物体停止运动，就随意增加关节阻尼来代替真实的接触摩擦。

## 19. 常见材料的摩擦系数

以下数值仅作为理想干燥接触条件下的粗略建模参考。

| 接触材料组合 | 示例滑动摩擦系数范围 |
|---|---:|
| 冰与冰 | 0.02～0.1 |
| 聚四氟乙烯与金属 | 0.04～0.2 |
| 木材与木材 | 0.2～0.6 |
| 塑料与金属 | 0.1～0.5 |
| 钢材与钢材 | 0.2～0.8 |
| 橡胶与干燥粗糙表面 | 0.6～1.2 |

这些数值不是 MuJoCo 官方材料预设，也不是经过统一实验条件测量的精确参数。

摩擦系数实际上属于接触材料组合，而不是某种材料自身的唯一属性。

同一个橡胶物体与玻璃、木材和金属接触时，可能具有完全不同的摩擦行为。

对于高精度机器人仿真，应当通过实验标定摩擦参数。

## 20. Real-to-Sim：如何测量真实物体的摩擦系数

### 20.1 倾斜平面实验

可以使用一个简单的倾斜平面测量最大静摩擦系数。

实验步骤：

1. 将真实物体放置在平面上。
2. 缓慢增加平面的倾斜角度。
3. 记录物体刚刚开始持续滑动时的倾角。
4. 根据临界倾角计算摩擦系数。

假设临界倾角为 θc，则：

$$
\boxed{\mu_s=\tan\theta_c}
$$

例如，当物体在 25° 时开始滑动：

$$
\mu_s=\tan25^\circ\approx0.466
$$

可以将 0.466 作为 MuJoCo 滑动摩擦参数的初始标定值。

但是，由于 MuJoCo 不独立设置静摩擦和动摩擦系数，因此还需要通过滑动过程进行进一步校准。

### 20.2 水平拉动实验

在水平桌面上使用测力计拉动物体。

记录：

- 物体开始滑动时的峰值拉力。
- 物体近似匀速滑动时的拉力。

如果拉力方向水平，则可以近似计算：

$$
\mu_s=\frac{F_{peak}}{mg}
$$

$$
\mu_k=\frac{F_{steady}}{mg}
$$

然后根据任务需求选择或拟合 MuJoCo 的有效摩擦参数。

### 20.3 根据运动轨迹辨识摩擦

如果能够通过相机获取真实物体的运动轨迹，可以将摩擦参数辨识表示为优化问题：

$$
\mu^*
=
\arg\min_{\mu}
\sum_{t=1}^{T}
\left\|
\mathbf{p}^{sim}_t(\mu)
-
\mathbf{p}^{real}_t
\right\|^2
$$

其中：

- psim：仿真物体的位置。
- preal：真实物体的位置。
- μ：待辨识的摩擦参数。

对于包含旋转的操作任务，还可以进一步加入物体朝向、角速度或者三维关键点轨迹误差。

需要注意，摩擦辨识可能与质量、惯性、接触柔顺性等其他参数发生耦合，因此应尽量控制其他实验变量。

## 21. 从几何重建到接触物理建模

在上一节中，我们将一个刚体的几何与惯性属性表示为：

$$
\mathcal{O}
=
(\mathcal{P},m,\mathbf{c},\mathbf{I})
$$

其中 P 表示物体的几何关键点集合。

但是，对于涉及接触的机器人操作任务，还需要描述物体之间的交互属性。

可以将两个物体之间的接触关系表示为：

$$
\mathcal{C}_{ij}
=
(\mathbf{p}_c,\mathbf{n},\boldsymbol{\mu}_{ij})
$$

其中：

- pc：接触点位置。
- n：接触法向。
- μij：物体 i 与物体 j 之间的有效摩擦参数。

这意味着：

物体的质量和惯性属于物体自身的属性，而摩擦更适合被理解为物体之间的交互属性。

可以进一步构建一个物理交互图：

$$
\mathcal{G}=(\mathcal{V},\mathcal{E})
$$

其中：

- 节点表示刚体及其几何、质量和惯性。
- 边表示物体之间的接触关系及其摩擦属性。

```mermaid
flowchart LR
    A[机器人夹爪] --- B[被操作物体]
    B --- C[桌面]
    A --- D[接触位置与法向]
    D --- B
    B --- E[接触摩擦属性]
    E --- C
```

对于基于关键点的机器人世界模型，这种表示方式提供了一个可能的扩展方向：

不仅建模物体关键点的位置和运动，还建模关键点所属物体之间的物理交互关系。

## 22. 动手实验

### 实验一：改变滑动摩擦系数

在倾斜平面实验中，将红色木块的摩擦系数依次修改为：

```xml
friction="0.05 0.005 0.0001"
```

```xml
friction="0.2 0.005 0.0001"
```

```xml
friction="0.5 0.005 0.0001"
```

观察木块的滑动行为。

判断实验结果是否符合：

$$
\mu_{critical}=\tan20^\circ
$$

### 实验二：验证摩擦参数合并规则

将倾斜平面的摩擦系数修改为：

```xml
friction="1.0 0.005 0.0001"
```

保持三个木块的摩擦参数不变。

由于 priority 相同，三个木块与平面的有效滑动摩擦系数都将变为 1.0。

观察三个木块是否基本保持静止。

### 实验三：验证 priority

在实验二的基础上，为三个木块的 geom 添加：

```xml
priority="1"
```

保持平面的 priority 为默认值 0。

此时，接触将使用木块自身的摩擦参数。

观察不同木块的滑动差异是否重新出现。

### 实验四：关闭滑动摩擦

将倾斜平面和三个木块的 condim 均修改为：

```xml
condim="1"
```

此时所有木块与倾斜平面之间的接触都不再产生切向摩擦力。

理想情况下，沿平面的滑动加速度为：

$$
a=g\sin\theta
$$

观察三个木块的运动差异。

### 实验五：关闭滚动摩擦

在滚动实验中，将所有球体和地面的 condim 修改为：

```xml
condim="3"
```

保持 friction 参数不变。

观察原本不同的滚动摩擦参数是否仍然能够产生明显的滚动阻力差异。

### 实验六：改变摩擦锥模型

分别使用：

```xml
<option cone="pyramidal"/>
```

以及：

```xml
<option cone="elliptic"/>
```

比较相同实验条件下的物体轨迹。

注意保留原来的 timestep 和 gravity 等其他 option 属性。

### 实验七：测量真实物体的摩擦系数

选择一个真实木块或者塑料盒。

通过倾斜平面实验估计其临界摩擦系数。

然后在 MuJoCo 中构建相同尺寸、质量和倾角的实验场景，比较真实物体与仿真物体的运动行为。

## 23. 常见问题

### friction 的三个参数分别是静摩擦、动摩擦和滚动摩擦吗？

不是。

三个参数分别是滑动摩擦、扭转摩擦和滚动摩擦。

### 为什么将物体摩擦系数设置得很小，物体仍然不滑动？

可能是因为与其接触的另一个 geom 具有更大的摩擦系数。

当两个 geom 的 priority 相同时，MuJoCo 会逐分量取较大的摩擦参数。

### 摩擦系数可以大于 1 吗？

可以。

摩擦系数并不是概率，因此不要求小于或等于 1。

某些材料组合可能具有大于 1 的有效摩擦系数。

### friction 越大越好吗？

不是。

过大的摩擦参数可能导致不真实的抓取稳定性、运动阻力以及更困难的接触约束求解。

### 为什么设置了滚动摩擦，球体仍然持续滚动？

首先检查实际接触维度是否为 6。

如果实际接触维度为 3，则滚动摩擦分量不会被启用。

### condim 越大越好吗？

不是。

更高的接触维度会引入更多接触约束。

应当根据具体任务需要选择合适的接触模型。

### 可以让物体具有完全无摩擦的接触吗？

可以使最终接触维度为 1。

例如，将两个参与接触的 geom 的 condim 均设置为 1，并且不使用覆盖该设置的显式接触对。

此时仍然具有法向接触作用，但没有切向摩擦力。

### 修改摩擦属性会改变物体质量吗？

不会。

摩擦属性描述接触交互，不会直接改变刚体的质量和惯性。

### 为什么真实机器人抓取成功，但仿真中抓取失败？

可能涉及多个因素：

- 摩擦参数不准确。
- 碰撞几何不准确。
- 夹爪驱动力不足。
- 物体质量或质心不准确。
- 接触柔顺性不同。
- 数值求解参数不合适。

因此，摩擦只是 Sim-to-Real 物理差距的一部分。

## 24. 本节总结

本节新增的核心知识为：

```xml
<geom friction="0.8 0.005 0.0001"/>
```

辅助属性为：

```xml
condim="3"
```

以及：

```xml
priority="0"
```

目前，我们已经能够从多个层面描述物体的物理属性。

| 知识编号 | 核心属性 | 描述内容 |
|---|---|---|
| MJCF-020 | mass | 质量 |
| MJCF-021 | density | 密度 |
| MJCF-022 | inertial | 质心与惯性 |
| MJCF-023 | friction | 接触摩擦 |

一个具有基本物理属性的动态物体可以表示为：

```xml
<body name="object"
      pos="0 0 0.5">

    <freejoint/>

    <inertial pos="0 0 0"
              mass="1.0"
              diaginertia="0.004 0.004 0.004"/>

    <geom type="sphere"
          size="0.1"
          friction="0.5 0.005 0.001"
          condim="6"
          rgba="0.2 0.5 0.9 1"/>

</body>
```

其中：

- freejoint 描述物体的运动自由度。
- inertial 描述物体自身的惯性属性。
- geom 描述物体的几何结构。
- friction 描述物体与其他几何体接触时的摩擦属性。
- condim 描述接触约束的维度。

本节最重要的三个理想物理关系为：

$$
\boxed{F_{f,max}=\mu F_n}
$$

$$
\boxed{\mu_{critical}=\tan\theta}
$$

$$
\boxed{N_{min}=\frac{mg}{2\mu}}
$$

它们分别对应接触摩擦、倾斜平面和双指夹持三个基础物理问题。

## 25. 掌握标准

- [ ] 理解静摩擦与动摩擦的区别。
- [ ] 能够正确解释 friction 的三个参数。
- [ ] 理解滑动摩擦、扭转摩擦和滚动摩擦。
- [ ] 掌握 condim 的四种取值。
- [ ] 理解两个 geom 之间摩擦参数的合并规则。
- [ ] 能够使用 priority 控制接触参数。
- [ ] 能够构建不同摩擦系数的倾斜平面实验。
- [ ] 能够构建滚动摩擦实验。
- [ ] 理解摩擦锥的基本物理含义。
- [ ] 理解摩擦对于机器人抓取稳定性的影响。
- [ ] 能够通过倾斜平面实验估计真实物体的摩擦系数。
- [ ] 理解摩擦、关节阻尼和惯性之间的区别。

## 26. 参考资料

- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — contact pair](https://mujoco.readthedocs.io/en/stable/XMLreference.html#contact-pair)
- [MuJoCo XML Reference — option](https://mujoco.readthedocs.io/en/stable/XMLreference.html#option)
- [MuJoCo Modeling — Contact Parameters](https://mujoco.readthedocs.io/en/stable/modeling.html#contact-parameters)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 27. 后续知识

通过本节学习，我们已经能够定义两个物体发生接触时的摩擦属性。

但是，在实际机器人仿真中，并不是所有几何体之间都应该发生碰撞。

例如：

- 机械臂相邻连杆之间可能需要忽略某些碰撞。
- 视觉模型不应该重复参与物理碰撞。
- 参考坐标系和辅助几何体不应该阻碍机器人运动。
- 夹爪需要与被操作物体发生碰撞，但可能需要忽略特定内部结构之间的碰撞。

因此，下一步需要学习如何控制哪些几何体可以发生碰撞，哪些几何体不可以发生碰撞。

下一节：MJCF-024：定义碰撞过滤规则（Collision Filtering）。