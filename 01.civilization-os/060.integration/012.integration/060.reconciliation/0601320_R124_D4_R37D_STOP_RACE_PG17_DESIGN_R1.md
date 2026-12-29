# 0601320 R124 D4 R37D STOP RACE PG17 R1

## 範囲・責任
- 承認済み隔離検証のみ。本番導入、実root、実鍵、実配送、IAM変更は禁止。既存ランナーのサービス休止・復元、PG17.11二物理クラスタ、固定接続、署名者2＋DB接続6の独立プロセスを再利用する。
- 元のCOMMIT遮断ランナー SHA256 `3225c65c50eccd65fd8e89a94232a5dc9f2ff4cee944d398c1f640b4b60d606b`。前回成功報告は0601318、SHA256 `0bc47a556445acad635d914e29b643a5383ff405b98ee6a333b7dbdb30f3188e`、最終SSM `f4fa1ce1-57d2-446a-90b9-dcd38a4473e2`、32段階、終了0。前回の正常日CPB3は再確定しない。
- 既存業務SQL、通常の認可・署名、停止SQL、workerの実行入口は変更しない。隔離fixtureの停止競合オーケストレーションと観測・派生スクリプトのみ。停止処理は既存 control.stop_v1 と destination fence の署名済み advance を呼び出す。

## 手順・成功条件
1. 既存正常六段階のPersona consume_intent とCivilization write_source_receipt に最終確認後の同期点を設ける。独立writerのPID・開始時刻・full XIDを両クラスタで確認。管理面の専用TLS接続とCivilizationの隔離owner接続が停止処理を開始し、実writerに対して待機することを pg_stat_activity / pg_locks / pg_blocking_pids で立証する。Persona管理面はlifecycle bigint 12400421002、Civilizationはoperation_receipt_v1 ShareRowExclusiveLock。書込確定後に停止側2TXをrollback、両停止のabortedと元の停止状態不変、業務証拠を照合する。これは両方向の書込先行／停止競合rollbackであり、両方向の停止確定ではない。
2. 既存の全予約・書込・COMMIT遮断回帰が終わってから、停止前に新規の独立操作（stop-first）を事前検証し、さらにfreshな既存owner probeをrollback試験する。別のPersona正常書込を追加し、同様の競合を観測。書込確定、対向TXのrollback、関連する予約・発行・署名・送信記録を確認する。
3. 管理面の未確定停止に対して独立issuerの待機を実測。その後管理面停止とCivilizationの局所停止を確定し、issuerのrollback、RESERVATION_ROLLED_BACK_HOLD、実行許可・自動再送・releaseなし、関連16テーブルに対象操作なしを検査する。Persona局所停止を同じchange_refで確定。fresh owner probeの局所フェンス拒否と管理面拒否を期限切れから区別する。停止処理を再開するfixtureは作らない。
4. 独立管理接続で3つの停止記録の同一deployment/revision/manifest/change_ref、署名、各full XIDのcommittedを照合する。停止証拠の判定はHOLDであり運用権限ではない。
5. 全37件の書込証拠、追加停止ケース、3停止記録、停止先行操作の不存在をPG再起動後に照合。fixture logins、専用プロセス、DB、stageを削除し、Web3件を元の状態に復元する。

## 不変性・試験境界
- 追加競合署名だけ45秒（正式契約上限120秒、承認および観測期限を超えない）；旧fixtureの通常10秒は維持。fresh probeも45秒。期限切れを停止成功としない。待機証拠は1.8秒以内、競合停止SQLのlock_timeoutは3秒。失敗時はrollback・接続閉鎖し、隔離ランナーのcleanupへ。COMMIT応答不明時の再試行はしない。
- 終端停止の確定を一度に限定する。Persona書込先行の確定、両方向書込先行の停止rollback、管理面停止先行の独立Persona予約拒否、両局所停止の確定照合、Persona ownerのfresh permit拒否を別々に判定する。Civilization書込先行の停止確定とCivilization fresh permitの停止先行拒否は今回の直接試験対象外。全体停止は片側の証拠だけでは認定しない。
- ローカル34試験（既存19＋追加15）は合成DB応答による証拠・接続・停止TXの検査。派生12ファイル照合、198必須marker欠落拒否、配布/Git自己試験は実DB成功を意味しない。
- 新規AWS marker: R37D_STOP_FIRST_PREVALIDATED、R37D_STOP_WRITE_FIRST_PERSONA_CONTENDER_ROLLBACK、R37D_STOP_WRITE_FIRST_CIVILIZATION_CONTENDER_ROLLBACK、R37D_STOP_WRITE_FIRST_COMMITTED、R37D_STOP_FIRST_INDEPENDENT_WAIT_DENIED、R37D_STOP_THREE_COMMITTED_EVIDENCE、R37D_STOP_RESTART_EXACT_37。すべてPASSを要求。既存191項目は維持する。
- Gitは0601318〜0601320、別パッケージ growth-applied-delivery-package-d-stop-race-v1 に限定。元の原本、ローカルHEAD/index、既存作業ファイルを保持。AWS報告は別保存。AWS実機・UI・本番承認未実施。RELEASE_GATE=HOLD。
