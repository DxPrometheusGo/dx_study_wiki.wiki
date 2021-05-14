## 一番簡単なやり方
* VsCodeでコマンドキック
  * `npm run build' でビルド実行
  * プロジェクトフォルダ直下に`dist`のフォルダができる。これがbuild結果
    * 一応、、作成されたindex.htmlが指しているjsの場所が`js/hogehoge.js`になっていた。もしかしたらこれでも動くかもしれないけど、念のため`./js/hogehoge`に手修正した

* S3の設定＋上記distの構成をUp
  * このサイト参照 -> [AWS S3でSPAをサクッと作成する](https://qiita.com/kiyokiyo_kzsby/items/77bdb81a1ce1852b30ca)


