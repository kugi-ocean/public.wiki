Gitリポジトリを共有する [GitHub](https://github.com/) のメモ。まずはアカウント登録してください。

## グループ「kugi-ocean」への参加

坂本まで GitHub アカウントを知らせてください。

## SSHキー登録

GitHub でソースコードを共有するための準備。

1. Debianで
```bash
ssh-keygen  #- 何か聞かれるが全てエンターを押す
cat .ssh/id_rsa.pub  #- 表示される文字列をメモ帳などにコピーしておく
```
2. https://github.com/ にアクセス
3. 右上のアイコンから「Settings」→「SSH and GPG keys」→「New SSH key」をクリックする
4. Titleはローカルのマシン名を適当に入力、Keyに先ほどコピーした文字列を入力して「Add SSH key」をクリックする
