---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム インストラクション][previous-lesson] |
|:--|

ほとんどの組織が技術的負債に悩まされていると言っても過言ではありません。未解決のセキュリティ問題、更新が必要なレガシー コード、時間がなくバックログに残されたままの機能リクエストなどがその例です。GitHub Copilot のクラウドエージェントは、コードの更新や機能の追加といったタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せて開発を加速し、開発者はより大局的な課題に集中できます。

このレッスンでは、Copilot クラウドエージェントを使って次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- 明確なスコープを設定した issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。サイトの初期バージョンを作成した委託業者はドキュメントを適切に残しませんでした。実際には、ドキュメントがほとんどありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc コメントを追加したいと考えています。

また、デザイン チームはゲームの発見しやすさを改善しようとしています。各ゲームの詳細ページに、同じカテゴリの別タイトルである関連ゲームを表示し、閲覧を続けられるようにしたいと考えています。完成度の高い実装はまだ必要なく、UX の受け入れテストに使えるものがあれば十分です。これは現在のブロッカーですが、より優先度の高い issue もあります。

どちらも後回しになりがちなタスクで、Copilot クラウドエージェントに適しています。エージェントが非同期で作業している間、開発者は別のタスクに取り組み、後から戻って作業内容を確認できます。

## GitHub Copilot クラウドエージェントの紹介

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。人間の開発者に仕事を依頼する場合と同様に、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法でタスクを依頼できます。割り当てると、Copilot は進捗を追跡するドラフト PR を作成し、環境を設定して作業を開始します。作業中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備が整うと、PR であなたにメンションします。

## スコープを明確にした指示の重要性

GitHub Copilot は魔法ではありません。考える作業を省略できるわけではありません。一見簡単な操作でも、掘り下げると複雑な場合があります。そのため、[Copilot クラウドエージェントへのタスクのスコープを慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整しましょう。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム インストラクション

これまでの演習では、カスタム インストラクションと Copilot への指針としての使い方を学びました。カスタム インストラクションの実習を終えていれば、`.github/copilot-instructions.md` の動作を確認したはずです。まだの場合は、ここで簡単に見てみましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれるインストラクション ファイルを読み取り専用で確認し、後でその効果を見分けられるようにします。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` フロントマターを確認します。このインストラクションは `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` issue をクラウドエージェントに割り当てる際、生成される PR に TSDoc コメント、TypeScript の規約、コメント ヘッダーが含まれているか確認してください。これらはインストラクション ファイルによるものです。後のレッスンで PR をレビューする際に、もう一度説明します。

## Copilot クラウドエージェントの開発環境を設定する

誰が作業する場合でも、コードを作成するには通常、特定の環境とセットアップ スクリプトが必要です。ソフトウェア エンジニアのように作業する Copilot にタスクを割り当てる場合も同じです。

クラウドエージェントは作業環境として [GitHub Actions][github-actions] を使用します。`.github/workflows/copilot-setup-steps.yml` に設定する[専用セットアップ ワークフロー][setup-workflow]を作成し、エージェントが作業を始める前に実行することで、必要な開発ツールと依存関係を用意できます。このラボの流れと学習機会を支援するため、あらかじめ設定済みです。Node.js、プロジェクトの依存関係、E2E テスト用の Playwright ブラウザー、および Astro アプリ用にマイグレーションとシードを適用した SQLite データベースを使用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限のアクセス許可を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリを複製するには `contents: read` のアクセス許可が必要です。セットアップ手順で複製しない場合は、手順の完了後に Copilot が自動的に複製します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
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

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフロー ファイルと似ていますが、重要な点がいくつかあります。

- `copilot-setup-steps` という単一のジョブが含まれます。Copilot が PR の作業を始める前に、GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot が実行するのを待たずに、正常に動くかテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、多くのプロジェクトでは情報が古かったり、そもそも存在しなかったりします。この種の技術的負債は放置されがちで、生産性を低下させ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成が得意なので、クラウドエージェントに割り当てるのに最適な issue です。バックグラウンドで必要なドキュメントを作成します。後の演習で作業内容を確認します。

1. ブラウザーの新しいタブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい issue のダイアログを開きます。
4. **Blank issue** を選択して issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく生成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が ToDo リストを作成します。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで、数分かかる場合があります。Copilot は環境を作成し (前述のワークフローを実行)、プロジェクトを分析して、問題への最適な対処方法を検討しています。

13. リストと実行予定のタスクを確認します。
14. PR のタイムラインを下にスクロールし、Copilot が issue の作業を開始したという更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウを更新する必要がある場合があります。

16. ライブ セッションをスクロールして Copilot の作業を確認します。コードを調査して状態を把握し、適切な計画を考えるために一時停止し、その後コードを作成する様子を確認できます。

この処理には数分かかることがあります。Copilot クラウドエージェントの主な目的の一つは、タスクを非同期で実行し、他の作業に集中できるようにすることです。この機能を活用し、もう一つタスクをエージェントに割り当てて、その間にアプリへ機能を追加するコードを書きます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot クラウドエージェントの大きな利点は、作業を分担できることです。あなたが一つのタスクに集中している間に、エージェントは別のタスクに取り組めます。デザイン チーム向けの関連ゲーム セクションの追加に時間がかからないとしても、その時間を別の作業に使えます。クラウドエージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示され、Copilot が作業中であることがわかります。

![Copilot は目の絵文字で issue の作業中であることを示す](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。クラウドエージェントはソフトウェア エンジニアのように作業するため、常時監視する必要はなく、完了後にレビューすれば十分です。ここからはカスタム エージェントの作成と使用に取り組みましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot クラウドエージェント][copilot-agents]を学びました。issue を Copilot に割り当て、非同期で作業させることができます。技術的負債への対処、新機能の作成、別のフレームワークへのコード移行などに活用できます。

次の概念を学びました。

- コード生成環境のカスタマイズ。
- 操作を安全に実行すること。
- issue のスコープを明確にすること。
- issue を Copilot に割り当てること。

クラウドエージェントがバックグラウンドで作業している間に、カスタム エージェントの作成と使用に取り組めます。[Copilot クラウドエージェントは MCP サーバーも使用でき][cloud-agent-mcp]、以前のモジュールで学んだカスタム インストラクションも利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
