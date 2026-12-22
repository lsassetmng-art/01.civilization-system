# R124-D4 R37C — 管理面保存・同一TX専用接続・隔離PG17/TLS R1

2026-12-22 JST。ユーザーの明示承認：「GO。独立変更管理による承認者セット固定方式を正式採用し、管理面DB・専用接続・AWS隔離検証を可能な限り一括実装してください。本番導入・実root設定・実鍵発行は別承認とします。」採用承認は隔離実装に限定。既存同等経路の不存在は未証明。実保護設定経路、実承認者、実grant、実鍵、実root、IAM変更、本番接続は禁止。R30原本未回収、RELEASE_GATE=HOLD。

## 1. 確定原本

0601274 管理面詳細設計、0601275 独立管理承認署名契約、0601276 外部固定pin設計。0601276 commit dff5031704b453fa50cf262b38b18b78d086c231 SHA256 3d5b150ca995642463b01c0a3a0b2225ca4f81e53c5ced256d942b6ac6a5621f、実装 18c86a40b2c0cd1221e700edd48546d92fca2cd8。561単体/静的契約試験、3ファイル保存PASS。先行060系設計と59依存コード実ファイルを照合。AWS証拠所有者試験PASSは既存報告から固定。R36実行器 SHA256 f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9 を圧縮内包し、既存ランナー原本は置換しない。

## 2. DB保存責務

新規 package growth-applied-delivery-key-management-storage-v1。独立した NOLOGIN/NOINHERIT `persona_r37c_management_owner_v1`、非公開 `persona_r37c_management`。既存 registry, revocation, key_binding, authorization_consumption は変更しない（最小SELECT列権限・専用RLS読取policy追加のみ）。7種類の署名管理操作を一つの `management_evidence` 追記専用表へ保存する。root_revision/root_retirement/manager_grant/manager_grant_revocation/management_operation/operation_cancellation は security_invoker view による分離参照。論理責務と証拠の単一正本を保つため履歴表の重複を避ける判断。全承認IDと証拠digestは一意、root世代と指紋、grant発行/失効、操作発行/取消は一意indexで拘束。実DB時刻、厳密署名vectorとの一致、独立pin manifest hash、署名バイトと署名2本、証拠digestを保持する。署名検証は既存JS、SQLはowner-only保存責務。owner/superuserによるDDL迂回を防ぐと主張しない。

同一ライフサイクル排他12400421002(bigint)を全追加経路で取得、READ COMMITTED固定。rootは最新世代のみ、前証拠厳密一致、失効履歴は不可逆。grant期間・用途・本人・失効・重複拒否。操作発行は現root/grant/期間、独立expected、既存所属（失効時）、既存消費IDと照合。現rootと未消費操作のowner限定読取関数は期限・現grant・取消・消費・manifestを照合する。取消は元証拠・管理者・対象一致と未消費が必須。承認setの観測済み世代の巻戻し・同世代差替えを拒否するが外部high-watermark正本の代用ではない。異なるmanifestから旧root/grantを操作発行に再利用しない。更新後は独立承認によるroot更新、旧grant取消/再発行が必要。別承認経路で管理する本人/権限・外部停止をSQL内のGUC/固定フラグで偽装しない。GUCは導入gateのみ。

## 3. 接続と安全境界

management-port.mjs は信頼済みの開始済みowner TXに固定パラメータ化queryを結合する。既存 verifyPinnedManagementApproval で独立expected・現pin・二者署名を確認。PID/xid一致をSQL書込前のCASEで判定。保存証拠再読取、pin/署名再検証、DB時計による期限再確認。並行/異常時ポート利用停止。ポート自体にLOGIN/COMMIT/任意SQL機能を付与しない。外部フェンスは呼出元の必須前提でありこのモジュールでは証明しない。外部CAS/high-watermarkと停止フェンス、独立管理操作発行前の実MFA/本人binding確認、既存enrollment serviceへの同一TX root/grant/operation読取接続と消費後再確認、実runtime capability/LOGINの最小ACLとTLS接続は未接続。SQLを本番に導入する許可はない。

## 4. 一括隔離試験

561既存＋27新規単体/静的/fixture試験。既存R36/R37C registry/evidence回帰に21ファイルの署名/ハッシュ固定展開を追加。AWS PG17.11の同じ隔離registry clusterで未承認導入拒否、rollback、ACL、全7操作（既存実fixture所属から失効操作発行）と現root・未消費操作の正本読取、再消費/取消/失効後操作/旧root拒否、既存鍵不変を検証。次いで同clusterをloopback TLSに限定再起動。隔離専用合成LOGIN・SCRAM・一日限りのfixture CA、NOINHERIT SET ROLEによるowner試験のみ。既存R36の固定pg 8.23.1依存を再利用し、TLS証明書不信拒否、ownerへの切替前の読取拒否、同一承認2接続の排他競合、別TX書込前拒否、確定証拠の実読取、停止観測後の実書込rollback、fixture LOGIN/所属削除と再起動一致を試験。既存3サービス、RPM、IAM、既存ランタイム不変、隔離cluster cleanup。26必須marker欠落拒否を自己試験。実TLSはfixture所有者試験であって本番runtime専用roleの証明ではない。新規SQLのPG17実行は利用者AWS報告まで未検証。

## 5. 永続保存・残ゲート

設計・実装を別commitで追加のみ、HEAD/index/既存worktree維持。既存59ファイルをremote/local実バイト照合。9新規ファイルの保存後にAWS隔離試験。AWS失敗時は隔離環境を停止・削除、保存済み原本は証拠として凍結し別versionで恒久修正。外部設定責任者と保護ストアの選定・実CAS/停止フェンス、正式runtime capability/現Auth/binding検証、登録サービス統合、V4任命統合、配送承認消費DB、正常日確定回帰、物理DB分離・AWS UIは後続GO gate。採用承認によって実運用信頼起点を設定したことにはしない。
