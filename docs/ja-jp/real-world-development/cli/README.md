---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエスト自動化を学びながら、Tailspin Toys に 2 つの変更を実装、検証、リリースします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディングアシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンドラインから行えるため、グラフィカルエディターに切り替えずに作業を続けられます。

これらの演習では、Copilot CLI のインストールと認証から始め、カスタム指示でプロジェクトのコンテキストを与えたうえで、エージェントモードを使って機能を実装します。続いて Playwright MCP サーバーを接続し、実際のブラウザーで機能をテストします。その後、エージェントスキルとカスタムエージェントを活用して Copilot を拡張し、カスタムエージェントに QA スキルと Playwright MCP ツールを組み合わせて検証します。最後に CLI の実用的な機能を確認し、作成した内容を振り返ります。また、[GitHub Copilot CLI と Foundry を使う全 3 モジュールのオプションシリーズ][foundry]では、モデルを準備し、ホスト型エージェントを構築してデプロイし、サイトに統合できます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価の追加][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、最初の PR をマージする |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で構築して Interactive でレビューする |
| [4. カスタム指示][ex4] | コンテキスト | プロジェクトの指示を確認・更新し、フィルター機能に適用する |
| [5. エージェントスキル][ex5] | 繰り返し実行できるチェック | 既存スキルを確認し、レポートを変更して実行する |
| [6. Playwright MCP による検証][ex6] | ブラウザー確認 | CLI で MCP を設定し、フィルター機能をブラウザーで確認する |
| [7. QA エージェント][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、検証の証拠を集める |
| [8. 機能 PR の作成とマージ][ex8] | レビューとマージ | 変更をレビューし、PR を作成して Agent Merge を使用する |
| [9. Copilot CLI の slash command][ex9] | CLI 機能 | コンテキスト、モデル、共有、任意の cloud agent 委任を確認する |
| [10. 振り返りと次のステップ][ex10] | まとめ | 重要な概念と次のステップを確認する |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいた Backer Concierge を構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[foundry]: 8-foundry-agent/
[ex10]: 10-review/
