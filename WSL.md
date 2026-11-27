Windows 上で Linux 環境を作る [WSL (Windows Subsystem for Linux)](https://learn.microsoft.com/ja-jp/windows/wsl/install) についてのメモです。

## インストール

Windows で PowerShell (「x86」がついてないもの) を管理者権限で起動し、
```powershell
wsl --install
```

その後、PCを再起動してから、Microsoft Store で例えば「Debian」をインストールする。

### 失敗した場合

「wsl : 用語 'wsl' は、コマンドレット、関数...」となってインストールできない場合は以下の手順を試してください。

1. 「Windowsの機能の有効化または無効化」で「Linux 用 Windows サブシステム」をチェックして有効化する
2. \C:\Windows\System32\ にいって、「wsl」をダブルクリックで実行する
3. `wsl --install -d Debian`

## Debian の初期設定

Windowsアプリから「Debian」を起動。自分のユーザー名とパスワードを適当に設定する。
インストールした直後は root のパスワードが設定されていない状況らしい。以下で設定する。
PowerShellを起動して
```bash
wsl -u root
```
rootでログインできたら
```bash
passwd
exit
```
rootのパスワードを設定した後でDebianにログインして
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install ssh
sudo apt install git emacs  #- git と emacs をインストールしたいとき
sudo apt install fonts-noto-cjk  #- emacs で日本語表記
```

`> emacs &` で、新しいウィンドウでemacsが立ち上がる。(X-windowは自動で入ってるらしい。) ウィンドウが画面に現れない場合、PCを再起動して実行するとうまくいくかもしれない。

## wsl の設定

wslアプリのタブ右の「+」から「設定」を選ぶことで、環境を設定できる。例えば

* Debian → テキスト配色を「One Half Dark」、見分けがつかないテキストの明るさを自動的に調整をオン
* emacs のキーバインドに衝突しないように、ショートカット「Ctrl+v でペースト」を外す

## wsl のトラブル

### データファイルがPCのディスクを圧迫する

```
wsl --list --verbose
wsl --unregister [怪しいやつ]  # 消したシステムの再インストールが必要
```
参考: https://qiita.com/sarisia/items/5c53c078ab30eb26bc3b1. 

