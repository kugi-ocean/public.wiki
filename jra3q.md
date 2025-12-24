気象庁の大気再解析データ [JRA-3Q](https://search.diasjp.net/ja/dataset/JRA3Q) 。

* 許諾 - 研究目的であれば利用可。
* 取得 - 上記ホームページの「ファイルダウンロード」([DIAS](https://www.data.jma.go.jp/jra/html/)) の Hist/Monthly/fcst_phy2m125 から（2025/07）
* 物理要素 - 海面フラックス
  - LHTFL_surface - 潜熱（正味、上向き正）
  - SHTFL_surface - 顕熱（正味、上向き正）
  - DSWRF_surface - 下向き短波
  - USWRF_surface - 上向き短波
  - DLWRF_surface - 下向き長波
  - ULWRF_surface - 上向き長波
  - 運動量、水もあり
* 期間 - 1948/01 - 2024/12 (月別)
  * 日別も取得できるが未処理
* 場所 - stolen:/data01/sakamoto/jra3q/month/
* フォーマット - netCDF (元の grib2 から変換)