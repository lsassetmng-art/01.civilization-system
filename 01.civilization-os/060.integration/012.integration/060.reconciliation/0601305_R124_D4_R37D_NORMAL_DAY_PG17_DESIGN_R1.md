# R124 D4 R37D 正常日・CPB3回帰専用ランナー R1

## 目的・責任境界
R28で2026-12-19 UTCに採取した隔離PG17.11の凍結原本を保護し、R8の正式 `--close` 分岐を実行する。2026-12-19のactivation_partial（core不変）と2026-12-20のordinary（空日、六軸の既定維持減衰）を実経過UTCで検証する。正常日確定可能時刻は2026-12-21 09:00 JST。R33の別事案凍結原本を代用しない。実稼働DB、実Auth、実鍵、実dispatch、スケジューラ、UI、独立サービス新経路の通信断・ロック喪失競合はこの試験範囲外。

## 回収原本の既知SHA256照合
- R28 wrapper: `086367b65da47d4f3bbec693015cc4a3bc604c6c4da1736297000671a46d7ab0`
- R8 original: `80b2f1b4674c116050859d87c1e80781960c489bf93b8d07ac4f61dea00f7aee`
- close-day.sql: `ab7421e6cd67a94f5f5cfef9461c4f2b31c16ffcf80d0556bcb0c6a37e26b23c`
- R28 capture report: `586dc915b82a5278c0256605915c8f8ce26d818934654812d1953e46b6fac270`
- R28内の実際の適合済みR8 runner: `cab1337afade03e0d7a207ec00706a50826e364074b9c4a814bf628d56193961`。R8原本とこのrunnerから抽出したclose-day.sqlは回収SQLとバイト一致。SQL・既存原本を編集しない。

## AWS入口と停止条件
R28の既存SSM transport、認証、instance identity、排他、結果envelopeのhash検査を再利用。採取用のbundle生成とDB起動経路は含めない。既存AWS profileの認証だけ使用し、自動ブラウザ認証は行わない。失効時は既存の認証専用手順の後 `--resume`。新しいlocal plan名と既存の共有lock/pending。送信結果不明なら再送しない。完了済み記録があれば新規実行禁止。AWS上に既存のevidence出力先、残留clone、lockがある場合は新規close禁止。

AWSで `/home/civilization/.r28-day` の凍結元、元input、コピー済みsource、元runner、SQLの既知pinを照合。`capture.sha256` の既知hash `cf11c68ab1f51908e22ea09d28686fb6044dd4c3f1628e1aa6689825cb891866`、input manifest `3dd86d9821a912f9511585cfb93f2e24563449324b9ef1e9f5f1e14435a401c7`、R27 runtime manifest `570679002628e2f55f7a2910c8ac76befa75eea169974360f6c5b943f1065aea` を固定。凍結DBの全ファイルmanifestを再生成・比較。実行前後で原本不変を確認。非rootの既存civilizationユーザーでユーザー所有データを検証、実行。既存PG17.11と4wrapperを照合。RPM/runtime更新なし。

Web3サービスだけを一時停止し、384MiBの既存メモリ安全条件を維持。試験終了時に元の状態へ復元。元から停止中のサービスは起動しない。復元失敗、原本差異、残留clone/lock、強制終了等ではHOLD。正常/通常エラー時のclone削除は元R8の終了処理に委任し、外側は不明なcloneを強制削除・起動・再送しない。原本も削除しない。異常時にroot stageを保持することがある。

## 既存R8の実試験
- 完了済み実UTC二日を確認、独立cloneの全ファイル一致、original never started。
- receiver evidence六検査、未解決incidentによるproof/close拒否、rollback前後の証拠一致。
- 五external world + internalの二日封印（10外部seal・2内部seal）、proof 2件。欠落seal拒否。rollback後状態不変、COMMIT後状態変更を確認。
- 部分日core不変、通常日正確な六軸・関係値（0,0.418,0,0.9951,0.0255,0.019,0.22491）、日次証拠2件・clock d+2、proof link、acceptance 4、emotion receipt 2。
- 再起動後のproof/closeの冪等再実行とsnapshot一致、8 function hash/ACL。隔離clone停止・削除、原本hash再確認。検証済みevidenceを隔離HOMEに保存しmanifest hashを結果に出す。

## 検証範囲と現状
ローカル: 回収4ファイル既知pin一致、適合runner SHA256、SQL原本一致、Bash構文、既存SSM envelope10件と必須16 marker欠落拒否、認証分類14件、転送計画自己試験、実際のpreflight関数の模擬source試験（正常、DBファイル改変、source drift、symlink、残留clone、lock、起動中DBの拒否・復旧）。2 SSMステップの生成成功。実AWS/PG17未実施、現AWSの凍結原本の存在・一致は未確認。D全体の完了判定ではない。実装原本に変更なし。今回の運用設計・配布ランナーのGit保存は未実施。実AWS報告と合わせて保存対象とする。リリースHOLD。
