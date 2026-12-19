# R124-D4 R37 — 封印後の終局照合契約 R2

title: R124-D4 sealed applied-delivery reconciliation
status: proposed (R30 recovered R1 supplement; new authority/consumption decisions pending approval)
scope: cross-OS integration / CivilizationOS and PersonaOS
component: r124-d4-sealed-resolution
owner: Boss
prepared_by: Zero
date: 2026-12-19 JST
release_gate: HOLD

## 1. 正本と実証範囲

本書はR4で保存済みの `0601240_R124_D4_RECOVERED_RESOLUTION_CONTRACT_R1.md` の追補である。失われたR30原文を置換しない。R33既存の承認済み範囲と、新規R37設計提案を区別する。R33及びR28の凍結原本は不変。

| 原本 | SHA256 |
|---|---|
| R124_D4_R32_APPLIED_DELIVERY_EVIDENCE.sh | 6de14ff6fd5151d730f1fde1f0952da63c842e5c0b66c20149f42654de9af074 |
| R124_D4_R33_APPLIED_DELIVERY_SEAL_CAPTURE.sh | 99708edf983a8d80dc22eae34a2c68d4ec96280ddbbdc1750c93e05169f86e0c |
| R124_D4_R35_APPLIED_REVIEW_STORAGE.sh | b87c983022a8be623372827be72b12cb9390a66174b830220e3a74d205b99826 |
| R124_D4_R36_APPLIED_REVIEW_AUTHORITY.sh | f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9 |

2026-12-19: 4本のBash構文と --self-test を隔離HOMEで再実行、すべて終了0。R32 11件、R33 20件、R34 13件、R35 8件、R36 9件、R31 任命8件・署名105件も通過。AWS接続なし。R36 AWS実証は保存済み報告の隔離未封印審査のみ。

## 2. R33の既存契約（変更しない）

R33内包 `producer-seal-chain.mjs` SHA256 `9c53171d0ba1c0c283c0d69166968b4bad1ad3351262b77969ec523247257a8f`、`verify-producer-seal.mjs` SHA256 `5d78c1b9ec4089b26a8138ad9e9ef33bc6e039b17717f993a6976f2f8030fe1d`、`R33_REVIEW.md` SHA256 `805f372bb77d6f38d2e7f5b4cb07cadaffd4bdbb039ab3345b22d67a2f3c98b6` を再利用する。

- R33の凍結先は `/opt/civilization-r33-applied-day-v1`。root所有・停止済みPG17.11・シンボリックリンクなし・全ファイルmanifestを検証する。凍結manifest自体のSHA256は成功したR33実行報告の値と一致させる。DBや秘密データを端末へ搬出しない。
- `capture.meta` の `CAPTURE_UTC_DAY` と `SEAL_NOT_BEFORE_JST` を検証。実際のAWS DB時計で対象日が経過済みであることが必須。日付変更、模擬seal、凍結DB起動は禁止。予定日は2026-12-20 09:00 JST以降だが、実際の採取日時が正本。
- R24/R27の既存PG17.11ランタイム・既存AWS認証・既存ロック・容量/メモリゲートを再利用。cloneは専用UNIX socket、TCP無効、所有者隔離。既存3サービス・RPM・既存ランタイム・R28/R33を保持。
- clone上で既存380A-R1を実行し、R33の `sealed` モードをそのまま呼ぶ。R33のSQLはownerのREPEATABLE READ READ ONLY、UTC、厳密なDB/ユーザー/パス/バージョンを要求する。全行の位置、前日リンク、cursor、draft、未journal化outbox、元Ed25519署名、manifest再計算、対象membershipを検証。
- R33出力 `r33-seal-observation.json` は source-only の観測。`seal_verified=true` でも terminal/clearance/dispatch_resume/day_close は false。現在ACTIVE鍵のみの既存契約を拡張しない。実行環境を含む信頼境界が必要で、caller入力のJSONやdigestは承認根拠にしない。
- sealedモードは `r32-evidence.json` と `r14-capture.json` の凍結証拠との一致を検証する。元の対象wire・journal・outbox・receipt・reservationは維持する。seal/cursor/R9 digestに伴い source observation と original signature observation のdigestは変わり得るため、新規roundで再観測する。
- 380B2の輸送未解決拒否を、必要なsealが揃った後に実SQLで検証する。早期日付拒否・seal不足拒否を輸送拒否のPASSと誤判定しない。既存証拠や日次確定履歴を改変しない。正常日確定回帰はR28側の別ゲート（予定2026-12-21 09:00 JST以降）。

## 3. 既存コード上の封印後統合ブロッカー

| 原本 | 確認した制約 |
|---|---|
| R32 `bindUnsealedReviewEvidence` | seal_validation_sha256 は常に null。present_unverified を verified に昇格させない。 |
| R34 `createOwnerObservationVerifier` / verifyPair | sourceとreceiverの独立鍵、source signed digestへの結合、期限を確認するが未封印binderを使用。 |
| R35 `createUnsealedReviewRecord` | seal=nullのみ許可。R35 SQLは非null seal bytesのSHA256一致を検査するが、独立検証は実施しない。 |
| R31 `createAppliedApprovalVerifier` | 封印済み20 evidence fields を照合可能。署名の検証のみで、証拠生成・任命・SQL権限を付与しない。 |
| R36 `createUnsealedReviewService` / private_*_unsealed_review_v1 | 未封印専用。新しい封印済みサービスは別のSQL権限を持つこと。 |

## 4. R37の新規設計案（承認対象）

### R37A：独立seal実証（R33既存設計の実行）
凍結原本manifestと固定SQLを照合し、cloneのみで実seal、独立検証、両owner再観測、380B2の輸送拒否を検証する。cloneの許可変更はseal/cursorのみ（実SQL確認後に具体的allowlistを固定）。同一clone再起動後の証拠一致を検証する。失敗時にcloneを停止・破棄、凍結原本/R28/サービス/RPMを照合。証拠を保全できないときはHOLD、無条件再実行なし。R37Aは正式承認の発行ではない。

### R37B：封印済み観測・審査・承認（新規設計）
1. CivilizationOSの信頼済みownerアダプタから正本を再観測し、独立sealの全検証を実行する。PersonaOSのreceiver ownerは正本を独立に再観測する。既存R32未封印APIの緩和はしない。
2. 封印済み観測は専用versionとdomain separationを持つ署名契約として追加する。deployment、round、対象world/event/wire/day/position、source observation、R9、original signature observation、seal row/cursor/previous/manifest、観測期限を結合する。receiverはsource signed digestと同一roundを結合する。既存R31の20 evidence fields、固定順review/approval署名バイトは変更しない（実コードはevidence 20項目、review 36項目、approval 38項目。R1/R32説明文の21項目は訂正）。seal_validation_sha256は信頼済み検証結果の確定バイトから生成し、R35のseal_validation_bytesと完全一致させる。署名エンベロープの具体的version、バイト順、鍵の独立性、サイズ上限は実装前に固定し別途設計書に記録する。既存R33 JSONをそのまま公開入力として信頼しない。
3. R36未封印roleから封印済み処理へ権限を継承しない。専用TLSロール・private SQL・実AuthのJWT検証とaal2、Civilization subject binding、R31現任命・失効、ロック順(124004,21001、Persona→Civilization)、書込後再照合を維持する。
4. R35の既存review/approval表を再利用。新規round/reviewのみ、旧未封印reviewを変更しない。承認は正本DBから取得したreview receipt、同一証拠、独立人間/鍵/任命を検証。120秒の署名上限、観測・審査期限の包含関係を維持する。承認者がcaller-supplied receiptを差し替えられない。reviewerとapproverは相互に権限を共有しない。
5. DB commit結果不明はHOLD。確認済みcommitをcleanup失敗で未確定に戻さない。審査/承認はいずれも terminal=false 等4フラグを維持する。実Auth・物理別DB・鍵管理は別の必須ゲート。

### R37C：承認消費・intent・source receipt・completion（新規設計）
R1の提案を継承する。PersonaOSがapprovalの単一消費とintentを同一TXで追記。CivilizationOSは配送正本と照合したsource receiptを追記。PersonaOSがcompletionを追記。別DBの分散原子性は主張しない。approval/decision/対象の一意制約、追記専用RLS、各段階の専用ロール、read-only復旧照会、障害注入、同時実行、再起動、署名receiptの正本性が必要。
消費後の任命失効・期限切れ時の継続可否、復旧任命、対象排他解除については旧R30全文の欠落により復元不能。契約確定まではHOLD、権限を付与しない。承認消費で既存成長を再適用せず、配送再開・隔離解除・日次確定を許可しない。

## 5. 固定SQLの照合対象

R33実行時に使用された3原本の相対パスとSHA256（R33スクリプトのpinから取得）。本書作成時点ではこれら3原本自体は未入手。実装前に実ファイルを照合して380B2の正確な拒否条件、380B1の実関数、380A-R1の許可変更を確定する。

- `growth-producer-idempotent-issuance-seal-v1-pg18-compatibility/380A_R1_GROWTH_PRODUCER_ISSUANCE_SEAL.sql`: a831f5fab911c823300f4fc8c150e5c3937466e2c7c610da37091ee01edaae73
- `growth-internal-issuance-seal-v1-pg18-compatibility/380B1_PERSONA_INTERNAL_DAY_SEAL.sql`: 8d0f010c3c706d0c05c9c5d6453a2b263e4567b942042a0952d91e41bcd27753
- `growth-receiver-settlement-proof-v1-pg18-compatibility/380B2_GROWTH_RECEIVER_SETTLEMENT_PROOF.sql`: dae9f2082ce815799ee9ce18507b372c2a101b77484e1968bc4a2cf9ddb8f459

## 6. 管理・GO条件

設計書をR4確定commit `8a425606cd49e1d822ad7565b5cbda76723198e7` 以降の既存設計フォルダに追記保存し、SHA256とリモート実バイトを照合する。旧R1・既存規則・未コミット作業に触れない。新規設計部分は承認待ち、保存は承認ではない。

R37A: R33成功報告のmanifest pin、上記3 SQL、正本時刻、AWS cloneでの実証。R37B/C: 新規契約承認とバイト/DDL/権限の正式設計・実装・単体/実PG17 TLS・物理DB分離/障害復旧。実Auth、正常日回帰、AWS UI総合試験は未実施。RELEASE_GATE=HOLD。
