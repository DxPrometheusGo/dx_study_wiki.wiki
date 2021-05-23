### 開発用ツール
---
#### インストール
* VsCode
  * プラグイン
    * SwaggerViewer
* git for windows
* Node.js
* 以下コマンドラインよりインストール(多分npm installコマンドで入るはず)
  * json-server : モックアップツール（仮）
  * chart.js : グラフ表示用
  * axios : api呼び出し用
  * redoc-cli : api I/F HTML化
  * vuetify : 画面デザイン用
#### 言語
* Swagger
* yamlファイルで作成
#### 使い方
* 作成したyamlファイルをVSCode上で右クリック→Preview...でイメージが表示される
* `redoc-cli bundle dxStudyApi.yaml`をターミナルでたたけばHTMLファイル化される
