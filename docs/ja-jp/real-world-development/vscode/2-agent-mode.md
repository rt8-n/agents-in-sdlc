---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、複数ファイルの変更やテスト実行などが必要になることがあります。開発者は、関連ファイルを探し、変更し、テストを実行し、問題を調査して、漏れていたファイルを見つけて再度変更します。この繰り返しを支援するのが Copilot エージェントモードです。

Copilot エージェントモードは IDE の中で自律的に作業します。既存のプロジェクト構成を調べ、必要な変更を行い、テストなどを実行し、問題があれば自動で修正します。エージェントモードを使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途向けです。エージェントモードは IDE 内で動作し、すばやいフィードバックとやりとりを可能にします。Cloud agent はチームメンバーのように非同期で動作し、Issue やプルリクエストを通じてやりとりします。

この演習では、次の操作を行います。

- Copilot エージェントモードでプロジェクトを調べ、関連ファイルを特定して、複数ファイルにまたがる変更を行います。
- UI とデータ層にまたがる新機能を実装します。
- 変更とテストをレビューしてからコードベースにマージします。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリとパブリッシャーで絞り込めるようにします。前の演習では publishers ヘルパーを作成しました。ここでは Copilot エージェントモードを使って残りのデータ層、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。Web サイトは開発者向けのテーマを持つボードゲームのクラウドファンディングプラットフォームで、ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite データベースを直接参照します。別のバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクで Astro 開発サーバーを起動します。

1. Codespace に戻ります。前の演習後は `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して Codespace 内に新しいターミナルを開きます。
3. フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された `http://localhost:4321` を、Mac では <kbd>Command</kbd>、Windows/Linux では <kbd>Ctrl</kbd> を押しながら選択して、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web サーバーをホストする codespace へのプライベートトンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。

- **ホームページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は手順で指定します。

テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。GitHub Copilot に項目を表示してもらいましょう。

1. Chat ビューのエージェント一覧で **Agent** を選択します。エージェントは自律的に計画し、複数ファイルに変更を加え、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

2. 使用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップを作成した際に Claude Sonnet 4.5 を使用したため、手順に含めています。コード提案が比較的一貫することを期待していますが、LLM は確率的に動作するため、説明と異なる提案が生成される場合があります。これは正常です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信して Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択し、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって有益だと判断した順に、項目を優先順位付けしたことを確認します。

## 指示ファイルを確認する

コード生成を依頼する前に、作業のコンテキストを Copilot に伝える指示ファイルを確認します。Web サイトの機能追加の進め方を説明する[ユーザーインターフェイス (UI) 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能を追加するときの全体的なガイダンスを確認します。アーキテクチャの概要、コンポーネントの設計・テスト容易性・アクセシビリティに関する原則、Astro、Tailwind CSS、Drizzle などの指示ファイルへのリンクが含まれます。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルを基準とする相対パスです。指示を再利用し、複雑な内容を分割して、参照する例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能の完成には、少なくとも 3 つの変更が必要です。

- データ層 (`src/lib/`) にフィルター処理を追加または調整します。
- フィルターの動作を確認するテストを追加または更新します。
- ゲーム一覧ページにフィルター UI を追加します。

コードベースにマージする前にテストを実行して成功させる必要があります。Copilot エージェントモードに作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを特定する様子を確認します。データ層のヘルパー、UI、テストを見つけて変更し、テストを実行します。

   ![Copilot がプロジェクトファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行うため、タスクとコードベースの複雑さによって数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。作業中に選択する必要はなく、完了後にすべての変更を確認できます。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![テスト実行の確認を求める Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。Copilot はタスクが完了し、エラーが見つからなくなるまでコード生成とテストを繰り返します。

   ![Copilot エージェントモードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードを使い、Tailspin Toys に機能を追加しました。次のことを学びました。

- UI とデータ層にまたがる新機能を実装する方法。
- プロジェクトを調べ、関連ファイルを特定して、協調した変更を行う方法。
- コードベースにマージする前に、変更とテストをレビューする方法。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲームの一覧が増えるとページネーションが必要になります。この演習で学んだ方法を使い、Copilot にページネーションの追加を依頼してみましょう。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従います。
- ページサイズを利用者が選択できるようにするか、固定にするか検討します。
- 希望する実装に必要なガイダンスをプロンプトに含めます。
- Copilot にコンテキストや変更を追加で伝えながら反復します。これは通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
