---
title: "练习 1 - 自定义说明 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解背景信息，就应确保这些上下文可供使用。向 Copilot 提供上下文的方式有很多，其中一种重要方式是使用[指令文件][instruction-files]来指导代码生成。

在本练习中，你将：

- 了解如何通过存储库自定义说明和特定路径的指令文件，向 Copilot 提供项目上下文、编码指南和文档标准；
- 使用当前说明生成筛选功能的第一部分数据（出版商 helper）；
- 将新的全存储库标准添加到 `.github/copilot-instructions.md`；
- 再次运行相同的提示，观察生成的代码如何采用新标准；
- 将说明更新和筛选功能基础提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能无法遵循所有既定标准，因为 Copilot 具有非确定性。本练习的目的是观察更新说明后行为的*趋势*，而不是逐字符获得完全相同的输出。

## 指令文件

### 场景

作为一家优秀的开发团队，Tailspin Toys 对开发实践有一系列指南和要求：

- 数据层始终需要单元测试。
- 用户界面应采用深色主题并具有现代感。
- 代码应包含 TSDoc 注释文档。
- 每个文件开头都应有描述文件用途的注释块。

通过使用指令文件，你可以确保 Copilot 获得正确的信息，并按照这些实践完成任务。

### 自定义说明

自定义说明可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和要求。你可以指定编码约定、库，甚至希望代码包含的注释类型。你可以为整个存储库创建说明，也可以针对特定文件类型或任务创建说明。

指令文件有两种：

- `.github/copilot-instructions.md`：单个指令文件，会针对存储库中的**每个**请求发送给 Copilot。文件应包含与大多数请求相关的项目级信息，例如技术栈、项目概述、最佳做法和其他全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型的文件。你可以为 TypeScript 或 Astro 等语言，或创建 UI 组件、单元测试等任务提供指南。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时会使用存储库级说明，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳做法

全面介绍如何创建指令文件超出了本研讨会的范围。示例项目展示了一种有代表性的方法。总体来说：

- 让 `copilot-instructions.md` 专注于项目级指导，例如项目内容、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件提供针对文件类型（单元测试、Astro 组件、数据层）或特定任务的说明。
- 使用自然语言，确保指导清晰，并提供正确和错误代码的示例。

创建指令文件没有唯一的方法，正如使用 AI 也没有唯一的方法。通过不断尝试，找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有一套完善的指令文件。浏览本项目时，你会看到针对多种任务的文件，包括[用户界面更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同界面提供此功能的方式不同（例如，VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`）；相关课程会在适当时介绍。
>
> 如需模板或起点，请浏览 [awesome-copilot][awesome-copilot]，其中收集了指令文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目的自定义说明文件

阅读此存储库提供的指令文件：一个核心 `copilot-instructions.md` 和一组适用于各种任务的 `*.instructions.md` 文件。可在编辑器或 GitHub Web 界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 中，留意嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于与 Copilot 的任何交互。
3. 打开并浏览 `.github/instructions` 文件夹。这里包含适用于 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 模式，确定说明适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会受其影响。
5. 查看本项目创建单元测试的专门说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。注意其中指向其他指令文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令集拆分成较小、可重复使用的文件，也可以为 Copilot 指定可参考的示例。路径相对于指令文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码内文档。接下来将添加 TSDoc 注释和文件注释头的规则。

## 为更改创建分支

遵循最佳做法，为更改创建一个分支。

1. 返回上一个练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明*之前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，以开始新的对话。不同练习所用的模式和模型可能不同；相关步骤会在需要时说明。

若要查看自定义说明的影响，先在当前指令文件的基础上发送提示。随后更新文件并再次发送相同提示，比较两次结果。

1. 关闭之前练习中打开的编辑器标签页，让 Copilot 仅获取所需上下文。
2. 打开 `src/lib/publishers.ts`，向 Copilot 指明 helper 的位置。
3. 在 Chat 视图的代理下拉菜单中选择 **Agent**，以便 Copilot 应用文件更改。

   ![Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及 helper 文件及其测试。
6. 注意，建议的 helper 是一个类型化函数，它将 `db` 客户端作为第一个参数，并返回类型化的出版商数组。这来自 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层约定。
7. 注意，建议的代码**缺少** TSDoc 注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，因此即使没有要求，它也可能添加注释。这没有问题；重点是说明更新后*一致性*有所提升。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在为存储库记录编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常在第 27 行附近。它记录了项目编码标准，但尚未规定代码内文档要求，因此生成的 helper 没有注释。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在存储库级文件 (`.github/copilot-instructions.md`) 中设置全局指导，也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务设置说明。刚才添加的注释规则属于项目全局标准，适合放在存储库级文件中。

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清除之前的上下文。
2. 再次单击 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意，现在建议的文件开头包含类似以下注释块的内容：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的出版商数据访问 helper。
    * 提供从数据库检索出版商信息的函数。
    */
   ```

5. 注意，建议的函数现在包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * 返回包含所有出版商 ID 和名称的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 一个解析为出版商对象数组的 Promise。
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用到真实代码中，以供下一练习使用。

## 提交说明并推送分支

指令文件和其他资源一样，使用版本控制进行管理。现在提交更改并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和 helper 更改已经存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新，以及 Copilot 为 helper 基础版本更改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他辅助更改（例如测试），也请添加相应文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

推送分支后，创建拉取请求，并将其关联到待办事项中的文档标准 issue。GitHub 工具已连接到项目，因此可以让 Copilot 查找 issue、创建可关闭该 issue 的 PR，然后进行合并。

> [!NOTE]
> 这是 Copilot 首次代表你在 GitHub 上操作的练习。项目模板已将 GitHub 工具接入工作区，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示进行授权。稍后的练习会介绍这种连接（Model Context Protocol）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认代理选择器中已选中 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的 issue，并从当前分支创建 PR；PR 描述中应同时说明指令更新和为后续筛选工作添加的出版商 helper 基础。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 将开始查找 issue 并创建 PR。
5. 如果 Copilot 请求代表你执行 GitHub 操作，请检查命令并酌情选择 **Allow**。
6. PR 创建后，使用以下提示要求 Copilot 合并 PR 并在本地切回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 如果 Copilot 请求代表你执行 GitHub 操作和 shell 命令，请检查命令并酌情选择 **Allow**。

你已借助 GitHub Copilot 创建并合并拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何从项目的指令文件中获取上下文，并使用 VS Code 中的 Copilot Chat 完成了以下任务：

- 发送代码生成提示，并观察现有说明下 Copilot 生成的内容；
- 向 `.github/copilot-instructions.md` 添加全存储库标准；
- 再次发送相同提示，观察建议的代码采用新标准；
- 将说明更新和 helper 基础提交到 `main`，供下一练习使用。

接下来，你将在[代理模式][next-lesson]中运用这些说明，让 Copilot 在整个代码库中添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义说明的最佳做法][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot — 指令文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
