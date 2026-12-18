# Branch
- コミットの履歴を分岐させる機能
- main ブランチをリリース用とし、そこからブランチを切って、機能の追加や変更などの開発を行う
- ブランチで開発すると、失敗したらそのブランチを削除し、成功したら main にマージできるので、main に影響を与えずに開発できる
- チーム開発でよく使う

## Pull Request
- ブランチをmainにマージするリクエストを送れる機能
- 差分を確認でき、コメントやレビューもできる
- `English_vocab_quiz`のCIのように、これをトリガーにテストの実行もできる

## Feature Branch
- リモートブランチの最新版をpullした後、ローカル内で１つの機能やバグの修正など１つの開発の単位で変更したいときに使う

## コマンド
- `git branch -a`：リモートとローカルのリポジトリのブランチ一覧表示
- `git checkout -b feature/ブランチ名`：新しくfeatureブランチを作成 (-bは作成後に作業するブランチを新しいブランチに切り替える)

## Feature Branch制作の流れ
- `git branch -a`でいまmainブランチにいることを確認
- `git pull`で最新版を取得
- `git checkout -b feature/ブランチ名`で新しいブランチを作成
- `git branch -a`で新ブランチにいることを確認
- ブランチ内で作業
- add,commit
- git push -u origin(リモートリポジトリ名) 新規ブランチ でリモートのブランチを更新
- リモートのgithub上でfeatureブランチをmainにマージするようにプルリクを作成
- Merge pull requestでマージを了承（レビュアーはapproveボタンでレビューできる）
- ＊コンフリクトがあれば警告表示（二つのブランチを別々で変えたとき）
  - コンフリクト時はローカルにmainの最新版をpull
  - ローカル内でfeatureブランチ "に" 最新版のmainをマージ（add後にpullをする時と同じ）
  - ローカル内でfeatureブランチをリモートにpush
  - 再度プルリクから
## PR実行の流れ
- （add →　commit完了後）
- コンフリクト解消
  - `git checkout main`でmainブランチに移動
  - mainブランチで pull
  - featureブランチに移動`git checkout feature/challenge-history`
  - featureブランチでmainをマージ`git merge main`
  - push
  - ブラウザに移動して追加を確認
  - `Compare & pull request`を押してPR作成画面に移動
  - 自分のブランチを選んでタイトルと説明を書いて`Create pull request`
    - ＊下にcommit履歴があるので正しいかチェック
  - コンフリクトなければ`No conflicts with base branch`
  - CI実行
    - コメントがあり修正が必要ならfeatureブランチに移動して修正後、再度commit push
  - OKなら`Merge pull request`を押してメインへマージ（CD実行）
  - ブランチが不要なら`Delete branch`で削除
    - `git fetch -p`でローカルのブランチにも削除を適用

## 参考
- [【AI活用に大活躍】非エンジニアのためのGit+GitHub入門【コマンド暗記不要です/GitHub Desktop】](https://www.youtube.com/watch?v=Uml3jEPWIKo) - AIでサボろうチャンネル
- [【GitHub入門】初心者向け！GitHubでチーム開発するための基本操作を解説！](https://www.youtube.com/watch?v=Dz95iUNt-fg) - Pythonプログラミング VTuber サプー


