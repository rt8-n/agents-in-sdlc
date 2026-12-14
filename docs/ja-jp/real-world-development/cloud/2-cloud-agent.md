---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能などがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を委任し、開発者がより大きな課題に集中できるようになります。

Copilot cloud agent を使って、次の操作を行います。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確にした Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対応したい技術的負債があります。最初のサイトを作成した開発業者がドキュメントを十分に作成しなかったため、まずアプリケーションのエクスポート関数すべてに TSDoc のドキュメントコメントを追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、利用者がほかのゲームを見つけられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使える状態を目指します。現在はブロッカーですが、優先度がより高い Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てれば、開発者は別の作業に集中し、後から作業結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などがあります。割り当てると Copilot は進行状況を追跡するドラフトプルリクエストを作成し、環境を設定して作業を開始します。作業中も完了後もセッションの内容を確認でき、レビューの準備ができるとプルリクエストで通知されます。

## 明確な範囲の指示が重要

GitHub Copilot に魔法のような力があるわけではありません。考える作業を省略できるわけではなく、一見簡単なタスクにも複雑な側面があります。[Copilot cloud agent に依頼するタスクの範囲を明確に][cloud-agent-best-practices]してください。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、調整します。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示とその活用方法を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、Copilot cloud agent に作業を割り当てる前に、このリポジトリの指示ファイルを確認してください。後で影響を確認できます。

リポジトリの GitHub Web UI または codespace で、次のファイルを読み取り専用で確認します。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` に適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるとき、生成される PR にこれらの指示からの TSDoc コメント、TypeScript 規約、コメントヘッダーが反映されているか確認してください。後の演習で PR をレビューするときにも取り上げます。

## Copilot cloud agent 用の開発環境を設定する

コードの作成には、通常、必要な開発ツールや依存関係を用意する環境とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同様です。

Cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に[セットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールや依存関係を用意できます。このラボ用の設定は事前に用意されています。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用ブラウザーバイナリ、単一 Astro アプリ用に移行および seed 済みの SQLite データベースを利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # ここで必要な最小限の権限を設定します。Copilot の操作には専用トークンが使われます。
    permissions:
      # セットアップでリポジトリを clone して依存関係をインストールする場合は contents: read が必要です。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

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

      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同様ですが、次の点を確認してください。

- `copilot-setup-steps` という単一のジョブがあります。Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うため、Copilot の実行を待たずにリポジトリの **Actions** タブから手動で実行し、正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり不足したりしているプロジェクトは少なくありません。こうした技術的負債は後回しにされ、開発の効率や保守性を損なう場合があります。Copilot はドキュメントの作成に適しているため、cloud agent に Issue を割り当てて、必要なドキュメントをバックグラウンドで生成してもらいます。次の演習で成果物をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブ、続いて **New issue** を選択します。
3. **Blank issue** を選択します。
4. **Title** に `Code lacks documentation` と入力します。
5. **Description** に次のテキストを入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. **Create** を選択して Issue を作成します。
7. 右側の **Assign to Copilot** を選択し、割り当てダイアログで **Assign** を選択します。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

8. **Pull Requests** タブを選択し、新しく生成されたプルリクエストを開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。表示されない場合は少し待ってからブラウザーを更新します。
9. 数分後、Copilot が PR に todo リストを作成したことを確認します。

> [!NOTE]
> todo リストが表示されるまで数分かかる場合があります。Copilot は環境を作成し、先ほどのワークフローを実行し、プロジェクトを分析して、問題に取り組む方法を決めています。

10. todo リストと実行予定のタスクを確認します。
11. PR のタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを確認します。
12. **View session** を選択します。

   ![Copilot のセッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウの再読み込みが必要な場合があります。

13. ライブセッションをスクロールし、Copilot がコードを調査して状態を把握し、計画を決めてコードを作成する様子を確認します。

完了まで数分かかる場合があります。Copilot cloud agent の主な利点は、非同期にタスクを実行し、別の作業に集中できることです。もう 1 つのタスクを割り当ててから、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent の利点は、作業を分けられることです。デザインチームのために関連ゲームを追加する作業に時間がかかる場合でも、その間にほかのタスクを進められます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリを開き、**Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次の要件を記載します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. **Create** を選択します。
5. 右側の **Assign to Copilot** を選択し、ダイアログで **Assign** を選択します。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

すぐに Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が 2 つ目の依頼に取り組み始めました。Copilot cloud agent は SWE と同じように動作するため、常に監視する必要はありません。完了後にレビューできます。次はカスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使い、Issue を割り当てて非同期に作業を依頼できることを学びました。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに活用できます。

このレッスンでは、次の操作を行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確にした Issue の重要性を学びました。
- Issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]も使用でき、前のモジュールで扱ったカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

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
