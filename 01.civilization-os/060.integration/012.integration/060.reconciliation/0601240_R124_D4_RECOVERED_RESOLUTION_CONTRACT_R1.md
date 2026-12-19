# R124-D4 終局照合契約 — R30復元・R37設計 R1

- 日付: 2026-12-19 JST
- 状態: RECOVERED_PARTIAL / NEW_DESIGN_PENDING / RELEASE_GATE=HOLD
- R30承認履歴は確認済み。ただし元のMarkdown全文・原本SHA256は未回収。本書は原本の完全復元ではなく、既存実装で確認できる契約と新規設計案を区別した再確定資料である。
- R28/R33凍結原本、R31〜R36コード、既存DB、AWS、Git、IAMには変更を加えない。

## 1. 根拠と実証範囲

| 原本 | SHA256 |
|---|---|
| R124_D4_R35_APPLIED_REVIEW_STORAGE.sh | b87c983022a8be623372827be72b12cb9390a66174b830220e3a74d205b99826 |
| R124_D4_R36_APPLIED_REVIEW_AUTHORITY.sh | f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9 |

R36内包 R31_REVIEW.md（1343行付近）、applied-approval.mjs（1355行以降）、review-approval-storage.sql（1470行以降）、persona-review-authority.sql / civ-review-authority.sql（1588行以降）、review-write.sql / review-write-service.mjs（1640行以降）、R36_REVIEW.md（1868行付近）。R32の内包設計メモ、R33の報告および過去のR30承認履歴も参照。R36実行報告は R22_R124_D4_R36_REVIEW_AUTHORITY_eXYR2HGC.txt（293–397行）。

R35/R36共通5ペイロードの一致とローカル自己試験は先行原本照合メモを参照。R36のAWS隔離PG17.11統合8件、再起動後証拠一致、既存サービス/RPM維持は実行報告でPASS。実Auth、実事案の封印済み審査・承認、物理別DB、CPB3、AWS UIは未実証。

## 2. 既存コード・承認履歴から復元できる契約（維持）

- 対象: 受信側で適用済みだが配送応答を消失した事案のみ。成長を再適用せず、既存の配送・隔離・成長・日次確定の正本履歴を改変しない。未適用、誤発行、証拠不一致はHOLD。発行元OSが元イベント・業務事実・署名を所有。CivilizationOSが配送・照合証拠を所有。PersonaOSが受信・成長・人間の審査/承認正本を所有。
- R31任命正本 `persona_admin.find_applied_delivery_appointment_v3` を再利用。旧任命を置換しない。任命ロック `(124004,21001)` と既存権限境界を保持。R36の未封印審査権限は `applied_delivery_reviewer` に限定。
- R31 `applied-approval.mjs` の既存固定順フィールド（承認38項目）とEd25519署名を変更しない。審査/承認/両owner観測/receipt鍵は相互独立。署名期間は最大120秒。承認発行は審査発行以降、承認期限は審査期限以下、観測期限も超えない。別binding・Civilization ID・Persona user ID、別任命、別鍵を維持。
- R32 `bindUnsealedReviewEvidence` は独立seal検証ではない。R34署名観測も独立sealを代替しない。`seal_validation_sha256=null` の審査は承認不可。封印後は現在正本を再観測し、新しいround/reviewを作る。旧審査の後付け昇格禁止。
- R35既存表 `persona_applied_delivery_admin.applied_delivery_review_v1`、`applied_delivery_approval_v1` を再利用。review ID/round ID、approval ID/decision ID、reviewへの承認1件、signed digest、review receipt参照を既存制約で照合。追記専用、強制RLS、直接テーブル権限なし。保存済みseal bytesのハッシュ一致は独立seal検証を意味しない。
- R36 `createUnsealedReviewService` および専用SQLは未封印専用のまま。Personaセッション/MFA、Civilization handoff/binding/session、署名、任命を確認。Persona→Civilizationロック順、書込後再検証、単一Persona commit。commit結果不明は自動再試行禁止。確認済みcommitを後続cleanup失敗で未commit扱いしない。
- R31/R36の正の結果でも `terminal=false / clearance=false / dispatch_resume=false / day_close=false`。審査・承認だけでは解除しない。

## 3. 新規設計判断案（元R30の全文からは確認不能、再承認対象）

以下は既存境界から導いた恒久実装案であり、旧R30の承認内容と同一だと主張しない。SQL名・ロール名・バイト契約の追加は実装前に正本コードと照合して固定する。

| 追記証拠・操作 | 提案所有者 | 制約 |
|---|---|---|
| 封印済み新規review / approval | PersonaOS | R35既存2表。独立sealの検証結果、両owner観測、実Auth、現任命を結合。R36未封印ロールを拡張しない。 |
| 承認消費とintent | PersonaOS | 新規追記専用。消費・intentを同一ローカルTXで登録し、approval IDとdecision IDを一度のみ消費。対象(world,event_id,wire_sha256)の並行intentを排他。 |
| source receipt | CivilizationOS | 新規追記専用照合証拠。対象・intent・decision・承認ダイジェストを正本と突合。一つの対象について重複した終局照合を登録しない。成長再実行、配送再開、日次履歴変更なし。 |
| completion | PersonaOS | CivilizationOSの確定済み署名receiptと受信正本の一致を確認し追記。完了証拠のみで解除を自動許可しない。 |
| exception / recovery evidence | 各正本所有者 | 自身のTX結果・不一致を追記。相手DBの状態を推定して確定しない。管理画面の表示は正本を参照。 |
| 独立seal | 既存seal正本の所有者を維持 | sealの真実性・対象日・対象証拠・環境・署名・信頼鍵・時刻の実契約はR33原本・独立検証器を照合して確定。新しいseal所有者や鍵を推測で作らない。 |

### 3.1 提案する実行順序

1. 独立sealを検証し、現在のsource/receiver正本と元署名を再観測。新規roundを生成する。既存21 evidenceフィールドへの対応と独立seal digestを正本アダプタで構成する。caller supplied digestのみでは許可しない。
2. 審査者が新規封印済みreviewに署名。専用権限・実Auth・MFA・本人・任命・時刻・証拠・sealを検証し、R35へ追記。書込直前とcommit前の再確認。
3. 独立承認者が、保存済みreview receiptおよび同一round/証拠に署名。既存120秒窓内に正式承認を追記。窓を超える場合は新規round/審査からやり直す。期限を延長しない。
4. 消費時点で現在の権限・有効期限・正本観測・seal・実行停止条件を再確認し、Persona側消費とintentを同一TXで確定。approval ID/decision ID/対象キーの一意性と排他をDBで強制する。
5. CivilizationOSが確定したintentを検証し、配送正本を再確認してsource receiptを自DBに追記。既存履歴・業務値は変更しない。署名receiptの内容は確定DB行から取得する。
6. PersonaOSがsource receipt、intent、受信正本を照合しcompletionを追記。隔離解除・配送再開・日次確定は別契約と別GOゲートのまま。

### 3.2 提案する障害復旧原則

分散TXの原子性は主張しない。各段階をローカルTXと追記証拠で管理し、commit結果が不明の場合はHOLD。自動再送・新規承認発行・新規intent発行・補償削除を行わない。専用read-only照会で既存ID・ハッシュ・署名の確定状態を調査し、既存証拠の連鎖が一致した場合のみ同一intentについて次の未実行段階への移行可否を明示的に判定する。確定済みcommitの再実行は禁止。

| 確認された状態 | 次の判断 |
|---|---|
| 消費/intent未commitを確証 | 旧承認の有効性・現権限を検証。期限切れなら新規roundから開始。自動再試行なし。 |
| intent commit済み・source receiptなし | 現権限・停止条件・正本の再確認と復旧権限の正式規定に従う。復旧権限の実装確定まではHOLD。 |
| source receipt commit済み・completionなし | 同一intentと既存receiptを検証する。復旧権限と条件を満たすまでHOLD。source receiptを再登録しない。 |
| completion commit済み | 既存証拠を返す。二重適用・二重消費・二重完了を禁止。 |
| 片側不明、署名不一致、権限失効、正本変化 | HOLD。exceptionを所有者側に追記。別の正本を上書きしない。 |

消費後の期限切れ・任命失効時の継続/中断条件、復旧実行者の任命・承認形式、対象排他解除条件は元R30から回収不能。上表では安全側にHOLDとし、実際の復旧実行契約を確定するまでは権限を付与しない。

## 4. R37以降の実装・試験ゲート

- 独立sealの実契約をR33および関連実コードから固定。2026-12-20 09:00 JST以降の実証予定を前倒ししない。UTCの日境界と検証時刻を正本で確認し、偽時刻・模擬sealで実証済みとしない。
- 2026-12-21 09:00 JST以降の正常日確定回帰は別ゲート。R28/R33凍結を維持。
- 新しい封印済み審査/正式承認の専用権限。既存の未封印SQLを緩和しない。署名鍵・owner観測・receipt・sealの鍵管理を確認。
- 消費/intent/source receipt/completion/exceptionについて、新規DDL・専用SQL・サービス・read-only復旧照会・責任分離を実装する前に、上記新規判断の承認と復旧条件の確定が必要。
- 単体、実PG17 TLS、独立物理DB、各commit境界での障害注入、同時実行、再起動、実Auth、既存機能回帰、AWS UI中心の総合試験を実施。未検証をPASSにしない。旧履歴/コード/サービス/RPMの保持、失敗時の原状復帰を検証。
- 本書はDB操作を一切含まない。R37実装・AWS試験は未実施。新規設計承認および独立sealの実コード照合が次のGO条件。

## 5. 状態

R30_ORIGINAL=NOT_FOUND
R30_APPROVAL_HISTORY=FOUND
R30_CONTRACT_RECOVERY=PARTIAL
R37_NEW_DESIGN=PROPOSED_NOT_APPROVED
R37_IMPLEMENTATION=NOT_STARTED
R36=PASS_ISOLATED_UNSEALED_ONLY
SOURCE_MUTATION=NONE
RELEASE_GATE=HOLD
