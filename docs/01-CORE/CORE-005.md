<!-- 知识资产登记
属性	内容
知识编号	CORE-005
知识名称	执行单步物理仿真
英文名称	Stepping the Simulation
知识层级	L1 原子知识
前置知识	CORE-002、CORE-003
核心 API	mujoco.mj_step()
相关属性	model.opt.timestep、data.time
示例文件	step_simulation.py
预计学习时间	10～15 分钟
验证状态	待本地运行验证 -->

# CORE-005：执行单步物理仿真

接下来是第五项技能：执行单步物理仿真（Stepping the Simulation）。

上一节中，我们使用 mujoco.viewer.launch() 打开了可视化窗口，此时物理仿真由 Viewer 自动推进。但是在实际的机器人研究中，我们需要自主决定什么时候进行物理计算、什么时候读取状态、什么时候执行控制指令。

因此，本节开始学习 MuJoCo 最核心的物理仿真函数：mj_step()。

为了能够观察物理仿真带来的状态变化，本节需要对之前的 scene.xml 进行一个小修改，将静态球体变成可以自由运动的动态球体。

## 1. 学习目标

- 理解什么是物理仿真步（Simulation Step）。
- 理解物理仿真步长（Timestep）的含义。
- 掌握 `mujoco.mj_step()` 的使用方法。
- 理解物理仿真过程中状态与时间的变化。
- 理解物理仿真与可视化之间的独立关系。

## 2. 前置知识

- CORE-001：安装 MuJoCo。
- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。

## 3. 什么是物理仿真步？

在真实世界中，物体的运动是随时间连续变化的。

然而，计算机无法直接计算无限连续的时间。因此，物理仿真器通常将连续的时间划分为一个个离散的时间间隔，并在每个时间间隔内进行物理计算。

这个时间间隔被称为物理仿真步长（Timestep），通常使用 \(\Delta t\) 表示。

每执行一次物理仿真，仿真器就将系统状态从当前时刻推进到下一个时刻：

\[
t_{k+1}=t_k+\Delta t
\]

在 MuJoCo 中，完成一次物理仿真步的核心函数为：

```python
mujoco.mj_step(model, data)
```

该函数根据当前的仿真状态、模型参数和控制输入进行物理计算，并更新仿真状态。

## 4. 准备动态仿真场景

在之前的教程中，球体直接定义在 `worldbody` 中，因此它是静态的，不会受到重力作用而发生运动。

为了观察物理仿真的效果，我们将 `scene.xml` 修改为：

```xml
<mujoco>
    <worldbody>
        <geom type="plane" size="1 1 0.1"/>

        <body name="ball" pos="0 0 0.5">
            <freejoint/>
            <geom type="sphere" size="0.1"/>
        </body>
    </worldbody>
</mujoco>
```

与之前的场景相比，主要增加了两个标签：

| 标签 | 作用 |
|---|---|
| body | 定义一个独立的刚体 |
| freejoint | 允许刚体在三维空间中自由平移和旋转 |

现在，球体不再固定于世界坐标系中，而是可以在重力和其他外力作用下发生运动。

本节暂时不需要深入理解 body 和 joint 的具体建模规则，这些内容将在后续 MJCF 建模教程中单独介绍。

## 5. 执行一次物理仿真

创建一个名为 `step_simulation.py` 的 Python 文件：

```python
import mujoco

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 执行一次物理仿真
mujoco.mj_step(model, data)
```

与 CORE-003 相比，我们只增加了一行核心代码：

```python
mujoco.mj_step(model, data)
```

运行该程序后，MuJoCo 将执行一次物理仿真计算，并更新 `data` 中的相关状态。

## 6. 核心 API

```python
mujoco.mj_step(model, data)
```

| 属性 | 说明 |
|---|---|
| 功能 | 推进物理仿真一个时间步 |
| 输入参数 1 | mujoco.MjModel |
| 输入参数 2 | mujoco.MjData |
| 返回值 | None |
| 更新对象 | data |
| 时间推进量 | model.opt.timestep |

需要注意的是，`mj_step()` 不会返回一个新的 `MjData` 对象，而是直接更新传入的 `data` 对象。

因此，不需要写成：

```python
data = mujoco.mj_step(model, data)
```

## 7. 观察仿真时间的变化

为了验证物理仿真是否真正执行，我们可以在执行 `mj_step()` 前后分别读取仿真时间。

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

print("Before:", data.time)

mujoco.mj_step(model, data)

print("After:", data.time)
```

预期输出：

```text
Before: 0.0
After: 0.002
```

其中，`data.time` 表示当前仿真时间，单位为秒。

在默认配置下，MuJoCo 的物理仿真步长为 0.002 秒，即 2 毫秒。

因此，每执行一次 `mj_step()`，仿真时间就向前推进 0.002 秒。

## 8. 读取物理仿真步长

MuJoCo 的物理仿真步长保存在 `MjModel` 中，可以通过以下代码读取：

```python
print(model.opt.timestep)
```

预期输出：

```text
0.002
```

物理仿真步长与物理仿真频率之间的关系为：

\[
f_{\mathrm{physics}}=\frac{1}{\Delta t}
\]

因此，当仿真步长为 0.002 秒时：

\[
f_{\mathrm{physics}}=\frac{1}{0.002}=500\ \mathrm{Hz}
\]

这意味着推进一秒仿真时间，需要执行 500 次物理仿真步。

需要注意的是，500 Hz 表示每秒仿真时间所对应的物理计算步数，并不代表计算机实际每秒一定能够执行 500 次计算。

## 9. 观察物理状态的变化

除了仿真时间，`mj_step()` 还会更新物体的位置、速度等物理状态。

对于本节只有一个自由关节的球体，可以通过 `data.qpos[2]` 读取球体的高度，通过 `data.qvel[2]` 读取球体在 Z 轴方向上的线速度。

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

print("Before step:")
print("Time:", data.time)
print("Height:", data.qpos[2])
print("Velocity:", data.qvel[2])

mujoco.mj_step(model, data)

print("After step:")
print("Time:", data.time)
print("Height:", data.qpos[2])
print("Velocity:", data.qvel[2])
```

在默认重力和积分器配置下，预期输出约为：

```text
Before step:
Time: 0.0
Height: 0.5
Velocity: 0.0

After step:
Time: 0.002
Height: 0.49996076
Velocity: -0.01962
```

可以观察到：

- 仿真时间增加了。
- 球体的高度减小了。
- 球体产生了向下的速度。

这说明 MuJoCo 已经完成了一次物理仿真计算。

关于 `qpos` 和 `qvel` 的具体含义、维度及索引规则，将在后续状态读取教程中详细介绍。这里的索引仅适用于当前示例模型。

## 10. 参数实验：修改物理仿真步长

可以通过以下代码修改物理仿真步长：

```python
model.opt.timestep = 0.01
```

完整示例：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

model.opt.timestep = 0.01

mujoco.mj_step(model, data)

print(data.time)
print(data.qpos[2])
print(data.qvel[2])
```

预期输出约为：

```text
0.01
0.499019
-0.0981
```

此时，一次物理仿真将推进 0.01 秒，而不再是默认的 0.002 秒。

尝试使用不同的仿真步长，观察时间、位置和速度的变化。

一般而言，较小的物理仿真步长能够提高时间离散精度，但需要更多的计算步数；较大的物理仿真步长能够减少计算步数，但可能降低仿真精度和数值稳定性。

## 11. 常见问题

### 为什么执行 mj_step() 后没有弹出窗口？

因为物理仿真和可视化是两个独立的功能。

`mj_step()` 负责物理计算和状态更新，不负责渲染画面。

因此，即使没有打开 Viewer，MuJoCo 也可以正常进行物理仿真。

### 为什么只执行一次 mj_step()，球体没有落到地面？

因为一次物理仿真仅推进一个很短的时间间隔。

在默认配置下，这个时间间隔只有 2 毫秒。球体需要经过多次物理仿真计算，才能完成整个下落过程。

### 仿真时间是否等于真实时间？

不一定。

仿真时间由物理仿真步长和执行步数决定，真实时间则取决于计算机实际消耗的时间。

例如，计算机可能只需要很短的真实时间，就能够完成一秒仿真时间对应的全部物理计算。

### mj_step() 是否需要 Viewer？

不需要。

只要拥有有效的 `MjModel` 和 `MjData` 对象，就可以执行物理仿真。

## 12. 本节总结

本节需要掌握的核心代码为：

```python
mujoco.mj_step(model, data)
```

相关的两个时间属性为：

```python
# 物理仿真步长
model.opt.timestep

# 当前仿真时间
data.time
```

结合之前的知识，我们已经能够独立完成一次物理仿真：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

mujoco.mj_step(model, data)
```

## 13. 掌握标准

- [ ] 能够独立执行一次物理仿真。
- [ ] 理解物理仿真步长的含义。
- [ ] 能够读取和修改物理仿真步长。
- [ ] 能够读取当前仿真时间。
- [ ] 理解 mj_step() 会直接更新 MjData。
- [ ] 能够区分仿真时间与真实时间。
- [ ] 理解物理仿真不依赖可视化窗口。

## 14. 参考资料

- [MuJoCo Simulation](https://mujoco.readthedocs.io/en/stable/programming/simulation.html)
- [MuJoCo API Functions](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html)
- [MuJoCo XML Reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html)

## 15. 后续知识

目前，我们已经能够主动执行一次物理仿真。但是一次物理仿真只能推进一个很短的时间间隔。

接下来，我们将通过循环结构连续执行 `mj_step()`，使仿真环境能够持续演化。

下一节：CORE-006：构建物理仿真循环（Simulation Loop）。

## 16. 本节知识结构

1. 连续时间与离散仿真时间

![本节知识结构](../../assets/0-getting-started/5-single-step/time.svg)

每调用一次 mj_step()，仿真时间向前推进一个 Δt。

2. mj_step() 的内部逻辑

![本节知识结构](../../assets/0-getting-started/5-single-step/step.svg)

物理计算流程的简化示意，并非 MuJoCo 源码的严格调用顺序。
