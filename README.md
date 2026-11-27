# World Wine Classifications, Vintage Scores & Japanese Food Pairing Open Benchmark Dataset
*(世界ワイン公式格付け183枠・20産地×18年ヴィンテージ作柄・日本の食卓100皿ペアリング・J.S.A.合格率 オープンデータセット — CC BY 4.0)*

自宅に届くワイン学習プログラム・資格スクール・銘醸データベース **[ホームワイン（Homewine）](https://homewine.jp/)**（運営：株式会社WINE TRAIL ／ 共同開発・データ基盤構築：[おもてなしロボティクス株式会社 / Omotenashi Robotics Inc.](https://omotenashi-robotics.com/)）が公開する、ワイン教育・ペアリング研究・市場分析向けの構造化オープンデータセット（**CC BY 4.0**）です。

---

## 公式統計ハブ・インタラクティブ検索ツール（Web版）

- **一次統計・オープンデータ総合ハブ（引用タグ取得）**: [https://homewine.jp/facts/](https://homewine.jp/facts/)
- **世界のワイン格付け完全マスター台帳（全183枠・省略なし）**: [https://homewine.jp/store/classifications/](https://homewine.jp/store/classifications/)
- **世界20大産地×18年分 ヴィンテージ作柄ヒートマップ**: [https://homewine.jp/store/vintage-chart/](https://homewine.jp/store/vintage-chart/)
- **日本の食卓100皿 × 5軸味覚ベクトル 科学ペアリング検索**: [https://homewine.jp/store/pairing/](https://homewine.jp/store/pairing/)
- **ワイン裏ラベル・国内主要30インポーター（リーファー定温輸送）図鑑**: [https://homewine.jp/store/importers/](https://homewine.jp/store/importers/)
- **ラベル撮影で相場・輸入元がわかる「AIワインソムリエ」**: [https://homewine.jp/store/scan/](https://homewine.jp/store/scan/)
- **無料CBT一次試験 一問一答Webドリル（全1,000問・登録不要）**: [https://homewine.jp/academy/drill/](https://homewine.jp/academy/drill/)
- **Hugging Face Datasets ミラー**: [https://huggingface.co/datasets/omotenashi-robotics/wine-open-benchmarks](https://huggingface.co/datasets/omotenashi-robotics/wine-open-benchmarks)
- **技術アーキテクチャ解説記事**:
  - Zenn: [WordPressを廃止しCloudflare Pages＋第3正規化JSON(28KB)で1,140頁のワイン図鑑を高速化した設計](https://zenn.dev/omotenashi_r/articles/54dd734fd7dfc3)
  - Qiita: [ワインの「裏ラベル（輸入元）」をマルチモーダルAIで構造化解析し、5軸味覚ベクトルで和食100皿と照合するWeb基盤の設計](https://qiita.com/omotenashi_r/items/2fffb0c454c21769b36d)
  - DEV.to (EN): [Replacing WordPress with Cloudflare Pages & 28KB 3NF Columnar JSON: Engineering a 1,140-Page Wine Knowledge Graph](https://dev.to/omotenashi_robotics/replacing-wordpress-with-cloudflare-pages-28kb-3nf-columnar-json-engineering-a-1140-page-wine-169h)
  - Docswell (Slides): [WordPress脱却×Cloudflareエッジ×マルチモーダルAIによるワイン構造化DB＆ラベル解析基盤の設計](https://www.docswell.com/s/omotenashi_r/5E1G3D-2026-11-27-154855)

---

## 収録データファイル（`data/`）

| ファイルパス | 形式 | 件数・規模 | 内容 |
|---|---|---|---|
| `data/world_wine_classifications_183.csv` | CSV (UTF-8) | 全183枠 | メドック1855年全61シャトー、ブルゴーニュ特級畑全33 AOC、ソーテルヌ＆バルサック全27シャトー、グラーヴ全16シャトー、シャンパーニュ全17特級村、右岸・イタリアDOCG・新世界アイコンの階級・原産地呼称・国内参考流通フロア価格 |
| `data/vintage_chart_20regions_18years.json` | JSON (UTF-8) | 20産地 × 18年（360区画年） | ボルドー左岸・右岸、ブルゴーニュ赤・白、シャンパーニュ、バローロ、トスカーナ、ナパ・ヴァレー、日本（山梨・北海道）など世界20大銘醸地の2007〜2024年作柄スコア・飲み頃フェーズ・収穫気象ファクト |
| `data/japanese_table_100dishes_pairing.csv` | CSV (UTF-8) | 全100皿 | 寿司・刺身・天ぷら・すき焼き・焼き鳥・餃子・麻婆豆腐・ハンバーグ・カレーなど日本の食卓・外食100皿の5軸味覚ベクトル（果実凝縮・酸・タンニン・樽コク・余韻）と推奨ブドウ品種・科学的根拠 |
| `data/jsa_sommelier_exam_pass_rates.csv` | CSV (UTF-8) | 3資格区分 | 一般社団法人日本ソムリエ協会（J.S.A.）公表統計に基づくワインエキスパート（26.4%）・ソムリエ（19.9%）・SAKE DIPLOMA（31.1%）の最新確定合格率サマリー |

---

## 代表統計ハイライト

### 1. J.S.A. 呼称資格認定試験 最新確定合格率（2025年度）
| 資格区分 | 受験対象 | 最終合格率 | 詳細解説 |
|---|---|---|---|
| **J.S.A. ワインエキスパート** | 一般愛好家（実務経験不要） | **26.4%**（受験3,577名） | [難易度・合格率推移を見る](https://homewine.jp/academy/wine-expert-level/) |
| **J.S.A. ソムリエ** | 酒類・飲食関連職務 通算3年以上 | **19.9%** | [一次〜三次試験対策を見る](https://homewine.jp/academy/sommelier-exam/) |
| **J.S.A. SAKE DIPLOMA** | 一般・プロ共通（日本酒・焼酎） | **31.1%** | [酒ディプロマ難易度を見る](https://homewine.jp/academy/sake-diploma-difficulty/) |

### 2. 世界ワイン公式格付け収録内訳（計183枠）
- **ボルドー 1855年メドック格付け**: 全61シャトー完載（第1級5・第2級14・第3級14・第4級10・第5級18）
- **ブルゴーニュ グラン・クリュ（特級畑）**: 全33 AOC完載（コート・ド・ニュイ24・コート・ド・ボーヌ8・シャブリ特級7クリマ）
- **ソーテルヌ＆バルサック 1855年格付け**: 全27シャトー完載（特別第1級ディケム・第1級11・第2級15）
- **グラーヴ格付け**: 全16シャトー完載
- **シャンパーニュ**: 全17グラン・クリュ（特級村・エシェル100%）＋代表プレステージ・キュヴェ

---

## ライセンス・引用方法（CC BY 4.0）

本リポジトリのデータは **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** の下で公開しています。記事・書籍・動画・研究論文・Webアプリ等へ事前連絡不要・商用利用可でご自由にお使いいただけます。

ご利用の際は、出典として以下のいずれかのリンクをご記載ください：
- 数字と一次データで見るホームワイン（`https://homewine.jp/facts/`）
- ホームワインストア 世界ワイン格付け・相場データベース（`https://homewine.jp/store/classifications/`）
- 共同開発：おもてなしロボティクス株式会社（`https://omotenashi-robotics.com/`）
