# MJCF-033：定义全局视觉属性（Visual）

<!--
知识资产登记
- 知识编号：MJCF-033
- 知识名称：定义全局视觉属性
- 英文名称：Visual
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-001、MJCF-030、MJCF-031、MJCF-032
- 核心元素：<visual>
- 核心子元素：global、quality、headlight、map、scale、rgba
- 核心概念：全局视觉配置、渲染质量、抗锯齿、裁剪平面
- 示例文件：scene.xml、main.py
- 预计学习时间：15～20 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们已经学习了如何定义物体的几何结构、纹理、材质、光源和相机。

但是，在实际使用 MuJoCo 时，我们可能还会遇到以下问题：

- 物体边缘存在明显的锯齿。
- 地面上的阴影不够清晰。
- 场景整体亮度过高。
- 相机靠近物体时，部分几何结构消失。

这些问题除了与具体物体和光源的配置有关，还可能与仿真环境的全局视觉属性有关。

本节将学习如何通过 visual 元素统一管理这些属性。

## 1. 学习目标

- 掌握 visual 元素的基本结构。
- 能够配置离屏渲染缓冲区尺寸。
- 能够调整抗锯齿与阴影质量。
- 能够配置默认相机光源。
- 理解相机的近裁剪平面与远裁剪平面。

## 2. 基本语法

visual 是 mujoco 根元素下的一个顶层元素。

```xml
<mujoco>

    <visual>

        <global offwidth="1280"
                offheight="720"/>

        <quality shadowsize="2048"
                 offsamples="4"/>

        <headlight active="0"/>

    </visual>

    <worldbody>

        <!-- 场景内容 -->

    </worldbody>

</mujoco>
```

visual 包含多个子元素，每个子元素负责不同类型的视觉配置。

| 子元素 | 主要功能 |
|---|---|
| global | 全局渲染与默认观察视角配置 |
| quality | 渲染质量配置 |
| headlight | 默认相机光源配置 |
| map | 裁剪距离、雾效等配置 |
| scale | 辅助可视化元素的尺寸 |
| rgba | 辅助可视化元素的颜色 |

与 geom、light 和 camera 不同，visual 主要负责整个仿真模型的视觉配置，而不是创建具体的场景对象。

## 3. 全局渲染配置（Global）

### 3.1 设置离屏渲染缓冲区尺寸

```xml
<visual>

    <global offwidth="1280"
            offheight="720"/>

</visual>
```

其中：

| 属性 | 含义 |
|---|---|
| offwidth | 离屏渲染缓冲区宽度 |
| offheight | 离屏渲染缓冲区高度 |

单位均为像素。

常见的尺寸配置如下：

| 分辨率 | offwidth | offheight |
|---|---:|---:|
| VGA | 640 | 480 |
| HD | 1280 | 720 |
| Full HD | 1920 | 1080 |

需要注意，offwidth 和 offheight 定义的是离屏渲染缓冲区尺寸，并不会直接改变 Viewer 窗口大小，也不意味着所有输出图像都必须采用该分辨率。

实际输出图像的尺寸可以在创建 Renderer 时进一步指定。

关于离屏渲染，将在后续教程中单独学习。

### 3.2 设置默认自由相机视角

```xml
<visual>

    <global azimuth="135"
            elevation="-25"
            fovy="45"/>

</visual>
```

| 属性 | 含义 |
|---|---|
| azimuth | 默认自由相机的方位角 |
| elevation | 默认自由相机的俯仰角 |
| fovy | 默认自由相机的垂直视场角 |

这些角度的单位为度。

这组参数主要用于配置默认自由观察相机，不会覆盖上一节通过 camera 元素定义的固定相机位姿。

## 4. 渲染质量配置（Quality）

### 4.1 设置抗锯齿

```xml
<visual>

    <quality offsamples="4"/>

</visual>
```

offsamples 用于设置离屏渲染的多重采样抗锯齿（MSAA）采样数。

抗锯齿可以减弱物体边缘的阶梯状现象，使渲染结果更加平滑。

常见配置：

| offsamples | 含义 |
|---|---|
| 0 | 不使用多重采样 |
| 2 | 2 倍多重采样 |
| 4 | 4 倍多重采样 |
| 8 | 8 倍多重采样 |

采样数越高，通常能够获得更平滑的边缘，但也会增加渲染开销。

实际支持的采样数取决于图形硬件和渲染环境。

需要注意，offsamples 针对的是离屏渲染缓冲区，不直接控制 Viewer 窗口的抗锯齿效果。

### 4.2 设置阴影贴图分辨率

```xml
<visual>

    <quality shadowsize="2048"/>

</visual>
```

shadowsize 用于设置阴影贴图的分辨率。

例如：

```xml
shadowsize="1024"
```

表示使用 1024 × 1024 的阴影贴图。

常见配置：

| shadowsize | 特点 |
|---|---|
| 512 | 分辨率较低 |
| 1024 | 基础阴影质量 |
| 2048 | 较高阴影质量 |
| 4096 | 更精细，但开销更大 |

提高阴影贴图分辨率通常能够减弱阴影边缘的锯齿现象。

但是，它不会自动产生真实面积光源形成的柔和阴影。

### 4.3 设置曲面细分质量

```xml
<visual>

    <quality numslices="32"
             numstacks="32"/>

</visual>
```

其中：

- numslices：部分曲面几何体的周向细分数量。
- numstacks：部分曲面几何体的纵向细分数量。

增加细分数量，可以使球体、圆柱体等几何体的渲染表面更加平滑。

这些参数主要影响渲染使用的几何表示，不会改变基本几何体的物理碰撞形状。

## 5. 默认光源配置（Headlight）

在 MJCF-031 中，我们已经学习过 Headlight。

Headlight 是一个跟随观察相机的默认光源。

即使没有显式定义 light 元素，MuJoCo 场景通常也可以被正常观察。

### 5.1 修改默认光源

```xml
<visual>

    <headlight active="1"
               ambient="0.1 0.1 0.1"
               diffuse="0.3 0.3 0.3"
               specular="0.1 0.1 0.1"/>

</visual>
```

### 5.2 关闭默认光源

```xml
<visual>

    <headlight active="0"/>

</visual>
```

如果场景已经通过 light 元素定义了完整的照明系统，可以关闭 Headlight，避免额外的相机光源影响场景亮度。

## 6. 裁剪平面配置（Map）

### 6.1 什么是裁剪平面

相机并不会渲染距离自身任意远或任意近的所有几何结构。

相机的可渲染深度范围受到两个平面的限制：

- Near Plane：近裁剪平面。
- Far Plane：远裁剪平面。

位于近裁剪平面之前或者远裁剪平面之后的几何结构不会被正常渲染。

### 6.2 基本语法

```xml
<visual>

    <map znear="0.01"
         zfar="50"/>

</visual>
```

需要特别注意，MuJoCo 中的 znear 和 zfar 并不是直接以米为单位定义的绝对距离。

实际裁剪距离与模型的空间尺度 extent 有关。

$$
d_{near}=znear\times extent
$$

$$
d_{far}=zfar\times extent
$$

例如，假设模型的 extent 为 2 m：

```xml
<map znear="0.01"
     zfar="50"/>
```

则实际裁剪距离为：

$$
d_{near}=0.02\ \mathrm{m}
$$

$$
d_{far}=100\ \mathrm{m}
$$

### 6.3 设置裁剪距离时的注意事项

如果近裁剪距离过大，相机靠近物体时可能出现几何结构被截断的现象。

但是，近裁剪距离也不宜无限减小。

过大的远近裁剪距离比例可能降低深度缓冲区的有效精度，造成表面闪烁等渲染问题。

因此，应根据场景的实际尺度合理配置裁剪范围。

## 7. 辅助可视化配置

visual 还可以控制关节、坐标轴、接触点等辅助可视化元素的尺寸和颜色。

例如：

```xml
<visual>

    <scale jointlength="0.5"
           jointwidth="0.05"
           contactwidth="0.1"/>

    <rgba joint="0.2 0.6 1 1"
          contactpoint="1 0.3 0.2 1"/>

</visual>
```

其中：

- scale：控制辅助可视化元素的尺寸。
- rgba：控制辅助可视化元素的颜色。

这些尺寸通常使用相对于模型尺度的参数表示，而不是直接使用绝对长度。

需要注意，这些配置不会改变关节的物理尺寸，也不会改变接触力。

对应的辅助可视化功能还需要在 Viewer 中启用才能观察到。

## 8. 完整示例

### 8.1 工程目录

```text
mjcf_033/
├── scene.xml
└── main.py
```

### 8.2 创建 scene.xml

```xml
<mujoco model="visual_demo">

    <!-- MJCF-033：全局视觉配置 -->
    <visual>

        <global offwidth="1280"
                offheight="720"
                azimuth="135"
                elevation="-25"/>

        <quality shadowsize="2048"
                 offsamples="4"
                 numslices="32"
                 numstacks="32"/>

        <headlight active="0"/>

        <map znear="0.01"
             zfar="50"/>

    </visual>

    <worldbody>

        <!-- MJCF-031：定义光源 -->
        <light name="main_light"
               directional="true"
               pos="-1 -1 3"
               dir="1 1 -3"
               ambient="0.2 0.2 0.2"
               diffuse="0.7 0.7 0.7"
               specular="0.2 0.2 0.2"
               castshadow="true"/>

        <!-- 地面 -->
        <geom type="plane"
              size="2 2 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <!-- 球体 -->
        <geom type="sphere"
              pos="-0.4 0 0.15"
              size="0.15"
              rgba="0.2 0.5 0.8 1"/>

        <!-- 立方体 -->
        <geom type="box"
              pos="0 0 0.15"
              size="0.15 0.15 0.15"
              rgba="0.8 0.3 0.2 1"/>

        <!-- 圆柱体 -->
        <geom type="cylinder"
              pos="0.4 0 0.2"
              size="0.12 0.2"
              rgba="0.2 0.7 0.4 1"/>

    </worldbody>

</mujoco>
```

### 8.3 创建 main.py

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

重点观察物体的曲面平滑程度、阴影边缘和默认观察视角。

## 9. 读取全局视觉参数

编译后的 visual 配置保存在 model.vis 中。

```python
print(model.vis.global_.offwidth)

print(model.vis.global_.offheight)

print(model.vis.quality.shadowsize)

print(model.vis.quality.offsamples)

print(model.vis.map.znear)

print(model.vis.map.zfar)
```

其中，global 在 Python 中是保留关键字，因此 MuJoCo Python API 使用 global_ 访问对应的配置结构。

还可以读取模型尺度，并计算实际裁剪距离：

```python
extent = model.stat.extent

near = model.vis.map.znear * extent

far = model.vis.map.zfar * extent

print("Model extent:", extent)
print("Near plane:", near)
print("Far plane:", far)
```

部分渲染资源在渲染上下文创建时完成分配，因此修改 model.vis 中的参数后，不一定能够立即更新所有渲染效果。

初学阶段建议直接修改 XML 文件，然后重新运行程序。

## 10. 动手实验

### 实验一：比较阴影质量

分别设置：

```xml
shadowsize="512"
```

```xml
shadowsize="2048"
```

```xml
shadowsize="4096"
```

重新运行程序，观察地面阴影边缘的变化。

### 实验二：比较曲面细分

首先设置：

```xml
numslices="8"
numstacks="8"
```

然后设置：

```xml
numslices="64"
numstacks="64"
```

观察球体和圆柱体的表面平滑程度。

### 实验三：修改默认观察视角

分别修改 global 中的 azimuth 和 elevation。

观察 Viewer 启动时的默认视角变化。

### 实验四：修改近裁剪平面

分别设置：

```xml
znear="0.01"
```

```xml
znear="0.2"
```

在 Viewer 中逐渐靠近物体，观察几何结构是否出现被截断的现象。

## 11. 本节总结

本节新增的核心知识为：

```xml
<visual>

    <global offwidth="1280"
            offheight="720"/>

    <quality shadowsize="2048"
             offsamples="4"/>

    <headlight active="0"/>

    <map znear="0.01"
         zfar="50"/>

</visual>
```

需要重点区分以下四种元素：

| 元素 | 作用 |
|---|---|
| material | 定义物体表面材质 |
| light | 定义场景光源 |
| camera | 定义相机 |
| visual | 定义全局视觉与渲染配置 |

这些元素共同构成了 MuJoCo 场景的视觉建模基础。

## 12. 掌握标准

- [ ] 能够使用 visual 元素定义全局视觉属性。
- [ ] 理解离屏渲染缓冲区尺寸。
- [ ] 理解抗锯齿与阴影贴图分辨率。
- [ ] 能够调整曲面细分质量。
- [ ] 能够开启或关闭 Headlight。
- [ ] 理解近裁剪平面和远裁剪平面。
- [ ] 能够读取 model.vis 中的视觉配置。

## 13. 参考资料

- [MuJoCo XML Reference — Visual](https://mujoco.readthedocs.io/en/stable/XMLreference.html#visual)
- [MuJoCo Visualization](https://mujoco.readthedocs.io/en/stable/programming/visualization.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 14. 后续知识

至此，我们已经完成了外部资产与视觉建模部分的全部原子知识学习。

下一节将通过一个综合实践，将几何结构、外部资产、物理属性、材质、光源、相机和全局视觉配置组合起来，构建一个完整的桌面操作场景。

下一节：MJCF-P006：构建真实桌面操作场景。
