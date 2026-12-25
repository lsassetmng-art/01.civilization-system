# R124 D4 R37C Package C — owner storage R2 syntax correction

2026-12-25 JST. RELEASE_GATE=HOLD. Isolated PG17 only.

- R1 design SHA256 de7c5ec5b5419417d9db5e52e380761d450c79668cbc978b2e31b44822831993; R1 distribution SHA256 a27cdd6c228d3d12d106ada549db7777beefc14c52c49317a14f66acb19b8d1f. Actual AWS report R22_R124_D4_R37C_PACKAGE_C_OWNER_PG17_R1_phrtvo17.txt SHA256 941a517b8af07aafaefd869af23577983e9b1384353fa4e4e0fc0877e7403615: lines 204–239 show B regression and sealed coinstall PASS, then a-rollback.sql:165 syntax error at end of input, final exit 1; 254–277 prove cleanup, unchanged services, no production or IAM mutation.
- Cause in both generated record_stage_v1 definitions: unparenthesized CASE inside PL/pgSQL IF. PostgreSQL PL/pgSQL expression collection uses first top-level THEN; it cuts the embedded CASE expression prematurely. Fix exactly kind IS DISTINCT FROM (CASE st ... END) in generator and both outputs. No semantic, ACL, role, lock, signature, schema or table changes. R1 packages and design frozen (18 blobs checked on local and remote). R2 storage and integration packages only; stage-contract v1 reused.
- Original Persona migration is retained as a negative fixture: actual PG17 must report 42601 and leave no C role/schema/read bridge; corrected Persona and Civilization migrations then run the existing denied/install rollback/approved install and all original tests. Actual failure reproduction and successful PG17 installation remain unverified until AWS report.
- Three new static regression tests: exact syntax-only delta on each generated migration, generator boundary check. Total 457 TAP tests. 12 new staged files and 88 mandatory markers. Design/code publish with original R1 pins; no HEAD or index mutation. No production Auth/root/key issue.
- Scope remains owner-storage-only. Runtime capability, cross-OS authority receipt boundary, unknown commit recovery service, physical separation, real auth and UI are not completed.

## Frozen R1 design

# R124 D4 R37C Package C — owner storage and isolated coinstall R1

2026-12-25 JST. 正式な所有者保存層と隔離検証コード。C全体の完了ではない。RELEASE_GATE=HOLD。実root、実鍵、本番導入は別承認。

## 1. 根拠と境界
- B R2設計 SHA256 c6f5cd09ca3b770be35dc3dadb10d50d9012f8801342f604e7813947fe16a0ee、AWS報告 SHA256 edadeb5b6410fdc5b386ee262e3baec1dc804f6bbfb18b02fbd5b7c6bca4b7cc。B固有429–456行と外側480–503行でPASS。B runner ec854d4f44b393e0c1bfa34a98cc34f01a5d175db933283dac9f56050c9a8046 を固定。Bの外側成功名は旧A名だったためC派生では独立のC owner-only成功名に変更する。
- 0601251 SHA256 fd7828f5850c68df6e362a1ba0c9bab4dbdd478e0f27ede12358b7360d18b1b7 を維持。前回のC純粋契約設計 SHA256 bc77763fdcd11c38a81a875eeb0fa75fd58a59705dd463ae0e7eb73fdd8712e7 を末尾にそのまま内包する。
- R35 exact review-approval-storage.sql SHA256 99996d928e679602c4859a7894c3fbe12e47aeb98d6af39f52737fbfad44cd5c、R37B sealed-storage-migration.sql SHA256 7a59027c2ddd05d9d9fdfd0f4525361e0756543f80163acff964e2331147b2b3 を既存原本から抽出、ハッシュ照合。既存署名・審査・承認・鍵・任命・配送正本を変更しない。旧R30原本未回収。

## 2. 実装の責任分離
- `growth-applied-delivery-package-c-stage-contract-v1`：前回の純粋署名・六段階・復旧契約をそのまま保存。
- `growth-applied-delivery-package-c-storage-v1`：独立所有者 `persona_r37c_delivery_owner_v1` / `civilization_r37c_delivery_owner_v1`、各NOLOGIN NOINHERIT、役割の相互membershipなし。Persona schema `persona_r37c_delivery` に intent / intent attestation / completion / completion attestation。Civ schema `civilization_r37c_delivery` に source receipt / source attestation。各OSの `operation_receipt_v1` はoperation/grantのID・digest・段階・初期証拠・XIDを追記する操作証拠で、承認消費正本はintent行だけ。intent approval FKは実既存approval PK、列限定REFERENCESを使用。既存review/approvalは固定SECURITY DEFINER限定読取で保存済みbytes・digest・記録epochを返す。既存table SELECT付与なし。
- `record_stage_v1` は所有者専用、runtime/publicへのEXECUTEなし。Node stage verifierが返す原本の形、署名bytesとdigest、共通16値、先行行digest・署名link、DB時計・期限、初回消費linkを検査。SQLはEd25519検証を代替しない。外部ユーザ入力から所有者入口を呼ばせない。署名と現在のAuth/任命等の真正性は将来の専用認可adapter責任。`storage-command.mjs` は既存verifier・公開鍵でattestationを検証し内部ブランドを付与する。`owner-port.mjs` は固定SQL、backend PID・full XID・owner・read committedを呼出前後で確認。COMMIT/rollback/再送は実行しない。トランザクション完了を証明しない。
- OS内一意制約: approval/decision/(world,event)（intentとsource）、intent+stage、operation ID/digest、grant ID/digest、ローカルreceiptのID交差再利用拒否、段階行との複合FK。全8表強制RLS・immutable trigger、孤立receiptの遅延制約。同一TXの読み返しは `unknown`、attestationは先行行を別の確定TXから読む必要。Persona lifecycle→appointment順、実A pin関数により書込時・遅延制約で停止を確認。Civ側の本番停止保証はPersonaロックを保持する専用adapterを必要とする。跨OS同一IDの別署名再使用は署名対象stage固定のほか追加の全体受領境界設計が必要、OS内一意性だけで全OS一意と主張しない。
- `growth-applied-delivery-package-c-owner-integration-v1`：隔離試験・派生ランナー、旧SQL原本コピー。C runtimeではない。

## 3. 隔離検証
- B R2の隔離クラスタの同じPersona DBへ凍結R35/R37Bを導入し、既存トリガー・関数・ポリシーのdigestを維持。C両OS migrationの未承認拒否、rollback、承認付き導入、限定ACLを検査。旧A/Bも回帰する。
- 新しい合成review/approval署名は既存のverifierで生成し、既存所有者fixtureのINSERTで保存する。これは正のR37B runtime/Authではない。合成execution role snapshot、合成署名、実A TLS control pin、Unix socket所有者接続で正常六段階、期限切れ後の五段階復旧、同一承認の並行消費拒否、savepoint rollback、未確定読取のunknown分類、停止後の新規書込拒否、再起動後の履歴一致、fixture login・隔離cluster削除を試験する。C専用TLS runtime認可は未実装。
- 既存422件＋新規32件=454件 Node TAP単体/静的・模擬接続試験。派生ランナー11ファイル追加、必須87 marker欠落拒否。実SQL、実DB concurrencyと全六段階はAWS実行報告が得られるまで未検証。SQL生成置換で壊れた生成物を修復し、再生成同一性試験を実施した。直接SQL parser/PG17本体は配布側に存在しない。

## 4. 残GO
C owner-only AWS試験PASS後も、現reviewer/approver/consumer/recovery authorizer/recovery executorの正本任命・鍵・Authと署名発行専用権限、停止フェンス跨OS、全OS操作受領の責任分離、unknown COMMIT/署名応答消失の復旧サービス、実owner observationを接続しなければC完了ではない。本番Auth、実root/実鍵設定、物理DB分離（D）、正常日・全体回帰、AWS UI（E）も別。自動配送再開・成長再適用・clearance・day closeは本実装に含めない。

## 付録: 凍結した前回C stage契約設計
# R124-D4 R37C Package C — 配送承認消費・六段階復旧 保存契約 R1

2026-12-25 JST。正式実装の責任分離コンポーネント。隔離環境向け。本番導入・実鍵・権限付与・配送再開は未承認。RELEASE_GATE=HOLD。

## 1. 根拠・実証境界

- 0601251 消費保存設計 SHA256 `fd7828f5850c68df6e362a1ba0c9bab4dbdd478e0f27ede12358b7360d18b1b7`、0601259 実行・復旧権限設計 SHA256 `69e62bc72bc77d196a1910100ea7e2c97774a76dc4fdb963a6eb671ea2953482`。既存署名契約・消費を一度だけ許す設計を維持。
- B R2設計 SHA256 `c6f5cd09ca3b770be35dc3dadb10d50d9012f8801342f604e7813947fe16a0ee`。実行報告 `R22_R124_D4_R37C_PACKAGE_B_PG17_R2_Bia5mOTu.txt` SHA256 `edadeb5b6410fdc5b386ee262e3baec1dc804f6bbfb18b02fbd5b7c6bca4b7cc`。429–456行で15個のB固有marker、全回帰、隔離環境削除、内部最終PASS、終了0。480–503行で既存3サービス・RPM・ランタイム・IAM維持、PG17.11隔離B scope、SSM判定PASS、local exit 0。外側FINAL_RESULT名にAの旧名称が残る。C派生ランナーではB/C固有のscopeとmarker、内外判定を独立に必須とし、名称を修正する。
- `consumption-chain.mjs` SHA256 `8777d9a013a3ff0a9e4c7aa82f1d40cbc5c4d5de551f5223530efa36eab23e84`、`recovery-observation.mjs` SHA256 `b78ead5d0c7889b5002bfc8d20f3c77c6fd27da4015f1d81e0676196773e5e15`。R37B `sealed-storage-migration.sql` SHA256 `7a59027c2ddd05d9d9fdfd0f4525361e0756543f80163acff964e2331147b2b3`。旧原本変更なし。旧R30原本は未回収。
- R35実SQL: `persona_applied_delivery_admin.applied_delivery_approval_v1` の approval_id PK、decision_id UNIQUE、review_id UNIQUE、review_receipt_sha256 bytea、canonical_bytes、signature_bytes、body、signed_sha256、recorded_at。既存reviewへの複合FK。R37B v2 trigger は承認の署名対象・review証拠・期限・独立性を照合。既存表に消費フラグや新しい可変状態を追加しない。
- B `run-b-fixture.sh` は鍵registry・A・V4を `r37c_registry_fixture` にcoinstall。既存R35/R37B封印承認は別の `persona_fixture` にある。Cの同一TX成立は未証明。Bの合成Auth実証を本番Auth実証として扱わない。

## 2. 新規純粋契約

実装パス `00.civilization-deployment/civilization-event-worker/growth-applied-delivery-package-c-stage-contract-v1`。`stage-contract.mjs` は署名検証・確定証拠の段階束縛のみを担当する。HTTP、SQL、認可発行、実行、DB commit証明を担当しない。公開API入口にしない。信頼済みownerが取得したsnapshotを一度だけ厳密に複製し、getter/proxy/異常型を拒否する。既存B `execution-read.mjs`、既存consumption/recovery/approval契約を使用する。

| 段階 | 所有OS | 直前の確定証拠 |
|---|---|---|
| consume_intent | Persona | 全段階absent（unknownは不可） |
| attest_intent | Persona | intent未署名行 |
| write_source_receipt | Civilization | intent行と署名 |
| attest_source_receipt | Civilization | source未署名行 |
| write_completion | Persona | source行と署名 |
| attest_completion | Persona | completion未署名行 |

`committedRowDigest` = SHA256(UTF8('r37c-committed-row-v1') || NUL || UTF8(JSON.stringify([kind, ...chainKeys[kind].slice(2)順の値])))。署名済み行の署名digestは既存 `consumptionBytes` + 64byte Ed25519署名のSHA256を再利用。新しいdigestはDB行の照合契約であって既存署名version変更ではない。

`reobservation_sha256` = SHA256(UTF8('r37c-stage-reobservation-v1') || NUL || UTF8(JSON.stringify([共通16値(既存chainKeys順), 正本分類, observed_at, 再観測source署名digest, 再観測receiver署名digest, [[kind,state,row_digest|null,signed_digest|null]をintent/source/completion順]])))。全既知行は元承認candidateの共通16値と一致。元承認のevidenceKeys全項目を新しい有効な封印済みowner pairと比較する。元承認の署名byte列から審査者・承認者を導出する。現在の時刻・再観測・操作の有効期限を別に制限する。新規操作署名は再観測期限を超えない。

正常系: 元承認は現在時刻でも有効。最初の消費後は元の消費実行者の本人、任命、操作鍵と一致し、当時の署名付き消費操作・当時の有効鍵読取・署名済み再観測をintent記録epoch時点で検証。最初と同じoperation_idの後続使用を拒否。復旧系: consume_intentは許可しない。元承認は正本approval記録epochで検証し、intent記録epochはapproval記録以後かつ元承認期限未満。最初の署名付き消費操作を同じintent記録epochで再検証。現在の復旧認可と操作署名は別domain・最大120秒・現任命の鍵読取により検証。元の消費実行者・復旧認可者・復旧実行者・審査者・承認者の独立性を既存verifierで照合する。未知、全段階確定、対象不一致、現在の再観測改変、失効鍵、歴史証拠欠落では拒否。

出力は owner、stage、対象、操作・復旧grant・最初の消費操作の署名byte/digest、再観測証拠byte、approval記録epoch、期限を含む不変の検証結果。全フラグ terminal/clearance/dispatch_resume/day_close/execution_authorized=false。出力を直接SQLの書込許可に変換してはならない。特にhistoryのsnapshot・approval_recorded_atは実DB正本の読取証明がない限り信頼不可。本実装は元消費時の有効性のバイト検証であり、当時のowner DB読取の真正性・commit証明・現Auth・現reviewer/approver任命を代替しない。

## 3. 物理保存設計（未実装・名前は実catalog照合後固定）

従来の0601251の6論理正本を維持。Persona `consumption_intent_v1` / `intent_attestation_v1` / `completion_v1` / `completion_attestation_v1`、Civilization `source_receipt_v1` / `source_attestation_v1`。OS別の専用NOLOGIN所有者を用い、共通所有者は作らない。C専用ownerから既存承認へ必要な限定REFERENCESと固定正本読取の設計を行い、既存R37B runtime権限は拡張しない。旧owner・V4 ownerへの広域アクセスは付与しない。

- intent行そのものを唯一の承認消費正本とする。approval_id UNIQUEかつ既存approval PKへのFK、decision_id UNIQUE、(world,event_id) UNIQUE、intent_id PK。同じeventの異なるapproval/wireへの再消費禁止。承認値とintentを同一TXで照合・保存。DB記録時刻からepochを導出し、署名入力に入れる。caller時刻で作成しない。
- 各段階に署名済みoperation/必要なrecovery grantの原本、初回消費証拠とのlink、再観測原本を記録。OS内の全段階に跨る operation_id / operation digest / recovery grant_id の重複排除が必要。OS別の操作受領制約と段階行は必ず同一TX・commit時孤立拒否。操作受領を別の承認消費正本にしない。跨OSはDB FKで擬似原子化せず、確定行の独立読取・署名・linkで照合。実装前にgrant受領正本の責任と物理配置を最終照合する。
- 原本の時刻、実行者、当時の任命/鍵証拠、署名済み再観測、初回操作原本を保存し、復旧照会は要求selectorに一致する正本からのみ構成。トークン、秘密鍵、DB接続秘密は保存しない。現在の失効・停止・MFA・本人binding・レビュー/承認者の現権限をowner adapterが再検査する。
- Persona lifecycle advisory lock 12400421002 → appointment (124004,21001) → 対象正本ロック → Civilizationの固定読取境界。Cの各段階に必要なロック・物理分離の順序を検証。逆順・新規独立ロックの無根拠導入は禁止。全新規保存行は追記専用・FORCE RLS・UPDATE/DELETE/TRUNCATE拒否。操作の期限・停止・正本の確定直前再確認を行う。未知commitは再送禁止。正常COMMITをcleanup障害で未知へ戻さない。
- attestationは独立owner読取で対応する段階の確定行が確認された後にのみ作成・保存。未来の行を事前署名しない。歴史鍵と署名鍵の管理方式は別承認。元の成長処理、配送、隔離、日次確定正本は変更しない。

## 4. 検証と残りの統合

B R2既存353件＋既存復旧分類34件＋新規35件=422件のNode.js TAP回帰PASS。新規35件は全6正常段階、期限切れ後の全5復旧段階、未知/全確定/誤対象/過去証拠欠落/歴史鍵異常/現在鍵失効/異なる認可・署名/再観測異常/同一操作再利用/不正getter/安定digest/保存証拠bytesを含む。Node 22.16.0、合成署名・純粋契約のみ。既存Bの実DB結果は上記報告の証拠。新規DDL、実DB、実Auth、Git保存、AWS検証は未実施。

Cの一括AWS試験には同一Persona DBにR35/R37B封印承認正本とA/B基盤をcoinstallし、正規審査/承認を作成する。新規C物理表・同一TX owner読取/専用接続・正常六段階、同時消費、異なるwire/approval、期限失効、別TX、操作/grant再使用、停止競合、途中commit応答消失、全5復旧段階、新規署名発行応答不明、再起動、既存履歴/ACL維持、隔離削除を検証。試験の最終結果がPASSになるまでC工程は完了扱いにしない。Dの物理DB分離、正常日回帰、EのAWS UI、実設定と本番Auth/実鍵は別必須条件。
