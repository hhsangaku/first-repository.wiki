### insert文の書き方(Mysql)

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