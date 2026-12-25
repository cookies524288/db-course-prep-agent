# Experiments & Evaluation

本目录用于存放毕设论文所需的定量对比与消融实验脚本：

1. **Baseline 1**：Zero-shot LLM（直接提示大模型生成教案/SQL/PPT 大纲）
2. **Baseline 2**：LLM + Hybrid RAG（单轮检索增强生成）
3. **Ablation 3**：Multi-Agent + Hybrid RAG（无 SQLite 沙箱验证与自修复闭环）
4. **Full System**：Multi-Agent + Hybrid RAG + SQLite Sandbox Verification & Repair Loop

建议关注指标：知识点覆盖率（Knowledge Coverage）、引用可溯源率（Citation Grounding）、SQL 语法与执行通过率（SQL Executability Rate）、自修复成功率、生成延迟与 Token 成本，以及人工盲评教学可用性。

> 实验原始输出保存在 `experiments/outputs/`（已加入 `.gitignore`），汇总图表同步归档至 `academic/thesis/`。
