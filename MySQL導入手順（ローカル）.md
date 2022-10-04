ローカルPCにMySQLを導入する手順になります。

以下リンクよりダウンロード・インストールします。

・ダウンロード
https://www.javadrive.jp/mysql/install/index1.html
・インストール
https://www.javadrive.jp/mysql/install/index2.html

<テーブル命名規則>
https://github.com/DxPrometheusGo/dx_study_wiki/wiki/%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E5%91%BD%E5%90%8D%E8%A6%8F%E5%89%87

バックエンドの接続情報に設定が必要です。
application.propertiesの設定内容（ビルド時にapplication-local.propertiesなどから上書きされるため、元ファイルの修正が必要）
--------------------------------------------------------------------------------
spring.datasource.url=jdbc:mysql://localhost:3306/db_prometeus?enabledTLSProtocols=TLSv1.2
spring.datasource.username=root
spring.datasource.password=XXXXXXX（MySQL構築時に設定したパスワード）
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.initialization-mode=always
spring.datasource.sql-script-encoding=utf-8
default.poolValidationQuery="select 1 as one"
default.poolInitialSize = 10
default.poolMaxSize = 10
--------------------------------------------------------------------------------