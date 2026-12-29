# R124 D4 R37D — 独立サービス書込境界回帰 R1（2026-12-29）

## 確定済み証拠
予約障害R2実AWS報告 `R22_R124_D4_R37D_RESERVATION_FAULT_PG17_R2_c2RyDQBH.txt` SHA256 `80cfbcd25c676e50a2f9d29ec9715d835694bb42f5de6df6ff2c1302959f9ea7`。最終SSM `52af6c78-5bc6-49ee-aea1-e3bec0933c97`。全31ステップ、`R37D_SERVICE_RESERVATION_BEFORE=PASS` と `R37D_SERVICE_RESERVATION_AFTER=PASS`、`R23_REMOTE_LOG_HASH=PASS`、`R23_VERDICT=PASS`、`LOCAL_EXIT_CODE=0`、隔離クラスタ・8サービス削除、Web3件復元。本番DB・本番Auth未接続、IAM不変、UI未実施。
GitHub上の設計 commit `50a3b2480bf0e9082bb3a4cc51ce5d2df63076b3`（0601304〜0601310の7件）、実装 commit `07638b0c7fa35722125504ddc21df388b64fe4c8`（reservation-fault-v2 14ファイル）を今回確認。最新AWS報告とPROOFFIXメモは次回保存対象。正常日回帰は別報告でPASS、再実行しない。

## 実コードと責任境界
R2_PROOFFIX配布原本からR3ランナーを再生成し、R2派生ランナーSHA256 `3e9a299c3f1f7200c947b5be3bb433e2aed5d03ad7a4cce5dcde75b88470957b` に一致。凍結coordinator.mjs SHA256 `12d0522e9dfa036787aee7c17546988fcc289162bbdc7461709b4eaccda5deb6`、R3 role-ipc.mjs `2dabaa4014fc29d6a08ca1627b3194d92f32b7b812da868b70ccd59dedd25408`、issued-writer.mjs `84afee03721fdb11be4d132a2feaa2724d1fbf669e0a3f9ff94467e8d2e365b4`。コードダンプはsource-pins内。書込経路は固定のPersona dispatch→Civilization peer/relay順。`destination.write` はPersonaの予約・発行・送信claimの完全一致を要求し、書込先だけにwrite、最終両check後に書込先だけをCOMMITする。局所COMMIT応答確定時は対向cleanup失敗でも確定を保持する。COMMIT要求・応答不明はUNKNOWN、既存issued-writerは再送せず回復読取を行う。

## 今回実施した恒久回帰試験
以前のfault-boundaryはcallbackが定数であった。今回は実際のcoordinator `runWrite` → `ports.destination.write` を、凍結R3 IPCと独立UID/GIDのLinuxプロセスで実行。各方向12シナリオ、合計24サブケース＋親テスト1件、Node TAP 25/25 PASS。DB応答・予約・発行・送信証拠は合成fixtureで、正式署名や実PG17業務行ではない。
各方向: 成功、予約digest不一致、未発行claim、送信digest不一致、書込拒否、target check拒否、opposite check拒否、opposite check時のプロセス終了、COMMIT要求消失、COMMIT応答消失、COMMITのROLLBACKタグ、最終check応答後の対向プロセスSIGKILL。各ケースでtargetのみwriteとCOMMITを許容、対象外COMMITゼロ、COMMIT要求回数を照合。3証拠不一致ではwriteゼロ。応答消失は合成commit 1/UNKNOWN、要求消失は合成commit 0/UNKNOWN、対向の最終check後死亡は局所COMMITTED/合成commit 1。この結果を全体停止や実DB成功と混同しない。

## AWS統合設計・GO条件（未実装／未実行）
次回は既存予約before/afterおよび正常/復旧12段階を維持し、独立8サービスの正規runtimeを通る書込を対象にする。旧予約専用fault-runtimeは予約後に強制HOLDを返すため、書込試験には流用しない。固定試験用派生coordinatorのみのbarrierをwrite transactionへ接続する。通常サービスのAPI・SQL・認可は変更しない。
- Persona destination（dispatch書込・peer対向）とCivilization destination（relay書込・dispatch対向）を別合成承認で検証。source段階の前には必要なintent/attestationを正式経路で確定する。
- 最終check直前/直後に対向DB backendを固定fixture条件で終了。管理接続で独立クラスタID、DB名、TLS、role、application_name、backend_start、XID、relation lockを照合し、対象以外を停止しない。対象外の失敗でPASSにしない。対向XID aborted・lock消失、書込先XIDの実状態、receipt/attempt・writer_xid・reservation/issue/dispatch claimを照合。
- COMMIT要求/応答遮断は既存実TCP/TLS cut proxy契約を独立role workerの対象接続へ固定して利用する。proxyを対象write TXのみにarmし、要求/応答の遮断bytesと実XID状態を別管理接続で検査。ローカルの合成COMMITイベント、IPC応答の模擬破棄を実TCP遮断の証拠にしない。
- receipt/attemptがない場合も送信claimを解除・再送しない。局所確定の応答不明は完全一致の復旧読取で観測し、確定済み証拠を保持する。既存履歴の集計に新規操作を厳密に加え、再起動後全行digest照合。
- 両OSのstop-first/write-firstは、局所fenceの競合順序とPersona管理正本の同一revision/manifest/change_ref、両fence committed disabledを別々に証明。片側停止だけで全体停止扱いしない。古い有効期限切れによる拒否を停止試験成功と扱わない。メモリ条件、Web3サービス停止復元、隔離環境削除、IAM/RPM/原本不変を維持。

## 保存・残作業
今回の恒久回帰コード、TAP、最新AWS報告、PROOFFIXメモ、ソースダンプをZIPに保存。Gitへの今回分の保存、AWS派生ランナー、実DB書込障害、全体停止競合、UI、本番root/Auth/鍵/DB導入は未実施。AWS統合が未完成のためTermux実行用の配布は行わない。追加実行を分けずに次回の実DBパッケージと集約する方針。全930件の再実行ではない。主要工程13/15=86.7%、RELEASE_GATE=HOLD。
