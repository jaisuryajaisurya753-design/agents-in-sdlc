---
title: "演習 1 - カスタム インストラクション (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に背景情報を理解させたい場合は、そのコンテキストを利用できるようにします。[インストラクション ファイル][instruction-files]はそのガイダンスを提供し、Copilot が作業の*内容*だけでなく、*方法*も理解できるようにします。

この演習では、次の操作を行います。

- リポジトリのカスタム インストラクションとパスに限定したインストラクションを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI の環境とは異なり、この演習ではプロンプトの*変更前と変更後*を比較しません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムで並べて効果を示すのが困難です。後の演習でクラウド エージェントが作成したプル リクエストをレビューするときに、インストラクション ファイルの影響を確認します。

## インストラクション ファイル

### シナリオ

Tailspin Toys には、他の優れた開発チームと同じように、開発手法に関するガイドラインと要件があります。具体的には次のとおりです。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な印象にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの内容を説明するコメント ブロックを追加します。

インストラクション ファイルを使い、これらの慣行に沿ってタスクを実行するための情報を Copilot に提供します。

### カスタム インストラクション

カスタム インストラクションを使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させることができます。より適切な提案やコード スニペットを得るための強力な方法です。好みのコーディング規約、ライブラリ、コメントの種類などを指定できます。リポジトリ全体に適用するインストラクションも、特定のファイル種別やタスクに限定するインストラクションも作成できます。

インストラクション ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに関する**すべて**のリクエストで Copilot に送信される単一のファイルです。技術スタック、開発内容の概要、ベスト プラクティスなど、多くのチャットや CLI のリクエストに関係するプロジェクト情報を記載します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別に作成できるファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成やユニット テストの追加などのタスク向けにガイドラインを提供できます。

> [!NOTE]
> IDE では、インストラクション ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コードを生成するときにリポジトリ レベルのインストラクションと、`applyTo` フロントマターを持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[他の標準のインストラクション ファイルもサポートしています][custom-instructions-support]。

### インストラクション ファイルを管理するためのベスト プラクティス

インストラクション ファイルの作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトの例から代表的な方法を確認できます。概要は次のとおりです。

- `copilot-instructions.md` は、開発内容の説明、プロジェクト構造、グローバルなコーディング標準などのプロジェクト レベルのガイダンスに集中させます。
- `*.instructions.md` は、ファイル種別（ユニット テスト、Astro コンポーネント、データ レイヤー）や特定のタスク向けの指示に使います。
- 自然な言葉を使い、ガイダンスを明確にします。コードのよい例と避けるべき例も示します。

インストラクション ファイルの作成にも AI の利用にも、唯一の方法はありません。プロジェクトに合った方法を見つけるには、試しながら調整してください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実したインストラクション ファイルが必要です。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot にインストラクション ファイルを生成してもらうこともできます。各環境で方法は異なります。たとえば、VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` があります。使用中の環境に関連する場合は、そのレッスンで説明します。
>
> テンプレートや出発点を探している場合は、インストラクション ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] リポジトリを確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム インストラクション ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルが用意されています。エディターまたは GitHub Web UI で開いて確認しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** では、入れ子になった **GitHub Actions Workflows** のガイダンスも確認してください。これらは Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データ レイヤー、テストなどのインストラクションがあります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリのルートを基準とする glob を設定します。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成するためのインストラクションを確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの別のインストラクション ファイルや既存のプロジェクト ファイルへのリンクを確認します。これにより、大きなインストラクションを小さく再利用可能なファイルに分割し、コード生成の参考となる例を Copilot に示せます。（パスはリポジトリのルートではなく、インストラクション ファイルを基準とします）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメント作成はまだ必須ではありません。次の手順で TSDoc とファイル コメント ヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

ここで行う編集は 1 つだけです。ドキュメントを TSDoc コメントとファイル レベルのコメント ヘッダーとしてコードに含める、プロジェクト全体のルールを追加します。後の演習で課題を割り当てると、クラウド エージェントがこのルールを適用します。

編集の前に作業用のブランチを作成します（クラウド エージェントは Issue の対象ブランチからインストラクションを読み込みますが、変更を整理してコミットできます）。

1. Codespace のターミナルから、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コードの提案を改善するために、リポジトリのコーディング標準を明記しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトの標準は記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにはドキュメント コメントがありませんでした。
3. 既存の標準の直後に次の Markdown を追加し、ファイル コメント ヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、グローバルなガイダンスはリポジトリ レベルの `.github/copilot-instructions.md` に、言語やファイル種別、タスク固有の指示は `*.instructions.md` に追加できます。今回追加したドキュメント コメントのルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## インストラクションの変更をコミット、プッシュ、マージする

クラウド エージェントは、Issue の対象ブランチにあるインストラクション ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、エージェントは `main` からブランチを作成します。そのため、エージェントがインストラクションを利用できるよう、変更を `main` に反映します。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。次の演習で割り当てる Issue に取り組むとき、クラウド エージェントはこれらのインストラクションを読み込みます。

> [!TIP]
> このワークショップで `main` を直接使う場合は、ブランチ作成を省略して `main` に直接コミットできます。ここでは実際のプロジェクトと同じ流れにするため、ブランチを作成しています。

## まとめと次のステップ

Copilot がこのプロジェクトのインストラクション ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。残りの演習でクラウド エージェントが作成するプル リクエストに、この標準が反映されます。

次は、[Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot をカスタマイズするためのインストラクション ファイル][instruction-files]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム インストラクションを改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — インストラクション ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
