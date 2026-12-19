# R124-D4 R37B/C — 封印済み署名・承認消費証拠 詳細設計 R1

2026-12-19 JST / R37 R2 の追補。ユーザーGOをR37B/C設計・実装着手の承認として扱う。以下の追加バイト契約・鍵・物理配置は本書で明示する新規設計判断であり、欠落したR30原文の復元ではない。RELEASE_GATE=HOLD。

## 1. 正本・責任分離

R37 R2: commit `42ed2f6ba8a15507cc879a657849a164612587eb`, SHA256 `82a69c236fbb11338c80cb49cf3f212fa83fcd7be6bdd9c5afb980329e2abd80`。R37A詳細設計: commit `6e667d9414ad57b2c463a2dfd203aa99b6f1e59e`, SHA256 `45aa2171b56c32d7a6ebe777f4fbc664a120234ede228b09d32acfea95dd5fb3`。R30旧原本は未回収。R33、R35、R36の既存コードと凍結原本は変更しない。

CivilizationOS source ownerが実R33検証・source観測を行う。PersonaOS receiver ownerは独立receiver観測を行う。観測署名の検証は純粋契約層。PersonaOSの審査・承認・消費正本とCivilizationOSの配送照合正本は別。実行・解除の権限をバイト検証層に与えない。

## 2. R37B 封印済み観測バイト契約（今回実装）

新version `applied-delivery-owner-observation-sealed-v1`。R34 v1を改変・転用しない。Ed25519署名対象は UTF-8 version + NUL + UTF-8 JSON.stringify(固定順配列)。署名済みdigestは同じバイト + 64バイト署名のSHA256。固定順17項目：

```
version deployment side key_sha256 round_id world event_id wire_sha256 observation_sha256 original_sha256 source_signed_sha256 seal_sha256 observation_bytes_base64 original_bytes_base64 seal_bytes_base64 issued_at expires_at
```

平坦JSONの元バイトを保持し、重複key・accessor・Proxy・余分なfieldを拒否。観測・元署名観測各98304バイト以下、seal 16384バイト以下、各envelope 393216バイト以下。Base64はcanonical、署名はBase64url canonical。最大120秒、receiver発行時刻はsource以降、期限はsource以下。同一deployment/round/world/event/wire。鍵はR31の5鍵が全て独立。

sourceのみ original/sealの元バイトとdigestを持つ。source R32観測は `present_unverified` を維持し、R33の独立検証結果（19項目、`seal_verified=true`、4 flag false）を別途結合する。`seal_validation_sha256` はR33観測を固定順JSON.stringifyしたUTF-8バイト（ファイル末尾改行は含まない）のSHA256。R33のsource observation/R9/original signature observation、対象・日・位置と厳密に一致。seal row/cursor/previous/manifest、元署名件数を署名に含める。receiverはsource署名digestとseal digestを結合し、元署名・seal元バイトを重複保持しない。R32既存binderでsource/receiver/originalの関係を検査した上で、封印契約層だけが検証済みattestationのseal digestを20 evidence fieldsへ設定する。R31のreview36/approval38項目は変更しない。

この検証器は信頼済みsource鍵によるattestationの署名と整合性を検証する。R33実DBの独立検証そのもの、DB由来証明、鍵の管理・発行・失効、現任命やAuthを代替しない。R33の隔離スクリプトはsource snapshotを採取するが、本番向けの独立owner署名portではない。R37A cloneは終了後破棄されるため、Bの実証時は新cloneで同一の実seal検証と両owner観測を行い、その場で新roundを発行する。ログや旧未封印審査の昇格は禁止。

### 審査・承認記録（今回実装）

`sealed-record.mjs` はR35のreview receipt算式（domain NUL + review signed digest + source envelope SHA256 + receiver envelope SHA256）を維持。封印済みreviewのcanonical bytes、署名、両envelope、seal bytesを構成。承認時は権限を分離した正本DB portがロック付きで取得した保存済みreviewを入力とし、全保存バイトとreceiptを再構成・照合してR31 approval verifierを呼ぶ。callerが期待receiptを指定するインターフェースは持たない。storedReviewの正本性はDB portの責任であり、純粋層に任意JSONを直接渡す公開APIを設けない。

### R35/36統合（未実装、次の必須移行）

R35 `prepare_review_row_v1` は観測envelope versionを `applied-delivery-owner-observation-v1` に固定している。新versionのままでは挿入不可。既存R35の2表、制約、receipt式、既存行を保持した、version別の新規trigger移行が必要。v1はnull sealのみ、sealed-v1は非null seal bytesとsource/receiverのseal digest及びsource seal bytesが一致する場合だけ許可する。approval trigger/専用portはsealed-v1の新reviewだけを対象とする。旧rowを更新しない。R35のowner-only triggerは暗号署名検証器ではない。移行・私有SQL・専用roleはこのパッケージには含めない。

R36 `private_applied_delivery_review_authority_v3`、Civilization subject確認、review write portは未封印専用のまま。封印済みreviewer・approver別のTLS login/role、private check/record/recheck、R31現任命、Persona実Auth/aal2、Civilization本人・session binding、書込前後の検証、Persona→Civilizationのロック順、任命ロック(124004,21001)を再利用する別経路が必須。承認保存時も審査と承認の独立性、観測と署名の期限、現任命を満たす。commit不明は再送禁止、確認済みcommitを後続cleanupで未commit扱いしない。

## 3. R37C 消費候補・確定証拠バイト契約（今回実装）

`consumption-chain.mjs` は正本portから取得したstored approvalとstored reviewの完全一致、R31署名/期限、seal/観測の一致を検査し、消費候補のみを返す。候補は権限ではない。消費前のMFA、現任命、本人、停止条件、fresh正本再照合、DB一意性は別途実サービスで強制する。

確定証拠には3種類の独立domain/versionを採用する。intent=`persona-applied-delivery-consumption-intent-v1`、source receipt=`civilization-applied-delivery-source-receipt-v1`、completion=`persona-applied-delivery-completion-v1`。署名形式は上記と同じversion+NUL+固定順配列、digestは署名対象+署名。各固定順配列はversion/signing_key_sha256、以下共通順、種類別リンク、recorded_at（DB確定行の記録epoch秒）。

```
deployment intent_id approval_id decision_id review_id round_id world event_id wire_sha256 utc_day source_position approval_signed_sha256 review_receipt_sha256 seal_validation_sha256 source_observation_sha256 receiver_observation_sha256
```

intentはリンクなし、source receiptはintent_signed_sha256、completionはintent_signed_sha256とsource_receipt_signed_sha256。すべて同一対象・intent・承認・観測・sealに結合。sourceは既存独立receipt鍵（CivilizationOS所有として追加規定）、intentとcompletionはPersonaOSの別の専用鍵とし、合計7鍵の全独立性を検査する。確定証拠は実DB commit確認後のみ正本行から署名する。履歴証拠は人間の120秒の期限切れ後も検証可能、実行権限とは分離。鍵rotationと歴史鍵の信頼正本は実装前の追加ゲート。DB記録時刻は非減少を要求し、時計ずれで逆転した場合HOLD。

`verifyObservedChain` は独立した正本のread-only照会結果（present/absent/unknown）を受ける。応答欠落・結果不明はunknown、absent扱い禁止。孤立証拠/リンク/署名/時刻不一致は拒否、未知はHOLD、確定証拠が揃ってもcompletion_evidence_observed_holdを返す。全てexecution_authorized/terminal/clearance/dispatch_resume/day_close=false。

### R37C DB・実行サービス（未実装、正式追加設計）

- PersonaOSでapproval消費とintentを同一TXに追記。approval_id、decision_id、intent_idそれぞれ一意、対象は(world,event_id)を一意にし、wire_sha256を固定証拠として保持する（別wireで同じeventを二重消費させない）。R35 approvalへのFK・完全一致と、既存review/approvalの封印versionを検査する。DB側時刻で有効性を検査。対象の解除・履歴削除を許可しない。
- CivilizationOSのsource receiptは一つのintent・approval・decision・対象ごと一件。commit済みintentの署名と独立正本を再照合し、対象の成長再適用・配送再開を行わず追記する。PersonaOS completionは同一intent・receiptの確定証拠とreceiver正本を照合し追記する。各DBは別owner・専用role/TLS、強制RLS、UPDATE/DELETE/TRUNCATE拒否、公開・runtimeテーブル直接権限なし。各commit後の署名発行自体も正本行由来、固定鍵、単一digestの追記証拠に限定する。
- 消費前は承認・現任命・Auth期限が有効でなければ拒否。消費commit後の期限切れ/任命失効/正本変化/停止条件変化/片側commit不明はHOLD。自動再送、同一対象の新round消費、排他解除は禁止。read-only照会は期限切れ後も実施可。独立復旧任命・復旧承認・対象排他解除の専用契約は本書で付与しない（R30原文未回収、実サービス前に確定）。確認済み証拠を改変せず、例外履歴のみ追記する。分散原子性を主張しない。

## 4. 永続保存・検証

正本設計書は既存 `01.civilization-os/060.integration/012.integration/060.reconciliation` に空き採番で追記する。実装パッケージの追加物理位置は既存 cross-OS worker root `00.civilization-deployment/civilization-event-worker/growth-applied-delivery-sealed-contract-v1`（新規配置の設計判断）。元rootの固定済み実ファイル `growth-original-signature-revalidation-v1-pg18-compatibility/original-signature.mjs` をSHA256 `9afd12d6c45d5119dbc5cfceea45f498ad1b88b7733b56da9250b849dfddbbbe` と照合し、既存構成が一致する場合のみ追加する。新packageは独立モジュールであり、既存起動コードからimportしない。元R31/R32の固定依存2ファイルをbyte-identicalで同梱（既存モジュールの置換ではない）。設計repoへ実装コードを混在させない。

既存upstream最新treeへ追加ファイルだけを通常pushする。ローカルHEAD/index、無関係な作業・commitは維持。remote確認前に作業ファイルを追加しない。既存ファイル競合、枝移動、原本不一致はHOLD。remoteが確定済みなら削除やforce pushを行わず保全し、ローカルcopyの失敗時は自身が新規作成したファイルだけをrollbackする。

単体試験52件（生成鍵・模擬観測・固定試験時計。実日sealや実Authの証明ではない）。R31/R32依存と新規ファイルのSHA256は以下。設計保存と実装package保存は別commit。AWS実行、SQL移行・private port、物理DB分離、障害注入、同時消費、再起動、正常日回帰、AWS UI試験は未実施。本書はそれらの完了を意味しない。

```
1df0013d2cc1fa358bae26888b6f7d64e6ddc755f173e5a024af820d3eb3139c  README.md
c0a1e89ffe162d482478e664aebe190de7d131918af6b6c75ec9f29593dc2eca  applied-approval.mjs
3bb3ac63743d7a14733e268c860f51adb9a9e41664857225c51a89e5c7cbc548  applied-evidence.mjs
8777d9a013a3ff0a9e4c7aa82f1d40cbc5c4d5de551f5223530efa36eab23e84  consumption-chain.mjs
a442be704612885efba758c3600658b796a4110ae7a17c2002f4fac3786a092c  sealed-contract.test.mjs
4e20e0ee6c422cd897ab200f325d8e1db8c0bad1390dbb8fdc5bea30e651b9fe  sealed-observation.mjs
3374c83d5478474b2449526628dc2af731ea0f57f1d85cb778462f4648deb541  sealed-record.mjs
```

固定スクリプト原本: R32 `6de14ff6fd5151d730f1fde1f0952da63c842e5c0b66c20149f42654de9af074`、R33 `99708edf983a8d80dc22eae34a2c68d4ec96280ddbbdc1750c93e05169f86e0c`、R35 `b87c983022a8be623372827be72b12cb9390a66174b830220e3a74d205b99826`、R36 `f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9`。
