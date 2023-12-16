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

### ・mysqli_*関数まとめ
```PHP
//mysqli_query:DB上でクエリを実行する --->成功したらmysqli_result オブジェクトを返す(※mysqli_resultには大量のデータを返されるため、使用後はメモリ解放が必要)
$link = mysqli_connect('db', 'book_log', 'pass', 'book_log');
$mysqli_result = mysqli_query($link, string $query);

//mysqli_fetch_assoc($results)：クエリ実行結果の行を、連想配列で取得する（大体決まった書き方）
while ($row = mysqli_fetch_assoc($results)) {
    echo $row[headerName];
}

//メモリ解放 ---> mysqli_free_resultは大量のデータを保持する場合がある為、使用後はメモリ解放を行う
mysqli_free_result($mysqli_result);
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