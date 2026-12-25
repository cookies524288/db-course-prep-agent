# 01 · 系统架构设计（System Architecture）

> 本文档定义「数据库课程备课智能体」的总体分层、多智能体协作流程、SQLite 沙箱自修复闭环与工程依赖边界，既指导编码实现，也可直接作为英文 `Project Proposal` 与毕业论文 Architecture 章节的蓝图。

---

## 1. 设计目标与工程原则

复用个人项目 `AureusBot-digital-life-project` 已验证的工程实践，确立四条核心原则：

1. **严格分层与可检查边界**：用 `import-linter` 强制守护模块依赖方向，避免循环依赖和“一锅炖”。
2. **显式契约（Typed Contracts）**：智能体之间、前后端之间、IR 到 PPT 引擎之间全部通过 **Pydantic v2** 数据模型传递，拒绝脆弱的无结构文本拼接。
3. **可测与可复现（`--fake` 模式）**：LLM 调用抽象在统一网关层，支持假模型（Fake Provider）跑通端到端单元测试与回归测试，零花费验证流程正确性。
4. **本地优先与可追溯（Traceable）**：课程知识库、索引、运行日志与实验 Trace 均落盘到本地 SQLite，支撑论文所需的定量消融分析与幻觉溯源。

---

## 2. 总体分层架构

```mermaid
flowchart TD
    subgraph UI["Presentation Layer (frontend/)"]
        Web["React 19 + Vite Teacher Workbench"]
    end

    subgraph API["API Layer (src/db_prep_agent/api/)"]
        FastAPI["FastAPI REST + SSE Streaming"]
    end

    subgraph Agents["Multi-Agent Orchestration Layer (src/db_prep_agent/agents/)"]
        Orch["Lightweight Async State Machine Orchestrator"]
        Planner["PlannerAgent"]
        Content["ContentAgent"]
        Example["ExampleAgent"]
        Verifier["VerifierAgent"]
        Slide["SlideDesignerAgent"]
        Orch --> Planner
        Orch --> Content
        Orch --> Example
        Orch --> Verifier
        Orch --> Slide
    end

    subgraph Knowledge["Knowledge & Hybrid RAG Layer (src/db_prep_agent/knowledge/)"]
        KG["Course Knowledge Tree (Course -> Module -> KP)"]
        Ingest["Document Ingestion & Chunking"]
        RAG["Hybrid RAG: SQLite FTS5/BM25 + Vector + RRF"]
        Ingest --> RAG
    end

    subgraph Engines["Deterministic Execution & Rendering Layer"]
        Sandbox["SQLite In-Memory Sandbox (sandbox/)"]
        PPT["SlideDeckIR -> python-pptx Renderer (ppt/)"]
    end

    subgraph Eval["Evaluation Layer (experiments/)"]
        Bench["4-Way Ablation Runner & Metrics"]
    end

    Common["Common Foundation (common/): Config / Pydantic Schemas / LiteLLM / Loguru"]

    Web <--> FastAPI
    FastAPI --> Orch
    Planner --> KG
    Planner --> RAG
    Content --> RAG
    Example --> RAG
    Verifier --> Sandbox
    Slide --> PPT
    Bench --> Orch
    Agents -.-> Common
    Knowledge -.-> Common
    API -.-> Common
    Sandbox -.-> Common
    PPT -.-> Common
```

### 各层职责一览

| 层 / 包 | 职责 | 关键产出 |
|---|---|---|
| `common/` | 配置加载、Pydantic 契约、日志（`loguru`）、统一 LLM/Embedding 调用封装（`LiteLLM` + `httpx` + `--fake` 模式） | `LessonPlan`、`VerifiedExample`、`SlideDeckIR`、`TraceRecord` |
| `knowledge/` | 课程知识层级树（`Course → Module → Knowledge Point`，含前置依赖与 Bloom 教学目标）、教材/大纲解析切块、Hybrid RAG 混合检索 | 稀疏（SQLite FTS5 / BM25）+ 稠密（向量余弦）→ RRF 融合 Top-K 证据片段与引用 ID |
| `agents/` | 显式异步状态机编排 5 个专业智能体，管理状态转移、重试预算、Trace 日志与 SSE 事件推送 | 完整备课包（教学大纲 + 讲义 + 已校验实例 + 幻灯片 IR） |
| `sandbox/` | 隔离的内存 `sqlite3` (`:memory:`) 执行沙箱，带语句白名单、行数限制与超时保护 | 执行成功/失败报告、真实查询结果表、报错信息 |
| `ppt/` | 纯渲染引擎，基于学校/课程 `.pptx` 母版将类型安全的 `SlideDeckIR` JSON 转为可编辑 PPT | `.pptx` 文件 |
| `api/` | FastAPI HTTP + SSE 流式接口，向上服务教师工作台，向下组装各层依赖 | REST API & 实时生成进度流 |
| `frontend/` | React 19 + TypeScript + Vite 教师工作台：知识树浏览、备课参数配置、流式进度、内容/SQL 预览编辑、PPT 下载 | Web UI |
| `experiments/` | 独立评测脚本，跑 4 组对比消融并输出 CSV 与 `matplotlib` 图表 | 论文实验数据与可视化图 |

---

## 3. 五智能体协作流与核心创新闭环

本课题的核心学术亮点在于：**针对数据库课程“强逻辑、强可执行性”的特点，引入确定性 SQLite 沙箱验证与有界自修复闭环（Bounded Self-Repair Loop）**，避免纯大模型生成“看似正确但无法执行”的 DDL/SQL 教学示例。

```mermaid
sequenceDiagram
    participant T as Teacher / API
    participant O as Orchestrator
    participant P as PlannerAgent
    participant K as Knowledge & Hybrid RAG
    participant C as ContentAgent
    participant E as ExampleAgent
    participant V as VerifierAgent
    participant S as SQLite Sandbox
    participant D as SlideDesignerAgent
    participant R as PPT Renderer

    T->>O: Submit Module / KP & Teaching Params
    O->>P: Create LessonPlan
    P->>K: Query Prerequisites & Retrieve Chunks
    K-->>P: Course Context + Citations
    P-->>O: LessonPlan (Pydantic)

    par Grounded Generation
        O->>C: Generate Lecture Notes + Speaker Script
        C->>K: Hybrid RAG Lookup
        K-->>C: Evidence Chunks
        C-->>O: LectureDraft (with Citations)
    and Example Generation
        O->>E: Generate DDL/DML, SQL, Pitfall Cases, Quiz
        E->>K: Hybrid RAG Lookup
        K-->>E: Evidence Chunks
        E-->>O: ExampleDraft
    end

    loop Bounded Self-Repair (max_retries = 3)
        O->>V: Verify Lecture & Examples
        V->>S: Execute DDL/DML & Queries in :memory:
        S-->>V: Execution Result / SQL Error + Real Table Output
        alt SQL Error or Missing Grounding
            V-->>O: VerificationReport (status=FAIL, feedback)
            O->>E: Repair Prompt + Exact SQL Error Trace
            E-->>O: Revised ExampleDraft
        else All Checks Pass
            V-->>O: VerificationReport (status=PASS, captured_tables)
        end
    end

    O->>D: Compile Verified Content + Real SQL Results
    D-->>O: SlideDeckIR (JSON)
    O->>R: Render with .pptx Template
    R-->>O: Output .pptx Path
    O-->>T: Final Lesson Package + Trace Summary
```

### 5 个智能体职责边界

1. **`PlannerAgent`（教学规划）**：根据课程知识树的前置关系、课时分配与 Bloom 认知层级目标，结合 RAG 检索的教材章节结构，输出结构化 `LessonPlan`（学习目标、知识切分、时间分配、重难点）。
2. **`ContentAgent`（讲义与讲稿）**：严格依据 `LessonPlan` 与检索到的课程证据片段生成授课内容、概念辨析、常见误区和教师口播讲稿（Speaker Notes），每条核心定义附带引用 ID（Citation）。
3. **`ExampleAgent`（实例与习题）**：生成数据库教学场景下的完整建表脚本（DDL）、示例数据（DML）、正例/反例 SQL 查询、Mermaid ER 图/关系表描述，以及随堂练习题与解析。
4. **`VerifierAgent`（校验与自修复）**：
   - **确定性 SQL 校验**：把 `ExampleAgent` 生成的 DDL/DML/Query 送入内存 SQLite 沙箱真实运行，捕获真实输出表格或精确报错；若失败则把报错信息回传 `ExampleAgent` 进行有界重试（默认最多 3 次）。
   - **教学与溯源校验**：检查引用 ID 是否真实存在于检索结果中、知识点覆盖率是否满足 `LessonPlan` 要求。
   - **保底策略**：达到最大重试次数仍未通过的案例会显式打标 `unverified`，绝不静默伪装成正确示例输出给教师。
5. **`SlideDesignerAgent`（版式编排）**：将通过校验的讲义、已附带真实执行结果的 SQL 表格、Mermaid 图规格编排为结构化 `SlideDeckIR`（每页限定版式类型、字数预算、代码块长度预算与讲稿备注），再交给确定性的 `ppt/` 渲染器导出 `.pptx`。

---

## 4. 知识组织与 Hybrid RAG 设计

为了兼容中英文数据库课程材料并保持零外部数据库进程开销，采用本地 SQLite 实现混合检索：

1. **知识层级模型**：`Course -> Module -> Knowledge Point`，记录知识点简介、难度、前置知识点（Prerequisites）、关联教材页码/章节。
2. **稀疏检索（Sparse）**：SQLite **FTS5** + BM25 排序（中文辅以 `jieba` 分词，与 `AureusBot` 一致；英文直接使用词干/基础分词）。
3. **稠密检索（Dense）**：通过统一 Embedding 接口（本地 `Ollama` 或商用 API）生成向量，保存在 SQLite BLOB 中，小规模课程库（数千至数万 chunk）使用 `numpy` 余弦相似度即可在毫秒级完成检索。
4. **融合排序（RRF）**：使用 **Reciprocal Rank Fusion** 合并稀疏与稠密两路排名：
   $$\text{score}(d) = \sum_{r \in \{\text{fts}, \text{vec}\}} \frac{1}{k + \text{rank}_r(d)}$$
   其中默认 $k = 60$。输出片段保留唯一 `chunk_id` 与出处页码/小节，供 `VerifierAgent` 做引用核验。

---

## 5. 模块依赖规则（`import-linter` 契约）

正式初始化 `pyproject.toml` 后，将在 `[tool.importlinter]` 中固化以下单向依赖约束：

| 约束 | 规则 | 目的 |
|---|---|---|
| **地基零反向依赖** | `db_prep_agent.common` 不得导入任何其他业务子包 | 防止公共层污染 |
| **纯引擎隔离** | `sandbox` 与 `ppt` 不得导入 `agents`、`knowledge`、`api` | 保证沙箱与渲染引擎可独立单测、独立复用 |
| **知识层下沉** | `knowledge` 不得导入 `agents`、`api` | 避免检索层耦合编排逻辑 |
| **接口层在最顶** | `common`、`knowledge`、`agents`、`sandbox`、`ppt` 均不得导入 `api` | 核心引擎可脱离 Web 服务被 CLI 或 `experiments/` 直接调用 |

---

## 6. 评估方案（支撑毕业论文实验章节）

通过同一组数据库课程测试题（覆盖关系模型、SQL 多表连接/聚合/子查询、范式分解、事务与索引等典型模块）运行 **4 组对比消融**：

| 组别 | 配置 | 验证目标 |
|---|---|---|
| **B1** | Zero-shot LLM | 衡量裸大模型直接备课的基线水平 |
| **B2** | LLM + Hybrid RAG | 验证知识库混合检索对知识点覆盖率与幻觉率的改善 |
| **B3** | Multi-Agent + Hybrid RAG（无 Sandbox 自修复） | 验证多智能体角色分工对结构化教案与 PPT 质量的贡献 |
| **Full** | Multi-Agent + Hybrid RAG + SQLite Sandbox 自修复 | 验证确定性执行校验闭环对 SQL 可执行率与教学可靠性的提升 |

核心量化指标：
- **SQL Executability Rate**（初次通过率 `Pass@1` 与修复后通过率 `Pass@k`）
- **Knowledge Point Coverage**（相对于课程大纲必覆盖点的命中率）
- **Citation Grounding Rate**（输出声明中引用可溯源且存在的比例）
- **PPT Structural Compliance**（版式字数溢出率、代码块截断率、空页率）
- **Latency & Token Cost**（单次完整备课耗时与 Token 消耗，用于成本-质量权衡分析）
- **Human Rubric Evaluation**（邀请教师/助教按双盲评分表评估教学可用性）
