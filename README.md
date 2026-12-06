# boatscope-data

BoatScope アプリ向けの配信データです。

- `manifest.json` … 海域ごとの更新日時とファイルの場所
- `<海域 id>/detections.geojson` … 衛星画像から検出した船影候補ポイント
- `<海域 id>/depth_contours.geojson` … 等深線

検出ポイントの `on_land` / `in_airport` は、陸地・空港の形状（© OpenStreetMap contributors、CARTO のベースマップ経由）と照合して付けています。
