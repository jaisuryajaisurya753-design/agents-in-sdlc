---
title: "演習 2 - Copilot エージェント モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリの簡単な更新でも、複数のファイルを変更し、テストを実行する必要があることがよくあります。開発者は通常、必要なファイルを探し、変更し、テストを実行し、デバッグし、更新し忘れたファイルを見つけて、さらに修正するという作業を繰り返します。

このような場面で Copilot のエージェント モードが役立ちます。

Copilot のエージェント モードは IDE でより自律的に作業できるように設計されています。開発者と同様に、プロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。エージェント モードを使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なるエクスペリエンスです。エージェント モードは IDE 内で動作し、すばやいフィードバックや対話が可能です。cloud agent はチーム メンバーのように非同期で作業し、Issue やプル リクエストを通じてやりとりします。

この演習では、次の方法を学びます。

- Copilot エージェント モードでプロジェクトを調査し、関連ファイルを特定して変更を調整する。
- GitHub Copilot エージェント モードで UI とデータ レイヤーにまたがる機能を実装する。
- コードベースにマージする前に、Copilot エージェント モードが生成した変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリとパブリッシャーで絞り込めるようにします。前の演習でパブリッシャー ヘルパーを追加しました。今回は Copilot エージェント モードを使って、データ レイヤー、UI、テストの残りの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を行う前に、Tailspin Toys の Web サイトを確認して、現在の機能を把握しましょう。

この Web サイトは、開発者向けテーマのボード ゲーム クラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML ページを生成します。ページは frontmatter から Drizzle ORM を通じてローカル SQLite データベースを直接クエリします。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を行います。

1. Codespace に戻ります。前の演習の後、`main` に戻っているはずです。
2. Codespace で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルター作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を選択するとき、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押したままにして Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace でホストされている Web サーバーへのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、主な機能を確認します。

- **ホーム ページ**: タイトル、画像、説明とともにボード ゲームを一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加したいと考えています。まず、バックログを確認しましょう。テンプレートからプロジェクトを作成すると、Issue のバックログが自動的に作成されます。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンで **Agent** を選択します。エージェントは自律的に計画し、複数のファイルを変更し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント ピッカーのスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は特定のモデルを推奨しているわけではありません。ワークショップの作成には Claude Sonnet 4.5 を使用したため、手順に含めています。コードの提案が比較的一貫し、演習が円滑に進むことを期待しています。ただし LLM は確率的に動作するため、手順と異なる提案が出る場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、Issue 一覧を取得するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーに最も役立つと考える順に項目を優先付けしたことを確認します。

## インストラクション ファイルを確認する

エージェントにコードを生成させる前に、作業のコンテキストを Copilot に伝えるインストラクション ファイルを確認します。Web サイトに機能を追加する方法を説明する[ユーザー インターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを使用します。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全体的なガイダンスを確認します。内容は次のとおりです。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティに関する原則。
   - 次のようなファイル種別ごとのインストラクションへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> インストラクション ファイルから他のインストラクション ファイルやプロジェクト内のファイルを参照できます。パスはインストラクション ファイルの場所を基準とします。これにより、インストラクションを再利用し、複雑な内容を扱いやすい単位に分割して、例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の 3 つの個別の更新が必要です。

- データ レイヤー (`src/lib/`) の残りのフィルター ロジックを追加または改善する。
- フィルターの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

また、コードベースにマージする前にテストが実行され、成功する必要があります。Copilot エージェント モードにこれらの作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択してインストラクション ファイルを追加します。

   ![UI インストラクション ファイルを選択する例のスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント ピッカーのスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、データ レイヤーのヘルパー、UI、テストなどの関連ファイルを見つけます。その後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など、複数のタスクを実行します。タスクやコードベースの複雑さによって数分かかることがあります。作業中、エディターに **Keep** と **Undo** ボタンが表示される場合があります。作業が完了するとすべての変更に対して選択できるようになるため、進行中に操作する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテスト実行の確認を求めるダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はコード生成とテストを繰り返し、タスクを完了してエラーが見つからなくなるまで調整します。

   ![Copilot エージェント モードの完全な Chat セッションのスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードを確認し、問題がないか調べます。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを実行中のブラウザーに戻り、新しい機能を確認します。
11. すべてが動作し、コードのレビューも完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェント モードを使って Tailspin Toys に機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot エージェント モードで UI とデータ レイヤーにまたがる機能を実装する。
- Copilot でプロジェクトを調査し、関連ファイルを特定して変更を調整する。
- コードベースにマージする前に、エージェント モードが生成した変更とテストをレビューする。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを作成します。

### ボーナス演習: ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習で学んだ内容を使い、ページネーションを実装するよう Copilot に依頼します。次の点を検討してください。

- 既存のインストラクション ファイルを使うなど、ベスト プラクティスに従います。
- ページ サイズをユーザーが選べるようにするか、固定にするかなど、ページネーションの方法を決めます。
- 希望する実装に必要なガイダンスを Copilot に提供します。
- Copilot に変更を依頼し、コンテキストを追加しながら反復する必要がある場合があります。これは Copilot を使う通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
