京都大学スパコンのメモ。

### GitHub への接続

スパコンからGitHubに接続するには、SSH鍵をローカルで作成して、公開鍵をGitHubに、秘密鍵をスパコンに置く。

1. ローカルで`ssh-keygen` によりSSH鍵を作成する  (スパコンで作るとパスフレーズ必須なので接続が面倒になる)
2. 公開鍵をGitHubに登録する
3. 秘密鍵を京大スパコンに置く
4. SSH config を設定する。以下のような`.ssh/config`を作り、`chmod 700`しておく。
```
Host github.com
    IdentityFile ~/.ssh/[秘密鍵]
```
