### コマンドプロンプトの文字をクリアする方法
```Linux
ショートカットキー： ctrl + L
コマンド：clear
```

### Dockerコンテナをログアウトせずに抜ける方法（デタッチ）
```Linux
root@d86721ceb5d5:/var/www/html/tmp# [ctrl + P]を押した後[ctrl Q]
root@d86721ceb5d5:/var/www/html/tmp# read escape sequence    //// コンテナからの『デタッチ』に成功
```

### ファイル・フォルダ削除する
```shell
#フォルダごとファイルを削除
rm -r ディレクトリ名

#ファイル削除
rm ファイル名

#フォルダのみ削除（ファイル・サブディレクトリがある場合、エラー）
rmdir ディレクトリ名
```
