---
title: "レッスン 4 - カスタム インストラクションで Copilot を導く"
description: "リポジトリのインストラクションを確認し、ドキュメントの標準を追加してフィルター処理のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使ううえで、コンテキストは重要です。特定の方法でタスクを実行する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[インストラクション ファイル][instruction-files]では、希望するコードの*内容*だけでなく、その*構成方法*も説明できます。フィルター処理を実装したので、Copilot が使用したインストラクションを確認し、ドキュメントの標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリのインストラクションとパスに限定したインストラクションが、どのようにエージェントに適用されるかを確認します。
- コーディング標準が守られるよう、インストラクション ファイルを更新します。
- インストラクション ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、他の優れた開発チームと同じように、開発手法に関するガイドラインと要件があります。具体的には次のとおりです。

- コメントではコードを繰り返すのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。該当する場合は、注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントでは `Props` コントラクトを説明し、関連コードが変更されたときにコメントも最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

インストラクション ファイルを使い、これらの慣行に沿ってタスクを実行するための情報を Copilot に提供します。

## インストラクション ファイル

カスタム インストラクションを使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させることができます。これは、より適切な提案やコード スニペットを得るための強力な方法です。好みのコーディング規約、ライブラリ、コメントの種類などを指定できます。リポジトリ全体に適用するインストラクションも、特定のファイル種別やタスクに限定するインストラクションも作成できます。

インストラクション ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに関する**すべて**のリクエストで Copilot に送信される単一のインストラクション ファイルです。多くのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに関するガイドラインを提供するファイルです。

> [!NOTE]
> 他のインストラクション形式とそのサポート状況は、環境によって異なります。特定の形式を前提にする前に、[カスタム インストラクションのサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム インストラクション ファイルを確認する

最初の手掛かりとして、スターター プロジェクトにはインストラクション ファイルが含まれています。変更を加える前に、既存のファイルを確認してその影響を把握しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. ファイルを確認し、プロジェクトの概要とコーディング ガイダンスに目を通します。このインストラクションは、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどのインストラクションがあります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、インストラクションの適用対象を決める glob を定義しています。
6. `.github/instructions/drizzle.instructions.md` を開き、他のインストラクション ファイルや既存のプロジェクト ファイルへのリンクを確認します。大きなインストラクションを小さく再利用可能なファイルに分割し、参考にする例を Copilot に示すことができます。

## チームのガイダンスに合わせてインストラクション ファイルを更新する

既存のファイルはよい出発点ですが、まだ足りない点があります。中心となる `copilot-instructions.md` を編集し、新しく生成される TypeScript に TSDoc コメントを追加するようにします。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリのインストラクションを読み込みます。更新したインストラクションを保存したら、フィルター処理の会話を終了して再開します。これにより、機能のコンテキストを失わずに新しいガイダンスを適用できます。

1. フィルター処理の会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター処理の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新たに生成された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI がインストラクション ファイルからコンテキストを得る方法を確認し、機能に新しい標準を適用しました。具体的には、次の操作を行いました。

- リポジトリとパスに限定したインストラクションがエージェントに適用される方法を確認しました。
- コーディング標準に従うようインストラクション ファイルを更新しました。
- インストラクション ファイルがコードに与える影響を確認しました。

次は、再利用可能な品質チェックの[スキルをカスタマイズして実行][next-lesson]し、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム インストラクションを追加する][instruction-files]
- [カスタム インストラクションのサポート][custom-instructions-support]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — インストラクション ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
