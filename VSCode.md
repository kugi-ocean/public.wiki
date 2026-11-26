VSCode の環境設定のメモです。

Windows + [[WSL]] での環境設定
--------

1. [VSCode公式ページ](https://code.visualstudio.com/)から、**Windows版**をダウンロード・インストール
2. **WSL**からコードが置かれているディレクトリに移動したあとで、 `code .` でVSCodeを起動する
3. 一度 wsl のディレクトリを開けば、あとは Windows の VSCode を直接に開いて良い

Windows で開いた VSCode から wslのディレクトリを開く方法

1. 左下隅の「><」ボタンからリモート接続で「Connect to WSL」を選択
2. 左上隅の「File」→「Open Folder」でWSLのディレクトリを開く

研究室サーバーへの接続
--------

1. VS Code に Remote SSH の拡張機能をインストールする。（Extensions→「Remote-SSH」を検索）
2. SSH接続する (左下の「><」をクリック→「Connect to Host...」→「Add new SSH host」→ ssh sakamoto@10.226.73.122 →リモートのコンピュータは「Linux」を選ぶ）

その他の設定
--------

### 入力中にポップアップする引数情報（パラメーターヒント）を消す

1. 左下の歯車をクリックして設定「Seeting」を開く
2. 検索バーに parameter hints と入力する
3. Editor › Parameter Hints: Enabled のチェックを外します。
