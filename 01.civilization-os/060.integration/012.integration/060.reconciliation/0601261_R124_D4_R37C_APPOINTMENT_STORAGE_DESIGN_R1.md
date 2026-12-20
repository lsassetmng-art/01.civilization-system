# R124-D4 R37C — V4 任命・失効保存基盤 R1

2026-12-20 JST。5権限分離の実装承認済み。旧R30原本未回収。RELEASE_GATE=HOLD。本番への導入承認ではない。

## 1. 確定根拠

0601260_R124_D4_R37C_EXECUTION_AUTHORITY_CONTRACT_DESIGN_R1.md、設計commit `fd1ac9bc445f0d2cf54a896e38bb25b4dae4c259`、SHA256 `d4f33ca2c6ff4f2cc9c1fcd80be6f7056c0b9c2e76a4dc63e1991dc39898acd1`。実装commit `94a8a272c1817d341bfa2ba425b6cf3bd2b537ca`。署名契約59、復旧34、既存52のTermux試験と設計/コード保存PASS。既存R31の実SQLはR36アーカイブ内の `persona-applied-appointment.sql`（SHA256 `ed60c2c4674740f7430e28a72ff3f85944e60c9ffa96d42a19516db65a796003`）を抽出し照合した。既存V1/V2関数本体の固定値はこのR31原本に記載された値を引き継ぐ。実catalogは未照合。

## 2. 物理保存契約

PersonaOS既存 `persona_admin.appointment_event` と `appointment_operation_approval` を任命と一回限りの操作承認の共有正本として維持。`appointment_event_role_code_v3_check` だけを検証済みV4 allowlistへ移行。V1～V3の関数、既存行、既存ACLは変更しない。新規 `execution_appointment_evidence_v4` は任命イベントへの1:1 FK（同一TXの先行挿入を許すため遅延FK）、操作承認参照、一意な署名digest、操作鍵fingerprint、署名本文と元バイト・64byte署名を保存する追加証拠表。任命正本の二重化ではない。既存owner `persona_admin_storage_owner_v1`、強制RLS、owner read/insert限定、変更・削除・truncate拒否。ACLにowner以外があれば導入を失敗させる。導入条件は明示gate、既存の所有者/RLS/trigger/制約/固定関数本体の一致。旧行は更新しない。

新規3論理roleのみV4の対象。旧writerの直接INSERTを含め、共有任命表へのV4行挿入には新規BEFORE INSERT guardが事前保存された同一event_idの証拠と未期限切れ共有承認の一致を要求。V4用の内部owner関数は共有操作承認へのprepare、承認と証拠の照合・単一消費・任命/失効のrecord、現在任命/操作鍵のfindを提供する。既存のロック `(124004,21001)` を共有する。失効時に元任命の操作鍵一致と未失効を要求し、過去の行を変更しない。新しい任命時の重複や歴史的本人tupleの衝突を拒否する。5者の同一事案独立性は既存署名契約と後続実行サービスの責任であり、全ユーザーの複数役任命を一律禁止しない。

## 3. 証拠・認証境界

`appointment-storage.mjs` は確定V4 verifierを直接呼び、共有イベントの16項目と追加証拠を構築する。`approval_sha256=SHA256(canonical_bytes)`、`evidence_sha256=SHA256(canonical_bytes || raw_signature)` は確定契約を再利用。共有承認の `signed_envelope` は既存と同じ body/signature 形式。SQLはdomain+NUL、固定順JSON値配列の意味一致、署名バイトのbase64url、digest、本人session/MFA、grantor現任命、DB期限を照合する。SQL側はEd25519の暗号検証もJSONの厳密canonical化も代替しない。必ず今後の信頼済み専用サービスが確定verifierで検証する。SQL関数はすべてSECURITY INVOKER、owner以外への新規実行権限なし。実行経路の外部公開は禁止。Civilization側のactor/subject binding、独立管理鍵のregistry、prepare/record前後の再検証、commit制御、履歴鍵と本番Authは後続の専用接続で実装する。実装した内部関数の存在のみでは任命の正式運用を許可しない。

## 4. 検証・制限

Node合成Ed25519試験11件（3役・元バイトとdigest・失効対象・改変・期限・鍵・deployment・結果不変・SQL配列順/新規grantなし）。従来145件回帰。R31 SQLの実バイトとV3 writer本体MD5を配布前に固定照合。Git永続保存は旧スクリプトの限定commit方式を継承し、新規5ファイルのみ。`verify-appointment-storage.sql` は隔離PG17で導入後catalog/旧経路の無証拠V4挿入拒否を検証する。実PG17実行系はこの作成環境にないため、今回PG17導入、rollback、正常任命/失効、競合、旧関数・ACL・旧行不変、再起動は未実証。AWS隔離ランナーは次工程で既存R37X/R31を再利用し作成・実行する。今回の一括スクリプトはコード/設計の保存のみでSQLを適用しない。本番DB、既存サービス、既存コードへの変更なし。

R37C_APPOINTMENT_STORAGE=CODE_ONLY_PG17_PENDING / R37C_RUNTIME_AUTHORIZATION=NOT_IMPLEMENTED / R37C_CONSUMPTION_DB=NOT_IMPLEMENTED / RELEASE_GATE=HOLD。

- baa802068e035f299089e077995da567908f79ef04f738ac47916980f45ba4e9  `README.md`

- e95d702bfcb179fa2fccf914bb4a8eb7382bd56dfad8fabf239b8b0bc36b8e39  `appointment-storage.mjs`

- c7dba033bb2afe9312c586b8ac3bb41c006434d14236d7dbad500ce1414986d7  `appointment-storage.test.mjs`

- cc7a8be109cbdfc1d183e3ae9fcdd0ce78eeadac816b84bcd3601620222c409e  `persona-execution-appointment-storage.sql`

- d948bba9ee0563227baa9edc00e157daecfdf0536ba89acd63cab900a4edcf85  `verify-appointment-storage.sql`
