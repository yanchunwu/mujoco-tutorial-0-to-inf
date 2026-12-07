# MJCF-031：定义光源（Light）

<!--
知识资产登记
- 知识编号：MJCF-031
- 知识名称：定义光源
- 英文名称：Light
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-005、MJCF-008、MJCF-009、MJCF-030
- 核心元素：<light>
- 核心属性：name、pos、dir、directional、ambient、diffuse、specular
- 扩展属性：attenuation、cutoff、exponent、castshadow、active、mode
- 核心概念：光源、平行光、点光源、聚光灯、光照衰减、阴影、光照随机化
- 示例文件：scene.xml、main.py、inspect_light.py、randomize_light.py
- 预计学习时间：25～35 分钟
- 验证状态：待本地运行验证
-->

在上一节中，我们学习了如何通过 Material 描述物体表面的视觉属性。

但是，物体的最终视觉表现不仅取决于自身材质，还取决于场景中的光照条件。

例如，同一个马克杯放在窗边、办公室或者昏暗的房间中，虽然它的几何结构、纹理和材质没有发生变化，但是相机捕捉到的 RGB 图像可能具有明显差异。

对于机器人视觉学习而言，光照变化也是造成视觉域差异的重要因素之一。

因此，如果希望构建更加真实的机器人仿真环境，或者通过域随机化提高机器人策略的视觉泛化能力，就需要具备独立控制场景光照的能力。

本节将学习如何通过 Light 元素在 MuJoCo 中构建和管理光源。

## 1. 学习目标

- 理解光源在视觉渲染中的作用。
- 掌握 light 元素的基本语法。
- 能够定义光源的位置和方向。
- 理解平行光、点光源和聚光灯之间的区别。
- 掌握环境光、漫反射光和镜面反射光的配置方法。
- 理解光照衰减与阴影。
- 理解 MuJoCo 默认 Headlight 的作用。
- 能够构建近似室内自然光照环境。
- 能够通过 Python 实现简单的光照随机化。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-005 | 定义几何物体的位置 | 定义光源位置 |
| MJCF-008 | 定义几何物体的朝向 | 理解光源方向 |
| MJCF-009 | 创建刚体 | 将光源绑定到刚体 |
| MJCF-017 | 构建刚体层级结构 | 理解光源的坐标变换 |
| MJCF-030 | 定义材质 | 理解光照与材质的相互作用 |

## 3. 光源在视觉渲染中的作用

一个仿真场景的 RGB 图像可以表示为：

$$
I=\mathcal{R}(\mathcal{G},\mathcal{T},\mathcal{M},\mathcal{L},\mathcal{C})
$$

其中：

- $\mathcal{G}$：几何结构。
- $\mathcal{T}$：纹理。
- $\mathcal{M}$：材质。
- $\mathcal{L}$：光照条件。
- $\mathcal{C}$：相机参数。
- $\mathcal{R}$：渲染过程。

在之前的教程中，我们已经学习了前三种信息的建模方法。

本节将重点学习光照条件：

$$
\mathcal{L}
$$

下一节则会学习相机参数：

$$
\mathcal{C}
$$

至此，我们将逐步具备控制整个视觉渲染过程的基础能力。

## 4. light 元素的基本语法

Light 可以定义在 worldbody 中，也可以定义在普通 Body 中。

最简单的光源定义方式为：

```xml
<mujoco>

    <worldbody>

        <light name="main_light"
               pos="0 0 2"
               dir="0 0 -1"/>

    </worldbody>

</mujoco>
```

其中：

| 属性 | 含义 |
|---|---|
| name | 光源名称 |
| pos | 光源的位置 |
| dir | 光源的方向 |

需要注意，Light 是一种视觉元素。

它不会：

- 增加刚体质量。
- 增加刚体惯性。
- 产生碰撞。
- 增加运动自由度。
- 直接改变物理状态转移。

因此，Light 与之前学习的 Site 类似，都可以绑定到刚体上，但是具有不同的功能。

| 元素 | 主要功能 |
|---|---|
| body | 定义刚体及其坐标系 |
| geom | 定义几何结构 |
| site | 定义参考位置与标记点 |
| light | 定义光源 |
| camera | 定义观察场景的相机 |

## 5. 定义光源的位置（Position）

### 5.1 基本语法

```xml
<light name="top_light"
       pos="0 0 2"/>
```

pos 使用三个数值定义光源的位置：

$$
\mathbf{p}_l=(x,y,z)
$$

长度单位通常为米。

如果光源直接定义在 worldbody 中，则 pos 表示世界坐标系下的位置。

例如：

```xml
<light name="light_1"
       pos="0 0 2"/>

<light name="light_2"
       pos="1 0 2"/>

<light name="light_3"
       pos="0 -1 2"/>
```

三个光源分别位于不同的空间位置。

### 5.2 光源位置与物体位置

假设桌面的高度为：

$$
H=0.74\ \mathrm{m}
$$

光源位于：

$$
\mathbf{p}_l=(0,0,2.5)
$$

则光源与桌面中心之间的竖直距离为：

$$
d=2.5-0.74=1.76\ \mathrm{m}
$$

对于局部光源，这个距离可能影响桌面的光照强度和阴影效果。

对于平行光，光照方向不随光源与物体之间的距离改变。

## 6. 定义光源的方向（Direction）

### 6.1 基本语法

```xml
<light name="top_light"
       pos="0 0 2"
       dir="0 0 -1"/>
```

dir 使用一个三维向量定义光线传播的主要方向：

$$
\mathbf{d}_l=(d_x,d_y,d_z)
$$

MuJoCo 会对有效的方向向量进行归一化。

例如：

| dir | 光源方向 |
|---|---|
| 0 0 -1 | 沿 Z 轴负方向 |
| 0 0 1 | 沿 Z 轴正方向 |
| 1 0 0 | 沿 X 轴正方向 |
| -1 0 0 | 沿 X 轴负方向 |
| 0 1 0 | 沿 Y 轴正方向 |
| 1 0 -1 | 向右下方倾斜 |

dir 表示光线传播方向，而不是从物体指向光源的方向。

### 6.2 让光源指向指定位置

假设光源位于：

$$
\mathbf{p}_l=(1,-1,2)
$$

希望它照向桌面中心：

$$
\mathbf{p}_t=(0,0,0.74)
$$

则方向向量可以通过两点相减得到：

$$
\mathbf{d}_l=\mathbf{p}_t-\mathbf{p}_l
$$

代入数值：

$$
\mathbf{d}_l=(-1,1,-1.26)
$$

因此，可以直接定义：

```xml
<light name="table_light"
       pos="1 -1 2"
       dir="-1 1 -1.26"/>
```

### 6.3 使用 Python 计算光源方向

```python
import numpy as np

light_pos = np.array([
    1.0, -1.0, 2.0
])

target_pos = np.array([
    0.0, 0.0, 0.74
])

direction = target_pos - light_pos

direction = (
    direction / np.linalg.norm(direction)
)

print(direction)
```

这种方式非常适合程序化构建光照环境。

例如，当随机改变光源位置时，可以重新计算光源方向，使其始终照向机器人操作区域。

## 7. 光源的类型

从计算机图形学角度，可以将常见光源分为三种：

| 光源类型 | 英文名称 | 典型应用 |
|---|---|---|
| 平行光 | Directional Light | 太阳光、远距离光源 |
| 点光源 | Point Light | 灯泡 |
| 聚光灯 | Spotlight | 台灯、射灯 |

在 MuJoCo 的传统 Light 配置方式中，可以通过 directional、cutoff 和 exponent 等属性实现这些光照效果。

### 7.1 平行光（Directional Light）

平行光可以近似理解为来自无限远处的光源。

场景中的光线具有相同的传播方向。

```xml
<light name="sun_light"
       directional="true"
       pos="0 0 3"
       dir="1 0 -1"
       diffuse="0.7 0.7 0.7"/>
```

其中：

```xml
directional="true"
```

表示使用平行光。

对于理想平行光：

- 光线传播方向相同。
- 不存在由有限光源位置产生的距离衰减。
- 光照方向主要由 dir 决定。

光源位置仍可能与阴影渲染等实现细节有关。

平行光适合近似太阳直射光，但不能完整模拟真实天空光照。

### 7.2 点光源（Point Light）

点光源具有明确的空间位置，并向周围传播光线。

可以通过非平行光与较大的 cutoff 构建近似全方向的点光源。

```xml
<light name="point_light"
       directional="false"
       pos="0 0 2"
       cutoff="180"
       exponent="0"
       attenuation="1 0 0.2"
       diffuse="0.8 0.8 0.8"/>
```

点光源的主要特点是：

- 光线从有限空间位置出发。
- 不同位置的物体具有不同的入射光方向。
- 光照强度可以随距离发生衰减。

### 7.3 聚光灯（Spotlight）

聚光灯将光照限制在特定方向附近的锥形区域内。

```xml
<light name="spot_light"
       directional="false"
       pos="0 0 2"
       dir="0 0 -1"
       cutoff="30"
       exponent="10"
       diffuse="0.8 0.8 0.8"/>
```

其中：

- cutoff 控制光照锥体的截止角。
- exponent 控制光照在锥体中心附近的集中程度。

聚光灯适合近似：

- 台灯。
- 工业检测照明。
- 机器人末端照明。
- 局部桌面照明。

需要注意，本节使用传统 directional 配置方式。较新版本的 MuJoCo 可能还提供显式的光源 type 等扩展属性，应以实际安装版本的 XML Reference 为准。

## 8. 定义光照的颜色与强度

MuJoCo 的 Light 提供三个重要属性：

```xml
ambient="0.1 0.1 0.1"

diffuse="0.7 0.7 0.7"

specular="0.3 0.3 0.3"
```

这三个属性均使用 RGB 三通道数值描述不同光照贡献。

### 8.1 环境光（Ambient）

```xml
<light name="ambient_light"
       ambient="0.2 0.2 0.2"
       diffuse="0 0 0"
       specular="0 0 0"/>
```

Ambient 用于近似环境中的间接光照贡献。

例如，一个没有被主光源直接照亮的物体表面，仍然可以具有一定亮度。

环境光过低可能导致：

- 阴影区域过暗。
- 物体背光面缺乏细节。
- 场景整体对比度过高。

环境光过高则可能导致：

- 物体立体感下降。
- 明暗差异不明显。
- 场景看起来比较平坦。

需要注意，Ambient 并不等于真实的全局光照，也不会计算物体之间的多次光线反射。

### 8.2 漫反射光（Diffuse）

```xml
<light name="diffuse_light"
       diffuse="0.7 0.7 0.7"/>
```

Diffuse 控制光源的漫反射贡献。

根据上一节学习的 Lambert 漫反射模型：

$$
I_d=k_dI_l\max(0,\mathbf{n}^{T}\mathbf{l})
$$

当表面法向量正对光源时，漫反射贡献通常更大。

Diffuse 是控制场景直接照明效果的重要参数。

### 8.3 镜面反射光（Specular）

```xml
<light name="specular_light"
       specular="0.5 0.5 0.5"/>
```

Specular 控制光源对物体镜面高光的贡献。

这里需要区分两个不同的 specular 属性。

| 所属元素 | 属性 | 含义 |
|---|---|---|
| material | specular | 材质对镜面光照的响应强度 |
| light | specular | 光源提供的镜面光照贡献 |

镜面高光可以概念性地表示为：

$$
I_s\propto
k_s^{material}
I_s^{light}
f(\mathbf{n},\mathbf{l},\mathbf{v})
$$

因此，即使材质的 specular 很高，如果光源的 specular 为零，也不会产生来自该光源的镜面高光贡献。

### 8.4 常用光照参数

| 属性 | 主要作用 |
|---|---|
| ambient | 提供简化的环境光照贡献 |
| diffuse | 控制物体表面的直接漫反射照明 |
| specular | 控制光源产生的镜面高光 |

这三个参数可以独立调整。

## 9. 定义不同颜色的光源

由于 ambient、diffuse 和 specular 都使用 RGB 三通道表示，因此我们可以定义具有不同颜色的光源。

### 9.1 中性白光

```xml
<light name="white_light"
       diffuse="0.7 0.7 0.7"/>
```

### 9.2 暖色光

```xml
<light name="warm_light"
       diffuse="0.8 0.65 0.45"/>
```

### 9.3 冷色光

```xml
<light name="cool_light"
       diffuse="0.5 0.65 0.8"/>
```

### 9.4 红色光

```xml
<light name="red_light"
       diffuse="0.8 0 0"/>
```

光源颜色与物体材质颜色共同影响最终的视觉表现。

例如，一个蓝色物体在红色光照条件下可能显得非常暗。

可以通过简化的逐通道乘法理解这种关系：

$$
\mathbf{C}_{out}
\propto
\mathbf{C}_{material}
\odot
\mathbf{C}_{light}
$$

其中，$\odot$ 表示逐元素乘法。

这只是用于理解颜色交互的简化模型，不包含完整的光照与颜色管理过程。

## 10. 定义光照衰减（Attenuation）

### 10.1 为什么需要光照衰减

在真实世界中，局部光源的照明强度通常会随着距离增加而减弱。

例如，距离台灯较近的桌面区域通常更加明亮，而距离较远的区域相对较暗。

MuJoCo 可以通过 attenuation 属性控制这种距离相关的光照变化。

### 10.2 基本语法

```xml
<light name="local_light"
       directional="false"
       pos="0 0 2"
       attenuation="1 0 0.2"/>
```

attenuation 包含三个系数：

$$
(k_c,k_l,k_q)
$$

分别表示：

- 常数衰减系数。
- 线性衰减系数。
- 二次衰减系数。

传统光照衰减函数可以表示为：

$$
A(d)=
\frac{1}
{k_c+k_ld+k_qd^2}
$$

其中，$d$ 表示光源与被照射位置之间的距离。

### 10.3 不使用距离衰减

```xml
attenuation="1 0 0"
```

此时：

$$
A(d)=1
$$

光照不会因为距离增加而通过该衰减函数减弱。

### 10.4 线性衰减

```xml
attenuation="1 0.5 0"
```

此时：

$$
A(d)=\frac{1}{1+0.5d}
$$

### 10.5 二次衰减

```xml
attenuation="1 0 0.5"
```

此时：

$$
A(d)=\frac{1}{1+0.5d^2}
$$

不同距离下的衰减结果如下：

| 距离 | 无衰减 | 线性衰减 | 二次衰减 |
|---|---:|---:|---:|
| 0 m | 1.000 | 1.000 | 1.000 |
| 1 m | 1.000 | 0.667 | 0.667 |
| 2 m | 1.000 | 0.500 | 0.333 |
| 3 m | 1.000 | 0.400 | 0.182 |
| 4 m | 1.000 | 0.333 | 0.111 |

二次衰减通常能够更明显地表现远距离光照减弱的效果。

需要注意，这些系数主要用于渲染控制，并不是以真实流明或者照度为单位的光源标定参数。

## 11. 定义聚光灯的照明范围

### 11.1 Cutoff

```xml
<light name="spot_light"
       directional="false"
       pos="0 0 2"
       dir="0 0 -1"
       cutoff="30"/>
```

cutoff 用于定义聚光灯照明锥体的半角，单位为度。

假设光源垂直照向一个水平桌面，光源与桌面的高度差为：

$$
h
$$

聚光灯的截止半角为：

$$
\theta
$$

则理想几何条件下，照明区域的半径为：

$$
r=h\tan\theta
$$

照明区域的直径为：

$$
D=2h\tan\theta
$$

例如，光源距离桌面 1 m：

| Cutoff | 理想照明半径 | 理想照明直径 |
|---|---:|---:|
| 15° | 0.268 m | 0.536 m |
| 30° | 0.577 m | 1.155 m |
| 45° | 1.000 m | 2.000 m |
| 60° | 1.732 m | 3.464 m |

上述计算适用于光源垂直照向水平平面且半角小于 90° 的情况。

### 11.2 Exponent

```xml
exponent="10"
```

exponent 控制聚光灯内部光照的集中程度。

可以使用以下简化函数理解：

$$
S(\phi)=\cos^n\phi
$$

其中：

- $\phi$ 表示当前位置方向与光源中心方向之间的夹角。
- $n$ 表示 exponent。

在照明锥体内部：

- exponent 较小，光照分布相对均匀。
- exponent 较大，光照更加集中在中心区域。

在截止角之外，聚光灯的直接照明贡献被截断。

### 11.3 Cutoff 与 Exponent 的区别

| 属性 | 作用 |
|---|---|
| cutoff | 控制光照覆盖范围 |
| exponent | 控制覆盖范围内部的光照分布 |
| attenuation | 控制距离相关的光照衰减 |

这三个参数分别描述光照的空间范围、方向分布和距离分布。

## 12. 定义阴影（Shadow）

### 12.1 基本语法

```xml
<light name="main_light"
       pos="0 0 2"
       dir="0 0 -1"
       castshadow="true"/>
```

castshadow 用于控制该光源是否参与阴影生成。

如果设置：

```xml
castshadow="false"
```

则该光源不产生对应的阴影效果。

### 12.2 阴影的作用

阴影能够提供重要的视觉几何信息。

例如：

- 判断物体是否与桌面接触。
- 判断物体与桌面之间的相对高度。
- 感知物体的空间形状。
- 感知物体与光源之间的位置关系。

对于机器人视觉模型而言，阴影既可能提供有用的几何线索，也可能成为视觉泛化中的干扰因素。

### 12.3 阴影质量

MuJoCo 原生渲染器主要使用实时阴影渲染技术。

阴影质量不仅取决于 Light，还取决于全局视觉配置。

例如：

```xml
<visual>

    <quality shadowsize="4096"/>

</visual>
```

提高 shadowsize 可以增加阴影贴图的分辨率，但也可能增加渲染开销。

关于 visual 元素，将在 MJCF-033 中详细学习。

### 12.4 阴影与真实光照的差异

真实室内环境中的阴影通常受到以下因素影响：

- 光源的实际面积。
- 多个光源。
- 墙壁和地面的间接反射。
- 环境光照。
- 光线遮挡关系。

MuJoCo 的传统实时光照不能完整模拟这些现象。

增加环境光或者辅助光源可以减弱阴影区域的明暗反差，但不等于真实模拟面积光源产生的柔和半影。

## 13. 理解默认 Headlight

这是使用 MuJoCo 进行光照实验时非常容易忽略的一个知识点。

即使没有在 MJCF 中显式定义 Light，Viewer 中的物体通常仍然可以被正常观察。

这是因为 MuJoCo 提供了默认的 Headlight。

Headlight 可以理解为一个跟随观察相机的照明光源。

当我们旋转 Viewer 的观察视角时，Headlight 也会随观察方向变化。

### 13.1 关闭默认 Headlight

```xml
<visual>

    <headlight active="0"/>

</visual>
```

关闭之后，场景将主要依赖我们显式定义的光源进行照明。

### 13.2 修改 Headlight 属性

```xml
<visual>

    <headlight active="1"
               ambient="0.1 0.1 0.1"
               diffuse="0.3 0.3 0.3"
               specular="0.1 0.1 0.1"/>

</visual>
```

### 13.3 为什么需要关闭 Headlight

假设我们希望研究固定光照条件下的跨视角视觉一致性。

如果 Headlight 处于开启状态，那么改变观察相机时，不仅相机视角发生了变化，场景的照明条件也可能发生变化。

此时：

$$
I_i=
\mathcal{R}(\mathcal{S},\mathcal{L}_i,\mathcal{C}_i)
$$

其中，光照条件 $\mathcal{L}_i$ 可能与观察相机 $\mathcal{C}_i$ 有关。

而对于严格的固定光照跨视角实验，我们通常希望：

$$
I_i=
\mathcal{R}(\mathcal{S},\mathcal{L},\mathcal{C}_i)
$$

即所有相机共享相同的世界光照条件。

因此，在进行多相机视觉数据生成、跨视角一致性实验以及真实场景光照复现时，建议明确检查 Headlight 的配置。

## 14. 完整实验：构建一个可控光照场景

本节构建一个包含地面、球体、立方体和圆柱体的简单场景。

通过两个光源分别提供主要照明和辅助照明。

### 14.1 工程目录

```text
mjcf_031/
├── scene.xml
├── main.py
├── inspect_light.py
└── randomize_light.py
```

### 14.2 创建 scene.xml

```xml
<mujoco model="light_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <!-- 关闭默认相机光源 -->
    <visual>

        <headlight active="0"/>

        <quality shadowsize="2048"/>

    </visual>

    <!-- MJCF-030：定义材质 -->
    <asset>

        <material name="floor_material"
                  rgba="0.7 0.7 0.7 1"
                  specular="0.05"
                  shininess="0.1"/>

        <material name="object_material"
                  rgba="0.5 0.5 0.5 1"
                  specular="0.6"
                  shininess="0.7"/>

    </asset>

    <worldbody>

        <!-- MJCF-031：主光源 -->
        <light name="key_light"
               directional="true"
               pos="-1 -1 3"
               dir="1 1 -3"
               ambient="0.12 0.12 0.12"
               diffuse="0.65 0.65 0.65"
               specular="0.4 0.4 0.4"
               castshadow="true"/>

        <!-- MJCF-031：辅助光源 -->
        <light name="fill_light"
               directional="true"
               pos="1 1 2"
               dir="-1 -1 -2"
               ambient="0 0 0"
               diffuse="0.2 0.2 0.2"
               specular="0.05 0.05 0.05"
               castshadow="false"/>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              material="floor_material"/>

        <!-- 球体 -->
        <geom name="sphere"
              type="sphere"
              size="0.15"
              pos="-0.4 0 0.15"
              material="object_material"/>

        <!-- 立方体 -->
        <geom name="box"
              type="box"
              size="0.15 0.15 0.15"
              pos="0 0 0.15"
              material="object_material"/>

        <!-- 圆柱体 -->
        <geom name="cylinder"
              type="cylinder"
              size="0.12 0.2"
              pos="0.4 0 0.2"
              material="object_material"/>

    </worldbody>

</mujoco>
```

### 14.3 创建 main.py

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

### 14.4 实验观察

重点观察：

- 三种几何体的明暗分布。
- 球体和圆柱体表面的镜面高光。
- 立方体不同表面的亮度差异。
- 地面上的阴影方向。
- 辅助光源对背光区域的影响。

在这个场景中，所有物体都是静态物体。

因此，观察到的视觉变化主要来自光照和观察视角，而不是物体运动。

## 15. 使用控制变量法研究光照

在第 14 节的场景基础上，可以分别修改单个光照属性，研究其具体作用。

### 15.1 关闭辅助光源

```xml
<light name="fill_light"
       active="false"
       .../>
```

这里的省略号表示保留原有其他属性，不是可以直接运行的 XML 内容。

观察背光区域是否变暗。

### 15.2 降低环境光

将主光源的 ambient 修改为：

```xml
ambient="0 0 0"
```

观察阴影区域与背光面的变化。

### 15.3 关闭镜面光照

将所有光源的 specular 修改为：

```xml
specular="0 0 0"
```

观察物体表面的高光变化。

### 15.4 改变主光源方向

分别设置：

```xml
dir="0 0 -1"
```

```xml
dir="1 0 -1"
```

```xml
dir="-1 0 -1"
```

观察物体的明暗分布与阴影方向。

### 15.5 重新开启 Headlight

```xml
<headlight active="1"/>
```

旋转 Viewer 的观察视角，比较开启和关闭 Headlight 时的视觉表现。

## 16. 构建多光源照明系统

在真实场景建模中，通常不建议只使用一个非常强的顶部光源。

可以将不同光源分配给不同的照明功能。

一种常见的配置方式是三点布光。

### 16.1 主光源（Key Light）

主光源负责提供主要的照明方向和明暗关系。

```xml
<light name="key_light"
       directional="true"
       pos="-1 -1 2.5"
       dir="1 1 -1.76"
       diffuse="0.65 0.65 0.65"
       specular="0.3 0.3 0.3"
       castshadow="true"/>
```

### 16.2 辅助光源（Fill Light）

辅助光源用于减弱主光源产生的明暗反差。

```xml
<light name="fill_light"
       directional="true"
       pos="1 -1 2"
       dir="-1 1 -1.26"
       diffuse="0.2 0.2 0.2"
       specular="0.05 0.05 0.05"
       castshadow="false"/>
```

辅助光源的强度通常低于主光源。

### 16.3 轮廓光源（Rim Light）

轮廓光源用于增强物体与背景之间的视觉区分。

```xml
<light name="rim_light"
       directional="true"
       pos="0 1.5 2"
       dir="0 -1.5 -1.26"
       diffuse="0.15 0.15 0.15"
       specular="0.05 0.05 0.05"
       castshadow="false"/>
```

### 16.4 三点布光的功能划分

| 光源 | 主要功能 | 相对强度 |
|---|---|---|
| Key Light | 建立主要明暗关系 | 较高 |
| Fill Light | 减弱背光区域的明暗反差 | 较低 |
| Rim Light | 增强物体轮廓 | 较低 |

这种布光方式并不是物理仿真的必要条件，而是一种可控的视觉场景设计方法。

对于 Real2Sim 场景，应优先根据真实环境中的光源分布进行配置，而不是强制使用三点布光。

## 17. 实际应用：构建实验室桌面光照

假设我们需要构建一个室内机器人操作平台。

桌面的尺寸为：

$$
1.6\times0.8\times0.74\ \mathrm{m}
$$

其中，世界坐标系原点位于桌面中心正下方的地面。

桌面中心坐标为：

$$
\mathbf{p}_{table}=(0,0,0.74)
$$

希望近似模拟以下照明条件：

- 天花板提供主要照明。
- 窗户方向提供侧面自然光。
- 室内环境具有一定间接光照。
- 桌面不存在过强的镜面高光。

### 17.1 天花板光源

```xml
<light name="ceiling_light"
       directional="false"
       pos="0 0 2.6"
       dir="0 0 -1"
       ambient="0.10 0.10 0.10"
       diffuse="0.45 0.45 0.45"
       specular="0.15 0.15 0.15"
       attenuation="1 0 0.05"
       cutoff="80"
       exponent="0"
       castshadow="true"/>
```

### 17.2 窗户方向光源

假设窗户位于桌面 X 轴负方向。

```xml
<light name="window_light"
       directional="true"
       pos="-2 0 2"
       dir="2 0 -1.26"
       ambient="0.03 0.03 0.03"
       diffuse="0.25 0.27 0.30"
       specular="0.10 0.10 0.10"
       castshadow="false"/>
```

这里使用略偏冷色的光照近似窗户方向的自然光。

### 17.3 室内辅助光源

```xml
<light name="room_fill"
       directional="true"
       pos="1 1 2"
       dir="-1 -1 -1.26"
       ambient="0.05 0.05 0.05"
       diffuse="0.10 0.10 0.10"
       specular="0 0 0"
       castshadow="false"/>
```

### 17.4 光照调试建议

如果渲染结果出现以下问题，可以优先检查对应参数。

| 问题 | 优先检查 |
|---|---|
| 桌面整体过亮 | 多个光源的 diffuse 与 ambient 是否叠加过强 |
| 物体顶部出现强烈白色高光 | Light specular 与 Material specular |
| 阴影区域过暗 | ambient 或辅助光源 |
| 场景缺乏立体感 | ambient 是否过高 |
| 地面阴影锯齿明显 | shadowsize |
| 相机旋转时光照发生变化 | Headlight 是否开启 |
| 物体局部出现颜色偏差 | 光源 RGB 参数 |
| 光照范围过小 | cutoff、exponent 和 attenuation |

这里给出的光照参数是用于搭建室内环境的初始近似值，并不是对真实实验室进行光度测量后的标定结果。

## 18. 将光源绑定到机器人刚体

除了固定在世界坐标系中的光源，我们还可以将 Light 定义在普通 Body 中。

例如，在机械臂末端安装一个照明设备。

```xml
<body name="end_effector">

    <geom type="box"
          size="0.04 0.04 0.02"/>

    <light name="wrist_light"
           mode="fixed"
           directional="false"
           pos="0 0 -0.03"
           dir="0 0 -1"
           cutoff="30"
           exponent="5"
           diffuse="0.5 0.5 0.5"
           castshadow="true"/>

</body>
```

这里的 pos 和 dir 都是相对于所属 Body 的局部坐标系定义的。

当末端执行器发生运动时，光源也会跟随刚体运动。

### 18.1 光源的位置变换

假设光源在 Body 坐标系下的位置为：

$$
{}^B\mathbf{p}_l
$$

Body 在世界坐标系中的旋转矩阵与平移向量分别为：

$$
{}^W\mathbf{R}_B,\quad
{}^W\mathbf{t}_B
$$

则光源在世界坐标系中的位置为：

$$
{}^W\mathbf{p}_l=
{}^W\mathbf{R}_B{}^B\mathbf{p}_l
+
{}^W\mathbf{t}_B
$$

### 18.2 光源的方向变换

光源方向是一个向量，不需要进行平移变换。

因此：

$$
{}^W\mathbf{d}_l=
{}^W\mathbf{R}_B{}^B\mathbf{d}_l
$$

这与之前学习的局部坐标系和世界坐标系之间的变换关系一致。

### 18.3 应用场景

这种方式可以用于：

- 机械臂末端照明。
- 移动机器人车灯。
- 机器人头部照明。
- 工业视觉检测系统。
- 手持照明设备。

## 19. 光源的运动模式（Mode）

Light 还支持不同的空间跟随模式。

| mode | 含义 |
|---|---|
| fixed | 固定在所属 Body 的局部坐标系中 |
| track | 跟踪所属 Body 的位置，保持初始世界朝向 |
| trackcom | 跟踪所属刚体子树的质心 |
| targetbody | 光源方向指向指定 Body |
| targetbodycom | 光源方向指向指定刚体子树的质心 |

例如，可以定义一个始终指向指定物体的光源。

```xml
<light name="tracking_light"
       mode="targetbody"
       target="object"
       directional="false"
       pos="0 0 2"
       cutoff="30"
       diffuse="0.6 0.6 0.6"/>
```

其中，object 必须是场景中已经定义的 Body 名称。

当目标刚体移动时，光源方向可以随目标位置更新。

这些运动模式与后续 Camera 的运动模式具有相似之处。

本节只需要了解其基本用途。

## 20. 读取光源参数

MuJoCo 将编译后的光源参数保存在 MjModel 中。

而光源在当前仿真状态下的世界位置和方向则可以通过 MjData 获取。

创建 inspect_light.py：

```python
import mujoco

model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

data = mujoco.MjData(model)

mujoco.mj_forward(model, data)

print("Number of lights:", model.nlight)

for light_id in range(model.nlight):

    name = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_LIGHT,
        light_id
    )

    print("\nLight:", name)

    print(
        "Local position:",
        model.light_pos[light_id]
    )

    print(
        "Local direction:",
        model.light_dir[light_id]
    )

    print(
        "World position:",
        data.light_xpos[light_id]
    )

    print(
        "World direction:",
        data.light_xdir[light_id]
    )

    print(
        "Ambient:",
        model.light_ambient[light_id]
    )

    print(
        "Diffuse:",
        model.light_diffuse[light_id]
    )

    print(
        "Specular:",
        model.light_specular[light_id]
    )
```

运行：

```bash
python inspect_light.py
```

对于第 14 节的场景，预期输出：

```text
Number of lights: 2
```

### 20.1 常用光源数据属性

| 属性 | 含义 |
|---|---|
| model.nlight | 显式定义的光源数量 |
| model.light_pos | 光源局部位置 |
| model.light_dir | 光源局部方向 |
| model.light_bodyid | 光源所属刚体编号 |
| model.light_ambient | 环境光参数 |
| model.light_diffuse | 漫反射光参数 |
| model.light_specular | 镜面光参数 |
| model.light_attenuation | 距离衰减参数 |
| model.light_cutoff | 聚光灯截止角 |
| model.light_exponent | 聚光灯集中程度 |
| model.light_active | 光源是否启用 |
| model.light_castshadow | 是否生成阴影 |
| data.light_xpos | 光源当前世界位置 |
| data.light_xdir | 光源当前世界方向 |

默认 Headlight 不属于普通的 MJCF Light 资产，因此不计入 model.nlight。

## 21. 在运行过程中修改光源

可以通过 Python 修改部分已编译的光源参数。

例如：

```python
light_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_LIGHT,
    "key_light"
)
```

修改光源位置：

```python
model.light_pos[light_id] = [
    1.0, -1.0, 2.5
]
```

修改光源方向：

```python
model.light_dir[light_id] = [
    0.0, 0.0, -1.0
]
```

修改光照强度：

```python
model.light_diffuse[light_id] = [
    0.4, 0.4, 0.4
]
```

关闭光源：

```python
model.light_active[light_id] = 0
```

重新开启：

```python
model.light_active[light_id] = 1
```

如果修改了光源的位置或者方向，可以调用：

```python
mujoco.mj_forward(model, data)
```

更新相关的派生状态。

如果正在使用 Passive Viewer，应在适当的同步机制下修改共享模型数据，并调用 viewer.sync() 更新可视化。

## 22. 实现光照域随机化（Lighting Domain Randomization）

在机器人视觉学习中，我们通常不希望模型只适应某一种固定的光照环境。

因此，可以在每个训练 Episode 开始时随机改变光照条件。

### 22.1 随机化变量

常见的光照随机化变量包括：

| 随机化变量 | 对应属性 |
|---|---|
| 光源位置 | pos |
| 光源方向 | dir |
| 环境光强度 | ambient |
| 漫反射光强度 | diffuse |
| 镜面光强度 | specular |
| 光源颜色 | RGB |
| 光源是否启用 | active |

在实际训练中，应根据目标部署环境选择合理的随机化范围，而不是无限制地随机改变所有参数。

### 22.2 定义随机化函数

创建 randomize_light.py：

```python
import time
import numpy as np
import mujoco
import mujoco.viewer

rng = np.random.default_rng(42)


def randomize_light(model, light_id):

    # 随机光源位置
    position = np.array([
        rng.uniform(-1.5, 1.5),
        rng.uniform(-1.5, 1.5),
        rng.uniform(1.5, 3.0)
    ])

    # 本实验场景的观察目标
    target = np.array([
        0.0, 0.0, 0.15
    ])

    # 始终照向操作区域
    direction = target - position

    direction /= np.linalg.norm(
        direction
    )

    model.light_pos[light_id] = position

    model.light_dir[light_id] = direction

    # 随机环境光
    ambient = rng.uniform(
        0.05, 0.15
    )

    model.light_ambient[light_id] = [
        ambient, ambient, ambient
    ]

    # 随机主要照明强度
    intensity = rng.uniform(
        0.35, 0.75
    )

    # 轻微的颜色变化
    color = rng.uniform(
        0.85, 1.0, size=3
    )

    model.light_diffuse[light_id] = (
        intensity * color
    )

    # 随机镜面光照
    specular = rng.uniform(
        0.05, 0.35
    )

    model.light_specular[light_id] = [
        specular, specular, specular
    ]


model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

data = mujoco.MjData(model)

light_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_LIGHT,
    "key_light"
)

with mujoco.viewer.launch_passive(
    model, data
) as viewer:

    last_update = float("-inf")

    while viewer.is_running():

        step_start = time.perf_counter()

        # 每两秒改变一次光照
        if step_start - last_update >= 2.0:

            with viewer.lock():

                randomize_light(
                    model,
                    light_id
                )

                mujoco.mj_forward(
                    model,
                    data
                )

            last_update = step_start

        mujoco.mj_step(model, data)

        viewer.sync()

        elapsed = (
            time.perf_counter() - step_start
        )

        remaining = (
            model.opt.timestep - elapsed
        )

        if remaining > 0:

            time.sleep(remaining)
```

运行：

```bash
python randomize_light.py
```

在 macOS 中使用 Passive Viewer 时，通常需要通过 mjpython 启动：

```bash
mjpython randomize_light.py
```

预期可以观察到场景中的光照方向、亮度和颜色周期性发生变化。

需要注意，该函数假设光源直接定义在 worldbody 中，并使用 fixed 模式。

如果光源绑定在运动刚体上，则需要进一步处理局部坐标系与世界坐标系之间的转换。

此外，本实验中的主光源为平行光，因此随机位置主要通过重新计算 dir 来改变照明方向，并不产生局部光源的距离衰减效果。

### 22.3 在强化学习环境中使用

在强化学习中，可以将随机化函数放在环境的 reset 流程中。

```python
def reset_environment():

    mujoco.mj_resetData(
        model,
        data
    )

    randomize_light(
        model,
        light_id
    )

    mujoco.mj_forward(
        model,
        data
    )
```

这样，每个 Episode 都可以具有不同的光照条件。

相比于每一帧随机改变光照，在 Episode 开始时进行随机化通常能够保持单段机器人操作过程中的光照时间一致性。

对于需要模拟动态光照变化的任务，则可以进一步构建连续变化的光照轨迹。

## 23. 光照变化与机器人视觉表示

假设机器人在时刻 t 的物理状态为：

$$
s_t
$$

机器人视觉观测可以表示为：

$$
o_t=
\mathcal{R}(s_t;\theta_m,\theta_l,\theta_c)
$$

其中：

- $\theta_m$：材质参数。
- $\theta_l$：光照参数。
- $\theta_c$：相机参数。

当只改变光照参数时：

$$
\theta_l\sim p(\theta_l)
$$

场景中的物理状态可以保持不变，但是 RGB 观测可能发生变化。

不同观测表示对于光照变化具有不同的敏感性。

| 观测表示 | 对光照变化的敏感性 |
|---|---|
| RGB Image | 直接受到影响 |
| 理想仿真 Depth | 通常不受影响 |
| 理想仿真 Segmentation Mask | 通常不受影响 |
| 三维关键点 | 不受影响 |
| 机器人关节状态 | 不受影响 |

这里假设物体几何、相机、可见性和物理状态均保持一致。

真实深度相机和真实图像分割模型仍然可能受到光照、反射、透明材质以及传感器噪声的影响。

### 23.1 基于机器人 Mask 的动作跟踪

假设我们希望训练一个机器人动作跟踪策略，使机械臂能够跟随示范数据中的机器人构型。

可以定义目标机器人 Mask：

$$
M_t^*
$$

以及仿真机器人当前的 Mask：

$$
M_t
$$

一种简单的视觉跟踪奖励为：

$$
r_t=
\operatorname{IoU}(M_t,M_t^*)
$$

其中：

$$
\operatorname{IoU}(A,B)=
\frac{|A\cap B|}{|A\cup B|}
$$

在理想仿真条件下，只改变光照参数通常不会直接改变机器人几何分割 Mask。

因此，可以利用光照随机化研究 RGB 表示和 Mask 表示在机器人动作跟踪任务中的差异。

### 23.2 推荐对照实验

保持以下变量不变：

- 机器人本体。
- 机器人初始构型。
- 目标动作序列。
- 相机内参与外参。
- 物理环境。

仅改变光照条件。

分别比较：

| 实验 | 观测表示 | 光照条件 |
|---|---|---|
| A | RGB | 固定 |
| B | RGB | 随机 |
| C | Mask | 固定 |
| D | Mask | 随机 |

可以进一步比较：

- 动作跟踪误差。
- 机器人构型误差。
- Mask IoU。
- 未见光照条件下的策略性能。
- 仿真到真实环境的迁移性能。

需要注意，单视角 Mask IoU 并不能唯一确定机器人三维构型。

不同的关节状态可能产生相似的二维投影，遮挡也可能造成奖励歧义。

因此，在后续研究中还需要考虑多视角 Mask、连杆级 Mask、时序信息以及关节空间或三维几何约束。

## 24. MuJoCo 光照系统的局限性

MuJoCo 的原生渲染系统主要服务于实时物理仿真和可视化。

与高质量离线渲染器相比，其传统光照模型具有一定局限性。

| 光照能力 | MuJoCo 传统渲染 | Blender Cycles |
|---|---|---|
| 平行光 | 支持 | 支持 |
| 局部光源 | 支持 | 支持 |
| 聚光灯 | 支持 | 支持 |
| 实时阴影 | 支持 | 支持更复杂的阴影计算 |
| 环境光近似 | 支持 | 支持 |
| 全局光照 | 不完整支持 | 支持 |
| 多次光线反射 | 不完整支持 | 支持 |
| 面积光源柔和阴影 | 能力有限 | 支持 |
| 复杂玻璃折射 | 能力有限 | 支持 |
| 大规模实时物理交互 | 主要优势 | 通常需要结合物理仿真系统 |

对于不同研究目标，可以选择不同的渲染方案。

例如：

- 机器人运动控制：优先使用 MuJoCo 原生渲染。
- 强化学习：优先考虑仿真与渲染效率。
- 理想 Mask 和 Depth 数据生成：通常可以使用 MuJoCo 原生渲染。
- 高真实性 RGB 数据生成：可以考虑外部高质量渲染器。
- 透明物体与复杂光学现象研究：可以考虑支持更完整光线传播的渲染系统。

一种可扩展的机器人仿真架构如下：

```mermaid
flowchart TD
    A[机器人控制输入] --> B[MuJoCo Physics]
    B --> C[机器人与物体状态]
    C --> D[MuJoCo Renderer]
    C --> E[External Renderer]
    F[Light Configuration] --> D
    F --> E
    G[Geometry and Material] --> D
    G --> E
    D --> H[实时 RGB Depth Mask]
    E --> I[高真实性视觉数据]
```

这里的核心思想是将物理状态转移与视觉渲染进行解耦。

## 25. 动手实验

### 实验一：比较不同光源类型

分别构建：

```xml
directional="true"
```

以及：

```xml
directional="false"
```

进一步修改 cutoff 和 exponent。

观察平行光、点光源和聚光灯产生的不同视觉效果。

### 实验二：比较光照衰减

使用局部光源，分别设置：

```xml
attenuation="1 0 0"
```

```xml
attenuation="1 0.5 0"
```

```xml
attenuation="1 0 0.5"
```

改变光源与物体之间的距离，观察亮度变化。

### 实验三：构建不同颜色的光照

分别构建：

- 中性白光。
- 暖色光。
- 冷色光。

保持物体材质不变，观察物体颜色的变化。

### 实验四：研究聚光灯覆盖范围

分别设置：

```xml
cutoff="15"
```

```xml
cutoff="30"
```

```xml
cutoff="60"
```

比较照明区域大小，并尝试通过几何公式计算理论覆盖范围。

### 实验五：研究阴影

分别设置：

```xml
castshadow="true"
```

```xml
castshadow="false"
```

观察阴影对物体空间感知的影响。

### 实验六：研究 Headlight

分别开启和关闭 Headlight。

旋转 Viewer 相机，观察高光与照明方向的变化。

### 实验七：复现真实实验室光照

选择实验室中的一个真实桌面场景。

按照以下顺序进行调整：

1. 确定真实光源的大致位置。
2. 确定主要光照方向。
3. 调整 diffuse。
4. 调整 ambient。
5. 调整 specular。
6. 添加辅助光源。
7. 比较真实图像与仿真图像。

优先保证整体照明方向和亮度分布合理，再进一步调整材质细节。

### 实验八：验证光照随机化

运行 randomize_light.py。

观察光照变化是否会直接改变静态物体的几何结构和位置。

在后续学习 Camera 和 Renderer 后，可以进一步比较不同光照条件下的 RGB、Depth 和 Segmentation Mask。

## 26. 常见问题

### 为什么没有定义 Light，场景仍然是亮的？

因为 MuJoCo 默认提供 Headlight。

可以通过 visual/headlight 将其关闭。

### 为什么桌面光照过亮？

可能是多个光源的 ambient 和 diffuse 叠加过强，也可能是材质镜面高光过强。

建议先关闭 Headlight，再逐个调整场景光源。

### 为什么设置了 Material Specular，却没有明显高光？

需要同时检查 Light 的 specular，以及光源方向、相机视角和材质的 shininess。

### 为什么改变平行光的位置，视觉效果没有明显变化？

因为平行光的直接照明主要由 dir 决定，而不是有限空间位置。

### 为什么阴影看起来很硬？

传统实时阴影渲染不能完整模拟真实面积光源形成的半影。

可以通过辅助光源降低明暗反差，或者使用更复杂的外部渲染器。

### 为什么光源方向没有指向目标物体？

检查 dir 是否按照以下关系计算：

$$
\mathbf{d}=
\mathbf{p}_{target}
-
\mathbf{p}_{light}
$$

同时检查光源和目标位置是否处于同一个坐标系中。

### 为什么物体设置了 Emission，却没有照亮其他物体？

Material 的 emission 主要影响物体自身的视觉亮度，不会自动成为场景光源。

需要额外定义 Light。

### 光照变化是否会影响机器人动力学？

仅改变普通 Light 的视觉参数，不会直接改变机器人动力学。

但是，如果机器人策略依赖 RGB 图像，光照变化可能通过视觉观测影响策略输出，进而间接影响机器人运动。

## 27. 本节总结

本节新增的核心知识为：

```xml
<light name="main_light"
       pos="0 0 2"
       dir="0 0 -1"
       directional="true"
       ambient="0.1 0.1 0.1"
       diffuse="0.6 0.6 0.6"
       specular="0.3 0.3 0.3"
       castshadow="true"/>
```

需要重点掌握以下属性：

| 属性 | 核心作用 |
|---|---|
| pos | 光源位置 |
| dir | 光源方向 |
| directional | 是否使用平行光 |
| ambient | 环境光贡献 |
| diffuse | 漫反射光贡献 |
| specular | 镜面光贡献 |
| attenuation | 距离衰减 |
| cutoff | 聚光灯照明范围 |
| exponent | 聚光灯集中程度 |
| castshadow | 阴影生成 |
| active | 光源启用状态 |
| mode | 光源运动与跟随方式 |

通过本节学习，我们已经能够独立控制场景中的光照条件。

目前已经掌握的视觉建模知识可以组织为：

```mermaid
flowchart TD
    A[Visual Scene] --> B[Geometry]
    A --> C[Texture]
    A --> D[Material]
    A --> E[Light]
    A --> F[Camera]

    B --> G[Primitive]
    B --> H[Mesh]

    D --> I[RGBA]
    D --> J[Specular]
    D --> K[Shininess]

    E --> L[Position]
    E --> M[Direction]
    E --> N[Intensity]
    E --> O[Attenuation]
    E --> P[Shadow]
```

下一步，我们将学习如何通过 Camera 对已经构建的三维场景进行观察。

## 28. 掌握标准

- [ ] 理解光源在视觉渲染中的作用。
- [ ] 能够使用 light 元素定义光源。
- [ ] 能够设置光源位置和方向。
- [ ] 能够计算指向指定目标的光源方向。
- [ ] 理解平行光、点光源和聚光灯的区别。
- [ ] 理解 ambient、diffuse 和 specular。
- [ ] 理解 Material Specular 与 Light Specular 的区别。
- [ ] 能够设置光照衰减。
- [ ] 能够控制聚光灯覆盖范围。
- [ ] 能够控制阴影生成。
- [ ] 理解默认 Headlight 的作用。
- [ ] 能够构建多光源室内照明环境。
- [ ] 能够将光源绑定到机器人刚体。
- [ ] 能够读取光源的世界位置与方向。
- [ ] 能够通过 Python 修改光源参数。
- [ ] 能够实现简单的光照域随机化。
- [ ] 理解光照变化与机器人视觉表示之间的关系。

## 29. 参考资料

- [MuJoCo XML Reference — Light](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-light)
- [MuJoCo XML Reference — Headlight](https://mujoco.readthedocs.io/en/stable/XMLreference.html#visual-headlight)
- [MuJoCo XML Reference — Visual](https://mujoco.readthedocs.io/en/stable/XMLreference.html#visual)
- [MuJoCo Visualization](https://mujoco.readthedocs.io/en/stable/programming/visualization.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)
- [LearnOpenGL — Basic Lighting](https://learnopengl.com/Lighting/Basic-Lighting)
- [LearnOpenGL — Light Casters](https://learnopengl.com/Lighting/Light-casters)

## 30. 后续知识

目前，我们已经能够构建具有几何结构、纹理、材质和光照条件的三维仿真场景。

但是，机器人视觉模型最终接收的并不是完整的三维场景，而是通过特定相机观察得到的视觉信息。

因此，下一节将学习：

- Camera 元素。
- 相机位置与朝向。
- MuJoCo 相机坐标系。
- 相机视场角 FOV。
- 相机内参与外参。
- 固定相机与运动相机。
- 机器人 Wrist Camera。
- 多相机系统。
- 相机标定参数与仿真相机之间的转换。
- 三维点到二维图像的投影关系。

下一节：MJCF-032：定义相机（Camera）。
