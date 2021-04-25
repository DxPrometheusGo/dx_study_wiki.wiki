# いったん参考サイト上のやつで実装してみる
  * リポジトリは第1段階で作成したやつを流用
  * [Django REST frameworkによるWebサービス開発](https://startappdevfrom35.com/djangorestframeworkwebservicedevprepare/)をやってみた
  * postgreSQL ユーザー情報  

| 項目 | 内容 | コマンド |
| :-------------: | :-------------: | :------------- |
| ユーザー | pythonapiuser | `CREATE USER pythonapiuser WITH PASSWORD 'apipassword';` |
| DB | api_test_database | `CREATE DATABASE api_test_database;` |

  * djangoFrameWork導入に関する設定
    * サイト記載の方法では実施できず（Python3.9だからか？）
    * [ここ}(https://udemy.benesse.co.jp/development/python-work/django-rest-framework.html)を参照した。