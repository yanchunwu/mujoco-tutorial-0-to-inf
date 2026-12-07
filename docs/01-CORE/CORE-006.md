<!-- 知识资产登记
属性	内容
知识编号	CORE-006
知识名称	构建物理仿真循环
英文名称	Simulation Loop
知识层级	L1 基础组合知识
前置知识	CORE-002、003、005
新增核心知识	for、while
复用 API	mujoco.mj_step()
示例文件	simulation_loop.py
预计学习时间	10～15 分钟
验证状态	已参考官方文档，待本地运行验证 -->

# CORE-006：构建物理仿真循环

接下来是第六项技能：构建物理仿真循环（Simulation Loop）。

上一节已经掌握了 mj_step()，能够主动推进一次物理仿真。但是一次仿真只能推进一个很短的时间间隔。

本节不需要引入新的 MuJoCo API，只需要将已经掌握的 mj_step() 与 Python 的 for、while 循环进行组合，就能够实现持续运行的物理仿真程序。

## 1. 学习目标

- 理解物理仿真循环（Simulation Loop）的基本概念。
- 掌握使用 `for` 循环推进物理仿真的方法。
- 掌握使用 `while` 循环推进物理仿真的方法。
- 理解仿真步数、仿真步长和仿真时间之间的关系。

## 2. 前置知识

- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。
- CORE-005：执行单步物理仿真。
- Python 基础循环语法。

## 3. 什么是物理仿真循环？

在上一节中，我们通过以下代码执行了一次物理仿真：

```python
mujoco.mj_step(model, data)
```

假设物理仿真步长为 0.002 秒，那么每执行一次 `mj_step()`，仿真时间就会向前推进 0.002 秒。

如果想要模拟一秒钟内物体的运动，就需要连续执行 500 次 `mj_step()`。

显然，我们不需要手动编写 500 行相同的代码，而是可以使用循环结构重复执行物理仿真函数。

这种不断推进物理仿真的程序结构，就称为物理仿真循环（Simulation Loop）。

## 4. 准备仿真场景

继续使用 CORE-005 中的动态球体场景 `scene.xml`：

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

场景中包含一个地面和一个初始高度为 0.5 米的动态球体。

本节不需要对模型进行任何修改。

## 5. 使用 for 循环执行仿真

### 5.1 最小代码

创建一个名为 `simulation_loop.py` 的 Python 文件：

```python
import mujoco

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)

# 执行 500 次物理仿真
for i in range(500):
    mujoco.mj_step(model, data)

print("Simulation time:", data.time)
```

预期输出：

```text
Simulation time: 1.0000000000000007
```

由于浮点数计算误差，实际输出可能与 1.0 存在极小的差异，这是正常现象。

### 5.2 核心代码

与上一节相比，本节新增的核心代码为：

```python
for i in range(500):
    mujoco.mj_step(model, data)
```

其中：

| 代码 | 含义 |
|---|---|
| `range(500)` | 生成从 0 到 499 的整数序列 |
| `for i in range(500)` | 重复执行循环体 500 次 |
| `mj_step(model, data)` | 每次循环推进一个物理仿真步 |

每一次循环都会基于上一次计算得到的仿真状态，继续进行物理计算。

因此，这 500 次计算构成了一个连续的物理演化过程。

## 6. 仿真步数与仿真时间的关系

假设：

- N：物理仿真步数。
- Δt：物理仿真步长。
- T：经过的仿真时间。

当仿真步长保持不变且仿真正常推进时，三者满足：

$$
T = N \times \Delta t
$$

例如，当仿真步长为 0.002 秒时：

| 仿真步数 | 仿真时间 |
|---:|---:|
| 1 | 0.002 s |
| 10 | 0.02 s |
| 50 | 0.1 s |
| 100 | 0.2 s |
| 500 | 1.0 s |
| 1000 | 2.0 s |
| 5000 | 10.0 s |

因此，如果我们希望模拟指定时长的物理过程，可以根据仿真步长计算所需的仿真步数：

$$
N = \frac{T}{\Delta t}
$$

例如，模拟 5 秒钟的物理过程：

```python
duration = 5.0
timestep = model.opt.timestep

num_steps = round(duration / timestep)

for i in range(num_steps):
    mujoco.mj_step(model, data)
```

这里使用 `round()` 将计算结果转换为最接近的整数步数。如果目标时间不是仿真步长的整数倍，最终仿真时长可能与目标存在微小差异。

## 7. 使用 while 循环执行仿真

除了指定仿真步数，我们还可以直接指定仿真结束条件。

例如，持续执行物理仿真，直到仿真时间达到 2 秒：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

while data.time < 2.0:
    mujoco.mj_step(model, data)

print("Simulation time:", data.time)
```

### 核心代码

```python
while data.time < 2.0:
    mujoco.mj_step(model, data)
```

每次进入循环之前，程序都会判断当前仿真时间是否小于 2 秒。

如果条件成立，则继续执行一次物理仿真；否则结束循环。

由于时间是离散推进的，并且存在浮点数误差，最终时间可能略微超过设定的目标时间。

## 8. for 循环与 while 循环的区别

| 对比项 | for 循环 | while 循环 |
|---|---|---|
| 控制依据 | 仿真步数 | 循环条件 |
| 执行次数 | 通常提前确定 | 由条件决定 |
| 结束方式 | 完成指定次数 | 条件不再成立 |
| 典型用途 | 固定步数实验 | 持续仿真、任务执行 |

例如，以下两种方式都可以用于模拟约 1 秒钟的物理过程。

方式一：指定仿真步数。

```python
for i in range(500):
    mujoco.mj_step(model, data)
```

方式二：指定仿真结束时间。

```python
while data.time < 1.0:
    mujoco.mj_step(model, data)
```

以上代码假设仿真步长为 0.002 秒，并且分别从初始仿真状态开始执行。

在后续的机器人仿真工程中，两种循环结构都有广泛的应用。

## 9. 在仿真循环中读取状态

仿真循环不仅可以推进物理仿真，还允许我们在每一个仿真步读取当前的物理状态。

例如，记录球体在下落过程中的高度：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)

for i in range(150):
    mujoco.mj_step(model, data)

    print(
        f"Time: {data.time:.3f}, "
        f"Height: {data.qpos[2]:.6f}"
    )
```

部分预期输出：

```text
Time: 0.002, Height: 0.499961
Time: 0.004, Height: 0.499882
Time: 0.006, Height: 0.499765
Time: 0.008, Height: 0.499608
Time: 0.010, Height: 0.499411
...
```

随着仿真不断推进，球体逐渐向地面运动。

这里的 `data.qpos[2]` 表示当前示例中球体中心的 Z 轴坐标。

这种在仿真循环中持续读取状态的方法，是后续实现机器人状态监测、轨迹记录和数据采集的基础。

## 10. 参数实验

### 实验一：修改仿真步数

分别使用以下仿真步数运行程序：

```python
num_steps = 100
```

```python
num_steps = 500
```

```python
num_steps = 1000
```

每次都重新运行程序，使球体从相同的初始状态开始运动。

观察最终的仿真时间和球体高度。

### 实验二：修改仿真步长

保持仿真步数为 500，分别设置：

```python
model.opt.timestep = 0.001
```

```python
model.opt.timestep = 0.002
```

```python
model.opt.timestep = 0.004
```

预期仿真时间分别为：

| 仿真步长 | 仿真步数 | 仿真时间 |
|---:|---:|---:|
| 0.001 s | 500 | 0.5 s |
| 0.002 s | 500 | 1.0 s |
| 0.004 s | 500 | 2.0 s |

通过该实验，可以进一步理解仿真步长、仿真步数和仿真时间之间的关系。

## 11. 常见问题

### 为什么执行了 500 次仿真，却没有看到球体运动？

因为当前程序只有物理仿真，没有可视化模块。

球体的位置已经在计算机内存中发生变化，但程序没有将这些状态渲染为图像。

### 为什么模拟一秒钟的物理过程，程序瞬间就执行完了？

因为仿真时间不等于真实时间。

当前程序没有设置运行速度限制，因此计算机会尽可能快地执行所有物理仿真步。

后续将学习如何控制仿真运行速度，使仿真时间与真实时间尽可能保持同步。

### 可以使用 while True 持续执行仿真吗？

可以。

```python
while True:
    mujoco.mj_step(model, data)
```

但这种方式没有主动结束条件，程序会持续运行，通常需要使用 Ctrl+C 等方式中断。

在实际工程中，建议设置明确的退出条件。

### 为什么不在循环内部创建 MjData？

以下是一种错误的写法：

```python
for i in range(500):
    data = mujoco.MjData(model)
    mujoco.mj_step(model, data)
```

因为每一次循环都会重新创建并初始化仿真数据，之前的仿真状态无法得到保留。

正确的方式是在进入循环之前创建 `MjData`：

```python
data = mujoco.MjData(model)

for i in range(500):
    mujoco.mj_step(model, data)
```

这样才能保证物理状态持续演化。

## 12. 本节总结

本节没有引入新的 MuJoCo API，而是将已经掌握的单步物理仿真函数与 Python 循环结构进行了组合。

固定步数仿真：

```python
for i in range(num_steps):
    mujoco.mj_step(model, data)
```

条件式仿真：

```python
while condition:
    mujoco.mj_step(model, data)
```

至此，我们已经能够构建一个完全由 Python 程序管理的物理仿真循环。

## 13. 掌握标准

- [ ] 能够独立使用 for 循环构建仿真程序。
- [ ] 能够独立使用 while 循环构建仿真程序。
- [ ] 理解仿真步数与仿真时间之间的关系。
- [ ] 能够根据目标仿真时长计算所需步数。
- [ ] 能够在仿真循环中读取物体状态。
- [ ] 理解为什么模型和仿真数据应该在循环之前初始化。
- [ ] 理解物理仿真循环不依赖于可视化窗口。

## 14. 参考资料

- [MuJoCo 官方文档 — Simulation Loop](https://mujoco.readthedocs.io/en/stable/programming/simulation.html#simulation-loop)

## 15. 后续知识

目前，我们已经能够自主控制物理仿真的执行过程，但是还不能实时观察仿真过程。

之前学习的 `viewer.launch()` 是阻塞式函数，由 Viewer 自己管理仿真循环，不适合直接与当前的自主仿真循环组合。

因此，接下来我们将学习另一种可视化模式：被动 Viewer（Passive Viewer）。

下一节：CORE-007：启动被动 Viewer（launch_passive）。

## 16. 本节知识结构

1. 从单步仿真到连续仿真

![本节知识结构](../../assets/0-getting-started/core-006-simulation-loop/single_and_loop.svg)

仿真循环通过反复调用 mj_step()，将离散的物理状态连接成连续的运动过程。

2. 物理仿真循环的程序结构

![本节知识结构](../../assets/0-getting-started/core-006-simulation-loop/sim_structure.svg)

模型和仿真数据只初始化一次，物理计算与状态读取则在循环内部反复执行。