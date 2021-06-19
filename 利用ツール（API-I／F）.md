### 開発用ツール
---
#### インストール
* VsCode
  * プラグイン
    * SwaggerViewer
* git for windows
* Node.js
* 以下コマンドラインよりインストール(多分npm installコマンドで入るはず)
  * ~~json-server : モックアップツール（仮）~~
  * prism(@stoplight/prism-cli) : モックアップツール
  * redoc-cli : api I/F HTML化
#### 言語
* Swagger
* yamlファイルで作成
#### 使い方
* 作成したyamlファイルをVSCode上で右クリック→Preview...でイメージが表示される
* `redoc-cli bundle dxStudyOpenApi.yaml`をターミナルでたたけばHTMLファイル化される
