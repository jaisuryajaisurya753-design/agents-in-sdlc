---
title: "演習 5 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業内容を確認する

このラボでは、ユーザー エクスペリエンスの向上と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードへのドキュメント追加、デザイン チームが反復できる関連ゲーム機能の作成、ハイ コントラストとライト モードを含むアクセシビリティ機能の実装を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックを送って作業を改善しましょう。

### シナリオ

これまでに何度も説明したように、生成 AI が加わってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードは必ず確認し、通常の DevOps プロセスに従います。チーム全体のレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を確保する制約が設けられています。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、書き込みアクセスはコードに使用するブランチ**だけ**に限定されます。
- cloud agent は GitHub Actions 内で実行され、作業用の独立した一時環境を作成します。
- GitHub Actions のワークフローは、人が承認するまで実行できません。
- MCP サーバーを含め、[外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントを確認する

まず、Copilot cloud agent が作成した最初のプル リクエスト (PR)、つまりコードにドキュメントを追加した変更を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールでブロックされているという警告が表示されることがあります。Copilot は既定で外部リソースへのアクセスが制限されており、外部 MCP サーバーへの呼び出しも対象になるため、これは**想定どおり**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com でリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルのプル リクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が表示されます。作業が完了するまで待ちます。数分かかることがあります。

4. PR の準備ができたら **Files changed** タブを選択し、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc コメントやその他のドキュメントを含む、更新されたコードを確認します。変更内容は状況によって異なります。

    変更を確認する際は、TSDoc コメント、TypeScript の規約、コメント ヘッダーを探します。これらは演習 2 の最初に確認したカスタム インストラクション ファイルによるものです。

6. 更新内容を確認し、問題がなければ **Conversation** タブに戻って下にスクロールします。
7. 承認待ちのワークフローがあることを示すインジケーターを確認します。
8. ワークフローが待機中の場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションにワークフローがキューに登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了までに数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot と協力する方法は一方通行ではありません。チーム メンバーに依頼するように、PR やコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応する新しいセッションを開始します。結果は決定論的ではないため、必ず使うべきプロンプトはありません。次のような変更を依頼できます。

- 各コード ファイルの先頭に、内容を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上のアイデアなどを使い、生成されたドキュメントへの変更を依頼するコメントを追加します。通常のユーザーと同じように **@copilot** をメンションします。
2. **View Session** を選択し、Copilot が作業する様子を確認します。更新用の新しいセッションが始まります。
3. **Back to pull request** を選択すると PR に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

納得できるまで反復できます。問題がなければ、ドラフト PR をレビュー可能な状態にしてメイン ブランチにマージします。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能を確認する

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 更新内容を確認し、問題がなければ **Conversation** タブに戻って下にスクロールします。
6. 承認待ちのワークフローがあることを示すインジケーターを確認します。
7. ワークフローが待機中の場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェック セクションにワークフローがキューに登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了までに数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。ターミナルを開き、次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名、たとえば **copilot/fix-8** に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように cloud agent に更新を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc コメントを追加したりできます（この Issue はカスタム インストラクションを更新する**前**に割り当てたことを思い出してください）。**Conversation** タブに新しいコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能を確認する

最後に、アクセシビリティ カスタム エージェントで実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 のミッション コントロールで追加依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が表示されます。完了するまで待ちます。数分かかることがあります。

4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 実装をレビューし、特に次の点を確認します。
   - モード切り替え用の UI コンポーネント。
   - ユーザー設定を保存するためのローカル ストレージの使用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイルの変更。
   - アクセシビリティ属性（ARIA ラベル、キーボード ナビゲーションなど）。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容を確認し、問題がなければ **Conversation** タブに戻って下にスクロールします。
7. 承認待ちのワークフローがあることを示すインジケーターを確認します。
8. ワークフローが待機中の場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションにワークフローがキューに登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了までに数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリを起動し、ブラウザーでハイ コントラスト モードとライト モードをテストします。ページを再読み込みしても設定が保存されることを確認します。

アクセシビリティ カスタム エージェントが、ベスト プラクティスに従って機能を実装するよう Copilot を導いたことを確認します。アクセシビリティ上の問題や改善点があれば、これまでと同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — さらに委任する

cloud agent を使うと、バックログの実際の項目を任せて別の作業に取り組めます。この習慣を身につけるために、リポジトリにいくつか Issue を追加して Copilot に割り当ててみましょう。次のようなアイデアがあります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

cloud agent のハーネスを完了しました。これらのレッスンでは、次のことを行いました。

- **このリポジトリに含まれるカスタム インストラクション ファイルを確認**し、cloud agent の出力への影響を確認しました。
- **Issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **アクセシビリティ用のカスタム エージェントを作成して使用**し、ハイ コントラストとライト モードを追加しました。
- **Copilot エージェント ページをミッション コントロールとして使用**し、アクセシビリティ セッションを監視して調整しました。
- **cloud agent のプル リクエストを確認して反復**し、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

cloud agent のハーネスを完了しました。続けて学習する場合は、他のハーネスで今回の内容をさらに実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)**: IDE から Copilot Chat のエージェント モードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)**: Plan と Autopilot モード、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、cloud agent に戻る任意の `/delegate` ブリッジを使い、ターミナルからレビュー済みの変更を 2 つ届けます。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てる。
- 別の分野のカスタム エージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
