# SQLite

## ログイン
```
$ sqlite3 db.sqlite3 
```

### Sample
```
~/djangox$ sqlite3 db.sqlite3 
SQLite version 3.43.2 2023-10-10 12:14:04
Enter ".help" for usage hints.
sqlite> 
```

## 終了
```
> .exit
```

## テーブル一覧
```
> .tables
```

### Sample
```
sqlite> .tables
accounts_user                   django_admin_log              
accounts_user_groups            django_content_type           
accounts_user_user_permissions  django_migrations             
auth_group                      django_session                
auth_group_permissions          posts_post                    
auth_permission
```

## DESC
```
> .schema [テーブル名]
```

### Sample
```
sqlite> .schema posts_post
CREATE TABLE IF NOT EXISTS "posts_post" ("id" integer NOT NULL PRIMARY KEY AUTOINCREMENT, "content" varchar(255) NOT NULL, "created_at" datetime NOT NULL, "updated_at" datetime NOT NULL, "user_id" bigint NOT NULL REFERENCES "accounts_user" ("id") DEFERRABLE INITIALLY DEFERRED);
CREATE INDEX "posts_post_user_id_a4f40dc7" ON "posts_post" ("user_id");
```

## SQL
セミコロン忘れずに。

### Sample
```
sqlite> select * from posts_post;
1|テスト
です|2024-05-29 16:00:01.314387|2024-05-29 16:00:01.314451|2
2|Django実装なう|2024-05-31 15:48:05.712864|2024-05-31 15:48:05.712897|2
```

## .headers, .mode
sqlite3のデフォルトのselectだと結果セットにカラム名が表示されず  
列も揃っておらず視認しづらいが、指定をすれば多少マシになる。

.headers on
```
sqlite> .headers on
sqlite> select * from posts_post;
id|content|created_at|updated_at|user_id
1|テスト
です|2024-05-29 16:00:01.314387|2024-05-29 16:00:01.314451|2
2|Django実装なう|2024-05-31 15:48:05.712864|2024-05-31 15:48:05.712897|2
```

.mode column
```
sqlite> .mode column 
sqlite> select * from posts_post;
id  content            created_at                  updated_at                  user_id
--  -----------------  --------------------------  --------------------------  -------
1   テスト                2024-05-29 16:00:01.314387  2024-05-29 16:00:01.314451  2      
    です                                                                                

2   Django実装なう         2024-05-31 15:48:05.712864  2024-05-31 15:48:05.712897  2      
```

これらはsqlite3のログインセッション内でしか有効でない。

常に設定を有効化したい場合は `~/.sqliterc` に記述する。

```
# Shellウィンドウ内（sqlite3にログインしていない状態）で実行
$ echo -e ".mode column\n.headers on" > ~/.sqliterc
```

### Sample
```
~/djangox$ echo -e ".mode column\n.headers on" > ~/.sqliterc

~/djangox$ cat ~/.sqliterc 
.mode column
.headers on

~/djangox$ sqlite3 db.sqlite3 
-- Loading resources from /home/runner/.sqliterc
SQLite version 3.43.2 2023-10-10 12:14:04
Enter ".help" for usage hints.

sqlite> .show
        echo: off
         eqp: off
     explain: auto
     headers: on
        mode: column --wrap 60 --wordwrap off --noquote
   nullvalue: ""
      output: stdout
colseparator: "|"
rowseparator: "\n"
       stats: off
       width: 
    filename: db.sqlite3
```
