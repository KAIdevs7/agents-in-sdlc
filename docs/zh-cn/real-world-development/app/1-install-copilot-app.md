---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接从模板创建的存储库，熟悉工作区，并尝试一次简单聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款用于智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道开箱即用。它专为需要并行引导多个智能体的工作流设计，每个智能体都在独立工作区中运行，让你无需亲自完成所有工作，并可自动化重复任务。Node.js 已安装、项目副本也已准备就绪，现在就安装应用并连接存储库。

本课将：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到应用。
- 熟悉工作区，包括模板为你预先创建的待办事项。
- 尝试一次简单聊天，了解应用本身。

## 场景

团队正采用 AI 智能体处理不断增长的待办事项。Copilot app 将这些工作集中在一个位置，你可以在其中领取 issue、运行智能体、审查更改并合并拉取请求。本课会完成安装和连接，并让你熟悉如何围绕项目开始对话。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略处于启用状态。

## 安装并配置 GitHub Copilot app

要使用 GitHub Copilot app，第一步自然是安装应用。Windows、macOS 和 Linux 均提供相应版本。现在安装应用、完成身份验证，并将 Tailspin Toys 存储库添加到应用。

1. 在浏览器中打开 [GitHub Copilot app 的主页][download-app]。
2. 下载适用于你平台的应用，并按照主页上的说明安装。
3. 安装完成后打开应用。
4. 选择 **Sign in to GitHub**，按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用具有数据驻留功能的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云帐户完成新手引导。然后打开 **Settings**，选择 **Accounts**、**Add account**，再选择 **GitHub Enterprise Server**。按照浏览器中的提示授权应用，如[企业服务器登录指南][ghes-sign-in]所述。

5. 如果新手引导页面提供存储库选择，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，完成引导后再添加项目。
6. 按提示选择主题，然后完成新手引导。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已经列出，无需重复添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库出现在侧边栏中。此处使用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下，并在每个存储库下列出单独的会话。

## 熟悉工作区

项目已连接，现在花点时间熟悉界面。应用会将所有内容组织在侧边栏的几个区域中：

- **New** - 顾名思义，可以在此处与 Copilot 开始新的聊天会话！
- **Pull requests** - 通过应用原生 GitHub 集成显示你的拉取请求。你可以在此浏览和筛选 PR、检查 CI 状态并审查 PR，无需离开应用。
- **Issues** - 以相同方式显示你的 issue。你可以在此浏览和筛选 issue，并从 issue 启动会话。
- **Automations** — 已保存的智能体任务，可以按计划运行或随时运行。非常适合管理待办列表、执行定期项目维护或自动处理其他繁琐任务。总结课程会将其作为后续学习内容，而不是本工作坊中的另一项练习。
- **Customize** - 将 MCP 服务器、插件、技能和其他组件等功能添加到 Copilot app。你会使用它配置 Playwright MCP。
- **Chats** — 适合提问和头脑风暴的轻量对话，无需创建自己的分支或工作区。开始第一次聊天后，此部分会显示。如果未显示，请选择 **Sessions** 旁的 **+**，开始第一次聊天。
- **Sessions** — 用于显示存储库文件夹及其智能体会话。选择存储库名称（例如 `tailspin-toys`）可打开存储库视图；选择存储库下的会话则可返回该对话。每个会话都在自己的隔离工作区中运行，因此你可以同时运行多个会话，而不会让更改互相冲突。添加星级评分时，你会启动第一个会话。

随着研讨会推进，你会逐步了解工作区！

> [!TIP]
> 不确定时就问 Copilot！如果不知道如何操作，或不确定某项功能是否可用，可以直接询问 Copilot，它会帮助你。

### 查找预置的待办事项

几乎每个项目都有待办事项，Tailspin Toys 也不例外。现在探索创建模板时预先生成的待办事项。

1. 在侧边栏的 **Sessions** 下，选择 Tailspin Toys 存储库文件夹，而不是其下的单独会话。然后在存储库顶部导航中选择 **Issues**。
2. 按标题查找以下 issue，不要假设它们的编号：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择 issue 并阅读详情。每个 issue 都可以作为启动智能体会话的入口。完成第一个小更改后，你会从筛选功能 issue 开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示添加到 Copilot app 的存储库中的项目。想查看其他存储库中的工作项？将那些存储库也添加到应用中！

## 尝试快速聊天

熟悉应用的好方法之一，就是让它介绍**应用本身**；这正适合使用**快速聊天**。快速聊天可以提问或头脑风暴，而无需创建分支或工作树，因此非常适合快速、临时的问题，无需启动会话。

1. 在侧边栏中选择 **Chats** 旁边的 **+**，开始新聊天。如果尚未显示 **Chats**，请选择 **Sessions** 旁边的 **+** 开始第一次聊天，随后便会出现 **Chats**。
2. 询问应用自己的会话如何工作：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 在对话视图中阅读回复。你会了解到，每个会话都在自己的隔离 Git 工作树中运行，因此可以并行运行多个智能体，而不会让更改互相冲突。你可以继续当前对话，也可以随时开始新聊天。

## 总结与后续步骤

恭喜！你已经安装 GitHub Copilot app、连接项目并探索了工作区。你学会了：

- 安装应用并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区，并在 **Issues** 中查找预置的待办事项。
- 使用快速聊天询问简短的临时问题。

接下来，你将[启动第一个智能体会话][next-lesson]，并在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
