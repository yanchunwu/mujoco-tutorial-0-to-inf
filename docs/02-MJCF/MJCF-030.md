# MJCF-030：定义材质（Material）

<!--
知识资产登记
- 知识编号：MJCF-030
- 知识名称：定义材质
- 英文名称：Material
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-007、MJCF-025、MJCF-026、MJCF-029
- 核心元素：<material>
- 核心属性：name、rgba、texture、emission、specular、shininess、reflectance
- 复用属性：texrepeat、texuniform
- 核心概念：视觉材质、漫反射、镜面反射、高光、自发光、透明度
- 示例文件：scene.xml、main.py、inspect_material.py
- 预计学习时间：20～25 分钟
- 验证状态：待本地运行验证
-->

在之前的教程中，我们已经能够通过 Mesh 描述物体的三维几何结构，并通过 Texture 描述物体表面的视觉图案。

但是，真实物体的视觉外观不仅取决于几何结构、颜色和纹理，还取决于物体表面与光线之间的相互作用。

例如，即使一个塑料球和一个金属球具有完全相同的几何结构和基础颜色，它们在光照条件下仍然可能呈现出不同的视觉效果。

金属表面通常具有明显的高光，木材表面的反射相对柔和，玻璃具有透明属性，而某些电子设备的屏幕具有自发光效果。

为了描述这些视觉特性，我们需要引入材质（Material）。

通过本节学习，我们将进一步完善 MuJoCo 中物体的视觉外观建模能力。

## 1. 学习目标

- 理解 Geometry、Texture 和 Material 之间的区别。
- 掌握 material 元素的基本语法。
- 理解漫反射与镜面反射。
- 掌握 specular 和 shininess 属性。
- 掌握 emission 和 reflectance 属性。
- 能够构建塑料、木材、金属和玻璃等近似视觉材质。
- 理解视觉材质与物理属性之间的独立性。
- 理解 MuJoCo 原生渲染器在真实感材质建模方面的局限性。

## 2. 前置知识

| 知识编号 | 知识名称 | 本节用途 |
|---|---|---|
| MJCF-007 | 定义几何物体的颜色 | 设置材质基础颜色 |
| MJCF-023 | 定义物体的摩擦属性 | 区分视觉材质与物理材质 |
| MJCF-025 | 分离视觉体与碰撞体 | 独立构建视觉外观 |
| MJCF-026 | 定义外部资产 | 声明材质资产 |
| MJCF-029 | 定义纹理 | 将纹理绑定到材质 |

## 3. 什么是材质

### 3.1 Geometry、Texture 与 Material

目前，我们已经学习了三种用于描述物体视觉外观的信息。

| 信息 | 英文名称 | 描述内容 |
|---|---|---|
| 几何结构 | Geometry | 物体的形状 |
| 纹理 | Texture | 物体表面的图案 |
| 材质 | Material | 物体表面如何呈现颜色以及响应光照 |

例如，对于一个木质桌面：

- Geometry 描述桌面的长度、宽度和厚度。
- Texture 描述桌面上的木纹图案。
- Material 描述桌面的基础颜色、光泽和反射特性。

一个物体的视觉外观可以概念性地表示为：

$$
\mathcal{A}=(\mathcal{G},\mathcal{T},\mathcal{M})
$$

其中：

- $\mathcal{G}$ 表示几何结构。
- $\mathcal{T}$ 表示纹理。
- $\mathcal{M}$ 表示材质。

最终的图像还需要结合光照与相机参数进行渲染。

$$
I=\mathcal{R}(\mathcal{G},\mathcal{T},\mathcal{M},\mathcal{L},\mathcal{C})
$$

其中：

- $\mathcal{L}$ 表示光照条件。
- $\mathcal{C}$ 表示相机参数。
- $\mathcal{R}$ 表示渲染过程。

### 3.2 为什么不能只使用 RGBA

假设我们创建两个具有相同颜色的球体：

```xml
<geom type="sphere"
      size="0.1"
      rgba="0.5 0.5 0.5 1"/>
```

虽然我们可以改变它们的基础颜色，但是仅使用 rgba 无法独立控制：

- 高光强度。
- 高光集中程度。
- 自发光效果。
- 特定表面的反射效果。

Material 提供了更加完整的视觉属性描述方式。

## 4. 理解光线与物体表面的相互作用

在学习 Material 的具体属性之前，需要先理解几个基本的计算机图形学概念。

### 4.1 环境光（Ambient）

环境光是一种对间接光照进行简化的表示方式。

即使物体没有被某个光源直接照射，也可能因为周围环境中的光线反射而具有一定亮度。

传统实时渲染器通常使用环境光项近似这种效果。

### 4.2 漫反射（Diffuse Reflection）

当光线照射到物体表面时，一部分光线会向多个方向散射。

对于理想 Lambert 漫反射模型，光照强度可以表示为：

$$
I_d=k_dI_l\max(0,\mathbf{n}^{T}\mathbf{l})
$$

其中：

- $k_d$ 表示漫反射系数。
- $I_l$ 表示入射光强度。
- $\mathbf{n}$ 表示表面单位法向量。
- $\mathbf{l}$ 表示指向光源的单位向量。

如果表面法向量正对光源，漫反射贡献通常更大。

如果光线以较大的倾斜角度照射表面，漫反射贡献通常更小。

理想漫反射的亮度不直接依赖观察方向。

### 4.3 镜面反射（Specular Reflection）

镜面反射描述光线在特定方向上形成的集中反射。

例如：

- 金属表面的亮点。
- 塑料球上的白色高光。
- 抛光桌面上的光泽。

传统 Phong 光照模型使用以下形式描述镜面反射：

$$
I_s=k_sI_l
\max(0,\mathbf{r}^{T}\mathbf{v})^{n}
$$

其中：

- $k_s$ 表示镜面反射强度。
- $\mathbf{r}$ 表示理想反射方向。
- $\mathbf{v}$ 表示观察方向。
- $n$ 表示控制高光集中程度的指数。

当观察方向接近理想反射方向时，镜面反射贡献较大。

因此，同一个物体从不同视角观察时，高光的位置和亮度可能发生变化。

### 4.4 自发光（Emission）

某些物体的表面可以呈现出类似自身发光的视觉效果。

例如：

- LED 指示灯。
- 显示屏。
- 发光按钮。
- 机器人状态指示器。

在传统局部光照模型中，可以通过一个独立的自发光项描述这种效果。

$$
I_e=k_eC
$$

其中：

- $k_e$ 表示自发光强度。
- $C$ 表示基础颜色。

需要注意，MuJoCo 中的 emission 主要影响物体自身的渲染亮度，并不会自动创建一个能够照亮周围物体的光源。

### 4.5 简化光照模型

上述几种光照贡献可以概念性地组合为：

$$
I=I_a+I_d+I_s+I_e
$$

这里的公式用于帮助理解传统实时渲染中的材质属性，并不是对 MuJoCo 渲染器内部实现的逐项精确描述。

## 5. material 元素的基本语法

Material 属于 asset 的一种子元素。

```xml
<mujoco>

    <asset>

        <material name="my_material"
                  rgba="0.5 0.5 0.5 1"
                  emission="0"
                  specular="0.5"
                  shininess="0.5"
                  reflectance="0"/>

    </asset>

</mujoco>
```

然后通过 geom 的 material 属性引用材质：

```xml
<worldbody>

    <geom type="sphere"
          size="0.1"
          material="my_material"/>

</worldbody>
```

常用属性如下：

| 属性 | 默认值 | 含义 |
|---|---|---|
| name | — | 材质资产名称 |
| rgba | 1 1 1 1 | 基础颜色与透明度 |
| texture | — | 引用纹理资产 |
| emission | 0 | 自发光强度 |
| specular | 0.5 | 镜面高光强度 |
| shininess | 0.5 | 高光集中程度 |
| reflectance | 0 | 特定表面的反射属性 |
| texrepeat | 1 1 | 纹理重复参数 |
| texuniform | false | 是否采用统一空间纹理尺度 |

其中，emission、specular、shininess 和 reflectance 通常使用 0～1 范围内的数值。

## 6. 定义材质的基础颜色

### 6.1 rgba

Material 中的 rgba 与之前学习的 Geom rgba 具有相同的基本数据形式。

```xml
<material name="blue_material"
          rgba="0.2 0.5 0.9 1"/>
```

然后可以将该材质应用到多个几何体：

```xml
<geom type="sphere"
      size="0.1"
      pos="-0.3 0 0.1"
      material="blue_material"/>

<geom type="box"
      size="0.1 0.1 0.1"
      pos="0.3 0 0.1"
      material="blue_material"/>
```

这两个几何体具有不同的几何结构，但是共享同一个材质资产。

这种方式能够提高材质的复用性。

### 6.2 Material 与 Geom 的颜色优先级

假设我们定义：

```xml
<material name="blue_material"
          rgba="0 0 1 1"/>
```

然后创建：

```xml
<geom type="sphere"
      size="0.1"
      material="blue_material"
      rgba="1 0 0 1"/>
```

当 geom 的 rgba 不等于其默认值时，它会覆盖材质中的基础颜色设置。

但是，材质中的其他视觉属性，例如 specular 和 shininess，仍然可以发挥作用。

因此，在实际工程中，如果希望统一管理物体的视觉外观，建议：

- 在 material 中集中定义颜色与其他视觉属性。
- 在 geom 中引用 material。
- 避免无意中通过 geom 的 rgba 覆盖材质颜色。

## 7. 定义镜面反射强度（Specular）

### 7.1 基本语法

```xml
<material name="material_a"
          specular="0.1"/>
```

specular 用于控制材质对镜面高光的响应强度。

例如：

```xml
<material name="low_specular"
          rgba="0.5 0.5 0.5 1"
          specular="0.05"
          shininess="0.5"/>
```

```xml
<material name="high_specular"
          rgba="0.5 0.5 0.5 1"
          specular="0.9"
          shininess="0.5"/>
```

这两个材质具有相同的基础颜色和 shininess，但是具有不同的镜面高光强度。

在相同光照条件下，第二个材质通常会呈现更加明显的高光。

### 7.2 参数的直观含义

| specular | 预期视觉效果 |
|---|---|
| 0 | 不产生该材质的镜面高光贡献 |
| 0.1 | 较弱的高光 |
| 0.5 | 中等强度的高光 |
| 1.0 | 较强的高光响应 |

需要注意，实际高光效果还取决于光源的镜面光照属性、观察方向和表面法向量。

specular 并不是物体的真实金属度参数。

## 8. 定义高光集中程度（Shininess）

### 8.1 基本语法

```xml
<material name="shiny_material"
          shininess="0.8"/>
```

shininess 用于控制镜面高光的集中程度。

一般来说：

- 较低的 shininess 产生更加宽广的高光。
- 较高的 shininess 产生更加集中的高光。

例如：

```xml
<material name="broad_highlight"
          rgba="0.5 0.5 0.5 1"
          specular="0.8"
          shininess="0.1"/>
```

```xml
<material name="sharp_highlight"
          rgba="0.5 0.5 0.5 1"
          specular="0.8"
          shininess="0.9"/>
```

两个材质具有相同的镜面高光强度，但是高光的空间分布不同。

### 8.2 从数学角度理解 Shininess

考虑传统镜面反射模型中的函数：

$$
f(\theta)=\max(0,\cos\theta)^n
$$

其中，$\theta$ 表示观察方向与理想反射方向之间的夹角。

对于不同的指数：

| 角度 | n = 2 | n = 16 | n = 64 |
|---|---:|---:|---:|
| 0° | 1.000 | 1.000 | 1.000 |
| 15° | 0.933 | 0.574 | 0.109 |
| 30° | 0.750 | 0.100 | 0.0001 |
| 45° | 0.500 | 0.0039 | 接近 0 |

随着指数增大，高光会更加集中在理想反射方向附近。

MuJoCo 的 shininess 是归一化材质参数，而不是直接填写上述公式中的指数。

### 8.3 Specular 与 Shininess 的区别

| 属性 | 控制内容 |
|---|---|
| specular | 高光有多强 |
| shininess | 高光有多集中 |

可以将它们理解为两个相对独立的视觉控制维度。

一个材质可以具有很强但较宽广的高光，也可以具有较弱但非常集中的高光。

## 9. 定义自发光属性（Emission）

### 9.1 基本语法

```xml
<material name="led_material"
          rgba="0 1 0 1"
          emission="0.8"/>
```

该材质可以用于构建绿色状态指示灯。

例如：

```xml
<body name="device">

    <geom type="box"
          size="0.1 0.06 0.03"
          rgba="0.15 0.15 0.15 1"/>

    <geom name="indicator"
          type="sphere"
          size="0.008"
          pos="0.07 0 0.03"
          material="led_material"
          contype="0"
          conaffinity="0"
          mass="0"/>

</body>
```

### 9.2 Emission 与 Light 的区别

| 属性 | Emission | Light |
|---|---|---|
| 改变自身视觉亮度 | 是 | 通过光照影响 |
| 照亮其他物体 | 不会自动实现 | 是 |
| 产生光照阴影 | 不会自动实现 | 取决于光源配置 |
| 所属元素 | material | light |

例如，设置：

```xml
emission="1"
```

并不意味着这个物体会自动成为场景中的真实光源。

如果希望一个发光按钮同时照亮周围环境，需要进一步配置 light 元素。

关于光源的建模将在下一节介绍。

## 10. 定义表面反射属性（Reflectance）

### 10.1 基本语法

```xml
<material name="reflective_floor"
          rgba="0.7 0.7 0.7 1"
          reflectance="0.5"/>
```

reflectance 用于控制 MuJoCo 原生渲染器中特定表面的镜面场景反射效果。

例如，可以使用它构建具有倒影效果的地面。

```xml
<asset>

    <material name="floor_material"
              rgba="0.6 0.6 0.6 1"
              reflectance="0.4"/>

</asset>

<worldbody>

    <geom type="plane"
          size="2 2 0.1"
          material="floor_material"/>

    <geom type="sphere"
          size="0.15"
          pos="0 0 0.3"
          rgba="0.9 0.2 0.2 1"/>

</worldbody>
```

### 10.2 Reflectance 的适用范围

MuJoCo 原生渲染器的场景反射功能主要适用于 Plane 和 Box 类型的几何体，并具有渲染实现上的限制。

它不是一个适用于所有复杂 Mesh 的通用光线追踪反射系统。

因此，为一个球体或者复杂金属 Mesh 设置：

```xml
reflectance="1"
```

并不意味着它能够像真实镜面金属一样反射周围的所有物体。

### 10.3 Reflectance 与 Specular 的区别

| 属性 | 主要作用 |
|---|---|
| specular | 控制来自光源的镜面高光 |
| shininess | 控制高光集中程度 |
| reflectance | 控制受支持表面的场景反射效果 |

例如，一个球体可以具有明显的镜面高光，但是不具有真实的环境倒影。

一个具有反射效果的地面，则可以显示其他物体的镜像。

## 11. 定义透明材质

### 11.1 Alpha 通道

可以通过材质 rgba 的第四个分量控制透明度。

```xml
<material name="transparent_material"
          rgba="0.7 0.9 1.0 0.3"
          specular="0.8"
          shininess="0.9"/>
```

然后将其应用到几何体：

```xml
<geom type="sphere"
      size="0.15"
      material="transparent_material"/>
```

### 11.2 Alpha 的含义

| Alpha | 视觉效果 |
|---|---|
| 1.0 | 不透明 |
| 0.7 | 部分透明 |
| 0.3 | 较高透明度 |
| 0.0 | 完全透明 |

需要注意，透明度与碰撞属性是独立的。

即使一个物体完全透明，只要其碰撞属性没有被禁用，仍然能够与其他物体发生物理接触。

### 11.3 透明材质不等于真实玻璃

真实玻璃的视觉外观涉及：

- 光线折射。
- 菲涅耳反射。
- 折射率。
- 光线吸收。
- 多层表面之间的光线传播。

MuJoCo 中通过 Alpha 构建的透明材质主要是一种实时视觉近似。

它不能完整模拟真实玻璃的光学特性。

对于需要高真实性玻璃、液体或者透明物体视觉数据的研究，可以进一步考虑使用 Blender Cycles 等支持更复杂光线传播模型的渲染器。

## 12. 完整实验：比较不同材质的视觉效果

本节构建一个包含六个球体的仿真场景。

所有球体具有相同的尺寸，通过改变材质参数观察不同的视觉效果。

### 12.1 工程目录

```text
mjcf_030/
├── scene.xml
├── main.py
└── inspect_material.py
```

### 12.2 创建 scene.xml

```xml
<mujoco model="material_demo">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <asset>

        <!-- 地面材质 -->
        <material name="floor_material"
                  rgba="0.35 0.35 0.35 1"
                  specular="0.1"
                  shininess="0.2"
                  reflectance="0.2"/>

        <!-- A：弱镜面高光 -->
        <material name="matte_material"
                  rgba="0.5 0.5 0.5 1"
                  specular="0.05"
                  shininess="0.5"/>

        <!-- B：强镜面高光 -->
        <material name="glossy_material"
                  rgba="0.5 0.5 0.5 1"
                  specular="0.9"
                  shininess="0.5"/>

        <!-- C：宽广高光 -->
        <material name="broad_material"
                  rgba="0.5 0.5 0.5 1"
                  specular="0.9"
                  shininess="0.1"/>

        <!-- D：集中高光 -->
        <material name="sharp_material"
                  rgba="0.5 0.5 0.5 1"
                  specular="0.9"
                  shininess="0.95"/>

        <!-- E：自发光 -->
        <material name="emissive_material"
                  rgba="0.5 0.5 0.5 1"
                  specular="0.05"
                  shininess="0.5"
                  emission="0.8"/>

        <!-- F：透明材质 -->
        <material name="transparent_material"
                  rgba="0.5 0.5 0.5 0.3"
                  specular="0.9"
                  shininess="0.9"/>

    </asset>

    <worldbody>

        <!-- 光源：下一节将详细学习 -->
        <light pos="0 -1 2"
               dir="0 1 -2"
               directional="true"
               ambient="0.2 0.2 0.2"
               diffuse="0.8 0.8 0.8"
               specular="1 1 1"/>

        <!-- 地面 -->
        <geom name="floor"
              type="plane"
              size="2 2 0.1"
              material="floor_material"/>

        <!-- 第一排 -->

        <geom name="sphere_a"
              type="sphere"
              size="0.15"
              pos="-0.45 0.25 0.15"
              material="matte_material"/>

        <geom name="sphere_b"
              type="sphere"
              size="0.15"
              pos="0 0.25 0.15"
              material="glossy_material"/>

        <geom name="sphere_c"
              type="sphere"
              size="0.15"
              pos="0.45 0.25 0.15"
              material="broad_material"/>

        <!-- 第二排 -->

        <geom name="sphere_d"
              type="sphere"
              size="0.15"
              pos="-0.45 -0.25 0.15"
              material="sharp_material"/>

        <geom name="sphere_e"
              type="sphere"
              size="0.15"
              pos="0 -0.25 0.15"
              material="emissive_material"/>

        <geom name="sphere_f"
              type="sphere"
              size="0.15"
              pos="0.45 -0.25 0.15"
              material="transparent_material"/>

    </worldbody>

</mujoco>
```

这里提前使用了 light 元素，以提供相对明确的光照条件。

本节暂时不需要掌握 light 的具体属性，只需要将其作为材质对比实验的固定条件。

### 12.3 创建 main.py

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

### 12.4 实验观察

| 球体 | 材质 | 主要观察内容 |
|---|---|---|
| A | Matte | 较弱的镜面高光 |
| B | Glossy | 较强的镜面高光 |
| C | Broad | 较宽广的高光 |
| D | Sharp | 较集中的高光 |
| E | Emissive | 较高的自身亮度 |
| F | Transparent | 透明视觉效果 |

其中，A 与 B 用于比较 specular。

B、C 与 D 用于比较 shininess。

A 与 E 用于比较 emission。

需要注意，不同球体在场景中的位置不同，观察方向也可能不同。因此，这个场景主要用于定性比较。

如果需要进行严格的控制变量实验，可以让不同材质依次应用到同一个位置的球体，并保持相机和光照不变。

## 13. 结合 Texture 与 Material

在 MJCF-029 中，我们已经学习了如何加载纹理。

现在，可以进一步为具有纹理的物体设置不同的光照响应属性。

例如，假设已经获得一张木纹图片：

```text
assets/wood.png
```

定义纹理：

```xml
<texture name="wood_texture"
         type="2d"
         file="assets/wood.png"/>
```

然后创建两个共享相同纹理的材质。

### 13.1 哑光木材

```xml
<material name="matte_wood"
          texture="wood_texture"
          rgba="1 1 1 1"
          specular="0.05"
          shininess="0.1"/>
```

### 13.2 抛光木材

```xml
<material name="polished_wood"
          texture="wood_texture"
          rgba="1 1 1 1"
          specular="0.7"
          shininess="0.8"/>
```

两个材质具有完全相同的木纹图案，但是表面的光泽效果不同。

这种方式可以用于模拟同一种物体的不同表面处理工艺。

例如：

- 原木桌面。
- 上漆木质桌面。
- 抛光家具表面。

## 14. 构建常见物体的视觉材质库

在实际机器人仿真工程中，我们可以预先定义一组常用材质，并在不同物体之间重复使用。

下面是一组用于快速构建桌面操作场景的近似视觉材质。

```xml
<asset>

    <!-- 木材 -->
    <material name="wood"
              rgba="0.60 0.42 0.25 1"
              specular="0.10"
              shininess="0.20"/>

    <!-- 哑光塑料 -->
    <material name="plastic_matte"
              rgba="0.20 0.50 0.85 1"
              specular="0.20"
              shininess="0.25"/>

    <!-- 光泽塑料 -->
    <material name="plastic_glossy"
              rgba="0.20 0.50 0.85 1"
              specular="0.70"
              shininess="0.75"/>

    <!-- 金属外观近似 -->
    <material name="metal"
              rgba="0.65 0.67 0.70 1"
              specular="0.95"
              shininess="0.85"/>

    <!-- 陶瓷 -->
    <material name="ceramic"
              rgba="0.95 0.95 0.92 1"
              specular="0.65"
              shininess="0.80"/>

    <!-- 橡胶 -->
    <material name="rubber"
              rgba="0.08 0.08 0.08 1"
              specular="0.05"
              shininess="0.10"/>

    <!-- 透明玻璃外观近似 -->
    <material name="glass"
              rgba="0.85 0.95 1.00 0.25"
              specular="0.90"
              shininess="0.95"/>

    <!-- 织物 -->
    <material name="fabric"
              rgba="0.65 0.65 0.60 1"
              specular="0.02"
              shininess="0.05"/>

</asset>
```

这些参数是用于教学和快速场景搭建的视觉近似值，并不是通过真实材料测量获得的物理参数。

### 14.1 常用材质参数参考

| 材质 | Specular | Shininess | Alpha |
|---|---:|---:|---:|
| 木材 | 0.10 | 0.20 | 1.00 |
| 哑光塑料 | 0.20 | 0.25 | 1.00 |
| 光泽塑料 | 0.70 | 0.75 | 1.00 |
| 金属 | 0.95 | 0.85 | 1.00 |
| 陶瓷 | 0.65 | 0.80 | 1.00 |
| 橡胶 | 0.05 | 0.10 | 1.00 |
| 玻璃 | 0.90 | 0.95 | 0.25 |
| 织物 | 0.02 | 0.05 | 1.00 |

实际建模时，需要根据真实物体的照片、光照条件和渲染效果进一步调整。

## 15. 实际应用：构建桌面操作物体的材质

假设我们需要构建一个机器人桌面操作环境，其中包含：

- 木质桌面。
- 金属电子秤。
- 透明玻璃杯。
- 陶瓷马克杯。
- 橡胶夹爪指尖。

可以使用上一节定义的材质库，为不同的视觉几何体绑定材质。

### 15.1 木质桌面

```xml
<geom name="tabletop"
      type="box"
      size="0.8 0.4 0.02"
      pos="0 0 0.72"
      material="wood"/>
```

桌面的实际尺寸为：

$$
1.6\times0.8\times0.04\ \mathrm{m}
$$

### 15.2 金属电子秤

```xml
<geom name="scale_visual"
      type="box"
      size="0.07 0.10 0.02"
      material="metal"/>
```

### 15.3 陶瓷马克杯

假设已经在 asset 中声明 mug_mesh：

```xml
<geom name="mug_visual"
      type="mesh"
      mesh="mug_mesh"
      material="ceramic"
      contype="0"
      conaffinity="0"
      mass="0"
      group="1"/>
```

### 15.4 透明玻璃杯

假设已经声明 glass_mesh：

```xml
<geom name="glass_visual"
      type="mesh"
      mesh="glass_mesh"
      material="glass"
      contype="0"
      conaffinity="0"
      mass="0"
      group="1"/>
```

### 15.5 橡胶夹爪指尖

```xml
<geom name="finger_pad"
      type="box"
      size="0.005 0.015 0.025"
      material="rubber"
      friction="1.0 0.005 0.0001"/>
```

上述代码是独立的资产配置片段，并不是完整的桌面操作环境。

对于动态物体，还需要进一步结合之前学习的 Body、Joint、Inertial 和 Collision Geometry。

## 16. 视觉材质与物理材质的区别

这是机器人仿真中非常重要的一个概念。

在真实世界中，物体的材料通常同时决定其视觉属性和物理属性。

例如，钢铁通常具有较高密度和特定的光学反射特性。

但是，在 MuJoCo 中，这些属性是分别定义的。

### 16.1 视觉属性

```xml
<material name="steel_visual"
          rgba="0.65 0.67 0.70 1"
          specular="0.95"
          shininess="0.85"/>
```

### 16.2 物理属性

```xml
<geom type="box"
      size="0.05 0.05 0.05"
      density="7850"
      friction="0.4 0.005 0.0001"
      material="steel_visual"/>
```

这里：

- material 描述视觉外观。
- density 描述质量密度。
- friction 描述接触摩擦。

如果只修改 material，不修改其他物理参数，则不会直接改变物体的物理运动。

### 16.3 属性对比

| 属性 | 视觉属性 | 物理属性 |
|---|---|---|
| rgba | 是 | 否 |
| texture | 是 | 否 |
| specular | 是 | 否 |
| shininess | 是 | 否 |
| emission | 是 | 否 |
| reflectance | 是 | 否 |
| mass | 否 | 是 |
| density | 否 | 是 |
| inertia | 否 | 是 |
| friction | 否 | 是 |

因此，一个完整的仿真物体可以概念性地表示为：

$$
\mathcal{O}=
(\mathcal{G}_v,
\mathcal{G}_c,
\mathcal{M}_v,
\mathcal{P},
\mathcal{K})
$$

其中：

- $\mathcal{G}_v$：视觉几何。
- $\mathcal{G}_c$：碰撞几何。
- $\mathcal{M}_v$：视觉材质。
- $\mathcal{P}$：物理属性。
- $\mathcal{K}$：语义关键点。

通过这种解耦方式，我们可以独立控制机器人操作环境中的视觉变化与物理变化。

## 17. 读取材质属性

MuJoCo 在编译模型时，会将材质参数保存在 MjModel 中。

创建 inspect_material.py：

```python
import mujoco

model = mujoco.MjModel.from_xml_path(
    "scene.xml"
)

print("Number of materials:", model.nmat)

for material_id in range(model.nmat):

    name = mujoco.mj_id2name(
        model,
        mujoco.mjtObj.mjOBJ_MATERIAL,
        material_id
    )

    print("\nMaterial:", name)

    print(
        "RGBA:",
        model.mat_rgba[material_id]
    )

    print(
        "Emission:",
        model.mat_emission[material_id]
    )

    print(
        "Specular:",
        model.mat_specular[material_id]
    )

    print(
        "Shininess:",
        model.mat_shininess[material_id]
    )

    print(
        "Reflectance:",
        model.mat_reflectance[material_id]
    )
```

运行：

```bash
python inspect_material.py
```

对于第 12 节的场景，预期材质数量为：

```text
Number of materials: 7
```

### 17.1 常用材质数据属性

| 属性 | 含义 |
|---|---|
| model.nmat | 材质资产数量 |
| model.mat_rgba | 材质基础颜色 |
| model.mat_emission | 自发光参数 |
| model.mat_specular | 镜面高光强度 |
| model.mat_shininess | 高光集中程度 |
| model.mat_reflectance | 反射参数 |
| model.mat_texrepeat | 纹理重复参数 |
| model.mat_texuniform | 统一纹理尺度标志 |
| model.geom_matid | 每个 Geom 引用的材质编号 |

当一个 Geom 没有引用 Material 时，其 geom_matid 通常为 -1。

## 18. 在运行过程中修改材质

除了通过 MJCF 定义材质，我们还可以在 Python 中修改部分已编译的材质参数。

例如：

```python
material_id = mujoco.mj_name2id(
    model,
    mujoco.mjtObj.mjOBJ_MATERIAL,
    "matte_material"
)

model.mat_rgba[material_id] = [
    0.9, 0.2, 0.2, 1.0
]

model.mat_specular[material_id] = 0.8

model.mat_shininess[material_id] = 0.9
```

这些修改可以改变材质的视觉属性，而不需要重新编译整个 MJCF 模型。

如果正在使用 Passive Viewer，需要在适当的同步机制下修改共享模型数据。

例如：

```python
with viewer.lock():

    model.mat_rgba[material_id] = [
        0.9, 0.2, 0.2, 1.0
    ]

    model.mat_specular[material_id] = 0.8

viewer.sync()
```

需要注意，如果多个 Geom 引用了同一个 Material，那么修改该材质会同时影响这些 Geom。

这体现了资产与实例之间的区别。

## 19. 面向机器人学习的材质随机化

在 MJCF-029 中，我们学习了纹理随机化。

现在，可以进一步对物体的材质参数进行随机化。

例如，在保持物体几何结构和物理属性不变的情况下，随机改变：

- 基础颜色。
- 镜面高光强度。
- 高光集中程度。

### 19.1 随机化材质参数

```python
import numpy as np

rng = np.random.default_rng(42)


def randomize_material(model, material_id):

    # 随机基础颜色
    model.mat_rgba[
        material_id, :3
    ] = rng.uniform(
        0.2, 0.9, size=3
    )

    # 保持物体不透明
    model.mat_rgba[
        material_id, 3
    ] = 1.0

    # 随机高光强度
    model.mat_specular[
        material_id
    ] = rng.uniform(0.0, 0.9)

    # 随机高光集中程度
    model.mat_shininess[
        material_id
    ] = rng.uniform(0.1, 0.9)
```

调用：

```python
randomize_material(
    model,
    material_id
)
```

通过复用同一个随机数生成器，可以连续生成不同的视觉材质。

在强化学习环境中，可以在每个 Episode 开始时调用该函数。

### 19.2 材质随机化与物理状态

假设机器人环境的物理状态为：

$$
s_t
$$

物理参数为：

$$
\theta_p
$$

材质参数为：

$$
\theta_m
$$

则物理状态转移可以表示为：

$$
s_{t+1}=f(s_t,a_t;\theta_p)
$$

视觉观测可以表示为：

$$
o_t=\mathcal{R}(s_t;\theta_m,\theta_l,\theta_c)
$$

其中：

- $\theta_l$ 表示光照参数。
- $\theta_c$ 表示相机参数。

如果只改变视觉材质参数：

$$
\theta_m\sim p(\theta_m)
$$

而保持物理参数不变，那么在相同初始状态和相同动作序列下，物理状态转移不应因为材质变化而直接改变。

但是，对于依赖 RGB 图像的闭环策略：

$$
a_t=\pi(o_t)
$$

材质变化可能改变视觉观测，进而改变策略输出的动作，最终产生不同的运动轨迹。

这是视觉随机化与物理随机化之间的重要区别。

### 19.3 不同观测表示对材质变化的敏感性

在保持物体不透明、几何结构和可见性不变的理想仿真条件下：

| 观测表示 | 对材质变化的敏感性 |
|---|---|
| RGB 图像 | 直接受到影响 |
| 理想几何深度图 | 通常不受影响 |
| Geom Segmentation Mask | 通常不受影响 |
| 三维关键点 | 不受影响 |
| 机器人关节状态 | 不受影响 |

这意味着，可以利用材质随机化研究不同机器人观测表示的泛化能力。

例如，可以设计一个对照实验：

1. 固定机械臂本体与物理环境。
2. 固定机器人动作目标。
3. 随机改变机械臂和桌面物体的视觉材质。
4. 分别训练基于 RGB、Depth 和 Mask 的策略。
5. 在未见过的材质条件下比较动作跟踪误差。

这种实验能够帮助分析不同视觉表示对外观变化的鲁棒性。

需要注意，真实环境中的 Mask 提取模型仍然可能受到反光、透明物体和光照变化的影响，因此不能将理想仿真 Mask 的不变性直接等同于真实部署的鲁棒性。

## 20. MuJoCo Material 与 PBR Material

在 Blender、Unity 和 Unreal Engine 等渲染系统中，经常使用基于物理的渲染材质，即 PBR（Physically Based Rendering）。

PBR 材质通常包含：

- Base Color。
- Metallic。
- Roughness。
- Normal Map。
- Emission。
- Index of Refraction。
- Transmission。

而本节学习的 MuJoCo 传统材质主要使用：

- RGBA。
- Texture。
- Specular。
- Shininess。
- Emission。
- Reflectance。

### 20.1 两种材质表示的区别

| 属性 | MuJoCo 传统材质 | PBR 材质 |
|---|---|---|
| 基础颜色 | rgba | Base Color |
| 表面图案 | texture | Base Color Texture |
| 镜面高光 | specular | 由多种物理参数共同决定 |
| 高光集中程度 | shininess | 与 Roughness 等参数相关 |
| 金属属性 | 无直接等价的传统参数 | Metallic |
| 自发光 | emission | Emission |
| 光线折射 | 不完整支持 | 可通过相关参数描述 |
| 表面微结构 | 传统材质能力有限 | Normal Map 等 |

shininess 与 roughness 在视觉趋势上通常具有相反的关系。

较高的 shininess 通常对应更加集中的高光，而较高的 roughness 通常对应更加分散的反射。

但是，两者不存在适用于所有渲染器的简单精确转换关系。

例如：

$$
\mathrm{roughness}
=
1-\mathrm{shininess}
$$

只能作为某些应用中的粗略启发式关系，不能作为严格的物理转换公式。

### 20.2 从 GLB 导入材质时的问题

通过三维重建算法获得的 GLB 模型可能包含完整的 PBR 材质。

将其转换为 OBJ 并导入 MuJoCo 时：

- 三维几何结构通常可以保留。
- UV 坐标可以通过适当导出保留。
- 基础颜色纹理可以单独提取。
- 复杂 PBR 材质不一定能够完整转换。
- 金属度、粗糙度和透明光学效果可能需要重新近似。

因此，GLB 模型的外观与 MuJoCo 中的渲染结果可能存在差异。

### 20.3 物理仿真与高质量渲染解耦

对于高真实性机器人视觉数据生成，可以考虑将物理仿真与视觉渲染分离。

```mermaid
flowchart TD
    A[机器人动作] --> B[MuJoCo 物理仿真]
    B --> C[机器人与物体的三维位姿]
    C --> D[同步到外部渲染器]
    E[高精度 Mesh] --> D
    F[PBR Material] --> D
    G[真实光照配置] --> D
    D --> H[高真实性 RGB 图像]
    D --> I[Depth]
    D --> J[Segmentation Mask]
```

在这种架构中：

- MuJoCo 负责物理状态转移、碰撞和机器人控制。
- 外部渲染器负责更加复杂的光照与材质计算。

例如，可以使用 Blender Cycles 生成高真实性的机器人操作图像。

不过，这种架构需要额外处理坐标系转换、相机同步、资产对应关系和渲染效率等问题。

本阶段仍然以 MuJoCo 原生渲染能力为主要学习对象。

## 21. 动手实验

### 实验一：修改 Specular

将 matte_material 的：

```xml
specular="0.05"
```

分别修改为：

```xml
specular="0"
```

```xml
specular="0.5"
```

```xml
specular="1"
```

保持其他参数不变，观察镜面高光强度的变化。

### 实验二：修改 Shininess

保持：

```xml
specular="0.9"
```

分别设置：

```xml
shininess="0.1"
```

```xml
shininess="0.5"
```

```xml
shininess="0.95"
```

观察高光范围的变化。

### 实验三：改变观察方向

在 Viewer 中旋转相机视角。

观察同一个球体的高光位置是否发生变化。

理解镜面高光与观察方向之间的关系。

### 实验四：修改 Emission

分别设置：

```xml
emission="0"
```

```xml
emission="0.5"
```

```xml
emission="1"
```

观察物体自身亮度的变化。

同时观察周围物体是否因此被额外照亮。

### 实验五：构建反射地面

将 floor_material 的 reflectance 分别设置为：

```xml
reflectance="0"
```

```xml
reflectance="0.3"
```

```xml
reflectance="0.8"
```

观察地面倒影的变化。

### 实验六：构建透明物体

将 transparent_material 的 rgba 分别设置为：

```xml
rgba="0.5 0.5 0.5 1"
```

```xml
rgba="0.5 0.5 0.5 0.5"
```

```xml
rgba="0.5 0.5 0.5 0.1"
```

观察透明度变化。

进一步为球体添加 Body 和 Freejoint，验证透明度不会直接改变其碰撞能力。

### 实验七：构建自己的材质库

选择实验室中的五种常见物体。

例如：

- 木质桌面。
- 电子秤。
- 玻璃杯。
- 塑料瓶。
- 机械臂外壳。

分别为它们设计近似视觉材质，并根据真实照片调整参数。

### 实验八：验证材质与物理属性的独立性

创建一个具有自由关节的立方体。

分别为其设置木材、金属和塑料视觉材质。

保持质量、惯性、摩擦和初始状态完全一致。

在相同的外部作用力或者控制输入下，比较其运动轨迹。

预期仅改变视觉材质不会直接改变物理运动。

## 22. 常见问题

### 为什么定义了 Material，但是物体外观没有变化？

检查 geom 是否正确引用了 material 的名称。

同时检查 geom 自身的 rgba 是否覆盖了材质的基础颜色。

### 为什么 Specular 设置为 1，仍然没有明显高光？

高光效果还取决于：

- 光源的 specular 属性。
- 光源方向。
- 表面法向量。
- 相机观察方向。
- 材质的 shininess。

因此，仅修改材质参数不一定能够产生预期效果。

### 为什么金属材质看起来像灰色塑料？

传统 MuJoCo 材质并没有完整的金属度和环境反射模型。

提高 specular 和 shininess 只能近似部分金属视觉特性。

### 为什么设置了 Reflectance，球体没有反射周围物体？

MuJoCo 的场景反射功能具有几何体类型和渲染实现方面的限制，并不是通用的镜面反射系统。

### 为什么设置 Emission 后没有照亮周围环境？

Emission 主要改变物体自身的视觉亮度。

如果需要照亮周围环境，需要额外定义 Light。

### 为什么透明玻璃杯看起来不真实？

Alpha 透明度不能完整描述玻璃的折射、菲涅耳反射和光线吸收。

这是传统实时渲染模型的局限性。

### Material 是否会自动改变摩擦系数？

不会。

摩擦系数需要通过 geom 的 friction 属性独立定义。

### 多个物体能否共享同一个 Material？

可以。

Material 是一种可复用资产。

但是，如果在运行过程中修改共享材质，所有引用该材质的物体都可能受到影响。

## 23. 本节总结

本节新增的核心知识为：

```xml
<material name="my_material"
          rgba="0.5 0.5 0.5 1"
          emission="0"
          specular="0.5"
          shininess="0.5"
          reflectance="0"/>
```

然后通过 geom 引用：

```xml
<geom type="sphere"
      size="0.1"
      material="my_material"/>
```

需要重点掌握以下五个视觉属性。

| 属性 | 核心作用 |
|---|---|
| rgba | 基础颜色与透明度 |
| specular | 镜面高光强度 |
| shininess | 高光集中程度 |
| emission | 自身发光视觉效果 |
| reflectance | 受支持表面的场景反射 |

至此，我们已经能够分别描述物体的几何结构、纹理和材质。

```mermaid
flowchart TD
    A[完整仿真物体] --> B[几何结构]
    A --> C[视觉外观]
    A --> D[物理属性]
    A --> E[语义关键点]

    B --> F[Primitive 或 Mesh]

    C --> G[Texture]
    C --> H[Material]

    H --> I[RGBA]
    H --> J[Specular]
    H --> K[Shininess]
    H --> L[Emission]
    H --> M[Reflectance]

    D --> N[Mass]
    D --> O[Inertia]
    D --> P[Friction]

    E --> Q[Site]
```

这些知识共同构成了机器人仿真物体的基础资产表示。

## 24. 掌握标准

- [ ] 理解 Geometry、Texture 和 Material 的区别。
- [ ] 理解漫反射与镜面反射。
- [ ] 掌握 material 元素的基本语法。
- [ ] 能够在多个 Geom 之间复用材质。
- [ ] 理解 Material 与 Geom 的颜色覆盖关系。
- [ ] 理解 specular 与 shininess 的区别。
- [ ] 能够构建自发光物体。
- [ ] 能够构建具有反射效果的地面。
- [ ] 能够构建近似透明材质。
- [ ] 能够组合 Texture 与 Material。
- [ ] 能够读取和修改材质参数。
- [ ] 理解视觉材质与物理属性的独立性。
- [ ] 理解 MuJoCo 传统材质与 PBR 材质的区别。
- [ ] 能够实现简单的材质随机化。

## 25. 参考资料

- [MuJoCo XML Reference — Material](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-material)
- [MuJoCo XML Reference — Texture](https://mujoco.readthedocs.io/en/stable/XMLreference.html#asset-texture)
- [MuJoCo XML Reference — Geom](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom)
- [MuJoCo Visualization](https://mujoco.readthedocs.io/en/stable/programming/visualization.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)
- [Blender Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html)

## 26. 后续知识

目前，我们已经能够通过 Material 描述物体表面的光照响应属性。

但是，材质只有在特定的光照条件下才能呈现出相应的视觉效果。

即使两个场景具有完全相同的几何结构、纹理和材质，如果它们使用不同的光源位置、光源方向和光照强度，最终渲染结果仍然可能存在明显差异。

因此，下一节将重点学习：

- Light 元素。
- 光源位置与方向。
- 平行光与局部光源。
- 环境光、漫反射光与镜面反射光。
- 光照衰减。
- 聚光灯。
- 阴影。
- 室内自然光照近似。
- 光照域随机化。

下一节：MJCF-031：定义光源（Light）。