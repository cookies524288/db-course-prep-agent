# Data Directory

- `knowledge_base/`：放置课程教材片段、教学大纲、讲义 Markdown/PDF、知识点树配置（如 JSON/YAML）。
- `templates/`：放置学校/学院风格的可编辑 `.pptx` 母版模板，供 `src/db_prep_agent/ppt/` 渲染引擎使用。
- `runtime/`（已加入 `.gitignore`）：本地运行时生成的 SQLite 索引库、向量缓存与导出 PPT 文件。
