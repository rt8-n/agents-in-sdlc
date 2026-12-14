---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、作業を効果的に進めるための指示、ベストプラクティス、コーディングパターン、専門知識を指定します。チームの知識を再利用できるエージェントとしてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディング手法に従うセキュリティエージェント、一貫したテストパターンを守るテストエージェントなどです。

カスタムエージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。ファイルには少なくとも `name` と `description` を含む YAML frontmatter を記述し、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトを続けます。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI が作業を行う方法を示します。最も分かりやすい違いは、**カスタムエージェントが作業者、スキルがツール**という点です。

カスタムエージェントには専用のコンテキストウィンドウがあり、作業の一部としてスキルや別のエージェントを統括できます。このラボのアクセシビリティカスタムエージェントは、アクセシビリティガイドラインに沿ってサイトをレビューし、更新します。その作業の一部として、プルリクエストワークフローやテスト実行を管理するスキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。AI のほかの活用方法と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、誰もがクラウドファンディングプラットフォームを使えるようにしたいと考えています。現在のダークテーマでは、テキストと背景色のコントラストが不十分で、読みにくいと感じる利用者がいるというフィードバックが寄せられました。デザインチームは、利用者が切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、カスタムエージェントを使って機能をすばやく生成します。

このレッスンでは、次の操作を行います。

- 既存のアクセシビリティカスタムエージェントを確認します。
- Copilot cloud agent でアクセシビリティエージェントを使い、ハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントはすでに作成されています。その指示内容を確認します。

1. Codespace に戻り、`.github/agents/accessibility.md` を開きます。
2. `name` と `description` の YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` の frontmatter は、カスタムエージェントに必須です。

3. 続くセクションを読み、アクセシブルな Web サイト用コードを生成する際の主な責務、アクセシビリティのベストプラクティス、HTML・CSS・JavaScript のコード例、よくある落とし穴を確認します。

## Issue を作成して割り当てる

Mission control は、環境内のエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、進行状況を監視し、作業を方向付けたり追加のガイダンスを与えたりできます。ハイコントラストモードの作成を Copilot に割り当てましょう。

1. リポジトリに移動します。
2. **Issues**、続いて **New issue** を選択します。
3. **Blank issue** を選択します。
4. **Title** に `Add high contrast mode to website` と入力します。
5. **Description** に次のテキストを入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. **Create** を選択します。
7. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。
8. リストから **Accessibility agent** を選択します。

   ![カスタムエージェントとアクセシビリティエージェントが選択された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

9. **Assign** を選択します。Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは、特定のタスクや分野に合わせた専門的な AI アシスタントです。チームの知識や標準を再利用できるエージェントにまとめることで、Copilot がより効果的に作業できるようになります。

このレッスンでは、次のことを学びました。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスク割り当て方法。

Copilot がハイコントラストモードを実装している間に、次は mission control から[エージェントセッションを監視して方向付けます][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使うための準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使うための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
