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
- `git checkout -b feature/ブランチ名`：新しくfeatureブランチを作成

## 参考
- [【AI活用に大活躍】非エンジニアのためのGit+GitHub入門【コマンド暗記不要です/GitHub Desktop】](https://www.youtube.com/watch?v=Uml3jEPWIKo) - AIでサボろうチャンネル
- [【GitHub入門】初心者向け！GitHubでチーム開発するための基本操作を解説！](https://www.youtube.com/watch?v=Dz95iUNt-fg) - Pythonプログラミング VTuber サプー


