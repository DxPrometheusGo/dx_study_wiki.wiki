# Node.jsをインストール
  * [Node.jsとは](https://eng-entrance.com/what-is-nodejs)
  * なぜ必要？
    * npmを用いて、vue.jsに必要な依存関係を一括でインストールするため
    * [参考](https://techacademy.jp/magazine/16105)
  * インストール
    * [ここから落とす](https://nodejs.org/ja/)
    * 落としたバージョン：14.6.1（2021年4月時点の最新推奨版）
    * インストール時設定：すべてデフォルト
  * 確認
    * コマンドプロンプトで「`npm --version`」を入力して確認
      * 正しくインストールされていればバージョン情報が出る
# npmを用いて、vue CLIをインストール
  * コマンドプロンプトで「`npm install -g @vue/cli`」を入力
  * コマンドプロンプトで「`vue --version`」を入力して、「@vue/cli<バージョン名>」が表示されることを確認