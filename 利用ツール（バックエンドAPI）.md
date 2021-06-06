### 開発用ツール
---
#### インストール
* InteliJ
* git for windows
* 以下コマンドラインよりインストール(多分npm installコマンドで入るはず)
  * Vue@CLI
  * vuetify
  * chart.js : グラフ表示用
  * axios : api呼び出し用
  * json-server: ローカルモックサーバ（仮）
#### 言語など
  * Java16
  * SpringBoot：APIフレームワーク
    * (参考サイト)[https://qiita.com/aky100200/items/e76eece582d2248a2d0c]
    * Spring initializr 設定内容
      * Java:16
      * 

#### ローカル起動方法
* gitクローン
  * VSCODEのGUIでできるはず
  * gitリポジトリのURLをコピーして、実施
* 実行環境を整える
  * ターミナルからコマンド実行`npm install`
* モックサーバ（仮）用意
  * 現時点（2021.5.29）ではjson-serverで動いている（今後変更予定）
  * 別のターミナルを新規起動してコマンド実行`json-server --watch db.json`
  * (参考)レスポンスモックファイルはプロジェクト直下の「db.json」にあるので、これを変更すればAPIごとのレスポンスを変更できる
* UIサービス起動
  * ターミナルからコマンド実行`npm run serve:mock`
  * 「:mock」は現時点ではなくてもよい。
    - 環境によってAPIサービスを切り替えたいために環境URLを外だししている->.env.mockファイルに定義しているAPIのエンドポイント
    - package.jsonのscriptsに記載している「serve:mock」という文字列でモード切替->環境切り替えを実現する予定だが、まだやってないので、指定しなくても一緒

