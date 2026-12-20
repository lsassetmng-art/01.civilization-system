# R124-D4 R37C — 消費実行・復旧認可 詳細設計案 R1

2026-12-20 JST。承認待ちの新規設計案。旧R30原本の復元ではない。保存と承認を区別する。RELEASE_GATE=HOLD。

## 1. 実証結果と固定原本

- R37X R2 実行報告 `R22_R124_D4_R37X_REAL_SEAL_WRITE_7VupNDUb.txt` SHA256 `2128a3a943d4cfe3417cabe70ddf7af42adb2432db21ab73d08f963cb9c99828`。138–142行で独立sealと証拠引渡しPASS、329–340行で有効任命・MFA拒否・rollback・実日証拠の審査承認書込・restart・元fixture復元PASS、453–477行で環境復元・終了0。試験鍵・隔離HTTPS Auth使用。本番承認、実行、物理DB分離、AWS UIは未実証。
- R37C 保存設計 0601251、commit `85d617e942e4b0260c6ff475a3d0fad2e7bb926f`、SHA256 `fd7828f5850c68df6e362a1ba0c9bab4dbdd478e0f27ede12358b7360d18b1b7`。復旧照合設計 0601252、commit `a2fb1adf6dd9516d9b88cc9334273beeef8a0087`、SHA256 `de73023179268f03fa0f3bd7bb5c5212d38b1f80469617d2c3c948d6e512d02f`。R37X R2設計 SHA256 `96ea922cc9ac42814af41b3779a5124c96d6a23644729be957fb35b148f16656`（remoteの同名文書の一意性・実バイト確認を要求）。
- R31原本（R36内包）の `find_applied_delivery_appointment_v3`、`record_applied_delivery_appointment_v3` および任命署名verifierは `applied_delivery_reviewer` と `applied_delivery_resolution_admin` に限定される。既存任命を拡大解釈しない。`consumption-chain.mjs` SHA256 `8777d9a013a3ff0a9e4c7aa82f1d40cbc5c4d5de551f5223530efa36eab23e84` の `verifyCandidate` / `verifyObservedChain` は全結果が `execution_authorized=false`。旧verifierを認可関数に変えない。

## 2. 新規権限案（承認対象）

論理上の役割（物理role名、署名version、DB関数名は次工程で実catalogおよび署名契約を照合し固定）。

| 役割 | 権限の範囲 |
|---|---|
| 審査者・承認者 | 既存R31/R37Bのみ。消費・復旧書込権限なし |
| 消費実行者 | PersonaOSの別任命。未消費の有効承認を対象にintentを一度だけ確定し、明示された正常系の段階を進める |
| 復旧認可者 | PersonaOSの別任命。確定intentに対する次の未実行段階一件だけを新規に認可する。消費・復旧書込不可 |
| 復旧実行者 | PersonaOSの別任命。対象と段階が固定された有効な復旧認可一件だけを消費し、指定された段階を実行する |
| 各OS owner port | 正本読取・自OSの確定行/attestation追記。人間の任命・認可は行わない。反対OSの正本を更新しない |

同一事案で審査者・承認者・消費実行者・復旧認可者・復旧実行者のbinding、Civilization ID、Persona user ID、任命ID、操作署名鍵を分離する案とする。兼務の自動許可なし。任命は既存任命管理の正規権限・MFA・本人照合・署名・一度限りの操作承認を新しいversionで再利用する。R31 v3のrole allowlistや既存署名を緩めない。物理DBに人間の直接書込権限を付与しない。

## 3. 正常消費の開始条件

PersonaOSの専用サービスが実Auth/aal2、現任命、Civilization session/binding、独立主体、操作署名、DB時刻を確認。正本のreview/approvalを再取得し `verifyCandidate`、実seal/owner証拠、停止条件を再確認する。R37Bの署名・観測期限（最大120秒等）を延長しない。消費操作は対象、approval_signed_sha256、intent_id、実行者、任命、発行/失効時刻、deploymentに固定し、期限は承認期限以下。書込直前とcommit前に再確認。既存のPersona→Civilization順、任命ロック(124004,21001)、対象一意性を維持。承認消費とintentの単一TXを変えない。

正常系後続段階にも、各段階開始時・commit前に現権限・署名期限・正本・停止条件を確認する。失敗、期限切れ、失効、commit応答不明ではその時点でHOLD。既存commitを取り消さない。各attestationは対応するcommitの独立正本読取後にのみ発行する。署名鍵はownerごとに分離し、履歴鍵の信頼管理は別ゲート。

## 4. 消費後の復旧認可（新規設計判断）

自動復旧は読取専用照会まで。書込再開は新規の明示的な認可と別の復旧実行者を必要とする。消費時に承認が有効だったことを、確定行・認可証拠・当時の鍵/任命履歴により検証する。元承認の期限切れだけを理由に確定行を削除・再消費しない。元承認の期限を延ばさない。失効/撤回の理由や停止条件が未解明、元証拠に異常、履歴検証不能なら復旧認可も拒否する。現時点で関係者の失効・binding変更がある場合は自動的な例外を認めない。安全性の再評価と明示承認が済むまでHOLDとする。

復旧認可の署名は既存承認とは別domain。認可ID、deployment、intent/approval/decision/review/round ID、world/event/wire、直前確定行・署名digest、現在の復旧照合状態、指定操作一件、復旧認可者・指定実行者の本人/任命、発行/失効時刻、再観測digestを結合する。新規認可は最大120秒、指定された段階の一回だけ。既存承認期限を延長する権限ではない。操作開始前・commit前に新規認可と現任命を再確認。DB上の操作認可消費と段階の追記は同じ所有DBの同一TXで行う構成を要求する。異なるOSに跨る場合は所有DBごとに一意な認可受領記録を持ち、Persona側認可正本を独立に確認する。分散原子性は主張しない。具体的な受領記録・正本FK・署名versionは次工程で確定する。

| 正本状態 | 復旧対象 |
|---|---|
| unknown / 不整合 | 読取再調査のみ |
| intentなし確証 | 元承認が有効なら新規の明示消費操作。期限切れなら新規round（消費がないことを正本で確証した場合のみ） |
| intent確定・署名なし | intent attestationのみ |
| intent署名済・sourceなし | source receiptのみ |
| source確定・署名なし | source attestationのみ |
| source署名済・completionなし | completionのみ |
| completion確定・署名なし | completion attestationのみ |
| 全証拠確定 | 読取結果返却のみ。書込不要 |

不明commit時は認可を再送しない。正本を独立再読し、未確定が確証できた場合のみ新規認可を検討。既存確定行・署名の再書込・上書き、別intent・別roundによる再消費、補償削除、対象排他解除は禁止。

## 5. 次工程とGOゲート

本案の明示承認後、任命versionと操作認可byte契約、各DBの追記専用DDL/ACL/RLS、専用port、失効/期限切れ・競合・誤対象・片側commit/応答消失・再起動のAWS試験を作成する。既存審査承認と復旧読取原本は変更しない。実Auth、本番鍵、物理DB分離、正常日確定回帰（12/21 09:00 JST以降）、AWS UIは別必須ゲート。設計承認は本番権限付与の承認ではない。全段階で成長再適用、隔離解除、配送再開、日次確定は禁止。今回は設計書のみ保存する。R37C_EXECUTION_AUTHORITY=PROPOSED_NOT_APPROVED、R37C_CONSUMPTION_DB=NOT_IMPLEMENTED、RELEASE_GATE=HOLD。
