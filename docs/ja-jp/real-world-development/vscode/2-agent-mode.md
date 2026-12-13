---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、複数のファイルを変更し、テストを実行するなど、さまざまな作業が必要になることがあります。開発者は必要なファイルを見つけ、変更を加え、テストを実行し、問題をデバッグし、変更し忘れたファイルを見つけ、さらに更新するという作業を繰り返します。作業は次々と増えていきます。

ここで役立つのが Copilot のエージェントモードです。

Copilot のエージェントモードは、IDE 内でより自律的に作業できるように設計されています。開発者と同様に、既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、問題が見つかった場合は自動的に修正します。エージェントモードを使って、サイトに新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる種類のエクスペリエンス向けに作られています。エージェントモードは IDE 内でタスクを実行し、素早くフィードバックを得ながら対話できるようにします。cloud agent はチームメンバーのように非同期で作業し、Issue や pull request を通じてやり取りすることを想定しています。

この演習では、次の方法を学びます。

- Copilot エージェントモードでプロジェクトを調査し、関連ファイルを特定して、複数のファイルにまたがる変更を行う。
- GitHub Copilot エージェントモードで UI とデータレイヤーにまたがる新機能を実装する。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと販売元で絞り込めるようにします。前の演習では販売元ヘルパーを追加しました。次は Copilot エージェントモードを使い、残りのデータレイヤー、UI、テストの作業を完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握しましょう。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示できます。Web サイトは単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカルの SQLite データベースを直接クエリします。別のバックエンド API やクライアントサイド UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に配置し、インタラクティブな動作には標準 DOM API を使う小さなスコープ付き Astro `<script>` を使います。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace では次の手順で実行できます。

1. Codespace に戻ります。前の演習の後なので、`main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行し、Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を含むバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くブラウザーウィンドウを尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して、Web サイトを開きます。

> [!NOTE]
> Codespace でローカルホストの URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace で Web サーバーをホストするためのプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明とともにボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、販売元、カテゴリなど、詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの最初の実装は動作しますが、新しい機能を追加して拡張します。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップすると、Issue のバックログが自動的に作成されています。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** は、ファイルにまたがる変更を自律的に計画・実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの作成に Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案されるコードにある程度の一貫性を持たせ、よい体験を提供することが目的です。ただし、LLM の動作は確率的なので、ワークショップの記載と異なる提案が出ることがあります。これは正常な想定どおりの動作です。

> [!NOTE]
> LLM の動作は確率的なので、Copilot が別の MCP コマンドを使うことがありますが、タスクは同様に完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって役立つと思われる順に、項目を優先順位付けしていることも確認してください。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、作業のコンテキストを Copilot に伝えるために使う指示ファイルを確認しましょう。[ユーザー インターフェイス (UI) の指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)には、Web サイトの機能を追加する方法に関するコンテキストが記載されています。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の進め方に関する全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティに関する原則。
   - ファイル形式ごとの具体的な指示ファイルへのリンク。Astro、Tailwind CSS、Drizzle などがあります。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルとプロジェクト内のファイルの両方を参照できます。パスは指示ファイルの場所からの相対パスです。指示を再利用し、複雑な内容を管理しやすい単位に分け、例やテンプレートを提示できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つの個別の更新が必要です。

- データレイヤー (`src/lib/`) に残りのフィルタリングロジックを追加または調整する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページを更新してフィルタリング UI を追加する。

さらに、コードベースにマージする前にテストを実行し、すべて成功させる必要があります。Copilot エージェントモードにこれらのタスクを実行してもらいましょう。

1. 現在の Copilot の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルを選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログ内の関連 Issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイルを探す様子を確認します。データレイヤーのヘルパー、UI、テストが見つかり、その後ファイルの変更とテストの実行が始まります。

   ![Copilot がプロジェクトのファイルを調査している画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など、複数の作業を行います。タスクやコードベースの複雑さによっては、数分かかることがあります。作業中、コードエディターに **Keep** と **Undo** のボタンが表示されることがあります。完了するとすべての変更に対する **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat パネルにテスト実行の確認ダイアログが表示されている](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はタスクが完了し、エラーが見つからなくなるまで、コード生成とテストを繰り返します。

   ![Copilot エージェントモードのセッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. すべてが動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウの **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェントモードで Tailspin Toys の Web サイトに機能を追加する方法を確認しました。次の方法を学びました。

- GitHub Copilot エージェントモードで UI とデータレイヤーにまたがる新機能を実装する。
- Copilot エージェントモードでプロジェクトを調査し、関連ファイルを特定して、複数のファイルにまたがる変更を行う。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする。

次は [Playwright MCP サーバーを使って機能をテストし][next-lesson]、pull request を作成します。

### 追加の探索演習 — ページ分割を実装する

ゲーム一覧が増えると、ページ分割が必要になります。この演習で学んだスキルを使い、ページ分割を実装するよう Copilot に依頼してください。コードを作成する際は、次の点を検討します。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従います。
- 利用者が 1 ページあたりの表示件数を選べるようにするか、値を固定するかなど、ページ分割の方法を決めます。
- 希望どおりの実装になるよう、必要なガイダンスをプロンプトに含めます。
- GitHub Copilot にコンテキストを提供して変更を依頼し、反復的に調整する必要があるかもしれません。Copilot を使う場合の通常の進め方です。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
