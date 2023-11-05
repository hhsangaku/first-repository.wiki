### ・データベースに接続する方法、データベース接続
```PHP
////mysqli_connect('hostName', 'userName', 'password', 'dbName');
$link = mysqli_connect('db', 'book_log', 'pass', 'book_log');

if (!$link) {
    echo 'Error:データベースに接続できませんでした' . PHP_EOL;
    echo 'Debbuging error:' . mysqli_connect_error() . PHP_EOL;
    exit;
} else {
    echo 'データベースに接続できました' . PHP_EOL;
}

////データベースを切断する
mysqli_close($link);
echo 'データベースとの接続を切断しました' . PHP_EOL;

```