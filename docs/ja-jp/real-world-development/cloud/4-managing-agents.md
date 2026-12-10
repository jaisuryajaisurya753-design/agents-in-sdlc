---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー エクスペリエンスの向上と機能の追加を目的に、Copilot cloud agent に 3 つのタスクを依頼しました。クラウド エージェントは非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。その 1 つが GitHub.com の[エージェント ページ][agents-page]です。このミッション コントロールでは、オープンなプル リクエスト (PR) があるエージェント タスクをすべて確認できます。実行された操作を確認したり、進行中のセッションに追加のガイダンスを与えたりすることもできます。

このレッスンでは、次の操作を行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションを調整し、機能の追加を依頼します。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加するよい機会だと気付きました。サイトのスタイル更新と切り替え機能の追加を進めているため、ライト モードも含めるのが自然です。エージェントの作業を調整し、ハイ コントラスト モードに加えてライト モードも追加されるようにします。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。Copilot に割り当てた次のタスクが表示されます。
    - コードのドキュメントを更新する。
    - ゲーム変更用の API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択します。Copilot が実行した次のような操作を確認します。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーを構成する。
    - 割り当てられたタスクを完了するためにさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や選択したアプローチによって異なります。

4. 右側に表示されるプル リクエスト ペインも確認します。ここでは、PR と変更されたファイルを確認して、作業をさらに監視できます。

## cloud agent を調整する

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼しましょう。

1. ハイ コントラスト モードを追加するセッションを選択します。正確なタイトルは Copilot が使用した名前や作業状態によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セッションがセットアップを完了して作業を開始したことが表示されるまで、数分間確認します。次のようなメッセージが表示されたら作業開始の合図です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェント ページのクラウド エージェント タスクと、アクティブ セッションの調整ダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業の流れに追加したことを確認します。

## Copilot の作業を待つ

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中だった手順を終えると、新しい要望を作業の流れに取り込みます。

完了までには数分かかります。その間に休憩して、ここまでに学んだことや確認したことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視してガイドするための中心的な場所である、Copilot エージェント ページを確認しました。このミッション コントロールを使うと、進行中や完了済みのタスクを追跡し、作業内容を確認し、範囲の調整や追加のガイダンスの提供を目的に進行中のタスクを変更できます。

次の概念を確認しました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視する方法。
- 進行中のセッションに追加機能を依頼する方法。

Copilot がアクセシビリティ機能の作業を終える間に、[Copilot が作成したプル リクエストを反復して改善][next-lesson]できます。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
