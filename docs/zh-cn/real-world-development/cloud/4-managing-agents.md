---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot cloud agent 执行了三项改善用户体验和添加功能的任务。Cloud agent 虽然可以自主异步工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心中，你可以查看所有有未关闭 PR 的智能体任务、探索执行过程，并在会话进行时提供指导。

本课将：

- 探索智能体页面并监控 cloud agent 任务。
- 引导正在进行的会话，要求添加额外功能。

## 场景

将任务分配给智能体创建高对比度模式后，团队意识到也可以顺便添加浅色模式。由于已经在更新网站样式并添加模式切换功能，加入这项功能很合理。现在需要引导智能体，让它同时添加浅色和高对比度模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 为游戏创建 API。
   - 为网站添加高对比度模式。
3. 选择其中一个正在运行的任务，检查 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤会因 Copilot 的工作状态和采用的方法而异。

4. 注意右侧显示的拉取请求 (PR) 区域。你可以在此查看 PR 和已更改的文件，以便进一步监控。

## 引导 cloud agent

你已了解当前正在执行的任务。现在要求 Copilot 在处理高对比度模式时，也添加浅色模式切换开关。

1. 选择与添加高对比度模式有关的会话。具体标题会因 Copilot 使用的名称和当前进度而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。出现类似下方的消息时，就表示已开始处理。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

   ```plaintext
   添加高对比度模式的同时，也添加浅色模式。还应提供一个开关，让用户选择想要的显示模式。
   ```

   ![智能体页面中突出显示引导活动会话对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认提示，并将其纳入工作流程。

## 让 Copilot 继续工作

Copilot 会像之前一样继续处理更新后的任务！它会在完成你发送消息时正在执行的步骤后，将新请求纳入工作流程。

与之前一样，这需要几分钟。此时可以暂停一下，回顾迄今为止学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，也就是监控和指导 GitHub Copilot cloud agent 任务的中心位置。你可以在任务控制中心跟踪所有正在进行和已完成的任务、审查智能体正在执行的工作，也可以重定向正在进行的任务来调整范围或提供更多指导。

本课探索了以下内容：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，可以[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

