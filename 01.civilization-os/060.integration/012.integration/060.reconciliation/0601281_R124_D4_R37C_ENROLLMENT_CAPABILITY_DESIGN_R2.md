# R124-D4 R37C — 専用接続 TLS 観測修正 R2

2026-12-23 JST。R1失敗原本8ファイルと設計を凍結。R1実報告 SHA256 fcd22661ff61cec6455ed084a263bb85764f640791f3643f9bac1b9389e57e27。SSM転送15/15、SQL導入・rollback・ACL・既存同一TX回帰PASS、専用署名scope試験がSESSION_DENIEDで停止、隔離環境削除・既存3サービスPID/RPM/IAM維持。本番DB未接触。

## 原因と恒久対応
PostgreSQL 17 pgstatfuncs.c の HAS_PGSTAT_PERMISSIONS は GetUserId() の統計参照権限を評価し、権限のない利用者にSSL情報をNULLにする。pg_stat_sslはpg_stat_get_activityを利用しclient_port非NULLの行のみ返す。R1のSECURITY DEFINER内の管理面ownerは接続loginに対する統計権限がない。従ってTLSであっても拒否され得る。実機の各条件の個別観測は未実施。根拠: https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/utils/adt/pgstatfuncs.c および https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/catalog/system_views.sql 。

- R2はR1を上書きせず growth-applied-delivery-key-enrollment-capability-v2 に保存する。R1とR2は同時導入しない。隔離クラスタの新規導入のみ。
- r37c_tls_observer_v1 はNOLOGIN・INHERIT、専用のpg_read_all_stats membershipのみ（SET FALSE、ADMIN FALSE）、所属loginなし。引数なしSECURITY DEFINER observe_self_tls_v2() が現backend PIDのSSL真偽のみ返す。管理面ownerのみEXECUTE。PUBLIC/anon/authenticated/service_role、登録・失効cap、鍵ownerからの直接実行は禁止。広範な統計権限は既存ownerやcapへ付与しない。追加roleの統計権限は必要な最小観測境界に閉じる。
- 既存セッション条件、排他、signed scope、TX証拠、MFA・Civ・pin契約は変更しない。SQL導入・rollback時にobserverも含め検査。
- 既存678件に構造試験1件追加。AWSは両専用loginで正のcap_lock、socket非TLS観測、直接observer拒否、平文TCP HBA拒否を確認してから従来の正規署名流用拒否・全4用途登録失効・停止rollback・再起動を実施。必須marker追加。実PG17は報告まで未検証。
- 次のパッケージA（管理面発行専用権限・独立保護設定経路・実Auth・停止制御）はR2の正負試験PASSを前提。実root/実鍵/本番導入は別承認。R30原本欠落。RELEASE_GATE=HOLD。
