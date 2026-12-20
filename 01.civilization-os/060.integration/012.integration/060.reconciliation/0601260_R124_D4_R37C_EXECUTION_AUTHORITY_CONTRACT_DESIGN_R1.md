# R124-D4 R37C — 実行・復旧権限 署名バイト契約 R1

2026-12-20 JST。ユーザー明示承認「GO。R37Cの5権限分離設計を承認し、正式実装を進めてください。」を根拠とする。承認対象は設計と正式実装であり、本番権限付与・実行・解除ではない。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 参照原本・責任分離

- 承認対象 0601259_R124_D4_R37C_EXECUTION_AUTHORITY_DESIGN_R1.md / commit `fc8f0773b2bc9c8edf198d0c6ea921111331d253` / SHA256 `69e62bc72bc77d196a1910100ea7e2c97774a76dc4fdb963a6eb671ea2953482`。
- 0601251 保存設計、0601252 復旧読取契約。実装基準 commit `ba85e8ce432570f58b3814829781d5936eb7ee0f`。R37X実日seal正常書込・従来回帰AWS PASS（試験鍵/隔離HTTPS Authのみ）。
- R31 `appointment-approval.mjs`（R36原本内包）SHA256 `c8258902807f1fa4a5d12699aee428e8c18925e15a0e1ddfa1ab35c9cb82c6dc` の v3 は既存2権限限定。v3 と既存SQLを変更しない。R37BC `consumption-chain.mjs` SHA256 `8777d9a013a3ff0a9e4c7aa82f1d40cbc5c4d5de551f5223530efa36eab23e84` の共通対象keys・入力検証を直接再利用。R37C recovery-observation の状態を使用し、原本は変更しない。
- 新規論理role_code: `applied_delivery_consumer`、`applied_delivery_recovery_authorizer`、`applied_delivery_recovery_executor`。既存 `applied_delivery_reviewer`、`applied_delivery_resolution_admin` と同一事案の binding_id / civilization_id / persona_user_id / appointment_id / operation_key_sha256 を全て分離。論理名のみ確定、物理role/schema/ACLは実catalogを確認する次工程で確定。

## 2. バイト契約

`execution-authority.mjs` の exported `appointmentKeys`, `operationKeys`, `nextStages` が順序の実装正本。全domainの署名対象は UTF-8(domain + NUL) || UTF-8(JSON.stringify(固定順の値配列))。Ed25519 64 bytes canonical base64url、SPKI SHA256 指紋、signed_sha256=SHA256(署名対象bytes || raw signature)。不正型・余剰欠落・getter/Proxy・未知version・不一致は拒否。新規任命domain `persona-admin-applied-delivery-execution-appointment-v4`: R31 v3イベント項目の順序を維持し subject_operation_key_sha256 を末尾に追加（issued/expires の前）。新規3役のみ appoint/revoke。bootstrap・自己任命不可。grantor appointment・approval_ref・event ID分離、revoke対象ID固定、最大300秒。任命管理鍵とsubject操作鍵は異なる。任命確定と失効はDB側で実装する。署名済み任命だけで現任命扱い禁止。

正常操作 `persona-applied-delivery-consume-operation-v1`、復旧認可 `persona-applied-delivery-recovery-grant-v1`、復旧実行 `persona-applied-delivery-recovery-operation-v1` のdomainを分離。既存chain共通16項目、現在状態、指定stage、直前確定行digest、直前attestation digest、再観測digest、操作ID、actor本人/任命/鍵/両session、発行・失効epoch秒を結合。復旧認可は指定復旧実行者の本人/任命/鍵を追加。復旧実行は認可IDと署名digestを追加し認可期限以下に限定。各最大120秒、正常操作は元承認期限以下。復旧は元承認を更新/延長しない。全員の本人と鍵の独立性を信頼済み文脈と比較する。復旧では過去の消費者のsessionそのものの再利用を要求せず、消費者の履歴主体・現任命/binding・失効理由を別途照合する。これは承認設計の履歴確認と新規復旧実行者による現在の認証の分離を具体化したもの。

| 確定読取状態 | 次の操作 |
|---|---|
| no_intent_observed_hold | consume_intent（正常のみ） |
| intent_committed_unsigned_hold | attest_intent |
| intent_observed_hold | write_source_receipt |
| source_committed_unsigned_hold | attest_source_receipt |
| source_receipt_observed_hold | write_completion |
| completion_committed_unsigned_hold | attest_completion |
| unknown / 完了 / 不整合 | 書込不可 |

不在なら直前行/署名digestはnull、未署名なら行digestのみ、署名済みなら両方必須。具体的な行digest・再観測digest生成方式は正本読取portの設計で固定する（今回は値の形式と一致を検証）。文脈の観測は120秒以内、発行時刻は観測時刻以降。固定の発行根拠を保持し、開始前・commit前の最新読取/照合は別途実行する。`verifyRecoveryGrant` は認可署名の単独検証、`verifyRecoveryOperation` は認可と指定実行者の署名の結合検証。どちらも書込の許可を返さない。

## 3. 実行境界・未実装範囲

`expected` は信頼済みDB/認証/鍵registryから構築する内部引数。HTTPから受理禁止。正常の候補は既存verifyCandidateによる正本再検証、後続正常操作のconsumerは確定intentの実行者、復旧の対象/履歴主体/消費時点有効性は確定行と履歴鍵から再検証する。ここでは署名と渡された文脈の形状・一致だけを検証する。DB正本出所、現任命、MFA、停止/drain、履歴鍵、消費時有効性、認可未消費、競合/再実行拒否は未実装。特に同じ署名の再検証は成功してもよく、それを二重消費の許可と誤認しない。DBの一意制約と同一TX消費が必須。全結果 terminal/clearance/dispatch_resume/day_close/execution_authorized=false。

次工程: R31の任命storage/lock/ACL実catalog照合、新3役の任命・操作認可正本DDL、Persona消費・intent・completion / Civilization source receipt の追記専用DDL、専用port、AWS隔離PG17の競合/rollback/片側不明commit/再起動。実Auth、本番鍵、物理DB分離、正常日回帰、AWS UIは別ゲート。設計承認のみで本番書込権限は付与しない。

## 4. 検証・永続保存

新規合成Ed25519署名単体59件、既存sealed contract 52件、復旧読取34件。実DB/Authなし。既存署名契約7ファイル、復旧読取3ファイルと承認済み設計書の実バイトを固定照合。正式設計書と新規独立パッケージ3ファイルを別commitで保存。既存コードは上書きしない。隔離Git自己試験、既存作業保護、再実行、競合拒否。実リポジトリ保存はTermux実行時に判定する。
137ba33d4e7c29d2f05077619035367edd4bcde952ceadc1ee2744711c84c24f  README.md
7ad8b4f86f415b598adb875373f68b216ce943f1173ef7c673e137b9076903be  execution-authority.mjs
db181b2ff038efe1ca15c5ad49773b6699ef97b655f72ccab89aa0126fca8b73  execution-authority.test.mjs
