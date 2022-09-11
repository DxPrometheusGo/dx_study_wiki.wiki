## API起動方法

### 接続
* TeratermでSSH接続（ec2-user+pem）

### デプロイ（手動）
* ローカルで、gradle buildを実行することで、distファイル以下にjarファイルができる
* 生成したjarファイルをTeratermを介してUp（ドラッグアンドドロップでOK）

### 起動
* 以下コマンド
```
sudo java -jar api-0.0.1-SNAPSHOT.jar --spring.profiles.active=production
```
※productionは本番ＤＢ向け（2022.9.12現在、本番しかないのでこの起動しかありえない。ＤＥＶができたらresource配下にpropertyファイル追加の上、dev指定で開発環境向けになる）
