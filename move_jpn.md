気象庁の海洋モデル・データ同化システムである [日本沿岸海況監視予測システム](https://www.data.jma.go.jp/kaiyou/data/db/kaikyo/knowledge/move_jpn/index.html) の出力データ「MOVE-JPN」。

* 許諾 - 気象庁から取得。研究室内で利用可（2025/04/21）
* 物理要素 - TSuv, SSH
* 期間 - 2020/10/27 - 2026/03/31 (日別、月別)
  - 2026/01/23 の水温データが破損。対応中
* 場所 - stolen:/data01/sakamoto/MOVEJPN/
* フォーマット - netCDF (元の grib2 から変換)
* NP01 のデータ(grib2)は坂本のHDDにあり

同じシステムを用いて過去再解析を行った [MOVE/MRI.COM-JPN Dataset](https://search.diasjp.net/ja/dataset/MOVEJPN_MRI_2020) のデータ。

* 許諾 - 気象研から取得。研究室内で利用可（2025/06）
* 物理要素 - TSuv, SSHなど
* 期間 - 2008/01/01 - 2019/12/31 (日別、月別、月別気候値)
* 場所 - stolen:/data01/sakamoto/JPN20-assim/
* フォーマット - netCDF (元の grads から変換)
