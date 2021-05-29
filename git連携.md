---
## vueGitプロジェクト連携(宇野が最初に作成した手順のため、ここはとばしてよい)
### 流れ
* vue版HelloWorld
* gitにリポジトリ作成

### vue版HelloWorld

* こちら[(Vue.js を vue-cli を使ってシンプルにはじめてみる)](https://qiita.com/567000/items/dde495d6a8ad1c25fa43)のサイトを参考にした
  * サイト内の`npm install -g @vue/cli`はすでに実施済みのため不要
  * サイト内の`vue create my-project`はコマンドプロンプトで実行
  * その後はvscodeのターミナルからコマンド実行で操作

### gitにリポジトリ作成
* アカウント連携
  * HelloWorldで作成したプロジェクトをコミット＋プッシュする
  * プッシュの際、対象アカウントとの連携が確認されるので、実施する
  * github上にリポジトリができていることが確認できたらOK

## Pycharmプロジェクト連携
### 流れ
* python版HelloWorld
* gitにリポジトリ作成

### python版HelloWorld
* 新規プロジェクト作成
  * `ファイル→新規プロジェクト`で作成する
  * このとき、プロジェクト名がリポジトリ名になるので注意
* 実行
  * main.pyがデフォルトでできているはずなので、そのまま実行（`Shft + f10`）
  * 実行結果に`Hi,PyCharm`と出ればOK

### gitにリポジトリ作成
* [PyCharmでgitを使う方法](https://kokiblog.com/2019/09/01/pycharm_git/)を参考にして、実行
  * 連携先は、自身で作成したアカウントを設定
  * github上にリポジトリができていることが確認できたらOK
---
## DX研究用のgithub⇔IDE連携方法
### 通常は、、、（参考）
* クローンしたいリポジトリのURLを取得
  * githubの画面で操作
  * 対象のリポジトリに移動
  * code->httpsタブ->表示されているURLをコピー
* IDE
  * リポジトリの複製
  * 複製の際、問われるgithubURLに先ほどのURLを貼り付け
* ブラウザ
  * ２重認証が問われるので、承認する
### 研究用端末だと
* 問題
  * githubの証明書の問題でHTTPSだと、CLONEできない（２重認証が引っかかっているのか）
* 解決
  * HTTPSではなくて、SSH認証にする
* やり方
  * git用のSSHKEY作成
    * gitforwindowsのgitbash起動
    * 以下コマンドを順次実行
      ```
      git config --global user.name '%ユーザー名%'        # <- gitのユーザー設定
      git config --global user.email '%メールアドレス%'   # <- 同上
      cd ~/.ssh                #  <-ローカルユーザーのsshフォルダに移動
      ssh-keygen -t rsa        #  <-作成する(ここでいろいろ聞かれるがデフォルトのままEnterでOK)
      clip < ~/.ssh/id_rsa.pub #  <-クリップボードに中身がコピーされます
      ```
  * github画面でsshKEY設定
    * 個人設定画面（画面右上のアイコン） -> settings
    * SSH and GPG keys選択
    * SSHタブで「New ssh key」
    * 任意の名前をつけて、key貼り付けエリアに、上記コマンドでクリップボードにコピーされたkey値を貼り付け
    * 対象のリポジトリに移動
    * code-> **sshタブ** ->表示されているURLをコピー
  * IDE
    * リポジトリの複製
    * 複製の際、問われるgithubURLに先ほどのURLを貼り付け
* 参考サイト
  * [GitHubでssh接続する手順](https://qiita.com/shizuma/items/2b2f873a0034839e47ce)
