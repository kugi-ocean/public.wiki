Gitリポジトリを共有する [GitHub](https://github.com/) のメモ。まずはアカウント登録してください。

## グループ「kugi-ocean」への参加

坂本まで GitHub アカウントを知らせてください。

## SSHキー登録

GitHub でソースコードを共有するための準備。

1. Debianで
```bash
ssh-keygen -t ed25519 #- 何か聞かれるが全てエンターを押す
cat .ssh/id_ed25519.pub  #- 表示される文字列（公開鍵）をメモ帳などにコピーしておく
```
2. https://github.com/ にアクセス
3. 右上のアイコンから「Settings」→「SSH and GPG keys」→「New SSH key」をクリックする
4. Titleはローカルのマシン名を適当に入力、Keyに先ほどコピーした公開鍵を入力して「Add SSH key」をクリックする

### 鍵ファイルを指定する場合

1. `ssh-keygen -f [ファイル名]` でファイルを指定して鍵を作る
2. 秘密鍵、公開鍵を .ssh/ に置く
3. 上と同じように公開鍵を GitHub に登録する
4. ローカルのマシンでSSH config を設定する。以下のような`.ssh/config`を作り、`chmod 700`しておく。
```
Host github.com
    IdentityFile ~/.ssh/[秘密鍵]
```

