# compare_restaurants

東京大学理学部1号館と京都大学理学部1号館の周辺にある飲食店を OpenStreetMap / Overpass API から取得し、中心点からの距離分布を比較するための小さな分析プロジェクトです。

分析は主に Jupyter Notebook `overpass_access.ipynb` で行います。

## What It Does

- 東大・京大それぞれを中心点として周辺の飲食店 POI を取得
- `restaurant`, `cafe`, `fast_food`, `food_court` を対象に集計
- 各店舗について中心点からの距離 `dist_m` を計算
- 東大用・京大用の CSV を出力
- `cafe` を除いた距離ヒストグラムを同一プロット上で比較
- 東大の 500m 以内店舗を距離順で確認

## Coordinates

- University of Tokyo, Science Building 1: `35.713555, 139.763007`
- Kyoto University, Science Building 1: `35.02911289000361, 135.78341443981859`

## Requirements

- Python `3.12`
- `uv`

依存関係は `pyproject.toml` で管理しています。

## Setup

```bash
uv venv --python 3.12
uv sync
```

Notebook を使う場合:

```bash
uv run jupyter notebook
```

## Notebook Workflow

`overpass_access.ipynb` では、概ね以下の流れで処理します。

1. ライブラリと共通パラメータを定義
2. 距離計算関数と Overpass 取得関数を定義
3. 東大周辺データを取得して CSV 保存
4. 京大周辺データを取得して CSV 保存
5. `cafe` を除いた店舗について、`100m` 刻み・`1000m` までのヒストグラムを重ね描き
6. 東大の `500m` 以内店舗を距離の近い順に確認

## Output

Notebook 実行時に以下のファイルを生成します。

- `data/restaurants_near_todai.csv`
- `data/restaurants_near_kyodai.csv`

`data/` は生成物として扱い、Git 管理対象から除外しています。

主な列:

- `name`
- `amenity`
- `lat`
- `lon`
- `dist_m`
- `opening_hours`

## Notes

- `opening_hours` は OSM 側に登録されている場合のみ取得できます。欠損が多いことがあります。
- 現在のヒストグラムでは `opening_hours` による営業時間フィルタは使っていません。
- Overpass API は公開インスタンスを使っているため、タイミングによっては `429 Too Many Requests` が返ることがあります。その場合は少し待って再実行してください。

## Data Source and License

This project uses OpenStreetMap data via Overpass API.

- OpenStreetMap data is available under the Open Database License (ODbL).
- See https://www.openstreetmap.org/copyright
- See https://osmfoundation.org/wiki/Licence

This repository does not track the generated `data/` directory. The intended workflow is to regenerate local CSV files from the notebook when needed.

## Project Files

- `overpass_access.ipynb`: メインの分析 Notebook
- `pyproject.toml`: 依存関係と Python バージョン指定
- `main.py`: 最小のエントリポイント
- `.gitignore`: 生成物と仮想環境の除外設定
