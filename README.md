# Data Query Agent 智能问数

基于 **LangGraph + NL2SQL** 的自然语言数据查询系统：用户输入中文问题，系统自动召回元数据、生成并校验 SQL、查询数仓，最终以 SSE 流式返回进度与结果。

## 目录结构

```
data-query/
├── data-agent/            # 后端（FastAPI + LangGraph）
│   ├── app/
│   │   ├── agent/         # LangGraph 图与 12 个节点
│   │   ├── api/           # /api/query 流式接口
│   │   ├── clients/       # MySQL / Qdrant / ES / Embedding 客户端
│   │   ├── repositories/  # 元数据、向量、全文检索仓储层
│   │   ├── services/      # 元数据知识构建与查询编排
│   │   └── scripts/       # build_meta_knowledge.py 知识构建脚本
│   ├── conf/              # app_config.yaml 运行配置、meta_config.yaml 表结构配置
│   ├── prompts/           # 各节点提示词
│   └── main.py            # FastAPI 入口
└── data-agent-fronted/    # 前端（Vue3 + Vite）
```

## 处理流程

`提取关键词 → 并行召回（字段 / 指标 / 指标值）→ 合并召回结果 → 表过滤 + 指标过滤 → 补充上下文 → 生成 SQL → 校验 SQL →（失败则纠错）→ 执行 SQL`

召回链路：字段和指标走向量库 Qdrant，指标值走向全文检索 Elasticsearch；元数据与数仓分别走两个 MySQL 库。

## 技术栈

后端：FastAPI、LangGraph、LangChain、DeepSeek、Qdrant、Elasticsearch、MySQL、SQLAlchemy、loguru、OmegaConf
前端：Vue 3、Vite

## 快速开始

后端：

```bash
cd data-agent
uv sync
# 修改 conf/app_config.yaml：数据库、Qdrant、ES、Embedding 地址与 LLM api_key
uv run python -m app.scripts.build_meta_knowledge   # 首次构建元数据知识库
uv run python main.py                               # 启动服务
```

前端：

```bash
cd data-agent-fronted
npm install
npm run dev
```

## 说明

- `conf/app_config.yaml` 中的 IP、库密码、LLM API Key 已替换为占位值，部署前需按本地环境填写。
- `conf/meta_config.yaml` 定义了示例数仓（订单、客户、地区、商品等维度表）的表与字段元数据，可按自己的库改写。
