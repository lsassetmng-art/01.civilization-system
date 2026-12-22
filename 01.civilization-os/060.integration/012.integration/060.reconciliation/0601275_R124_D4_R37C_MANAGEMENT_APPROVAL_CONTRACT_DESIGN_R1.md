# R124-D4 R37C — 鍵登録管理面の独立承認署名契約 R1

2026-12-22 JST。0601267 A/B/C 明示GOの正式実装・隔離検証範囲。実root設定、実grant発行、実鍵発行、本番導入は別承認。R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定参照

- 0601274 管理面詳細設計 commit `7d24fd5fa0fcff2dde20613fbc939f9f9c025c8b` SHA256 `6f9bc056a7cac8ec8655537daff1fcb7828e192d2f92f3743064cf89fa7e5b1f`。管理面原本12件・AWS報告照合PASS（ユーザー報告）。実装参照 tip `f66754aed4a4a88a158a3ec49861377c9434d32b`。
- 0601273 保存証拠PG17 SHA256 `1bf308ca8a2b1535b496513d707e3e1ad49b82eaf54e5efbd3fc90c47b623feb`、AWS owner-only PASS（0601274記録）。0601271 enrollment service、0601272 evidence portの実コードおよび0601268 enrollment byte contractを維持。446件既存回帰。既存の同等独立管理面があるかは未証明。

## 2. 独立承認のバイト契約

新規package `growth-applied-delivery-key-enrollment-authority-v1`。0601274の独立二者確認方式を採用する場合に使用する純粋契約であり、既存同等管理面の再利用可否を決めたり、実運用の信頼起点を選択したりしない。二者承認を7操作すべてに適用する保守的な実装判断。本人の自己操作（管理者と対象の同一性）も許可しない。実運用の権限・承認者・緊急経路は別承認。承認者2名の設定に自己署名・既存appointment_admin・HTTP要求を使わない。

固定順共通項目: version,deployment,approval_id,approval_set_id,approval_set_version,approval_set_sha256,issued_at,expires_at。承認有効幅は最大120秒、issued_at<=now<expires_at。登録/操作grantは即時有効の範囲のみ。ID非nil小文字UUID、時刻は正の安全整数UTC epoch秒。7種類の別domain `persona-r37c-management-{kindのunderscoreをhyphenに変換}-v1`。

- root_initialize: root_version=1,root_fingerprint,public_key_base64,purpose=r37c_key_enrollment_authority。
- root_rotate: 同root項目＋prior_root_version,prior_root_fingerprint,prior_root_evidence_sha256。versionは直前+1、異なる鍵。現/旧rootの署名だけでは承認不可。旧root失効と新root有効化は後続の同一TXで実施する。
- root_retire: root_version,root_fingerprint,root_evidence_sha256,reason。失効解除domainなし。
- grant_issue: grant_id,binding_id,civilization_id,persona_user_id,scope=enroll/revoke/enroll_revoke,valid_from_epoch,valid_until_epoch。
- grant_revoke: grant_id,binding_id,civilization_id,persona_user_id,grant_evidence_sha256,reason。
- operation_issue: operation_ref,kind=enroll/revoke,expected,manager,grant_evidence_sha256,root_version,root_fingerprint,valid_from_epoch,valid_until_epoch。expectedは0601268の既存13項目（enroll）または13項目（revoke）をそのまま採用し、既存signedBytesで値を検証する。managerは0601271の6項目。operation_ref=expected.management_operation_id。対象キーとroot/承認鍵は独立。
- operation_cancel: operation_ref,kind,operation_evidence_sha256,manager,subject（binding_id,civilization_id,persona_user_id）,reason。元操作digestと本人を固定し、取消の単一性・現状態は後続DBの責務。

署名元: UTF8 domain + NUL + UTF8 JSON固定順配列。expected/manager/subjectは既存固定順の内側配列。body/envelope/expected/policyは厳密plain shape、getter/proxy/余分な項目拒否。公開鍵は正規Ed25519 SPKI DER44bytes/base64、fingerprint=SHA256(DER)。承認setは deployment,approval_set_id,approval_set_version,active,approver_a,approver_b（各本人3項目＋public_key_base64,fingerprint）。active=trueだけ、両者の3本人項目と鍵は全て別。set digestは専用domain+NUL+固定順配列（deployment,id,version,approver_a配列,approver_b配列）SHA256。署名A/Bは同じ操作バイトへの独立64byte Ed25519署名、正規unpadded base64url。両者の順序を固定。署名者とgrant対象/操作管理者/操作対象は別人、root変更の新旧鍵・操作対象鍵と承認鍵は別。expectedの全バイト一致を要求。evidence digest=SHA256(UTF8('persona-r37c-management-evidence-v1')||NUL||canonical bytes||signature_a||signature_b)。返却は証拠のみ、release/execution_authorized/configuration_authorizedは常にfalse。

## 3. 境界と残りのゲート

trusted configとexpectedは独立して確認済みの管理面からのみ取得する。署名契約はconfigの設定経路、現失効、実本人/MFA、承認者の組織権限、現root/grant/操作/元証拠のDB存在、単一消費、同一TX、競合、監査を証明しない。管理面DB実装前に既存同等正本・承認起点を確認し、重複正本を作らない。既存root/grant/operationと同一ロックを使用する必要がある。全現root・承認set・対象鍵の相互独立性、退役後の再設定/障害復旧、緊急停止時の独立認可経路は別の実運用ゲート。旧root自身から後継を生成・許可しない。実rootと承認setは未構成。実際の署名・実権限付与・DB変更なし。

## 4. 検証と保存

新規69件の合成署名試験（7操作、独立expected、二者署名/順序、root世代・鍵一致・自己承認拒否、grant/操作本人独立性、scope/期限、nested shape、既存enrollment契約接続）。既存446件と合わせ515件。既存53ファイルを実バイト照合し、新規3ファイルのみ限定Git保存、設計書は別commit、HEAD/index/既存作業を維持、実blob SHA256を記録。静的/単体のみ、AWS実行・実DB・Auth・実root設定なし。

R37C_MANAGEMENT_APPROVAL_CONTRACT=UNIT_ONLY / R37C_ENROLLMENT_AUTHORITY_PHYSICAL=NOT_IMPLEMENTED / R37C_APPROVAL_SET=NOT_CONFIGURED / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / RELEASE_GATE=HOLD。

## 5. 独立承認経路の対象限定実確認とGO判定（2026-12-22 JST）

ユーザーGO「なるべくまとめて」により署名契約・既存経路確認・判定を同一配布に統合。実設定・実発行・本番適用の別承認は維持。

### 確定した観測

- PersonaOS実DBのpg_catalogのみを既存Supabase連携でSELECT。対象7スキーマ（personaos,persona_admin,persona_r37c_keys,civilization,civilization_auth,integration,public）のうち personaos,civilization,integration,public が存在。名称が approv/authoriz/root/grant/appoint/signing_key/key_binding/handoff/identity_binding に一致する関係5件、関連名関数8件（関数側には verify_persona_session を追加）を取得。アプリ行、認証情報、秘密鍵、DB変更なし。対象限定検索であり他スキーマ・任意命名・外部管理経路の不存在を証明しない。
- 関係: civilization.lifeos_auth_handoff (LifeOS用handoff、RLS/force)、civilization.nation_read_authorization (nation読取認可)、personaos.persona_signing_key (RLS/force)、personaos.signing_key_registry (RLS/force)、personaos.world_signing_keys (RLSなし)。独立承認set/鍵管理専用grant/管理操作の同等正本はこの範囲で確認されず。既存登録関数 register_signing_key MD5 84ffda988c7eb3cba8e6508bfec47df4 は既知の旧鍵管理。root_signed_pubkey列は存在するが、独立承認者二名・現承認set・取消・MFA・単一消費を示す根拠ではない。LifeOS handoffやnation読取認可を代替としない。
- 固定実装commit f66754aed4a4a88a158a3ec49861377c9434d32b をGitHubで直接取得。以下3つの実ファイルのGit blob SHA1を確認（保存ランナーで内包原本と再照合）。
  - growth-applied-delivery-execution-appointment-storage-v4/persona-execution-appointment-storage.sql : 2935d70f5a9b3096c4cf00fd1aaffc9001f62bbc。既存session verifierと appointment_admin の現任命を照合する。鍵管理専用二者承認の同等性は証明しない。
  - growth-applied-delivery-key-enrollment-service-v1/enrollment-service.mjs : 601cccb38e4c42ca565d849077d88e9f0d4fd078。readOperation/readRoot/checkManagerは独立owner portの責務であり、その正本を実装していない。
  - growth-applied-delivery-key-registry-storage-v1/registry-storage.sql : ab07a7c4958b4036192a7c3fc039b355005a52ce。既存鍵材料・所属・認可消費・失効の保存基盤。独立承認setの真正性を保証する管理面ではない。
- 同固定commitの authority-boundary-evidence-v1/authority-catalog.sql はGitHub取得404。過去のTermux局所原本確認はあるが今回remote取得は不可。GitHub default branchの対象限定検索（approval_set,dual_control,root_signed_pubkey,manager_grant,appointment_operation_approval、設計・実装2repo）は全て0件。既知識別子でも0件なので索引結果は不存在証明に使用しない。

### 判定と責任

R37C_EXISTING_INDEPENDENT_APPROVAL_ROUTE=NOT_PROVEN（未証明、存在しないとは判定しない）。R37C_AUTHORITY_DB_GO=HOLD。既存registry/任命/authの用途は変更しない。今回の署名契約は独立二者承認を必要とする条件付き正式契約として保存できるが、管理面物理書込、実承認set設定、root発行を許可しない。代替経路を選ぶ場合はオフラインの独立した二者承認setの初期信頼設定（承認set自体の設定主体・真正性・失効/復旧・職務分離・監査）を設計確定し、隔離DBと実行認可から切り離して検証する。既存同等経路の証拠が得られれば再利用を優先。実root/実grant/実鍵/本番は別承認。追加の全件Git検索やTLS検証無効化は行わない。
