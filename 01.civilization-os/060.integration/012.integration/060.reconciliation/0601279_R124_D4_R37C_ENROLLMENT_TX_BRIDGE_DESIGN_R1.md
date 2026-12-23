# R124-D4 R37C — 鍵登録・失効の同一TX統合 R1

2026-12-23 JST。承認済み独立変更管理方式の隔離実装。R2 管理面PG17修正後報告 `R22_R124_D4_R37C_MANAGEMENT_PG17_R2_5zJqbrJW.txt` SHA256 `7e4b4222866e07df5aacdaebf160939ad6ee53aef331fe38901514d3d16f0dd2`。全7操作・TLS並行・別TX拒否・停止rollback・再起動・既存3サービス・IAM不変・終了0。`PASS_R37C_PG17_MANAGEMENT_STORAGE_FIXTURE_TLS_ONLY`。R1失敗原本とR2原本は凍結する。R2設計 SHA256 `b3fb84dde6f79079e5cb61cef5212e147e94e2f1cdf5ceaded7b298ec0948a5a`。R30原本欠落。RELEASE_GATE=HOLD。

## 1. 実コードからの境界

旧 `enrollment-service.mjs` は書込後も `readOperation` を呼び、`read_pending_operation_v1` は既存 `authorization_consumption.management_operation_id` が存在すれば拒否する。よって未消費読取をそのまま接続すると正常書込後にrollbackとなる。0601274の未消費・同一TX消費済みの区別を正式実装する。旧serviceはCOMMITを呼ぶ直前に専用SQL時計の確定前検査を要求していないため、v2で `assertReady` を必須化し、COMMIT送信フラグ設定前に拒否できるようにする。v1は変更しない。

## 2. 保存と読取の責任

新規 package `growth-applied-delivery-key-enrollment-tx-v1`。既存 `persona_r37c_keys.authorization_consumption` は唯一の消費正本。新 `authorization_tx_witness` は既存認可IDへのFK/PK、完全な `xid8`、backend PIDだけを保持する追記専用TX証拠であり、消費状態の別正本ではない。低32bit xminの比較だけに頼らない。既存key-storage ownerが `store_enrollment_with_tx_v1` / `store_revocation_with_tx_v1` から既存writerを呼び、同一TXで操作ID・鍵所属ID・署名digest・種類が一致する既存認可行に証拠を付加する。rollback時は消費・所属・registry・TX証拠を同時に戻す。既存writer及び既存管理面R2 SQLを置換しない。6関数原本MD5・owner・RLSを導入前検査、PG17/read committed/承認GUC/NOLOGIN owner前提。RLS/FORCE、immutable trigger、owner-only write。管理面ownerの既存列読取に認可ID・所属ID・種類・root世代/指紋・署名digestの6列だけを追加し、TX証拠3列のSELECTのみ許可する。署名本体のSELECT、owner membership、runtime grantなし。owner/superuserによる任意DDL・DMLの迂回耐性を主張しない。

既存 `read_pending_operation_v1` は変更しない。新 `read_consumed_operation_v1` は現root、現grant、操作期限、取消、manifestの既存条件を維持し、消費済み証拠のID・root・種類・所属・署名digestと現在の完全XID/PIDを照合する。別TXの消費済み操作は拒否。過去証拠は別の回復用読取へ（本工程外）。

## 3. 接続・確定前検査

`bindEnrollmentTransaction` は開始済み同一Persona TXの固定owner queryへ結合する。共有lifecycle lockを取得、SQL CASEで関数実行前にPID/xid/owner/isolationを照合、独立pin読取・root・manager grant/operation・信頼済みsession adapter・独立Civ bindingと既存署名を再検証。書込後だけ消費済み読取に移行し、元の操作・root・保存証拠と一致させる。`assertReady` で再度現root/grant/operation・session・SQL時計による `require_storage_fresh_v1` とpinを検査。失敗はCOMMIT送信前のrollback、送信後の不明結果は再送禁止。`enrollment-service-v2.mjs` は元のserviceと同じ契約を維持しつつ、必須の `assertReady` をCOMMITより前に実行する。信頼済みsession verifierには同一PID/xidと独立正本に基づく本人結果を要求する。外部停止フェンスはcallerの必須責務で、pin値の再読取だけで停止との線形化を保証しない。

## 4. 隔離検証

既存591件＋新規64件（service v2 45、接続・構造19）=655件。既存管理面R2 9ファイル、R1失敗9ファイル、旧依存59ファイルを固定原本として保持する。R2報告の成功marker・SHA256、R2設計実blobを照合。AWSではR2の全回帰を先に行い、新SQLの未承認導入拒否・完全rollback・private ACL、既存実TLS fixture後に同一接続で4用途の登録と失効を実行（8消費）、別TX・過去消費再利用拒否、外部停止観測後の実rollback、TX証拠再起動照合を追加する。25展開ファイル・34必須markerの欠落拒否。実PG17/TLS試験は実行報告まで未検証。fixture専用一時LOGINに両owner SET membershipを付与するが、隔離DBだけで使用し両方解除・LOGIN削除、既存サービス・RPM・IAM不変、隔離環境削除。Auth・Civilization binding・外部pinは独立生成した合成fixtureであり、実Auth/物理Civ接続/外部保護設定フェンスではない。実runtime roleへのowner membershipは不可。

## 5. 残ゲート

実運用専用capability（非公開・固定入口・直接DML/owner membershipなし）、実Persona session正本・Civilization binding lockの照合、保護設定の物理停止フェンス、V4任命統合、配送承認消費DB、正常日確定回帰、物理DB分離、AWS UIは未完了。本番導入・実root・実鍵発行は別承認のまま。Git追加のみ・既存HEAD/index/worktree維持。失敗した隔離環境は停止・削除し、失敗原本を凍結する。実運用capabilityを仮に作らない。
