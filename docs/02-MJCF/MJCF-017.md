# MJCF-017：构建刚体层级结构（Body Hierarchy）

<!--
知识资产登记
- 知识编号：MJCF-017
- 知识名称：构建刚体层级结构
- 英文名称：Building a Body Hierarchy
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-003、MJCF-005、MJCF-008、MJCF-009、MJCF-010、MJCF-012、MJCF-015、MJCF-016
- 核心知识：body 标签的嵌套
- 新增核心 API：无
- 复用属性：body.name、body.pos、body.euler、joint.type、joint.axis
- 核心概念：父刚体、子刚体、刚体树、运动链、局部坐标系、运动传递
- 示例文件：scene.xml、main.py
- 预计学习时间：20～25 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经掌握了如何创建刚体、定义几何体，以及为刚体添加不同类型的关节。

但是，目前我们构建的大部分运动刚体都是相互独立的。

对于一台机械臂而言，其各个连杆并不是独立存在的，而是按照一定的顺序连接在一起。

当机械臂的基座发生旋转时，整个机械臂都会随之旋转；当肩关节发生旋转时，肘关节以及末端执行器也会随之运动。

这种运动传递关系来自刚体之间的父子层级结构。

在 MuJoCo 中，我们不需要使用新的 XML 标签，只需要通过嵌套已有的 `body` 标签，就能够构建这种复杂的机械结构。

这也是从独立物体建模走向机器人建模的关键一步。

## 1. 学习目标

- 理解刚体层级结构的基本概念。
- 理解父刚体与子刚体之间的关系。
- 掌握 body 标签的嵌套方法。
- 理解子刚体的位置和朝向如何定义。
- 理解父刚体的运动如何传递给子刚体。
- 理解固定连接与关节连接的区别。
- 理解串联结构与分支结构。
- 能够构建简单的机器人运动链。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-003 | 定义世界环境 | 理解刚体树的根节点 |
| MJCF-005 | 定义几何物体的位置 | 理解空间位置 |
| MJCF-008 | 定义几何物体的朝向 | 理解坐标系旋转 |
| MJCF-009 | 创建刚体 | 定义层级结构中的节点 |
| MJCF-010 | 理解刚体与几何体的关系 | 组织各个连杆的几何结构 |
| MJCF-012 | 创建旋转关节 | 定义刚体之间的相对运动 |
| MJCF-015 | 定义关节运动轴 | 定义关节运动方向 |
| MJCF-016 | 定义关节运动范围 | 限制相对运动 |
| CORE-004 | 启动 Viewer | 观察运动传递过程 |

## 3. 什么是刚体层级结构

刚体层级结构（Body Hierarchy）用于描述不同刚体之间的父子连接关系。

例如，一台简单的机械臂可以表示为：

```text
worldbody
└── base
    └── link_1
        └── link_2
            └── link_3
                └── end_effector
```

其中：

- `worldbody` 是世界刚体。
- `base` 是机械臂基座。
- `link_1` 是第一段连杆。
- `link_2` 是第二段连杆。
- `link_3` 是第三段连杆。
- `end_effector` 是末端执行器。

这些刚体之间形成了一棵树。

```mermaid
graph TD
    W[World Body] --> B[Base]
    B --> L1[Link 1]
    L1 --> L2[Link 2]
    L2 --> L3[Link 3]
    L3 --> E[End Effector]
```

对于这棵树中的任意两个直接连接的节点，可以定义：

- Parent Body：父刚体。
- Child Body：子刚体。

例如，`link_1` 是 `link_2` 的父刚体，而 `link_2` 是 `link_1` 的子刚体。

一个刚体可以拥有多个子刚体，但是在 MuJoCo 的基本刚体树结构中，每个非世界刚体只有一个直接父刚体。

## 4. 核心代码：嵌套 body 标签

### 4.1 相互独立的刚体

首先考虑以下代码：

```xml
<worldbody>

    <body name="body_a"
          pos="0 0 1">

        <geom type="sphere"
              size="0.1"/>

    </body>

    <body name="body_b"
          pos="0.5 0 1">

        <geom type="sphere"
              size="0.1"/>

    </body>

</worldbody>
```

其层级结构为：

```text
worldbody
├── body_a
└── body_b
```

两个刚体都是世界刚体的直接子刚体。

它们之间不存在父子层级关系。

因此，修改 `body_a` 的位置，不会直接改变 `body_b` 的位置。

### 4.2 具有父子关系的刚体

现在将 `body_b` 放入 `body_a` 内部：

```xml
<worldbody>

    <body name="body_a"
          pos="0 0 1">

        <geom type="sphere"
              size="0.1"/>

        <body name="body_b"
              pos="0.5 0 0">

            <geom type="sphere"
                  size="0.1"/>

        </body>

    </body>

</worldbody>
```

其层级结构变为：

```text
worldbody
└── body_a
    └── body_b
```

此时，`body_b` 成为了 `body_a` 的子刚体。

虽然两个场景中的球体初始世界位置相同，但是它们的层级关系已经发生了变化。

当 `body_a` 的位姿发生变化时，`body_b` 的世界位姿也会随之变化。

### 4.3 核心知识

本节并没有引入新的 XML 标签。

我们只是将已经掌握的 `body` 标签进行递归嵌套：

```xml
<body>

    <body>

        <body>

        </body>

    </body>

</body>
```

通过这种简单的组合方式，就能够构建具有任意树形层级的刚体模型。

## 5. 子刚体的位置使用哪个坐标系

这是理解刚体层级结构最重要的知识点。

在 MJCF 中：

**body.pos 定义的是刚体参考坐标系原点相对于其直接父刚体坐标系的位置。**

它并不总是世界坐标系中的绝对位置。

### 5.1 一级刚体

```xml
<worldbody>

    <body name="body_a"
          pos="1 0 0.5">

        <geom type="sphere"
              size="0.1"/>

    </body>

</worldbody>
```

由于 `body_a` 的父刚体是世界刚体，因此其参考位置为：

```text
body_a 世界位置 = (1, 0, 0.5)
```

### 5.2 二级刚体

```xml
<worldbody>

    <body name="body_a"
          pos="1 0 0.5">

        <body name="body_b"
              pos="0.3 0 0.2">

            <geom type="sphere"
                  size="0.1"/>

        </body>

    </body>

</worldbody>
```

假设两个刚体均没有旋转，也没有额外的关节运动。

那么 `body_b` 的世界位置为：

$$
\mathbf{p}_B^W
=
\mathbf{p}_A^W+\mathbf{p}_B^A
$$

代入数值：

$$
\mathbf{p}_B^W=
\begin{bmatrix}
1\\
0\\
0.5
\end{bmatrix}
+
\begin{bmatrix}
0.3\\
0\\
0.2
\end{bmatrix}
$$

得到：

$$
\mathbf{p}_B^W=
\begin{bmatrix}
1.3\\
0\\
0.7
\end{bmatrix}
$$

因此：

| 刚体 | XML 中的 pos | 世界位置 |
|---|---|---|
| body_a | `1 0 0.5` | `(1, 0, 0.5)` |
| body_b | `0.3 0 0.2` | `(1.3, 0, 0.7)` |

子刚体的 `pos` 是相对于父刚体的局部位置，而不是世界位置。

### 5.3 多级刚体

考虑以下结构：

```xml
<body name="body_a" pos="1 0 0">

    <body name="body_b" pos="0.5 0 0">

        <body name="body_c" pos="0.2 0 0">

            <geom type="sphere"
                  size="0.1"/>

        </body>

    </body>

</body>
```

在不存在旋转和额外关节运动的情况下：

| 刚体 | 相对于父刚体的位置 | 世界位置 |
|---|---|---|
| body_a | `(1, 0, 0)` | `(1, 0, 0)` |
| body_b | `(0.5, 0, 0)` | `(1.5, 0, 0)` |
| body_c | `(0.2, 0, 0)` | `(1.7, 0, 0)` |

这种逐级计算的方式，是机器人正运动学的基础。

## 6. 父刚体旋转如何影响子刚体

上一节的位置计算建立在父刚体没有旋转的假设上。

但是，机器人中的刚体通常会发生旋转。

考虑以下代码：

```xml
<body name="parent"
      pos="0 0 1">

    <body name="child"
          pos="0.5 0 0">

        <geom type="sphere"
              size="0.1"/>

    </body>

</body>
```

初始情况下，子刚体位于父刚体局部 X 轴正方向 0.5 m 处。

其世界位置为：

```text
(0.5, 0, 1)
```

现在，将父刚体绕 Z 轴旋转 90°：

```xml
<body name="parent"
      pos="0 0 1"
      euler="0 0 90">

    <body name="child"
          pos="0.5 0 0">

        <geom type="sphere"
              size="0.1"/>

    </body>

</body>
```

假设模型使用角度制。

此时，父刚体的局部 X 轴指向世界 Y 轴正方向。

因此，子刚体的世界位置变为：

```text
(0, 0.5, 1)
```

需要注意，子刚体在 XML 中定义的局部位置始终没有改变：

```xml
pos="0.5 0 0"
```

改变的是父刚体坐标系的朝向。

### 6.1 数学表达

假设父刚体在世界坐标系中的位置和朝向分别为：

$$
\mathbf{p}_P^W,\quad
\mathbf{R}_P^W
$$

子刚体相对于父刚体的位置为：

$$
\mathbf{p}_C^P
$$

那么，在固定连接或关节处于参考配置时，子刚体的世界位置为：

$$
\boxed{
\mathbf{p}_C^W
=
\mathbf{p}_P^W
+
\mathbf{R}_P^W\mathbf{p}_C^P
}
$$

子刚体的世界朝向为：

$$
\boxed{
\mathbf{R}_C^W
=
\mathbf{R}_P^W\mathbf{R}_C^P
}
$$

因此，子刚体的世界位姿同时受到以下因素影响：

- 父刚体的世界位置。
- 父刚体的世界朝向。
- 子刚体相对于父刚体的位姿。
- 子刚体自身的关节状态（如果存在）。

完整的坐标变换理论将在后续 MATH 模块中系统学习。

## 7. 固定连接与关节连接

父子刚体之间可以具有不同的相对运动关系。

### 7.1 固定连接

```xml
<body name="parent">

    <geom type="box"
          size="0.1 0.1 0.1"/>

    <body name="child"
          pos="0.3 0 0">

        <geom type="sphere"
              size="0.1"/>

    </body>

</body>
```

由于子刚体中没有定义关节，因此子刚体相对于父刚体保持固定。

这种连接可以理解为刚性连接。

需要注意：

子刚体相对于父刚体固定，并不意味着子刚体相对于世界固定。

如果父刚体发生运动，子刚体仍然会随之运动。

### 7.2 旋转连接

```xml
<body name="parent">

    <geom type="box"
          size="0.1 0.1 0.1"/>

    <body name="child"
          pos="0.3 0 0">

        <joint name="child_joint"
               type="hinge"
               axis="0 1 0"/>

        <geom type="box"
              size="0.15 0.03 0.03"
              pos="0.15 0 0"/>

    </body>

</body>
```

此时，子刚体不仅会继承父刚体的运动，还可以相对于父刚体绕指定关节轴旋转。

### 7.3 滑动连接

```xml
<body name="parent">

    <geom type="box"
          size="0.1 0.1 0.1"/>

    <body name="child"
          pos="0.3 0 0">

        <joint name="child_joint"
               type="slide"
               axis="1 0 0"/>

        <geom type="box"
              size="0.05 0.05 0.05"/>

    </body>

</body>
```

此时，子刚体可以在继承父刚体运动的基础上，沿指定方向进行相对平移。

### 7.4 连接方式总结

| 子刚体中的关节 | 相对于父刚体的运动 |
|---|---|
| 无关节 | 固定连接 |
| hinge | 单轴旋转 |
| slide | 单轴平移 |
| ball | 三维旋转 |
| 多个兼容关节 | 组合运动 |

自由关节比较特殊，只能定义在世界刚体的直接子刚体中，并且不能与其他关节共同定义在同一个刚体中。

因此，不能在任意层级的子刚体中添加 `freejoint`。

## 8. 理解关节究竟连接了谁

考虑以下代码：

```xml
<body name="link_1">

    <joint name="joint_1"
           type="hinge"/>

    <body name="link_2">

        <joint name="joint_2"
               type="hinge"/>

    </body>

</body>
```

其结构为：

```text
worldbody
    │
 joint_1
    │
  link_1
    │
 joint_2
    │
  link_2
```

其中：

- `joint_1` 定义 `link_1` 相对于世界刚体的运动。
- `joint_2` 定义 `link_2` 相对于 `link_1` 的运动。

虽然 `joint_2` 写在 `link_2` 标签内部，但它描述的是 `link_2` 与其父刚体之间的相对运动。

因此，在 MuJoCo 中：

**body 定义刚体节点，joint 定义该刚体相对于父刚体的运动自由度。**

这也是理解机器人 MJCF 文件的核心规则。

## 9. 创建第一个刚体层级结构场景

本节构建一个由三段连杆组成的刚性组合结构。

暂时不为各个子刚体添加关节，仅观察父子坐标系之间的关系。

### 9.1 创建工程目录

```text
mjcf_017/
├── scene.xml
└── main.py
```

### 9.2 编写 scene.xml

```xml
<mujoco model="body_hierarchy_demo">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 固定地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 第一段连杆 -->
        <body name="link_1"
              pos="0 0 1">

            <geom name="link_1_geom"
                  type="box"
                  size="0.15 0.03 0.03"
                  pos="0.15 0 0"
                  rgba="0.9 0.2 0.2 1"/>

            <!-- 第二段连杆 -->
            <body name="link_2"
                  pos="0.3 0 0">

                <geom name="link_2_geom"
                      type="box"
                      size="0.125 0.03 0.03"
                      pos="0.125 0 0"
                      rgba="0.2 0.8 0.3 1"/>

                <!-- 第三段连杆 -->
                <body name="link_3"
                      pos="0.25 0 0">

                    <geom name="link_3_geom"
                          type="box"
                          size="0.1 0.03 0.03"
                          pos="0.1 0 0"
                          rgba="0.2 0.5 0.9 1"/>

                    <!-- 末端标记 -->
                    <geom name="end_marker"
                          type="sphere"
                          size="0.04"
                          pos="0.2 0 0"
                          rgba="1 0.7 0.1 1"/>

                </body>

            </body>

        </body>

    </worldbody>

</mujoco>
```

三段连杆的长度分别为：

| 连杆 | size 中的 X 半尺寸 | 实际长度 |
|---|---:|---:|
| link_1 | 0.15 m | 0.30 m |
| link_2 | 0.125 m | 0.25 m |
| link_3 | 0.10 m | 0.20 m |

连杆总长度为：

$$
L=0.3+0.25+0.2=0.75\ \mathrm{m}
$$

这里将每个连杆的局部坐标系原点设置在连杆的起始端。

因此，下一段连杆的局部位置可以直接使用上一段连杆的长度。

### 9.3 编写 main.py

继续复用已经掌握的 Python 程序。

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

### 9.4 运行程序

```bash
python main.py
```

预期现象：

- 红色、绿色和蓝色连杆依次连接。
- 黄色球体位于第三段连杆的末端。
- 整个结构悬浮在地面上方。
- 由于所有刚体均未添加关节，因此整个结构保持静止。

### 9.5 模型的初始世界坐标

| 节点 | 世界位置 |
|---|---|
| link_1 原点 | `(0, 0, 1)` |
| link_2 原点 | `(0.3, 0, 1)` |
| link_3 原点 | `(0.55, 0, 1)` |
| end_marker 中心 | `(0.75, 0, 1)` |

## 10. 实验：观察父子刚体之间的位姿传递

### 10.1 修改根刚体的位置

将 `link_1` 的位置修改为：

```xml
<body name="link_1"
      pos="0.5 0 1.2">
```

重新运行程序。

预期结果：

整个三连杆结构同时沿 X 轴移动 0.5 m，并沿 Z 轴移动 0.2 m。

不需要单独修改 `link_2` 和 `link_3` 的位置。

### 10.2 修改根刚体的朝向

将 `link_1` 修改为：

```xml
<body name="link_1"
      pos="0 0 1"
      euler="0 0 90">
```

预期结果：

整个结构绕 `link_1` 的坐标系原点旋转 90°。

黄色末端标记的位置由：

```text
(0.75, 0, 1)
```

变为：

```text
(0, 0.75, 1)
```

### 10.3 修改中间刚体的朝向

恢复 `link_1` 的原始配置，然后修改 `link_2`：

```xml
<body name="link_2"
      pos="0.3 0 0"
      euler="0 0 90">
```

预期结果：

- 红色连杆保持原来的朝向。
- 绿色连杆绕自身原点旋转 90°。
- 蓝色连杆随绿色连杆一起旋转。
- 黄色末端标记的位置发生变化。

此时，末端标记的世界位置为：

$$
\mathbf{p}_{end}=
\begin{bmatrix}
0.3\\
0.25+0.2\\
1
\end{bmatrix}
=
\begin{bmatrix}
0.3\\
0.45\\
1
\end{bmatrix}
$$

### 10.4 修改最后一个刚体的朝向

恢复前两个刚体的原始配置，然后修改 `link_3`：

```xml
<body name="link_3"
      pos="0.25 0 0"
      euler="0 0 90">
```

此时，只有蓝色连杆及其末端标记的位姿直接发生变化。

末端标记的世界位置为：

```text
(0.55, 0.2, 1)
```

### 10.5 实验总结

| 修改对象 | 直接受到位姿传递影响的结构 |
|---|---|
| link_1 | link_1、link_2、link_3、末端标记 |
| link_2 | link_2、link_3、末端标记 |
| link_3 | link_3、末端标记 |

在运动学层面，父刚体的位姿变化会沿刚体树向下传递。

但是，子刚体的相对位姿变化不会直接改变父刚体的运动学配置。

在动力学层面，子刚体产生的惯性力、接触力和关节反作用力仍然可能影响父刚体的运动。

这两个概念需要区分。

## 11. 为刚体层级结构添加关节

目前的三连杆结构仍然是静态的。

现在，我们可以复用 MJCF-012 中学习的旋转关节，为各个连杆添加运动自由度。

### 11.1 为第一段连杆添加关节

```xml
<body name="link_1"
      pos="0 0 1">

    <joint name="joint_1"
           type="hinge"
           axis="0 1 0"/>

    <!-- 原有几何体和子刚体 -->

</body>
```

此时，第一段连杆可以相对于世界刚体旋转。

第二段和第三段连杆虽然没有独立关节，但是仍然会随第一段连杆一起运动。

整个结构具有一个自由度。

### 11.2 为第二段连杆添加关节

```xml
<body name="link_2"
      pos="0.3 0 0">

    <joint name="joint_2"
           type="hinge"
           axis="0 1 0"/>

    <!-- 原有几何体和子刚体 -->

</body>
```

此时，第二段连杆可以相对于第一段连杆独立旋转。

整个结构具有两个自由度。

### 11.3 为第三段连杆添加关节

```xml
<body name="link_3"
      pos="0.25 0 0">

    <joint name="joint_3"
           type="hinge"
           axis="0 1 0"/>

    <!-- 原有几何体 -->

</body>
```

此时，整个结构具有三个旋转自由度。

```text
worldbody
    │
 joint_1
    │
  link_1
    │
 joint_2
    │
  link_2
    │
 joint_3
    │
  link_3
```

通过组合已经学习过的 `body` 和 `joint`，我们就能够建立一个简单的串联运动链。

## 12. 完整的三连杆运动链模型

将上一节的静态模型修改为以下动态模型：

```xml
<mujoco model="three_link_chain">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 第一段连杆 -->
        <body name="link_1"
              pos="0 0 1">

            <joint name="joint_1"
                   type="hinge"
                   axis="0 1 0"
                   limited="true"
                   range="-90 90"/>

            <geom name="link_1_geom"
                  type="box"
                  size="0.15 0.03 0.03"
                  pos="0.15 0 0"
                  rgba="0.9 0.2 0.2 1"/>

            <!-- 第二段连杆 -->
            <body name="link_2"
                  pos="0.3 0 0">

                <joint name="joint_2"
                       type="hinge"
                       axis="0 1 0"
                       limited="true"
                       range="-90 90"/>

                <geom name="link_2_geom"
                      type="box"
                      size="0.125 0.03 0.03"
                      pos="0.125 0 0"
                      rgba="0.2 0.8 0.3 1"/>

                <!-- 第三段连杆 -->
                <body name="link_3"
                      pos="0.25 0 0">

                    <joint name="joint_3"
                           type="hinge"
                           axis="0 1 0"
                           limited="true"
                           range="-90 90"/>

                    <geom name="link_3_geom"
                          type="box"
                          size="0.1 0.03 0.03"
                          pos="0.1 0 0"
                          rgba="0.2 0.5 0.9 1"/>

                    <geom name="end_marker"
                          type="sphere"
                          size="0.04"
                          pos="0.2 0 0"
                          rgba="1 0.7 0.1 1"/>

                </body>

            </body>

        </body>

    </worldbody>

</mujoco>
```

继续使用之前的 `main.py` 加载模型。

预期现象：

- 三段连杆在重力作用下发生运动。
- 每个关节都可以产生相对于父刚体的旋转。
- 上游关节运动会改变下游连杆的位置。
- 各个关节受到相应的角度限位约束。

目前这个模型还没有执行器，也没有设置关节阻尼。

因此，它本质上是一个被动的多连杆动力学系统，而不是一个能够主动执行任务的机械臂。

## 13. 从串联结构到分支结构

并不是所有机器人都具有单一的串联运动链。

例如，双臂机器人、四足机器人和灵巧手都具有分支结构。

### 13.1 串联结构

```text
base
└── link_1
    └── link_2
        └── link_3
```

对应：

```xml
<body name="base">

    <body name="link_1">

        <body name="link_2">

            <body name="link_3"/>

        </body>

    </body>

</body>
```

串联机械臂通常采用这种结构。

### 13.2 分支结构

```text
base
├── left_arm
│   └── left_forearm
└── right_arm
    └── right_forearm
```

对应的层级定义为：

```xml
<body name="base">

    <body name="left_arm">

        <body name="left_forearm"/>

    </body>

    <body name="right_arm">

        <body name="right_forearm"/>

    </body>

</body>
```

这里的代码仅用于说明层级关系，尚未添加完整的几何体和关节。

左右两条机械臂共享同一个父刚体。

当基座发生运动时，两条机械臂都会随之运动。

当左臂的关节配置发生变化时，不会直接改变右臂的运动学配置。

### 13.3 灵巧手的分支结构

一只具有五根手指的灵巧手，可以抽象为：

```text
palm
├── thumb
│   └── thumb_distal
├── index
│   └── index_middle
│       └── index_distal
├── middle
│   └── middle_middle
│       └── middle_distal
├── ring
│   └── ring_middle
│       └── ring_distal
└── little
    └── little_middle
        └── little_distal
```

虽然整个模型看起来比较复杂，但其本质仍然只是：

- 创建刚体。
- 嵌套刚体。
- 为刚体添加几何体。
- 为刚体添加关节。

这正体现了原子知识组合的价值。

## 14. 刚体层级结构与正运动学

机器人正运动学（Forward Kinematics）的目标是：

已知机器人各个关节的配置，计算各个连杆以及末端执行器的空间位姿。

考虑一个串联机械臂：

```text
Base → Link 1 → Link 2 → Link 3 → End Effector
```

定义坐标变换矩阵：

$$
\mathbf{T}_{AB}
$$

表示将 B 坐标系中的坐标转换到 A 坐标系。

那么末端执行器相对于世界坐标系的位姿可以表示为：

$$
\boxed{
\mathbf{T}_{WE}
=
\mathbf{T}_{WB}
\mathbf{T}_{B1}(q_1)
\mathbf{T}_{12}(q_2)
\mathbf{T}_{23}(q_3)
\mathbf{T}_{3E}
}
$$

其中：

- $\mathbf{T}_{WB}$：机器人基座相对于世界的位姿。
- $\mathbf{T}_{B1}$：第一段连杆相对于基座的位姿。
- $\mathbf{T}_{12}$：第二段连杆相对于第一段连杆的位姿。
- $\mathbf{T}_{23}$：第三段连杆相对于第二段连杆的位姿。
- $\mathbf{T}_{3E}$：末端执行器相对于第三段连杆的固定变换。
- $q_1,q_2,q_3$：三个关节的当前配置。

每一级相对变换包含模型定义的参考位姿，以及相应关节产生的运动变换。

因此，机器人正运动学本质上是沿着刚体层级结构进行坐标变换的逐级组合。

本节不要求掌握齐次变换矩阵的完整推导，只需要建立这一基本认识。

## 15. 如何验证 MuJoCo 中的刚体层级关系

MuJoCo 会在模型编译阶段，将 XML 中的树形结构转换为内部数据结构。

其中：

```python
model.nbody
```

表示模型中的刚体数量，包括世界刚体。

```python
model.body_parentid
```

表示每个刚体对应的父刚体 ID。

使用第 9 节的静态场景，编写以下验证程序：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

print("Number of bodies:")
print(model.nbody)

print("Parent body IDs:")
print(model.body_parentid)

print("World body positions:")
print(data.xpos)
```

预期输出近似为：

```text
Number of bodies:
4

Parent body IDs:
[0 0 1 2]

World body positions:
[[0.   0.   0.  ]
 [0.   0.   1.  ]
 [0.3  0.   1.  ]
 [0.55 0.   1.  ]]
```

对应关系如下：

| Body ID | 刚体名称 | Parent ID | 父刚体 |
|---:|---|---:|---|
| 0 | world | 0 | 世界刚体根节点约定 |
| 1 | link_1 | 0 | world |
| 2 | link_2 | 1 | link_1 |
| 3 | link_3 | 2 | link_2 |

其中，世界刚体的 Parent ID 为 0 是内部根节点的表示约定，并不意味着存在一个真实的循环连接。

黄色末端标记没有独立的 Body ID，因为它只是属于 `link_3` 的一个 geom。

这里提前使用了少量模型和状态读取 API，仅用于验证刚体层级结构。

相关知识将在后续 STATE 模块中单独学习。

## 16. 实际建模中的常见错误

### 16.1 将世界坐标直接写入子刚体

假设第一段连杆长度为 0.3 m，第二段连杆长度为 0.25 m。

正确写法：

```xml
<body name="link_1">

    <body name="link_2"
          pos="0.3 0 0">

        <body name="link_3"
              pos="0.25 0 0"/>

    </body>

</body>
```

错误写法：

```xml
<body name="link_1">

    <body name="link_2"
          pos="0.3 0 0">

        <body name="link_3"
              pos="0.55 0 0"/>

    </body>

</body>
```

第二种写法将第三段连杆的世界位置误当成了局部位置。

在没有旋转的情况下，第三段连杆的实际世界位置将变为：

$$
0.3+0.55=0.85\ \mathrm{m}
$$

而不是预期的 0.55 m。

### 16.2 将关节定义在错误的刚体中

假设希望第二段连杆相对于第一段连杆旋转。

正确写法：

```xml
<body name="link_1">

    <body name="link_2">

        <joint name="joint_2"
               type="hinge"/>

    </body>

</body>
```

如果将 `joint_2` 放入 `link_1` 中，那么该关节将成为 `link_1` 相对于其父刚体的运动自由度，而不是 `link_2` 相对于 `link_1` 的运动自由度。

### 16.3 混淆 geom.pos 和 body.pos

```xml
<body name="link_1">

    <geom type="box"
          size="0.15 0.03 0.03"
          pos="0.15 0 0"/>

    <body name="link_2"
          pos="0.3 0 0"/>

</body>
```

其中：

- `geom.pos` 定义第一段连杆几何体的局部位置。
- `body.pos` 定义第二段连杆坐标系的局部位置。

如果仅修改第一段连杆的 `geom.pos`，第二段连杆的坐标系不会直接随之移动。

因此，改变几何体尺寸或位置后，需要检查子刚体的连接位置是否仍然正确。

### 16.4 认为子刚体一定需要关节

子刚体不一定需要关节。

如果子刚体相对于父刚体没有独立运动需求，可以不添加关节。

例如，固定安装在机械臂末端的相机外壳，就可以通过没有关节的子刚体进行组织。

## 17. 常见问题

### 一个刚体可以有多个子刚体吗？

可以。

双臂机器人、四足机器人和灵巧手都是典型的分支结构。

### 一个刚体可以有多个父刚体吗？

在 MuJoCo 的基本刚体树中，每个非世界刚体只有一个直接父刚体。

对于闭环机械结构，可以通过刚体树结合等式约束等机制进行建模。

### 子刚体没有关节，还会随父刚体运动吗？

会。

没有关节意味着子刚体相对于父刚体固定，而不是相对于世界固定。

### 父刚体必须具有 geom 吗？

不一定。

body 可以用于组织坐标系和子刚体。

但是，对于具有独立运动自由度的刚体，需要满足 MuJoCo 对质量和惯性的有效性要求。

### 子刚体的 axis 使用哪个坐标系？

使用所属子刚体的局部坐标系。

当上游刚体发生旋转时，下游关节在世界坐标系中的运动轴也可能随之改变。

### 修改父刚体的 pos，需要重新计算所有子刚体的 pos 吗？

通常不需要。

只要子刚体相对于父刚体的连接关系没有变化，其局部位置就不需要修改。

### 刚体层级结构就是机器人运动学吗？

刚体层级结构是机器人运动学的结构基础。

完整的机器人运动学还需要结合关节配置、坐标变换、正运动学、逆运动学和雅可比矩阵等知识。

### 为什么连杆长度与子刚体位置经常相等？

这是由坐标系原点的设计方式决定的。

如果父连杆的坐标系原点位于起始端，并且子刚体连接在父连杆末端，那么子刚体的位置通常与父连杆的长度有关。

如果坐标系原点设置在连杆中心，则需要重新计算连接位置。

## 18. 本节总结

本节没有引入新的核心 API，而是学习了已有 `body` 标签的组合方式。

核心代码为：

```xml
<body name="parent">

    <body name="child">

    </body>

</body>
```

在此基础上添加关节：

```xml
<body name="parent">

    <body name="child"
          pos="0.3 0 0">

        <joint name="child_joint"
               type="hinge"
               axis="0 1 0"/>

        <geom type="box"
              size="0.15 0.03 0.03"
              pos="0.15 0 0"/>

    </body>

</body>
```

至此，可以将机器人基本建模知识统一为：

| 知识元素 | 作用 |
|---|---|
| worldbody | 定义刚体树的根节点 |
| body | 定义刚体节点与局部坐标系 |
| geom | 定义刚体的几何结构 |
| joint | 定义刚体相对于父刚体的运动 |
| body.pos | 定义相对于父刚体的参考位置 |
| body.euler / quat | 定义相对于父刚体的参考朝向 |
| joint.pos | 定义关节锚点 |
| joint.axis | 定义关节运动方向 |
| joint.range | 定义关节运动范围 |
| joint.limited | 决定是否启用限位 |

一个机器人模型，可以在结构层面抽象为一棵刚体树：

$$
\mathcal{T}=(\mathcal{V},\mathcal{E})
$$

其中：

- $\mathcal{V}$ 表示刚体节点集合。
- $\mathcal{E}$ 表示父子连接关系集合。

每个连接关系可以附带参考位姿、关节定义以及运动约束。

每个刚体节点可以包含多个几何体以及其他物理属性。

复杂的机器人模型，就是这些基础知识模块按照一定结构进行组合的结果。

## 19. 掌握标准

- [ ] 理解刚体树的基本概念。
- [ ] 能够通过嵌套 body 标签建立父子关系。
- [ ] 理解 worldbody 是刚体树的根节点。
- [ ] 理解 body.pos 使用父刚体坐标系。
- [ ] 理解 body.euler 和 body.quat 的相对朝向含义。
- [ ] 能够计算简单层级结构中的世界位置。
- [ ] 理解父刚体旋转对子刚体位置的影响。
- [ ] 能够区分固定连接与关节连接。
- [ ] 理解 joint 应该定义在哪个刚体中。
- [ ] 能够构建简单的串联运动链。
- [ ] 能够构建简单的分支刚体结构。
- [ ] 理解刚体层级结构与机器人正运动学的关系。
- [ ] 能够识别局部坐标系与世界坐标系混淆导致的建模错误。

## 20. 参考资料

- [MuJoCo XML Reference — body](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body)
- [MuJoCo XML Reference — joint](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-joint)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)

## 21. 后续知识

在本节的三连杆运动链实验中，可以发现连杆在重力作用下可能持续摆动。

真实机械系统中的关节通常存在一定的能量耗散机制。

例如，机械关节内部的阻尼、润滑介质产生的黏性阻力，以及人为设计的减振机构。

为了描述与关节速度相关的能量耗散行为，MuJoCo 提供了 `damping` 属性。

下一节：MJCF-018：定义关节阻尼（Joint Damping）。