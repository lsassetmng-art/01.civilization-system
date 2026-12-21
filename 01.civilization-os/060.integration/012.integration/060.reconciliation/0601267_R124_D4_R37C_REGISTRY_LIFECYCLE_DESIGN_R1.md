# R124-D4 R37C — 既存鍵registryの用途別ライフサイクル・登録認可設計 R1

2026-12-21 JST。新規設計案（承認待ち）。既存の5権限分離承認は維持する。本書は既存鍵登録経路の意味変更と新しい登録信頼起点を提案するものであり、本番鍵登録・権限付与・DB変更の承認ではない。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定根拠と到達点

- 0601265 `R124_D4_R37C_REGISTRY_BINDING_DESIGN_R1.md`、commit `aeb03e02b9edcf7407ecf48a7f69db8c53b935fe`、SHA256 `b61baded322fcb109c9bd966aae938c1b58982a3d65cf16c509b2d4fa3954d93`。実カタログで `personaos.signing_key_registry`（10列、PK、RLS/FORCE RLS）、`revocation_list`、別用途のsnapshot鍵表とworld鍵ミラーを確認。全経路の不存在証明ではない。
- 0601266 `R124_D4_R37C_KEY_BINDING_CONTRACT_DESIGN_R1.md`、commit `6fc53ca73920af0796476fe6c637aac6b7e8902e`、SHA256 `e8768b937de2670e74c9dac9ecfbbda5738b9c5d5718b3633333ef33c7808d3b`。実装commit `b6951830bdcfc64e62d48eec38cee2214f75f604`。`key-binding.mjs` SHA256 `5ad6a430c4aca31a5849eb450161e3a6f6e6fd15461071d367863d46dba9c312`。合成owner read 66件・既存213件PASS、設計/コード保存済（ユーザー実行報告）。実登録・実Auth・DBロック未検証。
- PersonaOS正本設計 0200011/0300012/0300013（提供統合設計原本）で signing_key_registry/revocation_list/sign_log はcontrol-plane正本、world_signing_keysは外部鍵ミラー。別の公開鍵材料正本を作らない。
- 実関数の観測（0601266記録）: `personaos.register_signing_key(text,text,text,boolean)` body MD5 `84ffda988c7eb3cba8e6508bfec47df4`。ON CONFLICTはalgとpublic_key_base64を差し替え、p_set_active=trueで他の全鍵を無効化する。`personaos.get_signing_public_key(text,text)` MD5 `79861c36190320ee5792de22dca3badc` はworldミラーのACTIVE/RETIREDを返す。civilizationのactivate/compromise/retireは別のpersona_signing_keyを更新する。これらをV4用認可とみなさない。
- V4照合原本は管理鍵と操作鍵のそれぞれにenabled/active/未失効、正規Ed25519 SPKI DER、本人・role・purpose・deployment・期間・登録証拠digest、2種類の失効不存在を要求する。一括無効化と両立しない。登録証拠の真正性は未実装。今回、新たなDBアクセスはしていない。

## 2. 承認対象A：正本は一つ、用途境界を追加

既存 `personaos.signing_key_registry` にV4用公開鍵材料も一度だけ保存する。V4用IDは予約prefix `r37c-v4:` と非nil UUIDの小文字標準形を結合した値（例は試験専用）。prefixを認可の根拠にはしない。導入時は既存行にprefix衝突がないことをDB内で確認し、衝突があれば書込前にHOLD。既存鍵をV4へ転用・自動昇格・再所属させない。鍵の登録/所属/失効履歴を他OSへ複製して正本化しない。

V4追加証拠の論理モデル（物理テーブル/関数名は実DDLで確定）:

- 所属: key_binding_id, signing_key_id FK, spki_sha256, deployment, purpose, role_code, binding_id, civilization_id, persona_user_id, enrollment_evidence_sha256, valid_from_epoch, valid_until_epoch。署名済み登録認可と鍵保有証明の元バイト、信頼起点のversion/指紋、確定時刻を参照可能にする。公開鍵本体はregistryからのみ取得。ID/指紋/登録認可の一意性をDBで保証。用途・本人・権限は後付け変更不可。同じ公開鍵を別IDでV4登録しない。既存用途との指紋重複判定の対象範囲・旧鍵表現は実データを外部出力せず隔離試験で検証し、未証明なら本番導入HOLD。
- 用途: appointment_management + appointment_admin、execution_operation + 承認済み3role。管理鍵を対象操作鍵に兼用しない。5権限の同一事案独立性は既存実行契約にも維持する。
- 所属失効: 所属IDに対する一意の追記専用証拠。鍵全体の失効正本は既存revocation_listとregistry状態を使用。既存kind/check制約を検証し、整合した書込経路が設計できない場合はHOLD。鍵失効と任命失効は別処理。任命履歴・過去署名・確定済み配送証拠を削除しない。
- V4登録は一つのPersona TXで材料行＋所属＋認可消費＋証拠を確定する。孤立した材料/所属、認可再利用、既存ID/指紋再利用を拒否する。鍵は登録時に独立して有効化し、他用途・他鍵に影響させない。更新による再所属/公開鍵差替え/有効期間延長/失効取消は禁止。更新ではなく新ID・新鍵・新証拠のローテーションと旧鍵の明示失効。現任命の操作鍵を差し替えず、新しい任命を必要とする。

## 3. 承認対象B：旧登録経路の限定変更

旧 `register_signing_key` の非V4鍵に対する現行挙動を保持し、予約prefixへの登録/更新を拒否する。他鍵一括無効化の対象は非V4鍵のみとする。既存関数の引数、返却型、owner、SECURITY属性、search_path、ACL、従来用途の有効化結果を維持する。既存関数の公開鍵上書き可否を全面変更しない（別の設計課題）。V4鍵の材料/所属は上書き禁止。世界鍵ミラーとsnapshot鍵表を変更しない。

旧関数一箇所の変更だけでは安全性は成立しない。既存table DML権限（postgres/service_role）、RLS policy、関数・trigger・依存関係、直接書込経路を対象限定で確認する。V4予約IDへの未認可INSERT、公開鍵/ID/alg/用途/状態の不正UPDATE、DELETE/TRUNCATE、失効取消をDBで拒否する。旧経路からの全鍵UPDATEもV4を保護する。任意GUCや要求JSONのフラグだけで書込を許可しない。専用NOLOGIN owner/capabilityと限定入口で権限を分ける。旧経路からのV4操作を単に無視して成功扱いしない。owner/superuserによる管理操作までDB内制御で絶対防御できるとは主張しない。管理面の変更承認・監査・分離が必要。既存表の広範なGRANT剥奪やRLS変更を無断実施しない。既存依存を壊さない方法が証明できなければ導入停止。

## 4. 承認対象C：鍵登録の独立信頼起点

V4の任命管理鍵・対象操作鍵を自己登録の信頼起点にしない。提案はPersonaOS管理面の用途限定Enrollment Authority（鍵登録認可者）を使用すること。既存の同等信頼起点が実コード・鍵所有/認可契約で証明できれば再利用し、未確認のroot_signed_pubkey、worldミラー、既存任命管理鍵を推測で流用しない。同等起点が存在しない場合は専用のオフラインEd25519認可鍵を、別の明示的な初期設定承認で導入する。公開鍵をdeployment/version/purposeと共に信頼済み設定でpinする。秘密鍵はサーバーDB・Git・端末ログに保存しない。初期設定/更新は既存管理面の承認と独立確認を必要とし、通常のV4任命サービスには許可しない。現時点で実root鍵・実権限は未発行。

登録認可は対象鍵とは別の信頼済み鍵による署名、登録対象鍵のproof of possession（別domainでの署名）、管理者の現MFA/本人確認、対象の現binding確認を要求する。認可署名にはversion, deployment, enrollment_id, key_binding_id, signing_key_id, SPKI SHA256, purpose, role, 本人3識別子, 管理操作ID, validity期間, issued_at/expires_at, root_version/fingerprintを固定する。保有証明は認可のdigestと対象鍵/本人/用途を結合する。認可は一件一用途・最大120秒・単一消費（設計提案）、鍵所属の期間とは別。署名バイト正規化と厳密shapeは既存V4契約方式で次回固定する。認可署名/保有証明/現権限のいずれかが不明なら拒否する。

失効認可は別domain、対象ID/指紋/既存登録digest、理由、deployment、現時刻と認可IDに固定し、一度のみ消費。鍵失効を通常任命サービスへ許可しない。root失効/ローテーションは管理面の別承認で行い、履歴検証用の公開鍵と認可履歴を保持する。root異常や不明時は新規登録停止。失効済みbindingに対する管理失効の例外は別途明示設計までHOLD。登録認可者は5つの事案実行権限の追加/代替ではなく鍵管理面の役割であり、承認消費/配送実行はできない。

## 5. 同一Persona TXと既存サービス接続

旧経路とV4 enrollment/revoke/read/appointmentの競合制御を共通化する。設計上の固定順序はPersona TX→鍵ライフサイクル排他→鍵ID順の材料行/所属行・失効確認→既存任命ロック(124004,21001)→Civilization側bindingロック。実R31の順序と照合し、逆順取得があれば修正案を確定してからSQLを書く。共有排他の具体IDは既存advisory lock割当と競合しないものを固定する。直接書込のtriggerを含め、排他を後取得する逆順経路を許さない。全書込が同じ競合規約に従うことを真の並行接続で実証するまで、実運用のcommitを許可しない。

既存 `readAppointmentKeys(body)` 外部コールは同一TXを保証しない。次の物理portで登録/実行の固定SQL入口から、現TXの正本をlockし、厳密なownerRead shapeを生成する。取得元は要求値のechoではない。正本0件/複数件・失効不明・登録証拠不明を拒否。0601266の既存照合を再利用し、expectedKeys 6項目を維持する。commit直前に時間、署名、認可、正本、MFA、Civilization bindingを再照合。鍵/任命/失効ロックはTX終了まで保持する。接続は既存4専用TLS役割と分離したenrollment/revoke権限、verify-full相当のCA検証、秘密情報非出力。分散原子性は主張しない。結果不明COMMITの再送は禁止し、正本の独立読取により解決する。

## 6. 実装順・GOゲート

本書の明示承認後、(1) 登録/保有証明/失効の署名契約と単体試験、(2) 実DDL/ACL/RLS/全書込経路の対象限定照合、用途所属SQL・旧関数限定変更・専用owner portの正式パッケージ、(3) AWS隔離PG17で導入拒否/rollback/旧行・関数・権限差分/旧用途有効化/V4独立有効化/改変・再登録拒否/署名と認可の単一消費/失効/実並行競合/再起動、(4) V4専用TLSと任命正常/異常試験を実行する。既存279単体試験、R36/R37B/R37Cの該当回帰を維持。SQLでEd25519検証を省略してよいという意味ではなく、署名検証サービスの信頼境界を別途実証する。既存本番環境には変更しない。失敗時は隔離TX/環境をrollbackし、確定済み原本を保持する。

承認消費・確定証拠DB、実Auth、物理DB分離、AWS UIは未完了。正常日確定回帰は独立しており、実行時刻・固定対象日・既存原本を確認して実施する。Termux TLSは未復旧。既存機能と別のGOで管理し、本番リリースはHOLD。

R37C_REGISTRY_LIFECYCLE=PROPOSED_NOT_APPROVED / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / R37C_KEY_BINDING_STORAGE=NOT_IMPLEMENTED / R37C_KEY_REGISTRY_LIVE_PORT=NOT_IMPLEMENTED / DB_MUTATION=NONE / RELEASE_GATE=HOLD。
