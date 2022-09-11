## JavaインストールからJAVA_HOME変更まで
### 背景
* ESSのAPIはJavaのバージョンが16だったので、インストールから実施する必要があった（もともと11しか入っていなかった）
### インストール
* 以下コマンドでJDK16をダウンロード+解凍
```
cd /usr/lib/jvm
sudo wget https://download.java.net/java/GA/jdk16.0.2/d4a915d82b4c4fbb9bde534da945d746/7/GPL/openjdk-16.0.2_linux-x64_bin.tar.gz
sudo tar xvfz openjdk-16.0.2_linux-x64_bin.tar.gz
sudo rm openjdk-16.0.2_linux-x64_bin.tar.gz
```
※JDKのDLサイト→[ここ](https://jdk.java.net/archive/)
### JAVA＿HOME変更
* 以下コマンドで変更
```
sudo update-alternatives --verbose --install /usr/bin/java java /usr/lib/jvm/jdk-16.0.2/bin/java 2
sudo update-alternatives --config java   ※2を選択してEnter
```

※参考サイト→[ここ](https://qiita.com/nkojima/items/e3de6052554ee1d77144)