---
title: "演習 1 - カスタムインストラクション (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を利用する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストを参照できるようにします。Copilot にコンテキストを共有する方法はいくつかあります。特に重要なのが、コード生成の指針を与える[インストラクション ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム インストラクションとパスごとのインストラクション ファイルを使い、プロジェクトのコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- 現在のインストラクションを使って、フィルター機能の最初のデータ部分 (出版社ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。
- 同じプロンプトを再実行し、生成コードに新しい標準が反映されることを確認します。
- インストラクションの変更とフィルター機能の基盤を `main` にコミットし、次の演習で Copilot が更新されたガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準に従わない場合もあります。Copilot は非決定的です。この演習では、インストラクション更新後の動作の*傾向*を確認します。文字単位で同じ出力を得ることが目的ではありません。

## インストラクション ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードにし、モダンな見た目にします。
- コードには TSDoc コメントでドキュメントを追加します。
- 各ファイルの先頭に、ファイルの内容を説明するコメント ブロックを追加します。

インストラクション ファイルを使って、これらの開発手法に沿ってタスクを実行できるよう、Copilot に適切な情報を提供します。

### カスタム インストラクション

カスタム インストラクションを使うと、コンテキストや設定を Copilot に提供し、コーディング スタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、コードに含めたいコメントの種類も指定できます。リポジトリ全体、または特定のファイル形式やタスクに対するインストラクションを作成できます。

インストラクション ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストで Copilot に送信される単一のファイルです。使用する技術スタック、プロジェクトの概要、ベスト プラクティスなど、多くのリクエストに関連するプロジェクト情報を記載します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式に適用するファイルです。TypeScript や Astro などの言語、UI コンポーネントやユニット テストの作成などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、インストラクション ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルのインストラクションと、`applyTo` フロントマターを持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[他の標準形式のインストラクション ファイル][custom-instructions-support]にも対応しています。

### インストラクション ファイルを管理するためのベスト プラクティス

インストラクション ファイルの作成について詳しく説明することは、このワークショップの範囲外です。サンプル プロジェクトの例は、一般的なアプローチを示しています。概要は次のとおりです。

- `copilot-instructions.md` には、作成するもの、プロジェクトの構造、全体に適用されるコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ファイル形式 (ユニット テスト、Astro コンポーネント、データ レイヤー) や特定のタスクに関するインストラクションを記載します。
- 自然な言葉で、明確なガイダンスと、適切なコード・不適切なコードの例を示します。

インストラクション ファイルの作成方法も AI の使い方と同様に一つではありません。実際に試しながら、プロジェクトに最適な方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実したインストラクション ファイルのセットを用意しましょう。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot にインストラクション ファイルを生成してもらうこともできます。各画面で方法は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要に応じて、利用中の画面向けレッスンで説明します。
>
> テンプレートや出発点を探す場合は、インストラクション ファイル、カスタム エージェントなどを集めたリポジトリ [awesome-copilot][awesome-copilot] をご覧ください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム インストラクション ファイルを確認する

このリポジトリに含まれるインストラクション ファイルを確認します。基本となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内にある **GitHub Actions Workflows** の入れ子のガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データ レイヤー、テストなどのインストラクションがあります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドは、インストラクションが適用されるファイルを指定する、リポジトリ ルートからの glob パターンです。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成するための固有のインストラクションを確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの他のインストラクション ファイルや、既存のプロジェクト ファイルへのリンクがあります。大きなインストラクションを小さく再利用可能なファイルに分割したり、生成時に Copilot が参考にする例を示したりできます。パスはリポジトリ ルートではなく、インストラクション ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc コメントとファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従って、変更用のブランチを作成しましょう。

1. 前の演習で使用した Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## インストラクションを更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム インストラクションの効果を見るため、まず現在のインストラクション ファイルを使ってプロンプトを送信します。その後ファイルを更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot に必要なコンテキストだけを渡します。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント ピッカーのスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認してコードを更新します。多くの場合、ヘルパー ファイルとそのテストが変更されます。
6. 提案されたヘルパーは、最初の引数に `db` クライアントを受け取り、型付きの出版社配列を返す関数です。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードには TSDoc コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもコメントを追加する可能性があります。その場合も問題ありません。インストラクション更新後の*一貫性*の向上がポイントです。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コードの提案を改善するため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにはコメントがありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` には全体向けのガイダンスを、`*.instructions.md` ファイルには特定の言語、ファイル形式、タスク向けのインストラクションを記載できます。今回追加したコメントのルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して前のコンテキストをクリアします。
2. `src/lib/publishers.ts` を選択し、Copilot の対象を適切なファイルにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されたことを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォームの出版社データ アクセス ヘルパー。
    * データベースから出版社情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されたことを確認します。

   ```typescript
   /**
    * ID と名前を含むすべての出版社の一覧を返します。
    *
    * @param db - Drizzle データベース クライアント。
    * @returns 出版社オブジェクトの配列に解決される Promise。
    */
   ```

新しいプロジェクト標準に従うよう Copilot を誘導し、次の演習で利用する実際のコードに適用できました。

## インストラクションをコミットしてブランチをプッシュする

インストラクション ファイルもリポジトリ内のほかの資産と同様に、バージョン管理で管理します。変更をコミットしてブランチをプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで、インストラクションとヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. インストラクションの更新と、ヘルパーの基盤作成で Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示されている場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue に関連付けてプルリクエストを作成します。GitHub ツールはすでにプロジェクトに接続されているため、Copilot に issue の検索、issue をクローズする PR の作成、マージを依頼できます。

> [!NOTE]
> Copilot が GitHub 上で操作するのはこの演習が初めてです。プロジェクト テンプレートによって GitHub ツールがワークスペースに接続されているため、設定は不要です。Copilot がツールを初めて使う際、VS Code で GitHub へのサインインを求められることがあります。画面の指示に従って許可してください。この接続 (Model Context Protocol) については、後の演習で説明します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント ピッカーで **Agent** が選択されていることを確認します。
3. インストラクション ファイルの更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。インストラクションの変更と、今後のフィルター機能に向けた出版社ヘルパーの基盤の両方を説明に含めます。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探し、PR の作成を開始します。
5. Copilot に GitHub 操作を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ローカル ブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作とシェル コマンドを許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトのインストラクション ファイルから Copilot がコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存のインストラクションを使ってコード生成プロンプトを送り、結果を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードに新しい標準が反映されることを確認しました。
- インストラクションの更新とヘルパーの基盤を `main` にコミットし、次の演習で利用できるようにしました。

次は[エージェント モード][next-lesson]でインストラクションを活用し、Copilot にコードベース全体へ新機能を追加してもらいます。

## リソース

- [GitHub Copilot をカスタマイズするインストラクション ファイル][instruction-files]
- [カスタム インストラクションを作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム インストラクションを書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム インストラクション][personal-instructions]
- [Awesome Copilot — インストラクション ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
