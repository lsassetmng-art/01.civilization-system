# R124-D4 R37C — 専用接続 遅延整合性検査修正 R3

2026-12-23 JST。R2実報告 SHA256 8f42acad1b1d449bf36f7a2e53b4fe081461a25378470077c49b296eb91a8949。SSM転送15/15、SQL導入・rollback・ACL・既存TX回帰PASS。正常操作期待COMMITTEDに対しCOMMIT_UNKNOWNで停止。隔離クラスタ・作業領域削除、既存3サービスPID/RPM/IAM維持。R2の個別SQLSTATEは報告にないため原因確定とはしない。R1/R2設計・実装各8ファイルを凍結。

## 責任境界と修正
PG17の既存registry原本は r37c_authorization_link / r37c_revocation_link を DEFERRABLE INITIALLY DEFERRED、関数は SECURITY INVOKER としている（body MD5 b823c6a12eef15627fcb6fad7d05decd / 6f69311a6d161453e974d9bbf65b9595）。専用capabilityには直接SELECT権限がない。PostgreSQL 17では遅延トリガーはCOMMIT時のロールで発火する。PG18で実行ロール保持に変更された upstream commit: https://www.postgresql.org/message-id/E1tb0y4-0037sb-1e%40gemulon.postgresql.org 。PG17仕様 https://www.postgresql.org/docs/17/sql-set-constraints.html 。この組合せを有力原因とし、実PG17再現で判定する。

- R3は新規隔離導入のみ。growth-applied-delivery-key-enrollment-capability-v3。R1/R2と同時導入・上書き禁止。
- 既存トリガーと所有者、MD5、対象表、遅延条件を導入時に厳密照合。cap_enroll_v1 / cap_revoke_v1 内で両正本書込・消費証拠照合後、既存所有者権限のまま対象2制約のみ SET CONSTRAINTS ... IMMEDIATE。失敗はCOMMIT前に拒否、rollback。既存トリガー関数・ACL・RLS・role membership・TLS観測は変更なし。制約の無効化なし。
- SQL wrapperの正常返却後に従来のfreshness、Auth/Civ/保護pin再検査を実施。COMMIT応答が不明な場合は COMMIT_UNKNOWN のまま再送禁止。
- AWS隔離試験は旧動作（遅延invoker→42501→証拠0）、所有者内確定（COMMIT→証拠1）、孤児拒否（23514→rollback）を独立した試験用schemaで実行・削除。既存capability全4用途の登録失効・直接権限拒否・停止・再起動試験を継続。失敗時にはSQLSTATE、固定処理区分、COMMIT command、独立消費行数を秘密値なしで出す。
- 単体・静的試験追加1件。実DB未検証のため本番GOなし。実保護設定、実Auth、管理面発行専用権限、V4任命統合、配送消費、UIは後続。R30原本欠落。RELEASE_GATE=HOLD。
