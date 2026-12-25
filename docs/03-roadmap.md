# 03 · 研发与论文推进路线图（Roadmap）

> 对齐 BDIC 2027 届电子信息工程专业毕设里程碑，遵循“**可提前，不可延后**”原则，重点把控本学期 Proposal 与下学期初开题答辩两个近端节点。

---

## 总览时间表

| 阶段 | 时间窗口 | 核心目标 | 关键交付物 |
|---|---|---|---|
| **Phase 0：立项与开题准备** | 本学期末 | 导师对齐课程与英文题目、完成文献调研与系统设计图 | 英文 `Project Proposal`（≥ 800 词，含配图与参考文献，导师签字） |
| **Phase 1：最小闭环 MVP & 开题答辩** | 寒假 → 下学期第 1–2 周前 | 初始化工程并跑通最小垂直切片，支撑开题拿 A（*initial results showing good promise*） | 可运行的 CLI 垂直切片 + 开题答辩英文 PPT（10–15 min） |
| **Phase 2：完整系统 & 中期检查** | 下学期第 2–5 周 | 完成 5 智能体自修复闭环、PPT 模板引擎、FastAPI SSE 与 React 教师工作台 | 完整 Web 备课 Demo + 中期自查表 |
| **Phase 3：评测基准与消融实验** | 下学期第 6–8 周 | 构建数据库课程测试题库，跑通 4 组消融并生成统计图表 | `experiments/` 评测报告、CSV 数据与高清论文图 |
| **Phase 4：英文论文撰写与最终答辩** | 下学期第 8–14 周 | 人工撰写 40–50 页全英文论文、通过查重与盲审、打磨答辩演示 | 论文定稿（PDF + 纸质）+ 查重/格式报告 + 答辩 PPT + `LogBook` |

---

## 分阶段细化任务

### Phase 0：本学期末（当前阶段）
- [x] 梳理 BDIC 2027 毕设指南、启动会要求与开题评分标准
- [x] 确定系统分层架构、5 智能体流程与复用 `AureusBot` 的技术栈
- [x] 整理项目文件夹并初始化电子版 `LogBook`
- [ ] 向指导教师确认：正式英文题目、对标数据库课程与可用教材/大纲
- [ ] 开展中英文文献调研（RAG、Multi-Agent 教育应用、Text-to-SQL 执行校验、自动幻灯片生成）
- [ ] 撰写并定稿 `academic/proposal/` 中的英文 `Project Proposal`（≥ 800 词，附架构图与参考文献）

### Phase 1：寒假 → 下学期第 1–2 周前（开题答辩）
- [ ] 初始化 `pyproject.toml`（`uv` 托管 Python 3.12+、`ruff`、`pyright`、`pytest`、`import-linter`）
- [ ] 完成 `common/`（配置、`LiteLLM` + `--fake` Provider、核心 Pydantic 模型）
- [ ] 完成 `knowledge/` 最小版（JSON/YAML 知识树 + Markdown 切块 + SQLite FTS5/向量 RRF）
- [ ] 完成 `sandbox/` 内存 SQLite 校验引擎与单元测试
- [ ] 跑通最小备课链路（Planner → Content → Example → Verifier → 基础 `.pptx` 导出）
- [ ] 制作英文开题答辩 PPT（`academic/opening-defense/`），展示架构设计与 MVP 初步运行截图

### Phase 2：下学期第 2–5 周（中期检查）
- [ ] 完善 `VerifierAgent → ExampleAgent` 有界自修复闭环与 Citation 溯源核验
- [ ] 完善 `SlideDesignerAgent` 与 `python-pptx` 多版式母版（封面/目录/概念页/双栏对比/SQL+结果表/习题页）
- [ ] 开发 `api/`（FastAPI REST + SSE 实时进度流）
- [ ] 在 `frontend/` 初始化 React 19 + TypeScript + Vite 教师工作台
- [ ] 提交中期自查表（`academic/midterm/`）

### Phase 3：下学期第 6–8 周（实验与验证）
- [ ] 固化数据库课程评测基准集（覆盖 SQL 查询、范式、事务、索引等核心模块）
- [ ] 运行 4 组对比消融（Zero-shot / +RAG / +Multi-Agent / Full + Sandbox Repair）
- [ ] 整理人工盲评教学可用性评分表与评估结果
- [ ] 用 `matplotlib` 导出论文级高清英文图表

### Phase 4：下学期第 8–14 周（论文与答辩）
- [ ] 撰写 **40–50 页全英文毕业论文**（**严禁直接粘贴 AI 生成正文**，确保文字复制比 ≤ 25% 且经得起 AIGC 检测与盲审）
  - 建议结构：Abstract → Ch.1 Introduction → Ch.2 Literature Review → Ch.3 System Design & Architecture → Ch.4 Implementation → Ch.5 Evaluation & Discussion → Ch.6 Conclusion & Future Work → References → Appendix
- [ ] 在第 6–10 周窗口完成系统合格性检测（查重 + 格式 + 合规性审读）
- [ ] 准备英文最终答辩 PPT（10–15 min 陈述 + ≥ 5 min 问答）、演示录屏保底与 `LogBook` 汇编
- [ ] 第 15–16 周提交终版归档材料

---

## 每周节奏建议

- 至少更新 **1 篇** `LogBook/*.md`（记录本周目标、完成产出、技术问题、下周计划与导师意见）。
- 每完成一个模块就跑通对应 `pytest`（优先 `--fake` 模式），保持主干代码随时可演示。
