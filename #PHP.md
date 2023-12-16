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

### ・配列の中に特定の文字を含むかどうかを判定する方法
[[https://www.php.net/manual/ja/function.in-array.php](https://www.php.net/manual/ja/function.in-array.php)]
```PHP
/**
 * haystack（配列） 内から needle（文字列） を検索します。 strict が設定されていない限りは型の比較は行いません。
 * in_array(mixed $needle, array $haystack, bool $strict = false): bool
 */
if (!in_array($review['status'], ['未読', '読んでる', '読了'], true)) {
        $errors['status'] = '読書状況は選択項目の中から選んで入力してください。';
    }
```