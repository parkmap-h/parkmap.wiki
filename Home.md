# パークマップ

[パークマップ](http://parkmap.eiel.info/)は目的地から近くて安い駐車場をみつけることができます。
[パークマップ](http://parkmap.eiel.info/)は有志によって情報を収集し、有志によってアプリケーションを開発しています。

## 情報収集を手伝いたい人へ

パークマップでは、駐車場の情報を写真で送っていただいています。
[パークマップのアプリケーション](http://parkmap.eiel.info/map/)を使って情報が登録のない写真をみつけたら、[投稿フォーム](http://parkmap.eiel.info/posts/new)より写真を投稿していただいています。

## 料金情報の登録

料金情報の登録は現在開発者向けにしか提供できていません。

料金情報JSON サンプル
```
{
  "type":"times",
  "times":[
    {
       "type":"basic",
       "start":{"hour":7,"min":0},
       "end":{"hour":22,"min":0},
       "per_minute":30,
       "fee":180,
       "max":1200
    },
    {
       "type":"basic",
       "start":{"hour":22,"min":0},
       "end":{"hour":7,"min":0},
       "per_minute":30,
       "fee":180,
       "max":1200
    }
  ]
}
```

## リンク

* [すごい広島](http://great-h.github.io/)
* [ヒロハタ](http://hiro-hata.com/)
* [MOVIN'ON](http://coworking-hiroshima.com/)
* [Shakehands](http://www.shakehands.jp/)
* [port.inc](http://www.port-inc.jp/)