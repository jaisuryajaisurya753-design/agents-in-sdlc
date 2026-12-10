---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解一些背景信息，就应确保它能够获取这些上下文。[说明文件][instruction-files]可提供指导，让 Copilot 不仅了解你想让它做*什么*，还了解你希望它*如何*完成工作。

本练习将完成以下任务：

- 了解如何通过仓库自定义说明和按路径指定的说明，将项目上下文、编码指南和文档标准传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加一项适用于整个仓库的新标准。

> [!NOTE]
> 与 VS Code 和 CLI 环境不同，本练习不会比较提示的*更新前后*效果。Copilot cloud agent 会异步处理 GitHub 议题，因此很难实时并排展示效果。稍后的练习中，你可以在审查云智能体生成的拉取请求时看到说明文件的影响。

## 说明文件

### 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式并具有现代风格。
- 应通过 TSDoc 文档注释在代码中添加文档。
- 应在每个文件开头添加注释块，说明该文件的用途。

借助说明文件，你可以确保 Copilot 获得正确的信息，并按照这些实践完成任务。

### 自定义说明

自定义说明可以为 Copilot 提供上下文和偏好设置，帮助它理解你的编码风格和要求。你可以通过这种方式引导 Copilot 提供更相关的建议和代码片段。你可以指定编码约定、库以及偏好的注释类型。说明既可以适用于整个仓库，也可以针对特定文件类型或任务。

说明文件分为两种：

- `.github/copilot-instructions.md`：每次针对该仓库的请求都会发送给 Copilot 的单个文件。内容应包括适用于大多数聊天或 CLI 请求的项目信息，例如技术栈、项目概述、最佳实践和其他全局指南。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型创建的文件，可用于为 TypeScript 或 Astro 等语言提供指南，也可用于创建 UI 组件或一组单元测试等任务。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时，都会使用仓库级说明以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

完整介绍如何创建说明文件超出了本工作坊的范围。不过，示例项目展示了一种常见做法。总体而言：

- 让 `copilot-instructions.md` 专注于项目级指南，例如项目用途、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（单元测试、Astro 组件、数据层）或特定任务提供说明。
- 使用自然语言，确保指南清晰。提供代码应该和不应该采用的写法示例。

创建说明文件没有唯一的方法，使用 AI 也是如此。通过尝试找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一组完善的说明文件。浏览本项目中的文件时，你可能会发现针对多种任务的说明，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面提供的方式有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。与你所在环境相关的课程会在合适的位置介绍这些功能。
>
> 想查找模板或起点？请查看 [awesome-copilot][awesome-copilot] 仓库，其中收集了说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看此项目中的自定义说明文件

花些时间查看仓库中自带的说明文件：一个核心 `copilot-instructions.md` 和多个适用于不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网站界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 中，留意嵌套的 **GitHub Actions Workflows** 指南。这些指南适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并查看其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段；它设置一个相对于仓库根目录的 glob，用于确定说明适用的文件。在此处，任何符合 `**/*.test.ts` 等模式的 TypeScript 测试文件都会匹配。
5. 查看此项目中创建单元测试的专用说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。查看指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型说明集拆分成更小、可复用的文件，并为 Copilot 提供代码生成参考。（这些路径是相对于说明文件所在位置，而不是仓库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 章节记录了项目的编码标准，但尚未要求在代码中添加文档。接下来将添加 TSDoc 文档注释和文件注释头的规则。

## 添加一项仓库级标准

这是你在此处唯一要进行的编辑：添加一项全项目规则，要求使用 TSDoc 文档注释和文件级注释头在代码中包含文档。稍后的练习中，云智能体会在处理你分配的议题时应用此规则。

编辑前，请创建一个分支（云智能体会从议题目标分支读取说明，但创建分支可以让你有条理地提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加仓库编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到靠近第 27 行的 **Code formatting requirements** 章节。留意其中记录了项目编码标准，但尚未包含代码文档规则，因此生成的 helper 没有文档注释。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所示，可在仓库级文件 (`.github/copilot-instructions.md`) 中设置全局指南，也可使用 `*.instructions.md` 为特定语言、文件类型或任务添加说明。仓库级文件适合放置整个项目通用的标准，例如刚刚添加的文档注释规则。

## 提交、推送并合并说明更新

云智能体会从议题目标分支读取说明文件。在下一练习中将议题分配给 Copilot 时，它会从 `main` 创建分支。因此，说明更改必须合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并将其合并。下一练习中，云智能体处理分配给它的议题时会读取这些说明。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。此处创建分支是为了模拟真实项目中的工作流程。

## 总结和后续步骤

你已了解 Copilot 如何从项目说明文件中获取上下文，并在 `.github/copilot-instructions.md` 中添加了一项适用于整个仓库的新标准。接下来的练习中，你会看到云智能体生成的拉取请求如何应用此标准。

接下来，将[第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
