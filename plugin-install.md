# Thema Oracle の始め方

書誌からThemaコードとその理由を提案します。初めての方は下の表から利用環境を選んでください。導入済みの方は[共通の利用マニュアル](docs/usage/basic.md)へ進めます。

## 配布物

| 利用環境 | 書誌の取得と処理 | JPROへの転記 | TQM登録 |
| --- | --- | --- | --- |
| [ChatGPTアプリ版](docs/install/chatgpt-desktop.md) | JPROから取得、または手元の書誌を端末で処理 | ブラウザ操作が使える場合に承認後の転記を支援 | 利用可 |
| [ChatGPT Web版](docs/install/chatgpt-web.md) | 一冊分のExcelを添付し、外部サーバーで処理 | 手入力 | 利用可 |

**書誌を渡す前に**　どちらの版でも推論に使う情報はChatGPTに送られます。Web版は書誌Excelファイル全体を公開者のサーバーにも送ります。社外に送れない資料は使用しないでください。[送信と保存の詳細](#データの行き先)

## インストール

<a id="作業用プロジェクトの準備アプリ版のみ"></a>

### インストール（アプリ版）

[アプリ版のZIPと導入手順](docs/install/chatgpt-desktop.md) · [作業用プロジェクトの準備](docs/install/chatgpt-desktop.md#作業用プロジェクトの準備アプリ版のみ)

### インストール（Web版）

[Web版のZIPと導入手順](docs/install/chatgpt-web.md)

## 初回セットアップ

[アプリ版の環境を準備する](docs/install/chatgpt-desktop.md#初回セットアップ) · [Web版の接続を確認する](docs/install/chatgpt-web.md#初回セットアップ)

<a id="一冊目の提案"></a>

## Themaコードの提案

[一冊目の提案と見直し](docs/usage/basic.md) · [依頼文の例](docs/usage/examples.md)

### JPROに転記したいとき

[転記前の確認と承認、転記後の照合](docs/usage/jpro.md)

### 提案を記録したいとき

[監査用JSONの保存とTQMへの登録](docs/usage/tqm.md)

## データの行き先

[書誌の送信先・保存期間](docs/privacy/data-flow.md)

## 更新方法

[アプリ版の更新](docs/install/chatgpt-desktop.md#更新方法) · [Web版の更新](docs/install/chatgpt-web.md#更新方法) · [更新履歴](CHANGELOG.md)

## アンインストールと初期化

[アプリ版の削除と専用Python環境の初期化](docs/install/chatgpt-desktop.md#アンインストールと初期化) · [Web版の削除](docs/install/chatgpt-web.md#アンインストールと初期化)

## よくある質問

[接続やセットアップで困ったとき](docs/troubleshooting.md) · [問い合わせ](support.md)
