# R124-D4 R37C — V4 鍵所属照合契約 R1

2026-12-21 JST。0601265の物理拡張方針を基準とする。実DBは読み取り専用メタデータ確認のみ。本番導入・鍵登録・権限付与の承認ではない。RELEASE_GATE=HOLD。

## 1. 実コード根拠と境界

- 0601265 `R124_D4_R37C_REGISTRY_BINDING_DESIGN_R1.md`、commit `aeb03e02b9edcf7407ecf48a7f69db8c53b935fe`、SHA256 `b61baded322fcb109c9bd966aae938c1b58982a3d65cf16c509b2d4fa3954d93`。0601264専用port設計、実装commit `b0eb9aa73b70fc0adb0c720d1797c345841026d7`。旧R30原本未回収。
- PersonaOSの既存Supabase連携で、対象5関数の `pg_get_functiondef` と `md5(prosrc)` のみをSELECT。アプリ行、鍵値、認証情報の読取なし、DDL/DMLなし。前回確認した5関数のMD5と一致。

| 関数 | body MD5 | 実コード確認結果 |
|---|---|---|
| personaos.register_signing_key | 84ffda988c7eb3cba8e6508bfec47df4 | 同一鍵IDのalg・公開鍵をON CONFLICTで更新可能。p_set_active=trueの場合、他の全鍵を無効化する。 |
| personaos.get_signing_public_key | 79861c36190320ee5792de22dca3badc | world_signing_keysを参照し、ACTIVE/RETIREDを返す。V4の所属・失効照合ではない。 |
| civilization.activate_signing_key | 4a7a7eb238adb23380f29b34b58c4b17 | persona_signing_keyを更新する。registryの更新ではない。 |
| civilization.compromise_signing_key | 7693813229633221e605167e5aa2cd58 | 同表のis_compromised、is_active、retired_atを更新する。 |
| civilization.retire_signing_key | dcbf540e2728d964243132e520f49356 | 同表のis_active、retired_atを更新する。 |

既存関数をそのままV4専用登録/照合として使用しない。管理鍵と操作鍵の両方にis_activeを要求する一方、旧登録関数は一括無効化するため、正式接続には鍵用途ごとのライフサイクル分離が必要。既存鍵の自動昇格や失効済み鍵の再有効化を認めない。今回の契約層は独立し、既存DB関数・鍵・ACL・行への変更なし。

## 2. 恒久的な照合契約

`verifyAppointmentKeyBindings(body, ownerRead, config, now)` は既存の `appointmentBytes` と `fingerprint` を再利用する。bodyの正規形式と署名有効時間、deployment、設定済管理公開鍵の指紋、ownerReadの厳密なshapeを検証する。管理鍵と対象操作鍵は各々次の独立取得データを使用する。

- registry: signing_key_id, alg, public_key_base64, is_enabled, is_active, is_revoked, revoked_at。ed25519、有効/active、未失効、revoked_at NULL、公開鍵はV4用の正規SPKI DER 44バイト・標準base64。鍵指紋は既存関数で再計算する。旧形式を推測して変換しない。
- binding: key_binding_id, signing_key_id, spki_sha256, deployment, purpose, role_code, binding_id, civilization_id, persona_user_id, enrollment_evidence_sha256, valid_from_epoch, valid_until_epoch。用途はappointment_management/ execution_operation、役割はappointment_admin/対象の新規3役割。本人3識別子・用途・鍵・deployment・有効期間を一致させる。管理/対象で鍵ID、所属証拠ID、鍵指紋、登録証拠digestを共用しない。
- binding_revocation_exists、registry_revocation_exists: 各正本の確認でfalseが得られた場合のみ可。欠落/不明は拒否。

戻り値は現行サービスの `expectedKeys` 6項目に完全一致する。署名そのものは既存V4サービス、失効対象の元任命との一致は既存V4保存契約が担う。登録証拠digestの形式・独立性を検証するが、登録認可署名の真正性をこのモジュールだけで証明しない。外部リクエストからownerReadを生成することは禁止。実DBの行存在、ロック、鮮度、複数行曖昧性、認可済登録証拠の根拠は次の専用owner portの責務。現在のappointment-pg.mjsにはまだ接続しない。

## 3. 未確定のライフサイクル・物理実装ゲート

既存registryを公開鍵材料の唯一の正本として維持し、用途所属を参照で追加する。既存の全鍵一括無効化がV4専用鍵に及ばないよう、既存経路の用途境界を確定する必要がある。管理/操作鍵の独立有効化、所属確定後の公開鍵差替え拒否、失効の不可逆性、登録権限・登録証拠の信頼起点、既存鍵登録関数と専用経路の競合制御が実装前の必須決定事項。推奨: 既存経路の有効化対象を旧用途のみに限定し、V4専用登録/失効を別入口にする。用途所属証拠は追記専用。既存鍵登録・失効の全書込経路とRLS/ACLを照合し、既存動作の回帰を隔離PG17で証明するまで移行しない。現任命の署名用管理鍵を無条件で自己登録の信頼起点にしない。本番鍵の登録、変更、無効化は実施しない。

## 4. 保存・試験

既存213件の回帰に加え、合成公開鍵・owner readによる新規66件の単体試験。3権限の任命/失効、本人/用途/鍵指紋、独立性、時刻、失効、欠落、改変、accessor/proxy拒否。実DB接続・実データ・SQL導入・実Auth・AWS UIは試験範囲外。新規packageのみGit限定保存する。旧実装の置換なし。実行承認・本番移行・正常日確定回帰は別ゲート。

R37C_KEY_BINDING_CONTRACT=UNIT_ONLY / R37C_KEY_BINDING_STORAGE=NOT_IMPLEMENTED / R37C_REGISTRY_LIFECYCLE=DESIGN_GATE / R37C_RUNTIME_AUTHORIZATION=NOT_IMPLEMENTED / RELEASE_GATE=HOLD。
