# RAG 学习仓库

本仓库用于系统学习检索增强生成（RAG）：结构化笔记、可运行示例与交互式实验。

## 目录结构

```
├── README.md               # 项目总览、学习进度、环境说明
├── docs/                   # 结构化学习笔记（对应每章内容）
├── code/                   # 书中示例代码复刻
│   ├── 01-simple-rag/
│   ├── 02-vector-db/
│   ├── 03-advanced-rag/
│   └── 04-project/
├── assets/                 # 笔记配图、架构图、流程图
├── requirements.txt
├── .gitignore
└── notebooks/              # Jupyter 交互式笔记
```

## 环境说明

- **Python**：建议 3.10+（与常见向量库、LangChain 等生态兼容较好）。
- **虚拟环境**：在项目根目录执行 `python -m venv .venv`，激活后 `pip install -r requirements.txt`。
- **密钥**：API Key 等放在 `.env`，勿提交仓库（见 `.gitignore`）。

## 学习进度

| 章节 | 主题           | 笔记 | 代码 | 状态 |
|------|----------------|------|------|------|
| 01   | 导论           | docs/chapter01-intro.md | code/01-simple-rag/ | 未开始 |
| 02   | 环境搭建       | docs/chapter02-env-setup.md | — | 未开始 |
| 03   | 基础概念       | docs/chapter03-basics.md | — | 未开始 |
| …    | 按需补充       | docs/ | code/ | — |

将「状态」更新为进行中/已完成即可跟踪进度。

## 下一步

1. 阅读 `docs/chapter02-env-setup.md` 完成本地环境。
2. 从 `code/01-simple-rag/` 跑通最小 RAG 流程。
3. 在 `notebooks/` 中边写边实验。
