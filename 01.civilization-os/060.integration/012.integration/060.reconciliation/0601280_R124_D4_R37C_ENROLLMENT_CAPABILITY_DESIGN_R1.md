# R124-D4 R37C — 鍵登録・失効の専用非所有者接続 R1

2026-12-23 JST。承認済み独立変更管理方式の隔離実装。前工程 R37C 同一TX統合報告 `R22_R124_D4_R37C_ENROLLMENT_TX_PG17_N46SniSH.txt` SHA256 `3e979a7dfbcfb6e111e40ee5f8daa124dd7082dcdf9caadb520cede15dbaba0f`、`PASS_R37C_PG17_ENROLLMENT_TX_FIXTURE_TLS_ONLY`、全4用途・別TX/過去消費拒否・停止rollback・再起動・既存3サービス・IAM不変・終了0。前工程設計SHA256 `9c74c49e6b5645ddf2aa7d9b3e1b1a6900b93af1128fbc72415642f2438d4c69`。R30原本欠落。RELEASE_GATE=HOLD。

## 1. 責任と実装範囲

前工程 `enrollment-tx-port.mjs` は management/key-storage の2所有者切替を要求し、試験ログインだけにそのmembershipを付与した。実運用ログインに所有者membershipを与える方式は禁止する。本工程は新規 package `growth-applied-delivery-key-enrollment-capability-v1`。既存正本・owner関数・サービスv2・同一TX証拠は変更しない。管理面への二者承認発行は別capability（未実装）。

- `r37c_enroll_cap_v1` / `r37c_revoke_cap_v1` は別NOLOGIN、NOINHERIT、NOSUPERUSER、NOBYPASSRLS、NOCREATEROLE、NOCREATEDB、NOREPLICATION。導入SQLはLOGIN作成・membership割当なし。既存ownerのmembershipなしを導入条件とする。専用capには既存管理面/鍵表・列の直接DML/SELECT、旧writer、相手側writerを付与しない。既存role/ACLの広範変更は禁止。
- 固定9関数（管理面5、鍵側4）は各既存ownerのSECURITY DEFINER、完全修飾名、search_path=pg_catalog,pg_temp、PUBLIC/anon/authenticated/service_role EXECUTEなし。SQL側はTLS・read committed・SET ROLE・session_userの唯一のSET可能NOINHERIT/NOADMIN membershipと権限属性を検査する。鍵ownerから管理面への限定関数EXECUTEだけを追加（表権限追加なし）。導入時8関数の実prosrc MD5、owner、invoker属性を照合し、原本逸脱時HOLD。専用capの直接表・列権限や余計な関数EXECUTEをカタログで拒否する。
- 既存管理操作正本と現rootを共有lifecycle排他下で読み、署名済み配列の全expected項目、root世代/指紋、操作ID、種類を照合してから既存writerを呼ぶ。同一TXの消費済み操作を再読取し元と一致する場合のみ返す。既存SQL時計による鮮度検査を追加呼出し。証拠読取は現xid8/PIDのwitnessと種類に限定する。単一消費正本は既存 `authorization_consumption` のまま。

## 2. 接続契約と安全境界

`createEnrollmentCapabilityDb(kind,{deployment,config,Client,readFencedPin,verifySession})` は信頼済み構成点専用。既存service v2のport契約を維持し、1物理TLS接続・1 READ COMMITTED TX・固定capだけを利用する。CA検証必須、接続/認証/role/membership照合、PG環境変数による暗黙差替え拒否、固定クエリとCASEによる書込前PID/xid/role検査。汎用queryやowner切替を公開しない。既存サービスの署名検証、管理者/対象のCiv正本照合、root/grant/operation再読取、確定前検査、COMMIT結果不明時再送禁止を維持する。`verifySession` と `readFencedPin` は独立して認証された実装を要求する契約であり、依然として本番実装未接続。SQLは署名を独立にEd25519検証しない。専用DB資格情報を保持する信頼済み署名検証サービスを境界とし、資格情報侵害への耐性や外部停止の線形化は本工程で証明しない。root・grant・管理操作正本の外部pinの真正性もDBのフラグでは代替しない。

## 3. 検証・永続保存

既存655件＋新規23件＝678件。既存87ファイル（同一TX10を含む）を固定原本として照合、新規8ファイルのみ追加。前工程実報告をSHA256/必須markerで固定。AWSは既存隔離PG17.11回帰を全て維持し、未承認SQL導入拒否、ロール/関数導入rollback、private ACL、専用TLSログインの直接表アクセス/旧writer/所有者SET/反対cap拒否、別操作向け正規署名流用拒否、4用途の登録・失効8操作、過去TX証拠拒否、停止後rollback、所有者fixtureログインの専用接続拒否、fixture専用ログイン削除、全証拠再起動比較を追加。28ファイル展開・44必須marker欠落拒否。旧回帰のowner fixtureは隔離のみ、新規ログインには各cap以外のmembershipを与えない。実DB試験は実行報告まで未検証。合成Auth/Civ/pinのみ。実運用資格情報、実root、実鍵、実保護設定経路、停止フェンス、管理面発行cap、V4任命統合、配送承認消費、正常日回帰、物理DB分離、AWS UIは未完了。本番導入・実設定・実鍵発行は別承認。既存HEAD/index/worktree維持、失敗環境は停止・削除し、失敗原本を凍結する。
