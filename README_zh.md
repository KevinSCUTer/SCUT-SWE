# SCUT-SWE

[English](./README.md)

SCUT-SWE 是一个面向真实开发体验的代码模型评测社区仓库。

这个项目最初围绕华南理工大学软件学院社区发起的“黑马杯”发起，但我们开启这个仓库的核心原因很直接：现在很多编码模型的跑分正在越来越失真。很多模型看起来榜单成绩很好，但真正上手时效果并不稳定。我们希望帮助普通开发者分清楚，哪些模型是真的强，哪些模型只是更会拿分。

不看广告，看疗效。

## 为什么要做这个仓库

现在公开的编码评测结果越来越难直接相信，原因通常包括：

- 不同报告使用的提示词不同
- 不同报告使用的智能体和工具链不同
- 不同报告使用的 Harness 不同
- 一些 benchmark 存在过拟合或选择性展示
- 高分并不一定等于日常开发里真正好用

SCUT-SWE 想尽量把比较拉回一个更公平的起点：

- 相同的提示词
- 相同的编码智能体
- 相同的 Harness
- 尽可能可比的任务设置
- 尽可能透明的过程记录和结果说明

## 这个仓库希望提供什么

- 更贴近真实开发的任务与赛题材料
- 可复现的评测设置
- 编码模型评测生态中的 benchmark 参考
- 真正有助于选型的结果总结，而不只是榜单截图

## 这一领域中常见的代表性 benchmark

| Benchmark | Hugging Face 地址 | 备注 |
| --- | --- | --- |
| Terminal-Bench 2.0 | https://huggingface.co/datasets/harborframework/terminal-bench-2.0 | 终端任务执行评测，例如 CLI 工作流 |
| Toolathalon | https://huggingface.co/datasets/ServiceNow/toolathalon | 多工具调用能力评测 |
| Expert-SWE (Internal) | N/A | 内部 benchmark，暂无公开 Hugging Face 地址 |
| SWE-Bench Pro | https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro | Pro 版本，通常可视为 Verified 的扩展或增强版本 |
| SWE-Bench Verified | https://huggingface.co/datasets/princeton-nlp/SWE-bench_Verified | 人工验证的高质量子集 |
| Codeforces | https://huggingface.co/datasets/open-r1/codeforces | 编程竞赛数据，不是完整意义上的官方 coding-agent benchmark |

## 仓库结构

```text
S0/
└── group-stage/
    └── online_markdown.md
```

- `S0/group-stage/online_markdown.md`：当前小组赛任务中在线 Markdown 编辑器题目的需求文档。

## 当前状态

仓库目前还处在较早期阶段，正在逐步整理任务、benchmark 参考和比赛材料。后续会随着流程完善继续补充更多评测资产。

## 参与方式

欢迎通过 Issue 或 Pull Request 参与，尤其包括：

- 更合理的任务设计
- benchmark 的补充与纠错
- 可复现性的改进
- 更贴近真实使用体验的结果记录

如果你要提交评测结果，建议尽量附上提示词、agent 配置、Harness 和可复现证据。
