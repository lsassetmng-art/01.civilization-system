# R124-D4 R37C — 対象固定・確定行復旧読取契約 R1

2026-12-20 JST / R37C保存詳細設計R1の追加詳細。実行権限の承認ではない。RELEASE_GATE=HOLD。

## 根拠と適用範囲

- 0601251_R124_D4_R37C_CONSUMPTION_STORAGE_DESIGN_R1.md: remote commit `85d617e942e4b0260c6ff475a3d0fad2e7bb926f` / SHA256 `fd7828f5850c68df6e362a1ba0c9bab4dbdd478e0f27ede12358b7360d18b1b7`。同文書2〜4節の確定行とattestationの分離、要求対象の照合、unknown時HOLDを実装する。
- `consumption-chain.mjs` SHA256 `8777d9a013a3ff0a9e4c7aa82f1d40cbc5c4d5de551f5223530efa36eab23e84`。既存の署名連鎖検証はpresent/absent/unknownの3状態、対象selectorの外部照合を持たない。新規層はその原本を変更しない。
- 旧R30原本は未回収。消費開始時の実行actor任命・操作契約、消費後の復旧実行権限は依然未確定。R1第5節に従い、これらが確定するまで実行DDL、消費書込権限、復旧実行portを導入しない。
- R37B PG17専用SQL・TLS試験12件、導入rollback3件は隔離PASS（`R22_R124_D4_R37B_PRIVATE_PORTS_R2_Ib2VR636.txt`）。有効任命による正常書込、実Auth、独立seal、物理DB分離は未実証。本契約の試験は合成署名fixtureのみ。

## 1. 責任境界・物理配置

実装 `00.civilization-deployment/civilization-event-worker/growth-applied-delivery-consumption-recovery-v1/`。固定済み兄弟package `growth-applied-delivery-sealed-contract-v1` に依存する。旧コードは上書きしない。新規 `recovery-observation.mjs` は読み取った正本の整合を分類する純粋関数。実DB読取port・TLS・認証・鍵履歴信頼・実行認可は担当しない。既存署名の有効性検証は `createConsumptionContract` に委譲。

要求selectorの完全一致: deployment, intent_id, world, event_id, wire_sha256。全3段階のread結果は同じselectorを持つこと（absent, unknownも含む）。selectorの反射的コピーだけで正本読取の証明とはならない。信頼済み独立owner readerは対象の実行正本を読取専用TXで取得し、結果をselectorと結合する。書込応答からの推定は禁止。

各readは `{selector,state,row,envelope}` のみ。unknown/absentはrow/envelopeともnull。committed_unsignedはrowあり、envelopeなし。committed_signedはrowとenvelopeあり。rowの固定キーは既存 `chainKeys[kind]` から version/signing_key_sha256 を除くものとする。recorded_atは正本記録epoch秒。signed時は署名対象bodyとrowの全キー一致、各段階共通値・digest・時刻順序一致を要求。committed_unsignedにもrow形状・対象・共通値・先行digestを確認する。未署名状態で後続確定行が見える場合はDENIED/HOLD。入力getter/proxy/余分なfieldを拒否。

## 2. 判定契約

| 状態 | 判定 |
|---|---|
| 全段階が正本でabsent | no_intent_observed_hold |
| intent確定・署名なし | intent_committed_unsigned_hold |
| intent署名済・後続なし | intent_observed_hold |
| source確定・署名なし | source_committed_unsigned_hold |
| source署名済・completionなし | source_receipt_observed_hold |
| completion確定・署名なし | completion_committed_unsigned_hold |
| 全段階署名済・連鎖検証PASS | completion_evidence_observed_hold |
| いずれかunknown | unknown_hold（既知矛盾はDENIED） |
| 異なる対象、孤立行、署名/リンク/時刻/形状不一致 | DENIED |

署名済みの連続prefixは既存検証器で検証する。unknownで後続署名のprefixが切れる場合は、その後続を認証済みと扱わずunknown_hold。取得に失敗した段階をabsentとみなさない。全正常時でも terminal/clearance/dispatch_resume/day_close/execution_authorized はfalse。読取分類結果はDB commit証明や実行許可ではない。既存read行と署名が一致することは、信頼済みreaderによる確定行取得を前提とする。

## 3. 未決事項と次のGO条件

R37C実行actorはレビュー・承認から別の任命と操作（専用鍵、独立した本人/権限照合）を用いる案を検討対象とする。承認者への消費権限の自動付与、実行actorの未確認の兼務、失効済み任命の再利用は不可。復旧実行については、既存intentを再消費しないこと、確定済み段階を書き換えないこと、読取専用照会を自動化しても実行再開は新規の明示的認可を要する方針。正確な任命契約・失効/期限切れ後の認可範囲は未承認であり、この追加詳細では新規ロールを定義・作成しない。

次: R37B正の隔離書込（R31正規任命・4専用TLS）、R37A実日seal、R37C実行/復旧権限の確定、DB DDL/専用port/物理分離/障害試験。R37Aは12/20 09:00 JST以降、正常日回帰は12/21 09:00 JST以降。実行ゲートは変更しない。

## 4. 配布前検証と保存

既存署名契約52件、新規対象固定・未署名確定行・unknown・孤立証拠・署名改変・時刻・不正型検証34件。Node.js合成署名fixture、実Auth/実DBなし。設計書を正式設計ディレクトリへ永続保存し、独立実装3ファイルを実装repoへ別commitで保存する。既存の7ファイルを固定ハッシュで照合する。作業ブランチ・index・無関係ファイルの変更なし。Gitリモート保存確認後、ローカルへ排他作成。保存失敗時に既に確認済みのリモートcommitを強制巻戻ししない。新規DB・SQL導入・AWS・UI試験は含めない。
