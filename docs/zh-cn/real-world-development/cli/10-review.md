---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目，并找到了预先创建的筛选 issue。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选 issue 开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现，并在 Interactive 模式下审查。
- 使用自定义说明引导智能体，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并用它在真实浏览器中试用筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能检查结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 处理筛选 PR。
- 探索了用于管理上下文、模型、会话共享和可选云端委派的斜杠命令。

## 交付的内容

本工作坊有两个 PR 阶段，每个都从更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流**：实现筛选功能、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一对话和分支。为了简化工作坊，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 会在创建 PR 前综合这些结果，并检查需求和测试覆盖率。

新增测试应解决实际覆盖缺口；QA 检查后不需要添加测试，也可能是合理结果。授权合并前，请审查代码和证据；更改代码后，应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义技能、创建 QA 配置文件，并配置 MCP 服务器。可以在不同对话中复用这些自定义设置，并根据团队需求调整。说明用于设定标准，技能用于描述可重复执行的任务，自定义智能体定义专家角色，MCP 服务器则连接外部工具。应审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前确定方案，使用 **Interactive** 协作完成范围明确的更改，使用 **Autopilot** 处理边界清晰的任务。常规编辑可选择响应更快的模型；复杂工作则可选择能力更强的模型。

上下文和基础设施同样重要。清楚说明想构建**什么**、**为什么**构建以及**如何**构建，会显著影响输出结果。

## 继续探索

你已完成核心工作流。还可以了解一些 Copilot CLI 功能：

- 使用 `/review` 请代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获取不同视角。
- 使用 `/fleet` 并行编排独立子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最好方法就是持续使用它！可以用它处理生产代码、个人项目，或者那个想了很多年却一直没开始构建的小应用。与团队分享经验，也向团队学习。一如既往，记得查阅文档。

如果想继续通过终端扩展 Tailspin Toys，可以选择学习由三个模块组成的可选系列课程：[使用 GitHub Copilot CLI 和 Foundry 构建 Backer Concierge][foundry]。若想比较其他环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot cloud agent 研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

