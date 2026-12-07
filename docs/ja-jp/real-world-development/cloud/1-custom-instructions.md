---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot が背景情報を知る必要がある場合は、そのコンテキストを利用できるようにします。[命令ファイル][instruction-files]を使ってガイダンスを提供すると、Copilot は何をするかだけでなく、どのように実行するかも理解できます。

この演習では、次の内容を学習します。

- リポジトリのカスタム命令とパスを対象にした命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムで影響を比較するのが難しいためです。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。例として、次のようなものがあります。

- データレイヤーには必ず単体テストを用意する。
- UI はダークモードにし、現代的な見た目にする。
- TSDoc のドキュメントコメントをコードに追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加する。

命令ファイルを使い、Copilot がこれらの開発慣習に沿って作業できるよう、適切な情報を提供します。

### カスタム命令

カスタム命令を指定すると、Copilot にコンテキストや希望を伝え、コーディングスタイルや要件を理解しやすくできます。命名規則、ライブラリ、コードに含めるコメントの種類なども指定できます。リポジトリ全体に適用する命令と、特定のファイルに適用する命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに対する**すべての**要求で Copilot に送信される単一の命令ファイルです。Copilot に送る多くのチャットや CLI の要求に関係する、プロジェクトレベルのコンテキストを記載します。技術スタック、開発対象の概要、ベストプラクティス、全体的なガイダンスなどを含められます。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式に対する命令ファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成や単体テストの追加などのタスクについて、ガイドラインを指定できます。

> [!NOTE]
> IDE で作業する場合、命令ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの命令と `applyTo` フロントマターがある `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格に基づく命令ファイルも[サポートしています][custom-instructions-support]。

### 命令ファイルを管理するためのベストプラクティス

命令ファイルの作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプルプロジェクトの例は一般的な方法を示しています。基本として、次の点を意識してください。

- `copilot-instructions.md` には、開発対象の説明、プロジェクト構成、全体的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ファイル形式 (単体テスト、Astro コンポーネント、データレイヤーなど) や特定のタスクに関する命令を記載します。
- 自然な言葉を使い、ガイダンスを明確にします。コードのよい例と避けるべき例を示します。

命令ファイルの作成方法に決まった形はありません。AI の使い方と同じように、実際に試しながらプロジェクトや環境に合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な命令ファイルを用意することをお勧めします。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの命令が見つかります。
>
> Copilot に命令ファイルを作成してもらうこともできます。使用環境によって操作は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。各環境のレッスンで関連する操作を説明します。
>
> テンプレートや出発点を探している場合は、命令ファイル、カスタムエージェントなどを集めたリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに含まれる命令ファイルを確認しましょう。コアの `copilot-instructions.md` が 1 つと、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスも確認してください。これらの命令は、Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。冒頭の `applyTo` フィールドが、リポジトリのルートからの相対パスに対して命令を適用する glob であることを確認します。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテストファイルが対象です。
5. このプロジェクトで単体テストを作成するための命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、最後までスクロールします。`unit-tests.instructions.md` などの命令ファイルや、プロジェクト内の既存ファイルへのリンクを確認します。これにより、大きな命令セットを再利用できる小さなファイルに分け、コード生成時に参考にする例を示せます。ここで使われているパスは、リポジトリのルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc のドキュメントコメントとファイルヘッダーのルールを追加します。

## リポジトリに新しい標準を追加する

この演習で編集するのは、コード内に TSDoc のドキュメントコメントとファイル単位のコメントヘッダーを追加するという、プロジェクト全体のルールです。後の演習で Issue を割り当てると、cloud agent はこのルールに従います。

編集の前に作業用のブランチを作成します。cloud agent は Issue の対象となるブランチから命令を読み込みますが、変更をきちんとコミットするため、先にブランチを作成します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するファイルです。コードの提案を改善するために、リポジトリのコーディング標準を明記しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールがありません。これが、生成されたヘルパーにドキュメントコメントがなかった理由です。
3. 既存の標準の直後に、ファイルヘッダーと TSDoc のドキュメントコメントを追加する次の Markdown 行を追加します。

   ```markdown
   - エクスポートされるすべての関数に、目的、パラメーター、戻り値を説明する TSDoc コメントを付けます。
   - import 文やコードより前に、ファイルの目的を説明するコメントブロックを追加します。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルはリポジトリレベル (`.github/copilot-instructions.md`) に作成して全体に適用することも、特定の言語、ファイル形式、タスク向けの `*.instructions.md` ファイルとして作成することもできます。今回追加したドキュメントコメントのルールのようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## 命令の変更をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチにある命令ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、`main` からブランチが作成されます。cloud agent が新しい命令を使うには、変更を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを開き、マージします。次の演習で Issue を割り当てると、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` にコミットします。ブランチを使う手順は、実際のプロジェクトでの作業方法に近づけるために用意しています。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。このハーネスの後半で cloud agent が作成するプルリクエストをレビューするときに、この標準が適用されていることを確認できます。

次は、最初の Issue を [Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
