---
title: "课程 10 - 回顾和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的连续工作流中使用了 GitHub Copilot CLI。你完成了以下任务：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到预置的筛选议题。
- 添加星级评分，在转发浏览器中检查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中制定方法，在 Autopilot 模式中实现，并在 Interactive 模式中审查。
- 使用自定义说明指导智能体，然后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并使用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了筛选功能的完整更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本工作坊有两个 PR 里程碑，每个里程碑都位于从更新后的 `main` 创建的独立分支中：

1. **星级评分：**在游戏卡片上显示现有的 `starRating`，并明确标识尚未评分的游戏。
2. **筛选和质量工作流：**实现筛选功能，更新说明并将其应用到功能，自定义 `quality-checks` 报告，创建 QA 配置文件并添加相关测试。

从规划筛选功能到打开 PR，你都使用了同一个对话和分支。为简化本工作坊，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查了代码：自动化测试、亲自在浏览器中检查，以及 Copilot 通过 MCP 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 在 PR 创建前将这些结果与需求和测试覆盖率审查结合起来。

添加的测试应弥补实际缺口；QA 运行后不需要添加新测试也可能是正确的。授权合并前请审查代码和证据，并在更改后更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可以在不同对话中复用这些自定义配置，并根据团队需求进行调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专业角色，MCP 服务器用于连接外部工具。请检查实际更改和工具结果，而不只是智能体的摘要。

根据任务选择**模式和模型**。开始实现前使用 **Plan** 规划方案，对范围明确的更改使用 **Interactive** 及时跟进，对定义清晰的任务使用 **Autopilot**。常规编辑可选择速度更快的模型，复杂任务则选择能力更强的模型。

上下文和基础设施同样重要。清晰说明你想构建*什么*、*为什么*以及*如何构建*，会显著影响输出结果。

## 更多可探索的内容

你已完成核心工作流。还有一些值得了解的 CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独的任务。
- 使用 `/delegate` 将任务发送给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用它。将它用于生产代码、个人项目，或那个想了很多年却一直没开始的小应用。与团队分享你的经验，也向团队学习。同时，别忘了继续查看文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
