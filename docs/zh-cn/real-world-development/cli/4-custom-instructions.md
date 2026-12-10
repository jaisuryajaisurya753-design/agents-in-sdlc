---
title: "课程 4 - 使用自定义说明指导 Copilot"
description: "查看仓库说明、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应让 Copilot 能够获取相应指导。[说明文件][instruction-files]不仅描述你想要的代码*是什么样*，还说明代码应*如何组织*。现在你已经实现了筛选功能，接下来将查看 Copilot 使用的说明、添加一项文档标准，并将其应用于代码。

本课将完成以下任务：

- 了解仓库说明和按路径指定的说明如何传递给智能体。
- 更新说明文件，确保遵循代码标准。
- 查看说明文件对代码的影响。

## 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；适用时还应包括可注入的 `db` 参数。
- 可复用的 Astro 组件应说明其 `Props` 契约；相关代码发生更改时，也应更新注释。
- 应保留现有的格式和 lint 指南。

借助说明文件，你可以确保 Copilot 获得正确的信息，并按照这些实践完成任务。

## 说明文件

自定义说明可以为 Copilot 提供上下文和偏好设置，帮助它理解你的编码风格和要求。你可以通过这种方式引导 Copilot 提供更相关的建议和代码片段。你可以指定编码约定、库以及偏好的注释类型。说明既可以适用于整个仓库，也可以针对特定文件类型或任务。

说明文件分为两种：

- `.github/copilot-instructions.md`：每次针对该仓库的请求都会发送给 Copilot 的单个说明文件。文件内容应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南的文件。

> [!NOTE]
> 其他说明格式及其支持情况可能因环境而异。依赖特定格式前，请查看[自定义说明支持参考][custom-instructions-support]。

## 查看此项目中的自定义说明文件

入门项目已包含一组说明文件。先查看现有文件，再进行更改，以了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 查看文件，留意项目的简要说明和编码指导。这些说明适用于你在此仓库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并查看其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意文件顶部的 `applyTo` 字段；它设置一个 glob，用来确定说明适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向其他说明文件和现有项目文件的链接。这样可以将较大的说明集拆分成更小、可复用的文件，并为 Copilot 提供参考示例。

## 更新说明文件，使其符合团队指南

现有文件是不错的起点，但仍有不足。我们将修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分应位于第 35 行附近。
2. 将以下内容添加为最后一条：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的说明

Copilot CLI 会在对话开始时加载仓库说明。保存更新后的说明后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的同时应用新指南。

1. 如果筛选对话仍处于打开状态，请输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在仓库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认当前已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指南：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认其准确解释了代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何从说明文件中获取上下文，并将一项新标准应用到了功能中。具体来说，你：

- 了解了仓库说明和按路径指定的说明如何传递给智能体。
- 更新了说明文件，以确保遵循代码标准。
- 查看了说明文件对代码的影响。

接下来，你将[自定义并运行可复用的质量检查技能][next-lesson]，确保 lint 和测试能够一致地运行。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持情况][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件及其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
