---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は、Copilot CLI を基盤とするデスクトップアプリケーションで、エージェント主導の開発を 1 つの作業に集中できるワークスペースで実現します。並列エージェントセッション、切り替え可能なセッションモード、共有 Canvas、GitHub Issue とプルリクエストのネイティブな管理機能を利用できます。また、リベース、レビューのフィードバック、継続的インテグレーション (CI) の修正、マージまでプルリクエストを進める **Agent Merge** も使えます。

このワークショップでは、Tailspin Toys で一連の作業を行います。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価に対象を絞った変更を加え、ブラウザーでレビューして、最初のプルリクエスト (PR) を手動でマージします。
3. フィルター機能の Issue から開始し、**Plan** モードでアプローチを決め、**Autopilot** モードで構築して、**Interactive** モードでレビューします。
4. リポジトリの命令を更新し、フィルター機能の作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルター機能を試します。
7. quality assurance (QA) カスタムエージェントを作成して使い、要件、テスト範囲、検証結果をレビューします。
8. フィルター機能の変更全体をレビューし、2 つ目の PR に Agent Merge を使います。
9. Canvas が利用できるか確認し、Database Explorer を使ってから、リポジトリに保存するトリアージ Canvas を作成してテストします。必要な機能を利用できない場合は、そのブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

このワークショップでは、PR を 2 つ作成します。1 つ目は星評価、2 つ目は命令の更新、スキルの更新、QA プロファイル、テストを含むフィルター機能です。どちらも更新済みの `main` から開始します。フィルターと品質向上の作業では 1 つのセッション、worktree、ブランチを共有し、各ツールを学びながら変更を積み重ねます。最後の Canvas 演習も同じセッションで行い、PR ワークフローを繰り返さずに共有スペースの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成する |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認する |
| [2. 星評価を追加する: 手軽な改善][ex2] | 最初の変更 | 既存の評価と null の場合の表示を追加し、PR 1 をマージする |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューする |
| [4. カスタム命令で Copilot を導く][ex4] | コンテキスト | 命令を確認して更新し、フィルター機能に適用する |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize から MCP を設定し、フィルターの動作を確認する |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト範囲 | 専門プロファイルを作成して選択し、最終的な検証結果を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | フィルター機能、命令、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使う |
| [9. Canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使ってから、リポジトリに保存するトリアージ Canvas を作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、参考資料を振り返る |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作します。そのため、[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトの自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者は **GitHub Copilot app** ポリシーを有効にする必要があります。これは Copilot CLI ポリシーとは別の設定です。

## はじめる

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
