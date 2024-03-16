### ・Dockerfileの作り方
1.ベースイメージを決める  
 ⇒ベースイメージが決まったら一度イメージを作成する

2.ベースイメージの作成時[dokcer image build の時]に実行したいコマンドを、コンテナの中に入って実行してテストを行う  
 ⇒問題なければDockerfileに追記する

3.コンテナ実行時[docker container run の時]に実行したいコマンドを、コンテナの中に入って実行してテストを行う  
 ⇒問題なければDockerfileに追記する

**※注意点**  
 Dockerfileは、docker image build -t [名前空間/イメージ名:タグ .(カレントディレクトリ内のDockerfile)]でイメージを作成する場合、DockerFileだとファイルが見つからない（大文字小文字を区別する）

***

### ・Dockerコマンド（イメージ。コンテナ作成）
```docker
# 1. イメージ作成 
# 引数は小文字で記載する
docker image build -t [nameSpace/tagName]:[version] .<Dockerfile Location & FileName>
```

***