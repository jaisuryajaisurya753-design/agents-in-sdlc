---
title: "课程 7 - 创建和使用 QA 智能体"
description: "创建 QA 自定义智能体，将议题要求、质量检查技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中查看筛选体验。现在，你将把这些功能整合到一个具有明确 QA 流程的自定义智能体中。

本课将完成以下任务：

- 了解自定义智能体如何与说明、技能和 MCP 工具协作。
- 创建并检查可复用的质量保证配置文件。
- 选择 QA 智能体，并根据筛选议题审查其发现。

## 场景

Tailspin Toys 希望在打开拉取请求 (PR) 前，以一致的方式审查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置文件中定义的 Copilot 专业版本。配置文件说明智能体的用途、说明和可用工具。在本工作坊中，你将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的自定义功能各有不同用途。仓库说明描述团队标准。`quality-checks` 技能打包可重复运行的检查。Playwright MCP 提供浏览器工具。QA 配置文件则告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代其他功能，也不需要另开对话。

## 创建 QA 配置文件

在打开功能 PR 之前，你将让 Copilot 创建一个可复用的 QA 配置文件。该配置文件将定义 QA 执行的检查以及智能体必须遵守的限制。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 让默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，请先检查配置文件，确认 Copilot 捕获了预期的 QA 流程和限制。这样可以避免配置不完整或范围过大的智能体在你只想验证功能时修改实现。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必需字段；`name` 为可选字段，但添加后可为智能体提供清晰的显示名称。
3. 阅读配置文件说明，并确认 QA 从需求入手、遵循仓库说明、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持其发现的证据，在更改实现代码前征求同意，并且不会提交更改或打开拉取请求。
5. 如果生成的配置文件缺少上述职责或限制，请先让默认智能体修改，再继续操作。

## 根据议题运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置文件后，请恢复同一个筛选对话并选择 QA，这样它就能使用对话中已有的议题和计划决策。

1. 使用以下命令启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能不会立即出现在可用智能体列表中。不过，上述命令仍会启用它。

2. 使用以下提示，请 QA 智能体审查该功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体将开始工作。
4. 完成后阅读它提供的报告。

## 总结和后续步骤

你已在工作流中添加了可复用的专业角色，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何与说明、技能和 MCP 工具协作。
- 创建并检查了可复用的质量保证配置文件。
- 选择了 QA 智能体，并根据筛选议题审查了它的发现。

现在，实现、技能更新、QA 配置文件、测试和验证报告都已准备好接受审查。接下来，你将[把它们整合到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
