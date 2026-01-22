気象庁の衛星海面水温解析データ。[MGDSST](https://www.data.jma.go.jp/goos/data/pub/JMA-product/mgd_sst_glb_D/Readme_mgd_sst_glb_D) / [HIMSST](https://www.data.jma.go.jp/goos/data/pub/JMA-product/him_sst_pac_D/Readme_him_sst_pac_D)

* 許諾 - 公開されているデータ
* 物理要素 - SST(日別)
  - 平年値（日別, 1991-2020の30年間データから）
  - 海洋熱波のしきい値（愛媛大学牛島さん作成）
* 期間 - HIMSSTは2018/01/01 - 2025/03/11, MGDSSTは1982/01/01-2024/12/31
* 場所 - stolen:/data01/sakamoto/HIMSST/, MGDSST/
* フォーマット - netCDF
* 変換ツール - MXE-kyotou/anl/format_conv/mgdsst/ (坂本private)
* 海氷域はMGDSSTでは -1.8℃、HIMSSTでは欠損値(888)が入っている

