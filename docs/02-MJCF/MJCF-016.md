# MJCF-016：定义关节运动范围（Joint Limits）

<!--
知识资产登记
- 知识编号：MJCF-016
- 知识名称：定义关节运动范围
- 英文名称：Defining Joint Limits
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-002、MJCF-012、MJCF-013、MJCF-014、MJCF-015
- 核心属性：range、limited
- 复用属性：joint.type、joint.axis、joint.pos、compiler.angle
- 核心概念：关节限位、运动范围、关节空间、软约束
- 示例文件：scene.xml、main.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经掌握了如何定义关节的运动类型、关节锚点以及关节运动轴。

但是，目前创建的关节仍然缺少一个重要的物理属性：运动范围。

例如，一个旋转关节可以连续旋转，一个滑动关节可以沿指定方向不断移动。

然而，真实世界中的机械结构通常具有一定的运动限制：

- 机械臂的肘关节只能在一定角度范围内旋转。
- 平行夹爪的手指具有最大张开距离。
- 抽屉只能沿导轨移动一定距离。
- 人体的关节具有有限的活动范围。

为了在仿真环境中描述这些机械约束，MuJoCo 提供了关节限位（Joint Limits）机制。

本节将学习两个新的属性：`range` 和 `limited`。

## 1. 学习目标

- 理解关节运动范围的物理含义。
- 掌握 `range` 属性的使用方法。
- 掌握 `limited` 属性的使用方法。
- 理解旋转关节与滑动关节的限位单位。
- 理解球形关节的特殊限位方式。
- 理解关节限位与关节轴之间的关系。
- 能够为机械臂和夹爪设置合理的运动范围。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-002 | 定义仿真全局参数 | 设置重力与仿真步长 |
| MJCF-008 | 定义几何物体的朝向 | 理解角度单位 |
| MJCF-012 | 创建旋转关节 | 设置旋转角度范围 |
| MJCF-013 | 创建滑动关节 | 设置平移距离范围 |
| MJCF-014 | 创建球形关节 | 理解三维旋转限位 |
| MJCF-015 | 定义关节运动轴 | 理解运动正负方向 |
| CORE-004 | 启动 Viewer | 观察关节限位效果 |

## 3. 什么是关节限位

关节限位用于约束关节允许的运动范围。

对于一个单自由度关节，假设其关节位置为：

$$
q
$$

允许的最小位置为：

$$
q_{\min}
$$

允许的最大位置为：

$$
q_{\max}
$$

那么，理想的关节运动约束可以表示为：

$$
q_{\min}\leq q\leq q_{\max}
$$

例如，一个机械臂关节的旋转范围为：

$$
-90^\circ\leq q\leq90^\circ
$$

一个滑动关节的运动范围为：

$$
0\leq q\leq0.1\ \mathrm{m}
$$

需要注意，这里的 $q$ 表示关节坐标，而不是刚体在世界坐标系中的绝对位置。

在 MuJoCo 中，关节限位通过约束求解器实现，实际仿真中可能出现少量越界。因此，上述不等式描述的是理想约束目标，而不是严格的数值截断操作。

## 4. 核心代码：range

### 4.1 基本语法

```xml
range="min max"
```

其中：

- `min`：关节运动范围的下界。
- `max`：关节运动范围的上界。

例如：

```xml
<joint name="elbow_joint"
       type="hinge"
       axis="0 1 0"
       range="-90 90"/>
```

在使用角度制并启用限位的情况下，这个关节的允许旋转范围为 -90° 至 90°。

### 4.2 常见的运动范围

| range | 含义 |
|---|---|
| `-90 90` | 允许正负方向各旋转 90° |
| `0 90` | 允许从 0° 旋转至 90° |
| `-180 180` | 允许从 -180° 旋转至 180° |
| `0 0.1` | 对于滑动关节，允许移动 10 cm |
| `-0.05 0.05` | 对于滑动关节，允许双向各移动 5 cm |

需要结合关节类型判断 `range` 的物理含义。

## 5. 核心代码：limited

仅仅定义运动范围，还需要明确关节是否启用限位约束。

MuJoCo 使用 `limited` 属性控制这一行为。

### 5.1 启用关节限位

```xml
<joint type="hinge"
       axis="0 1 0"
       limited="true"
       range="-90 90"/>
```

其中：

```xml
limited="true"
```

表示启用关节限位。

### 5.2 禁用关节限位

```xml
<joint type="hinge"
       axis="0 1 0"
       limited="false"
       range="-90 90"/>
```

此时，虽然模型中定义了 `range`，但是该关节不会因为这个范围而受到限位约束。

### 5.3 自动判断

MuJoCo 还支持：

```xml
limited="auto"
```

这是该属性的默认设置。

当编译器的 `autolimits` 为 `true` 时，MuJoCo 可以根据是否定义了 `range` 自动判断是否启用关节限位。

例如：

```xml
<compiler autolimits="true"/>
```

```xml
<joint type="hinge"
       axis="0 1 0"
       range="-90 90"/>
```

在上述配置下，关节限位会自动启用。

如果关闭 `autolimits`，则需要根据模型配置显式声明 `limited`。

### 5.4 三种设置的区别

| limited | 含义 |
|---|---|
| `true` | 显式启用限位 |
| `false` | 显式禁用限位 |
| `auto` | 根据编译器设置和 range 自动判断 |

在基础学习阶段，建议使用显式写法：

```xml
limited="true"
range="-90 90"
```

这样可以清楚地区分两个属性的作用：

- `range` 定义限制范围。
- `limited` 决定是否启用限制。

## 6. 旋转关节的运动范围

### 6.1 对称旋转范围

```xml
<joint name="hinge_joint"
       type="hinge"
       axis="0 1 0"
       limited="true"
       range="-90 90"/>
```

假设模型使用角度制，并且关节参考位置为 0。

那么关节可以从参考配置向正负两个方向各旋转 90°。

```text
       -90°       0°       +90°
         │         │         │
         ├─────────●─────────┤
         下限     参考位置    上限
```

### 6.2 单向旋转范围

```xml
<joint name="door_joint"
       type="hinge"
       axis="0 0 1"
       limited="true"
       range="0 90"/>
```

该关节的允许位置范围为 0° 至 90°。

这种设置可以用于简化的门轴模型。

### 6.3 非对称旋转范围

```xml
<joint name="elbow_joint"
       type="hinge"
       axis="0 1 0"
       limited="true"
       range="-30 120"/>
```

关节运动范围不一定需要关于 0 对称。

实际机器人关节的上下限通常由机械结构和硬件设计决定。

### 6.4 角度单位

旋转关节的 `range` 使用的角度单位由 `compiler.angle` 决定。

使用角度制：

```xml
<compiler angle="degree"/>
```

```xml
<joint type="hinge"
       limited="true"
       range="-90 90"/>
```

使用弧度制：

```xml
<compiler angle="radian"/>
```

```xml
<joint type="hinge"
       limited="true"
       range="-1.570796 1.570796"/>
```

上述两种配置在数值精度允许的范围内等价。

因为：

$$
90^\circ=\frac{\pi}{2}\ \mathrm{rad}
$$

需要特别注意：

即使 MJCF 文件采用角度制，MuJoCo 编译后的旋转关节范围及运行时关节角度仍然使用弧度。

## 7. 滑动关节的运动范围

对于滑动关节，`range` 表示允许的关节位移范围。

### 7.1 单向滑动

```xml
<joint name="slider_joint"
       type="slide"
       axis="1 0 0"
       limited="true"
       range="0 0.2"/>
```

采用米作为长度单位时，该关节允许沿局部 X 轴正方向移动最多 20 cm。

```text
参考位置                         最大位移
   ●───────────────────────────────●
  0 m                            0.2 m
```

### 7.2 双向滑动

```xml
<joint name="slider_joint"
       type="slide"
       axis="1 0 0"
       limited="true"
       range="-0.1 0.1"/>
```

该关节可以从参考配置向两个方向各移动 10 cm。

总运动行程为：

$$
L=q_{\max}-q_{\min}
$$

因此：

$$
L=0.1-(-0.1)=0.2\ \mathrm{m}
$$

即总行程为 20 cm。

### 7.3 角度单位不会影响滑动距离

即使模型设置了：

```xml
<compiler angle="degree"/>
```

滑动关节的：

```xml
range="0 0.2"
```

仍然表示长度范围，而不是角度范围。

| 关节类型 | range 的物理量 | 常用单位 |
|---|---|---|
| hinge | 旋转角度 | degree / radian |
| slide | 平移距离 | m |
| ball | 相对参考配置的总旋转角度 | degree / radian |
| free | 不支持此类关节限位 | — |

## 8. 球形关节的运动范围

球形关节具有三个旋转自由度，因此它的限位方式与旋转关节不同。

例如：

```xml
<joint name="shoulder_joint"
       type="ball"
       limited="true"
       range="0 60"/>
```

假设模型使用角度制。

该配置表示球形关节相对于参考配置的总旋转角度受到 60° 的上限约束。

### 8.1 球形关节的特殊规则

对于球形关节，`range` 的第一个数值应为 0，第二个数值表示最大旋转角度。

```xml
range="0 60"
```

不能将其理解为普通旋转关节的正负角度范围。

### 8.2 不是三个欧拉角的独立限制

下面这种理解是不正确的：

```text
绕 X 轴最多旋转 60°
绕 Y 轴最多旋转 60°
绕 Z 轴最多旋转 60°
```

球形关节限制的是相对于参考配置的整体旋转角度，而不是三个欧拉角分别对应的上下界。

假设球形关节的单位四元数为：

$$
\mathbf{q}=(w,x,y,z)
$$

其对应的最短旋转角度可以表示为：

$$
\theta=2\arccos(|w|)
$$

理想的限位目标为：

$$
\theta\leq\theta_{\max}
$$

因此，如果需要分别限制肩关节的不同旋转方向，就需要进一步设计关节组合或其他约束机制。

本节暂不展开这些复杂结构。

## 9. 关节限位与关节轴的关系

在 MJCF-015 中，我们已经学习了 `axis` 如何定义关节坐标的正方向。

考虑以下滑动关节：

```xml
<joint type="slide"
       axis="1 0 0"
       limited="true"
       range="0 0.1"/>
```

在参考位移为 0 的情况下，刚体沿局部 X 轴正方向移动。

如果修改为：

```xml
<joint type="slide"
       axis="-1 0 0"
       limited="true"
       range="0 0.1"/>
```

那么刚体将沿局部 X 轴负方向移动。

虽然 `range` 完全相同，但是物理运动区域不同。

### 9.1 如何在反转关节轴后保持运动区域不变

原始配置：

```xml
axis="1 0 0"
range="0 0.1"
```

如果希望反转关节坐标的正方向，同时保持相同的物理运动区域，则需要修改为：

```xml
axis="-1 0 0"
range="-0.1 0"
```

在参考关节坐标为 0 的情况下，关节轴反转后，新的限位范围为：

$$
q'_{\min}=-q_{\max}
$$

$$
q'_{\max}=-q_{\min}
$$

这一知识对于机器人模型的坐标系转换非常重要。

例如，从 URDF 转换至 MJCF 时，如果改变了某个关节轴的方向，就需要同步检查关节限位、参考位置及控制信号的符号。

## 10. 创建关节限位对比实验

本节构建四个运动刚体：

- 一个不受限位约束的旋转关节。
- 一个具有角度限位的旋转关节。
- 一个不受限位约束的滑动关节。
- 一个具有距离限位的滑动关节。

通过对比实验观察限位约束对刚体运动的影响。

### 10.1 创建工程目录

```text
mjcf_016/
├── scene.xml
└── main.py
```

### 10.2 编写 scene.xml

```xml
<mujoco model="joint_limit_demo">

    <!-- MJCF-008：设置角度单位 -->
    <compiler angle="degree"/>

    <!-- MJCF-002：定义全局参数 -->
    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 固定地面 -->
        <geom name="floor"
              type="plane"
              size="3 3 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 实验 A：无限位旋转关节 -->
        <body name="unlimited_hinge"
              pos="-0.6 -0.5 1.2">

            <joint name="hinge_a"
                   type="hinge"
                   axis="0 1 0"
                   limited="false"/>

            <geom type="box"
                  size="0.2 0.03 0.03"
                  pos="0.2 0 0"
                  rgba="0.9 0.2 0.2 1"/>

        </body>

        <!-- 实验 B：有限位旋转关节 -->
        <body name="limited_hinge"
              pos="0.6 -0.5 1.2">

            <joint name="hinge_b"
                   type="hinge"
                   axis="0 1 0"
                   limited="true"
                   range="-45 45"/>

            <geom type="box"
                  size="0.2 0.03 0.03"
                  pos="0.2 0 0"
                  rgba="0.2 0.8 0.3 1"/>

        </body>

        <!-- 实验 C：无限位滑动关节 -->
        <body name="unlimited_slider"
              pos="-0.6 0.5 1.2">

            <joint name="slider_a"
                   type="slide"
                   axis="0 0 1"
                   limited="false"/>

            <geom type="box"
                  size="0.08 0.08 0.08"
                  rgba="0.9 0.2 0.2 1"/>

        </body>

        <!-- 实验 D：有限位滑动关节 -->
        <body name="limited_slider"
              pos="0.6 0.5 1.2">

            <joint name="slider_b"
                   type="slide"
                   axis="0 0 1"
                   limited="true"
                   range="-0.3 0"/>

            <geom type="box"
                  size="0.08 0.08 0.08"
                  rgba="0.2 0.8 0.3 1"/>

        </body>

    </worldbody>

</mujoco>
```

其中：

- 红色刚体表示没有启用关节限位。
- 绿色刚体表示启用了关节限位。

### 10.3 编写 main.py

继续复用之前的 Python 仿真程序。

```python
import mujoco
import mujoco.viewer

# CORE-002：加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-004：启动托管 Viewer
mujoco.viewer.launch(model, data)
```

本节不需要新增 Python API。

### 10.4 运行程序

在工程目录下执行：

```bash
python main.py
```

### 10.5 预期实验结果

| 实验对象 | 预期运动行为 |
|---|---|
| 红色连杆 | 在重力作用下自由摆动 |
| 绿色连杆 | 在接近 45° 时受到关节限位约束 |
| 红色滑块 | 沿 Z 轴下落，最终与地面接触 |
| 绿色滑块 | 下落约 30 cm 后受到关节限位约束 |

需要注意，红色连杆没有关节角度限制，并不意味着它一定会持续旋转。其实际运动仍然取决于重力、初始速度、惯性以及其他外力。

## 11. 如何计算有限位滑块的位置

考虑实验 D：

```xml
<body pos="0.6 0.5 1.2">

    <joint type="slide"
           axis="0 0 1"
           limited="true"
           range="-0.3 0"/>

    <geom type="box"
          size="0.08 0.08 0.08"/>

</body>
```

刚体参考高度为：

$$
z_0=1.2\ \mathrm{m}
$$

关节位移范围为：

$$
-0.3\leq q\leq0
$$

由于关节轴沿世界 Z 轴正方向，因此：

$$
z=z_0+q
$$

刚体中心的理想运动范围为：

$$
0.9\leq z\leq1.2
$$

几何体的半高度为：

$$
h=0.08\ \mathrm{m}
$$

因此，当关节到达下限时，滑块底面的理论高度为：

$$
z_{\mathrm{bottom}}
=0.9-0.08
=0.82\ \mathrm{m}
$$

这意味着绿色滑块不需要与任何实体支撑结构发生碰撞，就可以通过关节约束停留在空中。

这也是关节限位与碰撞约束之间的一个重要区别。

## 12. 关节限位与碰撞约束的区别

假设我们希望一个滑块只能移动 20 cm，可以考虑两种建模方式。

### 12.1 通过关节限位

```xml
<joint type="slide"
       axis="1 0 0"
       limited="true"
       range="0 0.2"/>
```

直接限制关节坐标的运动范围。

### 12.2 通过物理挡板

在滑块的运动路径两端创建固定几何体。

当滑块接触挡板时，通过碰撞产生接触约束。

```text
固定挡板                           固定挡板
   │                                  │
   │       ┌─────────┐                │
   │       │  滑块   │                │
   │       └─────────┘                │
   └──────────────────────────────────┘
```

### 12.3 两种方式的比较

| 属性 | 关节限位 | 碰撞约束 |
|---|---|---|
| 约束对象 | 关节坐标 | 几何体接触 |
| 是否需要挡板几何体 | 否 | 是 |
| 是否依赖碰撞检测 | 否 | 是 |
| 是否能够描述机械行程 | 是 | 是 |
| 是否能够描述实际接触过程 | 不直接描述 | 是 |

在机器人建模中，通常使用关节限位描述机械结构允许的运动范围，同时使用碰撞几何体描述机器人与环境之间的物理接触。

## 13. 关节限位不是数值截断

一个容易产生的误解是，MuJoCo 在每次仿真之后直接执行类似下面的操作：

```python
q = max(q_min, min(q, q_max))
```

实际上，MuJoCo 的物理限位并不是简单地修改关节位置。

它通过约束求解器计算相应的约束力，使关节运动受到限制。

因此，当关节受到较大的外力或者具有较高的运动速度时，可能出现：

- 少量超出限位范围。
- 到达限位时发生振荡。
- 在持续外力作用下产生一定的约束变形。

这与 MuJoCo 的软约束机制有关。

后续还可以通过以下属性调整限位约束的行为：

```xml
solreflimit
solimplimit
margin
```

本节暂时不需要掌握这些参数。

当前只需要理解：

**关节限位是一种物理约束，而不是简单的数值裁剪。**

## 14. 实际应用：平行夹爪的运动范围

平行夹爪通常具有两个可以沿相反方向平移的手指。

假设夹爪具有以下设计参数：

| 参数 | 数值 |
|---|---:|
| 最大开口宽度 | 8 cm |
| 最小开口宽度 | 0 cm |
| 单侧手指最大行程 | 4 cm |
| 手指厚度 | 2 cm |
| 手指长度 | 10 cm |

这里的开口宽度指两个手指内侧表面之间的距离。

### 14.1 左侧手指

```xml
<body name="left_finger"
      pos="-0.05 0 -0.07">

    <joint name="left_finger_joint"
           type="slide"
           axis="1 0 0"
           limited="true"
           range="0 0.04"/>

    <geom type="box"
          size="0.01 0.015 0.05"
          rgba="0.2 0.5 0.9 1"/>

</body>
```

左侧手指沿局部 X 轴正方向运动。

### 14.2 右侧手指

```xml
<body name="right_finger"
      pos="0.05 0 -0.07">

    <joint name="right_finger_joint"
           type="slide"
           axis="-1 0 0"
           limited="true"
           range="0 0.04"/>

    <geom type="box"
          size="0.01 0.015 0.05"
          rgba="0.2 0.5 0.9 1"/>

</body>
```

右侧手指沿局部 X 轴负方向运动。

### 14.3 夹爪开口宽度的数学关系

假设左右手指的关节位移分别为：

$$
q_l,\ q_r
$$

并且：

$$
0\leq q_l\leq0.04
$$

$$
0\leq q_r\leq0.04
$$

那么夹爪开口宽度为：

$$
w=0.08-q_l-q_r
$$

当两个关节同步运动时：

$$
q_l=q_r=q
$$

因此：

$$
\boxed{w=0.08-2q}
$$

对应关系如下：

| 单侧手指位移 | 夹爪开口宽度 |
|---:|---:|
| 0 cm | 8 cm |
| 1 cm | 6 cm |
| 2 cm | 4 cm |
| 3 cm | 2 cm |
| 4 cm | 0 cm |

### 14.4 完整夹爪模型

```xml
<mujoco model="parallel_gripper_limits">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 固定夹爪基座 -->
        <body name="gripper_base"
              pos="0 0 0.5">

            <geom name="base_geom"
                  type="box"
                  size="0.08 0.04 0.02"
                  rgba="0.4 0.4 0.4 1"/>

            <!-- 左侧手指 -->
            <body name="left_finger"
                  pos="-0.05 0 -0.07">

                <joint name="left_finger_joint"
                       type="slide"
                       axis="1 0 0"
                       limited="true"
                       range="0 0.04"/>

                <geom name="left_finger_geom"
                      type="box"
                      size="0.01 0.015 0.05"
                      rgba="0.2 0.5 0.9 1"/>

            </body>

            <!-- 右侧手指 -->
            <body name="right_finger"
                  pos="0.05 0 -0.07">

                <joint name="right_finger_joint"
                       type="slide"
                       axis="-1 0 0"
                       limited="true"
                       range="0 0.04"/>

                <geom name="right_finger_geom"
                      type="box"
                      size="0.01 0.015 0.05"
                      rgba="0.2 0.5 0.9 1"/>

            </body>

        </body>

    </worldbody>

</mujoco>
```

使用之前的 `main.py` 即可加载该模型。

可以通过 Viewer 对手指施加交互扰动，观察其允许的运动范围。

需要注意，目前这个模型只完成了夹爪的几何结构、运动方向以及运动范围定义。

它还不具备以下能力：

- 主动控制夹爪开合。
- 左右手指自动同步。
- 根据目标开口宽度进行控制。
- 控制抓取力。
- 根据物体接触状态调整动作。

这些能力需要通过后续的执行器、等式约束和机器人控制知识实现。

## 15. 如何读取模型中的关节限位

MuJoCo 将关节限位参数存储在 `MjModel` 中。

其中，两个相关属性为：

```python
model.jnt_range
```

```python
model.jnt_limited
```

| 属性 | 含义 |
|---|---|
| model.jnt_range | 各个关节的运动范围 |
| model.jnt_limited | 各个关节是否启用限位 |

使用第 10 节的实验场景，编写以下验证程序：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

print("Joint ranges:")
print(model.jnt_range)

print("Joint limits enabled:")
print(model.jnt_limited)
```

预期输出近似为：

```text
Joint ranges:

[[ 0.          0.        ]
 [-0.78539816  0.78539816]
 [ 0.          0.        ]
 [-0.3         0.        ]]

Joint limits enabled:

[0 1 0 1]
```

其中：

```text
-0.78539816 ≈ -45°
 0.78539816 ≈  45°
```

这进一步说明，即使 MJCF 中使用角度制，编译后的旋转关节范围仍然使用弧度。

对于没有启用限位的关节，即使 `jnt_range` 中存在数值，也不代表该关节正在受到限位约束。

因此，在读取关节限位时，应当同时检查 `jnt_range` 和 `jnt_limited`。

这里提前使用了少量 `MjModel` 数据读取知识，后续将在 STATE 模块中系统介绍。

## 16. 参数实验

### 实验一：禁用旋转关节限位

将绿色连杆的：

```xml
limited="true"
```

修改为：

```xml
limited="false"
```

保持：

```xml
range="-45 45"
```

重新运行程序。

观察绿色连杆是否仍然受到原来的角度限制。

### 实验二：改变旋转关节范围

分别设置：

```xml
range="-15 15"
```

```xml
range="-45 45"
```

```xml
range="-90 90"
```

观察不同限位范围对连杆摆动行为的影响。

### 实验三：改变滑动关节行程

将绿色滑块的运动范围分别设置为：

```xml
range="-0.1 0"
```

```xml
range="-0.3 0"
```

```xml
range="-0.5 0"
```

计算滑块中心的理论最低高度。

| range | 理论最低高度 |
|---|---:|
| `-0.1 0` | 1.1 m |
| `-0.3 0` | 0.9 m |
| `-0.5 0` | 0.7 m |

将计算结果与实际仿真现象进行比较。

### 实验四：反转关节轴

将绿色滑块的：

```xml
axis="0 0 1"
range="-0.3 0"
```

修改为：

```xml
axis="0 0 -1"
range="0 0.3"
```

观察两种配置的物理运动范围是否基本一致。

### 实验五：验证角度单位

将模型的角度单位修改为：

```xml
<compiler angle="radian"/>
```

同时将绿色连杆的运动范围修改为：

```xml
range="-0.78539816 0.78539816"
```

观察其运动范围是否与原来的 45° 限位基本一致。

### 实验六：修改夹爪最大闭合程度

保持夹爪的初始开口宽度为 8 cm，将两个手指的运动范围修改为：

```xml
range="0 0.03"
```

计算夹爪的理论最小开口宽度：

$$
w_{\min}=0.08-2\times0.03
$$

得到：

$$
w_{\min}=0.02\ \mathrm{m}
$$

即夹爪最小只能闭合至 2 cm。

## 17. 常见问题

### range 会改变关节的初始位置吗？

不会。

`range` 定义允许的运动范围，不负责设置关节初始状态。

如果初始关节配置位于限位范围之外，仿真开始后可能产生较大的约束力。

### range 必须包含 0 吗？

对于旋转关节和滑动关节，不一定。

但是，在本教程使用默认参考关节位置为 0 的情况下，建议让初始位置位于允许范围内。

否则，模型可能在仿真开始时就处于违反限位约束的状态。

### 可以使用 range="0 0" 固定关节吗？

不建议这样做。

启用限位时，通常要求有效的下界小于上界。

如果希望刚体完全固定在父刚体上，最直接的方法是不为该刚体添加关节。

### 旋转关节的 range 可以超过 360° 吗？

可以。

旋转关节使用标量角度表示关节位置，可以描述超过一整圈的累计旋转角度。

如果希望车轮连续旋转，通常直接禁用关节限位。

### 自由关节可以设置 range 吗？

自由关节不支持通过这里的 `range` 和 `limited` 机制分别限制六个自由度。

如果需要限制自由刚体的某些运动方向，可以考虑使用其他关节组合、等式约束或物理碰撞结构。

### 为什么关节超过了我设置的最大角度？

MuJoCo 的关节限位通过物理约束求解实现，并不是硬性的数值截断。

仿真步长、外力大小、运动速度以及约束参数都可能影响实际限位误差。

### 关节限位可以限制运动速度吗？

不能。

`range` 限制的是关节位置范围，而不是关节速度。

速度限制需要通过其他动力学或控制机制实现。

### 关节限位可以限制电机输出力矩吗？

不能。

关节运动范围与执行器输出力范围属于不同的概念。

执行器的控制范围、输出力范围将在后续控制模块中介绍。

### 修改 body.euler 后需要修改 range 吗？

不一定。

`range` 限制的是关节坐标，而不是世界坐标系中的绝对朝向。

但是，如果修改刚体参考朝向改变了实际机械结构的零位，就需要重新检查限位对应的物理运动区域。

## 18. 本节总结

本节新增的核心属性为：

```xml
limited="true"
range="min max"
```

一个完整的旋转关节建模模板为：

```xml
<joint name="hinge_joint"
       type="hinge"
       pos="0 0 0"
       axis="0 1 0"
       limited="true"
       range="-90 90"/>
```

一个完整的滑动关节建模模板为：

```xml
<joint name="slider_joint"
       type="slide"
       axis="1 0 0"
       limited="true"
       range="0 0.1"/>
```

至此，我们已经掌握了关节的五个基本建模属性。

| 属性 | 作用 |
|---|---|
| type | 定义运动类型 |
| pos | 定义关节锚点 |
| axis | 定义运动方向 |
| range | 定义运动范围 |
| limited | 决定是否启用限位 |

对于一个启用了限位的旋转关节，可以将其基本几何与运动约束抽象为：

$$
J_{\mathrm{hinge}}
=
(\mathbf{c},\hat{\mathbf{a}},q_{\min},q_{\max})
$$

对于滑动关节：

$$
J_{\mathrm{slide}}
=
(\hat{\mathbf{a}},q_{\min},q_{\max})
$$

其中：

- $\mathbf{c}$：关节锚点。
- $\hat{\mathbf{a}}$：单位关节轴。
- $q_{\min}$：关节运动下限。
- $q_{\max}$：关节运动上限。

这些属性共同描述了一个单自由度关节的基本运动学约束。

## 19. 掌握标准

- [ ] 理解关节限位的物理含义。
- [ ] 能够使用 range 定义关节运动范围。
- [ ] 能够使用 limited 启用或禁用限位。
- [ ] 理解 limited="auto" 的作用。
- [ ] 理解旋转关节和滑动关节的限位单位。
- [ ] 理解球形关节的特殊限位方式。
- [ ] 理解关节坐标与世界坐标的区别。
- [ ] 能够在反转关节轴时正确调整限位范围。
- [ ] 能够计算滑动关节的实际运动行程。
- [ ] 理解关节限位与碰撞约束的区别。
- [ ] 理解关节限位不是简单的数值截断。
- [ ] 能够为平行夹爪设置合理的运动范围。

## 20. 参考资料

- [MuJoCo XML Reference — joint](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-joint)
- [MuJoCo XML Reference — compiler](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo API Reference — Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 21. 后续知识

目前，我们已经能够构建具有独立运动能力的刚体，并为其定义运动类型、运动方向和运动范围。

但是，一个完整的机器人并不是由若干相互独立的刚体构成的。

例如，一台机械臂具有以下结构：

```text
Base
└── Link 1
    └── Link 2
        └── Link 3
            └── End Effector
```

当 Link 1 发生旋转时，Link 2、Link 3 以及末端执行器都会随之运动。

这种父子刚体之间的运动传递关系，是机器人运动学的基础。

因此，下一节将学习如何通过嵌套 body 构建刚体层级结构，并逐步建立机器人运动链。

下一节：MJCF-017：构建刚体层级结构（Body Hierarchy）。