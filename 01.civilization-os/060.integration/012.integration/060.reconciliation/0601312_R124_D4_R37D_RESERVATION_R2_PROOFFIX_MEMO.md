# R37D 予約障害R2 配布検証メモ（2026-12-29）

- Termuxログ: AWS_AUTH、R3_AND_NORMAL_DAY_PROOF、R1_R3_ORIGINALS、R3_RUNNER_PIN、PRIOR_FAULT_REGRESSION、root44、stage6、派生ハッシュ照合の後に HOLD=NEW_TEST_PROOF。Git/AWS試験の開始前。
- 旧配布原本 SHA256 a031105e46f4cdcf67bbbbb9a65712e50bf5182d3981824f9075b1ceb7c2b56d。`node --test` は出力形式未指定なのにTAPの固定文字列を要求する。Node v22.16.0のspecレポーターで形式差を再現。端末の実際の出力形式は元ログ未取得のため未確定。
- 恒久修正: `--test-reporter=tap --test-reporter-destination=stdout` を明示。今回試験専用の新規出力ファイルだけを検査。終了コード0、TAP version 13、計画1..12、各集計行の一意性、順序付き12件のok、not ok/skip/todoなしを必須にする。異常時は欠落/重複項目または終了コードと末尾16行を表示し、保存・AWS送信に進まない。
- 旧原本は変更しない。埋込bundle、設計、実装、AWS派生ランナー、計画IDは不変。派生SHA256 3e9a299c3f1f7200c947b5be3bb433e2aed5d03ad7a4cce5dcde75b88470957b。修正は配布シェルの試験結果検証に限る。
- 新規12件、AWSランナー181項目、Git保存自己試験、配布全体自己試験PASS (Node v22.16.0)。実TAPを利用した正常判定と欠落・重複・失敗・skip・todo・順序不正・not ok・spec形式の8件拒否PASS。Termux実機/AWS試験/Git実保存は未実施。
- 本メモはGit未保存。実行計画がない今回の停止では--run、同一R2のpendingがある場合のみ--resume。実DB・本番変更なし。RELEASE_GATE=HOLD。
