---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务问题。这可能是尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体专为更新代码、添加功能等任务而设计，能够自主完成工作。任务完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

你将在 Copilot 云智能体中探索以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 编写范围明确的 issue 的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商留下的文档状况不佳，实际上完全缺失。团队希望首先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队也准备改善游戏发现体验。他们希望在每款游戏的详情页上显示相关游戏，也就是属于相同类别的其他游戏，让用户可以继续浏览。现在不需要完善的实现，只要有可用于用户体验验收测试的版本即可。虽然这项工作目前受阻，但其他 issue 的优先级更高。

这两项任务都可能很快被降级到较低优先级，非常适合分配给 Copilot 云智能体。Copilot 云智能体可以异步处理任务，让开发人员专注于其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式类似开发人员。与开发人员协作一样，你可以通过多种方式启动工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置工作环境并开始处理任务。任务进行期间或完成后，你都可以查看 Copilot 会话。提出的解决方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 编写范围明确的指令的重要性

GitHub Copilot 没有魔法，不能替你省去思考。看似简单的操作也可能包含复杂细节，因此[为 Copilot 云智能体明确任务范围][cloud-agent-best-practices]非常重要。应将它视为 AI 结对程序员：分阶段工作、学习、尝试并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果你已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的实际效果；否则，现在可以快速查看一下。在将工作分配给 Copilot 云智能体前，先只读查看此存储库中已有的指令文件，稍后便于观察它们的效果。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md` - 查看 **Code standards** 部分，尤其留意 TypeScript 约定和 TSDoc 文档注释方面的要求。
- `.github/instructions/unit-tests.instructions.md` - 留意 `applyTo` frontmatter，它将指令限定到 `**/*.test.ts` 文件。

下一节中将 `Code lacks documentation` issue 分配给云智能体时，留意生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自上述指令文件。稍后的练习中，我们还会再次检查 PR。

## 为 Copilot 云智能体设置开发环境

编写代码通常需要特定环境，并需要运行一些设置脚本，以确保环境状态良好，无论执行者是谁都一样。将任务分配给以类似软件工程师 (SWE) 方式工作的 Copilot 时也不例外。

云智能体使用 [GitHub Actions][github-actions] 作为工作环境。你可以通过 `.github/workflows/copilot-setup-steps.yml` 文件创建和配置[专用设置工作流][setup-workflow]，让它在开始工作前运行，以便访问所需开发工具和依赖项。实验室已预先配置此工作流，以确保流程顺利并提供学习机会。对于单个 Astro 应用，它会确保 Copilot 可以访问 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤设置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），就需要 `contents: read` 权限。如果不在设置步骤中克隆，Copilot 会在步骤完成后自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

这看起来与其他 GitHub 工作流文件类似，但有几个要点：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求之前，GitHub Actions 会先运行此作业。
- 留意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流。这样可以测试工作流是否成功，而不必等待 Copilot 运行它。

## 添加文档

每个人都知道文档的重要性，但大多数项目的文档要么过时，要么完全缺失。这类技术债务经常无人处理，会拖慢效率，使代码库更难维护，也让新开发人员更难加入团队。幸运的是，Copilot 很擅长生成文档，因此这是分配给 Copilot 云智能体的理想任务。它会在后台生成所需文档。稍后的练习中，你会回来审查这些成果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 创建新 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求 (PR)，其标题应类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建的待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会出现在 PR 中。Copilot 正在创建工作环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看列表和 Copilot 准备完成的任务。
14. 向下滚动拉取请求时间线，你应该会看到 Copilot 已开始处理 issue。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 留意你可以滚动查看实时会话以及 Copilot 的问题解决过程，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及编写代码。

这可能需要几分钟。Copilot 云智能体的一项主要优势是能够异步执行任务，让我们可以专注于其他工作。接下来就利用这个优势：再将另一个任务分配给 Copilot 云智能体，同时着手为应用编写功能代码。

## 在游戏详情页添加相关游戏部分

正如前面提到的，GitHub Copilot 云智能体的一大优势是可以拆分任务，让你在处理一组任务时由智能体负责另一组任务。为设计团队添加相关游戏部分可能不会花很长时间，但这段时间仍可用于处理其他工作。现在将任务分配给 Copilot 云智能体！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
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

  ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，你应该会在 issue 的首条评论中看到一组 👀，表示 Copilot 已开始处理任务！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二个请求！Copilot 云智能体以类似软件工程师的方式工作，因此不需要持续监控，等任务完成后审查即可。现在将注意力转向创建并使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将 issue 分配给云智能体，让它异步处理。可以使用 Copilot 解决技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你探索了以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 编写范围明确的 issue 的重要性。
- 将 issue 分配给 Copilot。

云智能体正在后台处理任务。现在可以转向创建并使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用之前课程中介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
