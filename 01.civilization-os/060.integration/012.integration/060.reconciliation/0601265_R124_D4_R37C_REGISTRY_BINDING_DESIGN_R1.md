# R124-D4 R37C — 既存鍵registry実カタログ確認・用途所属拡張設計 R1

2026-12-21 JST。5権限分離設計は承認済。本書は実カタログの確認結果および次の物理実装方針であり、鍵の登録、失効、権限付与、本番移行の承認ではない。RELEASE_GATE=HOLD。

## 1. 確認済み根拠

- R37C鍵registry R3実行報告 `R37C_REGISTRY_CATALOG_R3_20261221_130433_ZZcsMkeAFR.txt` SHA256 `8624117ec1b35343c19ab1db3f8341fa998272479207402e857ab8f3050ed8e6`。Git grep TIMEOUT、tree取得125件（限定ディレクトリのみ）、DBはTLS_OR_CERTIFICATE・guard未到達。ソース・DB変更なし。R3の失敗は鍵表不存在を意味しない。
- 2026-12-21、既存Supabase接続で名称 PersonaOS のプロジェクトに限定し、pg_catalogへのSELECTを2回実行。実表の列/制約、関連関数の引数・body MD5、関連FK、ACLを取得した。ERP接続、アプリケーション表の行読取、公開鍵/秘密鍵値の読取、DDL/DML、認証設定変更なし。Termux TLSの復旧を意味しない。
- 0601264 専用port設計 `671c17e19f0e30c45e0ef37303cc48950618ebfd986657ac34c16830070a8649`、設計commit `d9bd18dab0d5a38cb4c331f6c4922112b7739d33`、実装commit `b0eb9aa73b70fc0adb0c720d1797c345841026d7`。0601263 任命サービス設計 `fd9e9f7afacf487434d9833505f52b3ee89bc53e7e13237f00f9f3d8abddc8df`。配布原本の `appointment-pg.mjs`（SHA256 `97f89b6bf4e33ea118d77c62d77341cf292ca6a135402dbac5e96075537b7a79`）および `appointment-service.mjs`（SHA256 `45ea2d4f19bff1158e69a896256ed52c3440d57fb2cd4d46c1b6125b981cc276`）に従う。旧R30原本は未回収。

## 2. 実カタログの観測結果（列定義であり実データではない）

| schema/table | 役割・観測事項 | RLS / FORCE RLS |
|---|---|---|
| personaos.signing_key_registry | PK signing_key_id、公開鍵・有効/失効フラグ | true / true |
| personaos.revocation_list | PK revocation_id、kind、pack_id、signing_key_id、reason、revoked_at | true / true |
| personaos.persona_signing_key | PK key_id、public_key、is_active、is_compromised、created_at、retired_at。persona_snapshotからFKあり | true / true |
| personaos.world_signing_keys | PK key_id、world、public_key、status、created_at、retired_at、revoked_at、rotation_of。world/key unique | false / false |
| personaos.sign_log | PK run_id、world、event_id、key_id、canonical_hash、created_at | false / false |
| personaos.persona_snapshot_revocation | snapshotの失効記録 | true / true |

signing_key_registryの全10列（NOT NULLは必須を意味し、値の意味や正当性を証明しない）:

| 列 | 型 | NOT NULL |
|---|---|---|
| signing_key_id | text | true |
| root_signed_pubkey | text | false |
| is_enabled | boolean | true |
| created_at | timestamptz | true |
| alg | text | false |
| public_key_base64 | text | false |
| is_active | boolean | true |
| is_revoked | boolean | true |
| revoked_reason | text | false |
| revoked_at | timestamptz | false |

PKのみ観測。registry、world_signing_keys、sign_logの直接table ACLはpostgresとservice_roleのみ観測。persona_signing_keyとrevocation_listにはanon/authenticated SELECTも観測。実効権限、RLS policy、schema公開範囲は未評価。RLS無効だけから外部公開を断定しない。関連列検索（personaos/civilization、指定の鍵関連列名）では pack_manifests/persona_packs の signing_key_id も検出、V4の本人/用途/鍵指紋の完全な対応表は未確認。全schema・全命名の不存在証明ではない。

| 観測関数 | 引数 | body MD5 | SECURITY DEFINER |
|---|---|---|---|
| personaos.get_signing_public_key | p_world text, p_key_id text | 79861c36190320ee5792de22dca3badc | true |
| personaos.register_signing_key | p_signing_key_id text, p_alg text, p_public_key_base64 text, p_set_active boolean | 84ffda988c7eb3cba8e6508bfec47df4 | false |
| civilization.activate_signing_key | p_key_id text | 4a7a7eb238adb23380f29b34b58c4b17 | false |
| civilization.compromise_signing_key | p_key_id text | 7693813229633221e605167e5aa2cd58 | false |
| civilization.retire_signing_key | p_key_id text | dcbf540e2728d964243132e520f49356 | false |

関数本体・既存失効処理の意味は未確認。body MD5と引数だけではV4の認可に再利用できることを証明しない。

## 3. 物理拡張方針（次回実装の基準案）

PersonaOS `signing_key_registry` を既存鍵正本として維持する。既存snapshot鍵・外部world鍵・pack鍵をV4任命鍵として自動昇格させない。既存registryの公開鍵材料を複製せず、V4専用の用途/所属の追加証拠（既存の同等正本がなければ追加）を signing_key_id 参照で管理する。鍵の用途の独立、deployment、SPKI SHA256、任命管理鍵と対象操作鍵、本人binding/Persona user/Civilization ID、role、発行/失効の根拠、ローテーション/履歴時点の検証を固定する。キーIDのみ・fingerprintのみ・要求bodyからのechoで許可しない。既存鍵の上書きや役割の後付けは禁止。既存登録・失効関数の契約と関連ACLを実コードで確認した上で、用途登録・用途失効の専用書込入口を設計する。V4任命失効は署名対象の元任命との一致が必要であり、鍵失効と任命失効を同一視しない。失効済みbinding/鍵の例外的な管理失効は既存サービス設計どおり未定義、HOLD。

現行 `appointment-pg.mjs` は `readAppointmentKeys(body)` を外部の信頼済みregistryへ委譲しており、Persona側と同一TXを保証していない。正式接続では登録/実行それぞれの固定SQL入口を用い、同一Persona TX内で対象の正本をlockし、用途・所属・現在の状態を独立に読んで検証する。既存鍵失効/変更側と共通の競合制御を実証するまでcommit許可しない。外部AuthとCivilization bindingの再照合、Ed25519署名検証、6項目の `expectedKeys`（management_key_sha256, subject_operation_key_sha256, subject_binding_id, role_code, event_kind, revokes_event_id）との一致を維持する。複数DBの原子性は主張しない。要求により鍵を選定する場合も、信頼済み設定/実正本との一致は必須。PUBLIC・anon/authenticatedへのV4権限付与は禁止。秘密鍵をDB・Git・端末ログに保存しない。

次の作業は既存登録/失効関数の正確な契約を対象限定で照合し、隔離PG17で正本参照・用途証拠・専用読み取りport・競合/失効を一括試験する。鍵正本の新規作成は不要。既存表への直接書込を許可せず、既存owner/ACL・policy・行・関数の不変を実証する。V4私用SQL/TLS正常試験はその後。実Auth、本番鍵、承認消費DB、正常日確定回帰、物理DB分離、AWS UIは別ゲート。

## 4. 開発環境メモ

Git grepは固定commitで90秒TIMEOUT。限定treeは取得可、ローカル原本・リモートcommitの完全な照合は未完了。以後は必要なblob単位の固定ハッシュ照合を採用し、全件grepを繰り返さない。Termux側のTLS_OR_CERTIFICATEは原因分類のみ。R3はverify-fullを強制し、PGSSLROOTCERTまたはOS CAを使用する。実証済みDBカタログは既存Supabase接続によるもの。TermuxのCA/hostname異常の細分化・修復は未完了。証明書検証を緩めない。新規SQLやDB変更は本書の保存スクリプトからは実行しない。

R37C_REGISTRY_RELATION=CONFIRMED / R37C_V4_KEY_BINDING=NOT_IMPLEMENTED / R37C_TERMUX_TLS=HOLD / R37C_PG17_PRIVATE_PORTS=NOT_RUN / RELEASE_GATE=HOLD。
