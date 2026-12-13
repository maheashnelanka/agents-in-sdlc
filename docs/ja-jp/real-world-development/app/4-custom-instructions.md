---
title: "レッスン 4 - カスタム指示による Copilot のガイド"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

生成 AI を扱うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[指示ファイル][instruction-files]には、必要なコードの内容だけでなく、その構成方法も記述します。フィルター機能を構築したので、Copilot が使用した指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパスを対象にした指示ファイルがエージェントに適用される方法を確認します。
- コーディング標準に従うよう、指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発組織である Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントでは、コードの内容を言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。該当する場合は、注入可能な `db` 引数も文書化します。
- 再利用可能な Astro コンポーネントでは、`Props` の契約を文書化し、関連コードが変更された際にコメントも最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

## 指示ファイル

カスタム指示を設定すると、コンテキストや希望を Copilot に伝え、コーディングスタイルや要件を理解しやすくできます。ライブラリやコーディング規約、含めたいコメントの種類などを指定でき、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体に適用する指示も、特定のファイル形式やタスクに限定する指示も作成できます。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のすべてのリクエストで Copilot に渡される単一の指示ファイルです。Copilot に送るチャットや CLI のリクエストのほとんどに関係する、プロジェクトレベルの情報を記載します。使用する技術スタック、構築中のものの概要、ベストプラクティス、全体に適用するガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式のために作成できる指示ファイルです。TypeScript や Astro などの特定の言語や、UI コンポーネントの作成、ユニットテストの追加などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示ファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準に基づく指示ファイル][custom-instructions-support]もサポートしています。

## 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法を詳しく扱うことは、このワークショップの範囲外です。ただし、サンプルプロジェクトに含まれるファイルは、一般的な管理方法を示しています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、構築中のもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` は、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル形式や特定のタスクに関する指示に使います。
- 自然な言葉で、明確にガイダンスを書きます。コードのよい例と避けるべき例も示します。

指示ファイルの作り方は 1 つではありません。AI の使い方と同様に、試しながらプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトで、充実した指示ファイルを用意することをお勧めします。このプロジェクトには、Astro ファイル、Drizzle データレイヤー、テストなどに対応する指示があります。
>
> Copilot に指示ファイルを生成してもらうこともできます。各環境で方法は異なります (たとえば VS Code の **チャットの構成 → エージェントの指示を生成**、Copilot CLI の `/init`)。このコースでは、該当する場合に各環境での方法を説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

作業を始めやすくするため、スタータープロジェクトには一連の指示ファイルが含まれています。変更を加える前に既存の内容を確認し、その影響を把握しましょう。

1. 前のレッスンのセッションに戻ります。
2. レビューパネルが表示されていない場合は、右上の **Toggle review panel** を選択して開きます。

   ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

3. **+** アイコンの **Open in panel** を選択し、新しいキャンバスを開きます。
4. **Files** を選択します。
5. **Gear** アイコンを選択し、**Show hidden files** にチェックが付いていることを確認します。
6. `.github/copilot-instructions.md` に移動します。
7. ファイルを確認します。プロジェクトの簡単な説明に加えて、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションがあります。**Code standards** の下には、**GitHub Actions Workflows** に関するガイダンスもあります。これらの指示は Copilot とのすべてのやり取りに適用されます。
8. `.github/instructions` フォルダーに移動し、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどに対応する指示があります。
9. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの相対パスで、指示を適用するファイルを決める glob を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象になります。
10. このプロジェクトで単体テストを作成するための固有の指示を確認します。
11. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さく再利用可能なファイルに分け、コード生成時に Copilot が従う例を示せます。ここに記載されたパスは、リポジトリのルートではなく指示ファイルからの相対パスです。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルはよい出発点ですが、追加すべき情報があります。[TSDoc コメント][tsdoc]が新しく生成される TypeScript ファイルに追加されるよう、中心となる `copilot-instructions.md` ファイルを変更します。

> [!NOTE]
> 指示ファイルは Copilot が生成するコードに大きな影響を与えるため、内容が明確に Copilot を導くよう注意して作成してください。Copilot に最初のバージョンを作成させ、自分でレビューして要件を満たすか確認することもできます。出発点として役立つ[指示ファイルのコレクションを Awesome Copilot で][awesome-copilot]確認できます。

1. 同じ Files キャンバスで `.github/copilot-instructions.md` に移動します。
2. ファイルツールバーにあるコードボタン (`<>` アイコン) を選択し、編集可能なソースビューに切り替えます。
3. ファイルの中ほどにある **Code formatting requirements** 見出しを見つけます。
4. 見出しの下にある最後の箇条書きとして、次を追加します。

   ```plaintext
   All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存され、使用できる状態になります。

## 更新したガイダンスを適用する

指示ファイルを更新したので、Copilot に更新内容をレビューして必要な変更を加えるよう依頼し、生成コードへの影響を確認しましょう。

> [!NOTE]
> 今回は指示ファイルを変更したばかりなので、Copilot にそのファイルを使うよう明示的に伝えます。指示ファイルがすでにある状態でコードを作成する場合、明示的に伝えなくても Copilot が自動的に使います。

1. 新たに追加した要件に合わせてコードを更新するため、指示ファイルを使うよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

2. 右上の **Changes** を選択して、コードの変更を開きます。

   ![GitHub Copilot app のセッションパネルにあるタブで、Changes タブを矢印で示した画面](../../../_images/app-select-changes.png)

3. TypeScript ファイルを確認します。新しく追加された TSDoc コメントに注目してください。

## まとめと次のステップ

アプリが指示ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。このレッスンでは、次のことを行いました。

- リポジトリの `copilot-instructions.md` とパスを対象にした `*.instructions.md` ファイルを確認しました。
- コーディング標準に従うよう、指示ファイルを更新しました。
- 指示ファイルが生成コードに与える影響を確認しました。

次は、lint とテストを一貫して実行するために、[再利用可能な quality-checks スキルをカスタマイズして実行します][next-lesson]。

## リソース

- [GitHub Copilot をカスタマイズするための指示ファイル][instruction-files]
- [GitHub Copilot app のカスタマイズ][customize-app]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[customize-app]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[tsdoc]: https://tsdoc.org/
