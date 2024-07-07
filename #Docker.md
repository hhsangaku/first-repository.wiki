### ・Dockerfileの作り方
1.ベースイメージを決める  
 ⇒ベースイメージが決まったら一度イメージを作成する

2.ベースイメージの作成時[dokcer image build の時]に実行したいコマンドを、コンテナの中に入って実行してテストを行う  
 ⇒問題なければDockerfileに追記する
```Dockerfile
# イメージ作成時に実行するコマンドの記述方法
# RUNコマンドを使用する度にimageファイルにレイヤーが作成されるため、なるべく"\"と"&&"を使ってコマンドをつなげて記載する
RUN apt update \
    && apt install apache2
```

3.コンテナ実行時[docker container run の時]に実行したいコマンドを、コンテナの中に入って実行してテストを行う  
 ⇒問題なければDockerfileに追記する
```Dockerfile
# コンテナ起動時に実行するコマンドの記述方法[exec記法...json形式]
CMD ["cmd1", "cmd2", "cmd3"]
```
***

### ・Dockerコマンド（イメージ。コンテナ作成）
```Linux
# 1.イメージ作成 
# 引数は小文字で記載する
# Dockerfileは、docker image build -t [名前空間/イメージ名:タグ .(カレントディレクトリ内のDockerfile)]でイメージを作成する場合、DockerFileだとファイルが見つからない（大文字小文字を区別する）
# Dockerfileのパスを指定したい場合は、-f オプションを使用する
docker image build -t [nameSpace/tagName]:[version] .<ビルドコンテキスト（指定したフォルダ以下のファイルをイメージビルド時に使用する）>

# 2.コンテナ作成&起動

# -it(プロセスを起動し続ける), -d(バックグラウンド)
# コンテナ内でbashを使用したいときなどに、コンテナのプロセスを終了させないように、-itオプションを使用する⇒（RootProcessがシェルのケース）
docker container run -d -it --name deb_apache -p 8080:80 practice/debian_apache

# コンテナ内のプロセスを勝手に終了しないようになっているケース（RootProcessがシェル以外のケース）では、-itは不要
docker container run -d --name deb_apache -p 8080:80 practice/debian_apache
```

***
### ・Dockerコマンド（COPY）
```Dockerfile
FROM ubuntu:22.04
RUN apt update && apt install -y apache2

# コンテナの中にローカル環境で作成したファイルをコピーする
# コンテナの中で作成していくと、コンテナ削除時にデータが消えてしまうため、ファイル作成はローカルで行う
# COPY <コピー元(Dockerfile配置先がカレントディレクトリ）> <コピー先(Dockerコンテナの中)>
COPY index.html /var/www/html/

CMD ["apachectl", "-D", "FOREGROUND"]
```

***
### ・Dockerコマンド（ENV）
```Dockerfile
# ENV key=value
# 記述場所；大体上の場所で書くことが多い（使い回す事が多いため）
# keyは、$key で使用する
# コンテナ内で値を使い回すこともできる⇒ARGとの違い
ENV APACHE_CONFDIR=/etc/apache2 # 環境変数の作成
ENV APACHE_ENVVARS=$APACHE_CONFDIR/envvars # 環境変数の使用
```

***
### ・Dockerコマンド（WORKDIR）
```Dockerfile
# WORKDIR <ディレクトリのパス>
# WORKDIR /app
# コマンドを実行する作業ディレクトリを指定する事で、以降のコマンド実行時に作業ディレクトリの指定を省略できる
WORKDIR /var/www/html
```

***
### ・Dockerコマンド（CMDとENTRYPOINTの違い）
```Dockerfile
# 1.コマンドの意味
# CMD：docker container runの時にデフォルトで実行したいコマンド
# ENTRYPOINT：docker container runの時に必ず実行したいコマンド
#
# 2.コマンド上書き時の動作の違い（docker container runの時に引数を渡したときの違い）
# CMD ⇒ オーバーライド(コマンド自体を上書き)
# ENTRYPOINT ⇒ オーバーロード（コマンド自体はDockerfileに記載した物が実行されるが、コマンドに渡す引数を上書きする）
# ENTRYPOINT と CMD が両方書いてある時 ⇒ ENTRYPOINTに記載しているコマンドのオプションとして、CMDの内容を使用する
#
# 3. 記載方法は同じ
# ENTRYPOINT [ "executable" ] / CMD [ "executable" ]
```

***
### ・Dockerコマンド（コンテナ毎のログの見方）
```Dockerfile
# -fオプション（ログ出力を表示し続ける）
docker logs -f ＜コンテナ名＞

# アクセスログを確認したいとき
docker logs ＜コンテナ名＞ -f 2>/dev/null

# エラーログを確認したいとき
docker logs ＜コンテナ名＞ -f 1>/dev/null
```

***
### ・Dockerfile作成のベストプラクティス
1. ビルドコンテキストを使用する（2.と関連、イメージビルド時は、ビルドコンテキスト以下のファイルを圧縮してdockerDemonへ転送する為、量が多いほどビルドに時間がかかる）
2. .dockerignoreファイルを使う（不要なファイルをイメージビルド時に含めない）
3. コンテナ毎に１つのプロセスだけを使用して、再利用性を高める
4. イメージサイズをできるだけ小さくする（無駄なライブラリをインストールしない。 ※Alpine Linuxなどを安易に使用すれば良いという訳ではない）
***

***
### ・docker composeコマンド
```Dockerfile
# イメージ作成＆コンテナ作成＆コンテナ起動
# 既存のイメージがある場合は、コンテナ作成＆起動のみ
docker compose up [-d：バックグラウンド] [--build：イメージをビルドし直す]

# コンテナ確認
docker compose ps [-a]

# ログ確認
docker compose logs [webサービス名]

# コンテナ起動する＆指定したコマンドを１回だけ実行する
docker compose run [webサービス名] [コマンド]

# 起動中コンテナでコマンドを実行する
docker compose exec [サービス名] [コマンド]

# コンテナ停止＆コンテナ削除
docker compose down

# noneイメージ一括削除
docker rmi $(docker images -f "dangling=true" -q)

```
***

### ・docker-compose.ymlの書き方
```docker-compose.yml
# docker-compos.yml ファイルの記述方法【書式】がバージョンに因って変わるため、指定を行う.
version: "3"

# services name.
services:
  web:
    # build context.
    build: .
    ports:
      - "5000:5000"
    environment:
      FLASK_ENV: development
    # mount [hostDir]:[DockerContainerDir - WorkDirを指定する事が多い？？]
    volumes:
      - .:/code
  # Dockerfileに記述せずに、直接イメージ作成用のコマンドを記述することも可能
  redis:
    image: "redis:alpine"
```
***
