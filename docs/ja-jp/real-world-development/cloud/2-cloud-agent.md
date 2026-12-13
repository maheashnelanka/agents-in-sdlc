---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行します。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せて開発を加速し、開発者はより大局的な課題に集中できます。

Copilot cloud agent を使って、次の内容を確認します。

- コード生成に使う環境のカスタマイズ。
- 操作を安全に行う方法。
- Issue の範囲を明確に定めることの重要性。
- Copilot への Issue の割り当て。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを開発した委託先がドキュメントを十分に作成しておらず、実際にはほとんど存在しません。まず、アプリケーション内のエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのタイトルを「関連ゲーム」として表示し、利用者が閲覧を続けられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使える状態にしたいと考えています。これは現在の阻害要因ですが、ほかに優先度の高い Issue もあります。

どちらも、優先順位が下がりやすいタスクの例です。Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent は非同期に作業するので、開発者はほかのタスクに集中し、後から Copilot の作業をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。人間の開発者に仕事を依頼するときと同じように、[GitHub Issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てると、Copilot は進捗を記録するドラフト pull request を作成し、環境を準備してタスクに取り組み始めます。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 範囲を適切に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業でも、詳しく調べると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階を踏んで学び、試し、適宜調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot の作業を導く方法を紹介しました。カスタム指示の演習をすでに行った場合は、`.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、この機会に簡単に確認しましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに用意された指示ファイルを読み取り専用で確認すると、後で指示の影響を見つけやすくなります。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションを確認します。特に、TypeScript の規約と TSDoc のドキュメントコメントに関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` の frontmatter を確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てるとき、作成された pull request に TSDoc のドキュメントコメント、TypeScript の規約、コメントヘッダーが含まれているか確認してください。これらの内容は上記の指示ファイルから読み込まれます。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を準備する

誰がコードを書く場合でも、通常は適切な環境と、状態を整えるセットアップスクリプトが必要です。ソフトウェアエンジニアのように作業を進める Copilot にタスクを割り当てる場合も同じです。

cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係をインストールできます。演習の進行を簡単にし、この機能を学べるよう、ラボではすでに構成されています。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザー、単一の Astro アプリ用にマイグレーションとシードを適用した SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は自身の操作用トークンを受け取ります。
    permissions:
      # たとえば依存関係のインストールでセットアップ手順内にリポジトリをクローンする場合は、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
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

      # ビルドとテスト用に、ローカル SQLite データベースをマイグレーションしてシードします
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブが含まれています。このジョブは、Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。これを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するのを待たずに、正常に動くかテストできます。

## ドキュメントを追加する

誰もがドキュメントの重要性を理解していますが、情報が古いままのプロジェクトや、ドキュメントが不足しているプロジェクトは少なくありません。このような技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメント作成が得意なので、この Issue を Copilot cloud agent に割り当てるのに適しています。バックグラウンドで必要なドキュメントを作成し、後の演習で結果をレビューします。

1. 新しいブラウザータブで、github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **新しい Issue** を選択して、Issue の作成画面を開きます。
4. **空白の Issue** を選択します。
5. **タイトル**に `Code lacks documentation` と入力します。
6. **説明**に次のテキストを入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **作成**を選択して Issue を作成します。
8. 右側で **Copilot に割り当て**を選択し、割り当て画面を開きます。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **割り当て**を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは **[WIP]: Code lacks documentation** のようになります。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成したことを確認できます。

> [!NOTE]
> Copilot の TODO リストが PR に表示されるまで数分かかることがあります。Copilot は以前に説明したワークフローを実行して環境を作り、プロジェクトを分析し、問題への最適な取り組み方を検討しています。

13. TODO リストと、実行予定のタスクを確認します。
14. pull request のタイムラインを下へスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **セッションを表示**ボタンを選択します。

   ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ブラウザーを更新する必要がある場合があります。

16. ライブセッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えて決定し、コードを作成する手順を確認できます。

これには数分かかることがあります。Copilot cloud agent の主な目的の 1 つは、タスクを非同期で実行し、私たちがほかの作業に集中できるようにすることです。この機能を活用し、もう 1 つのタスクを Copilot cloud agent に割り当ててから、アプリケーションへの機能追加に取り組みましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点は作業を分担できることです。デザインチーム向けに関連ゲームを追加する作業自体はそれほど時間がかからないかもしれませんが、その時間をほかのタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **新しい Issue** を選択して、Issue の作成画面を開きます。
4. 空白のテンプレートを使うため、**空白の Issue** を選択します。
5. **タイトル**に `Show related games on the game details page` と入力します。
6. **説明**に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **作成**を選択して Issue を作成します。
8. 右側で **Copilot に割り当て**を選択し、割り当て画面を開きます。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **割り当て**を選択します。

まもなく、Copilot が作業を始めたことを示す目の絵文字 👀 が Issue の最初のコメントに表示されます。

![Copilot が目の絵文字で Issue の作業中であることを示している](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューします。次は、カスタムエージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に Issue を割り当てると、非同期に作業を実行できます。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などを Copilot に任せられます。

このレッスンでは、次の概念を確認しました。

- コード生成に使う環境のカスタマイズ。
- 操作を安全に行う方法。
- Issue の範囲を明確に定めることの重要性。
- Copilot への Issue の割り当て。

Copilot がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示も読み込みます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
