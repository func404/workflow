# myPortrait 集成点

工作流在以下节点与 myPortrait 记忆交互：

## 读取时机

| 阶段 | 读取文件 | 目的 |
|------|---------|------|
| Stage 1 需求分析 | `memory.md` | 查找相关历史上下文 |
| Stage 4 变更清单 | `corrections.md` | 避免重复历史错误 |
| Stage 5 编码 | `corrections.md` + `memory.md` | 编码时遵守已确认偏好，规避已知错误 |
| Stage 8 经验回写 | 全部 | 评估哪些经验值得记录 |

## 写入时机

| 阶段 | 写入文件 | 内容 |
|------|---------|------|
| Stage 8 经验回写 | `corrections.md` | 踩过的坑 |
| Stage 8 经验回写 | `proactivity/patterns.md` | 可复用的模式 |
| Stage 8 经验回写 | `projects/{项目名}.md` | 项目特定知识 |
| Stage 8 经验回写 | `memory.md` | 确认的偏好/规则 |
