京都大学VDI
========

VDI (Virtual Desktop Infrastructure, 仮想デスクトップ基盤)による仮想Linux端末。

トラブルシューティング
--------

### Python3 で matplotlib のimportでエラー

conda環境内のpillowというライブラリが壊れているよう。以下で修正できる。
```bash
pip install --user --upgrade --force-reinstall pillow
```

これでダメなら、以下の手順で、conda ではなく venv を使う。[[python]]ページを参考に、事前にvenv環境を用意しておく（その際には`conda deactivate`したうえで作業すると良い）。

```bash
conda deactivate
. ~/venv/bin/activate
ipython  #- ipython環境に入る
> import matplotlib.pyplot as plt  #- import できることを確かめる
>        #- ctrl+d で抜ける
deactivate  #- venv環境から抜ける
```

* `conda update` は権限がない。

### VDI接続後、画面全体が黒く表示され起動しない

VDIへ接続した際、サインイン後の画面全体が黒く表示され、起動しない。

約3分間待つ。画面描画機能が再読み込みされ、正常に表示される

#### 参考：古い対応

1. Accops画面右上のIDをクリックします。
2.「ログアウト」をクリックします。
3.「実行中の科目予約のデスクトップを保持します。」のチェックを外し、「はい」をクリックします。
4.再度ログインし、VDIへ接続します。

上記の手順を実施しても解消しない場合は、「自学自習予約」から新たにVDIを予約し、接続を試す。新しいVDIが作成される。


### キー入力

日本語配列キーボードで以下のキーが正常に入力できない場合

* Backspaceキー左側のキー：\ および |
* 右Shiftキー左側のキー：\ および _

ターミナルを開き、以下のコマンドを実行する。

`jpkey-fix.sh`

#### 参考：古い対応

以下のコマンドを1行ずつ実行する。

```bash
xmodmap -e 'keycode 133 = backslash bar'
xmodmap -e 'keycode 106 = backslash underscore'
```
