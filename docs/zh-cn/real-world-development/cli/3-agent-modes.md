---
title: "课程 3 - 智能体模式和规划"
description: "使用 Plan 确定方案，通过 Autopilot 根据问题构建筛选功能，并在 Interactive 模式中检查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们从为项目添加一个小功能开始。但对于规模更大的改动，需要采用更稳健的流程。幸运的是，GitHub Copilot CLI 可以配合组织现有的工作流程，帮助我们用合适的方式构建正确的内容。本课程是一系列课程中的第一课，你将遵循典型的代理驱动开发流程：从问题出发生成新功能，确保代码有效、功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 在继续完成此功能的工作流程时，你将使用同一对话和分支。通常，不同类型的文件会使用不同分支或 PR，但为了让你专注于核心概念，这里会简化流程。

在本课程中，你将：

- 从 GitHub 问题启动新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 检查代码。
- 在转发的浏览器中手动验证功能。

继续开发此功能时，你将更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 代理，并打开功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访问者需要按类别和发行商筛选游戏。待办事项中的问题描述了该功能，但在开始编码前，还需要就类别组合等细节达成一致。你将使用 Plan 模式解决这些问题，然后授权 Autopilot 在限定范围内实现功能。

## 背景

在开发流程中引入 AI 编码代理并不会改变基本原则。事实上，这些原则变得更加重要！大多数开发者遵循类似的流程：

1. 从已提交的问题开始，明确需要完成的工作。
2. 制定构建内容的计划。
3. 编写并检查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成检查成功后，合并代码。

> [!NOTE]
> 具体细节会因团队和组织而异，但大多数流程都与上述流程类似。

遵循这种标准方法，可以确保 AI 生成的代码符合要求，并像手动编写的代码一样经过相同的验证流程。

## 对话模式

**对话模式**控制代理的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式间切换：

- **Interactive**：你与代理协作。代理提出更改建议，并等待你的输入后再继续。
- **Plan**：代理先制定计划，但不能编辑项目文件。
- **Autopilot**：代理自主工作——编写代码、运行测试并不断迭代，直至任务完成。

先从 Plan 模式开始，检查计划，然后使用 Autopilot 实现计划。

## 从问题开始

开始筛选工作前，返回 Codespace，确保存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重启再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd>，打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有问题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的问题。
9. 按 <kbd>C</kbd> 将问题添加到提示中，并返回 **Session** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。使用 `#` 可以将 GitHub 问题或拉取请求（PR）添加到上下文中。

## 规划筛选功能

通过规划，你可以在将功能实现或任务执行交给 Copilot 之前，先确定采用的方法。对于复杂工作，花一些时间规划总是有帮助的。我们切换到 Plan 模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的问题引用后输入以下提示：

   ```plaintext
   制定实现此功能的计划。
   ```

Copilot 会开始制定计划。它会先探索项目，然后确定最佳方案。

3. Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答，没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以检查计划。
6. 如果计划中的任何内容与你的决定不符，请让 Copilot 修改。

## 批准 Autopilot

计划已经编写并检查完毕，现在可以开始实现了！让 Copilot 使用 Autopilot 完成工作。

Autopilot 会让 Copilot 持续迭代，直到它认为问题已解决。

1. 选择 **Accept plan and build on autopilot (recommended)**，或所安装版本中名称相似的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 查看 Copilot 如何按照既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先检查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 检查并验证实现

代码生成后，和其他代码一样，合并前也需要检查。我们一起检查代码并运行网站，确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能的实现和测试。
3. 将结果与问题描述及规划时作出的决定进行比较。
4. 检查代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查的结果，并请 Copilot 解决任何失败项。

## 探索新功能

代码看起来不错——但能运行吗？像之前一样启动应用，并通过 Codespaces 转发的端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   启动应用，以便我在浏览器中试用筛选功能。告诉我 URL，并让服务器保持运行。
   ```

2. 当 Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别和发行商筛选，以及计划中约定的组合方式。
4. 确认重置和无结果时的行为符合问题描述及你的决定。
5. 返回 Codespace，请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你使用不同的对话模式构建并检查了一项功能。在本课程中，你：

- 从 GitHub 问题启动了新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 检查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，我们将深入了解代码的生成方式，并确保它遵循已记录的实践：[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
