# MJCF-022：定义刚体的惯性（Inertial）

<!--
知识资产登记
- 知识编号：MJCF-022
- 知识名称：定义刚体的惯性
- 英文名称：Inertial
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-008、MJCF-009、MJCF-010、MJCF-020、MJCF-021
- 核心元素：inertial
- 核心属性：mass、pos、diaginertia、fullinertia、quat
- 核心概念：质心、转动惯量、惯性张量、主惯性轴、惯性坐标系、平行轴定理
- 示例文件：scene.xml、main.py、test_inertia.py、torque_test.py
- 预计学习时间：25～35 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经能够通过 `mass` 和 `density` 定义物体的质量。

然而，质量并不能完整描述一个刚体的动力学属性。

例如，假设我们有两根长度和质量完全相同的杆：

- 第一根杆的质量主要集中在中心。
- 第二根杆的质量主要集中在两端。

当我们尝试旋转这两根杆时，会发现第二根杆更加难以改变其旋转状态。

虽然它们具有相同的质量，但由于质量在空间中的分布不同，因此具有不同的转动惯量。

对于机器人而言，机械臂连杆、末端执行器以及被操作物体的质量分布，都会影响机器人的动力学行为。

因此，我们需要一种更加完整的方式描述刚体的物理属性。

这就是 MuJoCo 中的 `inertial` 元素。

## 1. 学习目标

- 理解平动惯性与转动惯性的区别。
- 理解质心的物理含义。
- 掌握转动惯量的基本计算方法。
- 理解惯性张量与主惯性轴。
- 理解刚体坐标系与惯性坐标系的区别。
- 掌握 `inertial` 元素的基本使用方法。
- 能够显式定义刚体的质量、质心和转动惯量。
- 理解 MuJoCo 自动推断惯性与手动定义惯性的区别。
- 为后续机器人动力学建模建立基础。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-008 | 定义几何物体的朝向 | 理解惯性坐标系朝向 |
| MJCF-009 | 创建刚体 | 理解惯性的所属实体 |
| MJCF-010 | 理解刚体与几何体的关系 | 理解惯性推断 |
| MJCF-012 | 创建旋转关节 | 观察旋转动力学 |
| MJCF-020 | 定义物体的质量 | 理解平动惯性 |
| MJCF-021 | 定义物体的密度 | 理解质量分布 |

## 3. 从平动惯性到转动惯性

### 3.1 平动运动

根据牛顿第二定律：

$$
\mathbf{F}=m\mathbf{a}
$$

其中：

- F：合力。
- m：质量。
- a：线加速度。

因此：

$$
\mathbf{a}=\frac{\mathbf{F}}{m}
$$

质量描述物体抵抗平动速度变化的能力。

### 3.2 旋转运动

对于绕固定轴旋转的刚体，可以建立类似的关系：

$$
\tau=I\alpha
$$

其中：

- τ：绕该轴的合力矩。
- I：绕该轴的转动惯量。
- α：角加速度。

因此：

$$
\boxed{\alpha=\frac{\tau}{I}}
$$

转动惯量描述物体抵抗绕某一轴的旋转速度变化的能力。

需要注意，上述标量公式适用于固定轴旋转等简化情况。一般三维刚体旋转还需要考虑惯性张量和角速度耦合。

### 3.3 两种运动的对比

| 物理量 | 平动运动 | 旋转运动 |
|---|---|---|
| 位置 | x | θ |
| 速度 | v | ω |
| 加速度 | a | α |
| 驱动力 | F | τ |
| 惯性参数 | m | I |
| 基本关系 | F = ma | τ = Iα |
| 惯性单位 | kg | kg·m² |

可以将转动惯量理解为旋转运动中与质量相对应的物理量。

但是，质量是一个标量，而转动惯量与所选择的旋转轴有关。

## 4. 什么是质心

质心（Center of Mass，CoM）是描述物体质量空间分布的重要参考位置。

对于由多个离散质量组成的系统，其质心可以表示为：

$$
\boxed{
\mathbf{c}
=
\frac{\sum_{i=1}^{N}m_i\mathbf{p}_i}
{\sum_{i=1}^{N}m_i}
}
$$

对于连续质量分布的物体：

$$
\mathbf{c}
=
\frac{1}{m}
\int_V \mathbf{p}\rho(\mathbf{p})\,dV
$$

### 4.1 均匀物体的质心

对于均匀实心球体、长方体和圆柱体，质心通常位于其几何中心。

例如：

```xml
<body name="block">

    <geom type="box"
          size="0.1 0.05 0.03"
          mass="1.0"/>

</body>
```

在默认惯性推断条件下，该刚体的质心位于：

$$
\mathbf{c}=(0,0,0)
$$

### 4.2 非均匀物体的质心

考虑一个由两个质量组成的刚体：

| 组成部分 | 质量 | X 坐标 |
|---|---:|---:|
| 左侧 | 0.2 kg | -0.3 m |
| 右侧 | 0.8 kg | 0.3 m |

质心位置为：

$$
c_x=
\frac{0.2(-0.3)+0.8(0.3)}
{0.2+0.8}
$$

因此：

$$
\boxed{c_x=0.18\ \mathrm{m}}
$$

质心偏向质量较大的一侧。

### 4.3 质心不一定是几何中心

对于真实物体，例如：

- 锤子。
- 带有电机的机械臂连杆。
- 装有液体的瓶子。
- 内部包含电池的设备。

其质量分布通常不是均匀的。

因此，几何中心、刚体坐标系原点和质心可能位于不同位置。

## 5. 什么是转动惯量

假设一个质点的质量为 m，其到旋转轴的垂直距离为 r。

该质点绕旋转轴的转动惯量为：

$$
\boxed{I=mr^2}
$$

对于多个离散质点：

$$
I=\sum_{i=1}^{N}m_ir_i^2
$$

对于连续刚体：

$$
\boxed{I=\int r^2\,dm}
$$

由此可以发现，转动惯量取决于两个因素：

- 物体的质量。
- 质量到旋转轴的距离。

并且距离以平方的形式影响转动惯量。

例如，一个质量为 1 kg 的质点：

| 到旋转轴的距离 | 转动惯量 |
|---:|---:|
| 0.1 m | 0.01 kg·m² |
| 0.2 m | 0.04 kg·m² |
| 0.3 m | 0.09 kg·m² |
| 0.4 m | 0.16 kg·m² |

当距离增加到原来的两倍时，转动惯量增加到原来的四倍。

这也是为什么质量集中在物体两端时，物体通常更加难以绕中心的垂直轴旋转。

## 6. 常见几何体的转动惯量

以下公式均针对均匀实心物体，并且旋转轴经过物体质心。

### 6.1 球体（Sphere）

假设球体质量为 m，半径为 r。

由于球体具有旋转对称性，因此经过质心的任意方向的转动惯量相同。

$$
\boxed{
I_x=I_y=I_z=\frac{2}{5}mr^2
}
$$

例如：

```xml
<geom type="sphere"
      size="0.1"
      mass="1.0"/>
```

其转动惯量为：

$$
I_x=I_y=I_z
=
\frac{2}{5}\times1\times0.1^2
$$

即：

$$
\boxed{
I_x=I_y=I_z=0.004\ \mathrm{kg\cdot m^2}
}
$$

### 6.2 长方体（Box）

假设长方体沿 X、Y、Z 方向的实际尺寸分别为 Lx、Ly、Lz。

其主转动惯量为：

$$
I_x=\frac{m}{12}(L_y^2+L_z^2)
$$

$$
I_y=\frac{m}{12}(L_x^2+L_z^2)
$$

$$
I_z=\frac{m}{12}(L_x^2+L_y^2)
$$

由于 MuJoCo 中 box 的 size 使用半尺寸：

```xml
<geom type="box"
      size="a b c"/>
```

因此：

$$
L_x=2a,\quad L_y=2b,\quad L_z=2c
$$

可以进一步得到：

$$
\boxed{
I_x=\frac{m}{3}(b^2+c^2)
}
$$

$$
\boxed{
I_y=\frac{m}{3}(a^2+c^2)
}
$$

$$
\boxed{
I_z=\frac{m}{3}(a^2+b^2)
}
$$

例如：

```xml
<geom type="box"
      size="0.2 0.05 0.05"
      mass="1.0"/>
```

其实际尺寸为：

$$
0.4\times0.1\times0.1\ \mathrm{m}
$$

计算得到：

$$
I_x\approx0.001667
$$

$$
I_y\approx0.014167
$$

$$
I_z\approx0.014167
$$

可以发现，绕长方体自身的 X 轴旋转，比绕 Y 轴或 Z 轴旋转更加容易。

### 6.3 圆柱体（Cylinder）

假设圆柱体半径为 r，实际高度为 L，并且圆柱轴沿 Z 轴。

其转动惯量为：

$$
I_x=I_y=\frac{m}{12}(3r^2+L^2)
$$

$$
I_z=\frac{1}{2}mr^2
$$

由于 MuJoCo 中圆柱体的 size 为：

```xml
<geom type="cylinder"
      size="r h"/>
```

其中 h 为半高度，因此：

$$
L=2h
$$

得到：

$$
\boxed{
I_x=I_y=\frac{m}{12}(3r^2+4h^2)
}
$$

$$
\boxed{
I_z=\frac{1}{2}mr^2
}
$$

### 6.4 椭球体（Ellipsoid）

假设椭球体三个半轴长度分别为 a、b、c。

其主转动惯量为：

$$
I_x=\frac{m}{5}(b^2+c^2)
$$

$$
I_y=\frac{m}{5}(a^2+c^2)
$$

$$
I_z=\frac{m}{5}(a^2+b^2)
$$

### 6.5 常用公式总结

| 几何体 | Ix | Iy | Iz |
|---|---|---|---|
| 球体 | 2mr²/5 | 2mr²/5 | 2mr²/5 |
| 长方体 | m(b²+c²)/3 | m(a²+c²)/3 | m(a²+b²)/3 |
| 圆柱体 | m(3r²+4h²)/12 | m(3r²+4h²)/12 | mr²/2 |
| 椭球体 | m(b²+c²)/5 | m(a²+c²)/5 | m(a²+b²)/5 |

表格中的 a、b、c、r、h 均与对应 MuJoCo 基础几何体的 size 参数一致。

## 7. 从转动惯量到惯性张量

在三维空间中，一个刚体可以绕任意方向旋转。

因此，仅使用一个转动惯量标量，无法完整描述刚体的旋转惯性。

通常使用一个 3 × 3 的矩阵描述刚体的惯性属性：

$$
\mathbf{I}
=
\begin{bmatrix}
I_{xx} & I_{xy} & I_{xz}\\
I_{xy} & I_{yy} & I_{yz}\\
I_{xz} & I_{yz} & I_{zz}
\end{bmatrix}
$$

该矩阵称为惯性张量（Inertia Tensor）。

这里的惯性张量以质心为参考点，并在某个指定坐标系下表达。

其一般定义为：

$$
\mathbf{I}
=
\int
\left(
\|\mathbf{r}\|^2\mathbf{E}
-
\mathbf{r}\mathbf{r}^{T}
\right)
dm
$$

其中：

- r：质量微元相对于质心的位置。
- E：3 × 3 单位矩阵。

对角线元素表示绕对应坐标轴的转动惯量。

非对角线元素描述质量分布所产生的惯性耦合，例如：

$$
I_{xy}=-\int xy\,dm
$$

在一般三维刚体动力学中，力矩与角速度、角加速度之间的关系为：

$$
\boldsymbol{\tau}
=
\mathbf{I}\dot{\boldsymbol{\omega}}
+
\boldsymbol{\omega}
\times
(\mathbf{I}\boldsymbol{\omega})
$$

这里假设惯性张量和相关向量均在随刚体旋转的坐标系中表达，力矩以质心为参考点。

完整的刚体旋转动力学将在后续 DYN 模块中学习。

本节只需要理解：三维刚体的旋转惯性需要使用矩阵描述。

## 8. 主惯性轴与主转动惯量

惯性张量是一个实对称矩阵，因此可以通过特征值分解表示为：

$$
\mathbf{I}
=
\mathbf{R}
\boldsymbol{\Lambda}
\mathbf{R}^{T}
$$

其中：

$$
\boldsymbol{\Lambda}
=
\begin{bmatrix}
I_1&0&0\\
0&I_2&0\\
0&0&I_3
\end{bmatrix}
$$

- I1、I2、I3：主转动惯量。
- R：由主惯性轴构成的旋转矩阵。

如果选择一个坐标系，使其三个坐标轴分别与主惯性轴对齐，那么惯性张量就可以表示为对角矩阵。

$$
\boxed{
\mathbf{I}_{principal}
=
\operatorname{diag}(I_1,I_2,I_3)
}
$$

这也是 MuJoCo 使用 `diaginertia` 描述刚体惯性的基础。

对于均匀长方体，如果刚体坐标轴与长方体的几何轴对齐，那么刚体坐标轴就是一组主惯性轴。

对于质量分布不规则的物体，其主惯性轴可能与几何坐标轴不同。

如果存在相同的主转动惯量，对应的主惯性轴方向可能不是唯一的。

## 9. 刚体坐标系与惯性坐标系

在 MuJoCo 中，一个刚体可以涉及多个不同的坐标系。

### 9.1 刚体坐标系（Body Frame）

由 body 的位置和朝向定义。

例如：

```xml
<body name="link"
      pos="0 0 1"
      euler="0 0 30">
```

刚体坐标系主要用于：

- 定义子刚体的位置。
- 定义 geom 的局部位置。
- 定义 joint 的位置和方向。
- 定义 site 的位置。
- 描述刚体之间的运动关系。

### 9.2 惯性坐标系（Inertial Frame）

惯性坐标系具有两个重要特征：

- 坐标系原点位于刚体质心。
- 坐标轴与刚体的主惯性轴对齐。

惯性坐标系主要用于描述刚体的动力学属性。

### 9.3 两种坐标系之间的关系

假设：

- B：刚体坐标系。
- I：惯性坐标系。
- W：世界坐标系。

惯性坐标系相对于刚体坐标系的变换可以表示为：

$$
{}^B\mathbf{T}_I
=
\begin{bmatrix}
{}^B\mathbf{R}_I & {}^B\mathbf{c}\\
0&1
\end{bmatrix}
$$

其中：

- c：质心在刚体坐标系中的位置。
- R：惯性坐标系相对于刚体坐标系的朝向。

如果已知刚体在世界坐标系中的位姿，则惯性坐标系的世界位姿为：

$$
\boxed{
{}^W\mathbf{T}_I
=
{}^W\mathbf{T}_B
{}^B\mathbf{T}_I
}
$$

特别地，世界坐标系中的质心位置为：

$$
{}^W\mathbf{c}
=
{}^W\mathbf{R}_B
{}^B\mathbf{c}
+
{}^W\mathbf{p}_B
$$

需要特别注意：

刚体坐标系原点不一定是质心，关节锚点也不一定是质心。

例如，机械臂连杆的刚体坐标系通常定义在关节附近，而质心可能位于连杆中间。

## 10. 使用 inertial 定义刚体惯性

在 MJCF 中，可以通过 `inertial` 元素显式定义刚体的动力学属性。

基本语法：

```xml
<body name="object">

    <inertial pos="0 0 0"
              mass="1.0"
              diaginertia="0.004 0.004 0.004"/>

    <geom type="sphere"
          size="0.1"/>

</body>
```

其中：

| 属性 | 含义 |
|---|---|
| pos | 质心在刚体坐标系中的位置 |
| mass | 刚体总质量 |
| diaginertia | 三个主转动惯量 |
| quat | 惯性坐标系相对于刚体坐标系的朝向 |
| fullinertia | 在刚体坐标系中表达的完整惯性张量 |

需要注意：

`inertial` 是 body 的子元素，而不是 geom 的子元素。

其描述的是整个刚体的动力学属性，而不是某一个几何体的物理属性。

## 11. 使用 pos 定义质心

例如：

```xml
<body name="link"
      pos="0 0 1">

    <inertial pos="0.2 0 0"
              mass="1.0"
              diaginertia="0.002 0.015 0.015"/>

    <geom type="box"
          size="0.2 0.05 0.05"
          pos="0.2 0 0"/>

</body>
```

该模型具有以下三个参考位置：

| 参考位置 | 刚体局部坐标 |
|---|---|
| 刚体原点 | (0, 0, 0) |
| 几何中心 | (0.2, 0, 0) |
| 质心 | (0.2, 0, 0) |

在初始状态下，刚体原点的世界坐标为：

$$
(0,0,1)
$$

质心的世界坐标为：

$$
(0.2,0,1)
$$

如果将 inertial 的 pos 修改为：

```xml
pos="0.3 0 0"
```

那么质心将向 X 轴正方向移动。

但是：

- 刚体坐标系不会发生变化。
- geom 的位置不会发生变化。
- 物体的视觉几何结构不会发生变化。
- 刚体的动力学属性会发生变化。

因此，可以在不修改视觉模型的情况下，改变刚体的质量分布参数。

## 12. 使用 diaginertia 定义主转动惯量

基本语法：

```xml
<inertial pos="0 0 0"
          mass="1.0"
          diaginertia="0.001 0.01 0.01"/>
```

其中：

```xml
diaginertia="0.001 0.01 0.01"
```

表示惯性坐标系下的惯性张量为：

$$
\mathbf{I}_I=
\begin{bmatrix}
0.001&0&0\\
0&0.01&0\\
0&0&0.01
\end{bmatrix}
$$

单位为 kg·m²。

### 12.1 定义惯性坐标系朝向

如果没有显式指定惯性坐标系朝向，其默认朝向与刚体坐标系一致。

也可以通过 quat 指定朝向：

```xml
<inertial pos="0 0 0"
          quat="0.70710678 0 0 0.70710678"
          mass="1.0"
          diaginertia="0.001 0.01 0.01"/>
```

上述四元数表示惯性坐标系相对于刚体坐标系绕 Z 轴旋转 90°。

因此，原本沿惯性坐标系 X 轴的较小转动惯量，现在对应刚体坐标系的 Y 轴。

在刚体坐标系下，惯性张量可以表示为：

$$
\boxed{
\mathbf{I}_B
=
{}^B\mathbf{R}_I
\mathbf{I}_I
({}^B\mathbf{R}_I)^T
}
$$

这说明，即使三个主转动惯量保持不变，改变主惯性轴的方向也可能改变刚体绕指定方向旋转时的动力学响应。

## 13. 使用 fullinertia 定义完整惯性张量

如果已经获得一个物体在刚体坐标系下、以质心为参考点的完整惯性张量，可以使用 `fullinertia`。

基本语法：

```xml
<inertial pos="0 0 0"
          mass="1.0"
          fullinertia="0.02 0.03 0.04 0.005 0 0"/>
```

六个参数的排列顺序为：

```text
Ixx Iyy Izz Ixy Ixz Iyz
```

因此，上述代码对应：

$$
\mathbf{I}_B=
\begin{bmatrix}
0.02&0.005&0\\
0.005&0.03&0\\
0&0&0.04
\end{bmatrix}
$$

MuJoCo 会在模型编译过程中对该惯性张量进行特征值分解，从而获得：

- 三个主转动惯量。
- 主惯性轴方向。
- 对应的惯性坐标系朝向。

因此，以下两种方式在数学上可以表达相同的惯性属性：

```text
方式一：diaginertia + quat

方式二：fullinertia
```

使用 fullinertia 时，应让 MuJoCo 根据完整张量确定惯性坐标系朝向，不需要再额外指定 quat。

在同一个 inertial 元素中，不应同时使用 diaginertia 和 fullinertia。

### 13.1 如何选择

| 使用场景 | 推荐方式 |
|---|---|
| 基础几何体 | 自动推断 |
| 已知三个主转动惯量 | diaginertia |
| 已知主惯性轴朝向 | diaginertia + quat |
| CAD 软件输出完整惯性张量 | fullinertia |
| 已知真实机器人连杆动力学参数 | 根据参数格式选择 |

## 14. MuJoCo 如何自动推断惯性

在之前的教程中，我们经常使用以下代码：

```xml
<body name="ball"
      pos="0 0 1">

    <freejoint/>

    <geom type="sphere"
          size="0.1"
          mass="1.0"/>

</body>
```

虽然没有显式定义 inertial，但是 MuJoCo 依然能够正常进行动力学仿真。

这是因为在默认编译配置下，MuJoCo 可以根据 geom 的以下属性推断刚体惯性：

- 几何类型。
- 几何尺寸。
- 几何位置。
- 几何朝向。
- 质量或密度。

对于上述球体，MuJoCo 可以推断：

$$
m=1.0
$$

$$
\mathbf{c}=(0,0,0)
$$

$$
\mathbf{I}
=
\operatorname{diag}(0.004,0.004,0.004)
$$

因此，在默认惯性推断规则下，以下两种模型具有相同的质量和惯性。

### 14.1 自动推断方式

```xml
<body name="ball">

    <freejoint/>

    <geom type="sphere"
          size="0.1"
          mass="1.0"/>

</body>
```

### 14.2 显式定义方式

```xml
<body name="ball">

    <freejoint/>

    <inertial pos="0 0 0"
              mass="1.0"
              diaginertia="0.004 0.004 0.004"/>

    <geom type="sphere"
          size="0.1"/>

</body>
```

在默认 compiler 配置下，一旦显式定义 inertial，MuJoCo 就会使用该刚体惯性参数，而不再根据 geom 自动推断该刚体的质量和惯性。

可以将其理解为：

```mermaid
flowchart TD
    A[读取 body] --> B{是否显式定义 inertial}
    B -->|是| C[读取刚体质量]
    C --> D[读取质心和惯性张量]
    B -->|否| E[读取参与惯性推断的 geom]
    E --> F[计算各 geom 的质量和惯性]
    F --> G[计算刚体总质量和质心]
    G --> H[合并惯性张量]
    D --> I[生成刚体动力学参数]
    H --> I
```

上述流程基于默认的惯性推断配置。

MuJoCo 还可以通过 compiler 的 `inertiafromgeom` 属性改变这一行为，相关模型编译配置将在后续教程中学习。

## 15. 平行轴定理

在机器人动力学建模中，关节旋转轴通常不经过连杆质心。

因此，需要理解如何将质心处的转动惯量转换为其他平行轴上的转动惯量。

对于质量为 m 的刚体，假设：

- Ic：经过质心的旋转轴上的转动惯量。
- d：目标旋转轴与质心旋转轴之间的垂直距离。

根据平行轴定理：

$$
\boxed{
I_p=I_c+md^2
}
$$

例如，一个质量为 1 kg、长度为 0.4 m 的理想均匀细杆。

绕质心垂直轴旋转时：

$$
I_c=\frac{1}{12}mL^2
$$

即：

$$
I_c\approx0.013333
$$

如果旋转轴移动到杆的一端：

$$
d=\frac{L}{2}=0.2
$$

则：

$$
I_p=0.013333+1\times0.2^2
$$

得到：

$$
\boxed{
I_p\approx0.053333\ \mathrm{kg\cdot m^2}
}
$$

因此，绕细杆端点旋转时的转动惯量，是绕质心旋转时的四倍。

### 15.1 三维形式

对于完整惯性张量，平行轴定理可以表示为：

$$
\boxed{
\mathbf{I}_p
=
\mathbf{I}_c
+
m
\left(
\|\mathbf{d}\|^2\mathbf{E}
-
\mathbf{d}\mathbf{d}^{T}
\right)
}
$$

其中 d 为参考点与质心之间的位移向量，两个惯性张量需要在方向一致的坐标轴下表达。

### 15.2 在 MuJoCo 中的注意事项

MuJoCo 的 inertial 元素要求定义的是以刚体质心为参考点的惯性参数。

因此，如果已经知道一个连杆绕关节轴的转动惯量，不能直接将其作为 diaginertia 填入。

正确的方式是：

- 设置质心位置。
- 设置质心处的主转动惯量。
- 让 MuJoCo 根据关节位置和刚体运动关系计算动力学。

否则可能重复计算质心偏移所产生的惯性贡献。

## 16. 多几何体刚体的惯性推断

假设一个刚体由 N 个几何体组成。

第 i 个几何体具有：

- 质量 mi。
- 局部质心 ci。
- 质心处的惯性张量 Ii。
- 相对于刚体坐标系的朝向 Ri。

首先计算刚体总质量：

$$
m=\sum_{i=1}^{N}m_i
$$

然后计算刚体质心：

$$
\mathbf{c}
=
\frac{\sum_i m_i\mathbf{c}_i}{m}
$$

定义每个几何体相对于刚体质心的偏移：

$$
\mathbf{d}_i=\mathbf{c}_i-\mathbf{c}
$$

最终，整个刚体在其质心处、以刚体坐标轴表达的惯性张量为：

$$
\boxed{
\mathbf{I}
=
\sum_{i=1}^{N}
\left[
\mathbf{R}_i\mathbf{I}_i\mathbf{R}_i^T
+
m_i
\left(
\|\mathbf{d}_i\|^2\mathbf{E}
-
\mathbf{d}_i\mathbf{d}_i^T
\right)
\right]
}
$$

这个公式实际上包含两个步骤：

1. 将各个几何体的惯性张量转换到统一坐标轴下。
2. 使用平行轴定理，将各个几何体的惯性转换到整个刚体的质心处，然后累加。

对于符合惯性推断条件的基础几何体，MuJoCo 可以自动完成类似的计算。

需要注意，多个重叠 geom 的质量与惯性贡献可能被重复累加，因此自动推断并不总是等价于真实物体的质量分布。

## 17. 完整实验：相同质量、不同转动惯量

为了更加直观地理解转动惯量，本节构建三个具有相同外观、相同质量，但不同转动惯量的旋转物体。

### 17.1 实验设计

三个物体均具有：

- 相同的几何尺寸。
- 相同的质量。
- 相同的质心位置。
- 相同的旋转关节。
- 相同的外部力矩。

仅改变它们的惯性参数。

| 物体 | 质量 | Z 轴转动惯量 |
|---|---:|---:|
| 红色物体 | 1 kg | 0.004 kg·m² |
| 绿色物体 | 1 kg | 0.012 kg·m² |
| 蓝色物体 | 1 kg | 0.024 kg·m² |

这里通过显式 inertial 构造不同的等效质量分布，而不是通过修改可见几何结构实现。

### 17.2 创建工程目录

```text
mjcf_022/
├── scene.xml
├── main.py
├── test_inertia.py
└── torque_test.py
```

### 17.3 编写 scene.xml

```xml
<mujoco model="inertia_demo">

    <option timestep="0.002"
            gravity="0 0 0"/>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 小转动惯量 -->
        <body name="small_inertia"
              pos="-0.6 0 0.5">

            <joint name="joint_small"
                   type="hinge"
                   axis="0 0 1"
                   damping="0"/>

            <inertial pos="0 0 0"
                      mass="1.0"
                      diaginertia="0.002 0.004 0.004"/>

            <geom type="box"
                  size="0.2 0.05 0.05"
                  rgba="0.9 0.2 0.2 1"/>

            <site pos="0.18 0 0.06"
                  size="0.015"
                  rgba="1 1 0 1"/>

        </body>

        <!-- 中等转动惯量 -->
        <body name="medium_inertia"
              pos="0 0 0.5">

            <joint name="joint_medium"
                   type="hinge"
                   axis="0 0 1"
                   damping="0"/>

            <inertial pos="0 0 0"
                      mass="1.0"
                      diaginertia="0.002 0.012 0.012"/>

            <geom type="box"
                  size="0.2 0.05 0.05"
                  rgba="0.2 0.8 0.3 1"/>

            <site pos="0.18 0 0.06"
                  size="0.015"
                  rgba="1 1 0 1"/>

        </body>

        <!-- 大转动惯量 -->
        <body name="large_inertia"
              pos="0.6 0 0.5">

            <joint name="joint_large"
                   type="hinge"
                   axis="0 0 1"
                   damping="0"/>

            <inertial pos="0 0 0"
                      mass="1.0"
                      diaginertia="0.002 0.024 0.024"/>

            <geom type="box"
                  size="0.2 0.05 0.05"
                  rgba="0.2 0.5 0.9 1"/>

            <site pos="0.18 0 0.06"
                  size="0.015"
                  rgba="1 1 0 1"/>

        </body>

    </worldbody>

</mujoco>
```

这里使用了之前学习的 site，为每一个物体添加方向标记。

由于 site 不参与刚体惯性推断，因此不会影响实验所设置的惯性参数。

同时关闭重力和关节阻尼，使实验更加接近理想固定轴旋转模型。

### 17.4 编写 main.py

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

此时可以观察到三个几何尺寸相同的物体。

由于没有施加外力矩，且初始角速度为零，因此三个物体都不会主动旋转。

接下来通过 Python 对三个旋转关节施加相同的力矩。

## 18. 实验：相同力矩下的旋转运动

### 18.1 理论分析

对三个物体的旋转关节分别施加：

$$
\tau=0.01\ \mathrm{N\cdot m}
$$

根据固定轴旋转关系：

$$
\alpha=\frac{\tau}{I}
$$

得到：

| 物体 | 转动惯量 | 角加速度 |
|---|---:|---:|
| 红色 | 0.004 | 2.500 rad/s² |
| 绿色 | 0.012 | 0.833 rad/s² |
| 蓝色 | 0.024 | 0.417 rad/s² |

假设初始角速度为零，持续施加力矩 0.5 秒。

根据：

$$
\omega=\alpha t
$$

以及：

$$
\theta=\frac{1}{2}\alpha t^2
$$

可以得到：

| 物体 | 最终角速度 | 旋转角度 |
|---|---:|---:|
| 红色 | 1.250 rad/s | 17.90° |
| 绿色 | 0.417 rad/s | 5.97° |
| 蓝色 | 0.208 rad/s | 2.98° |

### 18.2 编写 torque_test.py

```python
import time
import numpy as np
import mujoco
import mujoco.viewer

# 加载模型
model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 实验参数
torque = 0.01
duration = 0.5

# 当前模型只有三个单自由度旋转关节
assert model.nv == 3
assert model.nq == 3

# 对三个关节施加相同的广义力矩
data.qfrc_applied[:] = torque

# 计算仿真步数
steps = round(duration / model.opt.timestep)

with mujoco.viewer.launch_passive(model, data) as viewer:

    for _ in range(steps):

        if not viewer.is_running():
            break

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

    # 清除外部力矩
    data.qfrc_applied[:] = 0

    print("Simulation time:", data.time)
    print("Joint angles (rad):", data.qpos)
    print("Joint angles (deg):", np.rad2deg(data.qpos))
    print("Joint velocities:", data.qvel)

    # 保持最终画面，不再推进物理仿真
    while viewer.is_running():
        viewer.sync()
        time.sleep(0.02)
```

Windows 或 Linux：

```bash
python torque_test.py
```

macOS：

```bash
mjpython torque_test.py
```

预期结果：

- 红色物体旋转角度最大。
- 绿色物体旋转角度居中。
- 蓝色物体旋转角度最小。

由于 MuJoCo 使用离散时间数值积分，实际旋转角度可能与连续时间解析结果存在小幅差异。

这里使用的 `data.qfrc_applied` 用于设置广义外力。对于 hinge joint，其对应的广义力为力矩。

相关状态变量和广义力的完整知识将在后续 STATE 和 DYN 模块中学习。

## 19. 读取 MuJoCo 中的刚体惯性参数

MJCF 模型编译完成后，刚体的质量和惯性信息保存在 MjModel 中。

| 属性 | 含义 | 数据形状 |
|---|---|---|
| model.body_mass | 刚体质量 | (nbody,) |
| model.body_ipos | 局部质心位置 | (nbody, 3) |
| model.body_iquat | 局部惯性坐标系朝向 | (nbody, 4) |
| model.body_inertia | 主转动惯量 | (nbody, 3) |

其中，body_inertia 保存的是三个主转动惯量，而不是完整的 3 × 3 惯性张量。

### 19.1 编写 test_inertia.py

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

body_names = [
    "small_inertia",
    "medium_inertia",
    "large_inertia"
]

for name in body_names:

    body = model.body(name)

    print("Body:", name)
    print("Mass:", body.mass)
    print("Center of mass:", body.ipos)
    print("Inertial quaternion:", body.iquat)
    print("Principal inertia:", body.inertia)
    print("-" * 40)
```

运行：

```bash
python test_inertia.py
```

预期输出：

```text
Body: small_inertia
Mass: [1.]
Center of mass: [0. 0. 0.]
Inertial quaternion: [1. 0. 0. 0.]
Principal inertia: [0.002 0.004 0.004]

Body: medium_inertia
Mass: [1.]
Center of mass: [0. 0. 0.]
Inertial quaternion: [1. 0. 0. 0.]
Principal inertia: [0.002 0.012 0.012]

Body: large_inertia
Mass: [1.]
Center of mass: [0. 0. 0.]
Inertial quaternion: [1. 0. 0. 0.]
Principal inertia: [0.002 0.024 0.024]
```

### 19.2 读取世界坐标系下的质心

MjModel 中保存的是刚体的局部惯性参数。

如果希望读取当前仿真状态下的世界坐标系质心位置，可以使用：

```python
data.xipos
```

惯性坐标系在世界坐标系下的朝向可以通过：

```python
data.ximat
```

获得。

例如：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 更新运动学及相关派生状态
mujoco.mj_forward(model, data)

body_id = model.body("small_inertia").id

print("Body position:")
print(data.xpos[body_id])

print("World center of mass:")
print(data.xipos[body_id])

print("World inertial orientation:")
print(data.ximat[body_id].reshape(3, 3))
```

需要区分：

| 属性 | 坐标系 |
|---|---|
| model.body_ipos | 刚体局部坐标系 |
| model.body_iquat | 惯性坐标系相对于刚体坐标系 |
| data.xpos | 世界坐标系中的刚体原点 |
| data.xipos | 世界坐标系中的质心 |
| data.ximat | 惯性坐标系在世界坐标系下的朝向 |

### 19.3 还原完整惯性张量

如果希望获得世界坐标系下、以质心为参考点的惯性张量，可以使用：

```python
import numpy as np

principal_inertia = model.body_inertia[body_id]

I_local = np.diag(principal_inertia)

R = data.ximat[body_id].reshape(3, 3)

I_world = R @ I_local @ R.T

print(I_world)
```

这实际上就是前面学习的惯性张量坐标变换。

## 20. 实际应用：构建机械臂连杆的惯性模型

假设我们希望构建一个简化的机械臂连杆。

已知参数如下：

| 参数 | 数值 |
|---|---:|
| 连杆长度 | 0.4 m |
| 连杆宽度 | 0.08 m |
| 连杆高度 | 0.06 m |
| 连杆质量 | 1.2 kg |
| 质心位置 | (0.2, 0, 0) m |

假设该连杆为均匀实心长方体。

根据长方体转动惯量公式：

$$
I_x
=
\frac{1.2}{12}
(0.08^2+0.06^2)
$$

得到：

$$
I_x=0.001
$$

同理：

$$
I_y=0.01636
$$

$$
I_z=0.01664
$$

因此，可以显式构建该连杆：

```xml
<body name="robot_link"
      pos="0 0 0.6">

    <joint name="shoulder_joint"
           type="hinge"
           axis="0 1 0"
           damping="0.1"/>

    <inertial pos="0.2 0 0"
              mass="1.2"
              diaginertia="0.001 0.01636 0.01664"/>

    <geom name="link_geom"
          type="box"
          size="0.2 0.04 0.03"
          pos="0.2 0 0"
          rgba="0.2 0.5 0.9 1"/>

    <site name="link_end"
          pos="0.4 0 0"
          size="0.02"
          rgba="1 0 0 1"/>

</body>
```

这里分别定义了：

- joint：连杆的运动自由度。
- inertial：连杆的动力学属性。
- geom：连杆的几何与碰撞属性。
- site：连杆末端的参考位置。

对于该连杆，绕 Y 轴关节旋转时的等效转动惯量还需要考虑质心偏移。

根据平行轴定理：

$$
I_{joint}
=
I_y+md^2
$$

即：

$$
I_{joint}
=
0.01636+1.2\times0.2^2
$$

得到：

$$
\boxed{
I_{joint}=0.06436\ \mathrm{kg\cdot m^2}
}
$$

但是，在 inertial 中仍然应填写质心处的主转动惯量，而不是直接填写关节处的等效转动惯量。

对于多关节机械臂，整个系统的等效惯性还会受到其他连杆、关节配置和运动耦合的影响。

## 21. 惯性参数必须满足物理约束

并不是任意三个正数都能够组成合理的刚体主转动惯量。

对于非退化的三维刚体，主转动惯量应当为正，并满足三角不等式：

$$
I_x+I_y\geq I_z
$$

$$
I_y+I_z\geq I_x
$$

$$
I_z+I_x\geq I_y
$$

例如：

```xml
diaginertia="0.01 0.01 0.01"
```

是一组满足上述条件的参数。

而：

```xml
diaginertia="0.001 0.001 0.1"
```

则不满足：

$$
0.001+0.001\geq0.1
$$

因此不是一组物理合理的主转动惯量。

MuJoCo 在模型编译过程中会检查相关惯性参数的有效性。

如果惯性参数不合理，可能导致：

- 模型编译失败。
- 动力学行为异常。
- 数值求解困难。
- 机器人控制不稳定。

对于完整惯性张量，还需要满足对称性和正定性等条件。

MuJoCo 提供了 compiler 的 `balanceinertia` 等相关配置，但不建议将自动修正作为替代真实惯性建模的方法。

## 22. 实际应用：Real-to-Sim 物理属性建模

对于真实物体，仅仅重建其三维几何结构并不足以完整描述物体的物理行为。

一个刚体的基础惯性属性可以表示为：

$$
\boldsymbol{\theta}_{inertial}
=
(m,\mathbf{c},\mathbf{I})
$$

其中：

- m：总质量。
- c：质心。
- I：质心处的惯性张量。

如果使用对称惯性张量的六个独立元素进行表示，那么刚体的基础惯性参数可以写成一个十维参数向量：

$$
\boldsymbol{\theta}
=
\begin{bmatrix}
m&
c_x&
c_y&
c_z&
I_{xx}&
I_{yy}&
I_{zz}&
I_{xy}&
I_{xz}&
I_{yz}
\end{bmatrix}^{T}
$$

这是刚体惯性参数的一种直接表达方式。

在机器人动力学参数辨识中，也经常使用质量一阶矩 mc 和相对于指定刚体原点的惯性张量构造线性参数化形式，两种表达需要进行相应转换。

### 22.1 不同参数的获取方式

| 参数 | 常见获取方式 |
|---|---|
| 几何结构 | 三维扫描、CAD、视觉重建 |
| 质量 | 电子秤测量 |
| 质心 | CAD、平衡实验、静态力矩测量 |
| 转动惯量 | CAD、摆动实验、动力学参数辨识 |
| 主惯性轴 | 惯性张量特征值分解 |

### 22.2 Real-to-Sim 建模流程

```mermaid
flowchart TD
    A[真实物体] --> B[三维几何重建]
    A --> C[测量质量]
    A --> D[估计质心]
    A --> E[估计惯性张量]
    B --> F[构建视觉与碰撞模型]
    C --> G[构建 inertial]
    D --> G
    E --> G
    F --> H[完整刚体模型]
    G --> H
    H --> I[动力学仿真]
    I --> J[真实运动对比与参数校准]
```

对于通过三维重建得到的 mesh，即使其几何结构非常准确，也无法仅凭外部几何确定内部质量分布。

例如，一个外观完全相同的瓶子，可能是：

- 空瓶。
- 装满水的瓶子。
- 装有其他材料的瓶子。

它们的几何外观可能相似，但质量、质心和转动惯量可能不同。

对于液体发生明显晃动的情况，固定刚体惯性参数也只能提供近似描述。

因此，几何重建与动力学参数辨识是 Real-to-Sim 建模中两个不同但相互关联的任务。

## 23. 从几何表示到物理表示

对于基于关键点的机器人操作系统，可以使用一个点集描述物体的几何结构：

$$
\mathcal{P}
=
\{\mathbf{p}_1,\mathbf{p}_2,\ldots,\mathbf{p}_N\}
$$

但是，几何关键点本身并不能唯一确定物体的惯性属性。

可以进一步将刚体表示为：

$$
\boxed{
\mathcal{O}
=
(\mathcal{P},m,\mathbf{c},\mathbf{I})
}
$$

如果已知作用在物体上的外力及其作用点，可以计算相对于质心的力矩：

$$
\boldsymbol{\tau}
=
(\mathbf{p}_{contact}-\mathbf{c})
\times\mathbf{F}
$$

其中：

- pcontact：接触点。
- c：质心位置。
- F：接触力。

上述三个向量需要在统一坐标系下表达。

这建立了以下关系：

```text
物体几何关键点
        ↓
确定接触位置与力臂
        ↓
机器人施加接触力
        ↓
产生合力与力矩
        ↓
结合质量与惯性张量
        ↓
产生平动与旋转运动
        ↓
物体关键点发生空间变化
```

因此，接触点描述了机器人与物体发生物理交互的位置，而惯性属性决定了物体如何响应这些物理交互。

对于 Point-based World Model，可以考虑通过物体的历史运动和交互信息估计隐含的物理属性，而不是假设仅通过静态几何就能够确定未来运动。

这为后续构建物理感知的物体状态表示提供了一种思路。

## 24. 动手实验

### 实验一：比较自动推断与显式惯性

构建一个均匀实心球体：

```xml
<body name="ball">

    <freejoint/>

    <geom type="sphere"
          size="0.1"
          mass="1.0"/>

</body>
```

读取：

```python
print(model.body("ball").inertia)
```

理论结果为：

```text
[0.004 0.004 0.004]
```

然后添加：

```xml
<inertial pos="0 0 0"
          mass="1.0"
          diaginertia="0.004 0.004 0.004"/>
```

重新加载模型，验证两种方式得到的刚体惯性是否一致。

### 实验二：验证显式 inertial 的优先级

在上述显式 inertial 模型中，将 geom 的质量修改为：

```xml
mass="10.0"
```

保持 inertial 中的：

```xml
mass="1.0"
```

在默认编译配置下，重新读取刚体质量。

预期刚体质量仍然为 1.0 kg。

### 实验三：改变质心位置

构建一个具有旋转关节的连杆：

```xml
<body name="link"
      pos="0 0 1">

    <joint type="hinge"
           axis="0 1 0"/>

    <inertial pos="0.2 0 0"
              mass="1.0"
              diaginertia="0.002 0.015 0.015"/>

    <geom type="box"
          size="0.2 0.05 0.05"
          pos="0.2 0 0"/>

</body>
```

将其放置在包含重力的场景中。

分别将质心位置修改为：

```xml
pos="0.1 0 0"
```

```xml
pos="0.2 0 0"
```

```xml
pos="0.3 0 0"
```

观察连杆在重力作用下的旋转行为。

由于质心偏移同时影响重力矩和关节等效转动惯量，因此角加速度不一定随质心距离单调增加。

### 实验四：改变转动惯量

在第 17 节的实验模型中，将红色物体的：

```xml
diaginertia="0.002 0.004 0.004"
```

修改为：

```xml
diaginertia="0.002 0.008 0.008"
```

保持质量和外部力矩不变。

重新运行：

```bash
python torque_test.py
```

预期红色物体的角加速度变为原来的一半。

### 实验五：改变惯性坐标系朝向

对于以下惯性定义：

```xml
<inertial pos="0 0 0"
          mass="1.0"
          diaginertia="0.002 0.01 0.01"/>
```

分别使用：

```xml
quat="1 0 0 0"
```

以及：

```xml
quat="0.70710678 0 0.70710678 0"
```

第二个四元数将惯性坐标系绕 Y 轴旋转 90°。

对于绕刚体 Z 轴旋转的 hinge joint，其对应的转动惯量将从 0.01 变为 0.002 kg·m²。

在其他条件相同的情况下，角加速度将增加到原来的五倍。

### 实验六：验证尺度与惯性的关系

构建一个均匀立方体：

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      density="600"/>
```

读取质量和主转动惯量。

然后将尺寸扩大两倍：

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      density="600"/>
```

保持密度不变。

根据上一节学习的尺度变化规律：

$$
m'=2^3m=8m
$$

$$
I'=2^5I=32I
$$

验证 MuJoCo 自动推断的结果。

### 实验七：构建一个具有真实惯性参数的物体

选择一个简单的真实物体，例如木块。

测量：

- 物体长度。
- 物体宽度。
- 物体高度。
- 物体质量。

假设其材料分布均匀，计算三个主转动惯量。

分别使用自动推断和显式 inertial 两种方式构建模型，并比较两种模型的动力学参数。

## 25. 常见问题

### inertial 是必须的吗？

不是。

在默认编译配置下，如果没有显式定义 inertial，MuJoCo 可以根据符合条件的 geom 自动推断刚体质量和惯性。

### inertial 和 geom 的 mass 有什么区别？

geom 的 mass 描述几何体参与惯性推断时使用的质量。

inertial 的 mass 则直接描述整个刚体的质量。

### inertial 的 pos 是世界坐标吗？

不是。

它表示质心在所属刚体局部坐标系中的位置。

### diaginertia 是绕关节轴的转动惯量吗？

不是。

它表示以刚体质心为原点、沿主惯性轴方向的三个主转动惯量。

### 转动惯量越大，物体越重吗？

不一定。

质量相同的物体可以具有不同的转动惯量，因为转动惯量还取决于质量分布和旋转轴。

### 可以只改变质心，不改变物体外观吗？

可以。

显式修改 inertial 的 pos 不会改变 geom 的位置。

### inertial 的 quat 会改变物体外观吗？

不会。

它改变的是惯性坐标系相对于刚体坐标系的朝向，而不是视觉几何体的朝向。

### 为什么机器人连杆通常需要显式 inertial？

因为真实连杆内部可能包含电机、减速器、线缆和其他结构。

使用简单几何体和均匀密度推断得到的惯性参数，可能无法准确描述真实连杆的质量分布。

### 惯性张量能够描述摩擦吗？

不能。

惯性张量描述刚体的旋转惯性，而摩擦描述接触过程中抵抗相对运动的作用。

两者属于不同的物理属性。

### 从 CAD 导出的惯性张量可以直接使用吗？

需要先确认：

- 长度和质量单位是否一致。
- 惯性张量是否以质心为参考点。
- 惯性张量在哪个坐标系下表达。
- 非对角线元素的符号约定是否一致。
- CAD 坐标系与 MuJoCo 刚体坐标系是否一致。

完成必要的坐标变换和单位转换后，才能正确使用。

例如：

$$
1\ \mathrm{kg\cdot mm^2}
=
10^{-6}\ \mathrm{kg\cdot m^2}
$$

## 26. 本节总结

本节新增的核心知识为：

```xml
<inertial pos="0 0 0"
          mass="1.0"
          diaginertia="0.004 0.004 0.004"/>
```

它用于显式定义刚体的惯性属性。

目前，我们已经能够从多个层面描述一个仿真刚体：

```text
body
├── joint
│   ├── type
│   ├── axis
│   ├── range
│   └── damping
│
├── inertial
│   ├── mass
│   ├── pos
│   ├── quat
│   └── diaginertia / fullinertia
│
├── geom
│   ├── type
│   ├── size
│   ├── pos
│   ├── rgba
│   └── mass / density
│
└── site
    ├── pos
    ├── quat
    └── size
```

其中，geom 的 mass 和 density 用于自动惯性推断；在默认配置下，显式 inertial 会覆盖所属刚体的几何体惯性推断。

本节最重要的物理关系为：

$$
\boxed{\mathbf{F}=m\mathbf{a}}
$$

$$
\boxed{\tau=I\alpha}
$$

$$
\boxed{I=\int r^2\,dm}
$$

$$
\boxed{I_p=I_c+md^2}
$$

以及惯性张量的坐标变换：

$$
\boxed{
\mathbf{I}_B
=
\mathbf{R}\mathbf{I}_I\mathbf{R}^{T}
}
$$

至此，我们已经能够通过以下三个核心物理知识描述刚体的基础惯性属性。

| 知识编号 | 核心属性 | 描述内容 |
|---|---|---|
| MJCF-020 | mass | 物体质量 |
| MJCF-021 | density | 根据材料与体积推断质量 |
| MJCF-022 | inertial | 质量、质心、转动惯量及主惯性轴 |

## 27. 掌握标准

- [ ] 理解质量与转动惯量之间的区别。
- [ ] 理解质心的物理含义。
- [ ] 能够计算基础几何体的转动惯量。
- [ ] 理解惯性张量为什么是一个矩阵。
- [ ] 理解主惯性轴和主转动惯量。
- [ ] 理解刚体坐标系与惯性坐标系的区别。
- [ ] 能够使用 inertial 定义刚体质量。
- [ ] 能够使用 inertial.pos 定义局部质心。
- [ ] 能够使用 diaginertia 定义主转动惯量。
- [ ] 理解 fullinertia 的参数排列方式。
- [ ] 理解平行轴定理。
- [ ] 理解自动推断与显式定义惯性的区别。
- [ ] 能够读取 MuJoCo 编译后的刚体惯性参数。
- [ ] 能够为简单机械臂连杆建立惯性模型。
- [ ] 理解真实物体几何重建与惯性参数辨识的区别。

## 28. 参考资料

- [MuJoCo XML Reference — inertial](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-inertial)
- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — compiler](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 29. 后续知识

通过质量、密度和惯性的学习，我们已经能够描述单个刚体的基础惯性属性。

但是，机器人操作不仅涉及单个物体的运动，还涉及机器人与物体、物体与物体之间的接触。

例如：

- 机器人能否稳定抓住杯子。
- 木块在桌面上是否容易被推动。
- 物体在倾斜平面上是否发生滑动。
- 圆柱体在桌面上滚动时如何受到阻力。
- 夹爪是否能够通过摩擦力克服物体重力。

这些问题都涉及一个新的物理属性：摩擦。

下一节：MJCF-023：定义物体的摩擦属性（Friction）。