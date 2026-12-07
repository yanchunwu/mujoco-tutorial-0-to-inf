# MJCF-024：定义碰撞过滤规则（Collision Filtering）

<!--
知识资产登记
- 知识编号：MJCF-024
- 知识名称：定义碰撞过滤规则
- 英文名称：Collision Filtering
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-009、MJCF-010、MJCF-017、MJCF-023
- 核心属性：contype、conaffinity
- 辅助元素：contact、exclude、pair
- 核心概念：碰撞检测、碰撞过滤、二进制位掩码、按位与运算、碰撞关系矩阵
- 示例文件：scene.xml、main.py、inspect_collision.py
- 预计学习时间：20～25 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经能够定义物体的几何结构、质量、惯性以及摩擦属性。

但是，在构建更加复杂的机器人仿真环境时，我们会遇到一个新的问题：并不是所有几何体之间都应该发生碰撞。

例如：

- 机械臂的不同连杆之间需要进行自碰撞检测。
- 某些相邻连杆之间的碰撞需要被忽略。
- 用于展示机器人外观的几何模型不应该重复参与物理碰撞。
- 夹爪需要与被操作物体发生碰撞。
- 用于辅助可视化的几何体不应该阻碍机器人运动。
- 多个独立的仿真实验可能需要在同一个场景中彼此隔离。

因此，我们需要一种机制，用于定义哪些几何体之间允许发生碰撞，哪些几何体之间不允许发生碰撞。

这种机制称为碰撞过滤（Collision Filtering）。

本节学习 MuJoCo 中用于实现碰撞过滤的两个核心属性：`contype` 和 `conaffinity`。

## 1. 学习目标

- 理解碰撞检测与碰撞过滤的区别。
- 掌握 contype 和 conaffinity 的使用方法。
- 理解二进制位掩码及按位与运算。
- 掌握 MuJoCo 的碰撞位掩码判断规则。
- 能够为不同类别的物体设计碰撞关系。
- 能够创建不参与碰撞的几何体。
- 理解 contact exclude 和 contact pair 的基本用途。
- 能够构建机器人仿真环境的碰撞关系矩阵。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 定义碰撞几何 |
| MJCF-009 | 创建刚体 | 组织物体结构 |
| MJCF-010 | 理解刚体与几何体的关系 | 理解碰撞的作用对象 |
| MJCF-011 | 创建自由关节 | 构建动态物体 |
| MJCF-017 | 构建刚体层级结构 | 理解机器人自碰撞 |
| MJCF-023 | 定义物体的摩擦属性 | 理解接触作用 |
| CORE-005 | 推进一步物理仿真 | 验证碰撞行为 |

## 3. 碰撞检测与碰撞过滤

### 3.1 碰撞检测（Collision Detection）

碰撞检测用于判断两个几何体是否满足产生接触的几何条件。

例如：

```xml
<geom type="sphere" size="0.1"/>
```

以及：

```xml
<geom type="plane" size="2 2 0.1"/>
```

当球体接近地面时，MuJoCo 可以根据两个几何体的形状、位置和接触距离等信息生成接触。

接触求解器随后计算接触力，从而使球体受到地面的支撑作用。

### 3.2 碰撞过滤（Collision Filtering）

碰撞过滤用于判断两个几何体是否有资格参与碰撞检测。

即使两个几何体在空间中发生重叠，如果碰撞过滤规则禁止它们发生碰撞，MuJoCo 也可以忽略它们之间的接触。

因此，可以将碰撞处理过程简化为：

```mermaid
flowchart TD
    A[候选几何体对] --> B{是否通过碰撞过滤}
    B -->|否| C[忽略该几何体对]
    B -->|是| D[几何碰撞检测]
    D --> E{是否满足接触条件}
    E -->|否| F[不生成接触]
    E -->|是| G[生成接触信息]
    G --> H[求解接触约束]
    H --> I[更新物理状态]
```

这是一个概念性的处理流程，实际 MuJoCo 碰撞管线还包含宽阶段检测、窄阶段检测以及其他过滤规则。

## 4. contype 和 conaffinity

在 MuJoCo 中，可以通过 geom 的以下两个属性控制自动生成的碰撞关系：

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      contype="1"
      conaffinity="1"/>
```

| 属性 | 英文名称 | 含义 |
|---|---|---|
| contype | Contact Type | 当前几何体所属的碰撞类别 |
| conaffinity | Contact Affinity | 当前几何体接受的碰撞类别 |

两者的默认值均为 1。

```xml
contype="1"
conaffinity="1"
```

因此，在默认情况下，两个普通 geom 可以通过位掩码碰撞过滤。

这里的 contype 和 conaffinity 并不是普通的类别编号，而是整数形式的二进制位掩码。

## 5. 什么是二进制位掩码

### 5.1 十进制与二进制

计算机可以使用二进制位表示多个独立的类别。

| 十进制 | 二进制 | 启用的类别 |
|---:|---|---|
| 0 | 0000 | 无 |
| 1 | 0001 | 类别 A |
| 2 | 0010 | 类别 B |
| 4 | 0100 | 类别 C |
| 8 | 1000 | 类别 D |

每一个独立类别可以对应一个二进制位。

第 k 个二进制位对应的数值为：

$$
b_k=2^k
$$

其中 k 从 0 开始。

因此，可以使用以下数值定义不同的独立碰撞类别：

```text
1
2
4
8
16
32
64
128
...
```

MuJoCo 中的 contype 和 conaffinity 使用 32 位整数位掩码。

对于一般机器人仿真环境，通常只需要其中少量的二进制位。

### 5.2 同时表示多个类别

假设我们希望一个几何体同时属于类别 A 和类别 B。

可以将两个二进制位组合起来：

```text
类别 A：0001
类别 B：0010
组合值：0011
```

对应的十进制数值为：

$$
1+2=3
$$

因此：

```xml
contype="3"
```

表示同时启用类别 A 和类别 B。

类似地：

| 十进制 | 二进制 | 启用类别 |
|---:|---|---|
| 3 | 0011 | A、B |
| 5 | 0101 | A、C |
| 6 | 0110 | B、C |
| 7 | 0111 | A、B、C |
| 15 | 1111 | A、B、C、D |

因此，数值 3 并不代表一个独立的第三类别，而是两个二进制类别的组合。

## 6. 按位与运算（Bitwise AND）

MuJoCo 使用按位与运算判断两个位掩码是否具有共同的二进制位。

在 Python 中，按位与运算使用：

```python
&
```

例如：

```python
a = 1
b = 3

print(a & b)
```

输出：

```text
1
```

对应的二进制计算为：

```text
  0001
& 0011
------
  0001
```

由于两个数具有共同的二进制位，因此结果不为 0。

再例如：

```python
a = 1
b = 2

print(a & b)
```

输出：

```text
0
```

对应：

```text
  0001
& 0010
------
  0000
```

说明两个位掩码没有共同的二进制位。

### 6.1 常见计算示例

| 运算 | 二进制计算 | 结果 |
|---|---|---:|
| 1 & 1 | 0001 & 0001 | 1 |
| 1 & 2 | 0001 & 0010 | 0 |
| 1 & 3 | 0001 & 0011 | 1 |
| 2 & 3 | 0010 & 0011 | 2 |
| 2 & 4 | 0010 & 0100 | 0 |
| 4 & 6 | 0100 & 0110 | 4 |
| 4 & 3 | 0100 & 0011 | 0 |

只需要记住：

- 结果为 0：不存在共同的类别位。
- 结果非 0：至少存在一个共同的类别位。

## 7. MuJoCo 的碰撞位掩码判断规则

假设存在两个几何体 A 和 B。

定义：

$$
T_A=\mathrm{contype}_A
$$

$$
C_A=\mathrm{conaffinity}_A
$$

$$
T_B=\mathrm{contype}_B
$$

$$
C_B=\mathrm{conaffinity}_B
$$

MuJoCo 对自动生成的碰撞对使用以下位掩码兼容性判断：

```python
collision_allowed = (
    (contype_A & conaffinity_B) != 0
    or
    (contype_B & conaffinity_A) != 0
)
```

即：

$$
\boxed{
\mathcal{C}(A,B)
=
[(T_A\mathbin{\&}C_B)\neq0]
\lor
[(T_B\mathbin{\&}C_A)\neq0]
}
$$

这里的 OR 非常重要。

只要两个方向的按位与运算中有一个结果非零，两个 geom 就能够通过位掩码过滤。

并不要求双方同时接受对方的类别。

### 7.1 示例一：允许碰撞

几何体 A：

```xml
contype="1"
conaffinity="2"
```

几何体 B：

```xml
contype="2"
conaffinity="1"
```

计算：

```text
A.contype & B.conaffinity = 1 & 1 = 1
B.contype & A.conaffinity = 2 & 2 = 2
```

结果：允许通过位掩码过滤。

### 7.2 示例二：禁止碰撞

几何体 A：

```xml
contype="1"
conaffinity="1"
```

几何体 B：

```xml
contype="2"
conaffinity="2"
```

计算：

```text
A.contype & B.conaffinity = 1 & 2 = 0
B.contype & A.conaffinity = 2 & 1 = 0
```

结果：禁止自动碰撞。

### 7.3 示例三：单方向匹配

几何体 A：

```xml
contype="1"
conaffinity="0"
```

几何体 B：

```xml
contype="2"
conaffinity="1"
```

计算：

```text
A.contype & B.conaffinity = 1 & 1 = 1
B.contype & A.conaffinity = 2 & 0 = 0
```

由于第一个方向的结果非零，因此仍然允许通过位掩码过滤。

需要注意，通过位掩码过滤并不意味着一定会产生接触，还需要满足其他碰撞过滤规则和几何接触条件。

## 8. 完全关闭几何体的自动碰撞

如果希望某个 geom 不与其他普通 geom 发生自动碰撞，可以将两个属性同时设置为 0：

```xml
<geom type="sphere"
      size="0.1"
      contype="0"
      conaffinity="0"/>
```

此时，对于任意另一个几何体 B：

```python
(0 & conaffinity_B) == 0
```

以及：

```python
(contype_B & 0) == 0
```

因此，该 geom 无法通过自动碰撞的位掩码过滤。

这种设置常用于：

- 视觉几何体。
- 辅助显示几何体。
- 机器人结构的装饰模型。
- 不需要参与物理碰撞的参考模型。

需要注意以下三个问题。

第一，只有 contype 或 conaffinity 中的一个为 0，并不一定能够完全关闭碰撞。

第二，关闭碰撞并不会自动关闭该 geom 对刚体质量和惯性的贡献。

第三，显式定义的 contact pair 可以绕过普通位掩码过滤，因此仍需检查是否存在对应的显式接触对。

## 9. 完整实验：让球体穿过地面

本实验构建两个完全相同的球体。

两个球体具有相同的：

- 半径。
- 质量。
- 初始高度。
- 运动自由度。
- 重力环境。

唯一的区别是碰撞过滤属性。

### 9.1 创建工程目录

```text
mjcf_024/
├── scene.xml
├── main.py
└── inspect_collision.py
```

### 9.2 编写 scene.xml

```xml
<mujoco model="collision_filter_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              contype="1"
              conaffinity="1"
              rgba="0.8 0.8 0.8 0.6"/>

        <!-- 正常参与碰撞的球体 -->
        <body name="normal_ball"
              pos="-0.3 0 0.8">

            <freejoint/>

            <geom name="normal_geom"
                  type="sphere"
                  size="0.1"
                  mass="0.5"
                  contype="1"
                  conaffinity="1"
                  rgba="0.2 0.8 0.3 1"/>

        </body>

        <!-- 不参与自动碰撞的球体 -->
        <body name="ghost_ball"
              pos="0.3 0 0.8">

            <freejoint/>

            <geom name="ghost_geom"
                  type="sphere"
                  size="0.1"
                  mass="0.5"
                  contype="0"
                  conaffinity="0"
                  rgba="0.9 0.2 0.2 1"/>

        </body>

    </worldbody>

</mujoco>
```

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

运行：

```bash
python main.py
```

### 9.4 预期实验现象

绿色球体：

- 在重力作用下向下运动。
- 与地面产生接触。
- 受到地面的支持力。
- 最终基本稳定在地面上。

红色球体：

- 在重力作用下向下运动。
- 不与地面产生自动接触。
- 穿过地面。
- 继续向下运动。

这里红色球体仍然具有质量和惯性，也仍然受到重力作用。

它只是失去了与其他 geom 之间的自动碰撞能力。

因此：

**关闭碰撞不等于关闭物理仿真。**

## 10. 通过 Python 验证碰撞过滤

仅通过可视化观察物体运动，有时无法准确判断两个物体之间是否产生了接触。

因此，我们可以进一步读取 MuJoCo 的接触信息。

创建 inspect_collision.py：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 推进 0.5 秒
for _ in range(250):
    mujoco.mj_step(model, data)

# 更新当前状态对应的接触信息
mujoco.mj_forward(model, data)

print("Simulation time:", data.time)

print(
    "Normal ball position:",
    data.body("normal_ball").xpos
)

print(
    "Ghost ball position:",
    data.body("ghost_ball").xpos
)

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

    print(f"Contact {i}: {geom1} <-> {geom2}")
```

运行：

```bash
python inspect_collision.py
```

预期能够观察到：

- normal_ball 位于地面附近。
- ghost_ball 已经运动至地面以下。
- 接触列表中存在 floor 与 normal_geom 之间的接触。
- 接触列表中不存在 ghost_geom 参与的接触。

具体位置和接触数量取决于仿真求解过程。

这里使用的 data.contact、data.ncon 和命名访问接口将在后续 STATE 和 DYN 模块中详细学习。

## 11. 为机器人环境定义碰撞类别

接下来考虑一个更加实际的机器人桌面操作环境。

假设场景包含四类几何体：

| 类别 | 英文名称 | 十进制位掩码 | 二进制 |
|---|---|---:|---|
| 环境 | Environment | 1 | 0001 |
| 机械臂 | Robot Arm | 2 | 0010 |
| 夹爪 | Gripper | 4 | 0100 |
| 操作物体 | Object | 8 | 1000 |

我们希望实现以下碰撞关系：

- 环境与机械臂可以碰撞。
- 环境与夹爪可以碰撞。
- 环境与操作物体可以碰撞。
- 机械臂与操作物体可以碰撞。
- 夹爪与操作物体可以碰撞。
- 不同操作物体之间可以碰撞。
- 机械臂内部允许进行自碰撞检测。
- 机械臂与夹爪之间暂时禁止自动碰撞。
- 夹爪内部暂时禁止自动碰撞。

这里采用的是一个教学示例，并不是所有机器人都应该使用相同的碰撞规则。

## 12. 构建碰撞关系矩阵

可以使用一个对称矩阵描述期望的碰撞关系。

定义：

$$
M_{ij}=
\begin{cases}
1,& \text{允许类别 i 与类别 j 碰撞}\\
0,& \text{禁止类别 i 与类别 j 碰撞}
\end{cases}
$$

对应的碰撞关系矩阵为：

| 类别 | 环境 | 机械臂 | 夹爪 | 操作物体 |
|---|---:|---:|---:|---:|
| 环境 | 0 | 1 | 1 | 1 |
| 机械臂 | 1 | 1 | 0 | 1 |
| 夹爪 | 1 | 0 | 0 | 1 |
| 操作物体 | 1 | 1 | 1 | 1 |

将每一行允许碰撞的类别转换为位掩码。

### 12.1 环境

允许与机械臂、夹爪和操作物体碰撞。

$$
C_{env}=2+4+8=14
$$

```xml
contype="1"
conaffinity="14"
```

### 12.2 机械臂

允许与环境、机械臂和操作物体碰撞。

$$
C_{arm}=1+2+8=11
$$

```xml
contype="2"
conaffinity="11"
```

### 12.3 夹爪

允许与环境和操作物体碰撞。

$$
C_{gripper}=1+8=9
$$

```xml
contype="4"
conaffinity="9"
```

### 12.4 操作物体

允许与所有四个类别碰撞。

$$
C_{object}=1+2+4+8=15
$$

```xml
contype="8"
conaffinity="15"
```

最终得到：

| 类别 | contype | conaffinity |
|---|---:|---:|
| 环境 | 1 | 14 |
| 机械臂 | 2 | 11 |
| 夹爪 | 4 | 9 |
| 操作物体 | 8 | 15 |

这种设计方法比直接为每一个 geom 随意设置 contype 和 conaffinity 更加系统。

需要注意，由于 MuJoCo 使用双方向 OR 判断，如果希望禁止两个类别之间的碰撞，就必须保证两个方向均不存在匹配的二进制位。

## 13. 将碰撞关系矩阵转换为代码

对于更加复杂的机器人系统，可以使用 Python 自动生成碰撞位掩码。

```python
import numpy as np

names = [
    "environment",
    "robot_arm",
    "gripper",
    "object"
]

collision_matrix = np.array([
    [0, 1, 1, 1],
    [1, 1, 0, 1],
    [1, 0, 0, 1],
    [1, 1, 1, 1]
])

n = len(names)

assert collision_matrix.shape == (n, n)

assert np.all(
    collision_matrix == collision_matrix.T
)

# 每一个类别使用独立的二进制位
contact_types = [
    1 << i
    for i in range(n)
]

contact_affinities = []

for i in range(n):

    affinity = 0

    for j in range(n):

        if collision_matrix[i, j]:
            affinity |= contact_types[j]

    contact_affinities.append(affinity)

for i in range(n):

    print(
        names[i],
        f'contype="{contact_types[i]}"',
        f'conaffinity="{contact_affinities[i]}"'
    )
```

输出：

```text
environment contype="1" conaffinity="14"
robot_arm contype="2" conaffinity="11"
gripper contype="4" conaffinity="9"
object contype="8" conaffinity="15"
```

其中：

```python
1 << i
```

表示将二进制数 1 向左移动 i 位。

例如：

```python
1 << 0  # 1
1 << 1  # 2
1 << 2  # 4
1 << 3  # 8
```

而：

```python
affinity |= contact_types[j]
```

表示通过按位或运算，将一个新的类别位加入 conaffinity。

### 13.1 验证生成的碰撞规则

在上述代码后添加：

```python
for i in range(n):

    for j in range(n):

        allowed = bool(
            (contact_types[i]
             & contact_affinities[j])
            or
            (contact_types[j]
             & contact_affinities[i])
        )

        expected = bool(
            collision_matrix[i, j]
        )

        assert allowed == expected

print("All bitmask rules verified.")
```

该程序可以验证生成的位掩码是否符合期望的类别碰撞关系。

它验证的是位掩码逻辑，而不是 MuJoCo 中所有实际接触行为。

## 14. MuJoCo 中的其他碰撞过滤规则

contype 和 conaffinity 并不是决定碰撞行为的唯一因素。

MuJoCo 还具有其他自动碰撞过滤规则。

### 14.1 同一个刚体内部的几何体

例如：

```xml
<body name="object">

    <freejoint/>

    <geom name="part_1"
          type="box"
          size="0.1 0.1 0.1"/>

    <geom name="part_2"
          type="sphere"
          size="0.1"/>

</body>
```

两个 geom 属于同一个刚体。

它们可以在几何空间中重叠，并共同构成一个复合刚体。

在普通自动碰撞检测中，同一刚体内部的 geom 不会相互产生碰撞。

对于被视为同一焊接刚体的几何体，也存在相应的过滤规则。

### 14.2 父子刚体之间的碰撞

对于具有层级结构的机器人：

```xml
<body name="link_1">

    <joint type="hinge"/>

    <geom type="box"
          size="0.2 0.03 0.03"/>

    <body name="link_2"
          pos="0.4 0 0">

        <joint type="hinge"/>

        <geom type="box"
              size="0.2 0.03 0.03"/>

    </body>

</body>
```

MuJoCo 默认具有父子刚体碰撞过滤机制，通常会忽略直接父子刚体之间的自动碰撞。

世界刚体是该规则的重要例外。

因此，即使两个连杆的 contype 和 conaffinity 相互匹配，也不意味着它们一定会产生接触。

MuJoCo 支持通过 option flag 调整父子碰撞过滤：

```xml
<option>

    <flag filterparent="disable"/>

</option>
```

关闭 filterparent 后，直接父子刚体之间的自动碰撞不再因为这一父子关系而被过滤，但仍然需要满足其他碰撞条件。

对于机器人模型，不应在没有检查碰撞几何的情况下随意关闭该过滤机制。

否则，相邻连杆之间原本允许的几何重叠可能产生不必要的接触力。

## 15. 使用 exclude 排除特定刚体之间的碰撞

如果我们希望两个特定刚体之间不发生自动碰撞，可以使用：

```xml
<contact>

    <exclude body1="link_1"
             body2="link_3"/>

</contact>
```

contact 是 mujoco 的顶层子元素。

完整结构为：

```xml
<mujoco>

    <worldbody>

        <!-- 定义刚体和几何体 -->

    </worldbody>

    <contact>

        <exclude body1="link_1"
                 body2="link_3"/>

    </contact>

</mujoco>
```

exclude 的作用对象是 body，而不是单个 geom。

它适合处理一些特殊的刚体对碰撞关系。

例如：

- 机械臂特定连杆之间。
- 夹爪基座与特定手指之间。
- 机器人内部存在结构性重叠的零件之间。

contype 和 conaffinity 更适合定义类别级别的碰撞规则。

exclude 更适合定义特定刚体对的例外规则。

需要注意，exclude 不是对显式 contact pair 的全局否决规则。

## 16. 使用 pair 显式定义接触对

MuJoCo 还允许通过 contact pair 显式指定两个 geom 之间的接触检测关系。

例如：

```xml
<contact>

    <pair geom1="finger_pad"
          geom2="object_geom"
          condim="4"
          friction="0.8 0.8 0.01 0.0001 0.0001"/>

</contact>
```

与 exclude 不同，pair 的作用对象是 geom。

显式接触对可以绕过普通自动碰撞管线中的位掩码过滤、父子过滤等部分规则，并允许单独定义接触参数。

因此，即使两个 geom 的 contype 和 conaffinity 不匹配，也可能通过显式 pair 产生接触。

不过，定义 pair 并不意味着两个物体会始终产生接触力。

它们仍然需要满足相应的几何接触条件。

| 机制 | 作用对象 | 主要用途 |
|---|---|---|
| contype | geom | 定义碰撞类别 |
| conaffinity | geom | 定义接受的碰撞类别 |
| exclude | body 对 | 排除特定自动碰撞关系 |
| pair | geom 对 | 显式指定接触检测与接触参数 |

在实际机器人建模中，可以使用位掩码定义整体碰撞关系，再使用 exclude 和 pair 处理特殊情况。

## 17. 碰撞过滤与可视化的区别

碰撞属性和视觉属性是相互独立的。

### 17.1 可见且参与碰撞

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      rgba="0.2 0.8 0.3 1"
      contype="1"
      conaffinity="1"/>
```

这是普通物理几何体。

### 17.2 可见但不参与自动碰撞

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      rgba="0.2 0.8 0.3 1"
      contype="0"
      conaffinity="0"/>
```

可以作为视觉几何体。

### 17.3 不可见但参与碰撞

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      rgba="0.2 0.8 0.3 0"
      contype="1"
      conaffinity="1"/>
```

可以作为不可见的碰撞几何体。

### 17.4 不可见且不参与自动碰撞

```xml
<geom type="box"
      size="0.1 0.1 0.1"
      rgba="0.2 0.8 0.3 0"
      contype="0"
      conaffinity="0"/>
```

该 geom 不可见，也不参与普通自动碰撞。

但是，它仍然可能参与刚体质量和惯性的推断。

总结如下：

| 类型 | rgba 的 Alpha | contype | conaffinity |
|---|---:|---:|---:|
| 普通几何体 | 1 | 1 | 1 |
| 视觉几何体 | 1 | 0 | 0 |
| 不可见碰撞体 | 0 | 1 | 1 |
| 不可见非碰撞体 | 0 | 0 | 0 |

这里假设没有显式接触对或其他覆盖设置。

这为下一节学习视觉体与碰撞体分离建立了基础。

## 18. 读取模型中的碰撞过滤属性

MuJoCo 编译模型后，可以通过以下两个数组读取 geom 的碰撞过滤属性：

```python
model.geom_contype
```

```python
model.geom_conaffinity
```

它们的形状均为：

```text
(ngeom,)
```

例如：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")

for i in range(model.ngeom):

    name = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_GEOM,
        i
    )

    print(
        name,
        model.geom_contype[i],
        model.geom_conaffinity[i]
    )
```

预期输出：

```text
floor 1 1
normal_geom 1 1
ghost_geom 0 0
```

也可以编写一个通用函数，判断两个 geom 是否满足位掩码兼容性条件：

```python
def is_bitmask_compatible(model, geom_a, geom_b):

    type_a = int(model.geom_contype[geom_a])
    type_b = int(model.geom_contype[geom_b])

    affinity_a = int(
        model.geom_conaffinity[geom_a]
    )

    affinity_b = int(
        model.geom_conaffinity[geom_b]
    )

    return bool(
        (type_a & affinity_b)
        or
        (type_b & affinity_a)
    )
```

这个函数可以用于机器人模型的碰撞属性检查。

但它不能替代完整的 MuJoCo 碰撞检测，因为它没有考虑刚体层级、exclude、pair、几何位置和其他过滤条件。

## 19. 从图论角度理解碰撞过滤

对于一个机器人仿真环境，可以将所有几何体表示为节点集合：

$$
\mathcal{V}
=
\{g_1,g_2,\ldots,g_N\}
$$

将通过指定碰撞规则的几何体对表示为边集合：

$$
\mathcal{E}_{allowed}
=
\{
(g_i,g_j)
\mid
\mathcal{C}_{ij}=1
\}
$$

从而得到一个允许碰撞关系图：

$$
\mathcal{G}_{allowed}
=
(\mathcal{V},\mathcal{E}_{allowed})
$$

例如：

```mermaid
flowchart LR
    A[桌面] --- B[机械臂]
    A --- C[夹爪]
    A --- D[操作物体]
    B --- D
    C --- D
```

需要区分两个不同的图。

### 19.1 允许碰撞关系图

由模型的碰撞配置决定，描述哪些几何体对具有发生接触的资格。

### 19.2 实际接触关系图

由当前仿真状态和接触检测结果决定，描述当前时刻实际生成了哪些接触。

可以表示为：

$$
\mathcal{G}_{contact}(t)
=
(\mathcal{V},\mathcal{E}_{contact}(t))
$$

如果允许碰撞关系图已经包含所有过滤规则和显式接触对，那么：

$$
\mathcal{E}_{contact}(t)
\subseteq
\mathcal{E}_{allowed}
$$

例如，夹爪与杯子之间允许碰撞，但是只有夹爪接近杯子并满足接触条件时，实际接触关系图中才会出现对应的边。

这种区分对于基于图结构、物体关键点和接触关系的机器人世界模型也具有参考价值。

我们可以分别建模：

- 静态的物理交互资格。
- 动态的接触状态。
- 接触发生后的力与运动传递。

## 20. 动手实验

### 实验一：恢复红色球体的碰撞

将红色球体修改为：

```xml
contype="1"
conaffinity="1"
```

观察两个球体是否都能够稳定在地面上。

### 实验二：只关闭 contype

将红色球体修改为：

```xml
contype="0"
conaffinity="1"
```

保持地面：

```xml
contype="1"
conaffinity="1"
```

根据 OR 判断规则，红色球体仍然可以通过位掩码过滤。

观察实验结果是否符合预期。

### 实验三：使用不同的碰撞类别

将红色球体修改为：

```xml
contype="2"
conaffinity="2"
```

保持地面原来的碰撞属性。

判断红色球体是否会穿过地面。

### 实验四：使地面接受多个类别

在实验三的基础上，将地面修改为：

```xml
contype="1"
conaffinity="3"
```

此时：

$$
2\mathbin{\&}3=2
$$

红色球体重新通过位掩码过滤。

观察其运动行为。

### 实验五：构建不可见的地面

将地面的颜色修改为：

```xml
rgba="0.8 0.8 0.8 0"
```

保持地面的碰撞属性不变。

观察绿色球体是否仍然能够受到地面的支撑。

### 实验六：使用 exclude

在原始实验中添加：

```xml
<contact>

    <exclude body1="world"
             body2="normal_ball"/>

</contact>
```

观察绿色球体是否也会穿过地面。

### 实验七：使用显式接触对

恢复原始实验配置，并添加：

```xml
<contact>

    <pair geom1="floor"
          geom2="ghost_geom"/>

</contact>
```

保持红色球体的 contype 和 conaffinity 均为 0。

观察显式接触对是否使红色球体重新获得地面的接触作用。

### 实验八：设计自己的碰撞关系矩阵

假设机器人环境包含以下类别：

```text
桌面
左机械臂
右机械臂
左夹爪
右夹爪
操作物体
视觉辅助几何体
```

根据任务需求定义一个 7 × 7 的对称碰撞关系矩阵。

然后编写 Python 程序自动生成每个类别的 contype 和 conaffinity。

对于不参与碰撞的视觉辅助几何体，可以直接使用两个属性均为 0 的设置。

## 21. 常见问题

### contype="0" 是否一定会关闭碰撞？

不一定。

如果 conaffinity 不为 0，仍然可能通过另一个方向的位掩码判断。

通常应同时设置：

```xml
contype="0"
conaffinity="0"
```

以关闭普通自动碰撞。

### contype 和 conaffinity 必须是相同的数值吗？

不需要。

一个属性定义自身所属类别，另一个属性定义接受的类别。

### contype="3" 表示第三类物体吗？

不是。

3 的二进制表示为 0011，意味着同时启用了两个类别位。

如果希望定义相互独立的类别，应使用 1、2、4、8 等二的整数次幂。

### 两个 geom 通过位掩码过滤之后一定会碰撞吗？

不会。

还需要满足其他过滤规则和几何接触条件。

### 关闭碰撞是否会使物体失去质量？

不会。

碰撞过滤与质量、惯性推断是不同的机制。

### group 属性可以控制碰撞吗？

geom 的 group 属性并不是普通碰撞过滤位掩码。

它主要用于可视化分组，并可与惯性推断等配置配合使用。

控制自动碰撞类别应使用 contype 和 conaffinity。

### exclude 是否会排除整个子树之间的碰撞？

不会自动递归排除整个子树。

exclude 针对指定的刚体对。如果需要排除多个后代刚体之间的碰撞，应进一步配置相应规则。

### 为什么机械臂连杆之间没有发生碰撞？

可能的原因包括：

- contype 和 conaffinity 不匹配。
- 两个 geom 属于同一个刚体或焊接刚体。
- 默认父子刚体过滤机制。
- 存在 exclude 配置。
- 两个几何体没有满足接触条件。

### 碰撞过滤能否提高仿真速度？

合理的碰撞过滤可以减少不必要的碰撞检测和接触约束计算。

但是，实际性能提升取决于场景复杂度、几何类型、候选碰撞对数量和求解器等因素。

不能仅为了提高仿真速度，就关闭任务所需要的物理碰撞。

## 22. 本节总结

本节新增的核心知识为：

```xml
<geom contype="1"
      conaffinity="1"/>
```

最重要的碰撞位掩码判断规则为：

```python
allowed = bool(
    (contype_A & conaffinity_B)
    or
    (contype_B & conaffinity_A)
)
```

完全关闭普通自动碰撞的常用设置为：

```xml
contype="0"
conaffinity="0"
```

目前，我们已经能够从以下几个层面定义几何体：

| 属性 | 描述内容 |
|---|---|
| type | 几何形状 |
| pos | 几何位置 |
| size | 几何尺寸 |
| euler / quat | 几何朝向 |
| rgba | 视觉颜色与透明度 |
| mass | 质量 |
| density | 密度 |
| friction | 接触摩擦 |
| condim | 接触维度 |
| contype | 碰撞类别 |
| conaffinity | 碰撞类别兼容性 |

从抽象角度，可以将一个 geom 表示为：

$$
g_i=
(
\mathcal{S}_i,
\mathbf{T}_i,
\mathcal{A}_i,
\mathcal{P}_i,
\mathcal{C}_i
)
$$

其中：

- S：几何形状与尺寸。
- T：空间位姿。
- A：视觉属性。
- P：物理属性。
- C：碰撞过滤属性。

这是一种用于理解几何体建模的概念性表示，并不是 MuJoCo 内部数据结构的严格定义。

## 23. 掌握标准

- [ ] 理解碰撞检测与碰撞过滤的区别。
- [ ] 掌握 contype 和 conaffinity。
- [ ] 理解二进制位掩码。
- [ ] 掌握按位与和按位或运算。
- [ ] 能够手动计算两个 geom 的碰撞兼容性。
- [ ] 理解 MuJoCo 使用 OR 而不是 AND 组合两个方向的判断。
- [ ] 能够创建不参与自动碰撞的几何体。
- [ ] 能够构建碰撞关系矩阵。
- [ ] 能够将碰撞关系矩阵转换为位掩码。
- [ ] 理解父子刚体碰撞过滤机制。
- [ ] 理解 exclude 和 pair 的区别。
- [ ] 理解视觉属性、惯性属性与碰撞属性之间的独立性。

## 24. 参考资料

- [MuJoCo XML Reference — geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo XML Reference — contact exclude](https://mujoco.readthedocs.io/en/stable/XMLreference.html#contact-exclude)
- [MuJoCo XML Reference — contact pair](https://mujoco.readthedocs.io/en/stable/XMLreference.html#contact-pair)
- [MuJoCo XML Reference — option flag](https://mujoco.readthedocs.io/en/stable/XMLreference.html#option-flag)
- [MuJoCo Computation — Collision Detection](https://mujoco.readthedocs.io/en/stable/computation/index.html#collision-detection)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 25. 后续知识

通过本节学习，我们已经能够独立控制几何体的碰撞行为。

在实际机器人仿真中，一个物体通常需要同时具备两种几何表示：

- 用于渲染真实外观的高精度视觉模型。
- 用于高效、稳定地计算物理接触的碰撞模型。

例如，一个马克杯可以使用高精度三维网格展示真实外观，同时使用多个简单几何体或者凸几何模型近似杯身和把手的碰撞结构。

这两种几何表示不需要完全相同，但是应该具有一致的空间坐标关系。

下一节：MJCF-025：分离视觉体与碰撞体（Visual and Collision Geometry）。