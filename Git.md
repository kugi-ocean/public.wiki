バージョン管理ツール Git (ギット) の使い方メモ。どこかのwebページを見たほうが良いと思う。

初期設定

* `git config --global user.name`
* `git config --global user.email`

初めてのコミット

* `git init .` - このディレクトリでgitを始める、と宣言
* `git add` - ファイルをコミットのために登録
* `git commit -m ""` - コミット

歴史

* `git log` - 歴史を見る
* `git log -p` - 詳しいコミット内容を見る
* `git diff .` - 差分表示

チェックアウトとブランチ

* `git checkout [ブランチ名]` - リポジトリからファイルを展開する
  - ブランチ名の代わりに、`HEAD^` (１つ前のコミット)やタグ名なども使える
* `git checkout -b` - 新しいブランチを作ってそこに移る
* `git branch` - 今あるブランチを表示する
* `git tag` - タグを表示する、作る

開発

* `git merge` - 別ブランチの変更を取り込む
* `git merge --squash` - 別ブランチのコミットをまとめてマージ
* `.gitignore` - 無視リスト

