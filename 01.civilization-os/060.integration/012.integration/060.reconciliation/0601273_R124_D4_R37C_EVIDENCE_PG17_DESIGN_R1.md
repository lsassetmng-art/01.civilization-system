# R124-D4 R37C — 鍵保存証拠PG17隔離検証 R1

2026-12-22 JST。0601272 commit 985fef76bcd56b6597498eebc79ce5ad2a9fc01c SHA256 449464023d879f7dd8bacfbda9d391414a5678f69e493bf99cea97da15c32b99、実装 c3135df5a943ceb26d29d0cc259a83179f4603e8。446件の単体・静的・模擬query試験とGit保存はユーザー報告でPASS。0601267 A/B/C承認済、本番導入・実鍵発行は別承認、R30原本未回収。

## 責任範囲

0601272のSQLと既存保存SQLを変更せず、固定R36→既存registry隔離試験の後に同じ隔離registry DBで証拠SQLを導入。既存サービス・RPM・IAMを変更しない。独立した新規統合パッケージ growth-applied-delivery-key-registry-evidence-integration-v1 に派生ランナー、試験SQL生成、manifestを保存。既存の全48実装依存ファイルをlocal/remote照合し、設計・実装別commit、HEAD/index/worktreeを維持。

## 試験

未承認導入拒否、導入ROLLBACKと原本同一、関数ACL、合成Ed25519署名で4用途の登録と失効を別TXで実行し全JSON証拠と確定前freshを独立計算値と照合。異種認可、失効済み登録、未知ID、anon/authenticated/service_role拒否。短期認可で保存後の期限切れをSQL時計で拒否し、ROLLBACK後3表に残存なし。再起動後の失効証拠と既存DB digestを照合。既存registry並行単一消費・旧行ACL・隔離cleanupも回帰。全15成功markerを必須にし、リモートログhashと終了コードを検証。

## 未完了

これはowner SQLの隔離検証であり、Node storage-portの実PG接続、TLS、管理操作・grant・rootの物理正本、実Auth、V4任命統合、配送承認消費、UIを証明しない。権限付与・LOGIN・実root・本番DBアクセスなし。AWS失敗時は既存runnerの隔離cleanupを使用、cleanup確認不能ならHOLD。設計とテストコードのGit保存は監査記録として維持し、失敗したDB適用を本番へ持ち込まない。RELEASE_GATE=HOLD。
