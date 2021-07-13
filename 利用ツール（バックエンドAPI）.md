### 開発用ツール
---
#### インストール
* InteliJ
* git for windows
#### 言語など
  * Java~~16~~ 11に変更 JDKはCorretto 11を使用
  * SpringBoot：APIフレームワーク
    * [参考サイト](https://qiita.com/aky100200/items/e76eece582d2248a2d0c)
    * 選定理由
      * 参考になるサイトがおおく、開発が進めやすい
      * 古いものではなく、現状ShareNo1
      * buildで作成されるjarですべてが完結できているみたい(Tomcatなどの実行環境含む)なので、デプロイ対象のサーバへの環境設定の手間を減らすことができる
    * Spring initializr 設定内容
![設定内容](https://github.com/DxPrometheusGo/dx_study_wiki/blob/main/api_springinitializr_config_info.png)

#### ローカル起動方法
* gitクローン
  * InteliJのGUIでできるはず
  * gitリポジトリのURLをコピーして、実施
* 実行環境を整える
  * gradleですべてを統合管理している
  * サービスを立ち上げる場合は、Gradleタブ -> api -> Tasks -> application -> bootRunを実行  
    ※APIサービスは `「http://localhost:8080」` で上がる
* 動作確認（UIからの起動確認）
  * APIサービスが立ち上がっている状態で、以下実施。
  * ターミナルからコマンド実行`npm run serve:dev`  
    ※UI側でサービス起動時に環境ごとの切り分けをできるようにしている。
     ```
      serve:dev  -> ローカルのAPI`http://localhost:8080`がAPIのエンドポイント  
      serve:mock -> ローカルのjson-db`http://localhost:3000`がAPIのエンドポイント  
     ```
    なので、`npm run serve:dev` で画面を立ち上げて、ログイン可能であることを確認できれば稼働確認OK


***
コンソールの文字化け対応　なんかいろいろあってどれかがはまる。
https://www.purin-it.com/spring-boot-crud-3
https://qiita.com/aky100200/items/4fdd40aeebb178d94355