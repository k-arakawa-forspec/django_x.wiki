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
> select * from accounts_user;
```

