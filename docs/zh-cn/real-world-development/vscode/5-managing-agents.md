---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 设为智能体模式后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作实时发生在你的计算机上，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接查看每项差异、逐个接受或拒绝更改，也可以通过后续提示引导对话、调整或扩展工作，而无需离开编辑器。

本练习将完成以下任务：

- 实时监控无障碍智能体的工作。
- 审查并接受建议的文件编辑。
- 在会话进行期间引导智能体，在高对比度模式之外添加浅色模式。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队又提出了一项要求：为觉得默认主题太暗的用户添加浅色模式。你不需要重新开始新对话，而是会引导现有会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容并查看每次工具调用。你会看到文件读取和编辑，以及智能体请求运行的终端命令。
3. 智能体提出文件编辑时，差异会直接显示在聊天中：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 还原更改，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看智能体在本次会话中修改的完整文件集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式的实现。完成后，它会显示更改摘要。

## 引导智能体添加浅色模式

现在高对比度模式已经就绪，你将继续在同一对话中添加浅色模式。由于会延续同一个聊天会话，智能体会保留之前工作的上下文，包括修改过的组件、样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会接着之前的工作继续，检查已做的更改并提出浅色模式的新增内容。
3. 像审查高对比度模式一样，逐项检查新编辑。使用 **Keep** 或 **Undo** 处理每个差异。
4. 如果智能体的实现方向不符合预期，例如它以不合适的方式重构选项界面，可以选择输入框旁的 **Stop** 按钮停止，然后发送澄清提示。

> [!TIP]
> 引导进行中的会话比重新开始更快。可以用后续提示请求调整（“简化 CSS — 使用 CSS 变量而不是重复选择器”）、纠正方向（“不要添加第三个切换项；将浅色模式集成到现有设置面板”）或扩展范围（“为两个切换项都添加键盘快捷键”）。

## 审查更改集

提交之前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看已更改文件的完整列表。你应该能看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改的文件并查看差异。确认其中体现了自定义智能体的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课中会发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 智能体模式监控并引导了一个进行中的会话：检查每项文件编辑、接受或拒绝更改，并通过后续提示扩展工作，同时保留原有上下文。

本练习中，你：

- 实时监控了智能体的工作。
- 接受或拒绝了单个文件编辑。
- 使用后续提示引导进行中的会话。

在[下一课][next-lesson]中，你将把无障碍功能作为拉取请求发布，并审查本实验中本地自定义智能体生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
