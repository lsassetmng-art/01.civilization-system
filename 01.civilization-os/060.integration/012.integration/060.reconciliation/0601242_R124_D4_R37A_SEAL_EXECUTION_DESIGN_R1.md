# R124-D4 R37A — 独立seal実証 詳細設計 R1

日付: 2026-12-19 JST / 状態: R33既存契約の隔離実証用詳細設計、R37B/C未承認。RELEASE_GATE=HOLD。

## 根拠
R37 R2 正式保存 commit 42ed2f6ba8a15507cc879a657849a164612587eb / SHA256 82a69c236fbb11338c80cb49cf3f212fa83fcd7be6bdd9c5afb980329e2abd80。R33凍結manifest 5bfa238ffa387cb7c649f320a4d37295a31961ad87398b7c9a32da1e9cae7494。対象UTC日 2026-12-19。実証開始は2026-12-20 09:00 JST以降。実AWS時計・DB時計を照合する。旧R30全文未回収。

固定SQLは380A-R1 a831f5fab911c823300f4fc8c150e5c3937466e2c7c610da37091ee01edaae73、380B1 8d0f010c3c706d0c05c9c5d6453a2b263e4567b942042a0952d91e41bcd27753、380B2 dae9f2082ce815799ee9ce18507b372c2a101b77484e1968bc4a2cf9ddb8f459。インストール済み関数はprosrc MD5・owner・SECURITY INVOKERを検査し、SQL再適用しない。

- civilization.seal_growth_producer_day_v1(text,date): 8fc9ec8b06ed32f51fc3e8f8244c94e1
- personaos.seal_growth_internal_day_v1(date): 305742ce519a143e02f2e8aa6311bf48
- personaos.prove_growth_settlement_day_v1(date): 0dfa4d3d7ee59676d78445231a0e566f

## 実証順序
1. R33 manifestを全ファイルから再構成し照合。停止済み原本を所有者隔離した一時cloneへ複製。R24/R27実ランタイムのmanifest・PG17.11を照合。既存サービス停止・RPM追加なし。メモリ不足はHOLD。
2. Unix socketのみ、TCP無効、DB identity・正本時刻を検証。既存ownerによる再観測・全ユーザーテーブルの行ダイジェスト（許可4表を除く）、関数カタログ・過去sealとcursor不変部分のスナップショット。
3. 5外部世界とPersona内部のsealを1トランザクションで作成。許可変更: civilization.growth_producer_day_seal_v1の対象日5行追加、personaos.growth_internal_day_seal_v1の対象日1行追加、両cursorのnext_day/sealed_positionのみ変更。その他のユーザーテーブル、過去seal、cursor不変列を比較。
4. R33 verify-producer-seal.mjs sealedでbusiness対象の元署名、独立manifest再計算、対象membershipを確認。receiver ownerは既存R32観測を再実行し凍結時と完全一致。物理分離は未実証。
5. 全6 sealの存在確認後、380B2のprove_growth_settlement_day_v1を呼ぶ。D4SET_TRANSPORT_UNRESOLVED: business の厳密一致のみPASS。成功、早期日付拒否、seal不足、他エラーはHOLD。対象日のproofなし・許可状態不変を再確認。
6. clone再起動後に同一観測・拒否・データ一致。対象の証拠ハッシュを報告。cloneは終了後停止・破棄（正式本番証拠ではない）。R33原本・R24/R27 runtime・サービス/RPMの前後照合。R28へのアクセスなし（R28原本の再ハッシュは本工程外）。異常時は自分のcloneだけを停止・削除、停止不能なら残してHOLD。

## 実行・保存
R37A runner remote SHA256: 0d91f36a23e02f15043514b932c18cc34c018a8920e1654f6877c535a4f24c89。既存デプロイoperator/role、SSMハッシュ照合、送信結果不明時の再送禁止、resumeを再利用。設計書は先にリモート永続保存・照合。R37B/C、実Auth、物理DB分離、正常日回帰、AWS UI、正式承認・消費・隔離解除・配送再開は本工程の対象外。
