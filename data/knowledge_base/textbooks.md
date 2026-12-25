# 教材参考与章节映射（Textbooks & Chapter Alignment）

> 本文件汇总「数据库原理」（`0000345`）课程主教材、经典英文参考教材的权威书目信息、章节对照表，以及可直接用于英文 `Project Proposal` 与毕业论文的引用格式。

---

## 1. 主教材（中文课程核心依据）

- **书名**：《数据库原理教程》（注：教学大纲中简写为《数据库原理》）
- **作者**：杜金莲、邝劲筠、何明、丁治明
- **出版社**：清华大学出版社
- **出版时间**：2024 年 4/5 月
- **ISBN**：`978-7-302-66119-1`
- **页数**：237 页
- **配套实验书**：邝劲筠、杜金莲，《数据库原理实践（SQL Server 2012）》，清华大学出版社，2015 年 7 月。
- **配套线上课程**：[智慧树《数据库原理》课程主页](https://coursehome.zhihuishu.com/courseHome/1000011931/308675/23#teachTeam)

> **待补充宝藏资料**：2025 版教学大纲第 8 节明确提到**《数据库原理——知识图谱知识点梳理表》（附件 9-2）**。如后续向指导教师沟通，非常建议顺带索要该附件，可直接增强系统的课程知识图谱与 RAG 元数据。

---

## 2. 国际经典参考教材（英文论文与双语知识库依据）

- **书名**：*Database System Concepts* (7th Edition)
- **作者**：Abraham Silberschatz, Henry F. Korth, S. Sudarshan
- **出版社**：McGraw-Hill Education（2019 / 2020）
- **英文版 ISBN-13**：
  - 纸质版：`978-0078022159`
  - 电子版：`978-1260049268`
- **中文第 7 版（机械工业出版社）ISBN-13**：
  - 标准版：`978-7-111-68181-6`
  - 本科教学版：`978-7-111-69222-5`
- **版本说明**：2025 版教学大纲引用的是杨冬青等译的第 5 版（2009 年）；本毕设的英文 `Project Proposal`、毕业论文及双语 RAG 参考建议统一升级引用 **第 7 版**（覆盖更现代的 SQL、索引与大数据/安全章节）。

---

## 3. 教学大纲 ↔ 两本教材章节对照表

> 说明：杜金莲《数据库原理教程》（2024）的细分目录目前基于公开高校图书馆书目整理，后续取得纸质书/电子版后请以实际目录核对微调。

| 2025 教学大纲章节 | 学时（讲/习/实） | 杜金莲《数据库原理教程》（2024）对应章 | *Database System Concepts* (7th Ed.) 对应章 |
|---|---|---|---|
| **第 1 章 绪论** (`Introduction`) | 3 / 0 / 0 | 第 1 章 绪论（概述、数据模型、三层模式与数据独立性） | **Ch.1** Introduction |
| **第 2 章 数据库建模** (`Database Modeling`) | 6 / 2 / 0 | 第 4 章（后半）数据库设计基础 / E-R 建模专题 | **Ch.7** Database Design Using the E-R Model |
| **第 3 章 关系数据模型** (`Relational Data Model`) | 2 / 0 / 0 | 第 2 章 关系模型（数据结构、完整性、E-R 转换） | **Ch.2** Introduction to the Relational Model; **Ch.7.6** Reduction to Relational Schemas |
| **第 4 章 关系代数** (`Relational Algebra`) | 5 / 2 / 0 | 第 2 章 关系操作与关系代数 | **Ch.2.6** The Relational Algebra; **Ch.6** Formal Relational Query Languages |
| **第 5 章 关系数据库理论** (`Relational Database Theory`) | 6 / 2 / 0 | 第 4 章 关系数据库设计理论（FD、1NF–BCNF、模式分解） | **Ch.8** Relational Database Design |
| **第 6 章 SQL 语言** (`SQL Language`) | 4 / 2 / 0 | 第 3 章 关系数据库标准语言 SQL & 第 5/6 章 视图/进阶 | **Ch.3** Introduction to SQL; **Ch.4** Intermediate SQL; **Ch.5** Advanced SQL |
| **第 7 章 数据约束与触发器** (`Data Constraints & Triggers`) | 2 / 0 / 0 | 第 6/7 章 存储过程、触发器与完整性约束 | **Ch.4.4** Integrity Constraints; **Ch.5.3** Triggers |
| **第 8 章 系统控制** (`System Control`) | 8 / 0 / 0 | 第 7 章 数据库控制/安全与保护（事务、并发、恢复、安全） | **Ch.4.6** Authorization; **Ch.19** Transactions; **Ch.20** Concurrency Control; **Ch.21** Recovery System |
| **第 9 项 上机实验** (`Hands-on Lab`) | 0 / 0 / 4 | 配套《数据库原理实践》 | **Ch.3–5** SQL Practice Labs |

---

## 4. Proposal / 论文英文引用片段

### IEEE 格式
```text
[1] J. Du, J. Kuang, M. He, and Z. Ding, Principles of Database Systems (数据库原理教程), Beijing, China: Tsinghua University Press, 2024, ISBN 978-7-302-66119-1.
[2] A. Silberschatz, H. F. Korth, and S. Sudarshan, Database System Concepts, 7th ed. New York, NY, USA: McGraw-Hill Education, 2019, ISBN 978-0078022159.
```

### APA 格式
```text
Du, J., Kuang, J., He, M., & Ding, Z. (2024). Principles of database systems (数据库原理教程). Tsinghua University Press. ISBN 978-7-302-66119-1.
Silberschatz, A., Korth, H. F., & Sudarshan, S. (2019). Database system concepts (7th ed.). McGraw-Hill Education. ISBN 978-0078022159.
```
