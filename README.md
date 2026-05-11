# 起業家甲子園オープンデータ (kigyoka-koshien)

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

起業家甲子園の出場チームおよび受賞結果をまとめたオープンデータリポジトリです。データはCSV形式で提供しています。

## データ一覧 (Data)

### 令和7年度 (FY2025)
- **CSVデータ**: [令和7年度 起業家甲子園 出場チームと受賞結果](kigyoka-koshien-2026.csv)
  - `time`: 発表時間
  - `title`: 発表タイトル
  - `teamname`: チーム名
  - `school`: 学校名
  - `area`: 地域
  - `leader`: 代表者
  - `award`: 受賞一覧
- **データソース**:
  - [令和７年度 起業家甲子園　受賞結果 | NICT-情報通信研究機構](https://www.nict.go.jp/venture/koushien2025_report.html)
  - [起業家甲子園｜TOKYO MX](https://s.mxtv.jp/variety/kigyokakoshien/)

### 令和2年度 (FY2020)
- **CSVデータ**: [令和2年度 起業家甲子園2022 出場チームと受賞結果](https://github.com/code4fukui/kigyoka-koshien-2022) (外部リポジトリ)

## 特徴 (Features)
- 発表時間、チーム名、学校、地域、代表者、受賞歴を含む構造化データ
- 複数の企業・団体によるスポンサー賞情報（例: NTTドコモビジネス賞, NEC賞, IIJ賞）
- 学生によるビジネスプランや起業事例の分析に活用可能

## 使い方 (Usage)
CSVファイルは、各種データ分析ツール（Python, R, Excel, Tableauなど）で直接利用できます。

コマンドラインからダウンロードする例:
```bash
curl -L -O https://raw.githubusercontent.com/code4fukui/kigyoka-koshien/main/kigyoka-koshien-2026.csv
```

## ライセンス (License)
[LICENSE](LICENSE)