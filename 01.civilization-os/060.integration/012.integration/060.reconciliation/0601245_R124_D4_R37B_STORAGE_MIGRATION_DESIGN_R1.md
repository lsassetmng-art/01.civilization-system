# R124-D4 R37B — R35封印済み審査・承認保存移行 詳細設計 R1

2026-12-19 JST / R37BC R4完了後の追加工程。ユーザーGOに基づく新規詳細設計。旧R30原本は未回収。RELEASE_GATE=HOLD。

## 1. 固定根拠・責任範囲

- R35 storage SQL SHA256 `99996d928e679602c4859a7894c3fbe12e47aeb98d6af39f52737fbfad44cd5c`（R36内包原本）。R36実行原本 SHA256 `f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9`。
- R37BC設計R1: 0601243、commit `4d43c3c82d1843708a43ccfb3de7999e12fdb37e`。保存設計R2: 0601244、commit `17053875b18d64108b4fb5ed7fdbf8b81e5a5560` / SHA256 `39e6a6f767fb1dccd97c6da5f90dde7dbd0e1802d042de19ab7125711fc9daf2`。
- 独立7ファイルの確定実装commit `c0bad8b8b653d298e768cfcc2d69d3b7dd72340a`。固定バイト契約は改変しない。
- PersonaOS storage ownerの責任に限定。独立sealの正本検証・owner署名発行、現任命・実Auth/MFA・本人照合、専用private port、消費・intent・receipt・completion、復旧権限、物理分離は別工程。本書は実行・承認権限を付与しない。

## 2. 移行方式

既存2表 `persona_applied_delivery_admin.applied_delivery_review_v1`, `applied_delivery_approval_v1` を維持。DDLのみの単一TX。storage ownerと明示install gate、read committed、owner属性、旧関数5本のprosrc SHA256とACL、2表のowner/強制RLS/ACL/2policy/3triggerを検証し、両表をACCESS EXCLUSIVEでロックする。旧v1封印付き審査や承認履歴が存在する場合はHOLD、更新・削除・再分類しない。移行は一度だけ。再適用や状態不明時の自動実行を許可しない。

旧trigger関数の上書きは行わず、`prepare_review_row_v2`, `prepare_approval_row_v2` と `sealed_observation_link_digest_v2` を追加。既存の2つのprepare_insert triggerの参照先だけを変更。旧mutation拒否trigger・policy・制約・ACL・署名body decoder・receipt式・既存R36 unsealed portは維持。新関数にPUBLIC権限なし、新規role/grantなし。

- seal=null: 両観測versionは旧v1のみ、seal bytesなし。旧書込・署名・receipt処理と互換。
- seal≠null: 両観測versionは `applied-delivery-owner-observation-sealed-v1` のみ。seal bytes hash、source seal bytes、両sideのseal digest、source署名付きdigestとreceiver参照、観測期限、鍵fingerprintの分離、封印対象とHOLD flagを照合。source署名付きdigestの算出は固定17フィールドのASCII JSON配列と署名のバイト連結。Ed25519署名検証ではない。旧versionに非null sealを付加した昇格は不可。
- 承認: 封印済み新versionの審査だけを対象にし、旧R35の独立性・期限・receipt・全証拠一致・一意制約を維持。未封印審査は拒否。実際の承認者の権限はprivate portで今後強制する。

## 3. 検証と保存

既存R36隔離PG17.11試験の全PASSと再起動確認後に、新規移行を同じ使い捨てcluster内で実行。R36原本のハッシュを固定した派生ランナーとし、R36/R31既存内包原本を改変せずに追加試験を挿入。実AWS時計で生成した模擬署名データを使用する。正のseal・正式承認を実証したとは扱わない。

- 明示gateなし拒否、DDL ROLLBACK後の旧カタログと行完全一致、正式移行後の旧カタログ/ACL/制約/旧行不変。
- 11試験: 混在version拒否、seal bytes欠落・改変拒否、封印link改変拒否、旧未封印審査互換、新封印審査のbyte一致、審査重複拒否、未封印・不存在承認拒否、新封印審査の独立署名承認保存、承認重複拒否、R36 role直接アクセス・TRUNCATE拒否、旧行と件数維持。fixtureはownerとして直接書き込む試験であり、実サービスにこの権限を渡さない。
- 再起動後の全保存行・旧カタログ・trigger参照・R36の他証拠を再照合。clone/fixtureを終了・破棄。元R28/R33の凍結原本、本番DB、実Auth、実サービス、RPM、IAMを変更しない。R36既存ガード、SSM結果ハッシュと未知結果再送禁止、既存サービス・RPM前後照合を継承。

設計書は `01.civilization-os/060.integration/012.integration/060.reconciliation` に空き採番で保存。SQL・試験・派生アダプタ・READMEの5ファイルを独立package `00.civilization-deployment/civilization-event-worker/growth-applied-delivery-sealed-storage-v2` に保存。既存R37BC 7ファイルをリモート・ローカル両方で全SHA256照合する。設計書を先にGit保存し、専用indexと通常pushで追加ファイルだけを公開、リモートバイト照合。未コミット作業を維持。旧R36本体は新規に公開しない。移行SQLの永続保存は実DBの移行完了を意味しない。

新規DDLはPG17実行前の段階。PG17成功を推定しない。AWS隔離試験に合格してもR37A実日seal、R37B private DB/Auth、R37C消費、物理DB・障害回復・正常日回帰・AWS UIは別ゲート。RELEASE_GATE=HOLD。

## 4. 固定実装ハッシュ

```
74b78e443caa6d026e8a9fd4eca4d3e99530abeda5dfcebe78b0256c01406f1b  README.md
7a59027c2ddd05d9d9fdfd0f4525361e0756543f80163acff964e2331147b2b3  sealed-storage-migration.sql
9566bafd75ef81451212e30f3ccad6a398d1775d3a80c75b316b409cf7070e4e  storage-fixture.test.mjs
6a06a3be37557654d1e61eb2337a380bacbbead7d99eb51a7d69c763a09d03b9  run-storage-fixture.sh
9eefbefef7f81243f6852c0a9b4b56347cf0bab2f2d50a81364358a7eb4f1249  derive-runner.cjs
```

派生試験runner SHA256 `b6d2296567c7c72442cc6b2aa0dade5ac411c69f3ebc8338eb0913d831982240`。
