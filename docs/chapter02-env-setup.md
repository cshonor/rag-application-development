# 第 2 章：环境搭建

## 本章目标

- 创建虚拟环境并安装 `requirements.txt`。
- 配置 `.env`（API 密钥等），确认不会被 Git 跟踪。

## 步骤

1. `python -m venv .venv`
2. 激活虚拟环境（Windows：`.\.venv\Scripts\Activate.ps1`）
3. `pip install -r requirements.txt`
4. 复制 `.env.example` 为 `.env` 并填入密钥（若仓库提供 example 文件）

## 笔记

（环境坑点、版本锁定原因等写在这里。）
