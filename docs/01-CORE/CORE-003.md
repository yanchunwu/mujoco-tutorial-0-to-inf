<!-- 知识资产登记
属性	内容
知识编号	CORE-003
知识名称	创建仿真数据
英文名称	Creating Simulation Data
知识层级	L1 原子知识
前置知识	CORE-002
核心对象	MjData
核心 API	mujoco.MjData()
示例文件	create_data.py
预计学习时间	5～10 分钟
验证状态	待本地运行验证 -->

# CORE-003：创建 MuJoCo 仿真数据

上一篇教程中，我们已经掌握了如何加载 MuJoCo 仿真模型，得到了 MjModel 对象。

接下来，第三项技能就是创建仿真数据（Creating Simulation Data），即创建 MjData 对象。

这一节非常重要，因为 MjModel 和 MjData 是 MuJoCo 中最核心的两个数据结构。后续的物理仿真、机器人控制、状态读取和可视化几乎都离不开它们。

## 1. 学习目标

- 理解 `MjData` 的基本作用。
- 理解 `MjModel` 与 `MjData` 的区别。
- 掌握创建仿真数据对象的方法。

## 2. 前置知识

- CORE-001：安装 MuJoCo。
- CORE-002：加载 MuJoCo 仿真模型。

## 3. 什么是 MjData？

在上一节中，我们通过加载 XML 文件获得了 `MjModel` 对象。

`MjModel` 描述了仿真环境的结构和参数，例如：

- 场景中有哪些物体。
- 物体的几何形状和尺寸。
- 物体的质量和惯性。
- 机器人的关节结构。
- 仿真环境的物理参数。

然而，在仿真过程中，物体的位置、速度以及受到的力等信息会不断发生变化。

因此，MuJoCo 需要另外一个数据结构来保存仿真运行过程中的状态及计算结果，这就是 `MjData`。

简单来说：

- **MjModel：描述仿真世界是什么样的。**
- **MjData：记录仿真世界当前的运行状态。**

## 4. 创建仿真数据

继续使用上一节中的 `scene.xml` 文件。

```xml
<mujoco>
    <worldbody>
        <geom type="plane" size="1 1 0.1"/>
        <geom type="sphere" size="0.1" pos="0 0 0.5"/>
    </worldbody>
</mujoco>
```

创建一个名为 `create_data.py` 的 Python 文件：

```python
import mujoco

# 加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# 创建仿真数据
data = mujoco.MjData(model)
```

与上一节相比，我们只增加了一行核心代码：

```python
data = mujoco.MjData(model)
```

这行代码根据已经加载的模型，分配并初始化仿真所需的数据结构。

## 5. 核心 API

```python
mujoco.MjData(model)
```

| 属性 | 说明 |
|---|---|
| 功能 | 创建并初始化仿真数据对象 |
| 输入 | 已编译的仿真模型 |
| 输入类型 | mujoco.MjModel |
| 输出 | 仿真数据对象 |
| 输出类型 | mujoco.MjData |

## 6. 验证仿真数据是否创建成功

在程序末尾添加以下代码：

```python
print(type(data))
print(data.time)
```

预期输出：

```text
<class 'mujoco._structs.MjData'>
0.0
```

其中：

- `type(data)`：查看仿真数据对象的类型。
- `data.time`：读取当前仿真时间，单位为秒。

由于我们刚刚创建仿真数据，还没有执行物理仿真，因此仿真时间为 `0.0`。

## 7. MjModel 与 MjData 的区别

| 对比项 | MjModel | MjData |
|---|---|---|
| 主要作用 | 描述模型结构和参数 | 保存运行状态和计算结果 |
| 创建方式 | 加载并编译模型描述 | 根据 MjModel 创建 |
| 典型内容 | 质量、尺寸、关节结构 | 位置、速度、加速度 |
| 仿真过程中 | 通常保持不变 | 随仿真不断更新 |
| 仿真时间 | 不保存当前仿真时间 | 保存当前仿真时间 |

需要注意的是，`MjModel` 并不是完全不可修改的。部分模型参数可以在运行过程中修改，这将在后续教程中介绍。

## 8. 常见问题

### 为什么必须先创建 MjModel？

不同的仿真模型具有不同数量的物体、关节、自由度和传感器。

MuJoCo 需要根据 `MjModel` 中的结构信息，为 `MjData` 分配相应的内存空间。

因此，必须先加载模型，再创建仿真数据。

### 创建 MjData 后，仿真是否已经开始？

没有。

创建 `MjData` 只是完成了仿真数据的分配与初始化，并不会自动推进物理仿真，也不会自动打开可视化窗口。

## 9. 本节总结

本节需要掌握的核心代码只有一行：

```python
data = mujoco.MjData(model)
```

结合上一节的知识，我们已经能够完成 MuJoCo 仿真的基本初始化：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)
```

至此，我们已经具备了后续开展物理仿真和可视化所需的两个核心对象。

## 10. 掌握标准

- [ ] 能够独立创建 MjData 对象。
- [ ] 能够解释 MjModel 与 MjData 的区别。
- [ ] 知道为什么必须先创建 MjModel，再创建 MjData。
- [ ] 知道创建仿真数据不等于开始仿真。

## 11. 参考资料

- [MuJoCo Python 官方文档](https://mujoco.readthedocs.io/en/stable/python.html)
- [MuJoCo API Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

## 12. 后续知识

目前，我们已经完成了仿真模型和仿真数据的初始化。接下来，我们将学习如何打开 MuJoCo 的可视化窗口，真正看到已经加载的仿真场景。

下一节：CORE-004：可视化仿真环境（Viewer）。

## 13. 本节知识结构

![本节知识结构](../../assets/0-getting-started/3-create-data/本节知识结构.svg)

MjModel 决定仿真数据的结构，MjData 保存仿真运行中的具体状态。

## 14. 补充理解

一个模型可以对应多个仿真数据对象，这是 MuJoCo 采用 MjModel 与 MjData 分离设计的一个重要优势。

```python
model = mujoco.MjModel.from_xml_path("scene.xml")

data1 = mujoco.MjData(model)
data2 = mujoco.MjData(model)
data3 = mujoco.MjData(model)
```

![本节知识结构](../../assets/0-getting-started/3-create-data/本节知识结构_2.svg)

多个 MjData 可以共享同一个 MjModel，同时拥有各自独立的仿真状态。这也是后续实现并行仿真、批量数据采集和强化学习环境的重要基础。

目前只需要了解这种设计，不需要深入学习并行仿真。