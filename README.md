# Felker Fire（C21127）焼失候補と暫定焼損度の評価（2026年）

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kennethii2i/felker-fire-c21127-2026-dnbr/blob/main/wildfire_analysis.ipynb)

初学者向けの約30分の演習です。2026年7月6日を基準に、8月20日と9月16日のSentinel-2 L2A画像を比べます。対象はBC Wildfire Serviceの公式火災範囲と周囲5 kmです。自然色・疑似カラーからNBR、dNBR、暫定5段階分類、閾値別の焼失候補面積までをNotebookで計算します。

## 実行方法

### Google Colab

1. ページ冒頭の **Open in Colab** ボタンをクリックし、GitHub上のNotebookを開きます。
2. ［ランタイム］→［すべてのセルを実行］を選びます。[Google ColabのNotebook読み込みとランタイムの説明](https://research.google.com/colaboratory/faq.html#using-colab)

画像・品質情報・公式火災範囲はNotebookに内蔵されています。「内蔵データ」の節は折りたたんだまま実行できます。配布版には実行済みの図表と集計結果も保存してあります。

### Jupyter Notebook

`wildfire_analysis.ipynb` を開き、Python 3カーネルで全セルを実行します。NumPy、pandas、Matplotlib、Rasterio、Shapelyは最初のセルで不足分を導入します。

## 内蔵データの出典ファイル

以下は内蔵データの作成に使った取得済みファイルです。解析に使う地表反射率とSCLは配布済み画像から数値を保ったまま格納しています。`data/` は予備データとして保管しています。

| ファイル | 内容 |
|---|---|
| `data/rgb_*.tif` | 3日分の地表反射率。バンド順はB04、B03、B02 |
| `data/swir_*.tif` | 3日分の地表反射率。バンド順はB12、B8A、B04 |
| `data/qa_*.tif` | 3日分の品質レイヤー。Notebookは第1バンドのSCLから有効画素を判定 |
| `data/radiometry.csv` | 元DNの換算係数と、同一観測のCollection 1との照合記録 |
| `data/perimeter.geojson` | 公式火災範囲レイヤーから取り出したC21127のポリゴン。版 `2026081201`、WGS 84 |

`pre` は2026年7月6日（`S2B_10UEC_20260706_0_L2A`）、`aug` は8月20日（`S2C_10UEC_20260820_0_L2A`）、`sep` は9月16日（`S2C_10UEC_20260916_0_L2A`）です。ラスターはEPSG:32610の共通20 m格子で、可視3バンドは元の10 m画素を平均集約済みです。元データの有効なDNには `反射率 = DN × 0.0001 + 0` が適用されています。配布した反射率GeoTIFFの欠測値は `-9999` です。[Earth SearchのSentinel-2 L2A製品説明](https://github.com/Element84/earth-search/blob/main/docs/collections/sentinel-2-l2a.md)

## 結果の読み方

### 主分析（2026年7月6日 → 2026年8月20日）

![Felker Fireの暫定焼損度マップ。7月6日と8月20日のdNBRを5段階の色で示し、公式火災範囲を黒い線で表示。縮尺は5 km。](burn_severity_2026-08-20.png)

7月6日と8月20日の両日で有効だった画素で集計しました。解析域全体の有効率は **89.83%** で、dNBRが0.10以上の焼失候補は **5,177.56 ha** でした。そのうち公式火災範囲内は **3,624.88 ha** です。

| dNBRの閾値 | 解析域全体（ha） | 公式範囲内（ha） | 公式範囲外（ha） |
|---:|---:|---:|---:|
| 0.10 | 5,177.56 | 3,624.88 | 1,552.68 |
| 0.15 | 4,171.56 | 3,402.60 | 768.96 |
| 0.20 | 3,636.96 | 3,197.24 | 439.72 |
| 0.27 | 3,186.16 | 2,942.24 | 243.92 |

### 8月と9月の比較

3日共通の有効域（解析域全体の **89.79%**）にそろえると、dNBRが0.10以上の焼失候補は8月ペアで **5,176.60 ha**、9月ペアで **5,723.68 ha** でした。

### 解釈の注意

- 8月・9月それぞれの地図と表には、そのペアの2日で有効だった画素を使います。最終比較では、3日すべてで有効な画素を使います。有効率の表は、観測できた画素数と領域の全画素数を示します。
- 焼失候補の面積は閾値以上の画素数に0.04 haを掛けた値です。公式範囲の面積は州の属性値です。公式範囲外の集計は5 kmバッファの内側までです。
- 暫定5段階はdNBRのしきい値による区分です。Felker Fireの現地検証は行われておらず、焼失候補には季節や乾燥、その他の地表変化による反応も含まれ得ます。[FIREMONの区分例（表LA-2）](https://www.fs.usda.gov/rm/pubs_series/rmrs/gtr/rmrs_gtr164/rmrs_gtr164_13_land_assess.pdf#page=38)

WindowsのJupyter（Python 3.12）で、外部データのない作業フォルダからNotebookの全セルを再実行し、上記の数値を保存された図表と照合しました。9月ペア単独での解析域全体の有効率は91.55%です。

## 出典

- Sentinel-2 L2Aの取得元はCopernicus Sentinel、配信元はElement 84 Earth Searchです。**Contains modified Copernicus Sentinel data 2026.** [Copernicusの利用条件](https://dataspace.copernicus.eu/terms-and-conditions)
- 公式火災範囲の提供元はBC Wildfire Serviceです。 **Contains information licensed under the Open Government License – British Columbia.** [公式範囲のカタログ](https://open.canada.ca/data/en/dataset/cdfc2d7b-c046-4bf0-90ac-4897232619e1) · [Open Government Licence – British Columbia](https://www2.gov.bc.ca/gov/content/data/open-data/open-government-licence-bc)
