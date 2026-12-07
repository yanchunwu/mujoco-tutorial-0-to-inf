# MJCF-P002：构建单摆仿真环境（Single Pendulum）

<!--
知识资产登记
- 知识编号：MJCF-P002
- 知识名称：构建单摆仿真环境
- 英文名称：Building a Single Pendulum Simulation
- 知识层级：L2 组合知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：CORE-P001、MJCF-002、MJCF-004、MJCF-005、MJCF-006、MJCF-008、MJCF-009、MJCF-012、MJCF-015、MJCF-016、MJCF-018、MJCF-019
- 新增核心 API：无
- 复用知识：body、geom、joint、site、axis、damping、range、limited
- 核心概念：单摆、物理摆、运动约束、重力力矩、转动惯量、系统建模
- 示例文件：scene.xml、main.py、record_trajectory.py
- 预计学习时间：25～35 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经分别学习了刚体、几何体、关节、关节运动轴、关节限位、关节阻尼以及空间参考点。

这些知识单独来看都比较简单，但是通过合理组合，就可以构建具有完整运动结构的机械系统。

本节将进入第二个综合实践项目：构建单摆。

单摆是机器人动力学中最经典的模型之一。从结构上看，一个单摆可以被理解为一个只有旋转关节的单连杆机器人。

虽然它的结构非常简单，但已经包含了机器人系统中的许多基本问题：

- 如何描述机械结构？
- 如何定义运动自由度？
- 如何确定关节运动轴？
- 重力如何驱动刚体运动？
- 如何通过阻尼抑制振荡？
- 如何获取末端执行器的位置？
- 如何验证仿真结果是否符合物理规律？

本节不引入新的核心 XML 标签，而是将之前学习的原子知识组合起来，完成一个从物理系统分析、模型构建到仿真验证的完整流程。

## 1. 学习目标

- 能够将真实机械系统拆解为 MuJoCo 模型元素。
- 能够独立构建单自由度旋转系统。
- 理解单摆的几何结构和运动约束。
- 理解理想单摆与物理摆的区别。
- 能够设置单摆的初始角度和关节阻尼。
- 能够使用 site 定义摆杆末端参考点。
- 能够通过理论公式验证仿真结果。
- 建立可复用的机器人仿真建模流程。

## 2. 知识模块组合

| 知识编号 | 知识名称 | 在本项目中的作用 |
|---|---|---|
| MJCF-001 | 认识 MJCF 文件 | 构建 XML 文件 |
| MJCF-002 | 定义仿真全局参数 | 设置重力与仿真步长 |
| MJCF-003 | 定义世界环境 | 建立世界坐标系 |
| MJCF-004 | 创建几何物体 | 创建摆杆和摆球 |
| MJCF-005 | 定义几何物体的位置 | 设置各元素的位置 |
| MJCF-006 | 定义几何物体的尺寸 | 设置摆杆长度和摆球半径 |
| MJCF-007 | 定义几何物体的颜色 | 区分不同模型元素 |
| MJCF-008 | 定义几何物体的朝向 | 设置单摆初始角度 |
| MJCF-009 | 创建刚体 | 组织摆杆与摆球 |
| MJCF-010 | 理解刚体与几何体的关系 | 构建复合刚体 |
| MJCF-012 | 创建旋转关节 | 提供旋转自由度 |
| MJCF-015 | 定义关节运动轴 | 限制摆动平面 |
| MJCF-016 | 定义关节运动范围 | 可选的摆动限位 |
| MJCF-018 | 定义关节阻尼 | 描述能量耗散 |
| MJCF-019 | 定义参考位置与标记点 | 定义摆球中心参考点 |
| CORE-P001 | 构建完整仿真程序 | 运行仿真环境 |

本节的重点不是学习新的代码，而是理解这些知识如何组合成一个完整的机械系统。

## 3. 分析单摆的物理结构

### 3.1 单摆的组成

一个基本单摆包含以下部分：

```text
           固定支点
              O
              │\
              │ \
              │θ \
              │   \
              │    \
              │     ● 摆球
              │
           竖直方向
```

其中：

- 固定支点：单摆的旋转中心。
- 摆杆：连接固定支点和摆球。
- 摆球：主要质量所在的位置。
- 摆长 L：支点到摆球中心的距离。
- 摆角 θ：摆杆与竖直向下方向之间的夹角。

### 3.2 理想单摆

经典力学中的理想单摆通常具有以下假设：

- 摆杆没有质量。
- 摆球可以被视为质点。
- 摆长保持不变。
- 支点完全固定。
- 不考虑空气阻力。
- 不考虑关节摩擦。

在这些假设下，单摆具有一个旋转自由度。

### 3.3 MuJoCo 中的单摆

MuJoCo 中的摆杆和摆球通常具有实际几何尺寸、质量和转动惯量。

因此，直接使用 geom 构建的单摆严格来说是一个物理摆（Physical Pendulum），而不是完全理想的数学单摆。

当摆杆质量远小于摆球质量，并且摆球尺寸远小于摆长时，物理摆的运动可以接近理想单摆。

本节首先构建一个具有实际质量和尺寸的物理摆，再与理想单摆的理论结果进行比较。

## 4. 确定模型参数

在编写 XML 文件之前，先明确物理系统的几何参数。

### 4.1 几何参数

| 参数 | 符号 | 数值 |
|---|---|---:|
| 支点高度 | H | 1.2 m |
| 摆长 | L | 0.6 m |
| 摆杆半径 | r | 0.01 m |
| 摆球半径 | R | 0.05 m |
| 初始摆角 | θ₀ | 30° |
| 重力加速度 | g | 9.81 m/s² |
| 仿真步长 | Δt | 0.002 s |

这里的摆长是支点到摆球中心的距离，而不是整个模型的最大长度。

### 4.2 运动参数

| 参数 | 设置 |
|---|---|
| 关节类型 | hinge |
| 关节运动轴 | Y 轴 |
| 摆动平面 | XZ 平面 |
| 关节阻尼 | 0 |
| 关节限位 | 不启用 |
| 初始关节速度 | 0 |

第一次实验不设置阻尼，以便观察接近保守系统的自由摆动。

## 5. 建立坐标系

### 5.1 世界坐标系

采用以下坐标系约定：

- X 轴：水平方向。
- Y 轴：垂直于摆动平面的方向。
- Z 轴：竖直向上。

重力沿世界坐标系 Z 轴负方向。

```xml
<option gravity="0 0 -9.81"/>
```

### 5.2 单摆局部坐标系

将单摆刚体的局部坐标系原点设置在旋转支点。

在没有初始旋转时，摆杆沿局部 Z 轴负方向延伸。

```text
          Z
          ↑
          │
          O ─────→ X
          │
          │
          │
          ●
```

因此：

- 支点局部位置为 `(0, 0, 0)`。
- 摆杆中心局部位置为 `(0, 0, -0.3)`。
- 摆球中心局部位置为 `(0, 0, -0.6)`。

这种坐标系设计具有一个重要优点：

关节锚点可以直接设置为局部坐标系原点。

```xml
<joint pos="0 0 0"/>
```

## 6. 将物理系统映射为 MJCF 元素

单摆的结构可以拆解为：

```text
worldbody
├── floor                  geom
├── pivot_marker           site
└── pendulum               body
    ├── pendulum_joint     joint
    ├── rod                geom
    ├── bob                geom
    └── tip                site
```

各个元素的职责如下：

| 物理结构 | MJCF 元素 |
|---|---|
| 固定环境 | worldbody |
| 地面 | geom |
| 支点标记 | site |
| 单摆整体 | body |
| 旋转关节 | joint |
| 摆杆 | geom |
| 摆球 | geom |
| 摆球中心参考点 | site |

需要特别注意：

摆杆和摆球之间不存在相对运动，因此不需要为它们分别创建具有独立关节的 body。

它们可以作为两个 geom，共同组成一个刚体。

这正是 MJCF-010 中学习的复合刚体建模方法。

## 7. 构建单摆刚体

### 7.1 创建刚体

复用 MJCF-009：

```xml
<body name="pendulum"
      pos="0 0 1.2">

</body>
```

刚体原点位于世界坐标：

$$
\mathbf{p}_{pivot}^{W}
=
\begin{bmatrix}
0\\
0\\
1.2
\end{bmatrix}
$$

### 7.2 创建旋转关节

复用 MJCF-012 和 MJCF-015：

```xml
<joint name="pendulum_joint"
       type="hinge"
       pos="0 0 0"
       axis="0 1 0"
       damping="0"
       limited="false"/>
```

该关节允许整个单摆绕局部 Y 轴旋转。

由于本节初始朝向也是绕 Y 轴旋转，因此该运动轴与世界 Y 轴保持一致。

单摆只能在 XZ 平面内摆动。

### 7.3 创建摆杆

摆杆使用圆柱体进行建模。

实际长度为 0.6 m，因此半长度为：

$$
h=\frac{0.6}{2}=0.3
$$

对应的代码为：

```xml
<geom name="rod"
      type="cylinder"
      size="0.01 0.3"
      pos="0 0 -0.3"
      rgba="0.5 0.5 0.5 1"/>
```

圆柱体默认沿局部 Z 轴延伸。

其中心位于：

```text
(0, 0, -0.3)
```

因此摆杆的两个端点分别位于：

```text
(0, 0, 0)
(0, 0, -0.6)
```

### 7.4 创建摆球

摆球使用球体进行建模：

```xml
<geom name="bob"
      type="sphere"
      size="0.05"
      pos="0 0 -0.6"
      rgba="0.2 0.5 0.9 1"/>
```

摆球中心与摆杆末端重合。

### 7.5 创建末端参考点

复用 MJCF-019：

```xml
<site name="tip"
      type="sphere"
      pos="0 0 -0.6"
      size="0.008"
      rgba="1 0 0 1"/>
```

该 site 表示摆球的中心位置。

由于它位于摆球内部，在不透明的摆球模型中可能无法直接观察到，但仍然可以通过 Python 读取其世界坐标。

它不会改变单摆的质量、惯性或碰撞行为。

从机器人运动学的角度看，这个 site 可以被视为单连杆机械臂的末端参考点。

## 8. 设置单摆的初始角度

如果摆杆初始时刻竖直向下，并且初始速度为零，那么单摆处于稳定平衡位置，不会主动摆动。

为了观察单摆运动，需要设置一个非零初始摆角。

可以通过 body 的 euler 属性设置初始朝向：

```xml
<body name="pendulum"
      pos="0 0 1.2"
      euler="0 -30 0">
```

这里绕 Y 轴旋转 -30°，使摆球向世界 X 轴正方向偏移。

需要注意，body 的初始朝向与关节运行时的位置变量并不是同一个概念。

在本模型中：

```text
初始物理摆角：30°
初始关节 qpos：0 rad
```

这是因为初始摆角已经包含在 body 的参考朝向中。

后续关节运动是在这个参考朝向基础上发生的。

## 9. 完整工程实现

### 9.1 创建工程目录

```text
mjcf_p002/
├── scene.xml
└── main.py
```

### 9.2 编写 scene.xml

```xml
<mujoco model="single_pendulum">

    <!-- MJCF-008：角度单位 -->
    <compiler angle="degree"/>

    <!-- MJCF-002：全局仿真参数 -->
    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <!-- MJCF-003：世界环境 -->
    <worldbody>

        <!-- MJCF-004：固定地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- MJCF-019：固定支点标记 -->
        <site name="pivot_marker"
              type="sphere"
              pos="0 0 1.2"
              size="0.025"
              rgba="0.2 0.2 0.2 1"/>

        <!-- MJCF-009：单摆刚体 -->
        <!-- MJCF-008：初始摆角 -->
        <body name="pendulum"
              pos="0 0 1.2"
              euler="0 -30 0">

            <!-- MJCF-012：旋转关节 -->
            <!-- MJCF-015：关节运动轴 -->
            <!-- MJCF-016：关节限位 -->
            <!-- MJCF-018：关节阻尼 -->
            <joint name="pendulum_joint"
                   type="hinge"
                   pos="0 0 0"
                   axis="0 1 0"
                   limited="false"
                   damping="0"/>

            <!-- MJCF-004：摆杆 -->
            <geom name="rod"
                  type="cylinder"
                  size="0.01 0.3"
                  pos="0 0 -0.3"
                  rgba="0.5 0.5 0.5 1"/>

            <!-- MJCF-004：摆球 -->
            <geom name="bob"
                  type="sphere"
                  size="0.05"
                  pos="0 0 -0.6"
                  rgba="0.2 0.5 0.9 1"/>

            <!-- MJCF-019：末端参考点 -->
            <site name="tip"
                  type="sphere"
                  pos="0 0 -0.6"
                  size="0.008"
                  rgba="1 0 0 1"/>

        </body>

    </worldbody>

</mujoco>
```

这里使用 site 表示固定支点，而没有创建具有碰撞属性的支架。

单摆支点的固定是由旋转关节的运动约束实现的，并不依赖可见支架。

这样可以避免支架与摆杆之间发生不必要的碰撞，减少对单摆实验的干扰。

### 9.3 编写 main.py

复用 CORE-P001 中的基础仿真程序。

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

预期可以观察到一个单摆在重力作用下往复摆动。

由于没有设置关节阻尼，并且摆杆不会接触地面，因此运动不会出现由关节黏性阻尼造成的明显衰减。

实际运动仍然可能受到数值积分误差的影响。

## 10. 从模型结构分析运动自由度

当前模型包含：

| 模型元素 | 数量 |
|---|---:|
| body（包含 world） | 2 |
| geom | 3 |
| joint | 1 |
| site | 2 |
| 运动自由度 | 1 |

单摆只有一个旋转关节，因此系统的广义位置可以表示为：

$$
\mathbf{q}=[q]
$$

广义速度可以表示为：

$$
\dot{\mathbf{q}}=[\dot{q}]
$$

对应的 MuJoCo 模型属性为：

```python
print(model.nbody)
print(model.ngeom)
print(model.njnt)
print(model.nsite)
print(model.nq)
print(model.nv)
```

预期输出：

```text
2
3
1
2
1
1
```

虽然模型中存在多个几何体，但是系统只有一个运动自由度。

这说明：

**机器人的运动自由度取决于关节结构，而不是几何体数量。**

## 11. 单摆的正运动学

正运动学（Forward Kinematics）描述的是如何根据关节状态计算末端位置。

对于本节单摆，定义：

- θ：从竖直向下方向朝世界 X 轴正方向测量的物理摆角。
- L：摆长。
- H：支点高度。

那么摆球中心的世界坐标为：

$$
x=L\sin\theta
$$

$$
y=0
$$

$$
z=H-L\cos\theta
$$

因此：

$$
\boxed{
\mathbf{p}_{tip}^{W}
=
\begin{bmatrix}
L\sin\theta\\
0\\
H-L\cos\theta
\end{bmatrix}
}
$$

### 11.1 初始位置计算

本节参数为：

$$
L=0.6\ \mathrm{m}
$$

$$
H=1.2\ \mathrm{m}
$$

$$
\theta_0=30^\circ
$$

因此：

$$
x=0.6\sin30^\circ=0.3
$$

$$
z=1.2-0.6\cos30^\circ
\approx0.6804
$$

得到初始末端位置：

$$
\boxed{
\mathbf{p}_{tip}^{W}
\approx
\begin{bmatrix}
0.3\\
0\\
0.6804
\end{bmatrix}
}
$$

### 11.2 物理摆角与关节角度的关系

由于模型使用：

```xml
euler="0 -30 0"
```

以及：

```xml
axis="0 1 0"
```

根据本节的角度定义，有：

$$
\boxed{
\theta=\theta_0-q
}
$$

其中 q 为 MuJoCo 的关节位置变量，使用弧度表示。

因此，不能直接将 `data.qpos[0]` 当作本节定义的物理摆角。

这也是机器人运动学中需要明确参考坐标系、初始配置和关节符号约定的原因。

### 11.3 末端运动轨迹

由正运动学公式可以得到：

$$
x^2+(z-H)^2=L^2
$$

因此，摆球中心始终位于以支点为圆心、摆长为半径的圆上。

在本节中：

$$
x^2+(z-1.2)^2=0.36
$$

这一关系可以用于验证单摆的运动约束是否正确。

## 12. 单摆的动力学

### 12.1 理想单摆的动力学方程

对于质量为 m、摆长为 L 的理想单摆，重力产生的恢复力矩为：

$$
\tau_g=-mgL\sin\theta
$$

理想质点相对于支点的转动惯量为：

$$
I=mL^2
$$

根据转动动力学方程：

$$
I\ddot{\theta}=\tau_g
$$

得到：

$$
mL^2\ddot{\theta}
=-mgL\sin\theta
$$

整理后：

$$
\boxed{
\ddot{\theta}
+\frac{g}{L}\sin\theta=0
}
$$

这就是理想单摆的非线性动力学方程。

### 12.2 小角度近似

当摆角较小时：

$$
\sin\theta\approx\theta
$$

因此：

$$
\ddot{\theta}
+\frac{g}{L}\theta=0
$$

其自然角频率为：

$$
\omega_n=\sqrt{\frac{g}{L}}
$$

对应的摆动周期为：

$$
\boxed{
T=2\pi\sqrt{\frac{L}{g}}
}
$$

代入本节参数：

$$
T=2\pi\sqrt{\frac{0.6}{9.81}}
$$

得到：

$$
\boxed{
T\approx1.554\ \mathrm{s}
}
$$

这是理想单摆在小角度条件下的理论周期。

### 12.3 物理摆的动力学方程

对于具有实际质量分布的刚体摆，设：

- m：整个单摆刚体的质量。
- I：整个刚体相对于旋转支点的转动惯量。
- d：支点到整个刚体质心的距离。
- b：关节阻尼系数。

则动力学方程为：

$$
\boxed{
I\ddot{\theta}
+b\dot{\theta}
+mgd\sin\theta=0
}
$$

在无阻尼、小角度条件下，其周期为：

$$
\boxed{
T=2\pi\sqrt{\frac{I}{mgd}}
}
$$

当摆杆质量可以忽略，摆球可以近似为质点时：

$$
I\approx mL^2
$$

$$
d\approx L
$$

物理摆的周期公式就会退化为理想单摆的周期公式。

本节暂时不要求掌握完整的惯性计算方法，只需要理解理想数学模型与实际仿真模型之间的区别。

## 13. 通过 MuJoCo 读取实际物理参数

MuJoCo 会根据 geom 的几何尺寸和质量属性推断刚体的质量与惯性。

可以创建一个辅助验证程序：

```text
inspect_model.py
```

编写以下代码：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")

body_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_BODY,
    "pendulum"
)

if body_id == -1:
    raise ValueError("Pendulum body not found")

mass = model.body_mass[body_id]

com = model.body_ipos[body_id]

principal_inertia = model.body_inertia[body_id]

print("Mass:", mass)
print("Local center of mass:", com)
print("Principal inertia:", principal_inertia)
```

这里提前使用了以下属性：

| 属性 | 含义 |
|---|---|
| body_mass | 刚体质量 |
| body_ipos | 刚体质心在局部坐标系中的位置 |
| body_inertia | 刚体质心处的主惯量 |
| body_iquat | 刚体惯性坐标系的局部朝向 |

需要注意：

`body_inertia` 存储的是刚体质心处的主惯量，而不是直接存储相对于旋转关节的转动惯量。

如果需要计算物理摆的理论周期，还需要考虑惯性坐标系的朝向以及平行轴定理。

这些知识将在后续质量、惯性和机器人动力学模块中系统学习。

## 14. 记录单摆的运动轨迹

除了通过 Viewer 观察运动，我们还可以记录单摆的关节状态和末端位置。

### 14.1 扩展工程目录

```text
mjcf_p002/
├── scene.xml
├── main.py
├── inspect_model.py
└── record_trajectory.py
```

### 14.2 编写 record_trajectory.py

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 获取末端参考点 ID
tip_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "tip"
)

if tip_id == -1:
    raise ValueError("Tip site not found")

duration = 10.0

num_steps = round(
    duration / model.opt.timestep
)

timestamps = []
joint_positions = []
joint_velocities = []
tip_positions = []

for step in range(num_steps + 1):

    # 更新当前状态对应的空间位姿
    mujoco.mj_forward(model, data)

    timestamps.append(data.time)

    joint_positions.append(
        float(data.qpos[0])
    )

    joint_velocities.append(
        float(data.qvel[0])
    )

    tip_positions.append(
        data.site_xpos[tip_id].copy()
    )

    if step < num_steps:
        mujoco.mj_step(model, data)

timestamps = np.array(timestamps)
joint_positions = np.array(joint_positions)
joint_velocities = np.array(joint_velocities)
tip_positions = np.stack(tip_positions)

np.savez(
    "pendulum_trajectory.npz",
    time=timestamps,
    qpos=joint_positions,
    qvel=joint_velocities,
    tip_positions=tip_positions
)

print("Time shape:", timestamps.shape)
print("Joint position shape:", joint_positions.shape)
print("Joint velocity shape:", joint_velocities.shape)
print("Tip position shape:", tip_positions.shape)
```

运行：

```bash
python record_trajectory.py
```

预期输出：

```text
Time shape: (5001,)
Joint position shape: (5001,)
Joint velocity shape: (5001,)
Tip position shape: (5001, 3)
```

通过这一程序，我们可以得到单摆的完整运动轨迹：

$$
\mathcal{D}
=
\{
(t_i,q_i,\dot{q}_i,\mathbf{p}_i)
\}_{i=0}^{N}
$$

这里已经形成了一个最基础的机器人运动数据集。

其中包含：

- 时间序列。
- 关节位置序列。
- 关节速度序列。
- 三维末端位置序列。

## 15. 可视化运动轨迹

为了进一步分析单摆运动，可以使用 Matplotlib 绘制轨迹。

如果尚未安装 Matplotlib：

```bash
pip install matplotlib
```

创建文件：

```text
plot_trajectory.py
```

编写：

```python
import numpy as np
import matplotlib.pyplot as plt

trajectory = np.load(
    "pendulum_trajectory.npz"
)

time = trajectory["time"]
qpos = trajectory["qpos"]
qvel = trajectory["qvel"]
tip = trajectory["tip_positions"]

# 根据本节坐标系约定计算物理摆角
theta = np.deg2rad(30) - qpos

# 绘制摆角随时间变化
plt.figure()

plt.plot(
    time,
    np.rad2deg(theta)
)

plt.xlabel("Time (s)")
plt.ylabel("Pendulum angle (deg)")
plt.title("Pendulum Angle")
plt.grid(True)

# 绘制关节速度
plt.figure()

plt.plot(time, qvel)

plt.xlabel("Time (s)")
plt.ylabel("Joint velocity (rad/s)")
plt.title("Joint Velocity")
plt.grid(True)

# 绘制末端空间轨迹
plt.figure()

plt.plot(tip[:, 0], tip[:, 2])

plt.scatter(
    [0],
    [1.2],
    label="Pivot"
)

plt.xlabel("X (m)")
plt.ylabel("Z (m)")
plt.title("Pendulum Tip Trajectory")
plt.axis("equal")
plt.grid(True)
plt.legend()

plt.show()
```

运行：

```bash
python plot_trajectory.py
```

预期可以获得三种曲线：

| 曲线 | 主要用途 |
|---|---|
| 摆角—时间曲线 | 分析摆动周期和振幅 |
| 关节速度—时间曲线 | 分析速度变化 |
| XZ 平面轨迹 | 验证末端运动约束 |

对于无阻尼、小角度单摆，摆角曲线应当近似于余弦函数。

而末端空间轨迹应当位于一个圆弧上。

## 16. 验证仿真模型的正确性

构建仿真环境之后，不应该只通过视觉效果判断模型是否正确。

还应当通过可计算的物理量进行验证。

### 16.1 验证摆长不变

单摆运动过程中，支点到摆球中心的距离应当始终为 0.6 m。

```python
import numpy as np

trajectory = np.load(
    "pendulum_trajectory.npz"
)

tip = trajectory["tip_positions"]

pivot = np.array([0, 0, 1.2])

lengths = np.linalg.norm(
    tip - pivot,
    axis=1
)

error = np.abs(lengths - 0.6)

print("Mean length:", lengths.mean())
print("Maximum error:", error.max())
```

预期平均长度接近：

```text
0.6 m
```

最大误差应接近浮点计算精度范围。

### 16.2 验证摆动平面

由于单摆只能绕 Y 轴旋转，因此摆球中心的 Y 坐标应当始终接近零。

```python
max_y_error = np.max(
    np.abs(tip[:, 1])
)

print("Maximum Y error:", max_y_error)
```

如果 Y 坐标发生明显变化，则需要检查：

- 关节运动轴。
- 刚体初始朝向。
- 局部坐标系定义。
- 是否存在额外的运动自由度。

### 16.3 验证正运动学

根据记录的关节位置计算理论末端位置：

```python
qpos = trajectory["qpos"]

theta = np.deg2rad(30) - qpos

expected_tip = np.column_stack([
    0.6 * np.sin(theta),
    np.zeros_like(theta),
    1.2 - 0.6 * np.cos(theta)
])

position_error = np.linalg.norm(
    expected_tip - tip,
    axis=1
)

print(
    "Maximum FK error:",
    position_error.max()
)
```

理论末端位置与 MuJoCo 计算的 site 世界位置应当基本一致。

### 16.4 验证摆动周期

可以通过检测摆角曲线的连续局部最大值估计摆动周期。

```python
time = trajectory["time"]

peak_indices = np.where(
    (theta[1:-1] > theta[:-2]) &
    (theta[1:-1] >= theta[2:])
)[0] + 1

if len(peak_indices) >= 2:

    periods = np.diff(
        time[peak_indices]
    )

    print(
        "Measured period:",
        periods.mean()
    )

else:
    print("Not enough peaks")
```

将测量周期与理想单摆的小角度理论周期 1.554 s 进行比较。

由于本节初始摆角为 30°，同时摆杆和摆球具有实际质量与惯性，因此不应要求测量周期严格等于该理论值。

更严谨的比较应当使用物理摆公式，并减小初始摆角。

## 17. 实验一：改变单摆的初始角度

分别设置：

```xml
euler="0 -5 0"
```

```xml
euler="0 -30 0"
```

```xml
euler="0 -60 0"
```

```xml
euler="0 -90 0"
```

每次修改后重新运行仿真，并记录摆动周期。

重点观察：

- 初始角度是否影响最大摆动速度？
- 初始角度是否影响摆动周期？
- 初始角度越小时，是否越接近小角度近似？

对于理想非线性单摆，摆动周期会随着初始摆角增大而增加。

因此，小角度周期公式并不是在任意摆角下都精确成立。

注意：如果修改初始角度，前面数据分析程序中的 `np.deg2rad(30)` 也需要同步修改。

## 18. 实验二：改变摆长

分别构建三个不同长度的单摆。

| 摆长 | 理想小角度周期 |
|---:|---:|
| 0.2 m | 0.897 s |
| 0.4 m | 1.269 s |
| 0.6 m | 1.554 s |
| 0.8 m | 1.794 s |
| 1.0 m | 2.006 s |

对于理想单摆：

$$
T\propto\sqrt{L}
$$

修改摆长时，需要同步修改三个位置或尺寸参数。

例如，将摆长修改为 0.8 m：

```xml
<geom name="rod"
      type="cylinder"
      size="0.01 0.4"
      pos="0 0 -0.4"/>

<geom name="bob"
      type="sphere"
      size="0.05"
      pos="0 0 -0.8"/>

<site name="tip"
      pos="0 0 -0.8"
      size="0.008"/>
```

不能只修改摆杆长度，而忘记修改摆球和末端参考点的位置。

这一实验也说明了为什么在复杂机器人建模中，需要维护统一的几何参数，而不是在多个位置随意填写数值。

## 19. 实验三：添加关节阻尼

复用 MJCF-018。

分别设置：

```xml
damping="0"
```

```xml
damping="0.05"
```

```xml
damping="0.2"
```

```xml
damping="1.0"
```

观察不同阻尼条件下：

- 摆动幅度。
- 最大角速度。
- 振荡次数。
- 接近平衡位置所需的时间。

加入阻尼后，单摆的动力学方程变为：

$$
I\ddot{\theta}
+b\dot{\theta}
+mgd\sin\theta=0
$$

阻尼不断消耗系统的机械能，使单摆逐渐趋向竖直向下的稳定平衡位置。

需要注意，阻尼过大可能导致系统缓慢恢复，而不是更快到达平衡位置。

## 20. 实验四：改变重力环境

复用 MJCF-002。

分别设置地球、火星和月球重力：

| 环境 | 重力加速度 | 理想小角度周期（L=0.6 m） |
|---|---:|---:|
| 地球 | 9.81 m/s² | 1.554 s |
| 火星 | 3.71 m/s² | 2.527 s |
| 月球 | 1.62 m/s² | 3.824 s |

地球：

```xml
<option gravity="0 0 -9.81"/>
```

火星：

```xml
<option gravity="0 0 -3.71"/>
```

月球：

```xml
<option gravity="0 0 -1.62"/>
```

根据理想单摆周期公式：

$$
T\propto\frac{1}{\sqrt{g}}
$$

重力越小，单摆的摆动周期越长。

如果将重力设置为零：

```xml
<option gravity="0 0 0"/>
```

并且初始关节速度为零，那么单摆不会自行开始运动。

这说明：

关节提供运动自由度，但不会主动产生驱动力。

## 21. 实验五：添加关节限位

复用 MJCF-016。

将关节修改为：

```xml
<joint name="pendulum_joint"
       type="hinge"
       axis="0 1 0"
       damping="0.05"
       limited="true"
       range="-15 45"/>
```

这里的限位约束针对的是关节位置 q，而不是物理摆角 θ。

由于：

$$
\theta=30^\circ-q
$$

因此，关节运动范围：

$$
q\in[-15^\circ,45^\circ]
$$

对应的物理摆角范围为：

$$
\theta\in[-15^\circ,45^\circ]
$$

初始关节位置 q=0 位于允许范围内。

在摆动过程中，单摆可能到达关节限位，并产生相应的约束作用。

需要注意，MuJoCo 的关节限位通过软约束机制实现，并不意味着数值状态一定被严格截断在范围边界上。

## 22. 实验六：改变关节运动轴

将关节轴修改为：

```xml
axis="0 0 1"
```

此时关节轴沿单摆刚体的局部 Z 轴。

由于摆杆和摆球中心都位于该轴线上，重力不会产生绕该轴的驱动力矩。

在初始速度为零的情况下，单摆不再进行原来的往复摆动。

这一实验说明：

即使一个刚体具有旋转自由度，也只有沿允许运动方向的广义力矩才能驱动对应关节运动。

## 23. 从单摆到机器人运动学

从机器人建模角度看，本节的单摆可以抽象为：

```text
固定基座
   │
旋转关节
   │
刚体连杆
   │
末端参考点
```

这已经具备一个最基本的机器人运动链结构。

其关节空间为：

$$
q\in\mathbb{R}
$$

末端任务空间为：

$$
\mathbf{p}\in\mathbb{R}^{3}
$$

两者之间存在正运动学映射：

$$
\boxed{
\mathbf{p}=f(q)
}
$$

虽然末端位置使用三个坐标描述，但是由于系统只有一个自由度，末端只能沿一维圆形轨迹运动，而不能到达任意三维空间位置。

进一步对正运动学求导：

$$
\dot{\mathbf{p}}
=
\frac{\partial f(q)}{\partial q}
\dot{q}
$$

可以得到：

$$
\boxed{
\dot{\mathbf{p}}=\mathbf{J}(q)\dot{q}
}
$$

其中：

$$
\mathbf{J}(q)\in\mathbb{R}^{3\times1}
$$

就是位置雅可比矩阵。

本节暂时不要求掌握雅可比矩阵的具体计算方法。

这里只需要认识到：

一个简单的单摆已经包含了关节空间、任务空间、正运动学、速度映射和机器人动力学等基本概念。

这些内容将在后续 KIN 和 DYN 模块中逐步展开。

## 24. 从单摆到 Point-based World Model

如果不直接使用关节状态描述单摆，而是使用支点和摆球中心两个三维关键点，可以得到另一种系统表示。

定义：

$$
\mathbf{p}_{pivot}
=
\begin{bmatrix}
0\\
0\\
H
\end{bmatrix}
$$

以及：

$$
\mathbf{p}_{tip,t}
=
\begin{bmatrix}
x_t\\
y_t\\
z_t
\end{bmatrix}
$$

则时刻 t 的关键点状态可以表示为：

$$
\mathcal{P}_t=
\{
\mathbf{p}_{pivot},
\mathbf{p}_{tip,t}
\}
$$

两个关键点之间始终满足刚体几何约束：

$$
\boxed{
\|\mathbf{p}_{tip,t}
-\mathbf{p}_{pivot}\|_2=L
}
$$

同时满足运动平面约束：

$$
y_t=0
$$

如果进一步预测下一时刻的关键点位置，可以定义末端 Point Flow：

$$
\Delta\mathbf{p}_t
=
\mathbf{p}_{tip,t+1}
-
\mathbf{p}_{tip,t}
$$

从而得到：

$$
\mathbf{p}_{tip,t+1}
=
\mathbf{p}_{tip,t}
+
\Delta\mathbf{p}_t
$$

但是，任意预测得到的 Point Flow 并不一定满足单摆的物理运动约束。

例如，预测的末端位置可能导致摆长发生变化。

因此，一个具有物理一致性的 Point World Model 不仅需要预测关键点运动，还需要考虑：

- 刚体几何约束。
- 关节运动约束。
- 时间连续性。
- 动力学规律。

另外，仅凭单个时刻的关键点位置通常无法唯一确定未来运动，因为相同位置可能对应不同的运动速度。

因此，还需要引入速度信息或历史关键点序列。

单摆可以作为验证这类点空间动力学表示的最小实验环境。

## 25. 常见问题

### 为什么摆杆和摆球只需要一个 body？

因为它们之间没有相对运动，可以共同组成一个复合刚体。

### 为什么不需要真实的固定支架？

因为 hinge 关节已经限制了刚体的平移以及其他旋转自由度。

支架可以作为可视化结构添加，但不是实现关节约束的必要条件。

### 为什么单摆没有设置执行器也能运动？

因为重力能够产生绕关节运动轴的力矩。

执行器用于主动驱动系统，而重力属于环境中的物理作用。

### 为什么初始关节位置为零，但是摆杆已经倾斜了？

因为初始倾斜角通过 body 的 euler 属性定义。

关节位置表示相对于参考配置的运动量。

### 为什么测量周期与理论周期不完全相同？

可能的原因包括：

- 摆杆具有质量。
- 摆球具有有限尺寸和转动惯量。
- 初始摆角不满足小角度近似。
- 存在关节阻尼。
- 存在数值积分误差。

### 为什么摆球中心的 site 看不见？

因为它位于不透明摆球内部。

可以将摆球设置为半透明，或者直接通过 Python 读取 site 的位置。

### 为什么单摆没有自动停止？

如果没有阻尼、摩擦或其他明显的能量耗散机制，单摆会持续摆动。

### 单摆能否变成一个主动控制的机器人？

可以。

只需要在旋转关节上配置合适的 actuator，并通过控制输入驱动关节。

执行器与控制输入将在后续 CTRL 模块中学习。

## 26. 最终工程结构

完成所有实验后，工程目录可以组织为：

```text
mjcf_p002/
├── scene.xml
├── main.py
├── inspect_model.py
├── record_trajectory.py
├── plot_trajectory.py
└── pendulum_trajectory.npz
```

各文件的职责为：

| 文件 | 功能 |
|---|---|
| scene.xml | 描述单摆物理模型 |
| main.py | 启动交互式仿真 |
| inspect_model.py | 检查物理模型参数 |
| record_trajectory.py | 采集运动数据 |
| plot_trajectory.py | 可视化运动数据 |
| pendulum_trajectory.npz | 保存仿真轨迹 |

这种文件组织方式可以在后续机器人仿真项目中继续复用。

## 27. 建立可复用的仿真建模流程

通过本节综合实践，可以将一个机械系统的仿真建模过程总结为以下流程：

```mermaid
flowchart TD
    A[分析真实机械系统] --> B[确定几何尺寸]
    B --> C[建立坐标系]
    C --> D[拆分刚体结构]
    D --> E[定义几何体]
    E --> F[定义关节与运动约束]
    F --> G[配置动力学参数]
    G --> H[定义空间参考点]
    H --> I[运行仿真]
    I --> J[采集状态与轨迹]
    J --> K[验证几何与物理规律]
    K --> L{模型是否正确}
    L -->|否| C
    L -->|是| M[形成可复用仿真资产]
```

这一流程不仅适用于单摆，也适用于：

- 双摆。
- 多关节机械臂。
- 平行夹爪。
- 移动机器人。
- 灵巧手。
- 其他具有刚体运动结构的机械系统。

## 28. 本节总结

本节没有引入新的核心 XML 标签，而是通过组合已有知识，构建了一个完整的单摆仿真系统。

其最核心的模型结构为：

```xml
<body name="pendulum"
      pos="0 0 1.2"
      euler="0 -30 0">

    <joint type="hinge"
           axis="0 1 0"
           damping="0"/>

    <geom type="cylinder"
          size="0.01 0.3"
          pos="0 0 -0.3"/>

    <geom type="sphere"
          size="0.05"
          pos="0 0 -0.6"/>

    <site name="tip"
          pos="0 0 -0.6"
          size="0.008"/>

</body>
```

从代码结构来看，整个单摆模型只是由四种已经学习过的元素组成：

```text
body + joint + geom + site
```

但是，从物理系统角度看，它已经具备：

- 完整的刚体几何结构。
- 明确的运动自由度。
- 重力驱动的动力学行为。
- 可配置的关节阻尼。
- 可读取的关节状态。
- 可追踪的末端参考点。
- 可验证的运动学约束。

这正是原子知识学习方法的意义：复杂的机器人仿真程序，可以由简单、独立、可复用的知识模块逐步组合得到。

## 29. 掌握标准

### 基础建模

- [ ] 能够独立构建单摆 MJCF 文件。
- [ ] 能够正确设置刚体局部坐标系。
- [ ] 能够根据实际摆长计算摆杆尺寸。
- [ ] 能够正确设置旋转关节运动轴。
- [ ] 能够设置单摆初始角度。
- [ ] 能够定义摆球中心参考点。

### 物理理解

- [ ] 理解理想单摆与物理摆的区别。
- [ ] 理解重力如何产生恢复力矩。
- [ ] 理解摆长与摆动周期之间的关系。
- [ ] 理解关节阻尼如何影响摆动。
- [ ] 理解关节限位与阻尼的区别。

### 仿真验证（进阶）

- [ ] 能够记录关节位置和速度。
- [ ] 能够记录末端三维轨迹。
- [ ] 能够验证摆长保持不变。
- [ ] 能够验证摆动平面约束。
- [ ] 能够验证单摆的正运动学。
- [ ] 能够估计单摆的实际运动周期。
- [ ] 能够分析理论模型与仿真结果之间的差异。

## 30. 参考资料

- [MuJoCo XML Reference — body](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body)
- [MuJoCo XML Reference — joint](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-joint)
- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — site](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)

## 31. 后续知识

本节构建了一个只有一个运动自由度的单摆系统。

如果在单摆的末端继续连接一个具有独立旋转关节的刚体，就可以构建双摆。

```text
固定支点
    │
  Joint 1
    │
   Link 1
    │
  Joint 2
    │
   Link 2
    │
   Tip
```

双摆将进一步引入：

- 多刚体层级结构。
- 多关节运动。
- 父子坐标系变换。
- 多刚体动力学耦合。
- 非线性运动。
- 对初始条件的敏感性。

从机器人建模的角度看，双摆也是双关节串联机械臂的基础模型。

下一节：MJCF-P003：构建双摆仿真环境（Double Pendulum）。