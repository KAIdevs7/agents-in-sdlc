---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置和测试都已保存在同一分支上。现在一起审查这些内容并创建拉取请求。你已经亲自合并了星级评分拉取请求 (PR)；这次将让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常，功能、指令更新、技能更新和 QA 智能体会分别放在几个 PR 中。为简化本研讨会，你将完整的筛选功能和质量工作流保留在同一个会话和分支中，并通过这个 PR 一并交付。

本课将：

- 了解 Agent Merge 的用途，以及它如何自动管理合并生命周期。
- 检查完整功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，你使用 Copilot 规划、实现并验证了一项功能。现在，Tailspin Toys 希望自动处理剩余 PR 工作，同时由开发人员掌控合并授权。

## 介绍 Agent Merge

**Agent Merge** 会自动处理在 GitHub Copilot app 中完成拉取请求所需的剩余工作。启用后，应用中的会话会读取 PR，并解决阻止合并的问题，例如修复失败的持续集成 (CI) 检查、回复审查意见，以及在需要时变基；GitHub 允许后，它便会合并 PR。该流程在后台运行，即使应用重启也会继续，并会在 PR 合并后自动关闭。

到目前为止，你都是自己选择 **Merge pull request**。Agent Merge 可以代你处理这项工作，但要编辑代码和合并 PR，仍需你明确授权。授予合并权限前，请先审查它可以执行的操作和已有工作。

## 使用 Agent Merge 管理 PR

所有代码都已创建并审查完毕，现在让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉列表。
3. 选择 **Agent Merge**。按钮会变为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉列表中的选项并不会启动该流程。

Agent Merge 流程随即开始，它将：

- 创建包含标题和描述的拉取请求。
- 如果会话从 issue 开始，则在 PR 描述正文中引用相关 issue。
- 变基，或解决与目标分支之间可能存在的合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控 PR 中其他开发人员或 Copilot 代码审查的反馈，并进行更新以解决评论。
- 选择是否在所有检查通过后自动合并 PR。

现在让 Agent Merge 在所有检查通过后也合并 PR！

5. 授予合并权限前，请审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉列表。
7. 确认 **Merge pull request** 旁边有复选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并解决报告的任何阻碍。继续前，请确认 PR 状态为 **Merged**；仅启用合并权限或看到智能体正在运行，不代表 PR 已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护措施或缺少的权限。继续之前，请先解决这些阻碍。

## 总结与后续步骤

你已自动化开发流程中的多个部分，包括生成代码、测试和验证代码，以及处理拉取请求。本课中，你：

- 了解了 Agent Merge 的用途，以及它如何自动管理合并生命周期。
- 检查了完整功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建分类画布][next-lesson]，探索使用智能体检查、规划和可视化工作的更丰富方式。

## 资源

- [使用 GitHub Copilot app 管理 issue 和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
