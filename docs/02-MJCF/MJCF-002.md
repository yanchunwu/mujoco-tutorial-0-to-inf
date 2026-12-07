# MJCF-002：定义仿真全局参数

<!--
知识资产登记
- 知识编号：MJCF-002
- 知识名称：定义仿真全局参数
- 英文名称：Defining Global Simulation Options
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：MJCF-001、CORE-002、CORE-005、CORE-010
- 核心标签：<option>
- 核心属性：timestep、gravity
- 示例文件：scene.xml、main.py
- 预计学习时间：10～15 分钟
- 验证状态：待本地运行验证
-->

在上一节中，我们已经能够通过 `<mujoco>` 根标签创建一个最小的 MuJoCo 仿真世界。

但是，一个物理世界除了包含各种物体之外，还需要具备一些基本的物理规则。

例如，地球上的物体会受到重力作用，月球上的重力加速度比地球小，而在理想的无重力环境中，物体不会因为重力而下落。

除此之外，计算机无法像真实世界一样连续地计算物理运动，而是需要将连续的物理过程离散为一个个有限的时间步。

这些规则并不属于某一个具体的物体，而是作用于整个仿真系统。

在 MJCF 中，我们可以通过 `<option>` 标签定义这些全局仿真参数。

## 1. 学习目标

- 理解什么是全局仿真参数。
- 掌握 `<option>` 标签的使用方法。
- 能够设置物理仿真步长。
- 能够设置重力的大小和方向。
- 理解 MJCF 全局参数与 Python 仿真模型之间的关系。
- 能够构建具有不同重力条件的仿真环境。

## 2. 前置知识

- MJCF-001：认识 MJCF 文件。
- CORE-002：加载仿真模型。
- CORE-005：执行单步物理仿真。
- CORE-010：控制仿真运行速度。

## 3. 什么是全局仿真参数？

全局仿真参数是用于描述整个物理仿真系统运行规则的参数。

例如：

- 重力加速度。
- 物理仿真步长。
- 数值积分方法。
- 约束求解器。
- 求解器迭代次数。
- 流体环境参数。

这些参数通常不是针对某一个物体单独设置的，而是用于配置整个仿真模型。

在 MuJoCo 中，这些参数可以通过 `<option>` 标签进行定义。

## 4. 核心标签：option

### 4.1 基本语法

```xml
<mujoco model="my_scene">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

</mujoco>
```

其中，`<option>` 是 `<mujoco>` 的直接子元素。

它用于配置整个仿真系统的物理计算选项。

### 4.2 核心属性

| 属性 | 功能 | 默认值 |
|---|---|---|
| `timestep` | 物理仿真步长 | 0.002 |
| `gravity` | 重力加速度向量 | 0 0 -9.81 |
| `integrator` | 数值积分方法 | Euler |
| `solver` | 约束求解器 | Newton |
| `iterations` | 主约束求解器的最大迭代次数 | 100 |

本节只需要掌握前两个属性：

```xml
<option timestep="0.002"
        gravity="0 0 -9.81"/>
```

其他属性涉及数值积分、动力学和约束求解等知识，将在后续教程中单独介绍。

## 5. 定义物理仿真步长

### 5.1 核心属性：timestep

```xml
<option timestep="0.002"/>
```

`timestep` 用于指定每一次物理仿真计算所推进的仿真时间。

| 属性 | 说明 |
|---|---|
| 属性名称 | timestep |
| 数据类型 | 实数 |
| 时间单位 | 秒 |
| 默认值 | 0.002 |
| 作用范围 | 整个仿真模型 |

例如：

```xml
<option timestep="0.001"/>
```

表示每次物理仿真推进 0.001 秒。

```xml
<option timestep="0.01"/>
```

表示每次物理仿真推进 0.01 秒。

### 5.2 仿真步长与物理仿真频率

在 CORE-005 中，我们已经学习过单步物理仿真：

```python
mujoco.mj_step(model, data)
```

每执行一次该函数，仿真时间就会推进一个物理仿真步长。

设物理仿真步长为：

$$
\Delta t
$$

则每秒仿真时间对应的物理仿真步数为：

$$
f_{\mathrm{physics}}=\frac{1}{\Delta t}
$$

例如：

| timestep | 每秒仿真时间对应的物理步数 |
|---:|---:|
| 0.0005 s | 2000 |
| 0.001 s | 1000 |
| 0.002 s | 500 |
| 0.005 s | 200 |
| 0.01 s | 100 |
| 0.02 s | 50 |

需要注意，这里的频率是基于仿真时间计算的。

只有当仿真以实时速度运行时，它才近似等于每秒真实时间执行的物理仿真步数。

### 5.3 如何选择物理仿真步长？

较小的物理仿真步长通常能够更加细致地描述物体的运动过程，并有助于提高某些物理系统的数值稳定性。

但是，较小的步长意味着完成相同仿真时长需要更多次物理计算。

| 对比项 | 较小的步长 | 较大的步长 |
|---|---|---|
| 时间离散程度 | 更细致 | 更粗略 |
| 数值积分误差 | 通常较小 | 可能较大 |
| 相同仿真时长的计算步数 | 更多 | 更少 |
| 计算开销 | 通常较高 | 通常较低 |
| 数值稳定性 | 通常更容易保证 | 可能更容易出现问题 |

对于当前的基础仿真实验，可以先使用 MuJoCo 默认的物理仿真步长：

```xml
<option timestep="0.002"/>
```

需要注意，仿真精度与稳定性还受到积分器、接触参数、物体质量和控制器等因素的影响，并不是步长越小就一定越好。

## 6. 定义重力

### 6.1 核心属性：gravity

```xml
<option gravity="0 0 -9.81"/>
```

`gravity` 用于定义整个仿真世界中的重力加速度向量。

它由三个数值组成：

```xml
gravity="gx gy gz"
```

分别表示世界坐标系三个坐标轴方向上的重力加速度分量。

数学上可以表示为：

$$
\mathbf{g}=
\begin{bmatrix}
g_x\\
g_y\\
g_z
\end{bmatrix}
$$

| 属性 | 说明 |
|---|---|
| 属性名称 | gravity |
| 数据类型 | 三维实数向量 |
| 常用单位 | m/s² |
| 默认值 | 0 0 -9.81 |
| 参考坐标系 | 世界坐标系 |

MuJoCo 不强制指定物理单位，但本系列教程统一采用国际单位制，即米、千克和秒。

### 6.2 地球重力环境

```xml
<option gravity="0 0 -9.81"/>
```

表示：

$$
\mathbf{g}=
\begin{bmatrix}
0\\
0\\
-9.81
\end{bmatrix}
$$

即重力沿世界坐标系 Z 轴负方向作用。

在这种情况下，自由物体会受到向下的重力作用。

### 6.3 月球重力环境

```xml
<option gravity="0 0 -1.62"/>
```

月球表面的重力加速度约为 1.62 m/s²。

在相同的初始条件下，物体在月球重力环境中的下落速度会比地球重力环境慢。

### 6.4 无重力环境

```xml
<option gravity="0 0 0"/>
```

此时，仿真世界中不存在由全局重力参数产生的重力加速度。

如果一个自由物体初始速度为零，并且不受到其他力或约束作用，那么它将保持静止。

需要注意，无重力并不意味着物体不能运动，也不意味着物体没有质量。

### 6.5 反向重力环境

```xml
<option gravity="0 0 9.81"/>
```

此时，重力沿 Z 轴正方向作用。

自由物体将受到向上的重力作用。

### 6.6 水平重力环境

```xml
<option gravity="9.81 0 0"/>
```

此时，重力沿 X 轴正方向作用。

这说明 MuJoCo 中的重力方向并不必须与 Z 轴重合。

我们可以根据实验需求，自由定义重力的大小与方向。

## 7. 构建具有全局物理参数的仿真环境

### 7.1 创建工程目录

```text
mjcf_002/
├── scene.xml
└── main.py
```

### 7.2 编写 MJCF 文件

在 `scene.xml` 中写入：

```xml
<mujoco model="gravity_experiment">

    <!-- MJCF-002：定义全局仿真参数 -->
    <option timestep="0.002"
            gravity="0 0 -9.81"/>

    <worldbody>

        <geom type="plane"
              size="1 1 0.1"
              rgba="0.8 0.8 0.8 1"/>

        <body name="ball" pos="0 0 1">

            <freejoint/>

            <geom type="sphere"
                  size="0.1"
                  rgba="0.2 0.5 0.9 1"/>

        </body>

    </worldbody>

</mujoco>
```

为了能够观察重力参数产生的实际效果，本节暂时复用之前已经使用过的动态球体场景。

其中，`worldbody`、`geom`、`body` 和 `freejoint` 的具体使用方法将在后续教程中逐一介绍。

本节只需要关注：

```xml
<option timestep="0.002"
        gravity="0 0 -9.81"/>
```

### 7.3 编写 Python 程序

在 `main.py` 中写入：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")

data = mujoco.MjData(model)

mujoco.viewer.launch(model, data)
```

这里直接复用第一阶段已经掌握的模型加载、数据创建和托管 Viewer 知识。

### 7.4 运行程序

在当前工程目录下执行：

```bash
python main.py
```

预期可以观察到球体在重力作用下自由下落，并最终与地面发生碰撞。

## 8. 在 Python 中读取全局仿真参数

当 MJCF 文件被加载后，其中定义的全局仿真参数会被保存至 `MjModel` 的 `opt` 属性中。

例如：

```python
model.opt.timestep
```

可以获取当前模型的物理仿真步长。

```python
model.opt.gravity
```

可以获取当前模型的重力加速度向量。

修改 `main.py`：

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

# 读取物理仿真步长
print("Timestep:", model.opt.timestep)

# 读取重力加速度
print("Gravity:", model.opt.gravity)

mujoco.viewer.launch(model, data)
```

预期终端输出：

```text
Timestep: 0.002
Gravity: [ 0.    0.   -9.81]
```

MJCF 属性与 Python 属性之间存在如下对应关系：

| MJCF 属性 | Python 属性 |
|---|---|
| `option timestep` | `model.opt.timestep` |
| `option gravity` | `model.opt.gravity` |
| `option integrator` | `model.opt.integrator` |
| `option solver` | `model.opt.solver` |
| `option iterations` | `model.opt.iterations` |

这也进一步说明，MJCF 文件中的模型参数在经过解析与编译之后，会被存储在 `MjModel` 对应的数据结构中。

## 9. 参数实验

每次实验只修改一个全局参数，其他场景配置保持不变。

修改 XML 文件之后，需要重新加载模型。

### 实验一：地球重力

```xml
<option timestep="0.002"
        gravity="0 0 -9.81"/>
```

观察球体正常下落的过程。

将该实验作为其他重力实验的对照组。

### 实验二：月球重力

```xml
<option timestep="0.002"
        gravity="0 0 -1.62"/>
```

预期现象：

球体的下落速度明显减慢。

### 实验三：无重力

```xml
<option timestep="0.002"
        gravity="0 0 0"/>
```

预期现象：

在没有其他外力和初始速度的情况下，球体保持在初始位置。

### 实验四：反向重力

```xml
<option timestep="0.002"
        gravity="0 0 9.81"/>
```

预期现象：

球体向上加速运动，逐渐离开初始位置。

### 实验五：水平重力

```xml
<option timestep="0.002"
        gravity="9.81 0 0"/>
```

预期现象：

球体沿世界坐标系 X 轴正方向加速运动。

### 实验六：改变物理仿真步长

保持重力不变，分别设置：

```xml
<option timestep="0.001"
        gravity="0 0 -9.81"/>
```

```xml
<option timestep="0.002"
        gravity="0 0 -9.81"/>
```

```xml
<option timestep="0.01"
        gravity="0 0 -9.81"/>
```

为了更加直观地理解仿真步长的作用，可以暂时不使用 Viewer，而是通过 Python 执行固定次数的物理仿真。

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

for i in range(100):
    mujoco.mj_step(model, data)

print("Timestep:", model.opt.timestep)
print("Simulation time:", data.time)
```

预期结果：

| timestep | 仿真步数 | 最终仿真时间 |
|---:|---:|---:|
| 0.001 s | 100 | 0.1 s |
| 0.002 s | 100 | 0.2 s |
| 0.01 s | 100 | 1.0 s |

实际输出可能存在微小的浮点数误差。

该实验说明，物理仿真步长决定了每一次物理计算推进的仿真时间。

需要注意，这个实验用于验证仿真时间的变化，而不是比较不同步长下的物理仿真精度。

如果希望比较仿真精度，应该让不同步长的实验具有相同的总仿真时长。

## 10. 常见问题

### option 标签是必须的吗？

不是。

以下两个 MJCF 文件在本节涉及的重力和仿真步长配置上是等价的。

显式设置：

```xml
<mujoco>

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

</mujoco>
```

使用默认参数：

```xml
<mujoco>

</mujoco>
```

如果没有显式设置对应的属性，MuJoCo 将使用默认值。

### gravity 的三个数值分别表示什么？

它们分别表示世界坐标系 X、Y、Z 三个方向上的重力加速度分量。

例如：

```xml
gravity="0 0 -9.81"
```

表示重力沿 Z 轴负方向作用。

它们不是重力方向的欧拉角，也不是物体的位置。

### timestep 越大，仿真运行速度就越快吗？

不一定。

较大的仿真步长意味着完成相同仿真时长所需要的物理步数更少，因此在某些情况下可以提高离线仿真的吞吐量。

但是，仿真的实际运行速度还受到每步计算耗时、控制逻辑、可视化和时间管理等因素的影响。

如果只是希望改变仿真播放速度，应优先使用 CORE-010 中学习的时间管理方法，而不是修改物理仿真步长。

### 可以在 Python 中修改全局仿真参数吗？

可以。

例如：

```python
model.opt.gravity[:] = [0, 0, -1.62]
```

或者：

```python
model.opt.timestep = 0.001
```

这些操作可以修改当前内存中的模型参数，但不会自动修改原始 XML 文件。

本节主要学习通过 MJCF 定义初始仿真参数，运行时参数修改将在后续教程中进一步介绍。

### 重力会使所有物体都发生运动吗？

不会。

物体是否能够在重力作用下运动，还取决于其自由度、关节、约束以及其他物理条件。

例如，直接定义在 `worldbody` 中的静态地面不会因为重力而下落。

后续学习 `body` 和 `joint` 时，我们将进一步理解这个问题。

## 11. 本节总结

本节新增的核心标签为：

```xml
<option/>
```

其中，需要掌握的两个核心属性为：

```xml
<option timestep="0.002"
        gravity="0 0 -9.81"/>
```

它们分别承担以下职责：

| 属性 | 职责 |
|---|---|
| timestep | 定义每次物理计算推进的仿真时间 |
| gravity | 定义世界坐标系下的重力加速度向量 |

在 Python 中，可以通过以下属性访问对应的参数：

```python
model.opt.timestep

model.opt.gravity
```

至此，我们已经能够定义一个仿真世界的基本物理运行规则。

## 12. 掌握标准

- [ ] 能够独立使用 option 标签。
- [ ] 理解全局仿真参数的作用范围。
- [ ] 能够设置物理仿真步长。
- [ ] 理解仿真步长与物理仿真频率之间的关系。
- [ ] 理解仿真步长与仿真运行速度之间的区别。
- [ ] 能够设置重力的大小和方向。
- [ ] 能够构建地球、月球和无重力仿真环境。
- [ ] 能够通过 Python 读取全局仿真参数。
- [ ] 理解 MJCF 参数与 MjModel 数据结构之间的关系。

## 13. 参考资料

- [MuJoCo XML Reference — option](https://mujoco.readthedocs.io/en/stable/XMLreference.html#option)
- [MuJoCo Computation](https://mujoco.readthedocs.io/en/stable/computation/index.html)
- [MuJoCo API Reference — mjOption](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html#mjoption)

## 14. 后续知识

目前，我们已经掌握了两个 MJCF 核心标签：

```xml
<mujoco model="my_scene">

    <option timestep="0.002"
            gravity="0 0 -9.81"/>

</mujoco>
```

其中：

- mujoco 定义仿真模型的基本结构。
- option 定义仿真世界的全局物理规则。

但是，这个世界还没有我们自己定义的物体。

接下来，我们需要学习如何定义仿真世界中的空间环境，以及如何组织这个世界中的物体。

下一节：MJCF-003：定义世界环境（worldbody）。

## 15. 本节核心知识图解

1. 全局仿真参数的组织结构

![本节知识结构](../../assets/02-MJCF/MJCF-002/structure.svg)

option 定义整个仿真系统的物理计算规则，而不是某个具体物体的属性。

1. 不同重力条件下的物体运动

![本节知识结构](../../assets/02-MJCF/MJCF-002/gravity.svg)

橙色箭头表示重力加速度方向，箭头长度仅作定性示意。