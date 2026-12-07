---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルター機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードが動作することを確認し、命令ファイルを使ってプロジェクト標準に従わせました。テストや lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

このような繰り返し作業には、**エージェントスキル**が適しています。スキルは、こうした操作を適切に実行する方法を Copilot に伝えます。

このレッスンでは、次の内容を学習します。

- 既存の `quality-checks` スキルを確認する。
- 結果の報告形式をカスタマイズする。
- スキルを再読み込みして実行する。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` スキルを使います。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## 命令、スクリプト、リソース

エージェントスキルは、再利用可能なタスクの命令、実行可能なスクリプト、補助リソースをまとめたものです。基本的には、スキル名のフォルダーにある `SKILL.md` ファイルで構成されます。Markdown ファイルには、スキルの内容と使用するタイミングを定義する `name` と `description` のフロントマター、概要、ガイダンスを記載します。スキルから呼び出すスクリプトやその他のリソース用に、サブフォルダーを追加することもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルには `SKILL.md` だけがあり、プロジェクトに用意されたコマンドを使います。

スキルは、チームで共有して再利用できるリポジトリアセットとしてプロジェクトの `.github/skills` に置くことも、ユーザー用の `~/.copilot/skills` に置くこともできます。

## スキルを確認する

Tailspin Toys のチームが単体テスト、lint、型チェックに使用する `quality-checks` スキルを確認しましょう。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description によって、Copilot はスキルを呼び出すタイミングを判断できます。
3. 命令を読み、Copilot がテストと lint を実行する方法を確認します。
4. **Results output formatting** セクションがまだないことを確認します。

## 変更を加える前にスキルを実行する

Copilot CLI では、スキルを直接呼び出すことも、自然言語で実行を依頼することもできます。3 つのチェックを実行してもらいましょう。

1. Interactive モードでフィルター機能の会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   単体テスト、lint、型チェックのために quality-checks スキルを実行してください。
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、ツールが報告した実際の結果が分かるレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの最後に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   完了したら、実行した各コマンドと、その結果が成功、失敗、またはブロックのいずれかを報告します。ツールが報告した場合に限り、テスト件数、所要時間、エラー、警告、その他の指標を含めます。失敗やブロックがある場合は次に行う作業を示し、スキップされたチェックや未完了のチェックを成功と表現しないでください。
   ```

3. ファイルが自動的に保存されます。

## 更新したスキルを実行する

スキルを編集したので、動作を確認しましょう。Copilot CLI は会話を再起動せずに、編集されたスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを使います。

   ```plaintext
   単体テスト、lint、型チェックのために quality-checks スキルを実行してください。
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使いました。このレッスンでは、次の作業を行いました。

- 単体テスト、lint、型チェック用の `quality-checks` スキルを確認した。
- 結果の報告形式をカスタマイズした。
- スキルを再読み込みして実行した。

この変更はフィルター機能とともに機能 PR に含めます。次は [Playwright MCP サーバー][next-lesson]を使い、Copilot がサイトを直接操作できるようにします。

## スキルの例

コミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と組み込みのエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
