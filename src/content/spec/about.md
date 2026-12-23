# About

::github{repo="vaezc/vaezc.github.io"}

## 关于我

有过 iOS 开发经验，现在深耕 Web 全栈与 AI 工程落地，喜欢研究新技术，喜欢分享技术，喜欢记录生活。

## 代表项目

### AI Workspace（`ai-fullstack`）— 生产级 AI 全栈工作台

一套面向真实企业服务与个人知识协作的 AI 全栈 Monorepo（`Next.js 15 + TypeScript` / `FastAPI + Python` / `PostgreSQL + pgvector` / `Redis` / 独立 `PaddleOCR` 服务），聚焦生产环境下的工程闭环而非聊天套壳 Demo：

- **多模态 Hybrid RAG**：`pgvector` HNSW 语义检索 + BM25 词法 RRF 融合 + 可插拔 Rerank，独立 OCR Worker 异步解析与页码溯源（16 条黄金集实测 Hybrid `Recall@3 = 100.0%`、`MRR@3 = 96.9%`）。
- **ReAct Agent + HITL 审批 + RBAC/SoD**：读写工具分级隔离，写操作挂起审批并带 `SELECT ... FOR UPDATE` 行锁防并发重入（`409` 幂等），企业服务工单内置职责分离（SoD）硬校验。
- **流式 Generative UI 与标准 MCP Server**：服务端增量流式 JSON 编译器 + 白名单零 XSS 交互原语；同时支持 Streamable HTTP 与 Stdio 两种 MCP 协议传输。
- **可验证工程质量资产**：内置 **70 条自动化 Eval 套件**（含 Harbor 风格隔离沙箱状态/轨迹/权限评测与 `--live` 实调大模型模式）、脱敏失败 Trace 排查复盘，以及本地实测延迟与 Token 成本压测基准。

👉 [查看项目详细介绍与实测数据](/posts/ai-fullstack-workspace/)
