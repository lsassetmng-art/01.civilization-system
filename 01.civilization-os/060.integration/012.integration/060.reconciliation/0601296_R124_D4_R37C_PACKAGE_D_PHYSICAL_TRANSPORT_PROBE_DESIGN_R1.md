# R124 D4 R37C Package D — 物理クラスタ・実TCP COMMIT障害試験 R1

2026-12-27 JST。隔離検証専用。本番導入・実root・実鍵発行は別承認。RELEASE_GATE=HOLD。

## 原本・検証範囲
- C R3 AWS報告 `R22_R124_D4_R37C_PACKAGE_C_LIVE_AUTH_PG17_R3_DnrBs1SR.txt` SHA256 `d1124bdac58723aeda02d0ffe5dc86cbd18488526adf05b8863e131dd03a36dd`、L473–545及び569–592。正常/復旧、停止、TLS、再起動、cleanup PASS。Cの合成HTTPS認証と同一クラスタ内別論理DBの証拠。
- R3設計 `0601295_R124_D4_R37C_PACKAGE_C_LIVE_AUTH_INTEGRATION_DESIGN_R3.md` commit `4f9f5ea7586a4abc70984bee0dd14e1530bdbce6` blob `a420f3c3f04e2c19ea6d71e5966949b3e0ef437a` SHA256 `149e400dd18e59dc85fb9bd1067d735dbc0a058e40b4b2d52da5561ee531e205`。派生元AWSランナーSHA256 `ca34bf0b8b414c0f4dba3e4f8c42c7f91e1ac1c62bf1bd3eba1e3c60c51cfc23`。旧原本は不変、旧業務fixtureは同じクラスタ構成のまま実行する。
- 前回の `R124_D4_R37C_PACKAGE_D_ISOLATION_GATE_DESIGN_R1.md` の独立identity validator / loopback fault proxyをそのまま取り込む。今回の追加は独立PG17検証runner、固定試験表、別役割、TCP fault、証拠・再起動・cleanup。Dの業務SQLを独立クラスタに配置した検証ではない。

## 物理クラスタと権限
1. 凍結C R3のA/B/C・24段階回帰を実行後、従来クラスタを完全停止する。既存AWS runnerの隔離作業root内の `d-physical/p/db` と `d-physical/c/db` に別々の `initdb`。同一EC2、同一OSユーザーでの試験であり、実サービス・OSユーザー・署名者分離とは異なる。異なるdata/socket/port/system_identifier、PG17.11を固定Unix socketから検証。新規クラスタをコピーで作成しない。
2. 各クラスタ別自己署名TLS証明書、loopbackのみ、HBAは管理者Unix socketと固定された書込・読取ログインのhostsslのみ。公開権限取消、writer INSERTのみ、reader SELECTのみ。別CA・他OSのログイン・平文・読取書込・writer参照/更新/削除を拒否。管理者パスは固定隔離socketでありサービス入口にしない。試験用表は `r37d_probe.evidence(id uuid PRIMARY KEY,payload text NOT NULL)` のみ。実配送・承認・鍵正本に変更なし。
3. 既存メモリゲート393216KiB以上、各クラスタshared_buffers 8MB、max_connections 8。空きポート選定競合は起動失敗でHOLD。既存AWSサービス停止やパッケージ追加を行わない。

## TCP障害と証拠
- 各OSでTLSを終端しない単一接続fault proxyを使用。固定INSERTをTX内実行し、独立readerから未確定を観測、backend PIDが読取可能であることを確認。COMMIT直前に片方向遮断。応答遮断時、別のTLS readerで確定したID/payloadを完全一致で確認した後に実TCP切断し、元Clientがエラーになることを要求。再接続した独立readerの確定証拠と一意制約の重複拒否を検査。要求遮断時は切断後backend消失と行不在を確認。対向クラスタに同じIDが存在しないことも確認。遮断バイト数のみでcommit確定を判定しない。自動再送なし。重複INSERTは明示的な一意制約の否定試験のみ。発行claimや配送そのものの通信障害試験とは区別する。
- 一方のクラスタだけ停止・再起動し、他方のpostmaster start timeの不変性を相互に確認。両クラスタのsystem_identifier、data/socket/port、固定行の内容を再読取し、start timeは各自変化し他の観測値は不変とする。
- cleanupは子trapと既存R11B終了処理、既存AWS root cleanupで限定新規パスを対象とする。postmaster停止未確認時は削除せずHOLD。試験用ログイン/証明書/DBは隔離rootと共に削除。既存3サービス/RPM/IAM不変の既存検査を維持。

## 保存・GO条件
- 新規Git package `growth-applied-delivery-package-d-physical-transport-v1` のみ。従来設計/実装は固定、R3の新規20ファイルも既存リモート依存へ含める。設計と実装は別commit。ローカルHEAD/indexは変えない。旧原本ハッシュ、731回帰、143必須marker欠落拒否、4展開原本照合、Git競合/再実行自己試験を必須にする。
- AWS PASS名称は `PASS_R37D_PG17_PHYSICAL_TRANSPORT_PROBE_C_COMMON_CLUSTER_REGRESSION_ONLY`。物理独立クラスタ上の試験表と、従来クラスタ上のC回帰を区別する。新規実DB動作、正常日回帰、独立OSサービス・鍵・実行資格の隔離、C業務ワークフローの独立物理配置・停止/失効競合・実配送COMMIT障害、AWS UI、本番Authは未検証。両DB停止証拠が揃わなければ全体停止を確定しない。片側切断で失われたロックを他DBの原子性証明に使わない。D未完、13/15（86.7%）。
