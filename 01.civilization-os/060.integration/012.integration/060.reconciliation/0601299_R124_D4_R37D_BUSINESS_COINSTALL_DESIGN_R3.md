# R124 D4 R37D — 業務DB物理分離 R3：復旧SQLの拒否対象ロール分離

2026-12-27 JST。隔離PG17.11検証限定。本番導入・実root・実鍵発行は別承認。RELEASE_GATE=HOLD。

## 根拠・失敗時復元
- R2 AWS報告 `R22_R124_D4_R37D_BUSINESS_COINSTALL_PG17_R2_eLjW20vN.txt` SHA256 `ba1b3460205e3ae32f00fb02b1bd44d34a73542376d943ec86fec2b8cb9831f9` L243–274,289–312。スキーマ・DB metadata・履歴移行・封印DB/永続予約/専用権限導入PASS。ACL NULL表現差は true と確認。`a-rollback.sql:40: ERROR: role "anon" does not exist`、両クラスタ停止・cleanup PASS、既存サービス/RPM/IAM不変、production未アクセス。C復旧読取導入・業務実行は未到達。
- R2 split-fixture.sh は Civ DBに依存する5ロールのみ復元。Personaの共通クラスタにあった anon/authenticated/service_role はCivに存在しない。旧 `civilization-recovery-reader.sql` SHA256 `75495a74f0fa1cf31244652c2785f045717ea75bffa40945bc2a46bc712b66a0` L40 は `REVOKE ALL ON FUNCTION civilization_r37c_delivery.c_recovery_receipt_v1(jsonb) FROM PUBLIC,anon,authenticated,service_role;`。このSQLは改変しない。元 `fixture-baseline.sql` SHA256 `a87994985ff4bd003610bae4c5adf5dc5b563ee47abdee129e8ae7c8c817eaa2` L9–11 は3ロールをNOLOGIN NOINHERITで作り、Personaのservice_roleのみBYPASSRLSを持つ。展開済み civilization*.sql の上記3ロール参照は復旧SQLのREVOKEのみと確認。

## 正式実装・責任境界
- 既存R2分離・履歴照合完了直後、C導入前に新規 `denial-principals.sql` を Civ 側のみに適用する。固定DB名、PG17.11、隔離データディレクトリ、ローカルpostgres、本人のsuperuser接続、専用GUC、未導入スキーマ、3ロール未存在を必須とする。Persona/CivクラスタID差異を外側で確認。既存の a_install を再利用し、未承認拒否・承認rollback・未作成確認を経て承認導入。
- 3ロールはCivの拒否対象名に限定したNOLOGIN NOINHERIT NOSUPERUSER NOCREATEROLE NOCREATEDB NOREPLICATION NOBYPASSRLS。認証主体の移行ではない。ログイン、パスワード、GRANT、membership、設定、所有権を移さない。Persona service_roleのBYPASSRLSはCivに持ち込まない。元Personaの3ロールは変更せず属性digestを前後比較する。ロールが既に存在する場合は停止し、既存ロールを降格/変更しない。
- `denial-principals-check.sql` は3ロール属性・password NULL・membershipなし・role settingなし・pg_shdependによる明示権限/所有権依存なしを確認。全C試験・独立再起動後にも同じ検査を実施し、復旧関数EXECUTE・専用schema USAGEも拒否されていることを確認。PUBLIC由来の一般DB CONNECT/TEMPなどを変更しない。これは隔離クラスタ内の拒否対象であり、本番認証/実ロール設計の変更ではない。
- R2コード6点・設計原本をGit/local pin。新規package `growth-applied-delivery-package-d-business-coinstall-v3` に追記。R2 AWS runnerをSHA256固定して派生し、3原本展開、2必須marker追加。旧149 marker、R2移行・認可SQL、C復旧SQL、既存cleanupは保持。

## 検証・残件
新規16件の静的SQL/模擬shell試験と既存805件の回帰を一括実行。151 marker欠落拒否、Git保存自己試験。実PG17でのロール導入、ACL、独立業務24段階・通信切断は未検証。R2 cleanup済。本番未アクセス。D独立サービス/OSユーザー/署名者、Persona業務通信断、正常日回帰、AWS UI、実運用認可は未完了。主要進捗13/15=86.7%。
- 配布前にPG17 catalog定義を確認し、rolconfigはpg_rolesから、password NULL判定はpg_authidから取得するよう分離した。pg_db_role_settingで全DBのロール設定不存在も検査する。参考 https://www.postgresql.org/docs/17/catalog-pg-authid.html https://www.postgresql.org/docs/17/view-pg-roles.html 。
