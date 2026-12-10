---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、品質チェック スキル、Playwright MCP を組み合わせた QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザーからフィルター機能を確認しました。ここでは、これらの機能を明確な QA プロセスを持つカスタム エージェントにまとめます。

このレッスンでは、次の操作を行います。

- カスタム エージェントがインストラクション、スキル、MCP ツールと連携する方法を確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター処理の Issue に対する調査結果を確認します。

## シナリオ

Tailspin Toys は、プル リクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認したいと考えています。カスタム エージェントを使うと、QA プロセスを調整し、再利用可能なレポートを作成できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義する Copilot の専門的なバージョンです。プロファイルでは、エージェントの目的、インストラクション、利用可能なツールを説明します。このワークショップでは、`.github/agents/qa.agent.md` で QA の役割を定義し、Copilot CLI で選択します。

これまでに使用したカスタマイズには、それぞれ異なる役割があります。リポジトリのインストラクションはチームの標準を説明します。`quality-checks` スキルは繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、それらの機能を使って要件を評価し、結果を報告する方法を Copilot に伝えます。他のカスタマイズを置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を作成する前に、Copilot に再利用可能な QA プロファイルを作成してもらいます。プロファイルでは、QA が実施するチェックと、エージェントが守る制約の両方を定義します。

1. Codespace に戻り、フィルター処理の会話が Interactive モードであることを確認します。
2. 既定のエージェントに、新しいカスタム エージェントを作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使う前に、プロファイルを確認し、Copilot が意図した QA のワークフローと制約を理解していることを確認します。そうすれば、確認だけを依頼したのに不完全または範囲の広すぎるプロファイルが機能を変更する事態を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターを確認します。`description` は必須です。`name` は省略可能ですが、設定するとエージェントの表示名が明確になります。
3. プロファイルのインストラクションを読み、QA が要件を起点とし、リポジトリのインストラクションに従い、`quality-checks` スキルを実行して Playwright MCP を使用することを確認します。
4. QA が根拠を示して報告し、実装コードを変更する前に確認を求め、変更をコミットしたりプル リクエストを開いたりしないことを確認します。
5. これらの責任や制約が不足している場合は、続行する前に既定のエージェントへプロファイルの修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話の開始時にプロジェクトのエージェントを読み込みます。プロファイルを作成したら同じフィルター処理の会話を再開し、QA を選択します。そうすることで、会話に含まれる Issue と計画上の決定を利用できます。

1. 次のコマンドでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成した直後は、利用可能なエージェントの一覧に表示されないことがあります。その場合も、上記のコマンドで有効化できます。

2. 次のプロンプトを使い、QA エージェントに機能を確認してもらいます。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了したら、レポートを読みます。

## まとめと次のステップ

ワークフローに再利用可能な専門的役割を追加し、その作業を確認しました。このレッスンでは、次の操作を行いました。

- カスタム エージェントがインストラクション、スキル、MCP ツールと連携する方法を確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルター処理の Issue に対する調査結果を確認しました。

実装、スキルの更新、QA プロファイル、テスト、検証レポートがそろい、レビューできる状態になりました。次は、これらを機能 PR にまとめ、Agent Merge を使用します。詳しくは[次のレッスン][next-lesson]に進んでください。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
