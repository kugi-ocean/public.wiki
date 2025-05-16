# WSL (Windows Subsystem for Linux)

Windows 上で Linux 環境を作る [WSL](https://learn.microsoft.com/ja-jp/windows/wsl/install) についてのメモです。

## インストール

Windows で PowerShell を管理者権限で起動し、
```powershell
wsl --install
wsl --install -d Debian  # Debian ディストリビューションを使いたい場合
```

#### 失敗した場合

「wsl : 用語 'wsl' は、コマンドレット、関数...」となってインストールできない場合は以下の手順を試してください。

1. 「Windowsの機能の有効化または無効化」で「Linux 用 Windows サブシステム」をチェックして有効化する
2. \C:\Windows\System32\ にいって、「wsl」をダブルクリックで実行する
3. wsl --install -d Debian