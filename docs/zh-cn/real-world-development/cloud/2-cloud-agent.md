---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都可能面临技术债务问题，例如未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主执行更新代码、添加功能等任务。任务完成后，它会生成一个草稿 PR，供开发人员审核。这样可以委派繁琐的任务、加快开发流程，让开发人员专注于更宏观的目标。

你将探索如何使用 Copilot 云智能体：

- 自定义代码生成环境；
- 确保操作安全执行；
- 编写范围明确的问题；
- 将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些希望处理的技术债务。最初受雇开发网站初始版本的承包商没有留下合适的文档——事实上，几乎完全没有文档。团队希望首先为应用中所有导出的函数添加 TSDoc 注释。

此外，设计团队准备改进游戏发现体验。他们希望每个游戏详情页都显示相关游戏（同一类别中的其他游戏），让用户可以继续浏览。现在不需要完善的实现，只需要可用于 UX 验收测试的版本。这项工作目前受阻，不过还有优先级更高的问题需要处理。

这两项任务都可能被推迟，很适合分配给 Copilot 云智能体。它可以异步处理任务，开发人员则可以继续处理其他工作，之后再回来审核结果并确认是否符合预期。

## 认识 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发人员一样在后台执行任务。就像与人类开发人员协作一样，可以通过多种方式分配任务，包括[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始工作。你可以在会话进行时或完成后查看过程。解决方案准备好审核后，Copilot 会在 PR 中提及你。

## 明确指令范围的重要性

GitHub Copilot 并非魔法，使用它并不意味着可以跳过思考。看似简单的操作深入分析后也可能很复杂，因此请[谨慎确定 Copilot 云智能体任务的范围][cloud-agent-best-practices]。将它视为 AI 编程伙伴：分阶段工作、持续学习和试验，并根据情况调整。生成式 AI 不会改变软件开发的基本原则。

## 本存储库中的自定义说明

之前的练习介绍了自定义说明及其对 Copilot 的指导作用。如果你已完成自定义说明实践练习，就已经见过 `.github/copilot-instructions.md` 的效果；如果还没有，现在可以快速查看。在将工作分配给 Copilot 云智能体之前，请只读检查本存储库中的指令文件，以便稍后识别其影响。

在 GitHub 存储库 Web 界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将说明限定应用于 `**/*.test.ts` 文件。

在下一节将 `Code lacks documentation` issue 分配给云智能体后，观察生成的 PR 是否包含 TSDoc 注释、TypeScript 约定和注释头。这些内容来自上述指令文件。稍后的课程审核 PR 时会再次说明。

## 设置 Copilot 云智能体的开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保一切就绪。将任务分配给 Copilot 也是如此，它的工作方式类似于软件工程师。

云智能体使用 [GitHub Actions][github-actions] 作为工作环境。你可以在 `.github/workflows/copilot-setup-steps.yml` 中配置[专用设置工作流][setup-workflow]，在智能体开始工作前运行，以便提供所需的开发工具和依赖项。此工作流已预先配置，可支持实验流程和学习体验。它会提供 Node.js、项目依赖项、端到端测试所需的 Playwright 浏览器，以及已迁移并填充数据的 SQLite 数据库，供 Astro 应用使用：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为*你的步骤*设置所需的最低权限。Copilot 将获得自己的令牌来执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

它看起来与其他 GitHub 工作流文件类似，但有几个关键点：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 PR 之前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你从存储库的 **Actions** 选项卡手动运行工作流。这有助于测试工作流是否成功，而不必等待 Copilot 运行它。

## 添加文档

尽管每个人都知道文档的重要性，许多项目仍然存在过时信息或完全缺少文档的情况。这类技术债务往往无人处理，降低效率，也让代码库维护和新成员加入团队变得更困难。Copilot 擅长创建文档，因此这是分配给云智能体的理想 issue。它会在后台生成所需文档。稍后的练习中，你将回来审核结果。

1. 在浏览器中打开新标签页，访问 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 创建新问题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

   ![Copilot 分配详细信息](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求 (PR)，标题类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看列表和即将执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到最新状态指示器。

16. 浏览实时会话，了解 Copilot 如何解决问题：探索代码并理解当前状态，暂停思考并确定合适的计划，然后编写代码。

这可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让我们能处理其他事情。我们将利用这一功能再分配一项任务，同时转而编写代码为应用添加功能。

## 在游戏详情页添加相关游戏部分

GitHub Copilot 云智能体的一大优势是可以拆分工作：你专注于一组任务，它同时处理另一组任务。即使为设计团队添加相关游戏部分不会花费太多时间，这些时间也可以用于其他工作。现在将任务分配给云智能体！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，你会在 issue 的第一条评论中看到几个 👀，表示 Copilot 已开始工作。

![Copilot 使用眼睛表情表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二个请求！云智能体的工作方式类似于软件工程师，因此你不需要持续监视它，完成后再审核即可。现在，让我们转而创建和使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将 issue 分配给 Copilot，让它异步处理。Copilot 可以帮助处理技术债务、创建新功能，或将代码从一个框架迁移到另一个框架。

你了解了以下概念：

- 自定义代码生成环境；
- 确保操作安全执行；
- 明确界定 issue 的范围；
- 将 issue 分配给 Copilot。

云智能体在后台工作时，我们可以开始创建和使用自定义代理。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用之前模块中介绍的自定义说明。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流的最佳做法][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
