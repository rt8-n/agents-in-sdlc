---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、作業を効果的に進めるための指示、ベストプラクティス、コーディングパターン、専門知識を指定します。チームの知識を再利用できるエージェントとしてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングに従うセキュリティエージェント、一貫したテストパターンを守るテストエージェントなどです。

カスタムエージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。ファイルには少なくとも `name` と `description` を含む YAML frontmatter を記述し、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトを続けます。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI が作業を行う方法を示します。最も分かりやすい違いは、**カスタムエージェントが作業者、スキルがツール**という点です。

カスタムエージェントには専用のコンテキストウィンドウがあり、作業の一部としてスキルや別のエージェントを統括できます。この演習では、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに沿ってサイトをレビューし、更新します。その作業の一部として、PR ワークフローやテスト実行を管理するスキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、誰もがクラウドファンディングプラットフォームを使えるようにしたいと考えています。現在のダークテーマでは、テキストと背景色のコントラストが不十分で、読みにくいと感じる利用者がいるというフィードバックが寄せられました。デザインチームは、利用者が切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティ用のカスタムエージェントを使って機能をすばやく生成します。

この演習では、次の操作を行います。

- 既存のアクセシビリティカスタムエージェントをレビューします。
- Copilot Chat のアクセシビリティエージェントを使って、ハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。その指示内容を確認します。

1. codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main` からブランチを作成します。Exercise 3 のフィルター PR とは分けて作業します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` の YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` の frontmatter は、カスタムエージェントに必須です。

4. 続くセクションを読み、アクセシブルな Web サイト用コードを生成する際の主な責務、アクセシビリティのベストプラクティス、HTML・CSS・JavaScript のコード例、よくある落とし穴を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code の Copilot Chat ビュー下部にあるエージェント一覧には、`.github/agents` に定義したカスタムエージェントが表示されます。カスタムエージェントを選択すると、チャットセッションでその指示とツールを使えます。

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は手順で指定します。

1. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部のエージェント一覧を選択します。現在のエージェントが表示されています。既定では **default** です。
3. 利用可能なエージェントから **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクトファイルに適用します。変更はファイルパスと差分とともにチャットに表示されます。
6. エージェントが変更した作業ファイルは **Files changed** の表示に反映されます。

> [!NOTE]
> この作業には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなど既存ファイルを編集します。

次の演習では、この作業の進行状況を確認し、途中で指示を追加します。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは、特定のタスクや分野に合わせた専門的な AI アシスタントです。チームの専門知識や標準を再利用できるエージェントにまとめられます。

この演習では、次のことを学びました。

- カスタムエージェントの定義方法。
- Copilot Chat のエージェントモードでカスタムエージェントを使う方法。

次は、同じセッションにライトモードの切り替えを追加しながら、エージェントの作業を[監視して方向付けます][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
