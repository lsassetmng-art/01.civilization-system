# R124-D4 R37C — 鍵登録認可・鍵保有証明・失効署名契約 R1

2026-12-21 JST。0601267のA・B・Cはユーザーの明示GO（「R37Cの鍵ライフサイクル設計A・B・Cを承認し、正式実装を進めてください。本番導入・実鍵発行は別承認とします。」）で承認された。保存報告では旧提案状態を保持しており、本書はその承認を追記記録する。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定参照

- 0601267 `R124_D4_R37C_REGISTRY_LIFECYCLE_DESIGN_R1.md` commit `217fa4369d634b6ce67995507a46a1bc70e68fa2` SHA256 `814408d02f40c604a1df1bb9897c26b0d7b8c292ac0ea88693cf742b053ad552`。設計案Git保存済（ユーザー報告）。本書はこれを上書きしない。
- 0601266 `R124_D4_R37C_KEY_BINDING_CONTRACT_DESIGN_R1.md` commit `6fc53ca73920af0796476fe6c637aac6b7e8902e` SHA256 `e8768b937de2670e74c9dac9ecfbbda5738b9c5d5718b3633333ef33c7808d3b`。実装 `b6951830bdcfc64e62d48eec38cee2214f75f604`。既存279件単体PASS。key-binding.mjs原本とV4実行署名契約を使用する。
- 既存register_signing_keyは公開鍵の差替え・全鍵一括無効化を行う（0601266の実関数観測）。今回変更しない。鍵材料正本は既存registryのみ。rootの実設定・本番鍵発行は別承認。

## 2. 正式契約（段階1）

新規package `growth-applied-delivery-key-enrollment-v1`。登録認可・鍵保有証明・失効認可を別domainに分離する。署名元バイトは UTF-8 domain + NUL + JSONの固定順配列。Ed25519 SPKI DER 44バイトの正規標準base64を要求し、SHA256は既存fingerprintと一致。署名は64バイト・正規unpadded base64url。body、envelope、expected、configは厳密plain shape、accessor/proxy/余分なfieldを拒否。整数時刻はUTC epoch秒。IDは非nil小文字UUID、鍵IDは `r37c-v4:` + 非nil UUID。Civilization IDは既存契約と同じUTF-8制約。

- 共通対象（固定順）: deployment, key_binding_id, signing_key_id, spki_sha256, purpose, role_code, binding_id, civilization_id, persona_user_id。
- 登録 `persona-r37c-key-enrollment-v1`: version、共通対象、valid_from_epoch, valid_until_epoch, enrollment_id, management_operation_id, root_version, root_fingerprint, issued_at, expires_at。
- 保有証明 `persona-r37c-key-possession-v1`: version、共通対象、enrollment_id, enrollment_signed_sha256。対象鍵で署名。登録署名digestを固定するため別認可への流用不可。登録認可と同じ時間ゲートで検証。
- 失効 `persona-r37c-key-revocation-v1`: version、共通対象、enrollment_evidence_sha256, revocation_id, management_operation_id, reason, root_version, root_fingerprint, issued_at, expires_at。登録証拠digestは現正本由来を要求する。対象鍵の保有証明は失効では不要（紛失・漏洩時を含む）。
- root設定は deployment, root_version（正整数）, root_fingerprint, public_key_base64, active（trueのみ）を固定。root鍵指紋と対象鍵は別。rootの認証済み設定・現失効照合は外部の管理面責務。要求値から設定・expectedを構築してはならない。
- 登録/失効認可は `issued_at <= now < expires_at`、有効幅最大120秒。即時有効登録のみ（valid_from_epoch <= now < valid_until_epoch）。将来予約登録は未対応。所属有効期間は認可期限とは独立。登録/失効IDと管理操作IDと所属IDは別。許可用途は appointment_management/appointment_admin と execution_operation/既存3roleのみ。
- `signed_sha256 = SHA256(canonical bytes || signature bytes)`。登録証拠digestは `SHA256(UTF8('persona-r37c-key-enrollment-evidence-v1') || NUL || 登録signed_sha256の32バイト || 保有証明signed_sha256の32バイト)`。返却bindingは0601266の12項目shapeに一致し公開鍵材料を含まない。署名元バイト/署名/digestを返し、物理保存は次工程。

## 3. 責任境界・残りのゲート

`verifyEnrollment` / `verifyRevocation` は信頼済みexpectedとroot設定に対する署名・対象・期限・digest照合のみ。正本の読取/真正性、root初期設定・更新・失効、MFA、管理者本人、対象の現binding、認可の単一消費、同一TX、競合・rollback、旧鍵重複、不可逆失効を実行/保証しない。失効済みbindingの管理例外は未承認。既存旧関数の修正・専用owner SQL・V4ポート接続は0601267の次段階で実DDL/ACL/RLS/依存/競合順序を照合してから行う。本番接続・実鍵発行・DB変更・権限付与なし。

## 4. 検証・永続化

合成Ed25519鍵による新規86件と既存279件、計365件。4用途roleの登録/失効、各フィールド改変、独立expected、root設定、不正期間・署名・鍵形式、保有証明差替え、domain分離、既存鍵所属契約接続を試験する。実DB/実Authは未検証。新規3ファイルだけを限定Git保存し、既存29ファイルと参照設計書の実バイトを照合する。設計は別commit、コードは別commit、既存HEAD/index/worktreeを保持する。保存失敗時は確定済みremoteを上書き・force pushせずHOLDする。

R37C_REGISTRY_LIFECYCLE=APPROVED / R37C_ENROLLMENT_CONTRACT=UNIT_ONLY / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / R37C_KEY_BINDING_STORAGE=NOT_IMPLEMENTED / DB_MUTATION=NONE / RELEASE_GATE=HOLD。
