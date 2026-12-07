# MJCF-003：定义世界环境

<!--
知识资产登记
- 知识编号：MJCF-003
- 知识名称：定义世界环境
- 英文名称：Defining the World Body
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-001、MJCF-002
- 核心标签：<worldbody>
- 核心概念：世界刚体、世界坐标系、静态环境、场景层级结构
- 示例文件：scene.xml、main.py
- 预计学习时间：10～15 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经掌握了如何通过 `<mujoco>` 创建一个仿真模型，以及如何通过 `<option>` 定义整个仿真世界的物理运行规则。

但是，目前这个世界还没有任何我们主动创建的物体。

如果我们希望在这个世界中放置一个地面、一张桌子、一个球体、一台机械臂或者一台相机，应该将这些对象定义在哪里？

在 MJCF 中，负责组织这些空间对象的核心标签就是 `<worldbody>`。

它是整个仿真场景刚体层级结构的根节点，也是我们构建物理世界的起点。

## 1. 学习目标

- 理解 worldbody 的作用。
- 掌握 `<worldbody>` 标签的基本使用方法。
- 理解世界坐标系的基本概念。
- 理解世界刚体与普通刚体之间的区别。
- 理解静态环境与动态物体之间的关系。
- 能够在 MJCF 中建立基础场景结构。

## 2. 前置知识

- MJCF-001：认识 MJCF 文件。
- MJCF-002：定义仿真全局参数。
- CORE-002：加载仿真模型。
- CORE-004：启动托管 Viewer。

## 3. 核心标签：worldbody

### 3.1 基本语法

```xml
<mujoco model="my_scene">

    <worldbody>

    </worldbody>

</mujoco>
```

`<worldbody>` 是 `<mujoco>` 的直接子元素，用于定义仿真世界中的空间对象及其层级关系。

| 属性 | 说明 |
|---|---|
| 标签名称 | worldbody |
| 英文名称 | World Body |
| 中文名称 | 世界刚体 |
| 父元素 | mujoco |
| 主要功能 | 组织仿真场景中的刚体及空间对象 |
| 是否必须显式定义 | 否 |
| 是否能够设置关节 | 否 |

如果没有需要定义的空间对象，可以使用空的 worldbody：

```xml
<worldbody/>
```

也可以省略该标签，MuJoCo 仍然具有隐式的世界刚体。

### 3.2 worldbody 中可以包含什么？

在 worldbody 中，可以定义多种空间对象。

| 子元素 | 功能 |
|---|---|
| `<geom>` | 定义几何体 |
| `<body>` | 定义普通刚体 |
| `<site>` | 定义空间参考点 |
| `<camera>` | 定义相机 |
| `<light>` | 定义光源 |

例如：

```xml
<mujoco model="my_scene">

    <worldbody>

        <geom/>

        <body/>

        <site/>

        <camera/>

        <light/>

    </worldbody>

</mujoco>
```

以上代码仅用于展示标签之间的组织关系，不作为本节的运行示例。

目前不需要掌握这些子元素的具体属性，后续教程会逐一介绍。

## 4. 理解世界坐标系

### 4.1 什么是世界坐标系？

为了描述物体在三维空间中的位置，我们首先需要定义一个统一的空间参考系。

这个参考系称为世界坐标系（World Coordinate System）。

世界坐标系包含三个相互垂直的坐标轴：

- X 轴。
- Y 轴。
- Z 轴。

MuJoCo 使用右手坐标系。

世界坐标系的原点为：

$$
O=(0,0,0)
$$

在 MuJoCo 中，worldbody 对应的坐标系就是世界坐标系。

直接定义在 worldbody 中的几何体，其位置和朝向都是相对于世界坐标系描述的。

### 4.2 世界坐标系中的位置

假设空间中存在一个点：

$$
\mathbf{p}=
\begin{bmatrix}
1\\
2\\
0.5
\end{bmatrix}
$$

在本系列教程采用的国际单位制下，它表示该点相对于世界坐标系原点：

- 沿 X 轴正方向移动 1 米。
- 沿 Y 轴正方向移动 2 米。
- 沿 Z 轴正方向移动 0.5 米。

在 MJCF 中，可以通过 `pos` 属性表达这样的位置：

```xml
pos="1 2 0.5"
```

关于 `pos` 属性的具体使用方法，将在 MJCF-005 中单独介绍。

### 4.3 世界坐标系与重力的关系

在上一节中，我们学习了：

```xml
<option gravity="0 0 -9.81"/>
```

其中的三个数值，就是在世界坐标系下定义的重力加速度分量。

默认情况下，MuJoCo 中的重力沿世界坐标系 Z 轴负方向作用。

因此，在常见的桌面操作仿真环境中，我们通常将：

- XY 平面作为水平面。
- Z 轴正方向作为竖直向上的方向。

但这是一种常见的场景建模约定，并不是 MuJoCo 强制要求重力必须沿 Z 轴作用。

## 5. 理解 worldbody 与普通 body 的区别

在 MJCF 中，worldbody 是一个特殊的刚体。

它具有以下特点：

- 是整个刚体层级结构的根节点。
- 固定在世界坐标系中。
- 不具有运动自由度。
- 不能为其定义关节。
- 不会因为重力或者外力而发生运动。

而普通的 body 可以通过关节获得相对于父刚体的运动自由度。

| 对比项 | worldbody | body |
|---|---|---|
| 中文名称 | 世界刚体 | 普通刚体 |
| 层级位置 | 刚体树的根节点 | 刚体树中的其他节点 |
| 参考坐标系 | 世界坐标系 | 父刚体坐标系 |
| 是否能够定义关节 | 否 | 可以 |
| 是否能够发生运动 | 否 | 取决于关节及父刚体 |
| 典型用途 | 地面、固定环境 | 机器人连杆、可操作物体 |

需要注意，普通 body 并不一定能够运动。

如果一个 body 没有定义关节，那么它将与父刚体保持固定的相对位姿。如果其父刚体发生运动，它仍然可以随父刚体一起运动。

关于 body 和 joint 的详细知识，将在后续教程中介绍。

## 6. 创建第一个世界环境

### 6.1 创建工程目录

```text
mjcf_003/
├── scene.xml
└── main.py
```

### 6.2 编写最小世界环境

在 `scene.xml` 中写入：

```xml
<mujoco model="my_world">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody/>

</mujoco>
```

现在，我们已经组合了三个知识模块。

| 知识编号 | 标签 | 功能 |
|---|---|---|
| MJCF-001 | mujoco | 定义模型根元素 |
| MJCF-002 | option | 定义全局物理参数 |
| MJCF-003 | worldbody | 定义世界环境 |

此时，世界环境中还没有任何用户定义的几何物体。

### 6.3 编写 Python 程序

在 `main.py` 中写入：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")

data = mujoco.MjData(model)

mujoco.viewer.launch(model, data)
```

这里直接复用第一阶段已经掌握的知识。

### 6.4 运行程序

在当前工程目录下执行：

```bash
python main.py
```

预期将打开一个没有用户定义几何物体的仿真窗口。

## 7. 向世界环境中添加静态物体

为了更加直观地理解 worldbody 的作用，我们可以向其中添加一个地面。

修改 `scene.xml`：

```xml
<mujoco model="my_world">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom type="plane"
              size="2 2 0.1"
              rgba="0.8 0.8 0.8 1"/>

    </worldbody>

</mujoco>
```

重新运行 Python 程序。

预期可以在 Viewer 中看到一个地面。

这里暂时使用之前教程中已经出现过的 `geom` 标签。

本节不需要理解它的所有属性，只需要关注它所在的位置：

```xml
<worldbody>

    <geom .../>

</worldbody>
```

由于这个几何体直接定义在 worldbody 中，因此它属于世界刚体。

它可以参与碰撞计算，但不会因为重力或者其他物体的碰撞而改变自身的位姿。

这也是我们构建静态环境的一种基本方法。

## 8. 理解静态环境与动态物体

在机器人仿真环境中，通常同时存在静态环境和动态物体。

例如，在一个桌面操作场景中：

| 对象 | 常见运动属性 |
|---|---|
| 地面 | 静态 |
| 固定桌子 | 静态 |
| 固定墙壁 | 静态 |
| 桌面上的杯子 | 动态 |
| 桌面上的苹果 | 动态 |
| 机械臂连杆 | 受关节约束的动态刚体 |
| 固定安装的相机 | 静态 |

我们可以通过 worldbody 组织这些对象。

### 8.1 静态物体

例如，直接在 worldbody 中定义一个几何体：

```xml
<worldbody>

    <geom type="sphere"
          pos="0 0 0.5"
          size="0.1"/>

</worldbody>
```

虽然球体位于距离地面一定高度的位置，但由于它属于世界刚体，因此不会在重力作用下自由下落。

### 8.2 动态物体

如果希望球体能够自由运动，可以将它定义在一个具有自由关节的普通 body 中：

```xml
<worldbody>

    <body name="ball" pos="0 0 0.5">

        <freejoint/>

        <geom type="sphere"
              size="0.1"/>

    </body>

</worldbody>
```

此时，球体所属的 body 具有自由运动的能力，因此可以在重力作用下发生运动。

### 8.3 两种方式的本质区别

```mermaid
flowchart TD
    A[worldbody] --> B[geom]
    A --> C[body]
    C --> D[freejoint]
    C --> E[geom]
    B --> F[固定在世界坐标系中]
    D --> G[赋予刚体自由运动能力]
    E --> H[随所属刚体运动]
```

这里需要建立一个重要的认识：

物体是否能够运动，并不是由它的几何形状决定的，而是由它所属的刚体及其运动自由度决定的。

同样是一个球形 geom，既可以作为静态物体，也可以作为动态刚体的一部分。

## 9. 理解 worldbody 的层级结构

worldbody 不仅可以包含多个空间对象，还可以通过普通 body 构建复杂的刚体层级结构。

例如：

```xml
<mujoco model="my_scene">

    <worldbody>

        <!-- 静态地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"/>

        <!-- 固定桌面 -->
        <geom name="table"
              type="box"
              pos="0 0 0.4"
              size="0.5 0.3 0.02"/>

        <!-- 动态球体 -->
        <body name="ball" pos="0 0 0.8">

            <freejoint/>

            <geom type="sphere"
                  size="0.1"/>

        </body>

        <!-- 固定光源 -->
        <light pos="0 0 3"/>

    </worldbody>

</mujoco>
```

这个场景包含四类对象：

- 静态地面。
- 固定桌面。
- 动态球体。
- 固定光源。

它们都直接或间接地组织在 worldbody 中。

其层级关系如下：

```mermaid
flowchart TD
    A[worldbody] --> B[geom: floor]
    A --> C[geom: table]
    A --> D[body: ball]
    A --> E[light]
    D --> F[freejoint]
    D --> G[geom: sphere]
```

随着后续不断学习新的标签，我们可以在这一基本结构中增加机器人、相机、物体资产以及其他空间对象。

需要注意，worldbody 主要组织空间对象，并不是所有 MJCF 元素都需要放在 worldbody 中。

例如，全局参数 `option`、外部资源 `asset`、执行器 `actuator` 和传感器 `sensor` 等，都有各自规定的定义位置。

## 10. 参数实验

### 实验一：空的世界环境

```xml
<mujoco>

    <worldbody/>

</mujoco>
```

预期现象：

Viewer 中没有用户定义的几何物体。

### 实验二：添加静态球体

```xml
<mujoco>

    <worldbody>

        <geom type="plane"
              size="2 2 0.1"/>

        <geom type="sphere"
              pos="0 0 0.5"
              size="0.1"
              rgba="0.2 0.5 0.9 1"/>

    </worldbody>

</mujoco>
```

预期现象：

球体悬浮在距离地面一定高度的位置，不会自由下落。

### 实验三：将静态球体改为动态球体

```xml
<mujoco>

    <worldbody>

        <geom type="plane"
              size="2 2 0.1"/>

        <body name="ball" pos="0 0 0.5">

            <freejoint/>

            <geom type="sphere"
                  size="0.1"
                  rgba="0.2 0.5 0.9 1"/>

        </body>

    </worldbody>

</mujoco>
```

预期现象：

球体在重力作用下自由下落，并与地面发生碰撞。

### 实验四：移除自由关节

在实验三的基础上，删除：

```xml
<freejoint/>
```

得到：

```xml
<mujoco>

    <worldbody>

        <geom type="plane"
              size="2 2 0.1"/>

        <body name="ball" pos="0 0 0.5">

            <geom type="sphere"
                  size="0.1"
                  rgba="0.2 0.5 0.9 1"/>

        </body>

    </worldbody>

</mujoco>
```

预期现象：

球体再次固定在初始位置。

这说明仅仅创建一个普通 body，并不会自动赋予它运动自由度。

### 实验结果对比

| 实验 | 球体组织方式 | 是否自由下落 |
|---|---|---|
| 实验二 | worldbody → geom | 否 |
| 实验三 | worldbody → body → freejoint + geom | 是 |
| 实验四 | worldbody → body → geom | 否 |

通过这三个实验，可以初步理解世界刚体、普通刚体、几何体与关节之间的关系。

## 11. 常见问题

### worldbody 是一个真实存在的物体吗？

不是。

worldbody 是 MuJoCo 中一个特殊的世界刚体，用于提供固定的空间参考系，并组织整个刚体层级结构。

它本身不具有可见的几何形状。

只有在其中定义了几何体等可视化对象之后，才会出现相应的场景内容。

### worldbody 会自动生成地面吗？

不会。

worldbody 只定义世界环境的基本结构。

如果需要地面，必须显式创建对应的几何体，例如：

```xml
<geom type="plane" size="2 2 0.1"/>
```

### 一个完整的 MJCF 模型可以有多个独立的 worldbody 吗？

一个编译后的 MuJoCo 模型只有一个世界刚体。

在编写基础 MJCF 文件时，我们通常使用一个 worldbody 来统一组织场景对象。

如果需要创建多个物体或者多个机器人，应在其中定义多个普通 body，而不是为每个物体创建一个独立的世界坐标系根节点。

### 可以修改 worldbody 的位置和朝向吗？

不能像普通 body 一样，通过 `pos` 或 `quat` 设置 worldbody 的位姿。

worldbody 固定在世界坐标系中。

如果需要整体移动某一组场景对象，可以将这些对象组织在一个普通 body 中，再修改该 body 的位姿。

### 静态物体能够参与碰撞吗？

可以。

静态表示物体不会因为物理作用而改变自身的位姿，并不意味着它不能参与碰撞计算。

例如，固定地面可以阻止自由下落的球体继续向下运动。

### 为什么球体明明设置了重力，却没有下落？

首先需要检查球体是否直接定义在 worldbody 中。

如果是，那么它属于固定的世界刚体。

其次，需要检查球体所属的普通 body 是否具有允许其下落的运动自由度。

仅仅设置全局重力，并不能让所有物体自动获得运动能力。

## 12. 本节总结

本节新增的核心标签为：

```xml
<worldbody>

</worldbody>
```

它用于组织仿真世界中的空间对象及刚体层级结构。

目前，我们已经掌握了 MJCF 文件的三个基础组成部分：

```xml
<mujoco model="my_scene">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

    </worldbody>

</mujoco>
```

其中：

| 标签 | 核心职责 |
|---|---|
| mujoco | 定义仿真模型 |
| option | 定义全局物理规则 |
| worldbody | 定义世界环境及空间对象的组织结构 |

本节还建立了三个重要认识：

- worldbody 对应固定的世界刚体及世界坐标系。
- 直接属于 worldbody 的几何体不会发生物理运动。
- 普通刚体的运动能力取决于关节、父刚体及相关约束。

## 13. 掌握标准

- [ ] 能够独立使用 worldbody 标签。
- [ ] 理解世界坐标系的基本概念。
- [ ] 理解 worldbody 在 MJCF 文件中的位置。
- [ ] 理解 worldbody 与普通 body 的区别。
- [ ] 知道哪些空间对象可以定义在 worldbody 中。
- [ ] 理解静态物体与动态物体的区别。
- [ ] 理解静态物体仍然能够参与碰撞。
- [ ] 能够通过修改场景结构观察静态球体与动态球体的区别。
- [ ] 能够阅读简单的 MJCF 场景层级结构。

## 14. 参考资料

- [MuJoCo XML Reference — worldbody](https://mujoco.readthedocs.io/en/stable/XMLreference.html#worldbody)
- [MuJoCo XML Reference — body](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body)
- [MuJoCo 官方文档 — Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)

## 15. 后续知识

目前，我们已经能够创建一个仿真世界、定义全局物理规则，并建立用于组织空间对象的基本结构。

接下来，我们需要学习如何真正创建这个世界中的几何物体。

例如：

- 如何创建一个球体？
- 如何创建一个立方体？
- 如何创建一个圆柱体？
- 如何创建一个地面？
- 如何创建一个胶囊体？

这些不同类型的几何物体，都可以通过 MJCF 中的 `<geom>` 标签进行定义。

下一节：MJCF-004：创建几何物体（geom）。


## 16. 本节核心知识图解

1. worldbody 与世界坐标系

![本节知识结构](../../assets/02-MJCF/MJCF-003/worldframe.svg)

worldbody 提供统一的空间参考系。场景中的位置、朝向以及全局重力都可以与世界坐标系建立联系。

1. 静态物体与动态物体的区别

静态物体： 直接属于世界刚体，没有运动自由度。

![本节知识结构](../../assets/02-MJCF/MJCF-003/static.svg)

动态物体：通过自由关节获得运动自由度，可以在重力作用下下落。

![本节知识结构](../../assets/02-MJCF/MJCF-003/dynamic.svg)