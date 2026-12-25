# 02 · 技术选型（Tech Stack）

> 本项目尽量复用个人项目 `E:\WorkShopE\Projects\AureusBot-digital-life-project` 已熟悉且经过验证的技术栈，降低 0 基础起步阶段的学习与环境排障成本，只在“数据库备课”领域按需引入最小必要依赖。

---

## 1. 复用自 `AureusBot` 的技术栈

| 领域 | 选型 | 在本项目中的用途 |
|---|---|---|
| **运行时与包管理** | Python `3.12+` + `uv` | 依赖锁定、虚拟环境与一键命令执行 |
| **Web 后端框架** | `FastAPI` + `uvicorn` | 提供 REST API 与 SSE 流式进度推送 |
| **数据校验与契约** | `Pydantic v2` | 配置、智能体输入输出、`SlideDeckIR`、API Schema |
| **持久化与迁移** | `SQLite`（标准库 `sqlite3`）+ `SQLAlchemy`（按需） | 存储课程知识树、文本块、FTS5 索引、向量与运行 Trace |
| **大模型统一入口** | `LiteLLM` + `httpx` | 无缝切换 DeepSeek / 通义千问 / OpenAI / 本地 Ollama，统一 Token 计费与超时控制 |
| **本地模型（可选）** | `Ollama` | 可用于本地 Embedding 或低成本辅助模型，节省 API 费用 |
| **中文分词** | `jieba` | 为 SQLite FTS5 提供中文课程材料的分词索引 |
| **配置与日志** | `python-dotenv` + `pyyaml` / `tomlkit` + `loguru` | 管理环境变量、课程/模板配置与结构化日志 |
| **质量保障工具** | `ruff`、`pyright`、`pytest` + `pytest-asyncio`、`import-linter` | 代码风格、静态类型、异步测试（含 `--fake` 模式）与架构边界检查 |
| **前端工作台** | `React 19` + `TypeScript 5.9` + `Vite` + `@tanstack/react-query` + `@tanstack/react-router` + `vitest` | 教师端备课工作台（Phase 2 初始化） |
| **实验分析与作图** | `pandas`、`matplotlib`、`scipy` | 汇总消融实验指标、统计检验并绘制论文高清图表 |

---

## 2. 针对数据库备课领域新增的依赖

| 领域 | 推荐选型 | 理由与备选方案 |
|---|---|---|
| **教材/大纲文档解析** | `pymupdf`（`fitz`）或 `pypdf` + 原生 Markdown 解析 | 支持 PDF 教材章节、讲义和 `.md` 文件切块与页码溯源 |
| **轻量向量检索** | `numpy`（余弦相似度，向量存 SQLite BLOB） | 零外部向量库服务开销，符合 `AureusBot` 本地优先理念；如后续规模剧增可平滑切换 `sqlite-vec` 或 `chromadb` |
| **SQL 验证沙箱** | Python 标准库 `sqlite3`（`:memory:`） | 零安装、毫秒级创建/销毁隔离数据库，原生捕获表头与结果集 |
| **PPT 自动生成** | `python-pptx` | 直接读取 `.pptx` 母版模板并输出原生可编辑幻灯片 |
| **图表渲染（可选）** | `Pillow` +（可选 `mermaid-cli`） | 如需在 PPT 中嵌入 ER 图或关系模式图 PNG；MVP 阶段可先用文本/表格与 `python-pptx` 图形绘制 |

---

## 3. 为什么自研轻量异步编排器，而不用 LangChain / CrewAI？

在多智能体毕设项目中，不引入重型 Agent 框架是刻意的工程与学术取舍：

1. **完全透明与可控**：5 个智能体的状态转移、重试上限（`max_retries`）、Prompt 组装与错误回传全在约数百行清晰的 Python 代码里，**更容易向答辩评委讲清机制**，也更容易写进 40–50 页英文论文。
2. **便于做严谨的消融实验**：开关 `use_rag`、`use_multi_agent`、`use_sandbox_repair` 只需配置布尔开关即可跑出 4 组严格对照，不会被框架内部的黑盒默认行为干扰。
3. **天然支持 `--fake` 确定性测试**：复用 `AureusBot` 的假模型测试思路，可以在无网络、无 API 费用的情况下快速跑通 CI 检查和边界测试。
4. **零依赖膨胀与版本地狱**：`LiteLLM` 已解决跨模型调用差异，剩余工作只是类型化管道编排，无需承担重型框架频繁破坏性更新的风险。

---

## 4. 环境现状备注

截至 2026-12-24 本机检测结果：
- `uv 0.13.8` ✅ 已就绪
- `node v26.13.1` ✅ 已就绪
- 默认 `python` 为 `3.10.4`；正式初始化工程时使用 `uv python install 3.12` 或由 `uv` 自动托管 Python `3.12+` 虚拟环境即可，无需改动系统默认 Python。
