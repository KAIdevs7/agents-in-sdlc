---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、命令、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の実装、命令の更新、スキルの更新、quality assurance (QA) プロファイル、テストを 1 つのブランチに保存しました。すべてをまとめてレビューし、プルリクエストを開きます。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は、機能、命令の更新、スキルの更新、QA エージェントを複数の PR に分割します。ワークショップを簡潔に進めるため、フィルターと品質向上の作業は 1 つの会話とブランチで行い、これらの変更を 1 つの PR にまとめました。

このレッスンでは、次の内容を学習します。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを理解する。
- 機能の変更全体と検証結果を確認する。
- フィルター機能の PR を作成する。
- レビューの後に Agent Merge を有効にし、PR がマージされたことを確認する。

## シナリオ

フィルター機能の開発では、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys では、残りの PR 作業を自動化したいと考えていますが、マージの許可は開発者が管理します。

## Agent Merge とは

**Agent Merge** は、プルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR を妨げている問題に取り組みます。継続的インテグレーション (CI) のチェック失敗を修正し、レビューコメントに対応し、必要に応じてリベースした後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは、自分で **Merge pull request** を選択してきました。Agent Merge にその作業を任せることができます。有効にする前に、変更をレビューして準備ができていることを確認してください。

## Agent Merge を使って PR を管理する

コードの作成が終わりました。まとめてレビューし、PR を作成して、残りの作業を Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使って新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべてのチェックが成功すると、マージが実行されます。
7. Copilot から「PR #14 was squash-merged successfully.」などのメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージキュー、リポジトリの設定、権限の不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可されている方法に従ってレビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの処理など、開発プロセスの一部を自動化しました。このレッスンでは、次の内容を学習しました。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを理解した。
- 機能の変更全体と検証結果を確認した。
- フィルター機能の PR を作成した。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認した。

次は、コンテキスト、モデル、共有、任意のクラウドへの委任に使える [Copilot CLI のスラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
