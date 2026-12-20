# R124-D4 R37C — V4任命・失効 PG17隔離統合 R1

2026-12-20 JST。5権限分離の実装は承認済み。本番導入承認ではない。RELEASE_GATE=HOLD。旧R30原本未回収。

## 1. 確定原本

設計0601261のcommit `18f2851d5b697fad896fab190457ade13ae33718`、SHA256 `8653ce0e1520269cd3f5a655ca2a699bdd996999c73ce6b0a671023255400959`。V4保存実装commit `6b82c712387be1a8c7141378c5595ceea5272633`。前回Termuxで単体156件、設計とコード5ファイルのGit保存PASS。R36の既存成功ランナーのSHA256 `f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9` を固定し、独立派生ランナーだけを生成する。元R36およびV4 SQLの上書きなし。旧R31/R36の回帰試験を保持する。新規テスト用パッケージ5ファイルのみGit永続保存。全18依存ファイルのローカル・remoteバイト一致を要求する。

## 2. 実行・責任境界

既存R36のAWS隔離PG17.11（loopback TLS・Unix socket・固定データディレクトリ・固定インスタンス）以外に接続しない。既存のR31/R36回帰と再起動確認を先に完了させる。既存R36のHTTPS試験サーバが閉じる前に同じAuth verifierで合成fixtureの任命管理者claimsを検証し、隔離work内の0600ファイルにのみ保存する。新規テストはそのclaimsを使用し、Persona DBの現sessionとgrantorを再照合する。これは本番Auth、Civilization側のV4 subject/binding認証、新規runtime専用ロールによる正常任命の実証ではない。V4 SQLは既存storage ownerとして実行。新規LOGIN、GRANT、SECURITY DEFINER、実行サービス接続を作らない。既存の合成fixtureの2人目を3役の保存試験に使用する。これは異なる任命を検証するだけで、同一事案での兼務を認めない。秘密鍵はメモリ内生成、claims・証拠本文・鍵はログ、Git、公開成果物へ出さない。

## 3. 試験と不変条件

未承認導入拒否、同一SQLのDDL rollback、導入後catalogと無証拠V4直接挿入拒否を必須とする。旧関数本体・旧ACL・共有テーブルRLS・既存user trigger・既存制約（V3→V4 allowlistの差分以外）・role membershipsをhashで比較。新規FK由来の内部triggerは比較から除外する。旧R36 evidence SQLを新規3role行だけ除外するSELECTに派生し、旧データと保護状態のdigestを維持する。V4 owner fixtureでは、MFA/不正grantor拒否、prepare無しrecord拒否、TX rollback、3役の任命、単一消費/重複任命拒否、異なる鍵の失効拒否、3役の失効と他役の維持、旧roleからのアクセスとtruncate拒否を試験する（12件）。6件の任命/失効行と6件の操作承認・署名証拠の元バイト一致、再起動後digest完全一致を要求する。真の同時実行競合、物理DB分離、専用サービス、実Auth、本番任命、承認消費DBは別工程。

## 4. 事前検証と停止

派生ランナーが展開する11ファイルをローカルの隔離stageに実展開して全SHA256を再計算し、改変拒否も検証する。既存R36のSSM最終判定に今回の6必須markerを追加し、旧成功markerのみではPASSにしない。独立派生ランナーSHA256 `74a38612b6df00364616129629ba105613b8cd50365199b2bb0558956fc12da4`。既存R36署名/任命回帰、SSM結果検証、AWS認証診断、転送計画のself-testを実行する。今回の配布環境にPG17実行系がないためSQL自体の動作は未検証。AWS隔離試験で判定し、失敗時は既存ランナーのcleanup/rollbackを適用。実DB・既存サービス・凍結原本の変更は禁止。既存R36の実行スクリプトを利用し、認証失敗時は同一実行計画の--resumeを使用する。

- e1659a640df3e285771e429d56fcc33d24280ef8330e2994820d83247c319133  `README.md`
- cbcb64be59db91a8b3a0ce3a3ff633518e84e4ceb00c08bf72bb47ac0e529cd8  `derive-v4-runner.cjs`
- 2a0aa26e66329a09b31561a36591569f896de41df9d358b433e92fb07d23606b  `owner-fixture.mjs`
- 8ec06ec2a1fcb82fe0f15056a0d90f966a0c4356fd4733270e163cd542b4dce6  `run-v4-fixture.sh`
- 1214e3923fbae293ef1faecde072adfc87e70a2349280e06131ee61a7fa44a40  `stage-manifest.json`

R37C_APPOINTMENT_PG17=NOT_RUN / R37C_RUNTIME_AUTHORIZATION=NOT_IMPLEMENTED / R37C_CONSUMPTION_DB=NOT_IMPLEMENTED / RELEASE_GATE=HOLD。
