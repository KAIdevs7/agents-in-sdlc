---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメントの標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[命令ファイル][instruction-files]には、求めるコードだけでなく、コードの構成方法も記述できます。フィルター機能を構築したので、Copilot が使用した命令を確認し、ドキュメントの標準を追加して、コードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリの命令とパスを対象にした命令ファイルがエージェントに届く仕組みを確認する。
- コーディング標準に従うよう、命令ファイルを更新する。
- 命令ファイルがコードに与える影響を確認する。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。例として、次のようなものがあります。

- コメントにはコードをそのまま言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述する。該当する場合は、注入可能な `db` 引数も含める。
- 再利用可能な Astro コンポーネントには `Props` コントラクトを記述し、関連コードが変わったらコメントも最新の状態に保つ。
- 既存のフォーマットと lint のガイダンスを維持する。

命令ファイルを使い、Copilot がこれらの開発慣習に沿って作業できるよう、適切な情報を提供します。

## 命令ファイル

カスタム命令を指定すると、Copilot にコンテキストや希望を伝え、コーディングスタイルや要件を理解しやすくできます。命名規則、ライブラリ、コードに含めるコメントの種類なども指定できます。リポジトリ全体に適用する命令と、特定のファイルに適用する命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに対する**すべての**要求で Copilot に送信される単一の命令ファイルです。多くの要求に関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル形式、タスクに関するガイドラインを記載します。

> [!NOTE]
> ほかの形式の命令ファイルやそのサポート状況は、環境によって異なります。特定の形式を使用する前に、[カスタム命令のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム命令ファイルを確認する

スタータープロジェクトには、すぐに使える命令ファイルが含まれています。変更を加える前に、既存の内容を確認して影響を理解しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく)、`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。この命令は、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。冒頭の `applyTo` フィールドが、命令の適用対象となるファイルを指定する glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの命令ファイルや既存のプロジェクトファイルへのリンクを確認します。大きな命令セットを再利用可能な小さなファイルに分割し、参考となる例にリンクできます。

## チームのガイダンスに合わせて命令ファイルを更新する

既存のファイルはよい出発点ですが、追加が必要です。コアの `copilot-instructions.md` ファイルを変更し、新しく生成される TypeScript に TSDoc コメントを追加するよう指示します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。更新した命令を保存したら、Copilot CLI を終了してフィルター機能の会話を再開します。機能のコンテキストを保ったまま、新しいガイダンスを読み込めます。

1. フィルター機能の会話が開いている場合は `/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチに切り替わっていることを確認して、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   求められた場合はフィルター機能の会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. 次のように依頼して、更新したガイダンスをコードに適用します。

   ```plaintext
   先ほど命令とコードのガイダンスを更新しました。生成したコードをそのガイダンスに合うように更新してください。
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が命令ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。このレッスンでは、次の作業を行いました。

- リポジトリの命令とパスを対象にした命令ファイルがエージェントに届く仕組みを確認した。
- コーディング標準に従うよう、命令ファイルを更新した。
- 命令ファイルがコードに与える影響を確認した。

次は、再利用可能な [quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
