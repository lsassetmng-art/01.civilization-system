# R124-D4 R37C — 鍵保存証拠の同一TX読取・確定前検査 R1

2026-12-22 JST。0601267 A/B/C 承認済。本番導入・実鍵発行は別承認。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定根拠

0601271 `R124_D4_R37C_ENROLLMENT_SERVICE_DESIGN_R1.md` commit `5455b2583194df8298eeda4c6707604ff8c6164b` SHA256 `feaad5825aa711a66eab6a87cef097d15df97daeb3fddb1bda8806b5d9e7c5e8`、実装 `92d833576bd6d66789e6f5e646c6624fc51901c8`。ユーザー実行報告で365+13+43=421件単体/静的/模擬port試験とGit永続化PASS。0601269保存SQLの実バイトと0601271サービスの readStoredEvidence 厳密shape を参照。0601270 PG17 owner storage報告は既存の固定原本を維持。今回の追加SQLはPG17未実行。

## 2. 責任境界

0601271が要求する管理操作・現root・管理者grant・MFA・現bindingの物理正本/ロックは未確定。管理面の未実装をGUC・要求echo・模擬正本で補わない。今回は既存ownerに閉じる永続的な保存証拠読取部分のみを実装し、接続・権限付与・COMMIT・Auth・root設定は含めない。別の公開鍵正本/テーブルは作らない。完成した専用TLS portではない。

新規package `growth-applied-delivery-key-registry-evidence-port-v1`。`registry-evidence.sql` は明示承認gate、PG17、既存NOLOGIN ownerの属性/所属なし、既存schema/表/RLS/ACL、依存関数本体MD5を照合してから `persona_r37c_keys.read_storage_evidence_v1(text,uuid)` と `require_storage_fresh_v1(text,uuid)` を追加する。SECURITY INVOKER、search_path=pg_catalog、既存ownerのみ、PUBLIC/anon/authenticated/service_roleのEXECUTE剥奪。既存関数変更なし。SQL導入は別工程の隔離DBのみ。任意roleへのgrant、LOGIN作成、membership付与なし。

読取は既存lifecycle排他を取得し、認可消費・所属・既存registryの材料行FOR UPDATE・登録証拠・失効証拠・既存失効行を照合。登録署名/PoPの元バイトとdigest、公開鍵SPKI指紋、本人/用途/期間/認可ID、失効署名対象・失効行一意性と時刻/状態を確認する。要求値から返却証拠を組み立てない。返却shapeは0601271の現在状態の書込直後照合専用（失効後の過去登録証拠読取には使用しない）。署名の暗号学的検証は既存サービス責務でありSQLは元バイトの整合性のみ。確定前gateはSQL時計で認可期限と登録有効期間を再検査し、同じ証拠を返す。現root・管理者grant・session・Civilization bindingの正本検査は別責務。確定前検査単体はCOMMIT原子性の証明ではない。

`bindRegistryStorage(kind,query)` は信頼済みの既に開始したPersona TXの固定queryに結合し、開始/接続/role変更/COMMITを行わない。enroll/revoke固定、SQLパラメータ化、厳密引数・返却、PID/transaction ID/owner/read committedの継続性（SQL CASEで書込呼出前に同一TXを検査、返却時にも検査）、lifecycle→単一書込→正本再読取→確定前検査の状態機械。エラー後の再使用禁止。後続の専用portは同一接続内で管理面のロックを保持し、限定capabilityに変換して本sub-portと同等の入口を組み込む必要がある。ownerの直接LOGINやmembershipを作って運用しない。本sub-portのowner fixture用入口は本番サービス認可の代替ではない。専用capabilityの実装ではSQL内の呼出権限分離も再検証する。

## 3. 検証・永続化

25件（固定登録/失効、ロック/単一書込、別TX・PID・owner拒否、証拠形状/状態/変化、異常入力、最終検査、静的SQL契約）、既存421件と合わせ446件。模擬query/静的SQLのみ。設計/実装別commit、既存44ファイルと参照設計書実バイト照合、新規4ファイル限定保存。AWSで実SQL構文・全用途のreadback・失効/期限・ロック・ACL・rollback・再起動を検証するまで未完了。管理面の信頼起点/認可正本の特定と物理設計、専用TLS、V4任命統合、配送消費DB、実Auth、UIは後続。

R37C_REGISTRY_EVIDENCE_PORT=CODE_ONLY / R37C_ENROLLMENT_SERVICE_LIVE_PORT=NOT_IMPLEMENTED / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / DB_MUTATION=NONE / RELEASE_GATE=HOLD。
