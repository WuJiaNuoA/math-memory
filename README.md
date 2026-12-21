# 高数学习平台 · Math Memory

**让学生在问 AI 时，顺手留下自己最难想到的那一步。** 例如，看到两个根式相减时，为什么想到乘共轭式？换到求和题，还认得出这一步吗？

我们正在设计一个高数学习网站。团队整理并审核解题步骤，学生在答疑时按步骤收藏，复习时先看情景、再揭示关键动作。网站尚未上线，现在就能参与出题、验算和纸上测试。

## 第一次来，从这里开始

**[用一道题看懂项目](docs/start-here.md)　·　[第一次怎样协作](CONTRIBUTING.md)　·　[四页图文手册 PDF](docs/team-guide.pdf)**

第一次参与只需要 GitHub 账号和浏览器。打开下面任意一张任务卡，先看有没有人接手，在底部留言就能申请参与。

| 我喜欢…… | 可以从这里开始 | 交一份什么 |
| --- | --- | --- |
| 给同学讲题 | [给极限和求和各写一句提示](https://github.com/WuJiaNuoA/math-memory/issues/14) | 两句话，约 10 分钟 |
| 自己编题 | [给分子凑导数设计一个变形](https://github.com/WuJiaNuoA/math-memory/issues/15) | 一道题、关键一步和验算，约 15 分钟 |
| 画草图、找问题 | [在纸上试试收藏按钮](https://github.com/WuJiaNuoA/math-memory/issues/16) | 一幅草图或一份操作清单，约 10 分钟 |

**这是公开仓库。** 练习请用自编材料，别上传教材截图、真实学生记录、姓名学号或密钥。

### 项目导图

<img src="docs/project-map.png" width="680" alt="维护团队逐条审核解题动作，学生网站用自编样例开发，两端最终接入正式数据共同试用。">

## 开发同学从这里接手

已确认小动作身份和数据交换约定，下一步讨论[两端如何独立运行和共同联调](https://github.com/WuJiaNuoA/math-memory/issues/5)。

| 从这里开始 | 用途 |
| --- | --- |
| [产品规格](.scratch/math-memory/spec.md) | 46 条用户故事、范围与验收场景 |
| [领域词表](GLOSSARY.md) | 核心动作、触发情景、正式关联与个人收藏 |
| [决策地图](.scratch/math-memory/map.md) · [决策工单](.scratch/math-memory/issues) | 检查依赖，认领一个决策 |
| [开发路线](.scratch/math-memory/ROADMAP.md) · [进度交接](.scratch/math-memory/PROGRESS.md) | 按功能开启新对话 |

<details>
<summary>展开两条开发线的依赖关系</summary>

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

</details>

## GitHub 协作入口

[产品规格](https://github.com/WuJiaNuoA/math-memory/issues/1) · [决策地图与子工单](https://github.com/WuJiaNuoA/math-memory/issues/2) · [全部工单](https://github.com/WuJiaNuoA/math-memory/issues)

团队以 GitHub Issues 的指派、依赖和关闭状态为准。仓库中的 Markdown 文件保存决策内容，便于跨对话阅读。

### 决策与开发交接

1. 从[决策地图](https://github.com/WuJiaNuoA/math-memory/issues/2)中认领没有未解决前置依赖的工单。每次决策对话只处理一个问题，先确认前置决定，再记录答案。
2. 数据格式与正反例对齐后，后台和学生端并行。后台的新增与正式关联均须人工批准，学生临时匹配只进个人记录。
3. 每次开发完成后更新对应进度行，留下验证方式、结果和下一步。共享数据约定有变化时同步更新两个产品的样例。

克隆仓库后可用浏览器打开 `.scratch/math-memory/路线图.html`，点击节点复制新对话指令。GitHub 网页可直接阅读上面的流程图和 Markdown 路线。
