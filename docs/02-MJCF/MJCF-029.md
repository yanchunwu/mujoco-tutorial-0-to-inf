# MJCF-029：定义纹理（Texture）

<!--
知识资产登记
- 知识编号：MJCF-029
- 知识名称：定义纹理
- 英文名称：Texture
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-007、MJCF-026、MJCF-027、MJCF-028
- 核心元素：<texture>
- 核心属性：name、type、builtin、file、rgb1、rgb2、width、height
- 复用属性：material、rgba、mesh
- 核心概念：纹理映射、UV 坐标、程序化纹理、图像纹理、天空盒、纹理重复
- 示例文件：scene.xml、main.py、generate_texture.py、assets/checker.png
- 预计学习时间：20～25 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们已经能够通过基本几何体和外部 Mesh 构建具有准确几何结构的仿真场景。

同时，我们也可以通过 rgba 属性为物体指定颜色。

然而，仅仅使用颜色并不能充分描述真实物体的视觉外观。

例如：

- 木质桌面具有木纹。
- 地板具有瓷砖纹理。
- 牛奶盒具有文字和包装图案。
- 机械臂表面可能具有品牌标识。
- 棋盘格标定板具有规则的黑白图案。

这些视觉信息无法仅通过一个 rgba 属性进行描述。

为了进一步提高仿真环境的视觉真实性，我们需要引入纹理（Texture）。

## 1. 学习目标

- 理解颜色与纹理之间的区别。
- 理解纹理映射与 UV 坐标。
- 掌握 texture 元素的基本语法。
- 能够使用 MuJoCo 内置纹理。
- 能够加载外部图像作为纹理。
- 理解 Texture、Material 与 Geom 之间的引用关系。
- 能够调整纹理的重复次数。
- 理解纹理在 Real2Sim 和视觉域随机化中的作用。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-007 | 定义几何物体的颜色 | 理解颜色与纹理的区别 |
| MJCF-026 | 定义外部资产 | 声明纹理资产 |
| MJCF-027 | 导入三维网格模型 | 理解 Mesh 表面的纹理映射 |
| MJCF-028 | 调整三维模型尺度 | 理解几何尺寸与纹理尺度 |

## 3. 什么是纹理

### 3.1 颜色

在 MJCF-007 中，我们使用 rgba 属性定义物体的颜色。

```xml
<geom type="box"
      size="0.2 0.2 0.2"
      rgba="0.6 0.4 0.2 1"/>
```

在不考虑光照的情况下，这个物体表面具有统一的基础颜色。

可以将这种颜色表示为：

$$
\mathbf{C}=(r,g,b,a)
$$

物体表面不同位置共享同一个颜色值。

### 3.2 纹理

纹理可以理解为一张用于描述物体表面视觉信息的图像。

与统一颜色不同，纹理允许物体表面的不同位置具有不同的颜色。

可以将二维纹理表示为一个函数：

$$
\mathcal{T}:[0,1]^2
\rightarrow[0,1]^3
$$

即：

$$
\mathcal{T}(u,v)=(r,g,b)
$$

其中：

- u、v 表示纹理图像中的归一化坐标。
- r、g、b 表示该位置对应的颜色。

因此，颜色可以描述一个物体整体是什么颜色，而纹理可以描述物体表面每个位置是什么颜色。

### 3.3 颜色与纹理的区别

| 对比项目 | RGBA | Texture |
|---|---|---|
| 数据形式 | 四维向量 | 图像数据 |
| 空间变化 | 基础颜色统一 | 不同位置可以不同 |
| 表面图案 | 无法直接表达 | 可以表达 |
| 文字与标识 | 无法直接表达 | 可以表达 |
| 木纹与瓷砖 | 只能近似颜色 | 可以表达细节 |
| 是否改变几何结构 | 否 | 否 |
| 是否直接改变物理属性 | 否 | 否 |

纹理属于视觉建模，而不是物理建模。

## 4. 理解纹理映射

假设我们已经获得了一张木纹图片。

如何将这张二维图片应用到一个三维物体的表面？

这就涉及纹理映射（Texture Mapping）。

### 4.1 UV 坐标

三维模型的几何顶点通常使用 XYZ 坐标表示：

$$
\mathbf{p}=(x,y,z)
$$

而二维纹理图像使用 UV 坐标表示：

$$
\mathbf{t}=(u,v)
$$

通常使用归一化坐标：

$$
u,v\in[0,1]
$$

UV 坐标描述三维物体表面上的某个位置应该从纹理图像的哪个位置获取颜色。

例如：

| UV 坐标 | 含义 |
|---|---|
| (0, 0) | 纹理坐标原点 |
| (1, 0) | U 方向另一端 |
| (0, 1) | V 方向另一端 |
| (1, 1) | 对角位置 |
| (0.5, 0.5) | 纹理中心 |

需要注意，纹理坐标原点与图像文件的像素坐标原点不一定采用相同约定。

### 4.2 从三维表面到二维图像

纹理映射可以表示为：

$$
\phi:\mathcal{S}\rightarrow[0,1]^2
$$

其中，S 表示三维物体的表面。

对于表面上的一个点 p：

$$
(u,v)=\phi(\mathbf{p})
$$

该点对应的纹理颜色为：

$$
\mathbf{C}(\mathbf{p})
=
\mathcal{T}(\phi(\mathbf{p}))
$$

这里得到的是基础纹理颜色，最终渲染颜色还会受到材质、光照等因素的影响。

### 4.3 不同几何体的纹理映射

对于不同类型的几何体，纹理映射方式可能不同。

| 几何体 | 常见映射方式 |
|---|---|
| Plane | 平面映射 |
| Box | 各表面映射或立方体映射 |
| Sphere | 球面映射或立方体映射 |
| Cylinder | 圆柱面映射 |
| Mesh | 自定义 UV 映射或适用的内置映射 |

对于具有复杂外观的 Mesh，通常需要在 Blender 等三维建模软件中完成 UV 展开。

MuJoCo 中具体使用的映射方式还取决于纹理类型和几何体配置。

## 5. texture 元素的基本语法

纹理属于外部资产，因此需要在 asset 元素中进行定义。

```xml
<mujoco>

    <asset>

        <texture name="my_texture"
                 type="2d"
                 builtin="checker"
                 rgb1="1 1 1"
                 rgb2="0 0 0"
                 width="256"
                 height="256"/>

    </asset>

</mujoco>
```

其中：

| 属性 | 含义 |
|---|---|
| name | 纹理资产名称 |
| type | 纹理类型 |
| builtin | 内置纹理生成方式 |
| rgb1 | 第一种颜色 |
| rgb2 | 第二种颜色 |
| width | 生成纹理的像素宽度 |
| height | 生成纹理的像素高度 |
| file | 外部纹理图像路径 |

需要注意：

width 和 height 描述的是纹理图像的像素分辨率，而不是物体在仿真环境中的物理尺寸。

例如：

```xml
width="512"
height="512"
```

表示生成一张 512×512 像素的纹理，而不是创建一个具有特定物理长度的物体。

## 6. Texture、Material 与 Geom 的关系

仅仅定义 texture，并不会使纹理自动出现在物体表面。

MuJoCo 通常通过 material 将纹理与几何体关联起来。

完整的引用关系如下：

```mermaid
flowchart LR
    A[Texture 纹理资产] --> B[Material 材质资产]
    B --> C[Geom 几何体]
    C --> D[场景渲染]
```

### 6.1 定义纹理

```xml
<texture name="checker_texture"
         type="2d"
         builtin="checker"
         rgb1="1 1 1"
         rgb2="0 0 0"
         width="256"
         height="256"/>
```

### 6.2 定义材质

```xml
<material name="checker_material"
          texture="checker_texture"/>
```

这里的 texture 属性引用之前声明的纹理名称。

### 6.3 将材质应用到几何体

```xml
<geom type="plane"
      size="2 2 0.1"
      material="checker_material"/>
```

这里的 material 属性引用之前声明的材质名称。

完整关系为：

```text
checker_texture
        ↓
checker_material
        ↓
plane geom
```

本节只学习 Material 中与纹理绑定直接相关的属性。

材质的反射率、光泽度、镜面反射等属性将在下一节单独学习。

## 7. MuJoCo 支持的纹理类型

texture 的 type 属性主要支持以下三种类型。

| type | 英文名称 | 主要用途 |
|---|---|---|
| 2d | 2D Texture | 平面纹理、具有 UV 坐标的模型 |
| cube | Cube Texture | 立方体映射、三维物体表面 |
| skybox | Skybox Texture | 场景背景与天空盒 |

### 7.1 二维纹理

```xml
<texture name="floor_texture"
         type="2d"
         builtin="checker"
         rgb1="0.8 0.8 0.8"
         rgb2="0.4 0.4 0.4"
         width="256"
         height="256"/>
```

二维纹理适合描述：

- 地面。
- 桌面。
- 标定板。
- 海报。
- 具有 UV 坐标的物体 Mesh。

### 7.2 立方体纹理

```xml
<texture name="object_texture"
         type="cube"
         builtin="checker"
         rgb1="0.8 0.3 0.2"
         rgb2="0.9 0.9 0.9"
         width="128"
         height="128"/>
```

立方体纹理使用六个方向的纹理面进行映射。

可以将其理解为一个由六张图像组成的立方体纹理结构。

它可以用于没有自定义 UV 展开的三维几何体。

### 7.3 天空盒纹理

```xml
<texture type="skybox"
         builtin="gradient"
         rgb1="0.3 0.5 0.8"
         rgb2="0.9 0.9 0.9"
         width="512"
         height="512"/>
```

天空盒用于描述场景外围的视觉背景。

例如：

- 蓝天。
- 渐变背景。
- 室外环境图像。

天空盒不属于普通的碰撞几何体，也不需要通过 material 绑定到某个 geom。

需要注意，天空盒背景本身并不等价于真实的环境光照系统。

## 8. 使用内置纹理

MuJoCo 支持直接生成一些简单纹理，而不需要准备外部图片。

这种方式称为程序化纹理（Procedural Texture）。

builtin 属性主要支持：

| builtin | 含义 |
|---|---|
| flat | 纯色纹理 |
| checker | 棋盘格纹理 |
| gradient | 渐变纹理 |
| none | 不使用内置生成方式 |

### 8.1 纯色纹理

```xml
<texture name="flat_texture"
         type="2d"
         builtin="flat"
         rgb1="0.2 0.5 0.9"
         width="128"
         height="128"/>
```

生成以 rgb1 为基础颜色的纹理。

对于仅需要统一颜色的物体，通常直接使用 rgba 更简单。

### 8.2 棋盘格纹理

```xml
<texture name="checker_texture"
         type="2d"
         builtin="checker"
         rgb1="0.9 0.9 0.9"
         rgb2="0.2 0.2 0.2"
         width="256"
         height="256"/>
```

使用 rgb1 和 rgb2 生成交替排列的棋盘格。

这种纹理常用于：

- 仿真地面。
- 几何结构可视化。
- 检查纹理映射。
- 观察物体运动。
- 构建标定板外观。

### 8.3 渐变纹理

```xml
<texture name="gradient_texture"
         type="2d"
         builtin="gradient"
         rgb1="0.2 0.4 0.8"
         rgb2="0.9 0.9 1.0"
         width="256"
         height="256"/>
```

使用两种颜色生成渐变纹理。

渐变纹理也经常用于天空盒。

## 9. 完整实验：构建具有纹理的仿真场景

### 9.1 工程目录

```text
mjcf_029/
├── scene.xml
├── main.py
├── generate_texture.py
└── assets/
    └── checker.png
```

第一阶段只使用内置纹理，因此暂时不需要创建 checker.png。

### 9.2 创建 scene.xml

```xml
<mujoco model="texture_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <asset>

        <!-- MJCF-029：地面纹理 -->
        <texture name="floor_texture"
                 type="2d"
                 builtin="checker"
                 rgb1="0.8 0.8 0.8"
                 rgb2="0.4 0.4 0.4"
                 width="256"
                 height="256"/>

        <!-- 将纹理绑定到材质 -->
        <material name="floor_material"
                  texture="floor_texture"
                  texrepeat="4 4"
                  texuniform="true"/>

        <!-- MJCF-029：物体纹理 -->
        <texture name="object_texture"
                 type="cube"
                 builtin="checker"
                 rgb1="0.2 0.5 0.9"
                 rgb2="0.9 0.9 0.9"
                 width="128"
                 height="128"/>

        <material name="object_material"
                  texture="object_texture"/>

        <!-- MJCF-029：天空盒 -->
        <texture type="skybox"
                 builtin="gradient"
                 rgb1="0.3 0.5 0.8"
                 rgb2="0.9 0.9 0.9"
                 width="512"
                 height="512"/>

    </asset>

    <worldbody>

        <!-- 带纹理的地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              material="floor_material"/>

        <!-- 仅使用颜色的立方体 -->
        <geom name="plain_box"
              type="box"
              size="0.15 0.15 0.15"
              pos="-0.5 0 0.15"
              rgba="0.2 0.5 0.9 1"/>

        <!-- 使用纹理的立方体 -->
        <geom name="textured_box"
              type="box"
              size="0.15 0.15 0.15"
              pos="0 0 0.15"
              material="object_material"/>

        <!-- 使用纹理的球体 -->
        <geom name="textured_sphere"
              type="sphere"
              size="0.15"
              pos="0.5 0 0.15"
              material="object_material"/>

    </worldbody>

</mujoco>
```

### 9.3 创建 main.py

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

预期可以观察到：

- 具有灰色棋盘格纹理的地面。
- 一个纯蓝色立方体。
- 一个具有蓝白纹理的立方体。
- 一个具有蓝白纹理的球体。
- 一个渐变天空背景。

通过这个实验，可以直观比较统一颜色与纹理之间的区别。

## 10. 控制纹理的重复次数

如果我们只有一张较小的木纹图片，但是希望将它应用到一张很大的桌面上，应该如何处理？

一种方式是将纹理重复排列。

这种操作称为纹理平铺（Texture Tiling）。

### 10.1 texrepeat

MuJoCo 提供了 material 的 texrepeat 属性。

```xml
<material name="floor_material"
          texture="floor_texture"
          texrepeat="4 4"/>
```

其基本语法为：

```xml
texrepeat="repeat_u repeat_v"
```

分别表示两个纹理方向上的重复参数。

例如：

```xml
texrepeat="1 1"
```

```xml
texrepeat="2 2"
```

```xml
texrepeat="4 4"
```

在适用的二维纹理映射下，随着重复次数增加，同一张纹理会在表面出现更多次。

从数学角度，可以将重复映射表示为：

$$
u'=\operatorname{frac}(r_u u)
$$

$$
v'=\operatorname{frac}(r_v v)
$$

其中：

$$
\operatorname{frac}(x)=x-\lfloor x\rfloor
$$

表示取小数部分。

这个公式用于说明纹理重复的基本原理。

### 10.2 texuniform

除了 texrepeat，MuJoCo 还提供：

```xml
texuniform="true"
```

该属性用于控制纹理重复是否采用统一的空间尺度。

对于支持这一行为的几何体，可以将两种方式理解为：

| 设置 | 含义 |
|---|---|
| texuniform="false" | 纹理重复与几何体自身的映射范围相关 |
| texuniform="true" | 纹理重复按照空间长度尺度定义 |

例如，对于平面地面：

```xml
<material name="floor_material"
          texture="floor_texture"
          texrepeat="2 2"
          texuniform="true"/>
```

在统一空间尺度的映射下，texrepeat 可以用于控制每单位长度上的纹理重复密度。

对于具有自定义 UV 坐标的 Mesh，最终效果还需要结合其 UV 映射方式判断。

### 10.3 纹理重复与图像分辨率

以下三个概念需要区分。

| 属性 | 控制对象 |
|---|---|
| width、height | 纹理图像分辨率 |
| texrepeat | 纹理重复密度 |
| geom size | 几何体物理尺寸 |

增加纹理图像分辨率，并不意味着纹理会重复更多次。

增加纹理重复次数，也不会改变几何体的实际尺寸。

## 11. 导入外部图像纹理

除了使用 MuJoCo 内置纹理，还可以将外部图像文件作为纹理资产。

例如：

```xml
<asset>

    <texture name="wood_texture"
             type="2d"
             file="assets/wood.png"/>

    <material name="wood_material"
              texture="wood_texture"/>

</asset>
```

然后将材质应用到物体：

```xml
<geom type="plane"
      size="1 1 0.1"
      material="wood_material"/>
```

这里假设 assets 目录中已经存在 wood.png 文件。

### 11.1 file 属性

```xml
file="assets/wood.png"
```

表示纹理图像文件的路径。

为了保持基础教程的可复现性，本节使用 PNG 图像作为外部纹理。

外部图像的分辨率由图像文件本身决定，不需要再通过 width 和 height 指定内置纹理的生成尺寸。

### 11.2 使用 compiler 管理纹理目录

当工程包含大量纹理文件时，可以统一指定纹理目录。

```xml
<mujoco>

    <compiler texturedir="assets/textures"/>

    <asset>

        <texture name="wood_texture"
                 type="2d"
                 file="wood.png"/>

        <texture name="tile_texture"
                 type="2d"
                 file="tile.png"/>

    </asset>

</mujoco>
```

对应的工程目录为：

```text
project/
├── scene.xml
└── assets/
    └── textures/
        ├── wood.png
        └── tile.png
```

这样可以避免在每个 texture 元素中重复书写完整的相对路径。

compiler 的其他功能将在后续教程中系统学习。

## 12. 使用 Python 生成纹理图像

为了避免依赖外部下载的图片，我们可以直接使用 Python 生成一张棋盘格纹理。

### 12.1 安装 Pillow

```bash
pip install pillow
```

Pillow 是一个常用的 Python 图像处理库。

### 12.2 创建 generate_texture.py

```python
from pathlib import Path

import numpy as np
from PIL import Image

# 纹理分辨率
width = 512
height = 512

# 棋盘格数量
rows = 8
cols = 8

# 创建像素坐标
y, x = np.indices((height, width))

# 计算每个像素所属的格子
row_id = y * rows // height
col_id = x * cols // width

# 交替排列黑白格子
mask = (row_id + col_id) % 2

# 创建 RGB 图像
image = np.zeros(
    (height, width, 3),
    dtype=np.uint8
)

image[mask == 0] = [255, 255, 255]
image[mask == 1] = [0, 0, 0]

# 创建资产目录
Path("assets").mkdir(
    parents=True,
    exist_ok=True
)

# 保存图像
Image.fromarray(image).save(
    "assets/checker.png"
)

print("Texture saved to assets/checker.png")
```

运行：

```bash
python generate_texture.py
```

程序将生成一张具有以下属性的图像：

| 属性 | 数值 |
|---|---|
| 图像宽度 | 512 px |
| 图像高度 | 512 px |
| 棋盘格行数 | 8 |
| 棋盘格列数 | 8 |
| 单个格子尺寸 | 64×64 px |
| 颜色通道 | RGB |

### 12.3 加载生成的纹理

将 scene.xml 中的 floor_texture 替换为：

```xml
<texture name="floor_texture"
         type="2d"
         file="assets/checker.png"/>
```

将对应的材质设置为：

```xml
<material name="floor_material"
          texture="floor_texture"
          texrepeat="1 1"
          texuniform="false"/>
```

重新运行：

```bash
python main.py
```

此时，地面将使用 Python 生成的黑白棋盘格图像。

至此，我们建立了一条完整的纹理生成与使用流程。

```mermaid
flowchart LR
    A[Python 生成图像] --> B[PNG 文件]
    B --> C[Texture 资产]
    C --> D[Material]
    D --> E[Geom]
    E --> F[MuJoCo 渲染]
```

## 13. 实际应用：构建棋盘格标定板

对于机器人视觉研究，我们经常需要使用棋盘格进行相机标定。

现在，我们已经具备构建一个虚拟棋盘格标定板所需的基础知识。

### 13.1 定义标定板尺寸

假设标定板包含：

- 8 行棋盘格。
- 8 列棋盘格。
- 每个格子的边长为 25 mm。

则标定板图案的物理尺寸为：

$$
L_x=8\times0.025=0.2\ \mathrm{m}
$$

$$
L_y=8\times0.025=0.2\ \mathrm{m}
$$

因此，可以使用一个 20 cm × 20 cm 的平面承载纹理。

需要注意，8×8 个格子对应的是 7×7 个内部角点，而不是 8×8 个内部角点。

### 13.2 构建标定板场景

首先运行 generate_texture.py，生成棋盘格图片。

然后创建 calibration_board.xml：

```xml
<mujoco model="calibration_board">

    <asset>

        <texture name="board_texture"
                 type="2d"
                 file="assets/checker.png"/>

        <material name="board_material"
                  texture="board_texture"
                  texrepeat="1 1"
                  texuniform="false"/>

    </asset>

    <worldbody>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              rgba="0.6 0.6 0.6 1"/>

        <body name="calibration_board"
              pos="0 0 0.5">

            <!-- 标定板物理结构 -->
            <geom name="board_base"
                  type="box"
                  size="0.1 0.1 0.005"
                  rgba="0.3 0.3 0.3 1"/>

            <!-- 标定板视觉表面 -->
            <geom name="board_pattern"
                  type="plane"
                  size="0.1 0.1 0.025"
                  pos="0 0 0.0051"
                  material="board_material"
                  contype="0"
                  conaffinity="0"
                  mass="0"/>

        </body>

    </worldbody>

</mujoco>
```

这里复用了 MJCF-025 中视觉体与碰撞体分离的思想。

| 组成部分 | 作用 |
|---|---|
| board_base | 提供有限尺寸的物理几何结构 |
| board_pattern | 提供棋盘格视觉图案 |
| contype="0" | 禁止普通动态碰撞检测 |
| conaffinity="0" | 禁止普通动态碰撞检测 |
| mass="0" | 不贡献推断质量 |

将视觉平面放置在物理板表面上方 0.1 mm，是为了减少两个重合表面产生的深度冲突，即 Z-fighting。

由于 MuJoCo 的 plane 具有无限碰撞平面的特性，因此这里必须将视觉平面的碰撞关闭。

### 13.3 加载标定板

修改 main.py：

```python
model = mujoco.MjModel.from_xml_path(
    "calibration_board.xml"
)
```

运行：

```bash
python main.py
```

预期可以观察到一个固定在空间中的虚拟棋盘格标定板。

### 13.4 定义标定板角点的三维坐标

由于每个棋盘格的物理尺寸已知，我们可以直接计算内部角点的三维坐标。

对于第 i 行、第 j 列内部角点：

$$
x_j=-0.1+0.025j
$$

$$
y_i=-0.1+0.025i
$$

其中：

$$
i,j\in\{1,2,\ldots,7\}
$$

标定板视觉表面的局部高度为：

$$
z=0.0051
$$

可以通过 Python 生成全部角点：

```python
import numpy as np

square_size = 0.025

points = []

for i in range(1, 8):

    for j in range(1, 8):

        x = -0.1 + j * square_size
        y = -0.1 + i * square_size
        z = 0.0051

        points.append([x, y, z])

points = np.array(points)

print(points.shape)
```

预期输出：

```text
(49, 3)
```

这里得到的是标定板局部坐标系下的三维角点。

对于实际的相机标定实验，还需要验证渲染后的纹理覆盖范围、图案方向以及角点检测顺序，确保图像角点与三维角点正确对应。

后续学习 Camera 时，我们可以进一步利用这个场景进行虚拟相机标定实验。

## 14. 为 Mesh 模型添加纹理

对于通过 Blender、CAD 或三维重建获得的物体，我们可能同时拥有：

```text
assets/
├── mug.obj
└── mug_texture.png
```

可以在 MJCF 中分别声明几何资产和纹理资产。

```xml
<asset>

    <!-- MJCF-027：几何资产 -->
    <mesh name="mug_mesh"
          file="assets/mug.obj"
          scale="0.1 0.1 0.1"/>

    <!-- MJCF-029：纹理资产 -->
    <texture name="mug_texture"
             type="2d"
             file="assets/mug_texture.png"/>

    <!-- 材质资产 -->
    <material name="mug_material"
              texture="mug_texture"
              rgba="1 1 1 1"/>

</asset>
```

然后创建视觉几何体：

```xml
<geom name="mug_visual"
      type="mesh"
      mesh="mug_mesh"
      material="mug_material"
      contype="0"
      conaffinity="0"
      mass="0"/>
```

这里的 geom 只是视觉体片段。

如果需要构建能够自由运动并参与物理交互的马克杯，还需要在对应 body 中定义碰撞体和合理的质量、惯性参数。

### 14.1 OBJ 文件中的纹理坐标

一个具有 UV 坐标的 OBJ 文件可能包含：

```obj
v 0.0 0.0 0.0
v 1.0 0.0 0.0
v 1.0 1.0 0.0
v 0.0 1.0 0.0

vt 0.0 0.0
vt 1.0 0.0
vt 1.0 1.0
vt 0.0 1.0

f 1/1 2/2 3/3
f 1/1 3/3 4/4
```

其中：

| OBJ 标记 | 含义 |
|---|---|
| v | 三维顶点坐标 |
| vt | 二维纹理坐标 |
| vn | 法向量 |
| f | 面的索引定义 |

例如：

```obj
f 1/1 2/2 3/3
```

表示一个三角面引用了对应的几何顶点和纹理坐标。

上述 OBJ 片段仅用于说明 UV 数据结构，不是一个完整的封闭三维物体资产。

### 14.2 Mesh 纹理显示异常的原因

如果外部 Mesh 加载成功，但是纹理显示异常，可能是因为：

- OBJ 文件没有正确的 UV 坐标。
- 纹理图片与 UV 展开不匹配。
- 导出过程中丢失了纹理信息。
- Material 没有正确引用 Texture。
- Geom 没有正确引用 Material。
- 图像坐标方向不一致。
- 材质基础颜色对纹理颜色产生了调制。

因此，Mesh 的几何结构正确，并不意味着其纹理映射一定正确。

对于来自 GLB 的模型，转换为 OBJ 时还需要检查 UV、纹理图片以及原始材质是否得到正确导出。

## 15. 纹理与物理属性的关系

纹理只描述视觉外观，不会直接改变物体的物理属性。

例如，下面两个几何体具有完全相同的物理尺寸和质量。

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      mass="0.2"
      friction="0.5 0.005 0.0001"
      material="wood_material"/>
```

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      mass="0.2"
      friction="0.5 0.005 0.0001"
      material="metal_material"/>
```

这里假设两个材质已经在 asset 中声明。

尽管一个物体具有木材外观，另一个物体具有金属外观，但它们的物理参数完全相同。

| 属性 | 是否由 Texture 决定 |
|---|---|
| 几何尺寸 | 否 |
| 质量 | 否 |
| 密度 | 否 |
| 惯性 | 否 |
| 摩擦系数 | 否 |
| 碰撞结构 | 否 |
| 表面图案 | 是 |
| RGB 视觉观测 | 是 |

这意味着，我们可以独立控制物体的视觉外观和物理属性。

例如，可以构建：

- 具有木材外观和金属密度的物体。
- 具有相同物理属性但不同包装图案的物体。
- 具有相同几何结构但不同纹理的物体。

这种解耦能力对于机器人策略学习非常重要。

## 16. 面向机器人学习的纹理随机化

在机器人视觉策略学习中，模型可能会过度依赖训练环境中的特定视觉信息。

例如，一个机器人始终在具有棕色木纹的桌面上学习抓取。

当真实部署时，桌面变为白色或者黑色，策略性能可能下降。

为了降低策略对特定视觉外观的依赖，可以使用纹理随机化（Texture Randomization）。

### 16.1 随机化的基本思想

假设物理状态为：

$$
s_t
$$

视觉纹理参数为：

$$
\theta_{\mathrm{tex}}
$$

相机参数为：

$$
\theta_{\mathrm{cam}}
$$

光照参数为：

$$
\theta_{\mathrm{light}}
$$

则 RGB 观测可以表示为：

$$
o_t^{\mathrm{RGB}}
=
\mathcal{R}
(
s_t,
\theta_{\mathrm{tex}},
\theta_{\mathrm{cam}},
\theta_{\mathrm{light}}
)
$$

其中 R 表示渲染过程。

通过改变纹理参数：

$$
\theta_{\mathrm{tex}}
\sim p(\theta_{\mathrm{tex}})
$$

可以在保持物理状态不变的情况下生成不同的 RGB 观测。

### 16.2 使用 Python 随机生成纹理

```python
import numpy as np

rng = np.random.default_rng(42)

rgb1 = rng.uniform(0.1, 0.9, size=3)
rgb2 = rng.uniform(0.1, 0.9, size=3)

rgb1_string = " ".join(
    f"{v:.3f}" for v in rgb1
)

rgb2_string = " ".join(
    f"{v:.3f}" for v in rgb2
)

texture_xml = f"""
<texture name="random_texture"
         type="2d"
         builtin="checker"
         rgb1="{rgb1_string}"
         rgb2="{rgb2_string}"
         width="256"
         height="256"/>
"""

print(texture_xml)
```

每次采样可以生成具有不同颜色组合的棋盘格纹理。

这里固定随机种子是为了保证整个随机采样序列可以复现。如果希望连续生成不同纹理，可以复用同一个 rng 对象进行多次采样。

### 16.3 纹理随机化与物理随机化

| 随机化类型 | 主要改变内容 |
|---|---|
| Texture Randomization | 表面图案与颜色 |
| Lighting Randomization | 光照与阴影 |
| Camera Randomization | 观测视角 |
| Scale Randomization | 几何尺寸 |
| Mass Randomization | 质量 |
| Friction Randomization | 接触摩擦 |

纹理随机化主要改变观测空间，而质量、摩擦等随机化主要改变物理状态转移过程。

### 16.4 RGB、Depth 与 Mask 的区别

在理想仿真渲染条件下，如果仅改变不透明物体的颜色纹理，而保持几何结构、可见性和相机参数不变：

| 观测类型 | 是否受到纹理变化影响 |
|---|---|
| RGB | 是 |
| 理想几何深度图 | 通常不变 |
| Geom Segmentation Mask | 通常不变 |
| 三维关键点 | 不变 |
| 机器人关节状态 | 不变 |

这说明，同一个物理状态可以对应多种不同的 RGB 观测，但仍然共享相同的几何表示。

```mermaid
flowchart TD
    A[相同物理状态] --> B[纹理 A]
    A --> C[纹理 B]
    A --> D[纹理 C]
    B --> E[RGB 观测 A]
    C --> F[RGB 观测 B]
    D --> G[RGB 观测 C]
    A --> H[共享几何深度]
    A --> I[共享实例 Mask]
    A --> J[共享三维关键点]
```

对于基于几何表示或者机器人 Mask 的策略学习，可以利用这一性质研究模型对视觉外观变化的鲁棒性。

需要注意，真实环境中的深度传感器和 Mask 提取模型仍然可能受到纹理、反光、透明材质和光照条件的影响。

因此，理想仿真中的纹理不变性，并不意味着真实部署时不存在 Sim2Real Gap。

## 17. 读取 MuJoCo 中的纹理数据

MuJoCo 会在模型编译阶段加载纹理数据，并将其保存在 MjModel 中。

例如：

```python
import mujoco

model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

print("Number of textures:", model.ntex)

for texture_id in range(model.ntex):

    name = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_TEXTURE,
        texture_id
    )

    width = model.tex_width[texture_id]
    height = model.tex_height[texture_id]

    print(
        texture_id,
        name,
        width,
        height
    )
```

常用纹理相关数据包括：

| 属性 | 含义 |
|---|---|
| model.ntex | 纹理资产数量 |
| model.tex_width | 纹理存储宽度 |
| model.tex_height | 纹理存储高度 |
| model.tex_type | 纹理类型 |
| model.tex_adr | 纹理数据在缓冲区中的起始位置 |

对于 Cube Texture 和 Skybox Texture，编译后的纹理存储尺寸可能包含多个纹理面，因此不一定与单个纹理面的输入尺寸相同。

如果需要在运行过程中修改纹理数据，还需要考虑 GPU 渲染资源的同步与更新。

这部分内容将在后续渲染与工程化教程中进一步学习。

## 18. 动手实验

### 实验一：修改棋盘格颜色

将：

```xml
rgb1="0.8 0.8 0.8"
rgb2="0.4 0.4 0.4"
```

修改为：

```xml
rgb1="0.9 0.3 0.2"
rgb2="0.2 0.3 0.8"
```

重新运行仿真，观察地面颜色变化。

### 实验二：修改纹理分辨率

分别设置：

```xml
width="32"
height="32"
```

以及：

```xml
width="512"
height="512"
```

比较纹理边缘的显示效果。

同时保持 texrepeat 不变，验证纹理分辨率与重复密度是不同的概念。

### 实验三：修改纹理重复次数

分别设置：

```xml
texrepeat="1 1"
```

```xml
texrepeat="4 4"
```

```xml
texrepeat="8 8"
```

观察地面纹理的变化。

### 实验四：导入真实木纹

准备一张 wood.png 图片。

将其声明为纹理资产：

```xml
<texture name="wood_texture"
         type="2d"
         file="assets/wood.png"/>
```

尝试将木纹应用到之前构建的桌面场景中。

对于桌面 Box，需要检查其二维纹理映射效果是否满足预期；必要时可以使用具有正确 UV 坐标的视觉 Mesh。

### 实验五：改变天空盒

修改天空盒的 rgb1 和 rgb2。

分别构建：

- 蓝色天空背景。
- 灰色室内背景。
- 深色背景。

观察背景变化对场景整体视觉效果的影响。

### 实验六：构建具有纹理的操作物体

选择一个具有 OBJ 和 PNG 纹理文件的物体。

完成：

1. 加载 Mesh。
2. 校准物理尺度。
3. 加载 Texture。
4. 创建 Material。
5. 将 Material 应用到视觉 Geom。
6. 检查纹理映射是否正确。
7. 保留独立的碰撞体与物理属性。

### 实验七：验证视觉与物理属性解耦

创建一个具有自由关节的立方体。

保持以下参数不变：

```xml
size="0.05 0.05 0.05"
mass="0.2"
friction="0.5 0.005 0.0001"
```

分别使用纯色、棋盘格和外部图片纹理。

在相同初始条件下，比较物体的运动轨迹。

如果只改变视觉纹理而不改变物理参数，预期物体的物理运动轨迹保持一致。

## 19. 常见问题

### 为什么定义了 texture，但是物体没有纹理？

对于普通物体纹理，需要建立完整的引用关系：

```text
Texture → Material → Geom
```

仅在 asset 中声明纹理，并不会自动将其应用到物体。

### width 和 height 是否表示纹理的物理尺寸？

不是。

它们用于描述内置纹理图像的像素分辨率。

纹理在物体表面的实际覆盖范围取决于几何结构、纹理映射和材质配置。

### 为什么纹理被拉伸了？

可能是几何体长宽比例与纹理图像比例不一致，也可能是 UV 坐标存在畸变。

可以检查：

- 图像长宽比。
- UV 展开。
- texrepeat。
- texuniform。
- 几何体尺寸。

### 为什么加载 OBJ 后没有自动显示原来的纹理？

OBJ 的几何数据、UV 坐标、MTL 材质文件和纹理图像是不同的数据。

在 MJCF 中，通常需要显式声明 Texture 和 Material，并将其绑定到对应的 Geom。

### 纹理能否改变物体表面的凹凸结构？

普通颜色纹理不能改变真实几何结构。

例如，一张砖墙纹理可以让平面看起来像砖墙，但是机器人接触到的仍然是原来的碰撞几何体。

### 使用金属纹理是否会自动产生金属摩擦属性？

不会。

纹理、材质视觉属性和接触摩擦属性是独立定义的。

### 天空盒是否可以替代光源？

不能。

天空盒主要描述背景外观，场景光照仍然需要通过相应的光照系统定义。

### 纹理分辨率越高越好吗？

不一定。

更高的分辨率能够提供更多视觉细节，但也会增加内存和 GPU 资源占用。

对于大规模并行机器人学习，需要在视觉真实性与计算效率之间进行权衡。

## 20. 本节总结

本节新增的核心知识为：

```xml
<texture name="texture_name"
         type="2d"
         file="assets/texture.png"/>
```

或者使用内置纹理：

```xml
<texture name="texture_name"
         type="2d"
         builtin="checker"
         rgb1="1 1 1"
         rgb2="0 0 0"
         width="256"
         height="256"/>
```

普通纹理的完整使用过程为：

```xml
<asset>

    <texture name="my_texture"
             type="2d"
             file="assets/texture.png"/>

    <material name="my_material"
              texture="my_texture"/>

</asset>

<worldbody>

    <geom type="plane"
          size="1 1 0.1"
          material="my_material"/>

</worldbody>
```

至此，我们已经建立了以下资产建模能力。

| 知识编号 | 核心元素或属性 | 描述内容 |
|---|---|---|
| MJCF-026 | asset | 外部资产管理 |
| MJCF-027 | mesh | 三维几何结构 |
| MJCF-028 | scale | 物理尺度 |
| MJCF-029 | texture | 表面视觉图案 |

一个真实感仿真物体正在逐步从简单的几何体，发展为具有几何结构、物理属性和视觉外观的完整资产。

## 21. 掌握标准

- [ ] 理解颜色与纹理的区别。
- [ ] 理解 XYZ 坐标与 UV 坐标的关系。
- [ ] 掌握 texture 元素的基本语法。
- [ ] 理解 2d、cube 和 skybox 三种纹理类型。
- [ ] 能够创建内置棋盘格纹理。
- [ ] 能够导入外部 PNG 纹理。
- [ ] 理解 Texture、Material 与 Geom 的引用关系。
- [ ] 能够通过 texrepeat 调整纹理重复密度。
- [ ] 能够使用 Python 生成纹理图片。
- [ ] 能够构建虚拟棋盘格标定板。
- [ ] 能够为具有 UV 坐标的 Mesh 添加纹理。
- [ ] 理解纹理与物理属性的独立性。
- [ ] 理解纹理随机化在机器人学习中的作用。

## 22. 参考资料

- [MuJoCo XML Reference — Texture](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-texture)
- [MuJoCo XML Reference — Material](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-material)
- [MuJoCo XML Reference — Mesh](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-mesh)
- [MuJoCo XML Reference — Compiler](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler)
- [MuJoCo Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [Pillow Documentation](https://pillow.readthedocs.io/en/stable/)

## 23. 后续知识

目前，我们已经能够通过纹理描述物体表面的图案。

但是，即使两个物体具有完全相同的颜色和纹理，它们仍然可能呈现出不同的视觉效果。

例如：

- 金属表面具有明显的高光。
- 塑料表面具有一定的光泽。
- 木材表面通常具有较弱的镜面反射。
- 玻璃具有透明属性。
- 某些物体具有自发光效果。

这些视觉特性需要通过材质（Material）进行描述。

接下来，我们将学习：

- Material 的基本语法。
- 材质与颜色的关系。
- emission 自发光属性。
- specular 镜面反射强度。
- shininess 高光锐度。
- reflectance 反射属性。
- 常见物体材质的近似建模。
- 材质与真实感渲染的关系。

下一节：MJCF-030：定义材质（Material）。