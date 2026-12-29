# R124 D4 R37D — 独立サービス COMMIT遮断・停止競合設計 R1

## 確定済み入力
- AWS書込障害R1報告（2026-12-29）SHA256 `31f8cd9ffdea0755fc2bf4c056f91a418a5fcf00a1317b1a453823842fb68e9b`、最終SSM `b21b6124-00a4-4377-b542-ba39cbe1890f`。両OS書込最終確認前後4ケース、再起動後復旧30件、隔離削除、Web3件復元、R23_VERDICT=PASS、LOCAL_EXIT_CODE=0。AWS_UI=NOT_RUN、PRODUCTION_DB=NOT_ACCESSED、PRODUCTION_AUTH=NOT_RUN、RELEASE_GATE=HOLD。
- GitHub実リポジトリ確認：設計commit `5837a1ce0a32705f6202d24f4036ec5407bece2f`（0601311～0601314、4ファイル）、実装commit `e6c2eb919a0ff541f789f94a07c934c9a4277a15`（write-fault-v1、18ファイル）。今回の報告および新設計・試験コードは未保存。
- R1/R3/R2_PROOFFIX/WRITE_R1から派生runnerを再生成し、SHA256 `52d5bec9104f7650e74514c03210aa3d66a71b9fa5ff86b70ddd540849438860` 完全一致。実 role-db.mjs `b9c079a6ff755e51961ab9016653a2636ec59e9ce1fb2105868fab409f063fe3`、fence.mjs `6513992e6f35a4d7e13ee7ad7cd47867eb06dc5f112cffe2975208feefb10664`、旧loopback-fault-proxy.mjs `edd3dfc10cdbd44d9a01b0f271bb8fdf78bb942c8a7a248ce19004f3861a63c8`。frozen/には元の相対import構造を含めた15モジュールを置く。FROZEN.sha256で照合する。既存ソース無変更。

## 実装済み試験専用部品
`role-commit-cut.mjs` は一つの独立role transactionに対する試験専用のNode pg Client派生クラスを提供する。対象はPersona dispatchまたはCivilization relay、固定role/app/login/database/loopback port、CA検証有効、接続1件、arm一回。既存のraw TCP proxyを使用しTLSを終端しない。armには事前に独立管理接続が照合したPID・full XID・方向を渡す。`openRoleTransaction.finish('COMMIT')` 内の最終identity SQLを通過後に限り、`query('COMMIT', [])` の実送信直前でproxyをarmする。identity不一致、対象外SQL、再arm・二重COMMIT、応答先着・遮断証拠欠落は試験失敗。遮断証拠はPID/XID/方向/blockedBytes/cutのみ。DB確定判定は行わない。失敗時に独自再接続や再送はしない。これは永続的な隔離試験用部品であり、業務ワーカーの通常入口にimportしない。

## 次のAWS統合契約（未実装）
1. 既存8サービスの正式な認可・署名・予約・発行・送信claimを使用。試験専用起動入口で対象の書込TXにのみ上記probeを割り当てる。通常のissuer/dispatch/relay等の資格情報・固定操作・IPCを変更しない。root側の試験専用制御と対象role workerのprobeを接続し、操作ID・backend_start・PID・full XID・独立クラスタ識別・DB名・TLS・対象relation lockを照合してからarmする。通常のIPCにfault操作や任意SQLを追加しない。新しい試験入口と接続管理の実装・検証が必要。
2. 両OS×方向4ケース。toServerでは対象COMMITの暗号化済み要求を遮断し、書込先XID aborted/receipt・attempt・対象業務行なし。toClientでは対象COMMIT応答を遮断し、書込先XID committed/receipt・attempt・業務行が同じXIDで各1件。いずれも対象roleがCOMMIT ACKを受け取らず、既存runtimeはUNKNOWNを安全に扱う。復旧読取で不在と確定済みを区別する。予約・操作claim・発行・署名受付・送信claimは保持し、自動再送・後続の未認可操作は禁止。非対象TXのrollbackとlock解放を独立接続で確認。再起動後も証拠一致。実DBの確定証拠がなければTCP遮断PASSだけで完了としない。
3. 両OS停止競合。既存Persona管理 `persona_r37c_control.stop_v1`（CAS/append-only pin_event）と、各OS `fence_lock_v1`/`advance_destination_fence_v1` を使う。局所receipt/attemptのdeferred guardを維持。stop-firstでは新規書込の拒否を、write-firstでは先行確定receiptが失われないことを、実ロック待機・確定順序・XID・行証拠で確認する。期限切れを停止拒否として扱わず、同じfreshな試験入力で停止前のrollback可能な正経路を先に証明する。片側停止・異なるchange_ref/revision/manifest・未確定は全体停止未確定。両fenceが一致しても `classifyStopFences` はSTOP_FENCES_OBSERVED_HOLDのみを返す。Persona管理正本の停止行の独立照合が別途必須。write-first/stop-first両方向のスケジューリング、必要なfixture分離と件数、再起動証拠はAWSランナーで確定する。
4. 既存R3・予約R2・書込R1の必須markerを維持。新しいmarker・件数・既存30件との整合性を固定し、全欠落検査を行う。正常日CPB3は証拠照合のみ。Web3件停止・自動復元、隔離環境削除、IAM/RPM/runtime不変、Git別commit、既存HEAD/index保護。本番DB/実root/実鍵/本番Auth/実dispatchは別承認。

## 配布前検証範囲と限界
Node 22.16.0、実loopback TCP/TLS、TLS相互接続はサーバ証明書の検証付き（クライアント証明書認証ではない）。合成行プロトコル・合成DB応答を使用。role-commit-cut.test.mjs 14件（うち実凍結role-db.finish経由4件）、stop-fence-evidence.test.mjs 7件（実凍結fence verifier、Ed25519合成署名）、合計21件PASS。frozen原本15件＋proxy SHA照合。AWS実PG17・実8プロセスの追加統合、両OS実停止競合、Git保存、UIは未実施。今回は新規のAWS実行入口は配布しない。主要工程13/15=86.7%、RELEASE_GATE=HOLD。
