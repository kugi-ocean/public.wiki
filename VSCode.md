VSCode の環境設定のメモです。

Windows + [[WSL]] での環境設定
--------

1. [VSCode公式ページ](https://code.visualstudio.com/)から、**Windows版**をダウンロード・インストール
2. **WSL**から `code` でVSCodeを起動する
3. 左下隅の ボタンからリモート接続で「WSLへの接続」を選択
4. 左上隅の三本線からファイル＞フォルダを開く でWSLのユーザーディレクトリを開く

研究室サーバーへの接続
--------

1. VS Code に Remote SSH の拡張機能をインストールする。（Extensions→「Remote-SSH」を検索）
2. SSH接続する (左下の「><」をクリック→「Connect to Host...」→「Add new SSH host」→ ssh sakamoto@10.226.73.122 →リモートのコンピュータは「Linux」を選ぶ）