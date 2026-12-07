# MJCF-032：定义相机（Camera）

<!--
知识资产登记
- 知识编号：MJCF-032
- 知识名称：定义相机
- 英文名称：Camera
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-005、MJCF-008、MJCF-009、MJCF-017
- 核心元素：<camera>
- 核心属性：name、pos、quat、euler、xyaxes、fovy、mode、target
- 核心概念：相机坐标系、相机位姿、视场角、固定相机、跟随相机
- 示例文件：scene.xml、main.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们已经能够构建具有几何结构、纹理、材质和光照的三维仿真场景。

但是，Viewer 中默认的自由观察视角并不等同于场景中实际定义的相机。

例如，我们希望在桌面上方安装一个固定相机，或者在机械臂末端安装一个腕部相机，就需要在 MJCF 中显式定义相机的位置、朝向和视场角。

本节将学习如何使用 Camera 元素完成相机建模。

## 1. 学习目标

- 掌握 camera 元素的基本语法。
- 理解 MuJoCo 相机坐标系。
- 能够设置相机的位置、朝向和视场角。
- 能够创建固定相机和跟随刚体运动的相机。
- 能够在 Viewer 中切换不同的相机视角。

## 2. 基本语法

在 MJCF 中，可以通过 camera 元素定义一个相机。

```xml
<mujoco>

    <worldbody>

        <camera name="top_camera"
                pos="0 0 2"
                quat="1 0 0 0"
                fovy="45"/>

    </worldbody>

</mujoco>
```

常用属性如下：

| 属性 | 含义 |
|---|---|
| name | 相机名称 |
| pos | 相机位置 |
| quat | 使用四元数定义朝向 |
| euler | 使用欧拉角定义朝向 |
| xyaxes | 使用 X、Y 轴方向定义朝向 |
| fovy | 垂直视场角 |
| mode | 相机运动模式 |
| target | 相机跟踪目标 |

Camera 是一种视觉元素，不具有质量、惯性和碰撞属性。

## 3. 理解相机坐标系

MuJoCo 相机采用以下局部坐标系约定：

- X 轴正方向：图像右方。
- Y 轴正方向：图像上方。
- Z 轴负方向：相机观察方向。

也就是说，相机沿着自身坐标系的负 Z 轴观察场景。

当相机的旋转为单位四元数时：

```xml
quat="1 0 0 0"
```

相机坐标系与所属 Body 坐标系的方向一致。

如果相机直接定义在 worldbody 中，那么它将沿世界坐标系的负 Z 轴观察场景。

因此，下面的代码可以直接创建一个俯视相机：

```xml
<camera name="top_camera"
        pos="0 0 2"
        quat="1 0 0 0"/>
```

## 4. 定义相机的位置与朝向

### 4.1 相机位置

通过 pos 属性定义相机的位置。

```xml
<camera name="camera_1"
        pos="0 0 2"/>
```

如果相机直接定义在 worldbody 中，pos 表示世界坐标系下的位置。

如果相机定义在普通 Body 中，pos 表示该 Body 局部坐标系下的位置。

### 4.2 使用欧拉角定义朝向

```xml
<camera name="side_camera"
        pos="0 -2 0.5"
        euler="90 0 0"/>
```

在默认角度单位为 degree 的情况下，相机绕 X 轴旋转 90°。

此时，相机沿世界坐标系的正 Y 轴观察场景。

### 4.3 使用 xyaxes 定义朝向

xyaxes 通过两个三维向量定义相机局部 X 轴和 Y 轴的方向。

```xml
<camera name="side_camera"
        pos="0 -2 0.5"
        xyaxes="1 0 0  0 0 1"/>
```

其中：

```text
1 0 0：相机 X 轴方向
0 0 1：相机 Y 轴方向
```

MuJoCo 会根据这两个向量构建正交坐标系，并确定相机的 Z 轴。

对于上述示例，相机的观察方向同样为世界坐标系的正 Y 轴。

quat、euler 和 xyaxes 是不同的朝向描述方式，同一个相机只需要选择其中一种。

## 5. 定义相机视场角（FOV）

视场角（Field of View）描述相机能够观察到的空间范围。

MuJoCo 使用 fovy 定义透视相机的垂直视场角，单位为度。

```xml
<camera name="camera_1"
        pos="0 0 2"
        fovy="45"/>
```

不同的视场角会产生不同的观察效果。

| fovy | 观察效果 |
|---|---|
| 30° | 观察范围较小 |
| 45° | 中等观察范围 |
| 60° | 观察范围较大 |
| 90° | 广角观察 |

在相机位置保持不变的情况下，fovy 越大，能够观察到的空间范围越大。

对于垂直于相机光轴、距离相机为 d 的平面，其可见区域高度为：

$$
H=2d\tan\left(\frac{\theta}{2}\right)
$$

其中，$\theta$ 为垂直视场角。

例如，当相机距离桌面 1 m，垂直视场角为 60° 时：

$$
H=2\times1\times\tan30^\circ
\approx1.155\ \mathrm{m}
$$

图像的水平视场范围还取决于渲染图像的宽高比。

## 6. 完整示例：构建多相机场景

本节构建一个包含三个几何物体和三个固定相机的简单场景。

### 6.1 工程目录

```text
mjcf_032/
├── scene.xml
└── main.py
```

### 6.2 创建 scene.xml

```xml
<mujoco model="camera_demo">

    <compiler angle="degree"/>

    <worldbody>

        <!-- 光源 -->
        <light pos="0 0 3"
               dir="0 0 -1"
               diffuse="0.6 0.6 0.6"/>

        <!-- 地面 -->
        <geom type="plane"
              size="2 2 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <!-- 红色立方体 -->
        <geom type="box"
              pos="-0.4 0 0.1"
              size="0.1 0.1 0.1"
              rgba="0.8 0.2 0.2 1"/>

        <!-- 绿色球体 -->
        <geom type="sphere"
              pos="0 0 0.1"
              size="0.1"
              rgba="0.2 0.8 0.2 1"/>

        <!-- 蓝色圆柱体 -->
        <geom type="cylinder"
              pos="0.4 0 0.15"
              size="0.1 0.15"
              rgba="0.2 0.4 0.8 1"/>

        <!-- MJCF-032：俯视相机 -->
        <camera name="top_camera"
                pos="0 0 2"
                quat="1 0 0 0"
                fovy="45"/>

        <!-- MJCF-032：正面相机 -->
        <camera name="front_camera"
                pos="0 -2 0.3"
                euler="90 0 0"
                fovy="45"/>

        <!-- MJCF-032：斜视相机 -->
        <camera name="oblique_camera"
                pos="0 -2 2"
                euler="45 0 0"
                fovy="45"/>

    </worldbody>

</mujoco>
```

### 6.3 创建 main.py

```python
import mujoco
import mujoco.viewer

# CORE-002：加载模型
model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-004：启动 Viewer
mujoco.viewer.launch(model, data)
```

运行：

```bash
python main.py
```

### 6.4 切换相机视角

在 Viewer 的 Rendering 设置中找到 Camera 选项，选择不同的固定相机。

分别观察：

- top_camera：俯视场景。
- front_camera：从正面观察场景。
- oblique_camera：从斜上方观察场景。

具体菜单位置可能随 MuJoCo 版本变化。

## 7. 将相机绑定到刚体

除了固定在世界坐标系中的相机，还可以将相机定义在普通 Body 中。

```xml
<body name="end_effector"
      pos="0 0 1">

    <geom type="box"
          size="0.05 0.05 0.02"/>

    <camera name="wrist_camera"
            pos="0 0 -0.03"
            quat="1 0 0 0"
            mode="fixed"
            fovy="60"/>

</body>
```

此时，相机的位置和朝向均相对于 end_effector 的局部坐标系定义。

如果该 Body 通过关节发生运动，相机也会跟随 Body 运动。

需要注意，fixed 表示相机相对于所属 Body 固定，而不是相对于世界坐标系固定。

## 8. 让相机始终朝向指定物体

MuJoCo 支持通过 targetbody 模式，让相机自动朝向指定刚体。

```xml
<worldbody>

    <body name="target_object"
          pos="0 0 0.5">

        <freejoint/>

        <geom type="sphere"
              size="0.1"/>

    </body>

    <camera name="tracking_camera"
            pos="0 -2 1.5"
            mode="targetbody"
            target="target_object"
            fovy="45"/>

</worldbody>
```

当 target_object 的位置发生变化时，相机将自动调整观察方向。

这种方式不需要手动计算相机朝向。

常用相机运动模式如下：

| mode | 含义 |
|---|---|
| fixed | 相对于所属 Body 固定 |
| track | 跟踪所属 Body 的位置，保持初始世界朝向 |
| trackcom | 跟踪所属刚体子树的质心 |
| targetbody | 朝向指定 Body |
| targetbodycom | 朝向指定刚体子树的质心 |

默认模式为 fixed。

## 9. 读取相机参数

MuJoCo 将相机的模型参数保存在 MjModel 中，将当前世界坐标系下的相机位姿保存在 MjData 中。

```python
import mujoco

model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

camera_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_CAMERA,
    "top_camera"
)

print("相机数量：", model.ncam)

print("局部位置：", model.cam_pos[camera_id])

print("垂直视场角：", model.cam_fovy[camera_id])

print("世界位置：", data.cam_xpos[camera_id])

print(
    "世界旋转矩阵：",
    data.cam_xmat[camera_id].reshape(3, 3)
)
```

常用属性如下：

| 属性 | 含义 |
|---|---|
| model.ncam | 相机数量 |
| model.cam_pos | 相机局部位置 |
| model.cam_quat | 相机局部旋转 |
| model.cam_fovy | 相机垂直视场角 |
| data.cam_xpos | 相机当前世界位置 |
| data.cam_xmat | 相机当前世界旋转矩阵 |

这里的 mj_forward 用于更新当前状态对应的派生数据，其具体原理将在后续状态管理模块中学习。

## 10. 动手实验

### 实验一：改变相机高度

将 top_camera 的位置分别修改为：

```xml
pos="0 0 1"
```

```xml
pos="0 0 2"
```

```xml
pos="0 0 3"
```

观察相机高度对观察范围的影响。

### 实验二：改变视场角

保持相机位置不变，分别设置：

```xml
fovy="30"
```

```xml
fovy="60"
```

```xml
fovy="90"
```

比较不同视场角下的观察效果。

### 实验三：改变相机朝向

将 oblique_camera 的朝向分别修改为：

```xml
euler="30 0 0"
```

```xml
euler="45 0 0"
```

```xml
euler="60 0 0"
```

观察相机的观察方向如何变化。

### 实验四：创建自己的相机

尝试在场景中增加一个从 X 轴正方向观察物体的相机。

可以使用 euler、quat 或 xyaxes 定义其朝向，也可以通过 targetbody 模式自动确定观察方向。

## 11. 本节总结

本节新增的核心知识为：

```xml
<camera name="camera"
        pos="0 0 2"
        quat="1 0 0 0"
        fovy="45"/>
```

需要记住三个基本概念：

- pos 决定相机在哪里。
- quat、euler 或 xyaxes 决定相机朝向哪里。
- fovy 决定相机能够观察多大的范围。

此外，MuJoCo 相机沿自身坐标系的负 Z 轴观察场景。

本节主要解决相机的建模问题。关于 RGB 图像获取、深度图像获取、相机内外参以及离屏渲染，将在后续传感器模块中单独学习。

## 12. 掌握标准

- [ ] 能够使用 camera 元素定义相机。
- [ ] 理解 MuJoCo 相机坐标系。
- [ ] 能够设置相机的位置和朝向。
- [ ] 能够修改相机的视场角。
- [ ] 能够在 Viewer 中切换相机。
- [ ] 能够将相机绑定到刚体。
- [ ] 能够创建朝向指定物体的相机。
- [ ] 能够读取相机的世界位置和旋转矩阵。

## 13. 参考资料

- [MuJoCo XML Reference — Camera](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-camera)
- [MuJoCo Visualization](https://mujoco.readthedocs.io/en/stable/programming/visualization.html)
- [MuJoCo Python API](https://mujoco.readthedocs.io/en/stable/python.html)

## 14. 后续知识

下一节：MJCF-033：定义全局视觉属性（Visual）。
