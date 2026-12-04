# 拡張サンプルガイド：DbAnalysis.DuckDB

## 概要
DuckDB 高速列指向分析・Parquet/CSV 集計連携検証 を行うための専用サンプルです。

## 同梱ファイル
* `DB_DuckDB.csv`: `DbAnalysis.DuckDB` 向けシーケンス定義
* `DB_DuckDB.demu.xml`: `DbEmulator` 読込用チャネル定義（ポート `15408` / プリセット `IoT_Telemetry`）

## 実行手順
1. `DbEmulator.exe` で `DB_DuckDB.demu.xml` を読み込み、チャネルを開始します。
2. `DB.exe` または Excel の `DBAddIn` からプロファイル `Profile_DuckDB` を選択して `DB_DuckDB.csv` を実行します。