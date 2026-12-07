<!-- 知识资产登记
属性	内容
知识编号	CORE-002
知识名称	加载 MuJoCo 仿真模型
英文名称	Loading a Model
知识层级	L1 原子知识
前置知识	CORE-001
核心对象	MjModel
核心 API	from_xml_path()、from_xml_string()
示例文件	scene.xml、load_model.py
预计学习时间	10～15 分钟
验证状态	待本地运行验证 -->

# CORE-002：加载 MuJoCo 仿真模型

## 1. 学习目标

- 了解 MuJoCo 如何描述一个仿真场景。
- 理解 `MjModel` 的基本含义。
- 掌握从 XML 文件加载模型的方法。
- 掌握从 XML 字符串加载模型的方法。

## 2. 前置知识

- CORE-001：安装 MuJoCo。

## 3. 什么是仿真模型？

在进行机器人仿真之前，我们首先需要告诉仿真器：

- 场景中有哪些物体？
- 物体具有怎样的几何形状？
- 物体位于什么位置？
- 机器人具有怎样的结构？
- 物体具有怎样的物理属性？

MuJoCo 使用 MJCF（MuJoCo Modeling XML Format）描述这些信息。

MJCF 是一种基于 XML 的模型描述格式，可以用于描述机器人、物体、关节、相机、传感器以及物理环境。

MuJoCo 通过读取并编译 MJCF，将其转换为 `MjModel` 对象。

`MjModel` 保存了仿真模型的结构和参数，是后续进行物理仿真、机器人控制以及场景渲染的基础。

## 4. 从 XML 文件加载模型

### 4.1 准备模型文件

首先创建一个名为 `scene.xml` 的文件：

```xml
<mujoco>
    <worldbody>
        <geom type="plane" size="1 1 0.1"/>
        <geom type="sphere" size="0.1" pos="0 0 0.5"/>
    </worldbody>
</mujoco>
```

这个文件描述了一个简单的场景，其中包含一个地面和一个球体。

目前不需要掌握 XML 中每个标签的具体含义，只需要知道它是 MuJoCo 的场景描述文件。

后续将通过独立的 MJCF 知识模块学习如何编写和修改这些内容。

### 4.2 加载模型

创建一个名为 `load_model.py` 的 Python 文件：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("scene.xml")
```

此时的文件目录结构为：

```text
CORE-002/
├── scene.xml
└── load_model.py
```

在该目录下运行：

```bash
python load_model.py
```

如果程序没有报错，则说明模型已经成功加载。

### 4.3 核心 API

```python
mujoco.MjModel.from_xml_path(filename)
```

| 属性 | 说明 |
|---|---|
| 功能 | 从 XML 文件加载并编译模型 |
| 输入 | XML 文件路径 |
| 输入类型 | str |
| 输出 | 编译后的模型对象 |
| 输出类型 | mujoco.MjModel |

## 5. 从 XML 字符串加载模型

除了读取独立的 XML 文件，MuJoCo 也支持直接从 Python 字符串加载模型。

```python
import mujoco

xml = """
<mujoco>
    <worldbody>
        <geom type="plane" size="1 1 0.1"/>
        <geom type="sphere" size="0.1" pos="0 0 0.5"/>
    </worldbody>
</mujoco>
"""

model = mujoco.MjModel.from_xml_string(xml)
```

这种方式不需要创建独立的 XML 文件，适合编写简单的测试程序和教学示例。

### 核心 API

```python
mujoco.MjModel.from_xml_string(xml)
```

| 属性 | 说明 |
|---|---|
| 功能 | 从 XML 字符串加载并编译模型 |
| 输入 | XML 格式的字符串 |
| 输入类型 | str |
| 输出 | 编译后的模型对象 |
| 输出类型 | mujoco.MjModel |

## 6. 验证模型是否加载成功

在模型加载完成后，可以通过以下代码查看模型的基本信息：

```python
print(type(model))
print(model.nbody)
print(model.ngeom)
```

预期输出：

```text
<class 'mujoco._structs.MjModel'>
1
2
```

其中：

- `type(model)`：查看模型对象的数据类型。
- `model.nbody`：查看模型中的 body 数量，包括 world body。
- `model.ngeom`：查看模型中的几何体数量。

当前场景包含一个 world body，以及地面和球体两个几何体。

需要注意的是，此时的球体没有独立的可运动 body 或 joint，因此它是静态的，不会自由下落。

## 7. 两种加载方式的区别

| 对比项 | from_xml_path | from_xml_string |
|---|---|---|
| 输入 | XML 文件路径 | XML 字符串 |
| 独立 XML 文件 | 需要 | 不需要 |
| 适用场景 | 正式工程、复杂模型 | 简单实验、教学示例 |
| 返回对象 | MjModel | MjModel |

两种方法最终都会生成 `MjModel` 对象。

在后续正式的机器人仿真工程中，通常推荐将 XML 文件与 Python 程序分开管理。

## 8. 常见问题

### XML 文件路径错误

如果 MuJoCo 无法找到指定的 XML 文件，需要检查文件是否存在，以及程序运行时的工作目录是否正确。

### XML 格式错误

如果 XML 标签没有正确闭合，或者使用了不合法的属性，MuJoCo 将无法完成模型编译。

### 加载模型后没有出现窗口

这是正常现象。

加载模型仅仅是将模型描述转换为程序中的 `MjModel` 对象，并不会自动启动可视化窗口，也不会推进物理仿真。

## 9. 本节总结

本节需要掌握的核心代码只有两种：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
```

或者：

```python
model = mujoco.MjModel.from_xml_string(xml)
```

两者都是将 XML 格式的模型描述转换为 MuJoCo 的模型对象。

## 10. 掌握标准

- [ ] 知道 MJCF 是 MuJoCo 的模型描述格式。
- [ ] 理解 MjModel 的基本作用。
- [ ] 能够独立从 XML 文件加载模型。
- [ ] 能够独立从 XML 字符串加载模型。
- [ ] 知道加载模型不等于运行仿真。

## 11. 参考资料

- [MuJoCo Python 官方文档](https://mujoco.readthedocs.io/en/stable/python.html)
- [MuJoCo Modeling 官方文档](https://mujoco.readthedocs.io/en/stable/modeling.html)

## 12. 后续知识

目前我们已经拥有了仿真模型，但还没有创建用于保存仿真运行状态的数据对象。

下一节：CORE-003：创建仿真数据（MjData）。

## 13. 本节知识结构

![本节知识结构](../../assets/0-getting-started/2-load-scene/本节知识结构.svg)

两种不同的输入方式，得到相同类型的模型对象。