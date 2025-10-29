Fortran の環境設定のメモです。今のところ Windows + [[WSL]] を前提にしています。

## 準備

* [[WSL]] で Debian をインストール

## gfortran

### インストール

```bash
sudo apt install gfortran
```

### オプション

* `-O3` - 高速化（結果は僅かに変わる）
* `-g -ffpe-trap=invalid,zero,overflow -fbacktrace` - NaNの検出など実行時デバッグ

以下のようにコンパイルする。
```bash
gfortran [オプション] [ソースコードファイル]
```
