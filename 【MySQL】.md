### ・DB・テーブル接続(Docker⇒PG)
```MySQL
-- DB・テーブル接続(Docker⇒PGから)
docker compose exec app mysql -h db -u book_log -D book_log -p;
```

### ・テーブル作成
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

### ・レコード挿入 - insert文の書き方
```MySQL
--insert
 insert into tb_book_log (
  title
  ,author
  ,reading_status
  ,assessment
  ,remark
 )
 values (
  "我が輩は猫である"
  ,"夏目漱石"
  ,"読んでる"
  ,5
  ,"名前はまだ無いらしい..."
 );
```
### ・テーブル削除
```MySQL
-- ・テーブル削除
drop table if exists company;
```

### ・テーブル一覧
```MySQL
-- テーブル一覧
SHOW TABLES;
```

### ・カラム一覧
```MySQL
-- 列一覧
SHOW COLUMNS FROM company;
```
