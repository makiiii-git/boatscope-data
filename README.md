# boatscope-data

BoatScope アプリ向けの配信データです。

- `manifest.json` … 海域ごとの更新日時とファイルの場所
- `<海域 id>/detections.geojson` … 衛星画像から検出した船影候補ポイント
- `<海域 id>/depth_contours.geojson` … 等深線
- `<海域 id>/night_lights.geojson` … 夜間光スポット（夜の海上の光の点。陸上・空港・岸近くを除き、固定光源と雲の多い夜に印を付けたもの）

検出ポイントの `on_land` / `in_airport` は、陸地・空港の形状（© OpenStreetMap contributors、CARTO のベースマップ経由）と照合して付けています。

夜間光スポットは、NASA GIBS が公開している VIIRS Day/Night Band（NOAA-20）の画像から抽出しています（We acknowledge the use of imagery provided by services from NASA's Global Imagery Browse Services (GIBS), part of NASA's Earth Science Data and Information System (ESDIS)）。
