---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー体験の改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業するよう設計されていますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]など、さまざまなツールで管理できます。この mission control では、pull request (PR) が開かれているすべてのエージェントタスクを確認できます。実行された操作を調べたり、進行中のセッションに方向を示したりすることもできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加の機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに割り当てた後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業を進めているため、ライトモードも含めるのが自然です。エージェントに作業の方向を示し、ハイコントラストモードに加えてライトモードも追加するよう依頼します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインパネルと左側のパネルにあるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを 1 つ選び、Copilot が実行した作業を確認します。次のような操作が含まれることがあります。
   - リポジトリからコードをチェックアウトする。
   - Copilot 用の環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するため、さまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される pull request (PR) パネルも確認します。ここから、監視対象の PR と変更されたファイルを確認できます。

## cloud agent の作業に方向を示す

実行中のタスクを確認したので、ハイコントラストモードに取り組んでいる Copilot に、ライトモードの切り替えも追加するよう依頼します。

1. ハイコントラストモードを追加しているセッションを選択します。Copilot が付けた名前や作業状況によって、タイトルは異なります。

   ![mission control に表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで、数分間セッションを確認します。以下のようなメッセージが表示されたら作業開始の目安です。
3. **Copilot の作業中にアクティブなセッションを調整する**ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot のタスクが表示されたエージェント ページで、作業中のセッションを調整するダイアログが強調表示されている](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot に作業を任せる

前と同じように、Copilot は更新されたタスクに取り組みます。プロンプトを送った時点で実行中の手順を終えると、新しい依頼を作業の流れに取り込みます。

今回も数分かかります。その間に、これまでに学んだことを振り返ってみましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して方向を示す中心的な場所である Copilot agents ページを確認しました。この mission control では、実行中および完了したすべてのタスクを追跡し、実行中の作業をレビューし、進行中のタスクの範囲を変更したり追加のガイダンスを与えたりできます。

このレッスンでは、次の概念を確認しました。

- mission control とエージェント ページで cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成した pull request を[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
