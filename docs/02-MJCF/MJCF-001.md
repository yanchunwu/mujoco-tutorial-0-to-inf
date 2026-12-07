# MJCF-001：认识 MJCF 文件

<!--
知识资产登记
- 知识编号：MJCF-001
- 知识名称：认识 MJCF 文件
- 英文名称：Introduction to MuJoCo XML Format
- 知识层级：L1 原子知识
- 所属模块：MJCF 仿真环境建模
- 前置知识：CORE-002、CORE-003、CORE-004、CORE-P001
- 核心标签：<mujoco>
- 核心概念：XML、MJCF、模型描述、模型编译
- 示例文件：scene.xml、main.py
- 预计学习时间：10～15 分钟
- 验证状态：待本地运行验证
-->

在第一阶段的教程中，我们已经掌握了如何加载仿真模型、推进物理仿真、显示可视化画面以及控制仿真运行速度。

但是，在之前的所有教程中，我们使用的仿真环境都是预先编写好的 `scene.xml` 文件。

我们知道如何运行一个仿真世界，却还不知道如何创造一个仿真世界。

例如，如果我们希望在场景中增加一个桌子、改变球体的大小、创建一个机械臂，或者在场景中安装一个相机，应该如何实现？

这些需求都涉及 MuJoCo 的模型描述语言——MJCF。

从本节开始，我们将逐步学习如何通过 MJCF 从零构建自己的仿真环境。

## 1. 学习目标

- 理解什么是 XML。
- 理解什么是 MJCF。
- 掌握 MJCF 文件的基本组织结构。
- 掌握根标签 `<mujoco>` 的使用方法。
- 理解 MJCF 文件与 MjModel 之间的关系。
- 能够独立创建并加载一个最小的 MJCF 文件。

## 2. 前置知识

- CORE-002：加载 MuJoCo 仿真模型。
- CORE-003：创建 MuJoCo 仿真数据。
- CORE-004：启动托管 Viewer。
- CORE-P001：构建完整的交互式 MuJoCo 仿真程序。

## 3. 什么是 XML？

XML 的全称是 Extensible Markup Language，即可扩展标记语言。

XML 是一种用于描述和组织结构化信息的标记语言。

与 Python 不同，XML 通常不是用来描述程序的执行过程，而是用来描述数据的内容、属性以及层级关系。

例如：

```xml
<robot name="panda">
    <arm name="left_arm"/>
    <arm name="right_arm"/>
</robot>
```

这个 XML 示例描述了一个名为 `panda` 的机器人，其中包含两个机械臂。

这里只是用于说明 XML 的语法，并不是一个合法的 MuJoCo 机器人模型。

### 3.1 标签（Tag）

XML 使用标签描述不同类型的元素。

例如：

```xml
<robot>
</robot>
```

其中：

- `<robot>` 是开始标签。
- `</robot>` 是结束标签。

开始标签与结束标签之间可以包含其他内容。

### 3.2 属性（Attribute）

XML 可以通过属性描述元素的具体信息。

例如：

```xml
<robot name="panda">
</robot>
```

其中：

- `robot` 是标签名称。
- `name` 是属性名称。
- `panda` 是属性值。

XML 属性值需要使用引号包裹。

### 3.3 自闭合标签（Self-Closing Tag）

如果一个元素不包含其他内容，可以将开始标签与结束标签合并。

例如：

```xml
<robot name="panda"/>
```

它等价于：

```xml
<robot name="panda">
</robot>
```

在 MJCF 文件中，自闭合标签非常常见。

### 3.4 标签的嵌套关系

XML 可以通过标签嵌套表达层级关系。

例如：

```xml
<robot name="panda">

    <arm name="left_arm"/>

    <arm name="right_arm"/>

</robot>
```

在这个结构中，两个 `arm` 元素都是 `robot` 元素的子元素。

这种层级关系对于后续理解机器人刚体结构、关节连接关系以及局部坐标系非常重要。

### 3.5 XML 注释

XML 支持通过以下方式添加注释：

```xml
<!-- 这是一个注释 -->
```

例如：

```xml
<robot name="panda">

    <!-- 定义左机械臂 -->
    <arm name="left_arm"/>

    <!-- 定义右机械臂 -->
    <arm name="right_arm"/>

</robot>
```

注释用于帮助开发者理解文件内容，不会作为模型元素参与 MuJoCo 的模型编译。

## 4. 什么是 MJCF？

MJCF 的全称是 MuJoCo XML Format。

它是 MuJoCo 使用的一种基于 XML 的模型描述格式。

XML 提供了通用的语法规则，而 MJCF 在 XML 的基础上规定了用于描述物理仿真模型的具体标签、属性以及组织方式。

通过 MJCF，我们可以描述：

| 描述内容 | 对应标签或属性 |
|---|---|
| 仿真模型 | `<mujoco>` |
| 全局仿真参数 | `<option>` |
| 世界环境 | `<worldbody>` |
| 刚体 | `<body>` |
| 几何体 | `<geom>` |
| 关节 | `<joint>` |
| 执行器 | `<actuator>` |
| 传感器 | `<sensor>` |
| 相机 | `<camera>` |
| 外部资源 | `<asset>` |
| 光源 | `<light>` |

目前不需要记住这些标签的具体使用方法。

后续教程会将它们逐一拆解成独立的知识单元。

### 4.1 XML 与 MJCF 的关系

XML 是一种通用的标记语言，而 MJCF 是基于 XML 定义的、面向 MuJoCo 物理仿真的模型描述格式。

可以将两者的关系理解为：

- XML 规定如何书写结构化信息。
- MJCF 规定如何使用这些结构化信息描述物理世界。

因此，一个符合 XML 语法规则的文件，并不一定是一个合法的 MJCF 文件。

例如：

```xml
<hello>
    <world/>
</hello>
```

这是一个符合 XML 语法规则的文件，但不是一个合法的 MJCF 模型。

MuJoCo 只接受符合其模型描述规范的标签、属性及层级结构。

## 5. MJCF 的根标签

每一个完整的 MJCF 模型都需要使用 `<mujoco>` 作为根标签。

```xml
<mujoco>

</mujoco>
```

所有用于描述仿真模型的元素，都需要按照 MJCF 的规则组织在这个根元素内部。

### 5.1 核心标签

```xml
<mujoco model="my_scene">

</mujoco>
```

| 属性 | 说明 |
|---|---|
| 标签名称 | mujoco |
| 标签作用 | 定义完整 MJCF 模型的根元素 |
| model 属性 | 指定模型名称 |
| model 是否必须 | 否 |
| 默认模型名称 | MuJoCo Model |

其中：

```xml
model="my_scene"
```

用于为当前仿真模型指定一个名称。

这个名称与 XML 文件的文件名是两个不同的概念。

例如，一个名为 `scene.xml` 的文件，可以包含以下内容：

```xml
<mujoco model="my_first_simulation">

</mujoco>
```

此时：

- 文件名称：scene.xml。
- 模型名称：my_first_simulation。

修改模型名称不会直接改变物理仿真的行为。

## 6. 创建最小的 MJCF 文件

### 6.1 创建工程目录

创建一个名为 `mjcf_001` 的目录：

```text
mjcf_001/
├── scene.xml
└── main.py
```

### 6.2 编写 MJCF 文件

在 `scene.xml` 中写入以下内容：

```xml
<mujoco model="empty_scene">

</mujoco>
```

这是一个最小的 MJCF 模型。

其中没有定义任何几何体、机器人、关节或者其他物理对象。

我们首先从一个空的仿真世界开始，而不是直接编写复杂的仿真环境。

### 6.3 加载 MJCF 文件

在 `main.py` 中写入以下代码：

```python
import mujoco
import mujoco.viewer

# CORE-002：加载仿真模型
model = mujoco.MjModel.from_xml_path("scene.xml")

# CORE-003：创建仿真数据
data = mujoco.MjData(model)

# CORE-004：启动托管 Viewer
mujoco.viewer.launch(model, data)
```

这里直接复用第一阶段已经掌握的知识。

由于本节主要关注 MJCF 文件本身，因此使用更加简单的托管 Viewer，不需要重新编写完整的物理仿真循环。

### 6.4 运行程序

在当前工程目录下执行：

```bash
python main.py
```

在具有图形显示环境且 MuJoCo 安装正常的情况下，预期会打开一个没有用户定义几何物体的仿真窗口。

虽然场景中没有任何物体，但我们已经成功定义并加载了一个 MuJoCo 仿真模型。

这就是后续构建所有复杂仿真环境的起点。

## 7. 理解 MJCF 与 MjModel 的关系

在 CORE-002 中，我们学习了以下代码：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
```

当时我们只需要知道，这行代码能够从 XML 文件中加载仿真模型。

现在，我们可以进一步理解这个过程。

MJCF 文件本身是一种文本形式的模型描述。

MuJoCo 需要对其中的标签、属性和层级结构进行解析，并将模型描述编译为物理仿真器可以直接使用的数据结构。

最终得到的就是 `MjModel`。

整个过程可以表示为：

```mermaid
flowchart TD
    A[MJCF 文件] --> B[解析 XML]
    B --> C[解析 MJCF 模型描述]
    C --> D[编译仿真模型]
    D --> E[MjModel]
    E --> F[创建 MjData]
    E --> G[物理仿真]
    F --> G
```

因此，以下三个对象承担不同的职责：

| 对象 | 存储形式 | 主要职责 |
|---|---|---|
| MJCF | XML 文本 | 描述仿真世界 |
| MjModel | 编译后的模型数据结构 | 保存模型结构和物理参数 |
| MjData | 运行时数据结构 | 保存仿真状态和计算结果 |

可以将它们理解为：

- MJCF 是仿真世界的设计图纸。
- MjModel 是根据设计图纸构建的仿真模型。
- MjData 是这个仿真世界在运行过程中的状态记录及计算工作空间。

需要注意的是，修改磁盘上的 MJCF 文件，并不会自动修改已经加载到内存中的 `MjModel`。

如果修改了 MJCF 文件，通常需要重新加载模型，才能使这些修改生效。

## 8. 认识完整 MJCF 文件的基本结构

虽然本节只需要掌握 `<mujoco>` 根标签，但我们可以提前了解一个 MJCF 文件的整体组织方式。

例如：

```xml
<mujoco model="example_scene">

    <!-- 全局仿真参数 -->
    <option/>

    <!-- 外部资源 -->
    <asset/>

    <!-- 默认属性 -->
    <default/>

    <!-- 世界环境 -->
    <worldbody/>

    <!-- 执行器 -->
    <actuator/>

    <!-- 传感器 -->
    <sensor/>

</mujoco>
```

这些元素分别负责描述仿真模型的不同部分。

```mermaid
flowchart TD
    A[mujoco] --> B[option]
    A --> C[asset]
    A --> D[default]
    A --> E[worldbody]
    A --> F[actuator]
    A --> G[sensor]
```

这些标签并不是每一个 MJCF 文件都必须包含的。

我们可以根据具体的仿真需求，逐步增加对应的模型描述模块。

例如：

- 需要修改重力时，学习 `option`。
- 需要创建物体时，学习 `worldbody` 和 `geom`。
- 需要创建机器人时，学习 `body` 和 `joint`。
- 需要导入三维模型时，学习 `asset` 和 `mesh`。
- 需要控制机器人时，学习 `actuator`。

本节暂时不展开这些标签的具体属性。

## 9. 参数实验

### 实验一：修改模型名称

将：

```xml
<mujoco model="empty_scene">

</mujoco>
```

修改为：

```xml
<mujoco model="my_first_scene">

</mujoco>
```

重新运行程序。

预期结果：模型仍然能够正常加载，仿真场景的物理内容没有发生变化。

这说明 `model` 属性用于指定模型名称，而不是定义物理场景的具体内容。

### 实验二：使用自闭合标签

将整个 XML 文件修改为：

```xml
<mujoco/>
```

重新运行程序。

预期结果：模型仍然能够正常加载。

这是因为当前根元素没有包含任何子元素，因此可以使用自闭合标签。

### 实验三：省略模型名称

将 XML 文件修改为：

```xml
<mujoco>

</mujoco>
```

重新运行程序。

预期结果：模型仍然能够正常加载。

这说明 `model` 属性不是必须设置的。

### 实验四：使用错误的根标签

将 XML 文件修改为：

```xml
<scene>

</scene>
```

重新运行程序。

此时，MuJoCo 将无法正常加载该模型。

虽然这个文件符合 XML 的基本语法规则，但它不符合 MJCF 的模型描述规范。

### 实验五：使用不支持的子标签

将 XML 文件修改为：

```xml
<mujoco>

    <hello/>

</mujoco>
```

重新运行程序。

预期会出现 MJCF 模型解析或规范检查相关的错误。

具体错误信息可能因 MuJoCo 版本而有所不同。

这个实验说明，MJCF 不仅要求 XML 语法正确，还要求标签名称及其所在位置符合 MuJoCo 的模型描述规范。

## 10. 常见问题

### MJCF 文件必须使用 .xml 后缀吗？

MJCF 通常使用 `.xml` 作为文件后缀。

这是最常见、最便于管理的文件命名方式。

文件是否能够被正确解析，主要取决于其内容是否符合对应的模型格式，而不是仅仅取决于文件后缀。

### MJCF 是一种编程语言吗？

通常不将 MJCF 视为通用编程语言。

它是一种声明式的模型描述格式。

Python 主要负责描述程序如何运行，而 MJCF 主要负责描述仿真世界包含什么以及这些对象具有什么属性。

### MJCF 文件中的缩进会影响仿真结果吗？

普通标签之间的缩进和换行通常不会影响 MJCF 模型的含义。

例如：

```xml
<mujoco>
    <worldbody/>
</mujoco>
```

与：

```xml
<mujoco><worldbody/></mujoco>
```

表达的是相同的模型结构。

但是，合理的缩进能够显著提高复杂模型的可读性，因此建议始终保持清晰的层级缩进。

### MJCF 文件可以直接执行吗？

不能像 Python 脚本一样直接执行。

MJCF 文件需要由 MuJoCo 解析和编译，生成仿真模型之后，才能用于物理仿真。

例如：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
```

### MJCF 与 URDF 有什么区别？

URDF 和 MJCF 都可以用于描述机器人模型。

URDF 主要面向机器人结构、关节及相关属性的描述，在 ROS 生态中广泛使用。

MJCF 则是 MuJoCo 原生的模型描述格式，能够描述机器人、环境、物理属性、执行器、传感器以及其他仿真相关配置。

MuJoCo 也支持加载一定范围内的 URDF 模型。

本系列教程优先学习 MJCF，以便充分利用 MuJoCo 原生的建模能力。

### 修改 XML 文件后，为什么 Viewer 中没有变化？

因为已经加载的 `MjModel` 不会自动跟随磁盘上的 XML 文件变化。

在当前教程的程序结构下，需要关闭程序，重新加载修改后的 XML 文件。

## 11. 本节总结

本节需要掌握的核心标签只有一个：

```xml
<mujoco>

</mujoco>
```

可以通过 `model` 属性为模型指定名称：

```xml
<mujoco model="my_scene">

</mujoco>
```

然后复用之前学习的模型加载方法：

```python
model = mujoco.MjModel.from_xml_path("scene.xml")
```

本节建立了三个重要概念：

- XML：用于组织结构化信息的标记语言。
- MJCF：基于 XML 的 MuJoCo 模型描述格式。
- MjModel：经过解析与编译后得到的仿真模型。

从现在开始，我们可以通过不断向 `<mujoco>` 根元素中添加新的模型描述模块，逐步构建更加复杂的仿真世界。

## 12. 掌握标准

- [ ] 理解 XML 的基本语法。
- [ ] 能够区分标签、属性和属性值。
- [ ] 理解自闭合标签。
- [ ] 理解 XML 标签的嵌套关系。
- [ ] 能够编写 XML 注释。
- [ ] 理解 XML 与 MJCF 的区别。
- [ ] 能够独立创建最小 MJCF 文件。
- [ ] 能够使用 model 属性指定模型名称。
- [ ] 理解 MJCF、MjModel 和 MjData 之间的关系。
- [ ] 能够通过 Python 加载自己编写的 MJCF 文件。

## 13. 参考资料

- [MuJoCo 官方文档 — Modeling](https://mujoco.readthedocs.io/en/stable/modeling.html)
- [MuJoCo 官方文档 — XML Reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html)
- [MuJoCo 官方文档 — Python Bindings](https://mujoco.readthedocs.io/en/stable/python.html)

## 14. 后续知识

目前，我们已经能够从零创建一个最小的 MuJoCo 仿真世界。

虽然这个世界中还没有任何物体，但是它已经具备了一个完整 MJCF 模型所需要的基本结构。

接下来，我们首先需要定义这个世界所遵循的全局物理仿真参数。

例如：

- 世界中的重力方向是什么？
- 重力加速度是多少？
- 每一次物理仿真推进多长时间？
- 如何构建一个无重力的仿真世界？

这些问题都可以通过 `<option>` 标签中的相关属性进行配置。

下一节：MJCF-002：定义仿真全局参数。

## 15. 本节核心知识图解

1. XML 的基本语法结构

![本节知识结构](../../assets/02-MJCF/MJCF-001/grammar.svg)

掌握标签、属性、属性值和嵌套关系，就具备了阅读 MJCF 文件的基本能力。

1. 从模型描述到物理仿真

![本节知识结构](../../assets/02-MJCF/MJCF-001/flow.svg)

MJCF 负责描述世界，MjModel 保存模型，MjData 保存运行时数据，物理引擎负责推进世界的演化。