# R124 D4 R37D 最終回帰準備・R3成功証拠固定 R1

## 確認済み
- R3報告 `R22_R124_D4_R37D_BUSINESS_SERVICE_PG17_R3_TX_ABORT_87hk82fV.txt` SHA256 `c69ad0da6b9cc74131bd67b50cfb6a36fa6f713fe1912e7c4c79cf7cfa26c023`、SSM最終 `128d06aa-75a1-4e42-8d44-42b26763c19f`、`PASS_R37D_PG17_BUSINESS_SERVICE_ISOLATED_FIXTURE_ONLY`、LOCAL_EXIT_CODE=0。
- 独立8プロセス、正常・復旧12段階、専用復旧読取、`peer|authority.actor|ROLLED_BACK`、既存24段階証拠照合、両OS実TCP障害（先行経路）、試験cluster/host cleanup、既存3Webサービス復元、IAM/RPM不変を確認。R3では非本番の合成鍵・Authを利用。Web停止前386812 KiB→停止後563196 KiB、約172 MiB改善。EC2増強なし。新経路の実通信断・対向ロック喪失競合は別ゲート。
- Git設計0601302/0601303: `0300b0fdcdea39d70d46c67335e367c456bec7cf`。実装10ファイル: `6526d52f0cbecc33d0f97aaea5d53bf8c9787210`。GitHubのcommit file listで確認。今回のメモはGit未保存。

## 正常日確定
- 回収したR28報告 `R22_R124_D4_R28_AWS_PG17_6du3Lv0H.txt` SHA256 `586dc915b82a5278c0256605915c8f8ce26d818934654812d1953e46b6fac270`。`CAPTURE_UTC_DAY=2026-12-19`、`CLOSE_NOT_BEFORE_JST=2026-12-21 09:00`、`R8_ELAPSED_PROOF=NOT_RUN`、`PASS_R28_PG17_CAPTURE_WAIT_ELAPSED_DAYS`。時刻条件経過と正常日成功は区別する。
- R28停止済み凍結原本 `/home/civilization/.r28-day/.d23b-r8-real-day-v1`、frozen manifest `cf11c68ab1f51908e22ea09d28686fb6044dd4c3f1628e1aa6689825cb891866`、input manifest `3dd86d9821a912f9511585cfb93f2e24563449324b9ef1e9f5f1e14435a401c7`、runner `cab1337afade03e0d7a207ec00706a50826e364074b9c4a814bf628d56193961`、runtime manifest `570679002628e2f55f7a2910c8ac76befa75eea169974360f6c5b943f1065aea`。現在のAWS原本は未照合。R33の異常事案凍結データで代替しない。
- R29の固定R28 wrapper SHA256 `086367b65da47d4f3bbec693015cc4a3bc604c6c4da1736297000671a46d7ab0`、R28報告のR8 original SHA256 `80b2f1b4674c116050859d87c1e80781960c489bf93b8d07ac4f61dea00f7aee`。CPB3 close-day.sql既知pin `ab7421e6cd67a94f5f5cfef9461c4f2b31c16ffcf80d0556bcb0c6a37e26b23c`。GitHubから現行refで当該SQLを取得できなかった（404）。原本照合が必要。
- 既存wrapperの--closeが凍結原本そのものを変更しないか、AWS runtime/manifest/独立clone/各3 close block、実UTC日、正本日次確定、既存ledger/署名/ACL/未解決配送拒否、再起動・失敗時復元、CPB3の必須回帰を実コードで確認してから正式ランナーを確定する。未検証の--closeを起動しない。

## 今回の実施範囲
- `R37D_NORMAL_DAY_SOURCE_RECOVERY_R1.sh` はTermux上の限定ファイル名候補・既知SQLパスを照合、原本と一致するファイルだけ小容量tarに収める。Git fetch/checkout、AWS接続、DB起動、原本変更なし。既知ハッシュ不一致は採用しない。ZIP/アーカイブ内の探索は未実装。端末で原本が見つからない場合は保存済みアーカイブ等の別回収経路が必要。Bash構文・8条件の自己試験・取得済みR28報告を使った模擬HOMEでの梱包試験PASS。実Termux未実施。
- D全体の完了条件は独立サービス新経路の障害/ロック競合と正常日/CPB3回帰の実証。EはAWS UI中心の試験とリリース判定。実root・実鍵・本番接続は別承認。主要工程13/15、RELEASE_GATE=HOLD。
