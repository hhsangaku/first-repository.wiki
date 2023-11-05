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

### ・dockerコンテナからファイルでsqlを実行する方法(Ubuntu上で実施)
```docker file
-- 1.サービス名の確認(docker-compose.ymlに記載のサービス名)
docker compose ps --services

-- 2.appコンテナの中に移動（ログイン）
docker compose exec [サービス名] /bin/bash

-- 3.MySQL接続&sql実行
mysql -h db -u book_log -D book_log -p < text_file[自分の居る場所を起点にファイルを指定する]

-- 4.bin/bash移動後にMysqlに接続する方法
mysql -h db -u book_log -D book_log -p
``` 
