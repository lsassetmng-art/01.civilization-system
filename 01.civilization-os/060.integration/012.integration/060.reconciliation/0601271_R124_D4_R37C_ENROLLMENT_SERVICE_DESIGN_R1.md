# R124-D4 R37C — 鍵登録・失効認可サービス R1

2026-12-22 JST。0601267 A/B/C 明示GO承認済。本番導入・実鍵発行は別承認。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定根拠・AWS確認結果

0601269 鍵保存基盤設計 commit `cd790d8a4b1b7cbfa15988ecd4be9703d69598ca` SHA256 `15440f2229e671b764aa4c0406c5d2e820ba9837ff1ce510179dd3c6ba0d7e34`、実装 `1ac7e344a8a6f0bbc419ffc5ea5ced94d0770fa4`。0601268署名契約と0601267承認内容は変更しない。前回PG17ランナー設計・4実装ファイルは既存原本に対し実バイト照合する。PG17実行報告 `R22_R124_D4_R37C_REGISTRY_PG17_4mLir5Ld.txt` SHA256 `a681d5277b1c4bb979dfe25ff046759633064b93d73921b4049078047fea2cbb`。2026-12-22 06:58 JST開始。報告347–368,391–415行で未承認導入拒否・rollback・private ACL・署名fixture・実並行単一消費・旧行ACL・再起動・cleanup、既存3サービス同一PID・RPM・ランタイム維持、リモートログhash、local exit 0を確認。`FINAL_RESULT=PASS_R37C_PG17_REGISTRY_OWNER_STORAGE_ONLY`。合成署名のowner storage試験のみ。実root/実Auth/全4用途のDB書込、本番互換性の証明ではない。実行報告の原本は添付として保持し、保存スクリプト内に固定して必要markerを検査する（報告本体はGit公開しない）。

## 2. 実装の責任境界

新規 `growth-applied-delivery-key-enrollment-service-v1`、2つの固定factory `createEnrollmentService` / `createRevocationService`。依頼は authorization, accessToken, handoffRef, operationRef（管理操作UUID）、登録のみ proof/publicKeyBase64。要求由来のroot/expected/role/任意SQLは禁止、厳密plain shapeを深く固定する。独立root署名・PoP・時刻・用途・本人の照合は既存0601268のverifyEnrollment/verifyRevocationを呼ぶ。新しい鍵正本や署名形式は作らない。authVerifierは信頼済み構成で現access tokenを検証して `{sub,session_id,aal}` を返す（正規化adapterは後続）。aal2、managerのpersona本人/sessionと同一を要求。既存管理面の独立認可・grant確認が必須であり署名やJWTだけで許可しない。

Persona begin -> lockLifecycle（既存 `pg_advisory_xact_lock(12400421002::bigint)` を最初に取得、true）-> readOperation(operationRef) `{operation_ref,kind,expected,manager}`。kindは固定enroll/revoke、expectedは0601268の署名契約の独立管理操作入力と現所属正本から得た値、managerは `{binding_id,civilization_id,persona_user_id,civilization_session_id,persona_session_id,grant_id}`。失効では署名済み要求値ではなく現所属の登録digestと対象を照合し、失効後にも同一TX内で既存管理操作・不変所属証拠の再読取ができること。管理操作ref=署名内management_operation_id。readRoot(deployment)は現行rootの真正な設定・失効状態を保持し、0601268の5項目を返す。checkManager(ref,claims)は現session/MFA/独立鍵登録認可者grantを検査した管理者6項目を返す。鍵管理専用grant、root初期設定・rotation・失効の管理面物理原本/ロックは未実装であり、要求値echoや任意GUCでの代替禁止。権限確定までruntime有効化禁止。

Civilization begin -> actor(handoffRef,managerのgrant_id除外5項目) は現handoff/session/本人bindingをlockし5項目を返す。target({binding_id,civilization_id,persona_user_id})は対象の現bindingをlockし同じ3項目を返す。旧任命ロックが必要な場合はlifecycle後、Civilizationロック前に取得（逆順禁止）。既存R31の実関数/権限と対応する物理portは後続で照合。初回検証、Civilization確認後のroot/署名再検証、書込前Auth/manager再検証を要求する。Persona `storeEnrollment` は `{canonical_bytes_hex,signature_hex,proof_bytes_hex,proof_signature_hex,public_key_base64}`、`storeRevocation` は `{canonical_bytes_hex,signature_hex}` を0601269の固定SQLに変換し、key_binding_idを返す。Ed25519検証済み元バイトのみ渡す。DB接続・権限・SQLは本パッケージで変更しない。

readStoredEvidence(authorization_id) は実際の認可消費/所属/registry/失効行から厳密な証拠を読み、kind、key_binding_id、signing_key_id、authorization_id、management_operation_id、root_version、root_fingerprint、signed_sha256、proof_sha256（失効null）、enrollment_evidence_sha256、spki_sha256（実公開鍵再計算）、purpose、role_code、binding_id、civilization_id、persona_user_id、登録のみvalid_from_epoch/valid_until_epoch、registry_enabled/registry_active/registry_revoked/binding_revoked/registry_revocation_existsを返す。欠落・複数・型/値不一致・署名元バイト不整合は拒否。書込後に独立読取、Civilization、Auth/manager、root/署名、再読取と時間を再確認し、Persona COMMITのみ実行する。物理portは管理認可/root/対象binding/鍵ライフサイクルロックをcommitまで保持し、SQL時刻/セッションを最終検証すること。現rootの真正な排他が成立しない場合はHOLD。外部AuthとDB間の分散原子性は主張しない。

COMMIT送信前は失敗時Persona ROLLBACK、Civilizationは常にROLLBACK、両接続close。COMMITの明確な応答のみCOMMITTED、応答不明・異なる応答はCOMMIT_UNKNOWN（再送なし・独立証拠読取で解決する後続工程）。確定後cleanup不備は確定結果を変更せずcleanup_confirmed=false。rollback/cleanup不明はCLEANUP_UNCONFIRMED、通常拒否はREJECTED。返却は確定時の最小証拠ID/digestのみ。token、署名原本、公開鍵、個人ID、内部例外は返さない。release/clearance/execution_authorized/dispatch_resumeは常にfalse、retry_allowed=false。

## 3. 検証と永続化

合成署名・模擬portの43件（4用途の登録/失効8件、入力改変、独立expected/認可/root、MFA、binding、期限、書込/読取/rollback不備、結果不明COMMIT、cleanup）。既存378件と合わせ421件。PG17 owner storageの既存報告を固定し、実装依存41ファイル（既存37+PG17ランナー4）をlocal/remote照合、新規3ファイルのみGit限定保存。設計/実装別commit、実blob SHA256、既存HEAD/index/worktree保持。新規サービスは実Auth・root管理面・DB/TLS capabilityが未接続。実DB連携の正常/異常・並行・失効・全用途・再起動をAWS隔離環境で検証してから次工程へ。本番導入・鍵発行・権限付与はしない。

R37C_REGISTRY_PG17_OWNER=PASS_PRIOR_REPORT / R37C_ENROLLMENT_SERVICE=UNIT_ONLY / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / R37C_KEY_REGISTRY_LIVE_PORT=NOT_IMPLEMENTED / R37C_RUNTIME_AUTHORIZATION=NOT_IMPLEMENTED / R37C_CONSUMPTION_DB=NOT_IMPLEMENTED / RELEASE_GATE=HOLD。
