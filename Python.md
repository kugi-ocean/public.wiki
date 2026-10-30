Python の環境設定のメモです。今のところ Windows + [[WSL]] を前提にしています。

## 準備

* [[WSL]] で Debian をインストール

## Python のインストール

```bash
sudo apt update
sudo apt install python3 python3-all-dev python3-venv python3-tk
```

* python3-tk - matplotlib の plt.show() で画面を表示させるのに必要

## venv とライブラリのインストール

Pythonがインストールできたら、ライブラリ管理のために venv を設定し、そこでpipを使って主要なライブラリをインストールする。
(Debian 13では pip を使うために venv が必須らしい。)

```bash
python3 -m venv ~/venv #- venv環境を作成
. ~/venv/bin/activate  #- activate
pip install --upgrade pip  #- pip自体の更新
pip install numpy pandas matplotlib ipython
ipython  #- ipython環境に入る
>        #- ctrl+d で抜ける
deactivate  #- venv環境から抜ける
```


## サンプルコードの実行

ダウンロードして ipython で実行する。

* https://github.com/mokkei1978/mytool/blob/master/python/plot/scatter.py

```bash
wget https://raw.githubusercontent.com/mokkei1978/mytool/refs/heads/master/python/plot/scatter.py
. venv/bin/activate
ipython
> %run scatter.py
> ctrl+d
deactivate
```
