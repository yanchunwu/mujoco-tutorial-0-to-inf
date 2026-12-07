# MJCF-019：定义参考位置与标记点（Site）

<!--
知识资产登记
- 知识编号：MJCF-019
- 知识名称：定义参考位置与标记点
- 英文名称：Defining Sites
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-004、MJCF-005、MJCF-007、MJCF-008、MJCF-009、MJCF-017
- 核心标签：site
- 复用属性：name、type、pos、size、rgba、euler、quat
- 核心概念：空间参考点、参考坐标系、物体关键点、末端执行器坐标系、非碰撞标记
- 示例文件：scene.xml、main.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在前面的教程中，我们已经能够通过 `body`、`geom` 和 `joint` 构建具有几何结构和运动能力的机器人模型。

但是，在机器人操作任务中，我们不仅需要描述物体的几何结构，还需要描述物体上具有特定意义的空间位置。

例如：

- 机械臂末端执行器的中心。
- 平行夹爪的抓取中心。
- 马克杯的杯口中心。
- 瓶子的顶部和底部中心。
- 物体表面的三维关键点。
- 机器人需要到达的目标位置。
- 力传感器的安装位置。

这些位置本身并不一定对应真实的物理实体，也不需要参与碰撞检测，更不应该改变物体的质量和惯性。

为了描述这些空间参考位置，MuJoCo 提供了一个专门的标签：`site`。

通过 site，我们可以在刚体上建立具有明确语义的空间参考点或参考坐标系，并使其随着刚体运动而自动更新世界位姿。

## 1. 学习目标

- 理解 site 的基本概念。
- 掌握 site 标签的使用方法。
- 理解 site、geom 和 body 的区别。
- 理解 site 的局部位置与世界位置之间的关系。
- 能够在刚体上定义多个三维关键点。
- 能够为机械臂定义末端执行器参考坐标系。
- 理解 site 在机器人控制、传感器和操作任务中的作用。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-004 | 创建几何物体 | 区分 geom 与 site |
| MJCF-005 | 定义几何物体的位置 | 定义参考点的位置 |
| MJCF-006 | 定义几何物体的尺寸 | 设置标记点的显示尺寸 |
| MJCF-007 | 定义几何物体的颜色 | 区分不同参考点 |
| MJCF-008 | 定义几何物体的朝向 | 定义参考坐标系的朝向 |
| MJCF-009 | 创建刚体 | 将参考点绑定至刚体 |
| MJCF-017 | 构建刚体层级结构 | 理解参考点的位姿传递 |
| CORE-004 | 启动 Viewer | 观察参考点 |

## 3. 什么是 Site

Site 是 MuJoCo 中用于定义空间参考位姿的模型元素。

它可以表示一个三维空间位置，也可以表示一个具有位置和朝向的局部坐标系。

例如，一个杯子可以包含以下参考点：

```text
          ● mouth_center
       ┌───────────┐
       │           │
       │     ●     │ body_center
       │           ├───┐
       │           │ ● │ handle_center
       │           ├───┘
       └───────────┘
          ● bottom_center
```

这些参考点具有不同的语义，但它们都属于同一个杯子刚体。

当杯子发生平移或者旋转时，这些参考点也会随之运动。

Site 具有以下基本特点：

- 可以定义空间位置。
- 可以定义空间朝向。
- 可以通过几何形状进行可视化。
- 不参与普通刚体碰撞检测。
- 不贡献刚体质量和惯性。
- 不增加系统运动自由度。
- 可以作为传感器、执行器及其他模型元素的参考位置。

因此，可以将 site 理解为绑定在刚体上的非物理空间标记。

## 4. 核心代码：site

### 4.1 基本语法

```xml
<site name="reference_point"
      pos="0 0 0.1"
      size="0.01"
      rgba="1 0 0 1"/>
```

这段代码定义了一个红色参考点。

其中：

- `name`：参考点名称。
- `pos`：参考点的位置。
- `size`：参考点的可视化尺寸。
- `rgba`：参考点的可视化颜色。

可以发现，这些属性都是前面已经学习过的知识。

本节真正新增的核心知识只有一个：

```xml
<site/>
```

### 4.2 常用属性

| 属性 | 功能 |
|---|---|
| name | 定义参考点名称 |
| type | 定义参考点的显示形状 |
| pos | 定义参考点的局部位置 |
| size | 定义参考点的显示尺寸 |
| rgba | 定义参考点的显示颜色 |
| euler | 使用欧拉角定义参考坐标系朝向 |
| quat | 使用四元数定义参考坐标系朝向 |
| group | 定义可视化分组 |

其中，`group` 暂时不作为本节的核心学习内容。

### 4.3 最小定义

```xml
<site/>
```

在没有其他默认配置覆盖的情况下，site 默认使用球形进行显示。

不过，在实际机器人建模中，建议显式定义名称、位置、尺寸和颜色。

例如：

```xml
<site name="grasp_point"
      type="sphere"
      pos="0 0 0.1"
      size="0.005"
      rgba="1 0 0 1"/>
```

这样可以使模型更加清晰，也方便后续通过 Python 程序访问。

## 5. Site、Geom 和 Body 的区别

在 MuJoCo 中，body、geom 和 site 都可以用于描述空间结构，但它们的职责不同。

| 属性 | body | geom | site |
|---|---|---|---|
| 定义刚体节点 | 是 | 否 | 否 |
| 定义局部坐标系 | 是 | 是 | 是 |
| 描述物体几何形状 | 间接 | 是 | 仅用于标记或参考区域 |
| 参与普通碰撞检测 | 通过 geom | 可以 | 否 |
| 贡献质量和惯性 | 存储刚体惯性 | 可以用于推断 | 否 |
| 具有独立运动自由度 | 通过 joint | 否 | 否 |
| 用于定义语义关键点 | 可以 | 不推荐 | 推荐 |
| 用于定义末端参考坐标系 | 可以 | 不推荐 | 推荐 |

例如，我们希望在一个长方体的顶部添加一个红色标记。

使用 geom：

```xml
<geom type="sphere"
      pos="0 0 0.1"
      size="0.01"
      rgba="1 0 0 1"/>
```

这个球体默认可能参与碰撞，并可能影响所属动态刚体的质量和惯性推断。

使用 site：

```xml
<site type="sphere"
      pos="0 0 0.1"
      size="0.01"
      rgba="1 0 0 1"/>
```

虽然两者在 Viewer 中可能具有相似的外观，但 site 不会产生上述物理影响。

因此：

**如果目的是定义参考位置，而不是创建真实的物理几何结构，优先使用 site。**

## 6. Site 的位置使用哪个坐标系

与 geom 类似，site 的 `pos` 属性使用其所属刚体的局部坐标系。

### 6.1 定义在世界坐标系中的 Site

```xml
<worldbody>

    <site name="target"
          pos="0.5 0.2 0.8"
          size="0.02"
          rgba="1 0 0 1"/>

</worldbody>
```

由于该 site 直接定义在 worldbody 中，因此其位置就是世界坐标系中的位置：

$$
\mathbf{p}_{target}^{W}
=
\begin{bmatrix}
0.5\\
0.2\\
0.8
\end{bmatrix}
$$

这种方式适合定义固定的任务目标位置。

### 6.2 定义在刚体上的 Site

```xml
<body name="object"
      pos="0.5 0 0.3">

    <geom type="box"
          size="0.1 0.1 0.1"/>

    <site name="top_center"
          pos="0 0 0.1"
          size="0.01"
          rgba="1 0 0 1"/>

</body>
```

此时：

- 刚体世界位置为 `(0.5, 0, 0.3)`。
- site 局部位置为 `(0, 0, 0.1)`。

假设刚体没有旋转，则 site 的世界位置为：

$$
\mathbf{p}_{site}^{W}
=
\begin{bmatrix}
0.5\\
0\\
0.3
\end{bmatrix}
+
\begin{bmatrix}
0\\
0\\
0.1
\end{bmatrix}
$$

因此：

$$
\mathbf{p}_{site}^{W}
=
\begin{bmatrix}
0.5\\
0\\
0.4
\end{bmatrix}
$$

### 6.3 刚体旋转后的 Site 位置

假设刚体的世界位姿为：

$$
(\mathbf{R}_B^W,\mathbf{t}_B^W)
$$

site 在刚体坐标系中的位置为：

$$
\mathbf{p}_S^B
$$

那么 site 的世界位置为：

$$
\boxed{
\mathbf{p}_S^W
=
\mathbf{R}_B^W\mathbf{p}_S^B
+
\mathbf{t}_B^W
}
$$

这意味着，无论刚体如何平移或者旋转，site 都会保持与刚体之间的固定空间关系。

这一性质对于物体三维关键点建模非常重要。

## 7. Site 的显示形状

Site 不一定只能显示为球形。

MuJoCo 支持多种 site 显示形状。

| type | 显示形状 | 常见用途 |
|---|---|---|
| sphere | 球体 | 三维关键点 |
| box | 长方体 | 目标区域、空间标记 |
| cylinder | 圆柱体 | 圆形区域、安装位置 |
| capsule | 胶囊体 | 方向标记 |
| ellipsoid | 椭球体 | 空间参考区域 |

### 7.1 球形参考点

```xml
<site name="keypoint"
      type="sphere"
      pos="0 0 0.1"
      size="0.005"
      rgba="1 0 0 1"/>
```

这里的球形显示半径为 5 mm。

### 7.2 长方体参考区域

```xml
<site name="target_region"
      type="box"
      pos="0.5 0 0.3"
      size="0.1 0.1 0.02"
      rgba="0 1 0 0.3"/>
```

该参考区域的显示尺寸为：

```text
20 cm × 20 cm × 4 cm
```

它不会阻挡其他刚体进入该区域。

不过，仅仅定义一个 site 并不会自动检测物体是否进入该区域，也不会自动产生任务成功信号。

相关判断需要通过程序或其他机制实现。

### 7.3 不可见参考点

```xml
<site name="invisible_reference"
      pos="0 0 0.1"
      size="0.01"
      rgba="1 0 0 0"/>
```

将 Alpha 设置为 0，可以隐藏该 site 的显示。

即使不可见，site 仍然存在于模型中，仍然可以通过程序读取其位置和朝向。

## 8. 创建第一个 Site 实验场景

本节创建一个长方体刚体，并在其中心以及六个表面中心定义七个参考点。

### 8.1 创建工程目录

```text
mjcf_019/
├── scene.xml
└── main.py
```

### 8.2 定义物体尺寸

假设长方体的实际尺寸为：

```text
长度：20 cm
宽度：12 cm
高度：10 cm
```

对应的 MJCF 半尺寸为：

```xml
size="0.1 0.06 0.05"
```

将刚体坐标系原点设置在长方体中心。

那么七个参考点的位置可以直接根据物体尺寸计算得到。

| 参考点 | 局部坐标（m） |
|---|---|
| center | `(0, 0, 0)` |
| x_positive | `(0.1, 0, 0)` |
| x_negative | `(-0.1, 0, 0)` |
| y_positive | `(0, 0.06, 0)` |
| y_negative | `(0, -0.06, 0)` |
| z_positive | `(0, 0, 0.05)` |
| z_negative | `(0, 0, -0.05)` |

### 8.3 编写 scene.xml

```xml
<mujoco model="site_demo">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <!-- 固定地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <!-- 物体刚体 -->
        <body name="object"
              pos="0 0 0.5">

            <!-- 物体几何结构 -->
            <geom name="object_geom"
                  type="box"
                  size="0.1 0.06 0.05"
                  rgba="0.7 0.7 0.7 0.35"/>

            <!-- MJCF-019：中心参考点 -->
            <site name="center"
                  type="sphere"
                  pos="0 0 0"
                  size="0.008"
                  rgba="1 1 0 1"/>

            <!-- X 轴正方向 -->
            <site name="x_positive"
                  pos="0.1 0 0"
                  size="0.008"
                  rgba="1 0 0 1"/>

            <!-- X 轴负方向 -->
            <site name="x_negative"
                  pos="-0.1 0 0"
                  size="0.008"
                  rgba="0.5 0 0 1"/>

            <!-- Y 轴正方向 -->
            <site name="y_positive"
                  pos="0 0.06 0"
                  size="0.008"
                  rgba="0 1 0 1"/>

            <!-- Y 轴负方向 -->
            <site name="y_negative"
                  pos="0 -0.06 0"
                  size="0.008"
                  rgba="0 0.5 0 1"/>

            <!-- Z 轴正方向 -->
            <site name="z_positive"
                  pos="0 0 0.05"
                  size="0.008"
                  rgba="0 0 1 1"/>

            <!-- Z 轴负方向 -->
            <site name="z_negative"
                  pos="0 0 -0.05"
                  size="0.008"
                  rgba="0 0 0.5 1"/>

        </body>

    </worldbody>

</mujoco>
```

这里将长方体设置为半透明，以便观察内部和表面的参考点。

透明效果只用于可视化，不会改变物体的碰撞属性。

### 8.4 编写 main.py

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

### 8.5 运行程序

```bash
python main.py
```

预期可以观察到：

- 一个半透明长方体。
- 一个黄色中心参考点。
- 两个红色 X 轴参考点。
- 两个绿色 Y 轴参考点。
- 两个蓝色 Z 轴参考点。

七个 site 都属于同一个刚体。

## 9. 实验：观察 Site 如何跟随刚体运动

### 9.1 修改刚体位置

将刚体的位置修改为：

```xml
<body name="object"
      pos="0.5 0.2 0.8">
```

重新运行程序。

预期结果：

长方体和七个参考点同时发生平移。

不需要修改任何 site 的局部位置。

### 9.2 修改刚体朝向

将刚体修改为：

```xml
<body name="object"
      pos="0 0 0.5"
      euler="0 0 90">
```

预期结果：

长方体及其参考点整体绕 Z 轴旋转 90°。

例如，原本位于局部 X 轴正方向的参考点：

```xml
<site name="x_positive"
      pos="0.1 0 0"/>
```

其世界位置将由：

```text
(0.1, 0, 0.5)
```

变为：

```text
(0, 0.1, 0.5)
```

site 的局部坐标没有发生变化，但是世界坐标发生了变化。

### 9.3 添加自由关节

在刚体内部添加：

```xml
<freejoint name="object_joint"/>
```

例如：

```xml
<body name="object"
      pos="0 0 0.5"
      euler="20 30 0">

    <freejoint name="object_joint"/>

    <!-- 保留原有 geom 和全部 site -->

</body>
```

重新运行程序。

预期结果：

- 长方体在重力作用下下落。
- 长方体可能与地面发生碰撞和旋转。
- 所有 site 始终保持与长方体之间的固定空间关系。
- site 本身不会产生额外的碰撞。

这就是通过刚体位姿获取物体三维关键点轨迹的基本原理。

## 10. Site 不仅是一个点，也是一个坐标系

虽然 site 经常使用球形进行显示，但是它不仅具有位置，还具有朝向。

例如：

```xml
<site name="grasp_frame"
      pos="0 0 0.1"
      euler="0 90 0"
      size="0.01"
      rgba="1 0 0 1"/>
```

这里同时定义了：

- 抓取参考位置。
- 抓取参考坐标系的朝向。

可以将其表示为：

$$
\mathcal{S}
=
(\mathbf{p}_S,\mathbf{R}_S)
$$

或者使用齐次变换矩阵表示：

$$
\mathbf{T}_{BS}
=
\begin{bmatrix}
\mathbf{R}_{BS} & \mathbf{p}_{BS}\\
\mathbf{0}^{\top} & 1
\end{bmatrix}
$$

其中，$\mathbf{T}_{BS}$ 表示 site 坐标系到所属刚体坐标系的变换。

当刚体在世界坐标系中的位姿为 $\mathbf{T}_{WB}$ 时：

$$
\boxed{
\mathbf{T}_{WS}
=
\mathbf{T}_{WB}\mathbf{T}_{BS}
}
$$

因此，一个 site 可以完整地描述六自由度空间参考位姿。

需要注意，这里的六自由度位姿描述并不意味着 site 自身具有六个独立运动自由度。

它的位姿由所属刚体及其固定局部变换决定。

另外，球形 site 具有旋转对称性，因此仅改变其朝向时，通常无法直接从球形外观观察到变化。

## 11. 使用 Site 构建参考坐标系

为了直观显示参考坐标系的三个方向，可以使用三个长方体 site 分别表示 X、Y 和 Z 轴。

```xml
<body name="object_frame"
      pos="0 0 0.5">

    <!-- 坐标系原点 -->
    <site name="origin"
          type="sphere"
          size="0.008"
          rgba="1 1 1 1"/>

    <!-- X 轴 -->
    <site name="axis_x"
          type="box"
          pos="0.05 0 0"
          size="0.05 0.003 0.003"
          rgba="1 0 0 1"/>

    <!-- Y 轴 -->
    <site name="axis_y"
          type="box"
          pos="0 0.05 0"
          size="0.003 0.05 0.003"
          rgba="0 1 0 1"/>

    <!-- Z 轴 -->
    <site name="axis_z"
          type="box"
          pos="0 0 0.05"
          size="0.003 0.003 0.05"
          rgba="0 0 1 1"/>

</body>
```

三个坐标轴的显示长度均为 10 cm。

| 颜色 | 坐标轴 |
|---|---|
| 红色 | X |
| 绿色 | Y |
| 蓝色 | Z |

与之前使用 geom 构建坐标轴的方法相比，使用 site 不会引入额外的碰撞几何体，也不会改变动态刚体的质量和惯性。

这种方式适合用于机器人模型的调试和空间坐标系可视化。

## 12. 实际应用：定义机械臂末端执行器

在机器人控制中，我们通常需要获取末端执行器的空间位姿。

例如，对于一个串联机械臂：

```text
base
└── link_1
    └── link_2
        └── link_3
            └── ee_site
```

其中，`ee_site` 表示末端执行器参考坐标系。

### 12.1 定义末端参考点

假设最后一段连杆的长度为 0.2 m，并且连杆坐标系原点位于起始端。

可以使用：

```xml
<body name="link_3">

    <joint name="joint_3"
           type="hinge"
           axis="0 1 0"/>

    <geom name="link_3_geom"
          type="box"
          size="0.1 0.03 0.03"
          pos="0.1 0 0"/>

    <site name="ee_site"
          pos="0.2 0 0"
          size="0.015"
          rgba="1 0.7 0 1"/>

</body>
```

这样，`ee_site` 就位于最后一段连杆的末端。

当机械臂的任意上游关节发生运动时，末端 site 的世界位姿都会随之更新。

### 12.2 末端执行器与 TCP

在实际机器人系统中，经常使用 TCP（Tool Center Point）表示工具中心点。

例如：

- 平行夹爪两指之间的抓取中心。
- 焊接工具的尖端。
- 吸盘的中心。
- 螺丝刀的末端。

TCP 不一定与机械臂最后一个连杆的坐标系原点重合。

因此，可以通过 site 定义一个具有固定偏移量的 TCP：

```xml
<site name="tcp"
      pos="0 0 -0.12"
      quat="1 0 0 0"
      size="0.008"
      rgba="1 0 0 1"/>
```

这里假设工具中心点位于所属刚体局部 Z 轴负方向 12 cm 处。

实际 TCP 的位置和朝向需要根据具体工具结构进行设置。

## 13. 实际应用：定义物体三维关键点

除了机器人自身的参考位置，site 还非常适合用于物体三维关键点建模。

例如，对于一个圆柱形瓶子，可以定义：

- 顶面中心。
- 顶面圆周上的四个参考点。
- 底面中心。
- 底面圆周上的四个参考点。

共计十个三维关键点。

### 13.1 定义瓶子的几何尺寸

假设瓶子是一个理想圆柱体：

| 参数 | 数值 |
|---|---:|
| 半径 | 0.03 m |
| 高度 | 0.15 m |
| 半高度 | 0.075 m |

将刚体坐标系原点设置在圆柱体中心，Z 轴沿瓶子的中心轴方向。

圆柱体几何定义为：

```xml
<geom name="bottle_geom"
      type="cylinder"
      size="0.03 0.075"/>
```

### 13.2 顶部关键点

顶面中心为：

$$
\mathbf{p}_{top}=(0,0,h)
$$

顶面圆周上的四个关键点为：

$$
\mathbf{p}_{top,i}
=
\begin{bmatrix}
r\cos\theta_i\\
r\sin\theta_i\\
h
\end{bmatrix}
$$

其中：

$$
\theta_i=\frac{i\pi}{2},
\quad i=0,1,2,3
$$

因此，四个圆周关键点均匀分布在顶面圆周上。

### 13.3 底部关键点

类似地，底面中心为：

$$
\mathbf{p}_{bottom}=(0,0,-h)
$$

底面圆周关键点为：

$$
\mathbf{p}_{bottom,i}
=
\begin{bmatrix}
r\cos\theta_i\\
r\sin\theta_i\\
-h
\end{bmatrix}
$$

顶部和底部使用相同的角度顺序，可以保证关键点索引在物体局部坐标系中的一致性。

### 13.4 完整瓶子关键点模型

```xml
<mujoco model="bottle_keypoints">

    <compiler angle="degree"/>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.85 0.85 0.85 1"/>

        <body name="bottle"
              pos="0 0 0.3">

            <freejoint name="bottle_joint"/>

            <geom name="bottle_geom"
                  type="cylinder"
                  size="0.03 0.075"
                  rgba="0.7 0.8 0.9 0.4"/>

            <!-- 顶面中心 -->
            <site name="kp_01_top_center"
                  pos="0 0 0.075"
                  size="0.004"
                  rgba="1 1 0 1"/>

            <!-- 顶面圆周 -->
            <site name="kp_02_top_x_positive"
                  pos="0.03 0 0.075"
                  size="0.004"
                  rgba="1 0 0 1"/>

            <site name="kp_03_top_y_positive"
                  pos="0 0.03 0.075"
                  size="0.004"
                  rgba="1 0 0 1"/>

            <site name="kp_04_top_x_negative"
                  pos="-0.03 0 0.075"
                  size="0.004"
                  rgba="1 0 0 1"/>

            <site name="kp_05_top_y_negative"
                  pos="0 -0.03 0.075"
                  size="0.004"
                  rgba="1 0 0 1"/>

            <!-- 底面中心 -->
            <site name="kp_06_bottom_center"
                  pos="0 0 -0.075"
                  size="0.004"
                  rgba="0 1 1 1"/>

            <!-- 底面圆周 -->
            <site name="kp_07_bottom_x_positive"
                  pos="0.03 0 -0.075"
                  size="0.004"
                  rgba="0 0.4 1 1"/>

            <site name="kp_08_bottom_y_positive"
                  pos="0 0.03 -0.075"
                  size="0.004"
                  rgba="0 0.4 1 1"/>

            <site name="kp_09_bottom_x_negative"
                  pos="-0.03 0 -0.075"
                  size="0.004"
                  rgba="0 0.4 1 1"/>

            <site name="kp_10_bottom_y_negative"
                  pos="0 -0.03 -0.075"
                  size="0.004"
                  rgba="0 0.4 1 1"/>

        </body>

    </worldbody>

</mujoco>
```

继续使用之前的 `main.py` 即可运行。

可以通过 Viewer 对瓶子施加交互扰动，观察十个关键点如何随瓶子运动。

无论瓶子发生平移、旋转还是翻倒，这些关键点在瓶子局部坐标系中的位置都保持不变。

## 14. 如何读取 Site 的世界坐标

MuJoCo 会根据当前刚体状态计算每个 site 的世界位姿。

其中：

```python
model.site_pos
```

存储 site 在所属刚体坐标系中的局部位置。

```python
data.site_xpos
```

存储 site 在世界坐标系中的当前位置。

```python
data.site_xmat
```

存储 site 在世界坐标系中的当前旋转矩阵，以九个数值的形式保存。

### 14.1 相关属性

| 属性 | 数据形状 | 含义 |
|---|---|---|
| model.nsite | 标量 | site 数量 |
| model.site_pos | `(nsite, 3)` | 局部位置 |
| model.site_quat | `(nsite, 4)` | 局部朝向 |
| model.site_bodyid | `(nsite,)` | 所属刚体 ID |
| data.site_xpos | `(nsite, 3)` | 世界位置 |
| data.site_xmat | `(nsite, 9)` | 世界朝向 |

### 14.2 读取所有 Site

使用第 13 节的瓶子关键点模型，创建：

```text
read_sites.py
```

编写以下代码：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 根据当前状态计算空间位姿
mujoco.mj_forward(model, data)

print("Number of sites:")
print(model.nsite)

print("Local positions:")
print(model.site_pos)

print("World positions:")
print(data.site_xpos)
```

预期 site 数量为：

```text
10
```

顶部中心的局部坐标为：

```text
[0.    0.    0.075]
```

由于瓶子初始世界位置为：

```text
[0.  0.  0.3]
```

因此，顶部中心的初始世界坐标为：

```text
[0.    0.    0.375]
```

### 14.3 根据名称读取指定 Site

```python
site_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_SITE,
    "kp_01_top_center"
)

if site_id == -1:
    raise ValueError("Site not found")

position = data.site_xpos[site_id].copy()

rotation = data.site_xmat[site_id].reshape(3, 3).copy()

print("Position:", position)
print("Rotation:", rotation)
```

这里提前使用了名称查询、状态读取以及 `mj_forward()` 等知识。

这些 API 将在后续 STATE 模块中分别作为独立知识模块进行介绍。

本节只需要建立以下认识：

**在 MJCF 中定义 site 后，可以通过 Python 程序获取它在当前仿真状态下的世界位姿。**

## 15. 生成物体三维关键点轨迹

假设一个刚体具有 N 个固定关键点。

其局部关键点集合可以表示为：

$$
\mathcal{P}^{B}
=
\{
\mathbf{p}_1^B,
\mathbf{p}_2^B,
\ldots,
\mathbf{p}_N^B
\}
$$

在时刻 $t$，刚体的世界位姿为：

$$
(\mathbf{R}_t,\mathbf{t}_t)
$$

那么每个关键点的世界坐标为：

$$
\boxed{
\mathbf{p}_{i,t}^{W}
=
\mathbf{R}_t\mathbf{p}_i^B
+
\mathbf{t}_t
}
$$

对于连续 T 个时刻，可以得到关键点轨迹：

$$
\mathcal{P}_{1:T}
\in
\mathbb{R}^{T\times N\times3}
$$

MuJoCo 已经完成了这些空间坐标变换，因此不需要手动对每个关键点重复计算。

### 15.1 创建关键点轨迹采集程序

创建文件：

```text
collect_keypoints.py
```

使用第 13 节的瓶子模型：

```python
import mujoco
import numpy as np

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

# 仿真时长
duration = 3.0

# 仿真步数
num_steps = round(
    duration / model.opt.timestep
)

trajectory = []
timestamps = []

for step in range(num_steps + 1):

    # 更新与当前状态对应的空间位姿
    mujoco.mj_forward(model, data)

    # 保存当前时刻的所有 site 世界坐标
    trajectory.append(
        data.site_xpos.copy()
    )

    timestamps.append(data.time)

    if step < num_steps:
        mujoco.mj_step(model, data)

# 转换为 NumPy 数组
trajectory = np.stack(trajectory)
timestamps = np.array(timestamps)

print("Trajectory shape:", trajectory.shape)
print("Timestamp shape:", timestamps.shape)

# 保存关键点轨迹
np.save("keypoint_trajectory.npy", trajectory)
np.save("timestamps.npy", timestamps)
```

对于仿真步长：

```text
0.002 s
```

仿真时长：

```text
3.0 s
```

以及十个关键点，预期输出为：

```text
Trajectory shape: (1501, 10, 3)
Timestamp shape: (1501,)
```

其中：

- 1501 表示包含初始时刻在内的采样数量。
- 10 表示物体关键点数量。
- 3 表示每个关键点的 XYZ 坐标。

这里使用 `.copy()` 是为了保存每个时刻的数据副本，避免后续仿真更新覆盖之前记录的状态。

显式调用 `mj_forward()` 是为了确保记录的空间位姿与当前仿真状态对应。

这个程序是一个基础的三维关键点轨迹数据生成器。

需要注意，该示例记录模型中的全部 site。如果场景中还包含机器人 TCP、目标点或者其他物体的 site，则应当通过名称或所属刚体筛选需要记录的关键点。

## 16. Site 与物体关键点检测的关系

在真实机器人系统中，通常需要通过图像检测、深度估计、三角化或者物体位姿估计获取三维关键点。

而在仿真环境中，可以直接使用 site 获取关键点的真实三维位置。

两者的区别如下：

| 属性 | 真实环境关键点检测 | 仿真 Site |
|---|---|---|
| 输入 | RGB、RGB-D 或多视角图像 | 仿真刚体状态 |
| 输出 | 估计的关键点位置 | 模型定义的关键点位置 |
| 是否受到视觉遮挡影响 | 通常会 | 不会影响三维坐标读取 |
| 是否存在检测误差 | 是 | 不存在视觉检测误差 |
| 是否存在跟踪漂移 | 可能 | 不存在独立视觉跟踪漂移 |
| 是否需要训练检测模型 | 视方法而定 | 不需要 |
| 是否需要定义关键点语义 | 是 | 是 |

这使得 site 特别适合用于：

- 三维关键点数据集生成。
- 关键点检测模型训练。
- 物体位姿估计算法验证。
- Point-based Robot Policy。
- 物体关键点运动预测。
- Point World Model。
- Sim2Real 操作策略研究。

但是，仿真中的 site 只提供模型定义下的几何真值，并不意味着真实环境中的关键点能够被准确检测。

真实环境仍然存在视觉遮挡、深度误差、物体重建误差和对称性歧义等问题。

## 17. 对称物体的关键点问题

对于上一节定义的圆柱形瓶子，其顶部和底部的圆周关键点具有旋转对称性。

在仿真环境中，我们可以通过 site 名称为每个关键点分配固定的身份：

```text
kp_02_top_x_positive
kp_03_top_y_positive
kp_04_top_x_negative
kp_05_top_y_negative
```

但是，对于没有纹理和其他方向性特征的真实圆柱体，仅凭视觉信息可能无法区分这些圆周关键点。

例如，将瓶子绕自身中心轴旋转 90°：

- 物体外观可能保持不变。
- 圆周关键点在世界坐标系中的位置发生变化。
- 四个关键点之间的身份可能无法通过视觉确定。

因此，需要区分两个概念。

### 17.1 几何关键点

通过物体局部坐标系定义的固定位置。

它们可以具有明确的编号，并且在仿真中可以精确追踪。

### 17.2 可观测语义关键点

能够通过真实视觉信息稳定识别的位置。

例如：

- 瓶口中心。
- 瓶底中心。
- 马克杯把手中心。
- 带有独特纹理的物体角点。

对于完全轴对称的物体，瓶口中心和瓶底中心通常比人为定义的圆周点身份更加稳定。

如果任务只关心瓶子的中心轴方向，可以使用：

$$
\mathbf{a}
=
\frac{
\mathbf{p}_{top}
-
\mathbf{p}_{bottom}
}{
\|\mathbf{p}_{top}
-
\mathbf{p}_{bottom}\|
}
$$

来描述瓶子的轴向，而不必要求模型恢复不可观测的轴向旋转角度。

对于需要圆周关键点的任务，还可以考虑集合匹配、对称性感知损失或利用额外纹理特征消除歧义。

这些属于后续视觉感知和机器人操作表示的研究内容。

## 18. 实际应用：定义机器人操作目标

Site 还可以用于定义机器人需要到达的目标位置。

例如，在世界坐标系中定义：

```xml
<site name="target"
      type="sphere"
      pos="0.4 0.2 0.8"
      size="0.02"
      rgba="0 1 0 0.5"/>
```

同时，在机器人末端定义：

```xml
<site name="ee_site"
      pos="0 0 -0.1"
      size="0.01"
      rgba="1 0 0 1"/>
```

那么机器人到达目标位置的误差可以表示为：

$$
\mathbf{e}
=
\mathbf{p}_{target}^{W}
-
\mathbf{p}_{ee}^{W}
$$

位置误差的大小为：

$$
d
=
\|\mathbf{e}\|_2
$$

可以进一步定义一个简单的任务成功条件：

$$
d<\epsilon
$$

例如：

$$
\epsilon=0.01\ \mathrm{m}
$$

表示当末端执行器距离目标点小于 1 cm 时，认为位置到达任务成功。

这只是位置到达任务的示例判据。

对于抓取、插入和装配等任务，通常还需要考虑朝向、接触状态以及其他几何约束。

在后续强化学习中，也可以使用 site 之间的距离构建奖励函数：

$$
r_t=-\|\mathbf{p}_{target}^{W}
-\mathbf{p}_{ee,t}^{W}\|_2
$$

因此，site 不仅是可视化标记，还可以成为机器人任务定义的一部分。

## 19. 参数实验

### 实验一：修改 Site 的显示尺寸

分别设置：

```xml
size="0.002"
```

```xml
size="0.01"
```

```xml
size="0.03"
```

观察参考点的显示效果。

思考：改变 site 的显示尺寸是否会改变刚体的质量？

### 实验二：隐藏 Site

将某个参考点设置为：

```xml
rgba="1 0 0 0"
```

重新运行仿真，并通过 Python 读取其世界坐标。

验证不可见的 site 是否仍然存在。

### 实验三：验证 Site 不参与碰撞

在长方体外部定义一个较大的 site：

```xml
<site name="large_marker"
      type="sphere"
      pos="0 0 0"
      size="0.3"
      rgba="1 0 0 0.2"/>
```

为长方体添加自由关节。

观察长方体下落时，地面是否会因为这个大型 site 而提前产生碰撞。

### 实验四：验证刚体旋转

分别设置刚体朝向：

```xml
euler="0 0 0"
```

```xml
euler="0 0 90"
```

```xml
euler="0 90 0"
```

计算指定关键点的理论世界坐标，并与 `data.site_xpos` 的结果进行比较。

### 实验五：构建长方体八角点

假设长方体半尺寸为：

$$
(a,b,c)
$$

八个角点可以表示为：

$$
\mathcal{P}
=
\{
(\pm a,\pm b,\pm c)
\}
$$

尝试为八个角点分别定义 site，并保证关键点名称与顺序一致。

### 实验六：验证关键点之间的距离不变

使用瓶子关键点模型。

读取顶部中心与底部中心的世界坐标，计算两点之间的距离：

$$
d_t=
\|\mathbf{p}_{top,t}
-\mathbf{p}_{bottom,t}\|_2
$$

在瓶子发生平移和旋转时，验证该距离是否始终近似为：

$$
d_t=0.15\ \mathrm{m}
$$

这是刚体运动保持点间距离不变的基本性质。

### 实验七：为三连杆机械臂添加 TCP

打开 MJCF-017 中的三连杆运动链模型。

将原来的末端球形 geom 替换为：

```xml
<site name="tcp"
      pos="0.2 0 0"
      size="0.015"
      rgba="1 0.7 0 1"/>
```

观察末端参考点随三个关节运动的变化。

需要注意，删除原有 geom 可能改变最后一个连杆的质量和惯性推断结果，因此替换前后的动力学行为不一定完全相同。

## 20. 常见问题

### Site 会参与碰撞检测吗？

不会参与普通刚体几何体之间的碰撞检测。

如果希望某个空间区域能够阻挡其他物体，应当使用适当的 geom 或约束机制。

### Site 会改变物体质量吗？

不会。

增加、删除或者改变 site 的显示尺寸，不会直接改变所属刚体的质量和惯性。

### Site 可以定义在物体内部吗？

可以。

例如，物体中心、杯口中心和夹爪抓取中心都可能位于没有实体材料的空间位置。

### Site 可以定义在物体外部吗？

可以。

例如，机械臂工具中心点可能位于最后一个连杆外部。

### Site 可以随着物体运动吗？

可以。

只要 site 定义在对应的 body 中，它就会根据所属刚体的运动更新世界位姿。

### Site 可以具有自己的 joint 吗？

不能。

site 不属于独立刚体节点，不能通过添加 joint 获得独立运动自由度。

如果需要一个能够独立运动的参考坐标系，可以将 site 放入具有相应运动机制的 body 中。

### Site 的 size 会改变关键点位置吗？

不会。

对于普通关键点标记，size 改变的是显示形状的尺寸，而参考坐标系的位置仍然由 pos 决定。

不过，某些使用 site 几何区域的传感器或模型机制可能会利用其尺寸。

### Site 可以表示不可见的关键点吗？

可以。

site 的三维坐标不依赖相机是否能够观察到它。

但是，如果需要生成二维关键点数据集，还需要额外计算相机投影和可见性标签。

### Site 可以用于逆运动学吗？

可以作为逆运动学的目标参考坐标系。

通常可以根据 site 的当前位置、目标位置以及相应的雅可比矩阵构建逆运动学算法。

相关 API 将在后续 KIN 模块中学习。

### Site 可以用于传感器吗？

可以。

MuJoCo 中的多种传感器可以引用 site，例如加速度计、陀螺仪、力传感器和触觉传感器等。

site 用于提供安装位置、朝向或相关空间区域。

### Site 可以自动判断抓取是否成功吗？

不能。

site 可以提供任务判断所需要的参考位置和朝向，但抓取成功条件仍然需要通过接触状态、物体位姿、关键点关系或其他任务逻辑定义。

## 21. 本节总结

本节新增的唯一核心标签为：

```xml
<site/>
```

一个完整的参考点定义模板为：

```xml
<site name="reference_point"
      type="sphere"
      pos="0 0 0"
      quat="1 0 0 0"
      size="0.01"
      rgba="1 0 0 1"/>
```

site 的核心空间变换关系为：

$$
\boxed{
\mathbf{p}_S^W
=
\mathbf{R}_B^W\mathbf{p}_S^B
+
\mathbf{t}_B^W
}
$$

至此，我们已经掌握了 MuJoCo 刚体与运动结构建模中的四种核心元素。

| 元素 | 核心作用 |
|---|---|
| body | 定义物理刚体及局部坐标系 |
| geom | 定义物体几何结构 |
| joint | 定义刚体之间的相对运动 |
| site | 定义具有语义的空间参考位姿 |

因此，一个具有操作语义的机器人场景，可以在结构层面抽象为：

$$
\mathcal{M}
=
(\mathcal{B},\mathcal{G},\mathcal{J},\mathcal{S})
$$

其中：

- $\mathcal{B}$：刚体集合。
- $\mathcal{G}$：几何体集合。
- $\mathcal{J}$：关节集合。
- $\mathcal{S}$：空间参考位姿集合。

body、geom 和 joint 主要描述物理世界的结构与运动，而 site 可以进一步为这些物理结构赋予任务相关的空间语义。

## 22. 掌握标准

- [ ] 理解 site 的基本概念。
- [ ] 能够使用 site 定义空间参考点。
- [ ] 能够设置 site 的位置、朝向、尺寸和颜色。
- [ ] 理解 site、geom 和 body 的区别。
- [ ] 理解 site 不参与普通碰撞检测。
- [ ] 理解 site 不贡献刚体质量和惯性。
- [ ] 理解 site 的局部坐标与世界坐标之间的关系。
- [ ] 能够在刚体上定义多个三维关键点。
- [ ] 能够通过 site 可视化参考坐标系。
- [ ] 能够为机械臂定义 TCP。
- [ ] 能够读取 site 的世界位置和朝向。
- [ ] 能够采集物体的三维关键点轨迹。
- [ ] 理解对称物体关键点的可观测性问题。
- [ ] 理解 site 在机器人任务定义中的作用。

## 23. 参考资料

- [MuJoCo XML Reference — site](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site)
- [MuJoCo XML Reference — body](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo API Reference — Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)
- [MuJoCo Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)

## 24. 后续知识

至此，我们已经完成刚体与关节建模阶段的全部基础知识。

接下来，将进入综合实践阶段。

我们将不再引入新的核心 XML 标签，而是将已经掌握的知识进行组合，逐步构建三个经典的机器人动力学与运动学模型：

| 知识编号 | 实践项目 |
|---|---|
| MJCF-P002 | 构建单摆 |
| MJCF-P003 | 构建双摆 |
| MJCF-P004 | 构建双关节机械臂 |

通过这三个实践项目，我们将进一步理解刚体、几何体、关节、阻尼、层级结构以及空间参考点如何共同构成完整的机器人模型。

下一节：MJCF-P002：构建单摆仿真环境（Single Pendulum）。