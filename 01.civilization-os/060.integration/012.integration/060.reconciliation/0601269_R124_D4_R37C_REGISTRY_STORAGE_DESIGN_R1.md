# R124-D4 R37C — 鍵registry用途所属・認可消費保存基盤 R1

2026-12-21 JST。0601267 A/B/C は明示GO承認済。本番導入・実鍵発行は別承認。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 固定根拠・前回ログ訂正

- 0601267 commit `217fa4369d634b6ce67995507a46a1bc70e68fa2` SHA256 `814408d02f40c604a1df1bb9897c26b0d7b8c292ac0ea88693cf742b053ad552`。
- 0601268 `R124_D4_R37C_KEY_ENROLLMENT_CONTRACT_DESIGN_R1.md` commit `26bda31c2281c6f9c3f6bd1eb79534e6027f132a` のGitHub確定blob `0d0a010c0d8024b77f334ba2afc77f61771c187c` と配布原本のGit blobは一致。正しいSHA256は `81e9ec30a4f07e84c5ca90c32a3311af6afcf16913a393a17f786115b844f85f`。前回ログの `e8768b...` は旧0601266用変数残存による表示不具合。保存時のcmpと埋込原本SHA検証は別に成立。旧commit/ファイルを修正・再保存しない。今後は実remote blobからSHA256を算出し、埋込原本およびlocal copyとも照合する。
- 実装commit `81dd7f9d798f22b1edef0837d78f01111884b7ec`、新規86件＋既存279件=365件合成署名/単体PASS。新規storageはこの契約の元バイト・proof・digestを再利用する。

## 2. 実DBカタログ観測（読み取りのみ）

PersonaOS PG17の対象限定メタデータをSupabase連携で再確認。業務行、鍵材料、認証情報の読取・出力なし。`personaos.signing_key_registry` は10列・PK signing_key_id、RLS/FORCE、有効policyなし、ユーザーtriggerなし、owner postgres、ACL postgres/service_role 全権（PG17のMAINTAINを含む）。`personaos.revocation_list` は6列・PK revocation_id、kind CHECK `PACK`/`SIGNING_KEY`、RLS/FORCE、既存公開読取policy `revocation_list_public_read`（anon/authenticated、USING true）、ユーザーtriggerなし、ACL postgres/service_role 全権、anon/authenticated SELECT。既存関数 `register_signing_key(text,text,text,boolean)` body MD5 `84ffda988c7eb3cba8e6508bfec47df4`、owner postgres、SECURITY INVOKER、configなし。`require_manifest_usable(text,text,integer)` body MD5 `542d7d424f3f89b3477fc77f5383d807`、同owner、SECURITY INVOKER。後者はmanifestの鍵失効フラグを読む。カタログの関数本文参照検索でこの2関数を確認したが、外部アプリの動的SQL/全書込経路を証明したものではない。

## 3. 永続化実装（owner storage、接続前）

新規 `growth-applied-delivery-key-registry-storage-v1`。既存公開鍵材料正本を変更せず、非公開 `persona_r37c_keys` に `authorization_consumption`（認可ID/管理操作ID一意、元バイトと署名/PoP、生成digest、root version/fingerprint）、`key_binding`（一意の所属/指紋/鍵ID、既存registryへのFK、用途/本人/期間、登録digest）、`binding_revocation`（一回だけの所属失効、認可と既存失効行へのFK）の3表を追加する。RLS/FORCE、追記専用。既存失効表はSIGNING_KEY種別、理由は `R37C_V4_KEY_REVOKED` 固定。詳細理由は非公開の署名証拠のみ。新規表に公開鍵本体を再保存しない。

`store_verified_enrollment` / `store_verified_revocation` は独立検証済み元バイトをowner側で受け、固定domain/配列、対象、期限、proof結合、digest、認可再利用、現行鍵材料と所属の一致を再確認し同一TXで確定する。Ed25519暗号検証・独立rootの有効性・MFA・現本人bindingは将来の専用サービス責務。今回のNOLOGIN NOINHERIT owner `persona_r37c_key_storage_owner_v1` はメンバーなし・非super・非BYPASSRLS。既存テーブルへ必要な限定ACLとowner専用policyを追加する。既存roleの権限は剥奪しない。新規schema/表/関数へのPUBLIC/anon/authenticated/service_role権限を拒否し、未知のACLは導入停止。LOGIN作成・role membership・サービス実行権限付与はしない。

旧登録関数は固定MD5に対し `pg_get_functiondef` から2箇所のみ変更する。予約prefix拒否、旧用途の一括無効化対象からV4除外、共通排他取得。変更前後のpg_proc（prosrc除外）の完全一致を要求。manifest関数・snapshot鍵・worldミラーは変更しない。旧直接DMLのV4予約ID挿入/改変/削除、失効の取消、V4がある場合の破壊的TRUNCATEをguardで拒否。外部キーによる旧保守TRUNCATE制約も導入互換性ゲートとする。既存鍵の表現は正規Ed25519 SPKI DERとraw32標準base64のみ同一SPKIに正規化。未解釈形式（root_signed_pubkey含む）がある場合のV4登録を拒否し、V4存在後の新規/変更legacy材料も比較不能なら拒否する。旧状態のみの更新は妨げない。これは安全優先の設計判断であり、既存保守操作/未解釈形式/他鍵表との全範囲重複確認は本番導入前の互換性ゲート。

共通排他 `pg_advisory_xact_lock(12400421002::bigint)` を採用（既存2引数の `(124004,21001)` と別namespace）。新規owner書込・旧登録関数は先に取得し、既存直接DMLにはBEFORE STATEMENTで取得。TRUNCATEは表の排他取得済みのためadvisoryを後取得せずV4行があれば拒否、FKと証拠表のTRUNCATE拒否でCASCADEも保護。外部の既存ロック割当・直接SELECT FOR UPDATE等の逆順経路は未実証。後続V4任命接続も同一TXでこのロックを先行取得する必要がある。実並行試験・再起動・障害復旧が必須。owner/superuserによるDDL回避まで絶対防御とはしない。

## 4. 配布・試験境界

SQLは明示TX、固定PG17・所有者・RLS/制約・既存ACL/trigger・原本関数MD5・予約prefix衝突・専用ownerを導入時に検査する。導入失敗時はTX rollback。実行スクリプトは **Git保存のみ**。実DBへのSQL適用はしない。`fixture-baseline.sql` は実カタログの2表・2関数本体を合成隔離環境で再現するためのfixtureで、実データダンプではない。`registry-storage.fixture.mjs` は実Ed25519合成署名から正常登録/失効、二重消費、指紋衝突、旧鍵有効化の独立性、直接DML拒否、rollback、元バイト/digest照合のSQLを生成する。Node単体/原本静的契約試験はPG17実行の代替ではない。後続AWS隔離ランナーで実SQL構文/DDL、未承認導入、強制rollback、旧行/ACL、再起動・真の並行接続・cleanupを確認する。root設定、実Auth、ライブポート、実鍵発行、本番導入なし。

R37C_REGISTRY_STORAGE=CODE_ONLY_PG17_PENDING / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / R37C_RUNTIME_AUTHORIZATION=NOT_IMPLEMENTED / R37C_CONSUMPTION_DB=NOT_IMPLEMENTED / DB_MUTATION=NONE / RELEASE_GATE=HOLD。
