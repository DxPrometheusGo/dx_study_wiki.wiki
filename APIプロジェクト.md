# gitリポジトリ
* 接続情報
```
https://github.com/DxPrometheusGo/dx-ess-api
```
```
https://github.com/DxPrometheusGo/dx-ess-api.git
```

* コラボレーター
```
田中
奥田
柳楽
宇野
平塚
渡辺
```

# セキュリティ(SpringSecurity導入)について
- 認証認可基盤および、セキュリティ強化を目的とし、SpringSecurityを導入した

## 導入の背景
以下課題を含んでいる状態であるため、学習もかねてSpringSecurityの導入を決めた
- 先行で開発していた、DXスキルサイトにおける認証方式は[ここ](https://github.com/DxPrometheusGo/dx_study_wiki/wiki/%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E8%AA%8D%E8%A8%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)に記載のとおり、自前で構築していた
- 認証面においては、個人の識別が可能なものの、認可に関しては実現できていなかった
- ユーザー単位に発行されるtokenは固定値となっており、流出するとなりすましが可能な状態であった
- パスワードがDBに平文で保存されている状態であった
- 自前での構築のため、思わぬバックドアが含んでいる可能性があった  


## 導入方法
[サイト](https://qiita.com/rubytomato@github/items/6c6318c948398fa62275#%E3%83%87%E3%83%A2%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A6%81%E4%BB%B6)を参考に構築した

## 課題
SpringSecurityのConfig.javaは「WebSecurityConfigurerAdapter.java」を継承するように作っている  
しかし、現在のJavaのバージョンではWebSecurityConfigurerAdapterは非推奨となっている  
最新のバージョンでの実装方式に変更する方がよい