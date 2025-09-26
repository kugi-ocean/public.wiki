Python の環境設定のメモです。今のところ Windows + [[WSL]] を前提にしています。

## 準備

* [[WSL]] で Debian をインストール

## Python のインストール

```bash
sudo apt install python3 python3-all-dev python3-venv python3-tk
cd   #- home/ に移動
python3 -m venv venv  #- pip を使うには venv が必須らしい
. venv/bin/activate
pip install --upgrade pip
pip install numpy pandas matplotlib ipython gsw
deactivate
```

