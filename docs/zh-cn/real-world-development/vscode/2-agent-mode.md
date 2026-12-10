---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员的工作流程往往包括查找所有相关文件、进行更改、运行测试、调试、找出遗漏的文件并再次更新，周而复始。

Copilot 智能体模式正是为此而设计的。

Copilot 智能体模式可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索项目结构，执行所需的更新，运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 虽然名称相似，但智能体模式和云智能体代表两种不同的体验。智能体模式在 IDE 中运行，可提供快速反馈并支持交互。云智能体像团队成员一样异步工作，并通过议题和拉取请求与你沟通。

本练习将介绍如何：

- 让 Copilot 智能体模式探索项目、识别相关文件并协调更改。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 在将代码合并到代码库之前审查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断变长，你希望用户能够按类别和发行商筛选。上一练习已添加发行商 helper，现在你将使用 Copilot 智能体模式完成数据层、UI 和测试方面的其余工作。

## 运行 Tailspin Toys 网站

进行更改前，先探索 Tailspin Toys 网站，了解它当前提供的功能。

该网站是一个采用开发者主题的桌游众筹平台，可显示游戏列表及其详细信息。它是一个单独的 Astro 应用，会在构建时将页面渲染为静态 HTML。页面通过 frontmatter 使用 Drizzle ORM 直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能由使用标准 DOM API 的小型 Astro `<script>` 添加。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动唯一的 Astro 开发服务器。请在 GitHub Codespaces 中执行以下步骤：

1. 返回 Codespace。完成上一练习后，你应该已切回 `main`。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器启动后，会显示包含 URL 的提示，类似如下内容：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示框，询问是否要在浏览器窗口中打开 `http://localhost:4321`，请选择 **x** 关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），同时选择 Astro 服务器地址 `http://localhost:4321`，以打开网站。

> [!NOTE]
> 在 codespace 中，选择终端里的 localhost 链接会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 codespace 的私有隧道，Web 服务器目前由该 codespace 托管。

### 探索网站

网站启动后，可以探索其主要功能：

- **主页**：显示桌游列表，包括名称、图片和说明。
- **游戏详细信息页**：选择游戏后，会打开显示更多信息的页面，包括名称、说明、发行商和类别。

## 使用 Copilot 查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 Codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始新对话。模式和模型选择因练习而异；每个相关步骤都会说明具体选择。

网站的初始实现已可正常使用，但我们希望添加新功能来改进它。先查看待办事项。你从模板创建项目时，系统已自动生成议题待办列表。让 GitHub Copilot 显示这些项目。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。该智能体会自主规划并跨文件实现更改、运行终端命令及调用工具。

   ![Chat 视图中的智能体选择器屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未偏好某个特定模型。我们使用 Claude Sonnet 4.5 创建了工作坊，因此在说明中列出了它，希望能让代码建议相对一致，带来良好体验。不过，LLM 具有概率性，因此你收到的建议可能与工作坊中的说明不同。这完全正常。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，让它查看议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 以运行列出所有议题的命令。
5. 查看生成的议题列表。

注意 Copilot 还根据它认为对用户最有用的程度为项目设置了优先级。

## 查看说明文件

让智能体生成代码之前，先查看用于向 Copilot 提供工作上下文的说明文件。我们将使用[用户界面 (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) 文件，其中介绍了为网站添加功能的方法。

1. 在 Codespace 中转到 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的整体指南，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向以下文件类型专用说明的链接：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目中的文件。路径是相对于说明文件所在位置的。这样可以复用说明、将复杂内容拆分为更易管理的部分，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行以下三项独立更新：

- 在数据层 (`src/lib/`) 添加或完善其余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面以加入筛选 UI。

此外，合并前必须运行测试并确保全部通过。Copilot 智能体模式可以完成这些工作。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 依次选择 **Add Context**、**Instructions** 和 **ui**，将该说明文件添加到上下文。

   ![选择 UI 说明文件示例的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选中了 **Agent**。

   ![Chat 视图中的智能体选择器屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据待办列表中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关文件，包括数据层 helper、UI 和测试。然后，它会修改文件并运行测试。

   ![Copilot 探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。在此过程中，编辑器可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会显示相应按钮；工作进行时无需选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板中请求确认运行测试的对话框屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，甚至有一些测试失败。这没有关系！Copilot 会在代码生成和测试之间反复调整，直到任务完成且未发现错误。

   ![完整 Copilot Chat 智能体模式会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 查看生成的代码，排查潜在问题。

> [!CAUTION]
> 请记住，始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器并试用新功能。
11. 确认一切正常并完成代码审查后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜你！本练习中，你学习了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。你学会了如何：

- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现功能。
- 让 Copilot 探索项目、识别相关文件并协调更改。
- 在合并到代码库之前审查智能体模式生成的更改和测试。

接下来，让我们[使用 Playwright MCP 服务器测试功能][next-lesson]并打开拉取请求。

### 额外探索练习 — 实现分页

随着游戏列表不断增长，需要启用分页。使用本练习中学到的技能，让 Copilot 更新网站以实现分页。请考虑以下事项：

- 遵循现有最佳实践，包括使用已有的说明文件。
- 决定分页方式，例如是否允许用户选择每页大小，还是固定大小。
- 在编写提示时，为 Copilot 提供实现所需的指导。
- 你可能需要与 GitHub Copilot 迭代，提出更改请求并提供上下文。这是使用 Copilot 的正常流程。

## 资源

- [Copilot ask、edit 和 agent 模式：功能与使用时机][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
