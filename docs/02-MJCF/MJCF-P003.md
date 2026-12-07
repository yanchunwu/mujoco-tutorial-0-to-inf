# MJCF-P003：构建双摆仿真环境（Double Pendulum）

<!--
知识资产登记
- 知识编号：MJCF-P003
- 知识名称：构建双摆仿真环境
- 英文名称：Building a Double Pendulum Simulation
- 知识层级：L2 组合知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：CORE-P001、MJCF-009、MJCF-012、MJCF-015、MJCF-017、MJCF-018、MJCF-019、MJCF-P002
- 新增核心 API：无
- 复用知识：body、geom、joint、site、pos、euler、axis、damping
- 核心概念：多刚体系统、串联运动链、父子坐标系、动力学耦合、混沌运动
- 示例文件：scene.xml、main.py、record_trajectory.py、plot_trajectory.py
- 预计学习时间：30～40 分钟
- 验证状态：待本地运行验证
-->

在上一节教程中，我们通过组合 body、geom、joint 和 site，构建了一个具有单个旋转自由度的单摆系统。

如果在单摆的末端继续连接一个具有独立旋转关节的刚体，就可以得到一个双摆系统。

虽然双摆仅比单摆增加了一个刚体和一个关节，但是整个系统的运动特性发生了显著变化。

第一个摆杆的运动会影响第二个摆杆，第二个摆杆的运动也会通过动力学作用反过来影响第一个摆杆。

这意味着，我们不能再将每个关节的运动视为完全独立的过程。

这种多刚体之间的运动传递和动力学耦合，正是机器人运动学与动力学的重要研究内容。

从机器人建模的角度来看，双摆已经具备了串联机械臂的基本结构。

## 1. 学习目标

- 能够独立构建双摆仿真环境。
- 理解如何通过嵌套 body 构建串联运动链。
- 理解父刚体与子刚体之间的坐标变换。
- 理解相对关节角度与绝对摆角的区别。
- 理解多刚体系统中的动力学耦合。
- 能够获取两个摆杆末端的三维运动轨迹。
- 能够通过几何约束验证模型正确性。
- 初步认识双摆系统对初始条件的敏感性。

## 2. 知识模块组合

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-002 | 定义仿真全局参数 | 设置重力和仿真步长 |
| MJCF-004 | 创建几何物体 | 创建摆杆和摆球 |
| MJCF-005 | 定义几何物体的位置 | 设置局部位置 |
| MJCF-006 | 定义几何物体的尺寸 | 设置摆杆长度 |
| MJCF-008 | 定义几何物体的朝向 | 设置初始摆角 |
| MJCF-009 | 创建刚体 | 创建两个独立刚体 |
| MJCF-012 | 创建旋转关节 | 提供两个旋转自由度 |
| MJCF-015 | 定义关节运动轴 | 限制摆动平面 |
| MJCF-017 | 构建刚体层级结构 | 构建串联运动链 |
| MJCF-018 | 定义关节阻尼 | 配置能量耗散 |
| MJCF-019 | 定义参考位置与标记点 | 定义关节和末端关键点 |
| MJCF-P002 | 构建单摆 | 复用单摆建模结构 |
| CORE-P001 | 构建完整仿真程序 | 运行仿真 |

本节最重要的复用知识是 MJCF-017 中的刚体层级结构。

## 3. 分析双摆的物理结构

### 3.1 双摆的组成

```text
          固定支点 P0
               O
                \
                 \
                  \ L1
                   \
                    ● P1
                   /
                  /
              L2 /
                /
               ● P2
```

其中：

- P0：第一个摆杆的固定支点。
- P1：第一个摆杆的末端，也是第二个摆杆的旋转支点。
- P2：第二个摆杆的末端。
- L1：第一个摆杆的长度。
- L2：第二个摆杆的长度。

双摆包含两个能够相对旋转的刚体。

因此，双摆具有两个独立的旋转自由度。

### 3.2 单摆与双摆的区别

| 属性 | 单摆 | 双摆 |
|---|---|---|
| 运动刚体数量 | 1 | 2 |
| 旋转关节数量 | 1 | 2 |
| 运动自由度 | 1 | 2 |
| 刚体层级 | 单层 | 父子层级 |
| 动力学耦合 | 无多关节耦合 | 存在 |
| 运动特性 | 相对简单 | 可能出现复杂非线性运动 |
| 混沌运动 | 普通无驱动单摆不具有典型混沌运动 | 特定条件下可能出现 |

双摆不是两个彼此独立的单摆，而是一个相互连接的多刚体系统。

## 4. 确定模型参数

### 4.1 几何参数

| 参数 | 符号 | 数值 |
|---|---|---:|
| 固定支点高度 | H | 1.5 m |
| 第一摆杆长度 | L1 | 0.5 m |
| 第二摆杆长度 | L2 | 0.5 m |
| 摆杆半径 | r | 0.01 m |
| 摆球半径 | R | 0.04 m |
| 重力加速度 | g | 9.81 m/s² |
| 仿真步长 | Δt | 0.002 s |

两个摆杆完全竖直向下时，第二个摆球中心的高度为：

$$
z_{\min}=H-L_1-L_2
$$

代入参数：

$$
z_{\min}=1.5-0.5-0.5=0.5\ \mathrm{m}
$$

考虑摆球半径后，摆球底部距离地面仍然有：

$$
0.5-0.04=0.46\ \mathrm{m}
$$

因此，正常摆动过程中不会与地面发生碰撞。

### 4.2 初始运动参数

| 参数 | 设置 |
|---|---|
| 第一关节类型 | hinge |
| 第二关节类型 | hinge |
| 两个关节运动轴 | 局部 Y 轴 |
| 第一摆杆初始绝对摆角 | 60° |
| 第二摆杆初始绝对摆角 | 90° |
| 第二摆杆初始相对摆角 | 30° |
| 关节阻尼 | 0 |
| 关节限位 | 不启用 |
| 初始关节速度 | 0 |

本节先构建无关节阻尼的自由双摆系统。

## 5. 建立坐标系

### 5.1 世界坐标系

继续沿用上一节单摆的坐标系约定：

- X 轴：水平方向。
- Y 轴：垂直于摆动平面。
- Z 轴：竖直向上。

两个摆杆均在 XZ 平面内运动。

### 5.2 第一摆杆坐标系

将第一摆杆的局部坐标系原点设置在固定支点 P0。

第一摆杆沿其局部 Z 轴负方向延伸。

```text
        Z1
        ↑
        O ───→ X1
        │
        │
        │ L1
        │
        ● P1
```

因此，第一摆杆末端在其局部坐标系中的位置为：

$$
\mathbf{p}_{P_1}^{B_1}
=
\begin{bmatrix}
0\\
0\\
-L_1
\end{bmatrix}
$$

### 5.3 第二摆杆坐标系

将第二摆杆的局部坐标系原点设置在第一摆杆末端 P1。

因此，第二摆杆的 body 应当定义在第一摆杆的 body 内部。

```xml
<body name="link_1"
      pos="0 0 1.5">

    <body name="link_2"
          pos="0 0 -0.5">

    </body>

</body>
```

这里的：

```xml
pos="0 0 -0.5"
```

不是第二摆杆在世界坐标系中的位置，而是第二摆杆坐标系原点在第一摆杆局部坐标系中的位置。

无论第一摆杆如何旋转，第二摆杆的旋转支点都会跟随第一摆杆末端运动。

## 6. 构建刚体层级结构

双摆的 MJCF 结构可以表示为：

```text
worldbody
├── floor
├── pivot
└── link_1
    ├── joint_1
    ├── rod_1
    ├── bob_1
    ├── tip_1
    └── link_2
        ├── joint_2
        ├── rod_2
        ├── bob_2
        └── tip_2
```

其中：

- `link_1` 是第一摆杆刚体。
- `link_2` 是第二摆杆刚体。
- `joint_1` 描述第一摆杆相对于世界的旋转。
- `joint_2` 描述第二摆杆相对于第一摆杆的旋转。

需要注意，以下两种结构具有完全不同的物理意义。

### 6.1 错误结构：两个独立单摆

```xml
<worldbody>

    <body name="link_1">
        <joint type="hinge"/>
    </body>

    <body name="link_2">
        <joint type="hinge"/>
    </body>

</worldbody>
```

两个 body 都直接属于 worldbody，因此两个关节的支点分别固定在世界环境中。

它们不会自动构成双摆。

### 6.2 正确结构：串联双摆

```xml
<worldbody>

    <body name="link_1">

        <joint type="hinge"/>

        <body name="link_2">

            <joint type="hinge"/>

        </body>

    </body>

</worldbody>
```

这里省略了几何体和其他必要参数，仅用于说明层级结构。

通过嵌套 body，第二个刚体的运动建立在第一个刚体的运动基础上。

这就是串联运动链（Serial Kinematic Chain）的基本建模方式。

## 7. 构建第一摆杆

第一摆杆的建模方法与上一节单摆基本相同。

### 7.1 创建刚体和旋转关节

```xml
<body name="link_1"
      pos="0 0 1.5"
      euler="0 -60 0">

    <joint name="joint_1"
           type="hinge"
           pos="0 0 0"
           axis="0 1 0"
           damping="0"
           limited="false"/>

</body>
```

初始朝向设置为绕 Y 轴旋转 -60°，使第一摆杆向世界 X 轴正方向倾斜。

### 7.2 创建第一摆杆几何体

摆杆长度为 0.5 m，因此圆柱体半长度为 0.25 m。

```xml
<geom name="rod_1"
      type="cylinder"
      size="0.01 0.25"
      pos="0 0 -0.25"
      rgba="0.5 0.5 0.5 1"/>
```

### 7.3 创建第一摆球

```xml
<geom name="bob_1"
      type="sphere"
      size="0.04"
      pos="0 0 -0.5"
      rgba="0.2 0.5 0.9 1"/>
```

### 7.4 创建第一摆杆末端参考点

```xml
<site name="tip_1"
      pos="0 0 -0.5"
      size="0.008"
      rgba="1 0 0 1"/>
```

该参考点同时表示第二摆杆的旋转支点。

## 8. 构建第二摆杆

### 8.1 创建子刚体

在第一摆杆 body 内部创建：

```xml
<body name="link_2"
      pos="0 0 -0.5"
      euler="0 -30 0">

</body>
```

这里的初始朝向是相对于第一摆杆坐标系定义的。

第一摆杆初始绝对摆角为 60°，第二摆杆相对于第一摆杆再旋转 30°。

由于本例中的旋转轴相同，因此第二摆杆的初始绝对摆角为：

$$
\theta_{2,0}=60^\circ+30^\circ=90^\circ
$$

### 8.2 创建第二旋转关节

```xml
<joint name="joint_2"
       type="hinge"
       pos="0 0 0"
       axis="0 1 0"
       damping="0"
       limited="false"/>
```

第二个关节的运动轴使用第二摆杆的局部坐标系定义。

### 8.3 创建第二摆杆和摆球

```xml
<geom name="rod_2"
      type="cylinder"
      size="0.01 0.25"
      pos="0 0 -0.25"
      rgba="0.5 0.5 0.5 1"/>

<geom name="bob_2"
      type="sphere"
      size="0.04"
      pos="0 0 -0.5"
      rgba="1 0.5 0.1 1"/>
```

### 8.4 创建第二摆杆末端参考点

```xml
<site name="tip_2"
      pos="0 0 -0.5"
      size="0.008"
      rgba="1 0 0 1"/>
```

至此，第二摆杆的建模已经完成。

可以发现，第二摆杆本质上仍然是一个单摆，只不过其旋转支点不再固定于世界坐标系，而是固定于第一个摆杆的局部坐标系。

## 9. 完整工程实现

### 9.1 创建工程目录

```text
mjcf_p003/
├── scene.xml
└── main.py
```

### 9.2 编写 scene.xml

```xml
<mujoco model="double_pendulum">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 固定地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- MJCF-019：固定支点 -->
        <site name="pivot"
              type="sphere"
              pos="0 0 1.5"
              size="0.025"
              rgba="0.2 0.2 0.2 1"/>

        <!-- 第一摆杆 -->
        <body name="link_1"
              pos="0 0 1.5"
              euler="0 -60 0">

            <!-- MJCF-012：旋转关节 -->
            <joint name="joint_1"
                   type="hinge"
                   pos="0 0 0"
                   axis="0 1 0"
                   damping="0"
                   limited="false"/>

            <!-- 第一摆杆几何体 -->
            <geom name="rod_1"
                  type="cylinder"
                  size="0.01 0.25"
                  pos="0 0 -0.25"
                  rgba="0.5 0.5 0.5 1"/>

            <!-- 第一摆球 -->
            <geom name="bob_1"
                  type="sphere"
                  size="0.04"
                  pos="0 0 -0.5"
                  rgba="0.2 0.5 0.9 1"/>

            <!-- 第一摆杆末端 -->
            <site name="tip_1"
                  pos="0 0 -0.5"
                  size="0.008"
                  rgba="1 0 0 1"/>

            <!-- MJCF-017：子刚体 -->
            <body name="link_2"
                  pos="0 0 -0.5"
                  euler="0 -30 0">

                <!-- 第二旋转关节 -->
                <joint name="joint_2"
                       type="hinge"
                       pos="0 0 0"
                       axis="0 1 0"
                       damping="0"
                       limited="false"/>

                <!-- 第二摆杆几何体 -->
                <geom name="rod_2"
                      type="cylinder"
                      size="0.01 0.25"
                      pos="0 0 -0.25"
                      rgba="0.5 0.5 0.5 1"/>

                <!-- 第二摆球 -->
                <geom name="bob_2"
                      type="sphere"
                      size="0.04"
                      pos="0 0 -0.5"
                      rgba="1 0.5 0.1 1"/>

                <!-- 第二摆杆末端 -->
                <site name="tip_2"
                      pos="0 0 -0.5"
                      size="0.008"
                      rgba="1 0 0 1"/>

            </body>

        </body>

    </worldbody>

    <!-- 理想化实验：忽略两个摆杆之间的碰撞 -->
    <contact>
        <exclude body1="link_1"
                 body2="link_2"/>
    </contact>

</mujoco>
```

这里提前使用了 `contact` 和 `exclude`，用于明确排除两个摆杆刚体之间的碰撞，使实验主要关注关节约束和动力学耦合。

MuJoCo 默认通常已经过滤直接父子刚体之间的碰撞，此处显式排除是为了明确模型设计意图。

碰撞过滤的完整知识将在后续教程中介绍。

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

### 9.4 运行仿真

```bash
python main.py
```

预期可以观察到：

- 一个固定支点。
- 两个相互连接的摆杆。
- 第一摆杆末端的蓝色摆球。
- 第二摆杆末端的橙色摆球。
- 两个摆杆在重力作用下发生相互耦合的运动。

与单摆相比，第二摆杆的运动可能更加复杂。

## 10. 分析系统自由度

当前模型包含：

| 模型元素 | 数量 |
|---|---:|
| body（包含 world） | 3 |
| geom | 5 |
| joint | 2 |
| site | 3 |
| 运动自由度 | 2 |

系统的广义位置为：

$$
\mathbf{q}
=
\begin{bmatrix}
q_1\\
q_2
\end{bmatrix}
$$

系统的广义速度为：

$$
\dot{\mathbf{q}}
=
\begin{bmatrix}
\dot{q}_1\\
\dot{q}_2
\end{bmatrix}
$$

可以通过以下代码验证：

```python
print("Number of bodies:", model.nbody)
print("Number of geoms:", model.ngeom)
print("Number of joints:", model.njnt)
print("Number of sites:", model.nsite)

print("nq:", model.nq)
print("nv:", model.nv)
```

预期输出：

```text
Number of bodies: 3
Number of geoms: 5
Number of joints: 2
Number of sites: 3
nq: 2
nv: 2
```

虽然第二摆杆的空间运动同时受到两个关节影响，但系统仍然只有两个独立运动自由度。

## 11. 相对关节角度与绝对摆角

这是本节最重要的运动学概念之一。

### 11.1 定义绝对摆角

定义：

- θ1：第一摆杆相对于世界竖直向下方向的角度。
- θ2：第二摆杆相对于世界竖直向下方向的角度。

两个角度均以向世界 X 轴正方向倾斜为正。

### 11.2 定义相对关节角度

MuJoCo 中的关节位置为：

```python
data.qpos[0]
data.qpos[1]
```

分别对应：

$$
q_1,\quad q_2
$$

其中：

- q1 描述第一摆杆相对于参考配置的关节旋转。
- q2 描述第二摆杆相对于父刚体参考配置的关节旋转。

由于 XML 中已经设置了初始朝向，因此初始状态为：

$$
q_1=0,\qquad q_2=0
$$

但此时两个摆杆并不是竖直向下的。

### 11.3 角度转换关系

根据本节的旋转轴和符号约定：

$$
\boxed{
\theta_1=60^\circ-q_1
}
$$

$$
\boxed{
\theta_2=90^\circ-q_1-q_2
}
$$

实际进行数值计算时，需要将常量角度转换为弧度。

```python
theta_1 = np.deg2rad(60) - q1

theta_2 = np.deg2rad(90) - q1 - q2
```

可以发现，第二摆杆的绝对朝向同时受到两个关节角度的影响。

这正是串联运动链的基本特征。

## 12. 双摆的正运动学

### 12.1 固定支点

$$
\mathbf{p}_0=
\begin{bmatrix}
0\\
0\\
H
\end{bmatrix}
$$

### 12.2 第一摆杆末端位置

与单摆相同：

$$
\boxed{
\mathbf{p}_1=
\begin{bmatrix}
L_1\sin\theta_1\\
0\\
H-L_1\cos\theta_1
\end{bmatrix}
}
$$

### 12.3 第二摆杆末端位置

第二摆杆末端位置可以表示为第一摆杆末端位置与第二摆杆方向向量之和：

$$
\mathbf{p}_2
=
\mathbf{p}_1+
\begin{bmatrix}
L_2\sin\theta_2\\
0\\
-L_2\cos\theta_2
\end{bmatrix}
$$

展开后得到：

$$
\boxed{
\mathbf{p}_2=
\begin{bmatrix}
L_1\sin\theta_1+L_2\sin\theta_2\\
0\\
H-L_1\cos\theta_1-L_2\cos\theta_2
\end{bmatrix}
}
$$

这就是本节双摆系统的正运动学方程。

### 12.4 初始末端位置计算

初始条件为：

$$
L_1=L_2=0.5
$$

$$
H=1.5
$$

$$
\theta_1=60^\circ
$$

$$
\theta_2=90^\circ
$$

因此，第一摆杆末端位置为：

$$
\mathbf{p}_1
\approx
\begin{bmatrix}
0.4330\\
0\\
1.2500
\end{bmatrix}
$$

第二摆杆末端位置为：

$$
\mathbf{p}_2
\approx
\begin{bmatrix}
0.9330\\
0\\
1.2500
\end{bmatrix}
$$

这些理论坐标可以直接与 MuJoCo 中 `tip_1` 和 `tip_2` 的世界坐标进行比较。

## 13. 使用坐标变换理解串联运动链

除了直接使用三角函数，还可以通过齐次变换矩阵描述双摆结构。

设：

- W：世界坐标系。
- B1：第一摆杆坐标系。
- B2：第二摆杆坐标系。
- E：第二摆杆末端坐标系。

则坐标变换链为：

$$
W\rightarrow B_1\rightarrow B_2\rightarrow E
$$

对应的齐次变换关系为：

$$
\boxed{
\mathbf{T}_{WE}
=
\mathbf{T}_{WB_1}
\mathbf{T}_{B_1B_2}
\mathbf{T}_{B_2E}
}
$$

其中：

- 第一项由第一关节状态决定。
- 第二项由第二关节状态和固定连杆偏移决定。
- 第三项为末端参考点相对于第二摆杆的固定变换。

这就是串联机器人正运动学的基本计算方式。

对于具有 N 个关节的串联机器人，可以进一步推广为：

$$
\mathbf{T}_{WE}
=
\mathbf{T}_{WB_0}
\prod_{i=1}^{N}
\mathbf{T}_{B_{i-1}B_i}(q_i)
\mathbf{T}_{B_NE}
$$

MuJoCo 会根据 body 层级和 joint 状态自动完成这些变换。

完整的齐次变换矩阵计算将在后续 MATH 和 KIN 模块中学习。

## 14. 双摆的动力学耦合

### 14.1 什么是动力学耦合

对于两个独立的单摆，第一个单摆的运动不会影响第二个单摆。

但是在双摆中：

- 第一摆杆运动会改变第二摆杆支点的位置和速度。
- 第二摆杆运动会通过关节向第一摆杆传递作用力。
- 两个摆杆之间可以发生能量交换。
- 一个关节的加速度可能受到另一个关节状态的影响。

这种现象称为动力学耦合（Dynamic Coupling）。

需要区分两个概念：

**运动学层级传递：**

父刚体的位姿变化会影响子刚体的世界位姿。

**动力学耦合：**

子刚体的质量、惯性和运动也会影响父刚体的动力学响应。

因此，虽然 MJCF 使用父子树形结构描述机器人，但物理作用并不是只能从父节点向子节点单向传播。

### 14.2 理想双摆的质量矩阵

考虑一个简化的理想双摆：

- 两个摆杆均没有质量。
- 两个摆球均为质点。
- 摆球质量分别为 m1 和 m2。
- 使用两个绝对摆角作为广义坐标。

定义：

$$
\boldsymbol{\theta}
=
\begin{bmatrix}
\theta_1\\
\theta_2
\end{bmatrix}
$$

其质量矩阵为：

$$
\mathbf{M}(\boldsymbol{\theta})
=
\begin{bmatrix}
(m_1+m_2)L_1^2 &
m_2L_1L_2\cos(\theta_1-\theta_2)\\
m_2L_1L_2\cos(\theta_1-\theta_2) &
m_2L_2^2
\end{bmatrix}
$$

与单摆不同，这里不再只有一个标量转动惯量，而是出现了一个二维质量矩阵。

其中非对角元素体现了这组广义坐标下的惯性耦合关系。

需要注意，这个质量矩阵使用绝对摆角作为广义坐标，而本节 MuJoCo 模型使用相对关节角度，因此不能直接将两者的矩阵元素逐项比较。

### 14.3 一般机器人动力学方程

对于多关节机器人，可以使用以下形式描述动力学：

$$
\boxed{
\mathbf{M}(\mathbf{q})\ddot{\mathbf{q}}
+
\mathbf{C}(\mathbf{q},\dot{\mathbf{q}})\dot{\mathbf{q}}
+
\mathbf{g}(\mathbf{q})
+
\mathbf{D}\dot{\mathbf{q}}
=
\boldsymbol{\tau}
}
$$

其中：

| 符号 | 含义 |
|---|---|
| M(q) | 质量矩阵 |
| C(q, q̇)q̇ | 科氏力与离心力相关项 |
| g(q) | 重力项 |
| Dq̇ | 黏性阻尼项 |
| τ | 外部广义驱动力矩 |

对于本节无执行器、无阻尼且不发生接触的自由双摆：

$$
\boldsymbol{\tau}=\mathbf{0}
$$

$$
\mathbf{D}=\mathbf{0}
$$

但两个关节仍然可以在重力作用下产生复杂运动。

本节只需要建立多刚体动力学耦合的基本认识，不要求手动求解动力学方程。

## 15. 记录双摆的运动轨迹

### 15.1 数据定义

在每一个仿真时刻记录：

- 仿真时间。
- 两个关节的位置。
- 两个关节的速度。
- 三个空间关键点的位置。

三个关键点分别为：

$$
\mathcal{P}_t=
\{
\mathbf{p}_{0,t},
\mathbf{p}_{1,t},
\mathbf{p}_{2,t}
\}
$$

### 15.2 编写 record_trajectory.py

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

site_names = [
    "pivot",
    "tip_1",
    "tip_2"
]

site_ids = []

for name in site_names:

    site_id = mujoco.mj_name2id(
        model,
        mujoco.mjtObj.mjOBJ_SITE,
        name
    )

    if site_id == -1:
        raise ValueError(f"Site not found: {name}")

    site_ids.append(site_id)

duration = 20.0

num_steps = round(
    duration / model.opt.timestep
)

timestamps = []
joint_positions = []
joint_velocities = []
keypoint_positions = []

for step in range(num_steps + 1):

    # 更新当前状态对应的空间位姿
    mujoco.mj_forward(model, data)

    timestamps.append(data.time)

    joint_positions.append(
        data.qpos.copy()
    )

    joint_velocities.append(
        data.qvel.copy()
    )

    keypoint_positions.append(
        data.site_xpos[site_ids].copy()
    )

    if step < num_steps:
        mujoco.mj_step(model, data)

timestamps = np.array(timestamps)

joint_positions = np.stack(
    joint_positions
)

joint_velocities = np.stack(
    joint_velocities
)

keypoint_positions = np.stack(
    keypoint_positions
)

np.savez(
    "double_pendulum_trajectory.npz",
    time=timestamps,
    qpos=joint_positions,
    qvel=joint_velocities,
    keypoints=keypoint_positions,
    site_names=np.array(site_names)
)

print("Time:", timestamps.shape)
print("Joint positions:", joint_positions.shape)
print("Joint velocities:", joint_velocities.shape)
print("Keypoints:", keypoint_positions.shape)
```

运行：

```bash
python record_trajectory.py
```

预期输出：

```text
Time: (10001,)
Joint positions: (10001, 2)
Joint velocities: (10001, 2)
Keypoints: (10001, 3, 3)
```

其中，关键点轨迹的数据维度为：

$$
\mathcal{P}
\in
\mathbb{R}^{T\times N\times3}
$$

在本节中：

$$
T=10001,\qquad N=3
$$

## 16. 可视化双摆运动轨迹

如果尚未安装 Matplotlib：

```bash
pip install matplotlib
```

创建 `plot_trajectory.py`：

```python
import numpy as np
import matplotlib.pyplot as plt

trajectory = np.load(
    "double_pendulum_trajectory.npz"
)

time = trajectory["time"]
qpos = trajectory["qpos"]
qvel = trajectory["qvel"]
keypoints = trajectory["keypoints"]

q1 = qpos[:, 0]
q2 = qpos[:, 1]

# 转换为绝对摆角
theta1 = np.deg2rad(60) - q1
theta2 = np.deg2rad(90) - q1 - q2

# 绘制绝对摆角
plt.figure()

plt.plot(
    time,
    np.rad2deg(theta1),
    label="Link 1"
)

plt.plot(
    time,
    np.rad2deg(theta2),
    label="Link 2"
)

plt.xlabel("Time (s)")
plt.ylabel("Absolute angle (deg)")
plt.title("Double Pendulum Angles")
plt.legend()
plt.grid(True)

# 绘制关节速度
plt.figure()

plt.plot(
    time,
    qvel[:, 0],
    label="Joint 1"
)

plt.plot(
    time,
    qvel[:, 1],
    label="Joint 2"
)

plt.xlabel("Time (s)")
plt.ylabel("Joint velocity (rad/s)")
plt.title("Joint Velocities")
plt.legend()
plt.grid(True)

# 获取两个摆杆的末端轨迹
p1 = keypoints[:, 1]
p2 = keypoints[:, 2]

plt.figure()

plt.plot(
    p1[:, 0],
    p1[:, 2],
    label="Tip 1"
)

plt.plot(
    p2[:, 0],
    p2[:, 2],
    label="Tip 2",
    alpha=0.7
)

plt.scatter(
    [0],
    [1.5],
    label="Pivot"
)

plt.xlabel("X (m)")
plt.ylabel("Z (m)")
plt.title("Double Pendulum Trajectories")
plt.axis("equal")
plt.legend()
plt.grid(True)

plt.show()
```

运行：

```bash
python plot_trajectory.py
```

与单摆实验不同：

- 第一摆杆末端仍然沿固定圆周上的部分区域运动。
- 第二摆杆末端不再局限于单个固定圆周。
- 两个关节的角度和速度曲线可能呈现复杂的非周期性变化。

具体运动形态取决于初始条件、质量分布、阻尼和数值积分方法。

## 17. 验证仿真模型的正确性

### 17.1 验证第一摆杆长度

第一摆杆必须始终满足：

$$
\|\mathbf{p}_1-\mathbf{p}_0\|_2=L_1
$$

### 17.2 验证第二摆杆长度

第二摆杆必须始终满足：

$$
\|\mathbf{p}_2-\mathbf{p}_1\|_2=L_2
$$

### 17.3 编写几何约束验证程序

创建 `validate_trajectory.py`：

```python
import numpy as np

trajectory = np.load(
    "double_pendulum_trajectory.npz"
)

keypoints = trajectory["keypoints"]

p0 = keypoints[:, 0]
p1 = keypoints[:, 1]
p2 = keypoints[:, 2]

L1 = np.linalg.norm(
    p1 - p0,
    axis=1
)

L2 = np.linalg.norm(
    p2 - p1,
    axis=1
)

error1 = np.abs(L1 - 0.5)
error2 = np.abs(L2 - 0.5)

print("Mean length 1:", L1.mean())
print("Mean length 2:", L2.mean())

print("Max length error 1:", error1.max())
print("Max length error 2:", error2.max())

print(
    "Max Y error:",
    np.abs(keypoints[:, :, 1]).max()
)
```

预期结果：

```text
Mean length 1: 接近 0.5
Mean length 2: 接近 0.5
Max length error 1: 接近 0
Max length error 2: 接近 0
Max Y error: 接近 0
```

可以进一步使用断言进行自动验证：

```python
assert error1.max() < 1e-8
assert error2.max() < 1e-8

assert np.abs(
    keypoints[:, :, 1]
).max() < 1e-8
```

这里的误差阈值是针对本节简单刚体模型设置的数值检查标准。

这些检查可以验证运动链的几何结构，但不能单独证明动力学参数完全正确。

## 18. 验证双摆正运动学

根据记录的关节角度计算理论关键点位置：

```python
qpos = trajectory["qpos"]

theta1 = np.deg2rad(60) - qpos[:, 0]

theta2 = (
    np.deg2rad(90)
    - qpos[:, 0]
    - qpos[:, 1]
)

expected_p1 = np.column_stack([
    0.5 * np.sin(theta1),
    np.zeros_like(theta1),
    1.5 - 0.5 * np.cos(theta1)
])

expected_p2 = expected_p1 + np.column_stack([
    0.5 * np.sin(theta2),
    np.zeros_like(theta2),
    -0.5 * np.cos(theta2)
])

fk_error1 = np.linalg.norm(
    expected_p1 - p1,
    axis=1
)

fk_error2 = np.linalg.norm(
    expected_p2 - p2,
    axis=1
)

print("Link 1 FK error:", fk_error1.max())
print("Link 2 FK error:", fk_error2.max())
```

如果理论坐标与 MuJoCo 计算结果基本一致，则说明：

- 父子坐标系定义正确。
- 关节旋转方向正确。
- 连杆长度正确。
- 相对角度与绝对角度的转换关系正确。

这是验证机器人正运动学模型的一种基本方法。

## 19. 实验一：验证父子运动传递

为了单独观察运动学关系，可以不执行物理仿真，而是直接设置关节位置。

创建 `test_kinematics.py`：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

tip1_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "tip_1"
)

tip2_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "tip_2"
)

configurations = [
    [0, 0],
    [30, 0],
    [0, 30],
    [30, 30]
]

for configuration in configurations:

    data.qpos[:] = np.deg2rad(
        configuration
    )

    mujoco.mj_forward(model, data)

    print("Joint angles:", configuration)

    print(
        "Tip 1:",
        data.site_xpos[tip1_id]
    )

    print(
        "Tip 2:",
        data.site_xpos[tip2_id]
    )
```

重点观察以下现象：

| 关节变化 | 第一摆杆末端 | 第二摆杆末端 |
|---|---|---|
| 只改变 q1 | 发生变化 | 发生变化 |
| 只改变 q2 | 保持不变 | 发生变化 |
| 同时改变 q1、q2 | 发生变化 | 发生变化 |

这就是串联运动链的运动学依赖关系。

需要注意，这个实验直接修改关节状态，只验证运动学关系，并不是通过物理力矩驱动机器人运动。

## 20. 实验二：改变第二摆杆长度

将第二摆杆长度从 0.5 m 修改为 0.3 m。

需要修改：

```xml
<geom name="rod_2"
      type="cylinder"
      size="0.01 0.15"
      pos="0 0 -0.15"/>
```

```xml
<geom name="bob_2"
      type="sphere"
      size="0.04"
      pos="0 0 -0.3"/>
```

```xml
<site name="tip_2"
      pos="0 0 -0.3"
      size="0.008"/>
```

注意，不需要修改第二摆杆 body 的位置：

```xml
<body name="link_2"
      pos="0 0 -0.5">
```

因为这个位置由第一摆杆长度决定，而不是第二摆杆长度决定。

重新运行仿真，观察：

- 第二摆杆的运动范围。
- 第二摆杆的摆动速度。
- 两个摆杆之间的运动耦合。
- 第一摆杆运动是否也发生变化。

修改第二摆杆长度还会改变其质量和惯性推断结果，因此这个实验同时改变了几何结构与动力学参数。

如果希望严格研究长度这一单一变量，需要进一步控制质量和惯性。

## 21. 实验三：改变关节阻尼

分别设置两个关节的阻尼。

| 实验 | Joint 1 | Joint 2 |
|---|---:|---:|
| A | 0 | 0 |
| B | 0.05 | 0.05 |
| C | 0.2 | 0 |
| D | 0 | 0.2 |
| E | 0.2 | 0.2 |

例如：

```xml
<joint name="joint_1"
       type="hinge"
       axis="0 1 0"
       damping="0.2"/>
```

```xml
<joint name="joint_2"
       type="hinge"
       axis="0 1 0"
       damping="0"/>
```

重点观察：

当只给第一个关节添加阻尼时，第二个关节的运动是否也会受到影响？

对于黏性关节阻尼，系统机械能的耗散率为：

$$
\frac{dE}{dt}
=
-b_1\dot{q}_1^2
-b_2\dot{q}_2^2
$$

即使只有一个关节具有阻尼，由于两个刚体之间存在动力学耦合，整个系统的能量也可能逐渐减少。

## 22. 实验四：改变第二关节运动轴

原始模型中两个关节的运动轴均为：

```xml
axis="0 1 0"
```

因此，双摆在同一个平面内运动。

现在将第二个关节修改为：

```xml
<joint name="joint_2"
       type="hinge"
       axis="1 0 0"/>
```

此时两个关节的运动轴不再平行。

第二摆杆可以离开原来的 XZ 平面，但在完全对称的初始条件下，也可能需要额外扰动才能明显观察到这种运动。

这个实验说明：

即使机器人只有两个关节，也可以通过不同的关节轴配置构建不同的空间运动结构。

修改运动轴后，前面的平面正运动学公式和 Y 坐标为零的验证条件将不再适用。

## 23. 实验五：删除第二个关节

删除：

```xml
<joint name="joint_2"
       type="hinge"
       axis="0 1 0"/>
```

但保留第二摆杆 body 及其全部几何体。

此时：

- 第二摆杆仍然属于第一摆杆的子刚体。
- 第二摆杆仍然会跟随第一摆杆运动。
- 两个摆杆之间不再具有独立相对运动。
- 整个系统只剩下一个运动自由度。

此时模型更接近一个具有固定折角的复合物理摆。

预期：

```text
nq = 1
nv = 1
```

这个实验进一步说明：

**body 层级定义结构关系，joint 定义相对运动关系。**

两个概念不能混为一谈。

## 24. 实验六：双摆对初始条件的敏感性

双摆是研究非线性动力学与混沌现象的经典系统。

在某些能量和初始条件下，即使两个系统的初始状态只有很小的差异，经过一段时间演化后，也可能产生显著不同的运动轨迹。

### 24.1 设置两组初始条件

为了提高观察到复杂运动的可能性，使用较大的初始摆角。

第一组：

$$
\theta_{1,0}=120^\circ
$$

$$
\theta_{2,0}=150^\circ
$$

第二组：

$$
\theta_{1,0}=120.01^\circ
$$

$$
\theta_{2,0}=150^\circ
$$

两组系统的初始第一摆杆角度只相差 0.01°。

### 24.2 创建两个独立仿真状态

创建 `compare_initial_conditions.py`：

```python
import mujoco
import numpy as np
import matplotlib.pyplot as plt

model = mujoco.MjModel.from_xml_path("scene.xml")

data_a = mujoco.MjData(model)
data_b = mujoco.MjData(model)

# 原始模型的参考绝对摆角为 60° 和 90°
# 目标绝对摆角为 120° 和 150°

data_a.qpos[:] = np.deg2rad([
    -60.0,
    0.0
])

data_b.qpos[:] = np.deg2rad([
    -60.01,
    0.01
])

tip_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "tip_2"
)

duration = 30.0

num_steps = round(
    duration / model.opt.timestep
)

timestamps = []
errors = []

trajectory_a = []
trajectory_b = []

for step in range(num_steps + 1):

    mujoco.mj_forward(model, data_a)
    mujoco.mj_forward(model, data_b)

    p_a = data_a.site_xpos[tip_id].copy()
    p_b = data_b.site_xpos[tip_id].copy()

    trajectory_a.append(p_a)
    trajectory_b.append(p_b)

    errors.append(
        np.linalg.norm(p_a - p_b)
    )

    timestamps.append(data_a.time)

    if step < num_steps:
        mujoco.mj_step(model, data_a)
        mujoco.mj_step(model, data_b)

trajectory_a = np.stack(trajectory_a)
trajectory_b = np.stack(trajectory_b)

errors = np.array(errors)
timestamps = np.array(timestamps)

plt.figure()

plt.plot(timestamps, errors)

plt.xlabel("Time (s)")
plt.ylabel("Tip position difference (m)")
plt.title("Sensitivity to Initial Conditions")
plt.grid(True)

plt.figure()

plt.semilogy(
    timestamps,
    np.maximum(errors, 1e-12)
)

plt.xlabel("Time (s)")
plt.ylabel("Position difference (m)")
plt.title("Log-scale Trajectory Divergence")
plt.grid(True)

plt.show()
```

这里使用了一个重要的 MuJoCo 设计特点：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")

data_a = mujoco.MjData(model)
data_b = mujoco.MjData(model)
```

同一个 MjModel 可以对应多个独立的 MjData。

两个仿真系统共享相同的模型结构和物理参数，但拥有独立的运行状态。

这种方式可以用于：

- 初始条件对比实验。
- 多条轨迹生成。
- 参数敏感性分析。
- 机器人策略评估。
- 并行仿真环境设计。

### 24.3 如何理解实验结果

如果初始误差在一段时间内逐渐放大，说明系统在当前条件下可能具有较强的初始状态敏感性。

在典型混沌系统中，微小扰动可能在一定时间范围内近似满足：

$$
\delta(t)\approx\delta_0e^{\lambda t}
$$

其中 λ 与李雅普诺夫指数有关。

不过，仅凭两条轨迹发生分离，还不能严格证明系统存在混沌。

严谨的混沌分析还需要考虑相空间状态、扰动方向、数值误差以及李雅普诺夫指数等指标。

## 25. 实验七：分析仿真步长对长期预测的影响

分别设置：

```xml
<option timestep="0.001"/>
```

```xml
<option timestep="0.002"/>
```

```xml
<option timestep="0.005"/>
```

```xml
<option timestep="0.01"/>
```

保持模型参数和初始条件完全一致，分别记录 20 秒的运动轨迹。

比较时应当使用相同的物理时间，而不是相同的仿真步数。

重点观察：

- 短期轨迹是否基本一致。
- 长期轨迹是否逐渐产生差异。
- 仿真步长是否影响机械能误差。
- 几何约束是否仍然保持。

对于初始条件敏感的非线性系统，即使数值积分误差很小，也可能在长期演化过程中被放大。

因此，较小的仿真步长通常有助于提高数值积分精度，但不能保证不同仿真设置下的长期轨迹始终完全一致。

## 26. 从双摆到双关节机械臂

从结构上看，双摆已经是一个具有两个旋转关节的串联机器人。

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

它与双关节机械臂共享以下基本结构：

| 属性 | 双摆 | 双关节机械臂 |
|---|---|---|
| 串联刚体 | 是 | 是 |
| 旋转关节 | 2 | 2 |
| 正运动学 | 存在 | 存在 |
| 动力学耦合 | 存在 | 存在 |
| 末端参考点 | 存在 | 存在 |
| 主动执行器 | 本节没有 | 通常具有 |
| 任务目标 | 自由运动 | 受控操作 |

如果为两个关节添加执行器，就可以将被动双摆进一步转化为主动控制的机械系统。

其控制输入可以表示为：

$$
\boldsymbol{\tau}
=
\begin{bmatrix}
\tau_1\\
\tau_2
\end{bmatrix}
$$

通过合理控制两个关节的力矩，可以改变机械系统的运动轨迹。

执行器和控制方法将在后续 CTRL 模块中系统介绍。

## 27. 从双摆到 Point-based World Model

上一节单摆使用两个关键点描述系统。

对于双摆，可以使用三个关键点：

$$
\mathcal{P}_t=
\{
\mathbf{p}_{0,t},
\mathbf{p}_{1,t},
\mathbf{p}_{2,t}
\}
$$

它们之间具有明确的拓扑关系：

```text
P0 ─── P1 ─── P2
```

可以进一步定义一个图结构：

$$
\mathcal{G}_t=(\mathcal{V}_t,\mathcal{E})
$$

其中节点集合为：

$$
\mathcal{V}_t=
\{
\mathbf{p}_{0,t},
\mathbf{p}_{1,t},
\mathbf{p}_{2,t}
\}
$$

边集合为：

$$
\mathcal{E}=
\{
(0,1),(1,2)
\}
$$

每条边都具有固定长度约束：

$$
\|\mathbf{p}_{1,t}-\mathbf{p}_{0,t}\|_2=L_1
$$

$$
\|\mathbf{p}_{2,t}-\mathbf{p}_{1,t}\|_2=L_2
$$

### 27.1 Point Flow

定义每个关键点的运动为：

$$
\Delta\mathbf{p}_{i,t}
=
\mathbf{p}_{i,t+1}
-
\mathbf{p}_{i,t}
$$

则下一时刻的关键点位置为：

$$
\mathbf{p}_{i,t+1}
=
\mathbf{p}_{i,t}
+
\Delta\mathbf{p}_{i,t}
$$

对于固定支点：

$$
\Delta\mathbf{p}_{0,t}=\mathbf{0}
$$

而 P1 和 P2 的运动并不是彼此独立的。

### 27.2 几何一致性约束

如果使用神经网络预测下一时刻关键点，可以构建边长一致性损失：

$$
\mathcal{L}_{geo}
=
\sum_{(i,j)\in\mathcal{E}}
\left(
\|\hat{\mathbf{p}}_{i,t+1}
-\hat{\mathbf{p}}_{j,t+1}\|_2
-L_{ij}
\right)^2
$$

同时可以构建关键点预测损失：

$$
\mathcal{L}_{pred}
=
\sum_i
\|\hat{\mathbf{p}}_{i,t+1}
-\mathbf{p}_{i,t+1}\|_2^2
$$

组合得到：

$$
\mathcal{L}
=
\mathcal{L}_{pred}
+
\lambda_{geo}\mathcal{L}_{geo}
$$

不过，边长一致性只能保证部分几何约束，不能保证预测结果满足真实动力学。

还需要考虑：

- 固定支点约束。
- 关节运动平面约束。
- 速度与加速度。
- 质量与惯性。
- 外部作用力。
- 时间连续性。

### 27.3 为什么双摆适合作为 World Model 的最小实验环境

双摆具有以下特点：

- 状态维度较低。
- 可以精确获取三维关键点真值。
- 具有明确的结构拓扑。
- 具有多刚体动力学耦合。
- 具有非线性运动特性。
- 可以研究长期预测误差累积。
- 可以方便地改变物理参数。

因此，可以利用双摆构建一个小规模的动力学学习实验，比较不同的状态表示。

| 状态表示 | 示例 |
|---|---|
| Joint State | q1、q2、q̇1、q̇2 |
| Point State | P0、P1、P2 |
| Point + Velocity | 关键点位置与速度 |
| Point History | 连续多帧关键点 |
| Graph State | 关键点与连接关系 |
| Pixel State | RGB 图像序列 |

需要注意，单帧关键点位置无法唯一确定系统的未来状态。

两个系统可以具有完全相同的关键点位置，却具有不同的速度、质量分布或外部作用力，从而产生不同的未来运动。

因此，点空间表示能够减少对外观信息的依赖，但并不会自动解决动力学预测问题。

## 28. 常见问题

### 为什么第二摆杆必须定义在第一摆杆内部？

因为第二摆杆的旋转支点位于第一摆杆末端。

通过父子 body 结构，可以自动实现支点位置和坐标系的运动传递。

### 为什么第二摆杆的 pos 不需要随时间修改？

因为 pos 定义的是第二摆杆相对于第一摆杆的固定局部位置。

MuJoCo 会根据第一摆杆的当前状态自动计算第二摆杆的世界位置。

### 为什么第二关节角度不是第二摆杆的绝对角度？

因为第二关节描述的是子刚体相对于父刚体参考配置的旋转。

第二摆杆的世界朝向同时受到两个关节状态影响。

### 为什么两个关节的初始 qpos 都是零？

因为初始摆角通过 body 的 euler 属性定义。

qpos 表示相对于该参考配置的关节位置。

### 为什么改变第二摆杆质量会影响第一摆杆？

因为两个刚体之间存在动力学耦合。

第二摆杆的质量和惯性会影响整个系统的质量矩阵和动力学响应。

### 双摆一定会出现混沌运动吗？

不一定。

在较小摆角、较低能量或特定初始条件下，双摆可能表现为相对规则的耦合振荡。

### 为什么第二摆杆可以穿过第一摆杆？

因为本节采用理想化双摆结构，显式排除了两个摆杆刚体之间的碰撞。

如果希望模拟真实机械结构，需要进一步设计连杆外形、碰撞过滤和关节限位。

### 为什么长期仿真轨迹可能不一致？

双摆可能对初始状态和数值积分误差非常敏感。

长期轨迹差异并不一定意味着模型结构存在错误。

### 能否通过三个关键点恢复两个关节角度？

在本节已知连杆长度、平面约束和坐标系约定的条件下，可以根据两个连杆方向恢复相应角度，但存在角度周期性问题。

如果需要恢复完整三维刚体朝向，仅有每段连杆的两个端点通常不足以确定绕连杆自身轴线的旋转。

## 29. 最终工程结构

完成全部实验后，工程可以组织为：

```text
mjcf_p003/
├── scene.xml
├── main.py
├── record_trajectory.py
├── plot_trajectory.py
├── validate_trajectory.py
├── test_kinematics.py
├── compare_initial_conditions.py
└── double_pendulum_trajectory.npz
```

| 文件 | 功能 |
|---|---|
| scene.xml | 定义双摆模型 |
| main.py | 启动交互式仿真 |
| record_trajectory.py | 采集关节和关键点状态 |
| plot_trajectory.py | 绘制运动轨迹 |
| validate_trajectory.py | 验证几何与运动学约束 |
| test_kinematics.py | 验证父子运动传递 |
| compare_initial_conditions.py | 比较不同初始条件 |
| double_pendulum_trajectory.npz | 保存仿真数据 |

## 30. 本节总结

本节没有新增需要独立掌握的核心 API，而是将之前的单摆模型通过 body 嵌套扩展为双摆。

其最核心的代码结构为：

```xml
<body name="link_1">

    <joint name="joint_1"
           type="hinge"
           axis="0 1 0"/>

    <!-- 第一摆杆几何体 -->

    <body name="link_2"
          pos="0 0 -0.5">

        <joint name="joint_2"
               type="hinge"
               axis="0 1 0"/>

        <!-- 第二摆杆几何体 -->

    </body>

</body>
```

以上为结构示意，实际可运行模型还需要完整的几何体与惯性信息。

本节建立了三个重要认识。

第一，复杂机器人结构可以通过简单刚体模块递归组合得到。

第二，运动学中的父子层级关系与动力学中的相互耦合是不同的概念。

第三，机器人系统不仅可以使用关节状态表示，还可以使用具有几何约束和拓扑关系的三维关键点表示。

从单摆到双摆，新增的代码并不复杂，但系统的物理行为却发生了显著变化。

这正是组合知识的价值。

## 31. 掌握标准

### 基础建模

- [ ] 能够独立构建双摆模型。
- [ ] 能够通过嵌套 body 构建串联运动链。
- [ ] 能够正确设置两个关节的位置和运动轴。
- [ ] 能够设置两个摆杆的初始相对朝向。
- [ ] 能够为两个摆杆定义末端 site。

### 运动学理解

- [ ] 理解相对关节角度与绝对摆角的区别。
- [ ] 理解父刚体运动如何影响子刚体。
- [ ] 能够计算两个摆杆末端的理论坐标。
- [ ] 能够验证双摆的连杆长度约束。
- [ ] 能够理解串联坐标变换链。

### 动力学理解

- [ ] 理解多刚体动力学耦合。
- [ ] 理解关节阻尼对整个系统的影响。
- [ ] 理解初始条件敏感性。
- [ ] 理解仿真步长对长期轨迹的影响。

### 进阶应用

- [ ] 能够采集双摆关键点轨迹。
- [ ] 能够使用同一个 MjModel 创建多个 MjData。
- [ ] 能够构建双摆的图结构表示。
- [ ] 理解点空间几何约束与动力学约束的区别。

## 32. 参考资料

- [MuJoCo XML Reference — body](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body)
- [MuJoCo XML Reference — joint](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-joint)
- [MuJoCo XML Reference — site](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site)
- [MuJoCo XML Reference — contact](https://mujoco.readthedocs.io/en/stable/XMLreference.html#contact)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)

## 33. 后续知识

通过单摆和双摆两个综合实践项目，我们已经掌握了串联刚体运动系统的基本建模方法。

接下来，我们将从经典物理系统转向真正的机器人结构建模，构建一个具有固定基座、两个旋转关节、两段连杆和末端执行器参考坐标系的双关节机械臂。

重点将从观察被动动力学运动，转向机器人结构设计、关节配置、工作空间以及末端位姿描述。

下一节：MJCF-P004：构建双关节机械臂（Two-Link Robotic Arm）。