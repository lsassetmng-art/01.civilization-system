# R124 D4 R37D — 独立サービス書込障害競合 PG17 R1

## 確定済み前提
- R2予約障害実機報告 2026-12-29、SHA256 80cfbcd25c676e50a2f9d29ec9715d835694bb42f5de6df6ff2c1302959f9ea7、最終コマンド 52af6c78-5bc6-49ee-aea1-e3bec0933c97、予約before/after、全31ステップ、隔離削除、Web3サービス復元、R23_VERDICT=PASS、LOCAL_EXIT_CODE=0。
- 正常日CPB3成功報告、R3独立8サービス成功報告は既存0601308/0601309。再採取・正常日再確定はしない。設計先端 50a3b2480bf0e9082bb3a4cc51ce5d2df63076b3、実装先端 07638b0c7fa35722125504ddc21df388b64fe4c8（2026-12-29確認）。
- 予約R2派生ランナーSHA256 3e9a299c3f1f7200c947b5be3bb433e2aed5d03ad7a4cce5dcde75b88470957b。前段R1・R3・R2_PROOFFIX配布原本と既存payloadの固定値を厳密に照合。新派生ランナーSHA256 52d5bec9104f7650e74514c03210aa3d66a71b9fa5ff86b70ddd540849438860。

## 責任境界と今回の実PG17試験範囲
通常 runtime、認可・署名・SQL、運用ロール、R3のIPC・TX失敗判定は変更しない。隔離fixtureだけの派生coordinator/runtimeにrunWriteの最終両check前後の一回限りのHTTP barrierを追加する。既存予約用fault-runtimeを発行・書込に流用しない。固定モード（consume_intent / write_source_receipt、正常承認、priorなし）以外のfault要求は拒否。承認・予約・発行・署名受付・送信claimを既存8サービスの正式経路で確定した後にのみwriteのhookを発火させる。試験は両方向の4ケース。

| 書込先 | before（両最終check前） | after（両最終check後） |
|---|---|---|
| Persona（consume_intent） | 対向peer終了、両TX aborted、receipt/attemptなし、NOT_OBSERVED_HOLD | 対向peer終了、対向aborted、Persona committed、receipt/attempt同一XID、COMMITTED_ACK_HOLD |
| Civilization（write_source_receipt） | 正式intent/attestationを先に確定。対向dispatch終了、両TX aborted、receipt/attemptなし、NOT_OBSERVED_HOLD | 正式intent/attestationを先に確定。対向dispatch終了、対向aborted、Civilization committed、receipt/attempt同一XID、COMMITTED_ACK_HOLD |

これは期待値。実AWS結果未取得。管理接続は既存routes.verifyOwnersで独立クラスタID、データdir、PG17.11、ポート、DB名、Unix管理接続を確認。対象接続はTLS、login、application_name、backend_start、XID、idle in transaction、ShareRowExclusiveLock、対象relationを一意照合してから対象以外でないことを確認し終了。XID結果、PID消失、lock解放、両OSのreceipt/attemptと業務行、予約・操作claim・発行・署名受付・送信claimを独立管理接続で照合。予約/issue claim/issue record/dispatch claim/signer admissionの5つの確定済みPersona XIDは相互独立。失敗した書込も永続送信claimを保持、再送不可。書込先の確定を全体停止確定と混同しない。後続書込は各faultケースで行わない。

## 集計と再起動証拠
既存正常/復旧12段階と予約2境界を維持。新規4承認、8操作（Civilization向けの先行intent/attestation各2件を含む）、6確定receipt、2失敗書込。Persona receipt 21、Civilization receipt 9、署名受付36（Persona26/Civilization10）、予約38、権限claim48、発行claim37/record36、送信claim33、承認12、消費intent7。既存の送信のみ確定した1件に今回の明示的に確認した失敗2件を追加し、その他の送信claimとexecuted attemptを厳密照合。新規4selectorを保存して再起動後にも2欠落・2確定を復旧読取で確認し、全30receiptを検証する。既存全行digest照合を維持。30件のうち従来24件は以前の回帰を含む。必須結果186項目を全欠落拒否検査。Web3件停止復元、隔離cleanup、IAM/RPM/PGランタイム不変を維持。

## 配布前証拠・保存
write-evidence.test.mjs 15件PASS（模擬DB・派生coordinator）、前回別UID実Unix socket試験25件再実行PASS（合成DB応答）、新派生起動原本46件、stage9件、Bash/Node構文、ランナー186必須marker selftest PASS。全930件を再実行したのではない。設計4件（最新予約報告、PROOFFIX、書込回帰、今回設計）と別パッケージを保存する。既存R2パッケージと先行設計の実Git blob照合、HEAD/index不変、fast-forwardのみ、競合停止。今回のGit保存・AWS実機は未実施。

## 残るGO条件
独立サービスを通る対象write TXそのものの実TCP COMMIT要求/応答遮断は別条件。今回のbackend終了は対向ロック喪失であり、書込先COMMIT応答消失とは異なる。両OS停止・書込競合（stop-first/write-first、同一revision/change_refの両fence証拠）も未実施。AWS UI、本番Auth/実root/鍵/DB導入は別承認。全体13/15、RELEASE_GATE=HOLD。
