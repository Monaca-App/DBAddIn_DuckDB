# 拡張サンプルガイド：DbAnalysis.DuckDB

## 概要
DuckDB 高速列指向分析・Parquet/CSV 集計連携検証 を行うための専用サンプルです。

## 同梱ファイル
* `DB_DuckDB.csv`: `DbAnalysis.DuckDB` 向けシーケンス定義
* `DB_DuckDB.demu.xml`: `DbEmulator` 読込用チャネル定義（ポート `15408` / プリセット `Factory_QC`）
* `DB_DuckDB_Profile_Sample.xml`: 接続プロファイルサンプル（書き込み用 `Analytics_DuckDB_Local` / 閲覧専用 `Analytics_DuckDB_RO`）
* `DuckDB_NativeSql_Sample.csv`: `Db_NativeSql` によるプロバイダ固有 SQL サンプル

## 実行手順
1. `DbEmulator.exe` で `DB_DuckDB.demu.xml` を読み込み、チャネルを開始します。
2. `DB.exe` または Excel の `DBAddIn` からプロファイル `Analytics_DuckDB_Local` を選択して `DB_DuckDB.csv` を実行します。
