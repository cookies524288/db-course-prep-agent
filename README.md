# 数据库课程备课智能体的设计与实现

> **Project Name**: Agent for Database Course Preparation
> **English Thesis Title**: *Design and Implementation of an Agent for Database Course Preparation*

| 字段            | 信息                                                                                          |
| ------------- | ------------------------------------------------------------------------------------------- |
| **专业 / 届别**   | BDIC · Electronic & Information Engineering · 2027 FYP                                      |
| **GitHub 仓库** | [cookies524288/db-course-prep-agent](https://github.com/cookies524288/db-course-prep-agent) |
| **技术路线**      | Multi-Agent + Hybrid RAG + SQLite 沙箱自校验 + `python-pptx` 模板渲染                                |
| **隐私与日志说明**   | `PROFILE.local.md`、`LogBook/`、`academic/` 与原始大纲 `.docx` 仅保存在本地并已加入 `.gitignore`，不会推送至公开仓库   |

---

## 文档导航

| 文档                                                 | 说明                                               |
| -------------------------------------------------- | ------------------------------------------------ |
| [AGENTS.md](AGENTS.md)                             | AI 协作准则、语言与学术诚信红线、Git 工作流（Solo GitHub Flow）与工程规范 |
| [docs/01-architecture.md](docs/01-architecture.md) | 系统分层架构、5 个智能体协作流、SQLite 沙箱自修复闭环与依赖边界规则           |
| [docs/02-tech-stack.md](docs/02-tech-stack.md)     | 技术选型清单与关键取舍理由                                    |
| [docs/03-roadmap.md](docs/03-roadmap.md)           | 对齐 BDIC 里程碑的分阶段开发与论文写作路线图                        |
| [LogBook/](LogBook/)                               | 每周工作日志（仅本地保留，已 gitignore）                        |
| [academic/](academic/)                             | 学院参考文件、Proposal、论文与答辩材料（仅本地保留，已 gitignore）       |

---

## 目录结构

```text
GraduationProject/
├── academic/                  # [本地忽略] 学术归档（指南/Proposal/论文/答辩材料）
│   ├── references/
│   ├── proposal/
│   ├── opening-defense/
│   ├── midterm/
│   ├── thesis/
│   └── final-defense/
├── docs/                      # 工程与架构设计文档
├── LogBook/                   # [本地忽略] 电子工作日志（每周 ≥ 1 篇）
├── src/db_prep_agent/         # Python 后端源码（Multi-Agent / RAG / Sandbox / PPT / API）
│   ├── common/                # 公共配置、日志、Pydantic 契约、LLM 统一入口
│   ├── knowledge/             # 课程知识树/知识图谱、文档解析、混合检索 RAG
│   ├── agents/                # 5 个专业智能体与轻量异步编排器
│   ├── sandbox/               # 内存 SQLite 沙箱执行校验引擎
│   ├── ppt/                   # SlideDeckIR → python-pptx 模板渲染引擎
│   └── api/                   # FastAPI REST + SSE 流式接口
├── frontend/                  # React 19 + TypeScript + Vite 教师备课工作台
├── data/                      # 课程知识库原始文档与 PPT 母版模板
├── experiments/               # 四组消融对比实验与论文图表生成脚本
└── tests/                     # 单元测试、契约测试与 --fake 集成测试
```

---

## 核心里程碑

- [ ] **本学期内**：提交英文 `Project Proposal`
- [ ] **下学期第 1–2 周前**：完成开题答辩
- [ ] **下学期第 4–5 周**：中期检查
- [ ] **下学期第 6–10 周**：论文合格性检测
- [ ] **下学期第 11–13 周**：前盲审与校内评阅
- [ ] **下学期第 13–14 周**：最终答辩
- [ ] **过程要求**：`LogBook` 使用 `.md` 电子版，每周至少 1 篇。
