# MJCF-P004：构建双关节机械臂（Two-Link Robotic Arm）

<!--
知识资产登记
- 知识编号：MJCF-P004
- 知识名称：构建双关节机械臂
- 英文名称：Building a Two-Link Robotic Arm
- 知识层级：L2 组合知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：CORE-P001、MJCF-009、MJCF-012、MJCF-015、MJCF-016、MJCF-017、MJCF-018、MJCF-019、MJCF-P002、MJCF-P003
- 新增核心 API：无
- 复用知识：body、geom、joint、site、axis、range、limited、damping
- 核心概念：固定基座、机器人连杆、串联运动链、末端执行器、关节空间、任务空间、工作空间
- 示例文件：scene.xml、main.py、test_kinematics.py、workspace.py
- 预计学习时间：30～40 分钟
- 验证状态：待本地运行验证
-->

在前面的两个综合实践项目中，我们分别构建了单摆和双摆仿真环境。

从物理结构上看，双摆已经具备了双关节串联机械臂的基本形式。但是，双摆主要用于研究被动动力学行为，而机械臂的最终目的是通过主动控制完成特定任务。

因此，本节将从经典物理系统转向机器人系统，构建一个具有固定基座、两个旋转关节、两段连杆和末端执行器参考坐标系的机械臂。

本节暂时不引入执行器，而是优先完成机械臂的结构建模，并验证其运动学关系。

这是因为一个完整的机器人系统可以逐层构建：

```text
机器人几何结构
    ↓
机器人运动结构
    ↓
机器人动力学模型
    ↓
机器人执行器
    ↓
机器人控制系统
    ↓
机器人操作策略
```

我们不需要一次掌握整个机器人系统，而是可以将其拆解为不同层次的知识模块。

## 1. 学习目标

- 能够独立构建双关节串联机械臂。
- 理解固定基座、关节、连杆和末端执行器之间的关系。
- 能够合理设计机器人局部坐标系。
- 能够设置机器人关节限位。
- 理解机器人关节空间与任务空间。
- 能够计算机械臂的正运动学。
- 能够分析机械臂的理论工作空间。
- 能够通过 MuJoCo 验证机械臂的运动学模型。
- 为后续机器人控制和策略学习建立基础仿真环境。

## 2. 知识模块组合

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 构建基座和连杆 |
| MJCF-005 | 定义几何物体的位置 | 设置连杆局部位置 |
| MJCF-006 | 定义几何物体的尺寸 | 设置机器人几何参数 |
| MJCF-007 | 定义几何物体的颜色 | 区分机器人结构 |
| MJCF-009 | 创建刚体 | 定义机器人连杆 |
| MJCF-010 | 理解刚体与几何体的关系 | 构建复合连杆 |
| MJCF-012 | 创建旋转关节 | 定义机器人自由度 |
| MJCF-015 | 定义关节运动轴 | 设置关节旋转方向 |
| MJCF-016 | 定义关节运动范围 | 设置机械臂关节限位 |
| MJCF-017 | 构建刚体层级结构 | 构建串联运动链 |
| MJCF-018 | 定义关节阻尼 | 设置被动阻尼 |
| MJCF-019 | 定义参考位置与标记点 | 定义末端执行器坐标系 |
| MJCF-P003 | 构建双摆 | 复用双关节运动结构 |
| CORE-P001 | 构建完整仿真程序 | 运行机器人仿真 |

## 3. 分析机械臂的结构

### 3.1 机械臂的基本组成

一个最简单的双关节串联机械臂包含：

```text
Base
  │
Joint 1
  │
Link 1
  │
Joint 2
  │
Link 2
  │
End Effector
```

其中：

| 组成部分 | 英文名称 | 主要作用 |
|---|---|---|
| 基座 | Base | 固定机器人 |
| 第一关节 | Joint 1 | 控制第一连杆的旋转 |
| 第一连杆 | Link 1 | 连接两个关节 |
| 第二关节 | Joint 2 | 控制第二连杆的相对旋转 |
| 第二连杆 | Link 2 | 连接第二关节和末端 |
| 末端执行器 | End Effector | 执行具体操作任务 |

本节使用两个旋转关节，因此该机械臂也可以称为 2R 机械臂。

R 表示 Revolute Joint，即旋转关节。

类似地：

- RR：两个旋转关节。
- RP：一个旋转关节和一个滑动关节。
- PR：一个滑动关节和一个旋转关节。
- PP：两个滑动关节。

通过不同类型关节的组合，可以构建不同的机器人运动结构。

### 3.2 双摆与机械臂的区别

| 属性 | 双摆 | 双关节机械臂 |
|---|---|---|
| 串联运动结构 | 有 | 有 |
| 固定基座 | 有 | 有 |
| 旋转关节 | 2 | 2 |
| 关节限位 | 通常不设置 | 通常设置 |
| 末端坐标系 | 可选 | 通常需要 |
| 主动执行器 | 通常没有 | 通常具有 |
| 主要目的 | 研究物理运动 | 完成操作任务 |

从建模角度来看，两者共享大量基础知识。

本节构建的是尚未安装执行器的机械臂结构模型。

## 4. 确定机器人设计参数

### 4.1 几何参数

| 参数 | 符号 | 数值 |
|---|---|---:|
| 基座半径 | R | 0.12 m |
| 基座高度 | H | 0.20 m |
| 第一连杆长度 | L1 | 0.40 m |
| 第二连杆长度 | L2 | 0.30 m |
| 连杆宽度 | W | 0.06 m |
| 连杆厚度 | D | 0.06 m |
| 关节外壳半径 | r | 0.045 m |

### 4.2 关节参数

| 参数 | Joint 1 | Joint 2 |
|---|---|---|
| 关节类型 | hinge | hinge |
| 运动轴 | Z 轴 | Z 轴 |
| 最小角度 | -150° | -135° |
| 最大角度 | 150° | 135° |
| 初始角度 | 0° | 0° |
| 阻尼 | 0.1 | 0.1 |

与上一节双摆不同，本节选择两个关节均绕 Z 轴旋转。

因此，机械臂在水平 XY 平面内运动。

这种设计能够减少重力对关节运动的直接影响，使我们更加专注于运动学结构。

## 5. 建立机器人坐标系

### 5.1 世界坐标系

采用以下坐标系约定：

- X 轴：机器人初始伸展方向。
- Y 轴：水平侧向。
- Z 轴：竖直向上。

机器人基座固定于地面。

### 5.2 基座坐标系

将基座坐标系原点设置在地面中心：

$$
\mathbf{p}_{base}^{W}
=
\begin{bmatrix}
0\\
0\\
0
\end{bmatrix}
$$

基座高度为 0.2 m，因此第一关节中心设置在：

$$
\mathbf{p}_{joint_1}^{W}
=
\begin{bmatrix}
0\\
0\\
0.2
\end{bmatrix}
$$

### 5.3 第一连杆坐标系

将第一连杆坐标系原点设置在第一关节中心。

在初始配置下，第一连杆沿局部 X 轴正方向延伸。

```text
             Y1
             ↑
             │
Joint 1      O────────────● Joint 2
                          → X1
                 L1
```

第一连杆末端的局部坐标为：

$$
\mathbf{p}_{joint_2}^{B_1}
=
\begin{bmatrix}
L_1\\
0\\
0
\end{bmatrix}
$$

### 5.4 第二连杆坐标系

第二连杆坐标系原点位于第二关节中心。

因此：

```xml
<body name="link_2"
      pos="0.4 0 0">
```

这里的 0.4 m 是第一连杆长度。

第二连杆同样沿其局部 X 轴正方向延伸。

### 5.5 末端执行器坐标系

将末端参考坐标系设置在第二连杆末端：

```xml
<site name="ee"
      pos="0.3 0 0"
      size="0.015"/>
```

末端执行器坐标系通常也称为：

- End-Effector Frame。
- Tool Frame。
- TCP（Tool Center Point）参考坐标系。

严格来说，TCP 是工具上的参考点，Tool Frame 则同时描述参考点的位置和坐标轴朝向。

本节使用 site 同时定义末端参考位置和朝向。

## 6. 构建机器人层级结构

机械臂的 MJCF 层级结构为：

```text
worldbody
├── floor
└── base
    ├── base_geom
    └── link_1
        ├── joint_1
        ├── shoulder_geom
        ├── link_1_geom
        ├── shoulder_site
        └── link_2
            ├── joint_2
            ├── elbow_geom
            ├── link_2_geom
            ├── elbow_site
            └── ee
```

这里存在三个重要关系。

第一，base 没有定义 joint，因此固定于世界环境。

第二，link_1 通过 joint_1 相对于 base 旋转。

第三，link_2 通过 joint_2 相对于 link_1 旋转。

最终形成一条完整的串联运动链。

## 7. 构建固定基座

复用 MJCF-009 创建刚体：

```xml
<body name="base"
      pos="0 0 0">

</body>
```

在基座内部创建圆柱体：

```xml
<geom name="base_geom"
      type="cylinder"
      size="0.12 0.1"
      pos="0 0 0.1"
      rgba="0.25 0.25 0.3 1"/>
```

圆柱体的实际高度为：

$$
2\times0.1=0.2\ \mathrm{m}
$$

其底面位于地面，顶面位于：

$$
z=0.2\ \mathrm{m}
$$

由于 base 没有定义关节，因此整个基座固定于世界环境。

## 8. 构建第一关节和第一连杆

### 8.1 创建第一连杆刚体

```xml
<body name="link_1"
      pos="0 0 0.2">

</body>
```

该 body 的原点位于基座顶部。

### 8.2 创建第一旋转关节

```xml
<joint name="joint_1"
       type="hinge"
       pos="0 0 0"
       axis="0 0 1"
       limited="true"
       range="-150 150"
       damping="0.1"/>
```

该关节允许第一连杆绕局部 Z 轴旋转。

关节运动范围为：

$$
q_1\in[-150^\circ,150^\circ]
$$

### 8.3 创建关节外壳

```xml
<geom name="shoulder_geom"
      type="cylinder"
      size="0.045 0.04"
      rgba="0.2 0.2 0.25 1"/>
```

圆柱体的中心位于关节原点。

这里的关节外壳只是一个简化的机械结构几何体，不代表真实电机内部结构。

### 8.4 创建第一连杆

第一连杆长度为 0.4 m。

使用长方体进行建模：

```xml
<geom name="link_1_geom"
      type="box"
      size="0.2 0.03 0.03"
      pos="0.2 0 0"
      rgba="0.2 0.5 0.9 1"/>
```

根据 box 的半尺寸定义：

- 实际长度：0.4 m。
- 实际宽度：0.06 m。
- 实际厚度：0.06 m。

连杆中心位于局部 X 轴的 0.2 m 处，因此连杆从关节中心延伸至局部 X 轴的 0.4 m 处。

## 9. 构建第二关节和第二连杆

### 9.1 创建第二连杆刚体

在第一连杆 body 内部创建：

```xml
<body name="link_2"
      pos="0.4 0 0">

</body>
```

第二连杆坐标系原点位于第一连杆末端。

### 9.2 创建第二旋转关节

```xml
<joint name="joint_2"
       type="hinge"
       pos="0 0 0"
       axis="0 0 1"
       limited="true"
       range="-135 135"
       damping="0.1"/>
```

第二关节允许第二连杆相对于第一连杆旋转。

### 9.3 创建第二关节外壳

```xml
<geom name="elbow_geom"
      type="cylinder"
      size="0.045 0.04"
      rgba="0.2 0.2 0.25 1"/>
```

### 9.4 创建第二连杆

```xml
<geom name="link_2_geom"
      type="box"
      size="0.15 0.03 0.03"
      pos="0.15 0 0"
      rgba="1 0.5 0.1 1"/>
```

第二连杆的实际长度为：

$$
L_2=2\times0.15=0.3\ \mathrm{m}
$$

## 10. 定义末端执行器参考点

在第二连杆内部创建：

```xml
<site name="ee"
      type="sphere"
      pos="0.3 0 0"
      size="0.015"
      rgba="1 0 0 1"/>
```

该 site 用于描述末端执行器的参考位姿。

需要注意：

site 并不是真正的夹爪。

它不具有质量，也不会产生碰撞。

如果后续需要进行抓取操作，还需要在第二连杆末端添加真正的夹爪刚体、几何体、关节和执行器。

但在机器人运动学研究中，一个 site 已经足以定义末端任务空间参考坐标系。

## 11. 完整工程实现

### 11.1 创建工程目录

```text
mjcf_p004/
├── scene.xml
└── main.py
```

### 11.2 编写 scene.xml

```xml
<mujoco model="two_link_robot">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 固定地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- MJCF-009：固定基座 -->
        <body name="base"
              pos="0 0 0">

            <geom name="base_geom"
                  type="cylinder"
                  size="0.12 0.1"
                  pos="0 0 0.1"
                  rgba="0.25 0.25 0.3 1"/>

            <!-- 第一连杆 -->
            <body name="link_1"
                  pos="0 0 0.2">

                <!-- MJCF-012：旋转关节 -->
                <!-- MJCF-015：关节运动轴 -->
                <!-- MJCF-016：关节限位 -->
                <!-- MJCF-018：关节阻尼 -->
                <joint name="joint_1"
                       type="hinge"
                       pos="0 0 0"
                       axis="0 0 1"
                       limited="true"
                       range="-150 150"
                       damping="0.1"/>

                <!-- 第一关节外壳 -->
                <geom name="shoulder_geom"
                      type="cylinder"
                      size="0.045 0.04"
                      rgba="0.2 0.2 0.25 1"/>

                <!-- 第一连杆几何体 -->
                <geom name="link_1_geom"
                      type="box"
                      size="0.2 0.03 0.03"
                      pos="0.2 0 0"
                      rgba="0.2 0.5 0.9 1"/>

                <!-- 第一关节参考点 -->
                <site name="shoulder_site"
                      pos="0 0 0"
                      size="0.01"
                      rgba="1 1 0 1"/>

                <!-- MJCF-017：子刚体 -->
                <body name="link_2"
                      pos="0.4 0 0">

                    <!-- 第二旋转关节 -->
                    <joint name="joint_2"
                           type="hinge"
                           pos="0 0 0"
                           axis="0 0 1"
                           limited="true"
                           range="-135 135"
                           damping="0.1"/>

                    <!-- 第二关节外壳 -->
                    <geom name="elbow_geom"
                          type="cylinder"
                          size="0.045 0.04"
                          rgba="0.2 0.2 0.25 1"/>

                    <!-- 第二连杆几何体 -->
                    <geom name="link_2_geom"
                          type="box"
                          size="0.15 0.03 0.03"
                          pos="0.15 0 0"
                          rgba="1 0.5 0.1 1"/>

                    <!-- 第二关节参考点 -->
                    <site name="elbow_site"
                          pos="0 0 0"
                          size="0.01"
                          rgba="1 1 0 1"/>

                    <!-- MJCF-019：末端参考坐标系 -->
                    <site name="ee"
                          type="sphere"
                          pos="0.3 0 0"
                          size="0.015"
                          rgba="1 0 0 1"/>

                </body>

            </body>

        </body>

    </worldbody>

    <!-- 教学模型：排除机器人内部碰撞 -->
    <contact>

        <exclude body1="base"
                 body2="link_1"/>

        <exclude body1="base"
                 body2="link_2"/>

        <exclude body1="link_1"
                 body2="link_2"/>

    </contact>

</mujoco>
```

本节暂时排除机器人各刚体之间的内部碰撞，使实验重点集中在运动学结构上。

真实机器人需要更加严谨的碰撞体设计和碰撞过滤配置。

### 11.3 编写 main.py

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

### 11.4 运行程序

```bash
python main.py
```

预期可以观察到：

- 一个固定的深灰色圆柱形基座。
- 一个蓝色第一连杆。
- 一个橙色第二连杆。
- 两个旋转关节外壳。
- 一个红色末端参考点。

机械臂初始状态沿世界 X 轴正方向完全伸展。

由于两个关节均绕竖直 Z 轴旋转，重力不会直接产生绕这两个关节轴的驱动力矩。

因此，在初始速度为零且没有外部扰动的情况下，机械臂会保持静止。

## 12. 分析机器人运动自由度

当前模型包含：

| 模型元素 | 数量 |
|---|---:|
| body（包含 world） | 4 |
| geom | 6 |
| joint | 2 |
| site | 3 |
| actuator | 0 |
| 运动自由度 | 2 |

通过 Python 进行检查：

```python
print("Bodies:", model.nbody)
print("Geoms:", model.ngeom)
print("Joints:", model.njnt)
print("Sites:", model.nsite)

print("nq:", model.nq)
print("nv:", model.nv)
print("nu:", model.nu)
```

预期输出：

```text
Bodies: 4
Geoms: 6
Joints: 2
Sites: 3
nq: 2
nv: 2
nu: 0
```

其中：

- nq：广义位置变量数量。
- nv：广义速度变量数量。
- nu：控制输入数量。

虽然机器人具有两个运动自由度，但当前没有执行器，因此没有通过 `data.ctrl` 提供的主动控制输入。

这说明：

**机器人运动自由度与机器人控制输入数量是两个不同的概念。**

## 13. 机器人关节空间

关节空间（Joint Space）是使用机器人关节变量描述机器人配置的空间。

对于本节双关节机械臂：

$$
\mathbf{q}
=
\begin{bmatrix}
q_1\\
q_2
\end{bmatrix}
$$

由于两个关节都是旋转关节，因此关节空间是二维的。

考虑关节限位后，其允许配置范围为：

$$
\mathcal{Q}
=
[-150^\circ,150^\circ]
\times
[-135^\circ,135^\circ]
$$

在 MuJoCo 的运行时数据中，旋转关节位置使用弧度表示：

```python
data.qpos
```

例如：

```python
import numpy as np

data.qpos[:] = np.deg2rad([30, 60])
```

表示：

$$
q_1=30^\circ
$$

$$
q_2=60^\circ
$$

这里的第二关节角度是相对于第一连杆的旋转角度，而不是第二连杆相对于世界坐标系的绝对角度。

直接修改 qpos 是设置机器人配置，不是主动控制机器人运动。

## 14. 机器人任务空间

任务空间（Task Space）是用于描述机器人任务相关变量的空间。

例如，对于一个桌面操作任务，我们通常更加关心末端执行器的位置和朝向，而不是每个关节具体旋转了多少度。

末端位置可以表示为：

$$
\mathbf{p}_{ee}
=
\begin{bmatrix}
x\\
y\\
z
\end{bmatrix}
$$

对于本节机械臂，由于末端始终位于水平平面内：

$$
z=H=0.2
$$

因此，可以使用二维位置描述末端任务：

$$
\mathbf{x}
=
\begin{bmatrix}
x\\
y
\end{bmatrix}
$$

如果还需要考虑末端朝向，则可以定义平面末端位姿：

$$
\mathbf{x}_{pose}
=
\begin{bmatrix}
x\\
y\\
\phi
\end{bmatrix}
$$

其中 φ 表示末端绕 Z 轴的朝向。

需要注意，本节机械臂只有两个独立自由度，因此通常不能独立指定任意的 x、y 和 φ 三个变量。

## 15. 双关节机械臂的正运动学

正运动学（Forward Kinematics，FK）描述的是如何根据关节状态计算末端位姿。

### 15.1 第一连杆末端位置

设第一关节角度为 q1。

第一连杆末端，也就是第二关节中心的位置为：

$$
\boxed{
\mathbf{p}_1=
\begin{bmatrix}
L_1\cos q_1\\
L_1\sin q_1\\
H
\end{bmatrix}
}
$$

### 15.2 第二连杆的绝对朝向

第二连杆相对于世界坐标系的朝向为：

$$
\phi=q_1+q_2
$$

这是因为第二关节的旋转建立在第一连杆朝向的基础上。

### 15.3 末端执行器位置

末端位置为：

$$
\mathbf{p}_{ee}
=
\mathbf{p}_1+
\begin{bmatrix}
L_2\cos(q_1+q_2)\\
L_2\sin(q_1+q_2)\\
0
\end{bmatrix}
$$

展开后得到：

$$
\boxed{
x=L_1\cos q_1+
L_2\cos(q_1+q_2)
}
$$

$$
\boxed{
y=L_1\sin q_1+
L_2\sin(q_1+q_2)
}
$$

$$
\boxed{
z=H
}
$$

末端朝向为：

$$
\boxed{
\phi=q_1+q_2
}
$$

因此，机械臂的正运动学可以抽象为：

$$
\boxed{
\mathbf{x}=f(\mathbf{q})
}
$$

### 15.4 初始配置计算

当：

$$
q_1=q_2=0
$$

有：

$$
x=L_1+L_2=0.7
$$

$$
y=0
$$

$$
z=0.2
$$

因此：

$$
\mathbf{p}_{ee}
=
\begin{bmatrix}
0.7\\
0\\
0.2
\end{bmatrix}
$$

### 15.5 示例配置

当：

$$
q_1=30^\circ,\quad q_2=60^\circ
$$

第二连杆的绝对朝向为：

$$
\phi=90^\circ
$$

末端位置为：

$$
x=0.4\cos30^\circ+
0.3\cos90^\circ
$$

$$
x\approx0.3464
$$

$$
y=0.4\sin30^\circ+
0.3\sin90^\circ
$$

$$
y=0.5
$$

因此：

$$
\boxed{
\mathbf{p}_{ee}
\approx
\begin{bmatrix}
0.3464\\
0.5\\
0.2
\end{bmatrix}
}
$$

## 16. 使用 MuJoCo 验证正运动学

创建文件：

```text
test_kinematics.py
```

编写：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

ee_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "ee"
)

L1 = 0.4
L2 = 0.3
H = 0.2

configurations = [
    [0, 0],
    [30, 60],
    [90, 0],
    [0, 90],
    [45, -90]
]

for configuration in configurations:

    # 设置机器人关节配置
    data.qpos[:] = np.deg2rad(
        configuration
    )

    # 更新运动学状态
    mujoco.mj_forward(model, data)

    q1, q2 = data.qpos

    # 理论正运动学
    expected_position = np.array([
        L1 * np.cos(q1)
        + L2 * np.cos(q1 + q2),

        L1 * np.sin(q1)
        + L2 * np.sin(q1 + q2),

        H
    ])

    # MuJoCo 计算的末端位置
    actual_position = (
        data.site_xpos[ee_id].copy()
    )

    error = np.linalg.norm(
        expected_position - actual_position
    )

    print("Joint configuration:", configuration)
    print("Expected:", expected_position)
    print("Actual:", actual_position)
    print("Error:", error)
    print("-" * 40)

    assert error < 1e-8
```

运行：

```bash
python test_kinematics.py
```

理论结果如下：

| q1 | q2 | X | Y | Z |
|---:|---:|---:|---:|---:|
| 0° | 0° | 0.7000 | 0.0000 | 0.2000 |
| 30° | 60° | 0.3464 | 0.5000 | 0.2000 |
| 90° | 0° | 0.0000 | 0.7000 | 0.2000 |
| 0° | 90° | 0.4000 | 0.3000 | 0.2000 |
| 45° | -90° | 0.4950 | 0.0707 | 0.2000 |

理论坐标与 MuJoCo 计算结果应当基本一致。

这里提前使用了 `data.qpos`、`data.site_xpos` 和 `mj_forward()`，后续将在 STATE 模块中分别学习。

## 17. 可视化不同关节配置

如果希望在 Viewer 中直接观察某个机械臂配置，可以修改 main.py：

```python
import mujoco
import mujoco.viewer
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 设置初始关节配置
data.qpos[:] = np.deg2rad([
    30,
    60
])

# 更新运动学状态
mujoco.mj_forward(model, data)

mujoco.viewer.launch(model, data)
```

分别尝试：

```python
data.qpos[:] = np.deg2rad([0, 0])
```

```python
data.qpos[:] = np.deg2rad([45, 45])
```

```python
data.qpos[:] = np.deg2rad([90, -90])
```

```python
data.qpos[:] = np.deg2rad([-45, 120])
```

观察机械臂的不同形态。

在本节水平机械臂模型中，没有外部扰动且关节初始速度为零时，这些位于限位范围内的配置可以保持静止。

但对于一般机械臂，直接设置关节配置并不意味着机器人能够在重力作用下自动保持该配置。

保持目标关节位置通常需要主动控制。

## 18. 理解机器人工作空间

### 18.1 什么是工作空间

工作空间（Workspace）描述机器人末端能够到达的空间位置集合。

设机器人允许的关节配置集合为：

$$
\mathcal{Q}
$$

正运动学函数为：

$$
\mathbf{p}=f(\mathbf{q})
$$

那么位置工作空间可以定义为：

$$
\boxed{
\mathcal{W}
=
\{
f(\mathbf{q})
\mid
\mathbf{q}\in\mathcal{Q}
\}
}
$$

也就是说，将所有允许的关节配置通过正运动学映射到末端空间，就可以得到机器人的工作空间。

### 18.2 不考虑关节限位的理论工作空间

对于两个关节均可以完整旋转的平面机械臂，其末端到第一关节的最大距离为：

$$
r_{\max}=L_1+L_2
$$

最小距离为：

$$
r_{\min}=|L_1-L_2|
$$

代入本节参数：

$$
r_{\max}=0.7\ \mathrm{m}
$$

$$
r_{\min}=0.1\ \mathrm{m}
$$

因此，在不考虑关节限位和碰撞的情况下，机械臂的位置工作空间为一个圆环：

$$
\boxed{
0.1\leq\sqrt{x^2+y^2}\leq0.7
}
$$

### 18.3 考虑关节限位

本节机械臂的第二关节范围为：

$$
q_2\in[-135^\circ,135^\circ]
$$

因此，机械臂不能完全折叠。

根据余弦定理：

$$
r^2=L_1^2+L_2^2+
2L_1L_2\cos q_2
$$

最小可达半径为：

$$
r_{\min}
=
\sqrt{
L_1^2+L_2^2+
2L_1L_2\cos135^\circ
}
$$

代入参数：

$$
\boxed{
r_{\min}\approx0.2834\ \mathrm{m}
}
$$

同时，第一关节也存在运动范围限制，因此实际工作空间不再是完整圆环。

这说明，机器人工作空间不仅取决于连杆长度，还取决于关节限位。

对于真实机器人，还需要考虑：

- 自碰撞。
- 环境障碍物。
- 末端姿态要求。
- 执行器能力。
- 负载与稳定性约束。

本节只分析基于关节限位的几何位置工作空间。

## 19. 使用 MuJoCo 采样工作空间

创建：

```text
workspace.py
```

编写以下代码：

```python
import mujoco
import numpy as np
import matplotlib.pyplot as plt

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

ee_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "ee"
)

# 从模型中读取关节范围
q1_min, q1_max = model.jnt_range[0]
q2_min, q2_max = model.jnt_range[1]

# 对两个关节进行均匀采样
q1_values = np.linspace(
    q1_min,
    q1_max,
    121
)

q2_values = np.linspace(
    q2_min,
    q2_max,
    121
)

positions = []

for q1 in q1_values:

    for q2 in q2_values:

        # 设置机器人关节配置
        data.qpos[:] = [q1, q2]

        # 更新机器人运动学
        mujoco.mj_forward(model, data)

        # 记录末端位置
        positions.append(
            data.site_xpos[ee_id].copy()
        )

positions = np.stack(positions)

print("Workspace samples:", positions.shape)

np.save(
    "workspace_points.npy",
    positions
)

# 绘制二维工作空间
plt.figure(figsize=(7, 7))

plt.scatter(
    positions[:, 0],
    positions[:, 1],
    s=2,
    alpha=0.5,
    label="Reachable positions"
)

plt.scatter(
    [0],
    [0],
    color="black",
    label="Base"
)

plt.xlabel("X (m)")
plt.ylabel("Y (m)")
plt.title("Two-Link Robot Workspace")

plt.axis("equal")
plt.grid(True)
plt.legend()
plt.show()
```

运行：

```bash
python workspace.py
```

预期输出：

```text
Workspace samples: (14641, 3)
```

采样数量为：

$$
121\times121=14641
$$

通过这种方法，我们可以直接使用 MuJoCo 计算机器人的末端工作空间，而不需要手动推导复杂机器人的正运动学方程。

对于六轴机械臂或七轴机械臂，由于关节空间维度更高，通常需要采用随机采样等方法，而不是对每个关节进行密集的笛卡尔积采样。

另外，本节的采样程序没有执行碰撞有效性检查，因此得到的是关节限位下的几何工作空间，而不是严格的无碰撞可达空间。

## 20. 理解机器人逆运动学（进阶预览）

正运动学解决的问题是：

已知关节角度，求末端位置。

$$
\mathbf{q}
\xrightarrow{FK}
\mathbf{x}
$$

逆运动学（Inverse Kinematics，IK）解决的是相反的问题：

已知目标末端位置，求对应的关节角度。

$$
\mathbf{x}_{target}
\xrightarrow{IK}
\mathbf{q}
$$

例如，给定目标位置：

$$
\mathbf{p}_{target}
=
\begin{bmatrix}
0.4\\
0.3\\
0.2
\end{bmatrix}
$$

我们希望求出：

$$
q_1,\quad q_2
$$

使机械臂末端到达目标位置。

对于平面双关节机械臂，可以通过余弦定理得到：

$$
c_2=
\frac{x^2+y^2-L_1^2-L_2^2}
{2L_1L_2}
$$

当：

$$
|c_2|\leq1
$$

时，存在不考虑关节限位的几何逆运动学解：

$$
q_2=\pm\arccos(c_2)
$$

进一步可以计算：

$$
q_1=
\operatorname{atan2}(y,x)
-
\operatorname{atan2}
(
L_2\sin q_2,
L_1+L_2\cos q_2
)
$$

同一个目标位置可能对应两个不同的机器人配置。

通常称为：

- Elbow-up：肘部向上的构型。
- Elbow-down：肘部向下的构型。

这些名称在本节水平机械臂中对应平面内两种不同的肘部弯曲方向。

求得逆运动学解后，还需要检查关节限位以及碰撞等约束。

本节只建立逆运动学的基本认识，完整算法将在 KIN 模块中学习。

## 21. 理解机器人雅可比矩阵（进阶预览）

机器人正运动学描述位置之间的映射：

$$
\mathbf{x}=f(\mathbf{q})
$$

对时间求导，可以得到：

$$
\boxed{
\dot{\mathbf{x}}
=
\mathbf{J}(\mathbf{q})
\dot{\mathbf{q}}
}
$$

其中 J 称为雅可比矩阵（Jacobian）。

对于本节二维位置任务：

$$
\mathbf{J}
=
\begin{bmatrix}
\frac{\partial x}{\partial q_1}
&
\frac{\partial x}{\partial q_2}\\
\frac{\partial y}{\partial q_1}
&
\frac{\partial y}{\partial q_2}
\end{bmatrix}
$$

根据正运动学方程：

$$
\mathbf{J}
=
\begin{bmatrix}
-L_1\sin q_1-L_2\sin(q_1+q_2)
&
-L_2\sin(q_1+q_2)\\
L_1\cos q_1+L_2\cos(q_1+q_2)
&
L_2\cos(q_1+q_2)
\end{bmatrix}
$$

雅可比矩阵的行列式为：

$$
\boxed{
\det(\mathbf{J})
=
L_1L_2\sin q_2
}
$$

当：

$$
q_2=0
$$

或者：

$$
q_2=\pi
$$

时，雅可比矩阵不满秩。

这些配置属于运动学奇异配置。

例如，当机械臂完全伸展时，末端无法通过有限的瞬时关节速度产生沿机械臂伸展方向的非零速度。

需要注意，奇异配置并不意味着机器人无法运动，而是意味着机器人在当前配置下失去了某些瞬时任务空间运动方向。

本节的关节限位允许 q2=0，但不允许 q2=180°。

完整的雅可比计算、奇异性分析和笛卡尔空间控制将在后续 KIN 与 CTRL 模块中学习。

## 22. 实验一：改变第一连杆长度

将第一连杆长度从 0.4 m 修改为 0.6 m。

需要同步修改：

```xml
<geom name="link_1_geom"
      type="box"
      size="0.3 0.03 0.03"
      pos="0.3 0 0"/>
```

以及第二连杆的局部位置：

```xml
<body name="link_2"
      pos="0.6 0 0">
```

修改后重新运行工作空间采样程序。

理论最大可达距离变为：

$$
r_{\max}=0.6+0.3=0.9\ \mathrm{m}
$$

注意，正运动学验证程序中的 L1 也需要同步修改。

通过这一实验，可以理解连杆长度如何影响机器人的工作空间。

## 23. 实验二：改变关节限位

将第二关节范围从：

```xml
range="-135 135"
```

修改为：

```xml
range="-90 90"
```

重新运行：

```bash
python workspace.py
```

此时最小可达半径变为：

$$
r_{\min}
=
\sqrt{0.4^2+0.3^2}
$$

即：

$$
r_{\min}=0.5\ \mathrm{m}
$$

虽然机械臂的连杆长度完全没有改变，但是由于关节运动范围缩小，末端工作空间也会发生变化。

## 24. 实验三：改变关节运动轴

将第二关节的运动轴修改为：

```xml
axis="0 1 0"
```

第一关节仍然绕 Z 轴旋转。

此时：

- 第一关节控制水平方向旋转。
- 第二关节可以使第二连杆向上或向下旋转。
- 末端不再局限于原来的 XY 平面。

为了避免第二连杆向下旋转时穿过地面，可以将第一关节所在 body 的高度从 0.2 m 提高到 0.5 m。

这个实验只需要修改少量 XML 属性，就可以从平面运动结构扩展到空间运动结构。

但修改后，原来的平面正运动学公式不再适用。

虽然末端可以在三维空间中运动，但机器人仍然只有两个自由度，因此不能到达任意三维位置。

## 25. 实验四：改变关节类型

将第二关节修改为滑动关节：

```xml
<joint name="joint_2"
       type="slide"
       axis="1 0 0"
       limited="true"
       range="0 0.2"
       damping="0.1"/>
```

此时机械臂由 RR 结构变为 RP 结构。

第一关节仍然提供旋转运动，第二关节提供沿连杆方向的伸缩运动。

其正运动学变为：

$$
x=(L_1+L_2+d)\cos q_1
$$

$$
y=(L_1+L_2+d)\sin q_1
$$

其中 d 为第二关节的滑动距离。

注意：

- 第一关节的位置单位为弧度。
- 第二关节的位置单位为米。
- 原来的角度转换程序不能再对两个关节统一使用 `np.deg2rad()`。

这也说明，机器人广义位置向量中的不同元素不一定具有相同的物理单位。

## 26. 实验五：移动末端参考点

将末端 site 从：

```xml
<site name="ee"
      pos="0.3 0 0"/>
```

修改为：

```xml
<site name="ee"
      pos="0.4 0 0"/>
```

此时末端参考点相对于第二连杆末端向外偏移了 0.1 m。

虽然机械臂的刚体结构没有发生变化，但所定义的任务空间参考位置发生了变化。

新的最大末端参考距离为：

$$
r_{\max}=0.4+0.4=0.8\ \mathrm{m}
$$

需要注意，这并不意味着机器人真实的物理连杆变长了。

site 只是参考点。

在真实机器人中，如果安装了不同长度的夹爪、吸盘或者工具，就需要重新定义相应的 TCP，并在需要时同步更新真实工具的质量、惯性和碰撞几何体。

## 27. 从机械臂结构到机器人控制

当前机械臂具有两个关节，但是没有执行器。

因此，它已经具备运动结构，却还没有主动运动能力。

完整的机器人控制过程可以表示为：

```mermaid
flowchart TD
    A[任务目标] --> B[目标末端位姿]
    B --> C[逆运动学或任务空间控制]
    C --> D[关节控制目标]
    D --> E[执行器]
    E --> F[机器人动力学]
    F --> G[机器人实际状态]
    G --> H[正运动学]
    H --> I[实际末端位姿]
    I --> C
```

其中涉及多个不同的知识模块。

| 模块 | 主要功能 |
|---|---|
| MJCF | 构建机器人物理结构 |
| STATE | 读取和设置机器人状态 |
| MATH | 处理空间坐标与姿态 |
| KIN | 计算机器人运动学 |
| DYN | 分析机器人动力学 |
| CTRL | 构建机器人控制器 |
| SENSOR | 获取机器人观测 |
| LEARN | 学习机器人操作策略 |

本节完成的是整个机器人系统的结构建模部分。

后续将逐步为该机械臂添加主动控制能力，而不是现在直接引入大量尚未学习的控制代码。

## 28. 从机械臂到 Point-based Robot Representation

除了使用关节角度描述机器人，还可以使用一组具有明确语义的三维关键点描述机器人结构。

对于本节机械臂，可以定义：

$$
\mathcal{P}_t=
\{
\mathbf{p}_{shoulder,t},
\mathbf{p}_{elbow,t},
\mathbf{p}_{ee,t}
\}
$$

对应的 site 为：

```text
shoulder_site
elbow_site
ee
```

机器人结构可以表示为一个图：

```text
Shoulder ─── Elbow ─── End Effector
           L1        L2
```

关键点之间满足固定连杆长度约束：

$$
\|\mathbf{p}_{elbow}
-\mathbf{p}_{shoulder}\|_2=L_1
$$

$$
\|\mathbf{p}_{ee}
-\mathbf{p}_{elbow}\|_2=L_2
$$

### 28.1 获取机器人关键点

```python
site_names = [
    "shoulder_site",
    "elbow_site",
    "ee"
]

site_ids = [
    mujoco.mj_name2id(
        model,
        mujoco.mjtObj.mjOBJ_SITE,
        name
    )
    for name in site_names
]

mujoco.mj_forward(model, data)

robot_points = (
    data.site_xpos[site_ids].copy()
)

print(robot_points)
```

初始配置下，预期得到：

```text
[[0.0, 0.0, 0.2],
 [0.4, 0.0, 0.2],
 [0.7, 0.0, 0.2]]
```

### 28.2 关节空间与点空间的关系

可以定义一个从关节状态到机器人关键点的映射：

$$
\boxed{
\mathcal{P}=F(\mathbf{q})
}
$$

对于连续机器人运动：

$$
\mathcal{P}_t=F(\mathbf{q}_t)
$$

$$
\mathcal{P}_{t+1}=F(\mathbf{q}_{t+1})
$$

进一步定义机器人关键点流：

$$
\Delta\mathcal{P}_t
=
\mathcal{P}_{t+1}
-
\mathcal{P}_t
$$

从而可以使用三维关键点运动描述机器人动作所产生的几何变化。

### 28.3 点空间动作表示的局限

任意指定一组关键点的未来位置，并不意味着机器人能够实际到达该配置。

预测结果还必须满足：

- 连杆长度约束。
- 关节运动轴约束。
- 关节限位。
- 机器人工作空间约束。
- 碰撞约束。
- 动力学与执行器能力约束。

对于一般三维机械臂，仅使用关节中心和末端位置也可能不足以恢复完整刚体朝向。

因此，可以将点空间目标与机器人运动学约束结合起来：

$$
\boxed{
\mathbf{q}^{*}
=
\arg\min_{\mathbf{q}\in\mathcal{Q}}
\|F(\mathbf{q})-\mathcal{P}_{target}\|_F^2
}
$$

该优化问题描述的是：寻找一个满足关节范围的机器人配置，使其关键点尽可能接近目标关键点。

它可以作为 Point-based Policy 与机器人底层控制之间的一种连接方式。

不过，这只是几何层面的目标求解，并不直接保证运动路径无碰撞或动力学可执行。

## 29. 常见问题

### 为什么机械臂运行后没有主动运动？

因为本节没有配置执行器，并且两个关节均绕竖直 Z 轴旋转，重力不会直接驱动这两个关节。

### 为什么第二连杆的 body 必须定义在第一连杆内部？

因为第二关节的位置需要跟随第一连杆运动。父子 body 结构可以自动实现这一关系。

### 为什么修改 qpos 后需要调用 mj_forward()？

因为直接修改关节位置后，需要更新与当前关节配置对应的空间位姿等派生状态。

### 为什么关节限位不能直接限制末端位置？

关节限位约束的是关节空间。末端位置需要通过正运动学映射得到。

### 为什么末端位置可达，但末端朝向可能不可达？

因为机器人的自由度有限，位置和朝向不一定能够独立控制。

### 为什么工作空间采样没有考虑碰撞？

本节主要研究运动学可达性，尚未引入完整的碰撞有效性检查。

### 为什么使用 site 定义末端，而不是 geom？

site 不影响质量、惯性和碰撞，更适合定义任务相关参考坐标系。

### 为什么机械臂完全伸展时会出现奇异性？

因为在该配置下，两个关节产生的末端瞬时运动方向线性相关，位置雅可比矩阵不满秩。

### 如何让机械臂自动到达目标位置？

通常需要通过逆运动学、轨迹规划和关节控制器，或者通过任务空间控制器实现。

这些内容将在后续教程中学习。

## 30. 最终工程结构

```text
mjcf_p004/
├── scene.xml
├── main.py
├── test_kinematics.py
├── workspace.py
└── workspace_points.npy
```

| 文件 | 功能 |
|---|---|
| scene.xml | 定义机器人结构 |
| main.py | 启动机器人仿真 |
| test_kinematics.py | 验证机器人正运动学 |
| workspace.py | 采样和可视化工作空间 |
| workspace_points.npy | 保存工作空间采样结果 |

这个工程可以作为后续机器人运动学、控制和策略学习实验的基础环境。

## 31. 本节总结

本节没有引入新的核心 XML 标签，而是通过已有知识构建了一个完整的双关节机械臂结构。

最核心的模型结构为：

```xml
<body name="base">

    <geom name="base_geom"/>

    <body name="link_1">

        <joint name="joint_1"
               type="hinge"/>

        <geom name="link_1_geom"/>

        <body name="link_2">

            <joint name="joint_2"
                   type="hinge"/>

            <geom name="link_2_geom"/>

            <site name="ee"/>

        </body>

    </body>

</body>
```

以上代码仅用于说明结构，实际运行需要完整的尺寸、位置等参数。

从单摆到双摆，再到双关节机械臂，我们使用的基础建模元素始终没有发生根本变化：

```text
body + joint + geom + site
```

真正发生变化的是这些元素之间的组织关系，以及我们对系统的描述方式。

机器人结构可以抽象为：

$$
\mathcal{R}
=
(\mathcal{B},\mathcal{J},\mathcal{G},\mathcal{S})
$$

其中：

- B：刚体集合。
- J：关节集合。
- G：几何体集合。
- S：参考坐标系集合。

在此基础上，可以进一步建立运动学映射：

$$
\mathbf{x}=f(\mathbf{q})
$$

以及未来的动力学与控制模型。

复杂机器人并不意味着必须学习一套完全不同的建模方法。它们仍然可以由相同的基础元素，通过更加复杂的层级关系组合得到。

## 32. 掌握标准

### 基础建模

- [ ] 能够独立构建固定基座。
- [ ] 能够创建双关节串联机械臂。
- [ ] 能够正确设置连杆长度和局部坐标系。
- [ ] 能够设置关节运动轴与关节限位。
- [ ] 能够定义末端执行器参考坐标系。

### 运动学理解

- [ ] 理解机器人关节空间。
- [ ] 理解机器人任务空间。
- [ ] 能够计算双关节机械臂正运动学。
- [ ] 能够使用 MuJoCo 验证末端位置。
- [ ] 理解工作空间的定义。
- [ ] 能够通过关节采样生成工作空间。

### 进阶理解

- [ ] 初步理解逆运动学。
- [ ] 初步理解雅可比矩阵。
- [ ] 初步理解运动学奇异性。
- [ ] 能够提取机器人三维关键点。
- [ ] 理解点空间目标与机器人关节约束之间的关系。

## 33. 参考资料

- [MuJoCo XML Reference — body](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body)
- [MuJoCo XML Reference — joint](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-joint)
- [MuJoCo XML Reference — site](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)

## 34. 后续知识

到目前为止，我们已经能够构建具有完整几何结构和运动结构的机器人。

但是，如果构建两个外观完全相同的机械臂，一个使用铝合金材料，另一个使用塑料材料，它们的运动学关系可以完全相同，动力学行为却可能存在明显差异。

这是因为机器人的物理行为不仅取决于几何结构和关节结构，还取决于质量、质心、惯性、摩擦等物理属性。

因此，接下来将进入 MJCF 物理属性建模阶段。

下一节：MJCF-020：定义物体的质量（Mass）。