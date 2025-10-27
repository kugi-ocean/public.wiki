海洋物理学研究室のサーバーのメモです。すべて研究室内からのみアクセス可。

## stokee

* IPアドレス - 10.226.73.118

## stolen

* IPアドレス - 10.226.73.122
* サーバー - ConcurrentSystems TS2R1 https://www.concurrent.co.jp/products/intel/ts2.html
* CPU - Xeon E5-1630 v3, 4コア
* ディスク - /data01, /data02 (自分のユーザー名でディレクトリを作成して使ってください)
* アプリ - https://github.com/mokkei1978/mxe-docker/blob/master/base/Dockerfile に記載のものがインストール済み
  - gfortan - MRI.COM, netCDF, MPI の動作を確認
* Python - 各自で venv の設定とライブラリのインストールが必要（pipはvenv上でしか動かないらしい）
```bash
python3 -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install numpy pandas matplotlib scipy f90nml numba cmocean ipython xarray cf-python "dask[complete]" docopt xgrads cartopy shapely
```
* ファイル転送は Windows なら[[WinSCP|win_app]]などを使う

### RAID管理

RAIDはブラウザで管理ページにアクセスして制御する。

* アンフォーマット
  1. Delete Volume Set
  2. Delete Raid Set
  3. Restart Controler
* RAIDの初期化
  1. Hot Spareの設定 (「Dedicated to Enclosure」)
  2. Create Raid Set (すべてのディスクにチェックを入れて)
  3. Create Volume Set (「Greater 2TB...」の項目を「64 bit LBA」にして)
  4. Restart Controler
