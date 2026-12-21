# R124-D4 R37C — 鍵registry保存基盤 PG17隔離統合 R1

2026-12-22 JST。0601267 A/B/C承認済、本番導入・実鍵発行は別承認。RELEASE_GATE=HOLD。

## 1. 固定根拠

- 0601269 保存commit cd790d8a4b1b7cbfa15988ecd4be9703d69598ca、SHA256 15440f2229e671b764aa4c0406c5d2e820ba9837ff1ce510179dd3c6ba0d7e34。実装 1ac7e344a8a6f0bbc419ffc5ea5ced94d0770fa4。既存378件は静的/合成署名試験。
- 既存R36原本 SHA256 f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9。AWSの既存PG17.11 private runtime、既存SSMの認証/排他/cleanupを再利用する。

## 2. 検証構成

旧R36の回帰・再起動を完了し停止した後、同じ隔離作業dir内で別の新規clusterを初期化する。postgres fixture superuser、private Unix socketのみ、TCP無効。旧clusterは停止したまま退避し、追加cluster停止/削除後に元のpathに戻す。失敗時は従来のcleanupが新規clusterを停止し隔離dirを削除する。停止不能なら保持しHOLD。実PersonaOSへの接続なし。

0601269の保存済みSQLとfixtureをそのまま使用。合成baselineは観測した2表/2関数を再現し、既存データのdumpではない。既存の有効なACL/公開読取policy/関数メタデータ・事前seed行はdigest比較する。未承認導入拒否、DDL rollback、正式導入、private ACL/RLS、既存署名fixtureによる登録/失効/二重消費/指紋重複/直接DML拒否/旧用途有効化分離/証拠不変性/通常manifest互換を確認する。さらに独立した署名済み認可を2接続で同時実行し、後続接続のadvisory待機を観測し、先行commit・後続認可再使用拒否・消費行の増分1を要求する。再起動後の5表/関数digest一致を確認。

## 3. 制約

合成鍵とowner限定の保存試験。Ed25519検証済み証拠を直接storageへ渡す試験であり、実MFA/認可root運用/ライブポートの検証ではない。全4用途roleの実DB書込・既存アプリ全経路・全鍵形式・TRUNCATE/逆順ロック等の本番互換性は未確定。SQLは変更しない。失敗時は隔離rollbackと原因確認。新規ランナーのみGit限定保存（既存37ファイルのバイト照合、設計/実装別commit、実blob SHA256）。AWS結果は新規8marker、従来marker、リモートログhash、終了コード、環境復元をすべて要求する。本番DB・Auth・鍵発行なし。

R37C_REGISTRY_STORAGE=CODE_PERSISTED_PG17_PENDING / R37C_ENROLLMENT_ROOT=NOT_CONFIGURED / R37C_CONSUMPTION_DB=NOT_IMPLEMENTED / RELEASE_GATE=HOLD。
