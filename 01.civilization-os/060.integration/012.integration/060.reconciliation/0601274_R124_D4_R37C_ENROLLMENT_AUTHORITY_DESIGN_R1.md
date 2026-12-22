# R124-D4 R37C — 鍵登録管理面・現root・管理者grant・管理操作の設計 R1

2026-12-22 JST。0601267 A/B/C 明示GO承認済。実装・隔離検証のみ。本番導入、実root初期設定/変更、実鍵発行、実grant発行は別承認。R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定根拠と今回のAWS確認

- 0601271 enrollment service design、commit `5455b2583194df8298eeda4c6707604ff8c6164b` SHA256 `feaad5825aa711a66eab6a87cef097d15df97daeb3fddb1bda8806b5d9e7c5e8`、実装 `92d833576bd6d66789e6f5e646c6624fc51901c8`。
- 0601272 registry evidence design、commit `985fef76bcd56b6597498eebc79ce5ad2a9fc01c` SHA256 `449464023d879f7dd8bacfbda9d391414a5678f69e493bf99cea97da15c32b99`、実装 `c3135df5a943ceb26d29d0cc259a83179f4603e8`。446件の単体/静的/模擬試験とGit保存はユーザー報告でPASS。
- 前回実行器 `R37C_EVIDENCE_PG17_R1.sh` とユーザー再添付 `(1).sh` の実バイト一致確認。保存予定だった設計 suffix `R124_D4_R37C_EVIDENCE_PG17_DESIGN_R1.md` SHA256 `1bf308ca8a2b1535b496513d707e3e1ad49b82eaf54e5efbd3fc90c47b623feb`。前回のGit commit表示は未添付なので、本書保存時にsuffixを一意に解決してupstreamの実blobと統合コードを照合する。
- AWS報告 `R22_R124_D4_R37C_EVIDENCE_PG17_9jUJObfW.txt` SHA256 `420c7f30ae1db5bb706fe20da8166386f081bf52f56024614f928eb26f04e3cb`。2026-12-22 13:20 JST開始。346–374,398–421行：未承認導入拒否・導入rollback・private ACL・4用途の登録/失効証拠・不正読取・期限切れrollback・再起動・隔離cleanup、既存3サービス同一PID、RPM/ランタイム/IAM維持、リモートログhash、local exit 0。`FINAL_RESULT=PASS_R37C_PG17_REGISTRY_EVIDENCE_OWNER_ONLY`。owner SQLのみ、Node実接続/実Auth/管理面/本番を証明しない。報告本体はGit公開しない。
- 0601268 `enrollment.mjs` 実コード：expectedEnrollment は deployment,key_binding_id,signing_key_id,spki_sha256,purpose,role_code,binding_id,civilization_id,persona_user_id,valid_from_epoch,valid_until_epoch,enrollment_id,management_operation_id。expectedRevocation は共通9項目＋enrollment_evidence_sha256,revocation_id,management_operation_id,reason。root 5項目は deployment,root_version,root_fingerprint,public_key_base64,active。0601271 service は manager 6項目と独立 operation/root/checkManager を同一Persona TXで要求する。0601272 `bindRegistryStorage` はowner限定で lifecycle lock、書込、readback、freshのみ、COMMIT/接続/認可なし。既存V4任命portは別TX registry callの可能性があり、本設計の完了をもって実行認可としない。

## 2. 正本と責任の分離（詳細設計）

PersonaOSは鍵管理の唯一の正本。既存 `personaos.signing_key_registry` と `revocation_list`、`persona_r37c_keys.authorization_consumption/key_binding/binding_revocation` を維持。CivilizationOSは本人binding・handoff・Civilization sessionの正本のみ。管理者grantは5つの配送事案権限を兼ねず、既存 appointment_admin は鍵管理認可者の証明にならない。

同等の独立登録信頼起点・管理者grant正本が既存にある場合は、実コード・所有権・用途・失効・ロック・初期設定承認の証拠を照合して再利用する。提供原本で確認できた既存 registry/任命管理契約からは同等性が証明できていない。root_signed_pubkey や world_signing_keys の名前だけでは使用しない。未確認を不存在と扱わない。以下は既存の同等正本が証明できない場合に採用する独立管理面の論理契約。名前は候補であり、物理DDLの実装前に既存スキーマ/権限を確認して固定する。任意GUC、HTTPのexpected、owner接続の公開、単純なフラグでの代替は禁止。

### 2.1 root履歴（root_revision / root_retirement）

鍵登録認可の信頼起点だけを保持する。V4運用鍵の材料正本を複製しない。deploymentごとに正整数の単調増加version、Ed25519 SPKI DER標準base64公開鍵と再計算SHA256、用途 `r37c_key_enrollment_authority`、前versionと前証拠digest、独立した設定承認の参照/digest、記録時刻を固定。version/公開鍵/指紋を上書きしない。失効は一意の追記証拠で不可逆。現rootは有効化済みで未失効の一つのみ、0件/複数/不一致/不明は拒否。旧rootの公開鍵・証拠は過去署名検証に保持し、新規認可には使用しない。通常のenrollment/revokeにはroot追加/変更/復活権限を与えない。秘密鍵をDB/Git/ログ/Termuxへ格納しない。

root初期設定・rotation・緊急停止の実運用は別承認。既存の独立管理面の承認経路を証明できる場合に限り接続する。証明不能ならオフライン専用認可鍵と、これとは独立した管理承認・二者確認による固定設定を別承認で導入する。旧root自身の署名だけによる後継root変更、自己承認、時刻だけでの自動昇格は禁止。設定承認の真正性を検証する実経路がない限り空の状態から有効rootを作らない。隔離試験は合成鍵・隔離設定のみであり、本番rootの発行ではない。

### 2.2 管理者grant履歴（manager_grant / manager_grant_revocation）

独立した鍵管理専用grant。grant_id, deployment, binding_id, civilization_id, persona_user_id, scope（enroll/revokeの明示許可）, valid_from/valid_until, grant承認参照/digest, recorded_at を固定し、失効は一意の追記証拠。現sessionはgrant自体に固定せず管理操作に固定する。対象外用途・別deployment・期限切れ・失効・本人不一致・曖昧な複数grantは拒否。grantの発行/失効は通常鍵登録サービスとは異なる独立管理承認経路に閉じ、自己grant・既存任命からの自動昇格を禁止。具体の承認者・信頼起点は既存管理面が証明されるか別の初期設定承認があるまで未構成とする。

### 2.3 管理操作（management_operation / cancellation）

登録署名を受け付ける前に、独立管理面の確定した操作を追記専用で保存する。operation_ref は署名内 management_operation_id と一致。kind は enroll/revoke固定。deployment、署名契約のexpected全項目（上記）、管理者6項目（binding_id,civilization_id,persona_user_id,civilization_session_id,persona_session_id,grant_id）、操作作成の認可証拠参照/digest、操作有効期間、発行時root version/fingerprintを固定する。操作作成側は対象bindingと現grantを独立に検査する。要求された登録署名から操作を自動生成して独立expectedとしない。登録は新規key_binding_id/signing_key_id/enrollment_id、対象・用途・期間・指紋を固定。失効は既存所属正本から登録digest・鍵ID・本人・用途・指紋を独立取得し、revocation_idと理由を別途認可して固定。失効後の再読取も同じ不変所属証拠に基づく。管理操作のキャンセルは不可逆の追記証拠。未消費操作の有効性と、同一TX内で消費された後の一致確認を区別する。既存 authorization_consumption の管理操作ID一意性を再利用する。別の消費正本・成功フラグは持たない。操作発行/取消は管理面に閉じ、通常サービスのruntime roleには付与しない。管理者と対象が同一の場合の許否は0601267で明示されていないため、自己登録/自己grant禁止の原則を維持し、個人の操作キー登録を自己承認と混同しない。具体の同一人物操作は承認者独立性が確定するまでHOLD（別承認の運用ルール）。

## 3. 既存サービスへの厳密接続

`readOperation(ref)` は上記保存済み操作・grant参照・現binding証拠を取得し `{operation_ref,kind,expected,manager}` を既存契約どおり返す。未実行段階では未消費を確認し、書込後の同一TXでは今の認可消費行との一致だけを許す。別TXで既に消費済みなら拒否。`readRoot(deployment)` は現rootだけを既存5項目で返し、操作発行時root・署名rootと一致させる。`checkManager(ref,claims)` は外部検証済みclaimsのaal2/sub/session_id、現Persona sessionの正本、現grant・操作期限・取消の不存在を確認し既存6項目を返す。署名認可者rootと管理者grantは別責任。要求echo不可。既存 `integration.private_verify_persona_session_v1(jsonb)` はV4原本でMD5 `375ba4ac3b8b9a4c316602b538b81972` を要求している。現session確認の候補であり、実owner/ACL/返却・失効時の排他が証明されるまで実接続しない。Civilization側既存 `lock_persona_binding_subject_v1(text)` MD5 `f19d95779ba047890bae69273d2c6048`、`resolve_persona_binding_v1(text,uuid)` MD5 `91eb47edfc349028ab08cffac4610d18`、V4対象lockの実コードを参照。既存V4役割を鍵登録に転用せず、必要最小限の専用入口を追加する。

## 4. 同一TX・権限・最終検査

Persona TX（READ COMMITTED）→既存 lifecycle `pg_advisory_xact_lock(12400421002::bigint)` → root/grant/operation/鍵材料/所属の固定順の確認・必要なロック→既存任命ロックが必要な時は(124004,21001)→Civilization actor/target lock。root/grant/operationの発行・変更・失効・取消も同じlifecycle排他を最初に取得し、逆順を禁止。対象・管理者のbindingロック順も全接続で一致させ、既存session/identityの失効経路と両立することを実並行試験で確かめる。権限を有する管理変更経路のうち一つでも同じ規約に従わない場合はHOLD。

既存 `bindRegistryStorage` は owner_ok を要求するため、そのままruntime loginに公開しない。管理面ownerと既存storage ownerを分離した非公開SQL capability設計（固定入口、完全schema修飾、最小権限、専用NOLOGIN役割、runtimeには直接DML/owner membershipなし）を実装時に確定する。登録/失効別roleと固定TLS接続、PID/xid継続性、実root/管理者/対象の最終再照合、既存 `require_storage_fresh_v1` のSQL時計検査をCOMMIT直前に行う。根拠なく SECURITY DEFINER や service_role で権限を迂回しない。既存owner-only SQLは変更せず、必要な場合は新versionを設計/回帰する。外部Authと2DBの分散原子性は主張しない。確定後の失効は確定履歴を消さない。COMMIT結果不明は再送禁止、独立正本読取で解決する。

## 5. 次工程と検証ゲート

1. 現root・grant・操作の厳密署名/承認証拠契約（発行・失効・取消別domain、独立承認、固定shape）と、既存同等正本の再利用可否を実コード/設計原本から対象限定で確定。実設定/実発行は不要。承認経路未確定なら物理書込の活性化なし。
2. 管理面owner-only SQL、追記専用履歴・単一現root・grant/operationの期間/取消・認可消費連結、ACL/RLS・同一TX、専用read shapeを正式実装。既存ownerとの最小capabilityおよび実session/binding lockを検証。
3. AWS隔離PG17：導入gate/rollback、rootなし/複数/旧root/失効/rotation、grantなし/期限/失効/別deployment、操作改変/取消/再利用、現root/現grantの同時失効 vs 登録、別TX拒否、4用途、旧registry互換、証拠一致、再起動、cleanup。実TLS/Node経由の正常・異常、実Auth導入前の独立検証、V4任命統合へ。

この段階は設計保存のみ。管理面実装、独立信頼起点の選定・設定、既存管理面の実ソース同等性、実Auth、配送承認消費DB、正常日回帰、物理DB分離、UIは未完了。別承認を飛ばさない。R37C_EVIDENCE_PG17_OWNER=PASS / R37C_ENROLLMENT_AUTHORITY_PHYSICAL=NOT_IMPLEMENTED / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / DB_MUTATION=NONE / RELEASE_GATE=HOLD。
