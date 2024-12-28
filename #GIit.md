### Gitの初期設定
→ git bashで実施
```git
# ユーザを指定（githubとユーザ名は合わせる）
$ git config --global user.name ****

# メアドの指定
$ git config --global user.email ****@****

# notepaddをgitで使用するエディタに設定（-multiInst：新しいウィンドウでインスタンスを開きます。-notabbar：タブバーを非表示にします。-nosession：前回のセッションを復元しないで起動します。-noPlugin：プラグインを読み込まずに起動します。）
# Git とのテキストエディタの関連付け<https://docs.github.com/ja/get-started/getting-started-with-git/associating-text-editors-with-git>
$ git config --global core.editor "'D:\ProgramData\NotePad++\notepad++.exe' -multiInst -notabbar -nosession -noPlugin"

# マージする時にファストフォワードされないようにする
$ git config --global merge.ff false

# プルの挙動をリベース型にする
$ git config --global pull.rebase merges

# 設定を一覧表示する
$ git config --list
```

# ローカル作業関連
```git
# ローカルリポジトリ作成
git init
```
