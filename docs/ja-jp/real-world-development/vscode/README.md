---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使用しているコードエディターで GitHub Copilot を利用できます。Visual Studio Code (および GitHub Codespaces) で Copilot Chat のエージェントモードを操作し、MCP を通じて外部ツールに接続し、カスタムエージェントを活用します。Copilot はファイル、ターミナル、問題をすべて把握できるため、IDE を離れる必要はありません。

まずカスタム命令を追加し、Copilot がその命令に従うことを確認します。次にエージェントモードを使って、UI、データレイヤー、テストにまたがるフィルター機能を構築します。続いて Playwright MCP サーバーを接続し、Copilot にブラウザーを操作させて機能をテストしてから、プルリクエストを作成します。最後に、アクセシビリティ作業向けのカスタムエージェントを確認して使用し、エディターを離れずに変更を監視し、指示を追加して反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. カスタム命令][ex1] | コンテキスト | VS Code でカスタム命令を追加して確認する |
| [2. エージェントモード][ex2] | コード生成 | エージェントモードでフィルター機能を構築する |
| [3. Playwright を使った MCP][ex3] | 外部ツール | Playwright MCP サーバーを使ってブラウザーで機能をテストする |
| [4. カスタムエージェント][ex4] | 特化エージェント | カスタムエージェントを確認して使用する |
| [5. エージェントの管理][ex5] | 監視 | エージェントセッションを監視して指示を追加する |
| [6. 反復][ex6] | レビュー | Copilot の作業をローカルでレビューし、次の手順を選ぶ |
| [オプション: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit でモデルを準備し、エージェントをデプロイしてサイトに接続する |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランがある GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも完了できます。

[callout-student-plan-education]: https://github.com/education/students
## 始める

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
