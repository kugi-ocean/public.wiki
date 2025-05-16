# Docker

マシン上に仮想環境を作る Docker のメモです。今のところ Windows + [[WSL]] を前提にしています。

## Docker Desktop のインストール

1. https://www.docker.com/ja-jp/ にいく。GitHubアカウントで登録できる。
2. Docker Desktop を Windows にインストール
3. Debianを起動して
```bash
docker pull mokkei1978/mxe-base:latest  #- とりあえずテスト
```
4. Docker imageがダウンロードされていることを確かめる
```bash
docker images
```

参考
* https://docs.docker.com/desktop/features/wsl/
* https://zenn.dev/botamotch/scraps/43f6b5e560137f
