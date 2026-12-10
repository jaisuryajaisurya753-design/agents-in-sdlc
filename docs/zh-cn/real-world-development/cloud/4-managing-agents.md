---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前两个练习中，你让 Copilot cloud agent 承担了三项不同的任务，以改善用户体验并添加功能。虽然云智能体会异步且自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在此任务控制中心，你可以查看所有具有未关闭拉取请求 (PR) 的智能体任务，查看它执行的操作，甚至引导正在进行的会话。

本课将完成以下任务：

- 探索智能体页面以监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将创建高对比度模式的任务分配给智能体后，团队意识到也可以同时添加浅色模式。由于工作已涉及更新网站样式并添加切换功能，因此加入此功能也很合理。你希望引导智能体的工作，确保它在实现高对比度模式的同时也添加浅色模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从仓库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 显示的具体步骤取决于 Copilot 的工作状态和采用的方法。

4. 还可以查看右侧显示的拉取请求面板。在这里，你可以查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在你已查看活动任务，接下来让我们在 Copilot 实现高对比度模式的同时，请求它添加浅色模式。

1. 选择与添加高对比度模式相关的会话。确切的标题取决于 Copilot 使用的名称和当前工作状态。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成设置并开始工作。当你看到类似下面的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务屏幕截图，其中突出显示了用于引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到请求并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。完成你发送消息时正在执行的具体步骤后，它会将新请求加入工作流程。

这也需要几分钟。你可以趁此暂停片刻，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot cloud agent 任务的中心位置。在此任务控制中心，你可以跟踪所有活动和已完成的任务、审查正在执行的工作，也可以重定向进行中的任务来调整范围或提供补充说明。

本课探索了以下内容：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话以请求添加其他功能。

Copilot 正在完成无障碍功能的工作。接下来，你可以[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
