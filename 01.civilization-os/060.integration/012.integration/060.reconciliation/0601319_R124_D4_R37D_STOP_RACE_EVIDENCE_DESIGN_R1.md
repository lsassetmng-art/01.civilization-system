# R124 D4 R37D — 停止競合証拠検査 R1

## 確定した先行検証
- 2026-12-29 AWS COMMIT遮断報告 SHA256 `0bc47a556445acad635d914e29b643a5383ff405b98ee6a333b7dbdb30f3188e`。32 SSM steps、Persona/Civilization要求/応答4ケース、独立復旧36件、隔離削除、Web3件復元、R23_VERDICT=PASS、LOCAL_EXIT_CODE=0。本番未接続、RELEASE_GATE=HOLD。
- 実行原本 SHA256 `3225c65c50eccd65fd8e89a94232a5dc9f2ff4cee944d398c1f640b4b60d606b`。既存のSQL・通常ワーカーは変更しない。

## 実コードから確認した責任境界
- Persona管理正本 `persona_r37c_control.stop_v1` は `current_v1` の advisory xact lock 12400421002 を取得し、現在revision・manifestをCASし、pin_eventの追記だけを行う。pin_eventに writer_xid 列はない。隔離試験で凍結前の行の xmin を実際に捕捉した管理停止TXのfull XID下位32bitと照合し、別の `pg_xact_status` で確定を検証する。xmin単体を永続的な確定証明として使わない。
- Persona `fence_lock_v1` は上記advisory、任命ロック(124004,21001)、operation_receipt_v1のShareRowExclusiveLockを取得する。Civilizationは独立クラスタのoperation_receipt_v1のShareRowExclusiveLock。管理面停止と両局所フェンスは同一TXではない。
- 各 `advance_destination_fence_v1` は同じ局所ロックと署名proof/CASを使用する。`destination_fence_event_v1` は writer_xid を保持する。既存 `classifyStopFences` の結果はSTOP_FENCES_OBSERVED_HOLDであり、全体のreleaseを許可しない。

## 今回の新規試験専用部品
`stop-race-evidence.mjs` は独立隔離fixtureの管理観測接続だけで使用する。通常サービス・IPCへ追加しない。固定SELECTのみ。
1. `waitStopBlocked` は待機側と保持側のPID・backend_start・捕捉済みfull XIDの下位32bit・DBを一致させ、pg_blocking_pids とpg_locksの同一ロックオブジェクトを同一SELECTで検査する。管理advisoryキーの分解は classid=2、objid=3810486410、objsubid=1。局所フェンスはrelationのShareRowExclusiveLock。pollの上限1800msは既存管理lock_timeout=3秒未満。呼出側のSQL timeout/接続隔離/実際の捕捉を別途必要とする。XIDの数値大小を確定順序に使わない。
2. `readCommittedStop` は既存routes.verifyOwnersで二つの隔離DBの同一性を検査し、最新pin_event、両局所停止行、同一deployment/revision/manifest/change_ref、管理full XIDと局所writer_xidの確定、実凍結verifierによる署名proof、既存classifyStopFencesのブランド付き観測を照合する。すべて一致しても STOP_EVIDENCE_OBSERVED_HOLD。実行許可・再送・releaseはいずれもfalse。異なるrevision等は拒否。
3. 管理・局所の観測は別々のreadである。全世界停止の原子的スナップショットを意味しない。隔離試験で競合処理終了後・再起動前の固定状態を照合する。

## AWS実行へ接続する残工程
- 既存runLiveStagesの単一deploymentは最後の停止で閉じる。独立した停止競合試験ケースのfixture/権限準備・隔離を設計してから接続する。同じ停止後に旧pinを再有効化しない。
- write-first: 実8サービスの書込後・COMMIT前に試験用barrier、先行TXのPID/XIDを捕捉し、管理停止の実待機を観測。局所停止との競合も対象クラスタで別途確認。確定済みreceipt/attempt/業務行が失われないことを独立読取で証明する。
- stop-first: freshな同一条件で停止前の正経路を証明した後、停止が先に確定する競合を作る。期限切れや不正署名を停止拒否に数えない。管理面で拒否される経路と既発行permitに対する局所フェンス拒否を分ける。局所停止証拠は同じchange_refで独立に照合する。
- 隔離fixture内の実DB接続、競合スケジューラ、書込件数・再起動証拠、AWSランナー、Git保存は未実装/未実施。本番設定・実root・実鍵・UI・リリースは別ゲート。

## 検証結果
Node v22.16.0 / `node --test --test-reporter=tap stop-race-evidence.test.mjs`: 19/19 pass, fail=0。実凍結fence verifierで合成Ed25519署名を検証。SQLは模擬query応答であり、PostgreSQLでの実行検証・実ロック待ち・停止競合は未実施。既存原本無変更。R37主要工程13/15=86.7%、RELEASE_GATE=HOLD。
