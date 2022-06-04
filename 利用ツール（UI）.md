### 開発用ツール
---
#### インストール
* VsCode
  * プラグイン
    * ESLint
    * Git History
    * Japanese Language
    * npm
    * SwaggerViewer
    * YAML
    * npm
* git for windows
* Node.js
* 以下コマンドラインよりインストール(多分npm installコマンドで入るはず)
  * Vue@CLI
  * vuetify
  * chart.js : グラフ表示用
  * axios : api呼び出し用
  * json-server: ローカルモックサーバ（仮）
#### 言語
  * vue.js : Javascriptフレームワーク
  * vuetify : 画面デザイン用

#### ローカル起動方法
* gitクローン
  * VSCODEのGUIでできるはず
  * gitリポジトリのURLをコピーして、実施
* 実行環境を整える
  * ターミナルからコマンド実行`npm install`
* モックサーバ（仮）用意
  * ~~現時点（2021.5.29）ではjson-serverで動いている（今後変更予定）~~
  * ~~別のターミナルを新規起動してコマンド実行`json-server --watch db.json`~~
  * ~~(参考)レスポンスモックファイルはプロジェクト直下の「db.json」にあるので、これを変更すればAPIごとのレスポンスを変更できる~~
  * 2021.6.20 2重管理はめんどくさいので、やめます -> prismを利用します（後述）
* モックサーバ起動（prism）
  * api ifの記載で利用しているopenapi(swagger)をもとにmockを立ち上げることができる
  * 使い方
    * vscodeのターミナル上で`prism mock ./dxStudyOpenApi.yaml -p 3000`をたたと、localホストの3000番ポートで各種APIサービスが上がる
    * 動作する前提としては、npmで「@stoplight/prism-cli」がインストールされている必要がある
    * ~~ただ、package.jsonのdependenciesに入っているので、`npm install`すれば自動で使えるはず~~
  * prismはローカルで動作する必要があるので、グローバルインストールが必要。以下コマンド実行してください。  
    ``` npm install -g @stoplight/prism-cli```
* ~~ローカルAPIサーバの用意~~
  * ~~現時点（2021.6.4）でローカルで動作するAPIサービス環境を構築できた~~
  * ~~InteliJから、APIサービスを立ち上げ（APIサービスの利用ツール~~ -> [ここ](https://github.com/DxPrometheusGo/dx_study_wiki/wiki/%E5%88%A9%E7%94%A8%E3%83%84%E3%83%BC%E3%83%AB%EF%BC%88%E3%83%90%E3%83%83%E3%82%AF%E3%82%A8%E3%83%B3%E3%83%89API%EF%BC%89)）を参照）
  * 2021.6.20時点で、APIサービスがDBが存在することを前提に動作するようになった
  * DBはAWSのRDSにのみ存在しているため、上記手段はAWSのEC2に構築した開発用サーバ上でしか成り立たない（ただし、左記開発用サーバ上であればこの手段は有効）

* UIサービス起動
  * ターミナルからコマンド実行`npm run serve:dev`  
    ※UI側でサービス起動時に環境ごとの切り分けをできるようにしている。
     ```
      serve      -> API記載なしなので、ログイン画面から動かない（今後修正予定）
      serve:dev  -> ローカルのAPI`http://localhost:8080`がAPIのエンドポイント  
      serve:mock -> ローカルのprism`http://localhost:3000`がAPIのエンドポイント  
     ```


