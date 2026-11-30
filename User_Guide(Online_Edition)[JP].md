# User Guide (Online Edition) [日本語]

> Network Sketcher Online は、ブラウザ経由で設計エンジンを利用できる版です。
> 小規模な Python ウェブサービスがエンジンをホストし、モダンブラウザから編集・エクスポートできます。
> 利用者の認証がないため、既定の `localhost` での利用を推奨します。

概要、機能、要件、インストール手順は [README - Network Sketcher Online](https://github.com/cisco-open/network-sketcher#network-sketcher-online) を参照してください（README は英語）。本ページではサーバ起動後に必要なすべての情報を扱います。

## Web UI の使い方

Web ページ上の <kbd>?</kbd> アイコンをクリックすると、各セクションや機能のコンテキストヘルプを表示できます。
本 User Guide で取り上げていない機能については、[User Guide (Offline) [JP]](https://github.com/cisco-open/network-sketcher/wiki/User_Guide(Offline_Edition)%5BJP%5D) を参照してください。


[Demo video](https://github.com/user-attachments/assets/1e506529-1824-43a4-880c-196986d6dae8)



## リファレンス PDF

### [NS_Online_User_Guide_312_jp.pdf](https://github.com/user-attachments/files/27753143/NS_Online_User_Guide_312_jp.pdf)


## サーバ管理スクリプト

| Script | Description |
| --- | --- |
| `python3 start_ns_online.py` | `ns_web_start.py` をバックグラウンドプロセスとして起動。手動起動を含む既存の実行中インスタンスは事前に停止されます。出力は `logs/server.log` に記録されます。 |
| `python3 stop_ns_online.py` | このスクリプト外で起動されたものも含め、すべての実行中 `ns_web_start.py` プロセスを停止します。 |

両スクリプトとも Windows / Mac OS / Linux で動作します。

## 外部通信

| Source | Target | Protocol |
| --- | --- | --- |
| Client PC | NS Online | HTTPS |
| Client PC | Configured LLM | HTTPS |

## セキュリティ

Network Sketcher Online には、利用者の認証やアクセスの制御がありません。既定の `localhost` で起動し、同じ PC から利用してください。`ns_web_config.json` の `host` を `0.0.0.0` や特定の IP アドレスに変えると、サーバに届く人なら誰でも、ファイルのアップロード、コマンドの実行、利用中のマスタファイルの閲覧と変更ができます。変える場合は、信頼できる閉じたネットワークの中だけで、自己責任で行ってください。

## サードパーティライブラリ (Online)

Network Sketcher Online は、ブラウザ内ファイルプレビューのために以下のサードパーティ JavaScript ライブラリを同梱しています。これらは `network-sketcher_online/static/` にバンドルされており、追加インストールは不要です。

| Library | Version | License | Purpose |
| --- | --- | --- | --- |
| [PptxViewJS](https://github.com/gptsci/pptxviewjs) | 1.1.0 | MIT | PowerPoint (.pptx) のブラウザ内プレビュー |
| [Chart.js](https://www.chartjs.org/) | 4.4.8 | MIT | チャート描画 (PptxViewJS 依存) |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | MIT or GPLv3 | ZIP / Office ファイル解析 |
| [SheetJS (xlsx)](https://sheetjs.com/) | 1.15.0 | Apache-2.0 | Excel (.xlsx) のブラウザ内プレビュー |
