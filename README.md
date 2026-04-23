# 🚀 Python Project Template (src Layout)

> **一个遵循 2026 工业级标准的 Python 项目脚手架。** > 采用 `src` 布局，实现源码与环境的物理隔离，内置开发规范，开箱即用。

---

## 📂 目录结构说明

```text
├── configs/          # 配置文件 (YAML, JSON, .env)
├── scripts/          # 临时工具、数据处理脚本
├── src/              # 核心源码目录 (Sources Root)
│   └── base_lib/     # 项目包名 (Copy 后请修改此文件夹名)
│       └── __init__.py 
#将文件变为一个python包，Python 会认定这个文件夹是一个 “Python 包”。只有这样，你才能在其他地方使用 import 语句来导入这个文件夹里的代码。
#当你执行 import 你的文件夹名 时，Python 会第一时间自动运行这个文件夹里的 __init__.py 代码
├── tests/            # 单元测试 (Pytest)
├── .gitignore        # 万金油级别的 Git 忽略配置
├── pyproject.toml    # 中央控制台 (项目元数据与构建规则)
├── README.md         # 项目门面 (你现在看到的文件)
└── requirements.txt  # 环境入口 (关联虚拟环境与本地源码)