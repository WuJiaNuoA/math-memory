# 高数学习平台 · Math Memory

把解题时最难想到的那一步留下来。团队从真实例题中整理小动作，学生在答疑时按步骤收藏，在复习时先看情景、再揭示关键动作。

**当前处于设计阶段。** 仓库包含产品规格、决策工单和多对话开发路线。已确认小动作身份和数据交换约定，下一步讨论[两端如何独立运行和共同联调](https://github.com/WuJiaNuoA/math-memory/issues/5)。

| 从这里开始 | 用途 |
| --- | --- |
| [产品规格](.scratch/math-memory/spec.md) | 46 条用户故事、范围与验收场景 |
| [领域词表](GLOSSARY.md) | 核心动作、触发情景、正式关联与个人收藏 |
| [决策地图](.scratch/math-memory/map.md) · [决策工单](.scratch/math-memory/issues) | 检查依赖，认领一个决策 |
| [开发路线](.scratch/math-memory/ROADMAP.md) · [进度交接](.scratch/math-memory/PROGRESS.md) | 按功能开启新对话 |

```mermaid
flowchart TD
  Shared[数据格式与可校验的样例] --> Admin[多人建库后台]
  Shared --> Learn[学生网站使用同格式样例]
  Admin --> Review[截图提取与逐条人工审核]
  Review --> Publish[版本恢复与已审数据输出]
  Learn --> Marks[收藏、变形与个人记录]
  Marks --> Study[答疑、自述、复盘与检测]
  Publish --> Integration[替换数据源并复测]
  Marks --> Integration
  Integration --> Pilot[小范围试用]
  Study --> Pilot
```

## GitHub 协作入口

[产品规格](https://github.com/WuJiaNuoA/math-memory/issues/1) · [决策地图与子工单](https://github.com/WuJiaNuoA/math-memory/issues/2) · [全部工单](https://github.com/WuJiaNuoA/math-memory/issues)

团队以 GitHub Issues 的指派、依赖和关闭状态为准。仓库中的 Markdown 文件保存决策内容，便于跨对话阅读。

## 团队协作

1. 从[决策地图](https://github.com/WuJiaNuoA/math-memory/issues/2)中认领没有未解决前置依赖的工单。每次决策对话只处理一个问题，先确认前置决定，再记录答案。
2. 数据格式与正反例对齐后，后台和学生端并行。后台的新增与正式关联均须人工批准，学生临时匹配只进个人记录。
3. 每次开发完成后更新对应进度行，留下验证方式、结果和下一步。共享数据约定有变化时同步更新两个产品的样例。

克隆仓库后可用浏览器打开 `.scratch/math-memory/路线图.html`，点击节点复制新对话指令。GitHub 网页可直接阅读上面的流程图和 Markdown 路线。
