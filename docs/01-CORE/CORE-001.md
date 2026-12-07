<!-- 知识资产登记
属性	内容
知识编号	CORE-001
知识名称	安装 MuJoCo
知识层级	L1 原子知识
所属模块	CORE 仿真核心
前置知识节点	无
核心命令	pip install mujoco
示例文件	check_installation.py
预计学习时间	5～10 分钟
后续依赖节点	CORE-002
验证状态	待本地运行验证 -->

# CORE-001：安装 MuJoCo

## 1. 学习目标

- 掌握 MuJoCo Python 软件包的安装方法。
- 理解 MuJoCo Python 软件包与底层物理引擎之间的关系。
- 能够验证 MuJoCo 是否安装成功。

## 2. 前置知识

- 已安装 Python。
- 了解如何使用终端执行命令。

## 3. 安装 MuJoCo

MuJoCo 官方推荐通过 Python 软件包索引（PyPI）安装 MuJoCo。

打开终端，执行以下命令：

```bash
pip install mujoco
```

安装完成后，即可在 Python 程序中使用 MuJoCo。

**注意：** MuJoCo Python 软件包已经包含 MuJoCo 底层库，因此不需要额外下载或单独安装 MuJoCo 物理引擎。

## 4. 理解安装命令

| 命令组成 | 含义 |
|---|---|
| `pip` | Python 软件包管理工具 |
| `install` | 安装指定的软件包 |
| `mujoco` | 需要安装的软件包名称 |

通过这一条命令，我们就能够获得 MuJoCo 底层库及其 Python 接口。

## 5. 验证安装

创建一个名为 `check_installation.py` 的 Python 文件，输入以下代码：

```python
import mujoco

print(mujoco.__version__)
```

在终端运行：

```bash
python check_installation.py
```

如果程序能够正常输出 MuJoCo 的版本号，且没有出现异常，则说明当前 Python 环境已经能够正常导入 MuJoCo。

其中：

- `import mujoco`：导入 MuJoCo Python 软件包。
- `mujoco.__version__`：获取当前安装的 MuJoCo 软件包版本。

## 6. 常见问题

### ModuleNotFoundError: No module named 'mujoco'

该错误表示当前运行程序的 Python 环境中没有找到 MuJoCo 软件包。

可能是安装软件包时使用的 Python 环境与运行程序时使用的 Python 环境不一致。

可以尝试使用以下命令安装：

```bash
python -m pip install mujoco
```

这种方式能够明确使用当前 `python` 命令对应的 Python 解释器执行安装操作。

## 7. 掌握标准

- [ ] 能够独立安装 MuJoCo。
- [ ] 知道不需要额外安装 MuJoCo 底层库。
- [ ] 能够在 Python 中导入 MuJoCo。
- [ ] 能够查看当前安装的 MuJoCo 版本。

## 8. 参考资料

- [MuJoCo 官方 Python 文档](https://mujoco.readthedocs.io/en/stable/python.html)
- [MuJoCo PyPI 软件包](https://pypi.org/project/mujoco/)

## 9. 后续知识

完成 MuJoCo 安装之后，我们将学习如何加载一个 MuJoCo 模型，将场景描述文件转换为仿真器能够使用的模型对象。

下一节：CORE-002：加载 MuJoCo 模型。

## 10. 本节知识结构

![本节知识结构](../../assets/0-getting-started/1-installation/本节知识结构.svg)

通过 pip 一次性安装 Python 接口及其底层库，无须分别安装。