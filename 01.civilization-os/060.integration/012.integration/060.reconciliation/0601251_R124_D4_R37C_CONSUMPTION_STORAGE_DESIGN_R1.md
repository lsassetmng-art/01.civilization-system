# R124-D4 R37C — 承認消費・確定証拠保存 詳細設計 R1

2026-12-20 JST / 新規設計案（旧R30原本の復元ではない）。RELEASE_GATE=HOLD。設計書の保存は実行権限の承認ではない。

## 1. 現在地・根拠

- R37B private ports PG17 R2: 設計 commit `8740b3cb18c8293911890d3243b2e8e22b484d8d`、設計 SHA256 `993e48cb0b89ffdf1d7f19b7a90da51542fb684c80441028b3a58b81678d9eee`、実装 commit `ccdf193e154e6fe5e1c7b0b4cbbb83eb69c83737`。
- 実行報告 `R22_R124_D4_R37B_PRIVATE_PORTS_R2_Ib2VR636.txt` SHA256 `fdad361434f94447a987ec5e0f0a6df01006ad6924b444e8d95d85343cd22df2`。346–381行: 保存移行11件、SQL導入rollback3件、TLS/ACL12件、再起動・旧履歴/ACL PASS。382–405行: 実Auth・正常書込は未実施、隔離実行終了0。420–444行: cluster削除・既存サービス復元・RPM・既存ランタイム維持、最終判定PASS/RELEASE HOLD。
- 固定実コード: `consumption-chain.mjs` SHA256 `8777d9a013a3ff0a9e4c7aa82f1d40cbc5c4d5de551f5223530efa36eab23e84`、`sealed-storage-migration.sql` SHA256 `7a59027c2ddd05d9d9fdfd0f4525361e0756543f80163acff964e2331147b2b3`、`sealed-write-r2.sql` SHA256 `4fa2d319794c820fe6ffb82fd6b74b1e8ecbf461614381f93e35707c6824bfcb`。旧R31～R37Bの保存契約を変更しない。
- R37Aは凍結R33をcloneして実日sealを検証する工程。2026-12-20 09:00 JSTより前は開始しない。正常日回帰は2026-12-21 09:00 JST以降。実日seal・物理分離・実Auth・正常承認・R37C DB・AWS UIは本書作成時未実証。

## 2. 既存正本と追加保存境界

PersonaOS `persona_applied_delivery_admin.applied_delivery_approval_v1` は approval_id PK、decision_id UNIQUE、review_id UNIQUE、review_id/review_receipt_sha256 の既存reviewへのFK、canonical_bytes/signature_bytes/body/signed_sha256/evidence_sha256/recorded_at を持つ。review正本 `persona_applied_delivery_admin.applied_delivery_review_v1` は review_id PK、round_id UNIQUE、signed_sha256 UNIQUE、review_receipt_sha256 UNIQUE と両観測envelope・seal元バイトを保持する。これら2表の変更・旧行の昇格は禁止。R37Bのprivate roleに消費権限を追加しない。

追加DBの論理名は次の案とする。物理schema/owner/role名は既存配置・実catalogとの照合を経てDDL実装時に固定し、両OSで共有所有者を作らない。

| 論理正本 | 所有者 | 一意性・参照 |
|---|---|---|
| consumption_intent_v1 | PersonaOS | intent_id PK、approval_id UNIQUE FK→既存approval、decision_id UNIQUE、(world,event_id) UNIQUE、review_id/round_id/receipt/digestは既存承認正本から導出 |
| intent_attestation_v1 | PersonaOS | intent_id PK FK→intent、signed_sha256 UNIQUE、固定署名対象と署名64 bytes、鍵fingerprint |
| source_receipt_v1 | CivilizationOS | intent_id PK、approval_id UNIQUE、decision_id UNIQUE、(world,event_id) UNIQUE、intent_signed_sha256、source正本照合結果 |
| source_attestation_v1 | CivilizationOS | intent_id PK FK→source receipt、signed_sha256 UNIQUE、固定署名対象と署名64 bytes、鍵fingerprint |
| completion_v1 | PersonaOS | intent_id PK FK→intent、source_receipt_signed_sha256 UNIQUE、両OS照合結果 |
| completion_attestation_v1 | PersonaOS | intent_id PK FK→completion、signed_sha256 UNIQUE、固定署名対象と署名64 bytes、鍵fingerprint |

一つのintent行そのものを承認消費の正本とし、消費とintentの別コミットを作らない。同じeventを異なるwireや別approvalで再消費させない。跨OS FKは作らず、署名連鎖と独立正本読取で照合。signed attestationは対応するcommitが正本読取で確認された後の別追記であり、commit前の署名を許可しない。署名発行応答不明時にも正本を確認する。異なる署名への上書き禁止。

共通バイト契約は `consumption-chain.mjs` の `chainKeys`、`consumptionBytes` を使用。intent/source/completionの順序、deployment、intent_id、approval_id、decision_id、review_id、round_id、world、event_id、wire_sha256、utc_day、source_position、approval_signed_sha256、review_receipt_sha256、seal_validation_sha256、source_observation_sha256、receiver_observation_sha256 を固定。sourceはintent_signed_sha256、completionは両先行digestを保持。recorded_atは各正本DBの記録epoch秒を使用、逆転はHOLD。source receipt鍵とintent/completion鍵を共有しない。歴史鍵の信頼正本と鍵rotationは別ゲート。

## 3. トランザクション・権限設計

1. 消費開始: PersonaOS専用TLS login/NOLOGIN roleから、正本approval/reviewを読み、保存済みバイトの署名・sealを再検証。callerのJSONを正本扱いしない。`verifyCandidate` は候補のバイト整合だけであり権限ではない。R31の任命・session、MFA、Civilization binding、停止条件、観測期限、対象の現在正本を全て再確認する。実行actorの任命/操作の具体的契約は未確定のため現時点で消費書込ロールを付与しない。
2. 同一TXでintent行をINSERT。承認と消費の独立性、DB時計での期限、重複一意制約、既存正本digestを確認。Persona→Civilizationの既存ロック順と任命ロック(124004,21001)を維持する。既存対象の停止・drain確認、書込前後の正本再照合が失敗すればROLLBACK。確認済みCOMMITは後続cleanup失敗で未確定に戻さない。
3. COMMIT後に別の読取専用権限で確定intentを取得し、正本行由来の署名を追記。CivilizationOS側はその署名とPersona正本のcommitを独立に確認、対象の配送正本を再観測、source receiptだけを追記。元event/outbox/journal/receipt/reservationの更新・成長再適用・配送再開は禁止。
4. PersonaOS completionは両OS確定証拠を照合して追記する。`verifyObservedChain` は署名連鎖の整合検証であり、DB commitそのものの証明ではない。復旧照会は要求されたintent_id、deployment、world/event/wireと返却された正本の一致を先に検証する。別対象の署名連鎖を成功扱いしない。
5. 各正本は専用owner、強制RLS、UPDATE/DELETE/TRUNCATE拒否、既存runtime/publicへの直接権限なし。各書込portと履歴読取portは独立role。DDLは導入gate、実catalog所有者/ACL/既存関数本体ハッシュ、未承認拒否、導入rollback、旧行不変の実PG17検証を必須とする。新規アプリ接続・production grantは禁止。

## 4. 障害復旧の安全境界

| 正本読取結果 | 判定 | 許可 |
|---|---|---|
| 3正本のいずれかunknown（接続障害・応答不明含む） | unknown_hold | 読取専用再照会のみ |
| intentなし・後続なしが正本で確認済 | no_intent_observed_hold | 実行は別の承認判定が必要 |
| intent確定・後続なし | intent_observed_hold | 消費済、再消費不可 |
| source確定・completionなし | source_receipt_observed_hold | source再書込不可 |
| 全証拠確定・署名整合 | completion_evidence_observed_hold | 終局解除権限なし |
| 孤立証拠・リンク/対象不一致 | DENIED/HOLD | 読取専用調査 |

消費後の人間の期限切れ・任命失効・binding変更・停止条件変化・片側commit不明では、既存正本を保持してHOLD。期限の延長、時計変更、別round消費、排他解除、無条件再送は禁止。新規復旧任命や別承認の条件はR30旧原本がないため未確定。本書では復旧実行権限を新設しない。全段階で terminal/clearance/dispatch_resume/day_close/execution_authorized=false。分散原子性は主張しない。

## 5. 次の一括実証計画・GOゲート

R37B正の統合は、既存R36試験の最後に任命が失効するという事実を踏まえ、隔離環境に別の有効な審査・承認任命を正規R31手続で作る。owner直書きで任命の正常系を代用しない。4専用TLSとAuthority V2サービスを実際に結線し、新規封印済みroundの正常審査・正常承認、独立者、期限、失効、二重登録、rollback、再起動、ACL保護を一括検証。模擬観測の正常書込と実日seal・実Authの正常承認は別判定。R37Aの成功報告を署名正本として入力せず、新cloneで実sealを再検証し、信頼済みownerから新規観測を発行する。

R37Cは実actor任命/操作契約・復旧権限・正本schema/ACLが確定してからDDLと専用サービスを正式実装。同時消費、別wire/別approval、期限切れ、両OS片側commit応答消失、正本変更、再起動、署名発行応答不明、誤った対象の読取拒否をAWS実DBで検証する。物理DB分離後にも同じ試験を実施。正常日回帰とAWS UI総合試験は別ゲート。

今回作成物は詳細設計のみ。新規DB・DDL・実行権限・Auth配線・AWS試験は未実施。設計保存・リモート照合後も RELEASE_GATE=HOLD。
