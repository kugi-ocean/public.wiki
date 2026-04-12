気象庁の大気再解析データ [JRA-3Q](https://www.data.jma.go.jp/jra/html/) 。

* 許諾 - 研究目的であれば利用可。
* 取得 - [DIASホームページ](https://search.diasjp.net/ja/dataset/JRA3Q)の「ファイルダウンロード」 の Hist/Monthly/fcst_phy2m125 から（2025/07）
* 場所 - stolen:/data01/sakamoto/jra3q/
* フォーマット - netCDF (元の grib2 から変換)
* 物理要素 - 海面フラックス
  - LHTFL_surface - 潜熱（正味、上向き正）
  - SHTFL_surface - 顕熱（正味、上向き正）
  - DSWRF_surface - 下向き短波
  - USWRF_surface - 上向き短波
  - DLWRF_surface - 下向き長波
  - ULWRF_surface - 上向き長波
  - UFLX_surface - 東向き風応力
  - VFLX_surface - 北向き風応力
  - 運動量、水もあり
* 期間
  - 月別 - 1948/01 - 2024/12
  - 月別気候値 (month/clim.nc, 1991-2020の平均)
  - 日別 - 2022-2024
  - 時別 - 2022-2024
