研究室サーバー Stolen のメモ。

## 基本情報

* IPアドレス - 10.226.73.122
* アカウント - kugiメールアドレスのユーザー名
* サーバー - ConcurrentSystems TS2R2 https://www.concurrent.co.jp/products/intel/ts2.html
* CPU - Xeon E5-1630 v3, 4コア
* 端子 - Mini SAS 26ピン x2 (1つはRAIDに接続)

## ディスク

* RAID (自分のユーザー名でディレクトリを作成して使ってください)
  - /data01 (73TB) - メイン
  - /data02 (55TB) - バックアップ用。2026年中にフォーマットするかも。
* LTO8テープドライブ
   + テープ(1本12TB、2万円ほど)は坂本まで相談
   + 操作（より詳細なオプションあり）
      1. `mt -f /dev/st0 status` 状態チェック (drive status = 1577058304ならテープが使用可能らしい） 
      1. `tar -cvf /dev/st0 [ディレクトリ]` 書き込み
      1. `mt -f /dev/st0 rewind` 巻き戻し
      1. `tar -tvf /dev/st0` ファイルのリスト表示
      1. `tar -xvf /dev/st0` 出力
      1. `mt -f /dev/st0 offline` 取り出し

## アプリ

* インストール済み
  - gfortran - MRI.COM, netCDF (+Zstd), MPI の動作を確認
  - netCDF - Zstd対応済み (pip install hdf5plugin で取得した libh5zstd.so を /usr/local/hdf5/lib/plugin/ にコピー)
  - Docker
  - https://github.com/mokkei1978/mxe-docker/blob/master/base/Dockerfile に記載のもの
* Python - 各自で venv の設定とライブラリのインストールが必要（pipはvenv上でしか動かないらしい）
```bash
cd  # ホームディレクトリに移動
python3 -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install numpy pandas matplotlib scipy f90nml numba cmocean ipython xarray cf-python "dask[complete]" docopt xgrads cartopy shapely
```
* ファイル転送は Windows なら[[WinSCP|win_app]]などを使う
* ジョブスケジューラ - OpenPBS
  + 3MPI並列のジョブであれば、下のようなスクリプト submit.sh を作成し、`qsub submit.sh` で投げる
  + `qstat` - ジョブの実行状況
  + `qdel` - ジョブの削除
```bash
#!/bin/bash
#PBS -l select=1:ncpus=3:mpiprocs=3
set -e
cd ${PBS_O_WORKDIR}
mpirun ./ogcm
exit 0
```

## 管理者用メモ

### RAID

RAIDはブラウザで管理ページ(URLは本体ディスプレイに表示)にアクセスして制御する。

* アンフォーマット
  1. Delete Volume Set
  2. Delete Raid Set
  3. Restart Controler
* RAIDの初期化
  1. Hot Spareの設定 (「Dedicated to Enclosure」)
  2. Create Raid Set (すべてのディスクにチェックを入れて)
  3. Create Volume Set (「Greater 2TB...」の項目を「64 bit LBA」にして)
  4. RAID Set Hierarchy でVolume StateがInitializingなのを確認する。作業は1日ほどかかる
  5. Restart Controler → サーバーの再起動？

## LTOデープドライブ

インストール手順

1. 接続する
   1. サーバーを停止
   1. LTO tape driveを接続
   1. LTO tape driveの電源を入れる。緑に点灯することを確認
   1. サーバーを起動
1. 接続を確認する
   1. `sudo lsscsi`で接続を確認する (なければインストール)
   1. `ls -l /dev/st0` でmountされていることを確認する
1. テープの状態を確認する
   1. テープを挿入する
   1. `sudo mt -f /dev/nst0 status` でdrive status = 1577058304 と出力を確認する
   1. tapeグループがないと読み書きできないので、各ユーザーにtapeを付与
      `for u in $(awk -F: ' >= 1000 &&  < 60000 {print }' /etc/passwd); do usermod -aG tape "$u"; done`
1. 実際に書き込み・読み込みをテストする
   1. `tar -cvf /dev/st0 ./temp` で書き込んでみる
   1. `mt -f /dev/st0 rewind`
   1. `tar -tvf /dev/st0` ファイルリスト
   1. `tar -xvf /dev/st0` データ展開
   1. `mt -f /dev/st0 offline`


