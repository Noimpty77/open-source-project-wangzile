# 简易计算器（Python）

## 项目背景

本项目是《开源软件开发》课程的课程项目，提供一个轻量级的四则运算模块和 pytest 单元测试，用于演示 Git、GitHub Issue、分支、Pull Request 和代码审查的完整开源协作流程。

## 功能特性

- 支持整数和浮点数的加、减、乘、除运算；
- 除法运算返回浮点数结果；
- 提供 pytest 单元测试，便于回归验证；
- 通过 GitHub Actions 在 push 和 Pull Request 时自动运行测试。

## 技术栈

- Python 3.11+
- pytest
- GitHub Actions

## 项目结构

```text
.
├── .github/workflows/ci.yml   # GitHub Actions 测试工作流
├── .gitignore                 # 忽略测试缓存、虚拟环境和敏感文件
├── CONTRIBUTING.md            # 贡献指南
├── LICENSE                    # MIT 许可证
├── README.md                  # 项目说明
├── calculator.py              # 四则运算核心模块
├── requirements.txt           # 测试依赖
└── test_calculator.py         # pytest 单元测试
```

## 运行环境

- 操作系统：Windows 10/11 或 Linux
- Python 3.11 及以上
- pytest（通过 requirements.txt 安装）

## 安装与运行

```bash
python -m pip install -r requirements.txt
python -c "from calculator import add, divide; print(add(1, 2)); print(divide(5, 2))"
```

## 使用方法

```python
from calculator import add, subtract, multiply, divide

print(add(1, 2))        # 3
print(subtract(5, 2))   # 3
print(multiply(3, 4))   # 12
print(divide(5, 2))     # 2.5
```

## 异常行为

- `divide(a, 0)` 会抛出 `ZeroDivisionError`，调用方应检查除数或捕获该异常。

## 测试

```bash
python -m pytest -v
```

测试覆盖加、减、乘、除、非整除除法和除零异常；提交 Pull Request 前请确保全部测试通过。

## 许可证

本项目使用 MIT 许可证，详见 [LICENSE](LICENSE)。

## 参与贡献

欢迎通过 Issue 提出问题或改进建议，也欢迎 Fork 后提交 Pull Request。提交 Issue 和 Pull Request 的具体规范见 [CONTRIBUTING.md](CONTRIBUTING.md)。
