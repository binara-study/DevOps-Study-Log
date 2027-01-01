# Docker学習ログ

## Dockerとは
- **目的**
  - コンテナで分離させることでアプリの動作環境を整える　→　「同僚のPCでは動かない」「本番環境で動かない」「関係なさそうなシステムアップグレード後にアプリが止まる」「ソフトウェアインストールしたのに動かない」などの環境要因の問題を解決　（依存関係やOS、パッケージ、パーミッション、サービス、設定ファイルなど）
  - 各コンテナには独自のファイルシステムがあり、アプリや依存関係、パッケージ等が入っている
  - カーネルの分離機能でカーネルレベルから分離（カーネルを共有していることでカーネルがコンテナごとにプロセスを分けてくれる）　特別な権限が無ければ互いに影響与えられない
  - VMと似ているけどdockerではホストのカーネルをみんなで共有してプロセスを分けているだけなので軽くなっている（ホストLinuxのでカーネルより上だけを分ける　ライブラリ、ファイルなど環境）　VMでは仮想のハードウェア上に新たにOSを立ち上げるので重い（メモリもカーネルも完全に分ける）

- **コンテナとイメージ**
  - イメージ：コンテナのテンプレート（ファイルシステムやアプリ、ユーザー、環境変数、起動時コマンドなどが格納されている）
  - コンテナ：イメージに従って実際に実行されるプロセスのグループ
  - `docker image ls`でイメージの一覧表示
  - `docker ps`で実行中のコンテナの一覧表示
    - `-a`で停止中含めて確認可能
   
- **pythonイメージ**
  - pythonイメージはデフォルトで1G以上と大きくなっている　理由：フル機能のDebianインストールを前提としているから
  - `slim`タグをつけるとよりシンプルで軽いDebianをベースにしている　約1/10
  - さらに小さくするなら `alpine`タグを使う　さらに半分
  - `slim`はdebianならデフォルトよりおすすめできるが、alpineはbashが無い、aptではなくapkなどdebianと大きく変わってくる
- デバッグ
  - logsでログを調べる
  - GUIのExecタブや`docker exec -it <コンテナIDか名前> <シェル>` を開いた後の対話モードでコマンド履歴を見る
    
- **永続ストレージ**
  - `docker run` は毎回、イメージから新しいコンテナを作る
  - → 前のコンテナで書いたファイルは、新しいコンテナからは見えない
- 書いたデータは、そのコンテナの中にだけ保存される
  - `docker stop` → `docker start`：同じコンテナを再開するので残る
  - `docker rm`（`--rm` 付きなら停止時）：コンテナと一緒に消える
- データを残したいとき（DBなど）は、ボリュームをマウントする
  - ボリューム = コンテナの外にあるデータの置き場所（ホスト上に置く）
  - コンテナを消しても残り、新しいコンテナにつなげば続きから使える
  - 指定方法は `-v ボリューム名:コンテナ内のパス`か`--mount`
- **マウントのタイプ**
  - Volume: dockerデーモンが管理する場所にある　`mydata`みたいに名前だけで指定
  - `docker run -v <ボリューム名>:<コンテナ内の絶対パス> <イメージ>`
  - Bind-mounts:　ホスト上のローカルファイルやディレクトリで管理される　`./mydata`のようにパスで指定
    - この場合、保存場所はdockerが勝手に作ってくれるが、所有者が root になりやすい,打ち間違いに気づけないなどリスクがあるので自分で作るとよい
    - `docker run -v <ホストのパス>:<コンテナ内の絶対パス> <イメージ>`
  - Tempfs mounts:
  - `Volume` と `Bind`どちらが良いか
    - ローカルでの開発：バインドマウント　
      - 理由：ホスト上にあるのでマッピングしやすい　独自のイメージ構築や変更時の再構築が必要ない
      - 一方コンテナにホストのディレクトリに直接アクセスする権限を与える危険性も伴う　`:ro`で読み取り専用にすることで軽減は可能
      - ファイルの所有者をrootに変えてしまう可能性もある
    - 本番環境：ボリューム
      - 理由：ホストのファイルに触らないですむ　ホストのフォルダ構成に左右されない　Dockerが管理しているから保存先を　EFS や NFS などのような外部にもできる
      - Bindだと保存場所はホストのフォルダに限られるのでEC2ならそのEC2のフォルダにしか置けない　Volumeだとdockerが置き場所を管理できるので、ドライバ次第ではクラウド場にも置ける
      - DBのデータは人が直接読む形式ではないので、開発中でもボリュームが便利

- **カスタムイメージ**
  - docker に載せたいアプリのディレクトリに `Dockerfile` を置く
  - `Dockerfile` にイメージの土台（nginxなど）を FROM で取得して置く　例：`FROM nginx:1.27.0`
  - イメージの中に置きたいファイルなどを `COPY` で置いたり、ビルド時に実行したいコマンドを `RUN` の後に記述することなどで詳細な設定を行う
  - `docker build -t イメージ名 載せたいdir`でイメージをビルドする
  - `docker run イメージ名 or ID`でイメージから起動する

- **レイヤー**
  - イメージの差分のようなもの
  - FROM で取ってきた土台に対して COPY ADD RUN など変更を加えた差分がレイヤ
  - FROM の土台も、何枚ものレイヤーの重なりで、1枚ずつ分かれたまま手元に取ってあるのでそこに差分のレイヤを重ねるだけで終わる
  - 土台はトランプの山　例えば nginx っていう山があれば　その山の上にカードを命令ごとに１枚ずつ足す感じ
  - 逆にトランプの山のカードを崩して元に戻すことはできない　追加した文を Dockerfile から消す必要がある
  - 山は使いまわすことが出来るので、nginx を土台にしたイメージを3つ作っても、nginx の部分は1つ分しかディスクを使わない
  - Dockerfile を1行変えたら、その行から上だけ作り直して、下はそのまま使える。
  - ビルドの流れとして、山をコピーしてそこに重ねるのではなく、共有部分として存在し、そこにレイヤを重ねる　だから一から作り直す必要もないし、場所も取らない
  - キャッシュ（ビルド時のレイヤの扱い）
    - build でレイヤーを作るときに、前回作ったレイヤーをそのまま使い回す仕組み
      - 命令もファイルも前回と同じ → 作らずに使い回す
      - 違う → そこから新しく作り直す
    - 変わりにくいものを先に書く（山の下のほうに置く）
      - 例：`requirements.txt` のコピー → `pip install` → アプリのコードのコピー
      - 理由：コードはよく変えるが、ライブラリはたまにしか変えない　コードを先に書くと、1行直すだけで時間のかかる `pip install` までやり直しになる
    - Dockerfile を1行変えたら、その行以降（下の行）は全部作り直し　それより前の行はそのまま使える
      - `FROM` を変更 → `FROM` `RUN` `COPY` 全部やり直し
      - `RUN` を変更 → `RUN` と `COPY` をやり直し
      - `COPY` を変更 → `COPY` だけやり直し
    - `COPY` は、Dockerfile が同じでもコピー元のファイルが変われば作り直される
    - `RUN apt-get install` などは、命令が同じだと古い結果が使われ続けることがある
      - → `docker build --no-cache` でキャッシュを使わずに作り直せる
- 削除の注意
  - `RUN rm` で消しても「消した」というレイヤーが増えるだけで、下のレイヤーには残っている（Git の履歴と同じ）
  - → パスワードや `.env` は、あとで消すつもりでもイメージに入れない

- **マルチステージビルド**
  - 構築に使用するコマンドと実行に使用するコマンドを分ける 
  - 目的：ビルドのときだけ必要なものを、完成したイメージに残さない
    - イメージが小さくなる
    - 本番にビルド用の道具（Cコンパイラなど）がないので、攻撃される入口が減る
    - バックエンドの Dockerfile なら requirement.txt のようにイメージの構築時にのみ必要でずっと保持しておく必要のないものを使い切りにできる
    - キャッシュによる容量への負荷やCコンパイラによるリスクなどを防げる
    - マシンにビルドツールがあるとマシン内で何かをビルドされる可能性がある

  - 仕組み
  - `FROM` を複数書いて、段（ステージ）を分ける　`AS` で名前を付ける
    - builder：必要な部品を作る段
    - runner：部品だけ受け取って動かす段（まっさらな土台から始まる）
  - `COPY --from=builder ...`：手元のフォルダではなく、前の段からコピーする

- **compose**
  - 複数のコンテナがあるとき、それを全て素手で起動するのは面倒
  - それぞれに開くポートや環境変数、ボリュームがあり、その指定までする必要がある
  - `Dockerfile`は個々のコンポーネント（部品≒１コンテナ）のためのもので、↑ を解決できない
  - 普通アプリはフロントエンド、バックエンド、DB、キャッシュ、LB、キューなど複数のコンポーネントで出来上がっているから
  - ↑ を解決するのが `Docker Compose`
    - `Docker Compose`
      - YAMLファイル `docker-compose.yml` をプロジェクトのルートに置く
      - ファイルの書き方は↓　`## docker-compose.yml`に
  - コマンド
    - `docker compose build`でビルド 
    - `docker compose up`で起動
    - `docker compose start`で停止中のコンテナを起動
    - `Ctrl+C` or `docker compose stop`：止めるだけ　コンテナは残る
    - `docker compose down`：止めて、コンテナと専用ネットワークも削除する
      - イメージと名前付きボリュームは残る
      - `-v` を付けるとボリュームも消える（DBのデータが消えるので注意）
  - `compose`はアプリにつき一つ
  - `.env`ファイルの読み込み
    - `image`と同じネストに`env_file: .envのパス`を指定
- **その他**
  - コンテナからホストに接続する方法
    - localhost: host.docker.internal
 
## Dockerfile
### 命令
```
| 命令 | 効果 | 例 |
|---|---|---|
| `FROM` | 土台にするイメージを選ぶ | `FROM python:3.12-slim` |
| `WORKDIR` | イメージの中の作業フォルダを決める（`cd` に近い　なければ自動で作られる） | `WORKDIR /app` |
| `COPY` | 手元のファイルをイメージの中に入れる | `COPY src/mysite/ mysite` |
| `RUN` | build のときに、イメージの中でコマンドを実行する | `RUN pip install -r requirements.txt` |
| `EXPOSE` | 使うポートのメモ（実際には開かない） | `EXPOSE 8000` |
| `CMD` | コンテナを起動したときに動くコマンド | `CMD ["uvicorn", "mysite.main:app"]` |

```

## docker-compose.yml
### 形式
```yaml
services:
  <サービス名>:
    image: <イメージ名>
    container_name: <コンテナ名>
    pull_policy: never
    build:
      context: <ビルドの基準にするフォルダ>
      dockerfile: <Dockerfileの名前>
      target: <使う段の名前>
    ports:
      - "<ホスト>:<コンテナ>"
    env_file:
      - ./backend/.env
```

### 項目
| 項目 | 意味 | 必要か |
|---|---|---|
| `services` | この下にコンポーネントを並べる | 必須 |
| `<サービス名>` | `backend` `frontend` など、自分で決める名前 | 必須 |
| `image` | ビルドしてできるイメージの名前 | 省略可 |
| `container_name` | コンテナの名前 | 省略可 |
| `pull_policy: never` | Docker Hub から同じ名前のイメージを取ってこない | 省略可 |
| `context` | `docker build` の最後の `.` にあたる　yml の場所から見た位置で書く | 自分でビルドするなら必須 |
| `dockerfile` | 省略すると `Dockerfile` を使う | 省略可 |
| `target` | マルチステージの段　省略すると最後の段 | 省略可 |
| `ports` | `docker run -p` と同じ | 外からつなぐなら必要 |

## DB
### composeに足す流れ
composeに DB のサービスを書く（公式イメージなので Dockerfile も build も不要）
　↓
ボリュームを作り、DB の保存場所にマウントする（コンテナを消してもデータが残る）
　↓
ユーザー名とパスワードを `.env` に書く（compose には直接書かない）
　↓
`.gitignore` に `.env` を足す（Git に載せない）
　↓
compose の `env_file` で `.env` を読み込む
　↓
バックエンドの `.env` に接続文字列を書く（ホスト名 = サービス名）
　↓
`docker compose up --build`

### 注意
- バックエンド → DB は、compose が自動で作るネットワークの中でつながり、DB はバックエンドからしか使わないので、`ports` を書かずホストに公開しない
- タグは latest 指定ではなく、バージョン指定かハッシュ指定推奨

## DBの管理画面（Mongo Express）
- ブラウザで DB の中身を見たり編集したりできる　PostgreSQL なら pgAdmin にあたる
- compose にサービスを1つ足し、`ports` で公開する（動画では `8081`）
- `.env` に、DBへの接続文字列と、管理画面用のユーザー名・パスワードを書く

## 起動の順番（depends_on）
- `depends_on`：先に起動するサービスを指定できる
- ただし、順番に頼らないコードにするのがおすすめ
  - DB につながらなければリトライする、タイムアウトを付けるなど

## イメージの公開（レジストリ）
- レジストリ：イメージの置き場所　代表は Docker Hub
- 流れ：リポジトリを作る → タグを付ける → `docker login` → `docker push`
- 1つのイメージに、タグはいくつでも付けられる
  - 例：`nginx:1.27` と `nginx:1.27.0` が同じイメージを指す
- おすすめ：フルバージョンのタグを1つだけ付け、あとから指す先を変えない

## デプロイ
- Docker はローカルの開発だけで使ってもよい
- 本番に出す方法
  - 自分のサーバーに Docker を入れて、イメージを pull して動かす
  - クラウドのコンテナサービスを使う（こちらが一般的）

## .dockerignore
- `.gitignore`のように指定のファイルを除外したいときに使う
- イメージをビルドする際に指定したファイルが組み込まれないようになる
- 名前だけの指定では、`.dockerignore`からビルドで指定したフォルダのルート直下にしか反応しない　それより下のファイルも反応させたいなら`**/ファイル名`のように指定する必要がある
- `Dockerfile`と同じところに置く
## Docker Desktop導入ログ（WSL）
- docker公式からインストーラを取得
- dockerをWindowsに対話的にインストール`Per-user installation ＋ WSL 2`を選択して現在の自分のユーザーだけに適用　管理者権限不要
``` powershell
wsl --update
```
- Docker Desktopを起動　accept → アカウント登録 skip
- ターミナルを再起動して`docker run hello-world`を実行して確認
- コンテナイメージをダウンロードするなら　`docker pull イメージ名`

## Dockerのセキュリティ
- dockerコマンドはデフォルトでroot権限で実行される（ポートやファイルシステム、ネットワーク設定にアクセスする必要があるから）

## docker練習
- `docker pull nginx`でnginxのコンテナイメージをダウンロード
- `docker run nginx`でnginxのコンテナを起動する
- docker desktop の GUI からは起動が確認できるが localhostにアクセスしても何も表示されない
  - 理由：コンテナはデフォルトではホストネットワークから隔離されているから
- `-p ホストポート：コンテナポート`で nginx が listen するポートを公開する必要がある　例：`docker run -p 80:80 nginx`
  - ポートは変更可能
- localhost に `Welcome to nginx!`が表示される
- `-d`を追加するとバックグラウンドで実行することが出来る
- `docker run -d -p 8080:80 nginx`
- `docker ps`で nginxコンテナ が実行されていることを確認できる
- `docker logs <コンテナIDか名前>`で対象コンテナのログを確認できる ID,名前はpsで確認できる
- `docker stop <コンテナIDか名前>`かGUIで停止できる
- `docker container prune`で停止中のコンテナをすべて削除できる
- 起動時に`--rm`オプションを追加することで停止時に自動で削除されるようにもできる
- 起動時に`:+タグ`を付けることで特定のバージョンを利用できる　（デフォルトはlatestタグが付いたものを選ぶ　イメージが手元にあるならpullした当時のlatestタグが付いたもの　ないならpullも同時にするので、その時のlatestタグが付いているもの）
- `docker run nginx:バージョンタグ`で指定できる
  - このタグはシンボリックリンクのようなもので注意が必要　例えば 1.27 の指定だけだと　1.27.1 か 1.27.2 どっちが起動されるか分からない　新しく pull したときにいつの間にか1.27タグの指定先が変わって別の新しいバージョンが起動されるかもしれない
    - 本番環境と開発環境で中身が変わって動かなくなってしまう可能性がある
  - → `1.27.0-bookworm`のような具体的な新しく更新されにくいタグに絞ることや、SHA-256を使ったダイジェストを使用することによる固定　で対策が出来る
    - `1.27.0-bookworm`のようなタグは更新の可能性が少しあるが　ダイジェストは固定で一切ない分セキュリティ修正は自分で行う必要がある
    - ダイジェストは `docker image ls --digests`で確認できる　Docker Hub でも確認できる
    - ダイジェストの指定方法は　`docker run nginx@sha256:<ダイジェスト>`
    - 本番ではダイジェストがおすすめ
- 環境変数の指定
  - 起動時に`-e 環境変数= `で環境変数を指定することが出来る　pythonイメージを起動するときなどに使える
- Pythonコマンド実行　`docker run --rm python:3.15-slim python -c 'f="/data.txt";open(f, "a").write("Ran!\n");print(open(f).read())'`でpython3.12のコンテナのルート直下 data.txt に Ran！と追記して表示させる
  - ↑ を実行するためにWSLのubuntuからdocker desktopにアクセスできるように設定
```
Docker Desktop の設定 → General の「Use the WSL 2 based engine」にチェック → Resources の WSL integration → Ubuntu のスイッチをオン → Apply & restart → WSL を開き直して docker version → Server の欄が出たら成功
```
  - コマンド実行結果　何回実行してもRan!が一つだけ表示される
```
docker run --rm python:3.15-slim python -c 'f="/data.txt";open(f, "a").write("Ran!\n");print(open(f).read())'
Ran!
```
  - mydataボリュームに保存するように変更 → `-v mydata:/data`を追加 
```
$ docker run -v mydata:/data --rm python:3.15-slim python -c 'f="/data/data.txt";open(f, "a").write("Ran!\n");print(open(f).read())'
Ran!
Ran!
```
  - コンテナの外にある `mydata` というボリュームを、コンテナ内の `/data` にマウントする。`/data` 以下に保存した `data.txt` はボリュームに残るので、コンテナを消しても、別のコンテナから続きを追記できる `/data` に外部で共有して保存する `mydata` というボリュームが置かれ、パスを `/data` 以下に設定することで `data.txt`が共有され、別のコンテナからも追記されるようになる
  - `Bind-mounts:`でも実行
```
mkdir mydata

docker run -v ./mydata:/data --rm python:3.15-slim python -c 'f="/data/data.txt";open(f, "a").write("Ran!\n");print(open(f).read())'
Ran!
Ran!
```
  - ホスト内の`mydata`に`data.txt`と中身が保存される

- カスタムイメージ制作
- 簡単なHTMLを乗せたNginxベースのイメージを作る
- 手順
  - `mkdir docker_study`
  - docker_study上でVSCodeを開く
  - docker拡張機能を導入　"Container Tools"
  - docker用のファイル`Dockerfile`を作り　`FROM nginx:1.27.0`で nginxイメージを土台とする
  - `docker build -t dockersite .`をdocker_study上で実行して↑のDockerfileから `dockersite`イメージをつくる
  - 通常は指定したディレクトリの中の Dockerfile を見つけてイメージをつくるが、　`-f パス`でパスで指定もできる
  - `docker image ls`で追加を確認
  - ↑ この時点ではただの Nginx のイメージ
  - 簡単なHTMLを作って docker_study 上に置く　`echo '<h1>Hello Docker!</h1>' > index.html`
  - このHTMLをnginxのデフォルトの表示画面と入れ替えるように Dockerfile で指示
  - `COPY index.html /usr/share/nginx/html/`　ルートから見ているようにみえるが build対象のフォルダをルートにした相対パスでみている ＊COPYとADDのコピー元に限る
    - `COPY <コピー元> <コピー先>`で build するフォルダ内の指定ファイルをイメージのなかにコピーする　../や絶対パスは✕
  - 再度ビルドして run → 変更を確認
  - `RUN`でコマンドを実行することもできる
  - `RUN rm -rf /usr/share/nginx/html/`を`COPY`の前に入れて既存の nginx のファイルを消すように設定　＊同名で入れ替えているからこの場合は不要

- Pythonバックエンドのコンテナ化
- 手順
  - 簡易的なpyファイル `docker_study/backend/main.py` を作る
```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello from Docker!"}
```
  - python仮想環境を用意し、requirements.txtを用意
```
cd ~/docker_study
python3 -m venv .venv
source .venv/bin/activate

cd backend
pip install fastapi uvicorn
pip freeze > requirements.txt
cat requirements.txt
```
  - 本番環境では`requirements.txt`にハッシュ値を入れる方が良い
  - バックエンドに`Dockerfile`を作る
  - `docker_study/backend/main.py`では . を COPY したときに Dockerfile等 もコピーしてしまうので、 .py　用にディレクトリを作る
  - `docker_study/backend/src/mysite/main.py`
  - フロントエンドも分かりやすく分ける `frontend/statics/index.html`
  - `Dockerfile`の中身を書く
  -  python:3.15-slimのイメージがあるが、.venvで作った`requirements.txt`が  python:3.12-slim用なので　12を利用　build時に土台のイメージもインストールしてくれる
    - `docker rmi python:3.15-slim`で削除 
``` python
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY src/mysite/ mysite

EXPOSE 8000

CMD ["uvicorn", "mysite.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
‐ ` docker build -t dockersite-backend .`でビルドする
  - `~/docker_study`で`backend`を指定しても　`~/docker_study/backend`で`.`を指定してもイメージは同じDocker管理の場所に保存される
- `docker run --rm -p 8000:8000 dockersite-backend`で起動

- マルチステージビルド
  - バックエンドの Dockerfile の　requirements.txt をビルド用として切り離す
  - `requirements.txt`を`wheel`にして実行段階にコピーする用にする
  - `pyproject.toml`を作る
```
  [build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"

[project]
name = "mysite"
requires-python = ">=3.12"
version = "0.0.1"
dependencies = [
  "fastapi",
  "uvicorn",
]

[tool.setuptools.packages.find]
where = ["src"]
```
  - 空の`touch ~/docker_study/backend/src/mysite/__init__.py`  も作る
  - Dockerfileを変更する
```
FROM python:3.12-slim AS builder

WORKDIR /app

COPY pyproject.toml requirements.txt ./
RUN pip wheel --no-cache-dir --no-deps --wheel-dir wheels -r requirements.txt

COPY src src
RUN pip wheel --no-cache-dir --no-deps --wheel-dir wheels .

FROM python:3.12-slim AS runner

COPY --from=builder /app/wheels /wheels
RUN pip install --no-cache /wheels/* && rm -rf /wheels

EXPOSE 8000

CMD ["uvicorn", "mysite.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
- compose
  - `docker-compose.yml`をルートに作る
```
services:
  backend:
    image: dockersite-backend
    container_name: dockersite-backend
    build:
      context: ./backend
      dockerfile: Dockerfile
      target: runner
    ports:
      - 8000:8000

  frontend:
    image: dockersite
    pull_policy: never
    container_name: dockersite-frontend
    build: 
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - 80:80
```
  - フロントエンドの `Dockerfile`を　`frontend/`に移動
  - Docker Compose を利用してイメージを構築　`docker compose build`
  - `docker compose up`で起動
  
## Docker engine導入(ubuntu)
- 前提条件
  - fire wall の設定
    - ufw とコンテナは相性が悪く、Docker でポートを開放すると、そのポートに関しては ufw に通信が届く前に Docker が NAT から横取りしてしまい、ufw の設定が無視されてしまう
    - コンテナを起動したときに Docker が NATテーブル のルールを書き換える
    - NAT は内部ネットワークのホストと外部のネットワークとの通信の際に ip アドレスの宛先を外部用や内部用に書き換える　Linux の通信は NAT ⇆ ufw ⇆ ホスト
  - Docker と互換性のある fire wall は　iptables-nft と iptables-legacy のみで、nft で書いたルールはサポートされない
  - OS要件　`Ubuntu Stonking 26.10 ` `Ubuntu Resolute 26.04 (LTS)` `Ubuntu Noble 24.04 (LTS)` `Ubuntu Jammy 22.04 (LTS)` のいずれかの64ビット版
  - 古いバージョンのアンインストール
---
- Docker Engine のインストール
  - VPS はデスクトップ画面が無いので、Docker Desktopではできない
  - apt リポジトリからインストール
    - Docker Engine は最初から apt のリポジトリに入っていない
    - Dockeraptリポジトリを設定後　インストールが必要
    - 以下　公式手順
    - 出典：[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)）
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```
---
- インストール
`sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
---
- インストール後起動確認
- `sudo systemctl status docker`で動いているか確認
- `sudo docker run -rm- hello-world`でコンテナを起動できるか確認
## 参考
- [Docker Tutorial for Beginners](https://www.youtube.com/watch?v=b0HMimUb4f0)（YouTube）
- [Learn Docker: A Free YouTube Roadmap (2026)](https://developereducators.com/roadmap/docker/)
