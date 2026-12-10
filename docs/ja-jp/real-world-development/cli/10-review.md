---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、その他のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローを進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、フィルター処理の Issue を見つけました。
- 星評価を追加し、ポート フォワーディングしたブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- フィルター処理の Issue から始め、Plan モードでアプローチを定義し、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム インストラクションでエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの確認結果を評価しました。
- フィルター機能の変更全体を確認し、その PR で Agent Merge を承認しました。
- コンテキスト、モデル、共有、任意のクラウドへの委任に使うスラッシュ コマンドを確認しました。

## 提出した内容

このワークショップには 2 つの PR の節目があり、それぞれ更新済みの `main` から作成した別のブランチにあります。

1. **星評価:** 既存の `starRating` と、評価がない場合の明示的な状態をゲーム カードに表示します。
2. **フィルター処理と品質ワークフロー:** フィルター機能を実装し、インストラクションを更新して機能に適用します。`quality-checks` レポートをカスタマイズし、QA プロファイルを作成して関連するテストを含めます。

フィルター処理の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を通じた Copilot のブラウザー操作など、いくつかの方法でコードを確認しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式で報告しました。QA はこれらの結果と要件およびテスト カバレッジのレビューをまとめ、PR の前に確認しました。

追加するテストは実際の不足を補うものである必要があります。QA の実行で新しいテストが不要と判断されることもあります。マージを承認する前にコードと証拠を確認し、変更後は影響を受ける証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の内容を左右します。このワークショップでは、インストラクションを更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを別の会話でも再利用し、チームのニーズに合わせて調整してください。インストラクションは標準を設定し、スキルは繰り返し実行できるタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。実装前にアプローチを検討するには **Plan**、範囲の明確な変更に関わり続けるには **Interactive**、範囲の定まったタスクには **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

コンテキストは、インフラストラクチャと同じくらい重要です。何を作りたいか、なぜ作りたいか、どのように作りたいかを明確に伝えると、出力は大きく変わります。

## さらに確認する

主要なワークフローは完了しました。その他にも確認する価値のある CLI 機能があります。

- `/review` でコード レビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を説明し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールでも、上達する最善の方法は使い続けることです。実際のコード、個人のプロジェクト、何年も作りたいと思っていた小さなアプリなどに活用しましょう。学んだことをチームと共有し、チームからも学んでください。そして、ドキュメントも確認しましょう。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
