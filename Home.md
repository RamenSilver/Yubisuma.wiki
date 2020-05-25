# ToDo

#データベース構造
```
      lead : {
        index : 0, //親のインデックス
        thumbs : 0,　//親の予想の指の数
        win_lose : 0 //予想あたり(1)かはずれか(2)
      },
      total_hands : 0, //ルーム内で残っている腕の総数
      host : values.username, //部屋のホスト名
      round : 0, //ゲームのラウンド数
      table_state : "waiting", //プレイ中か待機中か
      users : [{
        username : values.username,
        cur_hands_up: -1, //ラウンド毎のあげた指の数
        hands : 0, //残っている腕の数
        iconSrc : iconSrc //iconのソース
      }]
```
## 必要な素材
* いっせのせの掛け声
