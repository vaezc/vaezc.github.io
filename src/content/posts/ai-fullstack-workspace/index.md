---
title: AI Workspace（ai-fullstack）：面向生产级工程落地的 AI 全栈工作台
published: 2026-12-23
description: 一套基于 Next.js + FastAPI + PostgreSQL/pgvector + Redis 的生产级 AI 全栈工作台：内置 Hybrid RAG、ReAct + HITL 审批流（RBAC/SoD）、流式 Generative UI 编译器、标准 MCP Server、70 条自动化 Eval 套件与实测延迟/成本基准。
image: workspace-chat.png
tags: ["AI Engineering", "Full-Stack", "RAG", "Agent", "MCP", "Next.js", "FastAPI"]
category: AI 工程
---

> **项目定位**：面向真实企业服务与个人知识协作场景的 AI 全栈 Monorepo（`Next.js 15 + TypeScript` / `FastAPI + Python` / `PostgreSQL + pgvector` / `Redis` / 独立 `PaddleOCR` 文档解析服务）。  
> 不做「只有聊天框截图」的套壳 Demo，重点解决生产环境下 **召回精度、写操作安全、流式交互、可观测性与自动化评测** 五类核心工程问题。

![AI Workspace 对话驾驶舱：ReAct 工具轨迹、流式 Generative UI 试算器与 Live Workbench 引用抽屉](workspace-chat.png)

---

## 核心技术亮点

### 1. 多模态 Hybrid RAG：解决精确错误码漏召回
- 支持 PDF（≤ 30 页）/ PNG / JPEG / Markdown / TXT 上传，独立 `PaddleOCR / PaddleX (PP-StructureV3)` 解析服务配合持久化异步 `Document Worker` 完成解析、切片与向量入库。
- **双路混合检索 + RRF 融合**：在 `pgvector` HNSW（768 维）语义检索之外，叠加中英文混合 BM25 词法打分与 RRF（`k=60`）融合，并支持可插拔 Reranker；解决纯向量检索对精确业务标识（如 `ERR-VPN-403`、工单号）漏召回的痛点。
- 回答内联页码引用，可一键定位原文档片段。

![多模态 Hybrid RAG 知识库：支持 PDF/图片 OCR 解析、一键导入企业制度样板与原文溯源](workspace-knowledge.png)

### 2. ReAct 多步 Agent Runtime + HITL 行锁幂等 + RBAC/SoD
- **读写权限硬隔离**：
  - 只读工具（`search_knowledge_base`、`list_my_tickets`、`list_my_memories`）在 `max_steps` 护栏内自动闭环，实时通过 SSE 推送 `event: tool_step` 轨迹；
  - 敏感写操作（写入长期记忆、保存知识库笔记、提交 IT/HR/行政服务工单）强制触发 `event: interrupt` 挂起并释放数据库连接，交由用户复核或编辑后确认执行。
- **并发防重入与状态对账**：`POST /agent/runs/{id}/resume` 使用 PostgreSQL `SELECT ... FOR UPDATE` 行锁串行化并发请求，重复提交返回 `HTTP 409`，并同步回写历史中断消息终态，刷新不复现审批按钮。
- **企业工单 RBAC 与职责分离（SoD）**：区分 `employee` / `approver` / `admin` 角色，后端硬拦截发起人自审（`HTTP 403`），完整记录审批流转时间线，支持服务端分页与状态筛选。

![企业服务工单台账：RBAC 审批人视角、SoD 职责分离、流转记录与服务端分页筛选](workspace-tickets.png)

### 3. 流式 Generative UI 编译器（零 XSS 白名单原语）
- 服务端实现增量流式编译器 `StreamingUiCompiler`：在 SSE 流式输出期间对未闭合 JSON 进行实时自动修复并推送 `event: ui_patch`，端侧渐进渲染交互组件（差旅试算器、办理清单、对比表、工单快捷动作卡）。
- 严格白名单组件类型校验 + `<script>` / 非法 `iframe` / 畸形载荷安全拦截与自动降级，杜绝任意 HTML 注入风险。

### 4. Context Engineering 与跨会话长期记忆
- **前缀缓存友好的上下文预算器**：按 `System → 长期记忆 → RAG 切片 → 对话历史` 优先级动态裁剪并支持缓存友好型压缩，控制长对话 Token 膨胀。
- **结构化长期记忆生命周期**：基于 `pgvector` 实现跨会话记忆召回，并支持后台自动整合（`ADD` / `UPDATE` / `DELETE` / `NOOP` 四类裁决），拒绝重复冗余与临时隐私污染。

### 5. 标准 MCP Server（Streamable HTTP + Stdio）
- 原生实现 JSON-RPC 2.0 MCP 协议（`2025-03-26`），同时提供 **Streamable HTTP (`POST /mcp`)** 与 **Stdio CLI** 两种传输方式，可将知识库检索、工单查询、长期记忆及 HITL 提单能力直接接入 Claude Code / Cursor 等外部 Agent 客户端。

### 6. Agent Cockpit 交互体验与 Developer Mode 全链路可观测
- 摒弃通用黑底渐变 AI 模板，采用暖纸张编辑感设计系统（分层 Surface / Selection / 语义状态 Design Token），搭配左侧 Activity Rail、右侧 Live Workbench 上下文抽屉与 `⌘K` 全局命令面板。
- 侧边栏一键开启 **Developer Mode**：实时查看 `/health/ready` 探活、`request_id` 全链路步骤、SQL 事务时间线、Token 用量统计以及 `pgvector` 召回调试台。

---

## 硬核工程验证（Evals · 压测 · 失败复盘）

项目内置三套可复现的工程验证资产，避免「只靠肉眼测几句对话」：

### 1. 70 条自动化评测套件（4 大维度一键回归）

| 评测维度 | 用例规模 | 核心验证指标 | 实测结果 |
| --- | ---: | --- | --- |
| **RAG 混合检索** | 16 条查询 / 14 篇语料 | Vector vs BM25 vs Hybrid RRF (`Recall@3` / `MRR@3`) | `Recall@3 = 100.0%`，`MRR@3 = 96.9%` |
| **长期记忆黄金集** | 20 条（10 抽取 + 10 合并） | 抽取误报率、临时隐私过滤、`ADD/UPDATE/DELETE/NOOP` 目标 ID 精度 | 离线 Schema/评分门禁通过，支持 `--mode live` 实测 |
| **Agent 路由与 UI 编译器** | 20 条 | 工具路由、引用清洗、流式半截 JSON 闭合、Prompt 注入与 XSS 拦截 | `20 / 20 (100.0%)` |
| **Harbor 风格隔离沙箱** | 14 个端到端场景 | 确定性终态 DB 校验、工具轨迹有序性、HITL 409 幂等、RBAC/SoD 与多租户隔离 | `14 / 14 (100.0%)`，支持 `--live` 实调大模型与基线回归比对 |

### 2. 本地实测延迟与成本基准

| 压测链路 | 样本量 | P50 延迟 | P95 延迟 | 吞吐量 |
| --- | ---: | ---: | ---: | ---: |
| Hybrid RAG 检索（100 chunks，BM25 + RRF） | 80 | `3.223 ms` | `3.635 ms` | `306.8 QPS` |
| Hybrid RAG 检索（500 chunks，BM25 + RRF） | 80 | `16.696 ms` | `19.358 ms` | `59.0 QPS` |
| `StreamingUiCompiler` 流式编译 + XSS 过滤 | 200 | `0.501 ms` | `0.660 ms` | `1913.8 ops/s` |
| Sandbox Agent 全链路（ReAct + HITL + RBAC/SoD） | 70 | `1.187 ms` | `1.947 ms` | `924.9 ops/s` |

- **Token 成本核算（按真实 Prompt + 6 工具 Schema 实测，缓存未命中参考价）**：纯对话约 `¥1.81 / 千轮`，RAG Top-3 + 记忆约 `¥2.44 / 千轮`，ReAct + HITL 工单草拟约 `¥4.49 / 千轮`。

### 3. 脱敏失败 Trace 排查复盘
沉淀了 3 篇基于真实修复提交的工程复盘：
1. **工单职责分离（SoD）缺陷**：发起人可自审自结单 → 重构状态机与 RBAC/SoD 403 硬拦截，并固化进沙箱回归门禁。
2. **HITL 并发双击重入与刷新卡片复现**：并发审批重复落库 → `SELECT ... FOR UPDATE` 行锁 + `409` 幂等 + 中断消息终态对账。
3. **精确错误码纯向量漏召回**：`ERR-VPN-403` 被泛化总览文档压制 → 接入 BM25 + RRF 混合检索反超至 Top-1。

---

## 技术栈总览

- **前端**：Next.js 15 (App Router)、React 19、TypeScript、Vitest + Testing Library
- **后端**：FastAPI、Python 3.12、SQLAlchemy 2.0 (async)、Alembic、PyJWT、Argon2、httpx、pytest
- **存储与检索**：PostgreSQL 16 + `pgvector` (HNSW)、Redis 7 (Lua 原子限流)
- **文档解析与部署**：PaddleOCR / PaddleX (PP-StructureV3)、Nginx 1.27（SSE 关缓冲）、Docker Compose 多阶段构建
