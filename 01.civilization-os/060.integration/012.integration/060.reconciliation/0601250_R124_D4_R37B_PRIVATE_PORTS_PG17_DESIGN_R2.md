# R124-D4 R37B — private ports PG17実証・固定値訂正 R2

2026-12-20 JST。RELEASE_GATE=HOLD。旧設計R1・private ports v1を上書きしない。R30旧原本欠落を継続管理。

## 障害証拠と復元
R22_R124_D4_R37B_PRIVATE_PORTS_OAwGEnAF.txt SHA256 abcd18d859c2a3f90b3963d891bb86515b6b8129e5971f29460b3d18d94f8c88、198–199行: R37B_STORAGE_DRIFT。R36 TLS 8件、R37B storage 11件、再起動照合、Persona/Civilization導入rollback 2件はPASS。第三SQLのrollback試験で停止。試験cluster削除・サービス復元・RPM維持PASS。本番DB/Auth未接続。

## 恒久訂正
保存移行SQL prepare_approval_row_v2() の関数本体MD5 は 29b011334a4963475e60b8d29a6db225。旧固定値 29b011334a4963475e60b8d29a6c61b225 と不一致。他の4固定値も正本から計算し照合する。旧 sealed-write.sql SHA256 ef00fca901dbd9781d173dab15e9259a7f4f2c37825bfbd20630e5501fc84723 を保持し、訂正した sealed-write-r2.sql SHA256 4fa2d319794c820fe6ffb82fd6b74b1e8ecbf461614381f93e35707c6824bfcb を新規永続保存する。変更はこのMD5リテラル1箇所のみ。既存SQL導入時のowner・ACL・RLS・trigger・署名version・実行条件は緩和しない。今後の新規導入はこの訂正版を用いる。既存本番への移行は未承認。

## 再発防止・試験
verify-storage-pins.cjs は固定R36原本・storage SQL・Persona専用SQLから5関数本体を抽出してMD5を計算し、訂正版の対応固定値を検証する。不一致はAWS送信前にHOLD。AWS内では第三SQL導入直前に5関数のcatalog MD5・所有者・security definerをログに残し、既存runtime guardで再検証する。R1の12件TLS・3件導入rollback・再起動・正本不変の試験は維持。R2専用のreceipt・報告・隔離成果物名を使用。期限切れ・他のエラーをPASSに変更しない。

## 保存・GO条件
既存Git保存方式で設計書と新規 integration-v2 6ファイルを保存・照合後にAWS試験を実施。既存R1/実装/作業ファイルを変更しない。SQL実PG17動作はAWSでのみ判定。R37A実日seal、実Auth・正常承認、R37C、物理分離、AWS UI未完了。
