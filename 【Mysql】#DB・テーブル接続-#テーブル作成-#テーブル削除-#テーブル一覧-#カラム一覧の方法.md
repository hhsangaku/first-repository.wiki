```MySQL
-- DB・テーブル接続(Docker⇒PGから)
docker compose exec app mysql -h db -u book_log -D book_log -p;
```

```MySQL
-- テーブル作成  
create table company (
  id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255),
  establish_date DATE,
  founder VARCHAR(255),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) DEFAULT CHARACTER SET=utf8mb4;
```

```MySQL
-- テーブル削除
drop table company;
```
```MySQL
-- テーブル一覧
SHOW TABLES;
```
```MySQL
-- 列一覧
SHOW COLUMNS FROM company;
```
