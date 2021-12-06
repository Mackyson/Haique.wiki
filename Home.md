## Redisで持つデータ
|               key               |           value          |    type   |                                     備考                                     |
|:-------------------------------:|:------------------------:|:---------:|:----------------------------------------------------------------------------:|
|            {name}:pw            |        {password}        |   string  |                            nameは一意な必要がある                            |
|          {name}:user_id         |         {user_id}        |   int64   |                                                                              |
|   {session_id}:linked_user_id   |         {user_id}        |   int64   |                                                                              |
|      user_id:{user_id}:name     |          {name}          |   string  | ユーザ情報は全部user_idで紐付ける （クソ長い名前でメモリ圧迫されるのを阻止） |
|  user_id:{user_id}:subscription |      set[{user_id}]      |  [int64]  |                                                                              |
| user_id:{user_id}:subscribed_by |      set[{user_id}]      |  [int64]  |                           被フォローのデータも持つ                           |
| user_id:{user_id}:haiku_id_list |     list({haiku_id})     |  [int64]  |                 setではなくlistの方がページングがしやすいはず                |
|   haiku_id:{haiku_id}:content   |         list({first},{second},{third},{author_name})         |  [string] |                                                   |
|  haiku_id:{haiku_id}:author_id  |         {user_id}        |   int64   |                                                                              |
|    haiku_id:{haiku_id}:likes    |             0            |  integer  |                当面は未実装（フロントエンド側の実装がダルい）                |
|  haiku_id:{haiku_id}:created_at |       {created_at}       |   int64   |                                   unixtime                                   |
|                                 |                          |           |                                                                              |
|       global:next_user_id       |         {user_id}        |   int64   |                                                                              |
|       global:next_haiku_id      |        {haiku_id}        |   int64   |                                                                              |
|     global:top_haiku_id_list    |     list({haiku_id})     | [integer] |                             最新の30件のみを保持                             |

これは全然WIP。ドシドシ追加する。

## haikuについて
haikuはその5,7,5+作者名をfirst,second,third,author_nameとして保持するが、4つのKVペアを用意してアクセスを無意味に増やしまくるのはどう考えてもアホなので、空白区切りでまとめて保持する。そのため、5,7,5,作者名の部分は空白を含まないようにバリデーションする予定。  
### 追記
リストに対する操作Lpushは複数引数をとれる上に、rangeで一括取得もできる。つまりlistで持てば全然空白バリデーションとか不要！