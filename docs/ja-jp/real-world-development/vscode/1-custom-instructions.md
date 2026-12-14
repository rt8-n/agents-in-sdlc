---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。作業方法や背景情報を Copilot が知る必要がある場合、その情報にアクセスできるようにします。[指示ファイル][instruction-files]を使うと、コード生成の「方法」についてガイダンスを伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスに応じた指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- 現在の指示で、フィルター機能の最初のデータスライス (publishers ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトをもう一度使い、新しい標準がコードに反映されることを確認します。
- 指示の更新とフィルタリング機能を `main` にコミットし、次の演習で新しい指示が使われるようにします。

> [!CAUTION]
> 生成コードは、設定した標準から外れる場合があります。Copilot の動作は確率的です。この演習では、文字単位で同じ出力を得るのではなく、指示の更新後に動作がどのように変化するかを確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発手法に関するガイドラインと要件があります。

- データ層には必ず単体テストを追加します。
- UI はダークモードで、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの機能を説明するコメントブロックを追加します。

指示ファイルを使い、Copilot がこれらの開発手法に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、コーディングスタイル、要件、使用ライブラリ、コードコメントの形式などを Copilot に伝えられます。リポジトリ全体に適用する指示も、特定の種類のファイルに限定する指示も作成できます。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に渡されます。技術スタック、プロジェクト概要、ベストプラクティスなど、一般的なリクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などの言語、UI コンポーネントや単体テストなどのタスクに関するガイダンスを提供します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成時に使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、別の標準に基づく指示ファイルにも対応しています。

カスタム指示の作成方法に唯一の正解はありません。プロジェクトの例を確認し、指示を明確な自然言語で記述し、実験を通じて改善してください。

> [!TIP]
> **UI の指示**や **Astro の指示**など、ファイル形式やタスク別の指示を作成できます。Copilot に指示ファイルを生成してもらうこともできます。VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など、操作は環境によって異なります。テンプレートについては、指示ファイルなどを集めた [awesome-copilot][awesome-copilot] を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの指示ファイルを確認する

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** の指示も、Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。`applyTo` フィールドが、適用対象を決める glob を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. 単体テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾に移動し、他の指示ファイルや既存プロジェクトファイルへのリンクを確認します。パスはリポジトリルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `.github/copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの標準がありますが、コード内のドキュメント作成ルールはありません。次の手順で追加します。

## 変更ブランチを作成する

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示の更新前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は手順で指定します。

カスタム指示の影響を確認するため、まず現在の指示ファイルを使ってプロンプトを送信します。後で指示を更新し、同じプロンプトをもう一度実行して違いを見ます。

1. 前の演習で開いたエディターのタブを閉じ、Copilot に不要なコンテキストが渡らないようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント一覧で **Agent** を選択し、ファイル変更を適用できるようにします。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。ヘルパーとテストの両方が変更されることがあります。
6. 提案されたヘルパーが、最初の引数として型付きの `db` クライアントを受け取り、型付きのパブリッシャー配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示なしでもコメントを追加する場合があります。その場合も問題ありません。指示を更新した後の一貫性の向上がポイントです。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コード提案の改善に役立つよう、標準を記載します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在はコーディング標準が記載されていますが、コード内のドキュメント作成ルールがありません。
3. 既存の標準の直後に、ファイルヘッダーと TSDoc コメントを追加するよう次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルには、`.github/copilot-instructions.md` のようなリポジトリレベルのものと、特定の言語、ファイル形式、タスク向けの `*.instructions.md` があります。今回追加したドキュメントコメントのルールなど、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 同じプロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を選択し、Copilot の対象ファイルを指定します。
3. 前と同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot を導き、次の演習で使用するコードを作成しました。

## 指示とブランチをコミットする

指示ファイルも他のアセットと同じようにソース管理します。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押してターミナルを開きます。
2. `git status` を実行して、指示とヘルパーの変更を確認します。
3. 指示の更新とヘルパー用ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの関連ファイルが表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue と関連付けたプルリクエストを作成します。GitHub ツールはプロジェクトに接続済みなので、Copilot に Issue を探して PR を作成し、マージを依頼できます。

> [!NOTE]
> この演習では、Copilot に GitHub 上の操作を依頼します。テンプレートには GitHub ツールが設定されていますが、Copilot が初めて使うときに VS Code でサインインを求められる場合があります。手順に従って認証します。この接続方式 (Model Context Protocol) については、後の演習で学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Chat ビューを開き、エージェント一覧で **Agent** を選択します。
3. 現在のブランチから PR を作成し、指示の更新とパブリッシャーヘルパーの基盤を説明して、関連 Issue を閉じるよう Copilot に依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が GitHub 操作を許可するよう求めたら、コマンドを確認して **Allow** を選びます。
5. PR が作成されたら、PR をマージしてローカルブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作やシェルコマンドの実行許可を求められたら、内容を確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージしました。

## まとめと次のステップ

指示ファイルが Copilot にコンテキストを与える方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の指示でコード生成プロンプトを送り、提案を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案コードに標準が反映されることを確認しました。
- 次の演習で使うヘルパーの基盤と指示を `main` にコミットしました。

次は、Copilot がコードベース全体に機能を追加する[エージェントモード][next-lesson]で、指示を活用します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [より良い Copilot 用カスタム指示を書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
