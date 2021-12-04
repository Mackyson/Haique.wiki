## Redisで持つデータ
|               key               |           value          |
|:-------------------------------:|:------------------------:|
|            {name}:pw            |        {password}        |
|          {name}:user_id         |         {user_id}        |
|   {session_id}:linked_user_id   |         {user_id}        |
|      user_id:{user_id}:name     |          {name}          |
| user_id:{user_id}:haiku_id_list |      set({haiku_id})     |
|   haiku_id:{haiku_id}:content   | {first} {second} {third} |
|  haiku_id:{haiku_id}:author_id  |         {user_id}        |

これは全然WIP。ドシドシ追加する。

## haikuについて
haikuはその5,7,5をfirst,second,thirdとして保持するが、3つのKVペアを用意してアクセスを無意味に増やしまくるのはどう考えてもアホなので、空白区切りでまとめて保持する。そのため、5,7,5の部分は空白を含まないようにバリデーションする予定。  
