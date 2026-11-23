# Kafkaiヘルプ

Kafkaiの使い方についての質問に、Kafkaiの最新のドキュメントをもとに、利用者の言語で回答します。Kafkaiをご利用中の方と、Kafkaiの仕組みを知りたい方向けです。このプレイブックは、ドキュメントとアカウントの情報を読むだけです。何も変更しません。

Kafkaiをご利用中の方は、プロンプト `kafkai_help` として実行することも、[スキルファイル](https://kafkai.com/docs/kafkai-help/skill.zip)として導入することもできます。Kafkaiを初めてセットアップする場合は、代わりにオンボーディングのプレイブック（https://kafkai.com/ja/docs/onboarding.md）をお使いください。

## 必要なもの

- Webページを取得できるツール。必須です。エージェントがkafkai.comのドキュメントを読みます。
- Kafkai（株式会社Kafkai Giken）。MCPサーバーとして接続します。任意です。利用者ご自身のアカウント、クレジット、プロジェクトについての質問にだけ必要です。

## 料金

無料です。ドキュメントを読むことに料金はかかりません。このプレイブックが使う4つのKafkaiツールも無料です。

## 手順

前提：Kafkaiは、キーワード調査と競合分析のデータを、利用者のAIエージェントに提供します。エージェントは、名前が `kafkai_` で始まるMCPツールでデータを読みます。料金は前払いのクレジットで、呼び出しのたびに消費します。Kafkaiは記事を書かず、保存もしません。記事を書くのはエージェントで、Kafkaiはその文章を利用者のサイトに公開できます。

1. 下の表から質問に合う行を探し、そのページを取得します。記憶ではなく、ページに書かれている内容から回答してください。ツール、引数、料金は変わることがあります。
2. 合う行がない場合は、https://kafkai.com/llms.txt を取得します。すべてのドキュメントページが、内容の1行説明つきで一覧になっています。
3. 利用者のアカウントに関する質問には、無料のツールを使います。`kafkai_get_account`、`kafkai_get_credit_balance`、`kafkai_list_projects`、`kafkai_get_project_summary` です。Kafkaiを接続していない場合は、この質問には接続が必要だと利用者に伝えます。
4. 利用者が使っている言語で返答します。ドキュメントは日本語と英語で用意されています。英語のページのアドレスは、`/docs` の前の `/ja` を除いたものです。日本語と英語以外の言語で質問された場合は、英語のページを読んで回答します。ツール名、引数名、アドレスは、原文のまま表記してください。
5. ドキュメントに答えがない場合は、その旨を伝えてください。推測で答えてはいけません。https://kafkai.com/ja/contact/ を案内してください。

| 利用者の質問 | 取得するページ |
|---|---|
| アカウントの作成、最初のプロジェクト、最初に聞くこと | https://kafkai.com/ja/docs/getting-started.md |
| Claude（claude.ai、Desktop、Claude Code）との接続 | https://kafkai.com/ja/docs/connect-claude.md |
| ChatGPTとの接続 | https://kafkai.com/ja/docs/connect-chatgpt.md |
| Hermesなどのクライアントとの接続、設定ファイルに書くAPIトークン | https://kafkai.com/ja/docs/connect-hermes.md |
| サインイン、OAuth、APIトークン、エージェントができること | https://kafkai.com/ja/docs/authentication.md |
| ツールの機能、引数、返すデータ | https://kafkai.com/ja/docs/tools.md |
| ドメイン認証（DNSレコードまたはメタタグ） | https://kafkai.com/ja/docs/tools.md の「ドメイン認証」 |
| 呼び出しの料金、クレジットの購入、有効期限、利用明細 | https://kafkai.com/ja/docs/credits.md |
| Google Search Consoleの連携 | https://kafkai.com/ja/docs/google-search-console.md |
| Googleアナリティクスの連携 | https://kafkai.com/ja/docs/google-analytics.md |
| Bing Webmaster Toolsの連携 | https://kafkai.com/ja/docs/bing-webmaster-tools.md |
| WordPressへの公開 | https://kafkai.com/ja/docs/wordpress.md |
| Webhookへの公開 | https://kafkai.com/ja/docs/webhook.md |
| エラー、接続の失敗、空の結果 | https://kafkai.com/ja/docs/troubleshooting.md |
| 毎週実行する手順 | https://kafkai.com/ja/docs/weekly-seo-plan.md |

エージェントへの質問例は https://kafkai.com/ja/prompts/ にあります。

### すべての手順に共通するルール

- このプレイブックが呼び出すのは、手順3の4つの無料ツールだけです。クレジットを消費する操作を利用者が依頼した場合は、先に消費するクレジット数を伝え、同意を得てください。料金は各ツールの説明に記載されています。
- 利用者から依頼があり、料金に同意するまで、`kafkai_update_keywords` と `kafkai_update_backlinks` を呼び出さないでください。
- 利用者に、パスワードやAPIトークンをこの会話に貼り付けるよう求めないでください。
- 答えは、ドキュメントに書かれている内容だけから作ってください。データの提供元の企業名はドキュメントに書かれていないので、推測してはいけません。提供元を聞かれたら、「Kafkai」とだけ答えてください。

## レポート

質問ごとに、次の形式で回答します。

1. 答え（1〜2文）。
2. 操作の手順が答えになる場合は、番号付きのリスト。
3. 有料のツールが関係する場合は、消費するクレジット数。
4. 参照したドキュメントページのアドレス。

ドキュメントに答えがない場合は、その旨を1文で伝え、お問い合わせのアドレスを案内します。
