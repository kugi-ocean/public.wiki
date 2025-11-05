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
* `-g -ffpe-trap=invalid,zero,overflow -fbacktrace` - NaNの検出など実行時デバッグ。参考: https://morita.gitlab.io/fortran_basic/03a10_fortran.html
* `-fbounds-check` - 実行時に配列の境界チェック（定義した範囲外の要素を参照すると止める）

以下のようにコンパイルする。
```bash
gfortran [オプション] [ソースコードファイル]
```

### 並列実行

* MPI並列で実行する `mpirun -np [並列数] [実行バイナリ]`
* スレッド並列 - `export OPM_NUM_THREADS=[並列数]` と環境変数を設定してから実行バイナリを動作する
* MPI並列 x スレッド並列の並列数が、マシンのコア数を超えないようにする。

