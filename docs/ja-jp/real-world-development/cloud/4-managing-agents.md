---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、ユーザー体験を向上し機能を追加する 3 つのタスクを GitHub Copilot cloud agent に依頼しました。cloud agent は非同期に自律して動作しますが、タスクを監視することも重要です。

Copilot cloud agent に割り当てたタスクは、GitHub.com の[agents ページ][agents-page]など、さまざまなツールで管理できます。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。作業内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の操作を行います。

- agents ページから cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに変更しているため、同じ作業に含めるのが自然です。エージェントに追加の作業を依頼し、ハイコントラストとライトモードの両方を実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。ドキュメントの更新、ゲームを変更する API の生成、Web サイトへのハイコントラストモード追加などのタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための作業などが含まれます。

> [!NOTE]
> 表示される具体的な手順は、作業状況や Copilot が選択した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR や変更されたファイルを表示し、追加で監視できます。

## Cloud agent に追加の指示を送る

進行中のタスクを確認したので、ハイコントラストモードを作成している Copilot にライトモードの切り替えも依頼します。

1. ハイコントラストモードを追加するセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページで進行中のセッションに指示するダイアログを表示した cloud agent タスク](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業に加えることを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信したときに実行中だった手順を終えると、新しい依頼を作業に含めます。

処理には数分かかります。これまで学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して案内する中心的な場所である、Copilot agents ページを確認しました。この mission control では、進行中や完了したタスクを追跡し、実行された作業をレビューし、作業中のタスクを変更できます。

このレッスンでは、次のことを学びました。

- mission control と agents ページで cloud agent のタスクを監視する方法。
- 進行中のセッションに追加機能を依頼する方法。

Copilot がアクセシビリティ機能を完成させる間に、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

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
