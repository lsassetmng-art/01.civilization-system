# R124 D4 R37C Package C — fenced owner integration R1

2026-12-25 JST. Scope: isolation-only integration of global reservation, destination fence, owner permit assembly and frozen C storage/recovery. No production rollout, real keys, live Auth or runtime writer grants. RELEASE_GATE=HOLD.

## Evidence and responsibility
- AWS `R22_R124_D4_R37C_PACKAGE_C_RECOVERY_PG17_R1_zcwYZT6z.txt` lines 453–486 and 510–533: prior owner storage and dedicated recovery reader PASS, local exit 0, no production Auth/DB or IAM change. This is not evidence for the newly introduced reservation/fence SQL.
- Frozen original C R2 `owner-db-fixture.mjs`, `run-c-fixture.sh`, recovery AWS runner and all previous source pins are verified by SHA256. New code resides in three separate packages: `growth-applied-delivery-package-c-global-reservation-v1`, `growth-applied-delivery-package-c-destination-fence-v1`, `growth-applied-delivery-package-c-fenced-owner-integration-v1`. The first two were prepared previously and are now included in the same persistence batch.
- This design consolidates the two prepared component specifications in appendices A/B without silently changing them.

## Integration boundaries
1. Install global reservation and both destination fences on empty C receipts, after C R2 and sealed approval coinstall. Gate denial and rollback precede the actual install. No historical import or deployment. Fresh disposable DB is an explicit fixture precondition.
2. A signed C storage command is reconstructed from committed review/approval, exact slot reads and synthetic current-role snapshots; reserve the command and operation/grant namespace in Persona transaction, verify same-TX read is unknown, commit. Reopen owner transactions and re-read all old approval/slot/history data. Only the unchanged exact request is eligible for permit assembly.
3. `createOwnerPermitAssembler` reads committed reservation and destination fence via transaction-bound owner ports, rejects stopped/missing/stale state, verifies target/operation/manifest, checks attempt absence or exact nonexecution predecessor, assembles canonical permit, invokes protected signer, re-reads and compares all state before returning the independently verified write brand. Expiry bounded by operation and reservation. Permit is not completion. This owner component is intentionally not a deployable permit issuer: no durable issuance record or independent production Auth integration is supplied.
4. Apply `record_fenced_stage_v1` under target owner role only. A/B/C original SQL remains unchanged, raw receipt path is blocked by the new fence trigger. The other OS read transaction is held until the outcome in the fixture. A same-TX attempt read is unknown; exact executed evidence requires another transaction. No automatic resend or automatic authorization on absence.
5. Nonexecution: a separately signed closure binds permit and operation. Delayed write is denied. Fixture uses the third candidate without consuming it, retaining the original 12 receipts, 2 completed cases and 3 sealed approvals required by the existing recovery TLS regression. A stop event and both destination stop fences are applied and observed. No global stop guarantee under unavailability is asserted by this test.
6. Restart checks both local attempts, local fence histories, Persona global reservation/claims, existing B and C/approval history. Recovery TLS reader runs on the resulting 12 receipts. No owner role membership granted to runtime.

## Verification and limitations
- Local Node TAP: 564 prior + 21 new = 585, all pass; synthetic signatures, simulated reads, static SQL and generated fixture checks. 8 new AWS staged files, 106 required outer markers tested for missing marker rejection. No local PG17 server execution; actual DDL and runtime SQL behavior is contingent on AWS report. The separate owner fixture source is derived from the exact prior test by checked substitutions; old source remains frozen.
- Required new AWS markers: INSTALL_GATES_ROLLBACK, ACTIVATION, UNCOMMITTED_DENIED, RAW_DENIED, GLOBAL_DUPLICATE, NONEXECUTION, STOP_BOTH, RECEIPT_LINKS, RESTART_EXACT (prefix `R37C_C_FENCED_`). The prior C/recovery markers remain required, with a new final fixture scope. On success, exactly 13 global reservations, 18 authority claims, 12 executed attempts and one nonexecution attempt; these counts are fixture-specific, not global capacity claims.
- Still HOLD: independent permit issuance service with persistent one-issue record, current review/approval/consumer/recovery roles and MFA binding from trusted live reads, dedicated restricted writer logins and TLS ACL, authenticated remote stop fencing/recovery across physical DBs, actual commit response-loss injection, safe backup restore/generation rollback detection, real keys and configuration, AWS UI. Owner fixture and local tests cannot substitute for those gates. Runtime grants are deliberately not introduced: SQL proof structure verification is not Ed25519 signature verification, and untrusted SQL clients must not receive a raw proof writer. No change to prior approval of independent change management, and no production permission granted.

## Appendix A — previously prepared global reservation design (verbatim)
# R124 D4 R37C Package C — global authorization reservation owner boundary R1

2026-12-25 JST. Formal constituent implementation; not a runnable runtime writer or deployment. RELEASE_GATE=HOLD. Production rollout, real root, real keys, actual authority provisioning remain separately approved.

## Evidence and exact original source
- Recovery reader successful AWS report `R22_R124_D4_R37C_PACKAGE_C_RECOVERY_PG17_R1_zcwYZT6z.txt`, SHA256 `07f687e1ddaf19d5e0e964d57280a20d19792ccdc65ae3ed32c5261a8390feed`. Lines 453–486: C owner coinstall, exact six stages, concurrent consumption, expired approval recovery and new read-only TLS/restart/ACL all PASS. Lines 510–533: no change to three service PIDs, RPM, runtime, IAM, production DB/Auth; local exit 0. Inherited R31/R36 runtime NOT_IMPLEMENTED markers remain; owner fixture proof is not runtime execution proof.
- Successful recovery distribution SHA256 `716952b5da0761fe6dc9dbbd2028577ad86c090e6fe9118306bbece2c9d6b74a`. Prior staged MANIFEST.sha256 verified before and after 527-test run, no source mutation. Existing C storage v2 `record_stage_v1`, `receipt_guard_v1`, `proof_body_v1`, `exact_keys_v1`, `pick_v1`, `immutable_v1` and A control `require_pin_v1` exact body MD5 checked at new SQL installation. No changes to those originals.
- Existing C receipts have separate unique operation/grant columns per database. `read_global_reservation_v1` does not treat old receipt absence as proof that a remote write never happened. Existing recovery reader remains the committed-operation evidence authority. Existing B active execution key read and A protected control remain their own authorities. No new approval, appointment, key or consumption truth.

## Responsibility and admission reservation format
PersonaOS is the only issuer of globally unique operation and recovery-grant *reservations*. This is not delivery completion, signing authority, grant issuance or approval consumption. A committed reservation proves only that these exact IDs and digests are durably claimed. New package `growth-applied-delivery-package-c-global-reservation-v1` adds `reservation.mjs`, `reservation.test.mjs`, `persona-global-reservation.sql`. No role grants or live endpoints. Existing Persona owner is the sole owner; no new NOLOGIN role or direct user grant. All statements target fixed schema/parameters. The new SQL is not applied or approved for production.

Reservation request is exactly selector, manifest_sha256, command_sha256, expires_at. Selector is the recovery-reader's exact ten fields: deployment, intent_id, world, event_id, wire_sha256, stage, operation_id, operation_sha256, grant_id, grant_sha256. Operation and grant use one UUID namespace and one SHA256 namespace, across normal/recovery and both destinations. Canonical UUID/non-nil and lowercase SHA, distinct IDs/digests; grant pair required together and cannot be used for consume_intent. `prepareReservation` accepts only the branded C v2 storage command, not caller JSON, selects existing signed proof and manifest, and fixes exact immutable JSON serialization. Hash: SHA256(UTF8('r37c-global-reservation-command-v1') || 0x00 || UTF8(raw command)). The raw string is not persisted in the new table; its digest binds all command contents including predecessor, attestation and initial history. Destination later must use the exact bytes, not independently reserialize or treat JSONB text as canonical. PostgreSQL proof_body_v1 validates signed bytes/digests/shape, not Ed25519 signature authenticity. The trusted Node verifier performs signature verification; neither makes live Auth or current authorization true by itself.

`global_reservation_v1` one append-only row per operation_id stores request, DB reserved_at, full writer_xid. `global_authority_claim_v1` indexes operation and optional grant as rows under one PK/unique digest, FK to reservation, UNIQUE(operation_id,claim_kind). Two deferred constraint triggers enforce exact one or two claims, same writer XID, time and A manifest/stop check, no collision with existing local receipt. Both RLS FORCE, owner SELECT/INSERT only, UPDATE/DELETE/TRUNCATE denied, public ACL revoked. Reserve acquires existing lifecycle bigint lock 12400421002 then appointment two-int lock (124004,21001), validates command digest, target and operation/grant bytes/links/time, pin, inserts parent and claim(s) atomically. Caller holds owner role through COMMIT; same TX cannot record a C stage before committing reservation. No COMMIT inside port; no retry. Read uses same lock order, checks exact request and shared namespace, reports committed only from a different full XID; old expired reservations remain evidence. A port bound to one backend PID/full XID rejects identity changes, parallel calls and own-write false confirmation. Any missing/mismatched/error observation is HOLD. Reservation read is not remote receipt evidence and cannot grant next stage or release. 

The reservation table intentionally does not impose UNIQUE(intent_id,stage): future replacement must be governed by an append-only attempt fence, not silently consuming a new ID for the same slot. Current package grants no execution path at all, so the ledger alone does not allow even a first execution. Stage-attempt sequencing is a mandatory writer admission responsibility. Reservation IDs cannot be reused or deleted. A successful reservation observation never implies an authorized new attempt.

## Deployment / integration preconditions (not satisfied by this package)
Installation requires PG17 UTF8, postgres, exact original function bodies and ownership, explicit GUC, owner with no memberships, empty local C receipt table. Both OS writer paths must be quiescent and peer emptiness independently verified. If there are preexisting receipts/reservations in either OS, do not apply as a fresh namespace. A separate reviewed historical import/reconciliation must populate all IDs/digests from both canonical histories under quiescence; reject collisions, preserve original history and verify both hashes. No import or bypass is provided here. Existing C fixture writes bypass the new ledger; its prior owner-only evidence remains valid but cannot be a new integrated writer test. Install new reservation before first C fixture writes in the integrated isolated runner, not after the prior fixture's 12 committed receipts.

## Remaining integrated writer and stop fence (binding design constraints, not code)
- Admission must derive live Persona session/MFA, current Civ binding/session, actual B current consumer/authorizer/executor appointment+key; original reviewer/approver need exact R31 role lineage and independently trusted review keys. Existing sealed approval, stored committed initial evidence, current observations and fresh operation/grant signatures are read from trusted ports, not HTTP input snapshots. Reserve after verification, recheck pin/roles before its commit. Use dedicated role/SQL entrypoints, never owner login or direct raw writer grant. Preserve key lifecycle→appointment→Civ order. Avoid taking same locks in reverse in failure paths.
- At destination, admission must require exact *committed* reservation and exact raw digest. Local write and destination fence/attempt check must share a TX; verify current operation signature and exact linked reservation permit. Independent issuance must bind the committed reservation, destination, stage, manifest generation, expiry and exact digest; no caller-chosen proof or repeated blind signing. Revoke raw writer privileges and ensure every permitted path requires the reservation. Persona-side reservation is not a bearer credential; do not rely solely on a peer absence read, a live connection holding advisory lock, or a volatile flag. No permit issuer or destination write wrapper implemented yet.
- Cross-DB stop requires durable destination fence semantics. Global stop cannot be declared complete merely because the Persona control row stopped while a Civ write is in flight. A locally linearized destination fence must reject old-generation permits in the same TX as a local write; acknowledge global stop only after all required destination fences are committed and observed, or remain STOP_UNCONFIRMED/HOLD if any is unavailable. A write committed before destination fence is historical; a write after fence must fail. Independent control setup/restore and generation monotonicity require explicit operational evidence. Do not claim instantaneous distributed stop, distributed atomicity or exactly-once networking.
- Destination must provide durable negative-execution proof (tombstone/fence committed under same slot lock as writer, with exact reservation/operation identity), not ordinary absence. Replacing an attempt requires fresh independent recovery grant, prior exact terminal nonexecution evidence, new distinct IDs/digests and append-only lineage. A prior successful receipt must never be rewritten. New attempts are blocked when uncertain; missing rows or elapsed time alone are not permission. Original approval consumption remains one row, no growth reapplication.

## Required failure matrix for AWS integrated writer (not yet executed)
| Case | Required outcome |
|---|---|
| Reservation commit success; same TX read | pending/unknown; fresh owner TX read exact committed only |
| Reservation rollback or commit lost | no automatic retry; exact read only; absence HOLD |
| Competing op/grant ID or digest, normal vs recovery, both destinations | one durable claim maximum; loser rollback, no partial claim |
| Claim missing/mismatched or insert into old reservation | deferred guard rejects transaction |
| Reservation or raw bytes changed, other stage/target/manifest | no write; no permit |
| After reservation before destination send | no blind resubmit; reconcile, obtain durable nonexecution evidence and fresh authorization for replacement |
| Destination COMMIT response lost | exact recovery-reader positive evidence only; absence/unavailable/conflict HOLD |
| Persona stop vs Civ in-flight write | destination local fence defines order; global stop unconfirmed until both proofs |
| Expired operation or revoked role/key/MFA before destination commit | deny or rollback according to fixed current authority and destination fence, no automatic replay |
| Restart/restore | immutable reservation + claims and receipt hashes unchanged; restore generation rollback refused |
| Existing receipts when namespace empty | fresh activation refused; separate exact historical import required |

## Validation status
Local Node 22.16.0 TAP: 493 prior + 34 new = 527/527, zero skipped/cancelled/fail. New tests: signed synthetic normal six stages and recovery five, exact digest, serialization/brand/proxy denial, ID/digest overlap, classification/response consistency, fixed owner query/transaction changes, concurrent usage and static SQL guards. Prior stage MANIFEST.sha256 verified before and after. No actual PG17 execution for new DDL, Git commit, AWS transfer, production query, live Auth or destination write. New SQL grammar/permissions and actual concurrency/commit/restart must be proven on AWS before integration PASS. No extra Termux execution requested for this constituent; combine with writer and end-to-end test. Major progress 12/15 (80%): A and B isolated PASS; C owner storage and recovery read isolated PASS; C integrated writer incomplete; D and E pending. R30 original remains missing. No claim of runtime execution readiness.

## Appendix B — previously prepared destination fence design (verbatim)

# R124 D4 R37C Package C — destination attempt and stop fence R1

2026-12-25 JST. 正式な所有者側保存・検証コンポーネント。専用runtime認可、許可発行者の物理構成、AWS導入、本番設定は未完了。RELEASE_GATE=HOLD。

## 1. 原本・根拠
- 既存 `R37C_PACKAGE_C_GLOBAL_RESERVATION_R1.zip` の `SOURCES.sha256` 全行を試験前後に照合。旧 `stage/MANIFEST.sha256` も維持。旧設計は `DESIGN.md` として同梱し、内容・旧試験結果を変えない。今回のコンポーネントは別ディレクトリに追加する。
- AWS `R22_R124_D4_R37C_PACKAGE_C_RECOVERY_PG17_R1_zcwYZT6z.txt` 453–486行: 六段階所有者保存、読取専用TLS復旧・ACL・再起動PASS。519–533行: 隔離fixture、終了0、PRODUCTION_AUTH=NOT_RUN、AWS_UI=NOT_RUN、IAM_MUTATION=NONE。既存証拠は今回の新規SQLの実証ではない。
- 実コード `growth-applied-delivery-package-c-storage-v2/{persona,civilization}-storage.sql` の `record_stage_v1`, `receipt_guard_v1`, `operation_receipt_v1`, `read_slot_v1`、`growth-applied-delivery-package-c-global-reservation-v1/persona-global-reservation.sql` の `read_global_reservation_v1`、`growth-applied-delivery-package-a-v2/persona-control.sql` の `require_pin_v1` と停止関数を照合した。Civ側旧record_stageにはPersona側停止状態の物理正本がない。旧Cのローカル一意制約は両OS横断の一意性を保証しない。予約基盤を先に導入し、今回の必須fenceを後に導入する。両方の履歴が空であることと旧writerのquiescenceを別の導入証拠で確認する。既存履歴の暗黙importはしない。

## 2. 責任分離
新規 `growth-applied-delivery-package-c-destination-fence-v1`。`fence.mjs` は厳密な署名検証、予約とのbyte/digest照合、所有者向け固定SQL・同一TX境界を担当。外部HTTPからfactory/公開鍵/DB読取結果を渡さない。署名者の秘密鍵発行・保管、現在のAuth/任命、独立設定経路の真正性、確定した予約の読み取りは別責任。`observeFence` や `observeAttempt` は信頼されたDB読取結果の検査であり、署名のみでDB確定を保証するものではない。真正性未証明の入力を渡してはならない。

署名契約は Ed25519、正規44バイトSPKI、正規base64公開鍵、SHA256(SPKI) fingerprint、64バイト署名の正規base64url、domain + NUL + JSON scalar array。3契約の厳密なキー順は `fenceKeys`, `permitKeys`, `closureKeys`。最大有効120秒。停止変更・非実行確定認可の control key と実行許可の permit key を別にする（合成試験で確認。実公開鍵と独立発行責任者は未設定）。許可は既存の操作署名とは別domain。操作・grant・予約・manifest・実行先・段階・停止世代とfence digest・raw command digest・期限を結び付ける。許可の再署名によるslot再試行は禁止。予約の committed 読取が一致した場合にのみ branded writeを構成する。closureは過去の許可署名を歴史証拠として検証し、別の現在有効なcontrol署名を必要とする。closureを作成することは再実行許可ではない。実行済みか未実行かを判定するのはDBの同一slotロックである。

## 3. 物理SQL
生成元 `destination-fence.template.sql` と `generate-fence-sql.mjs`、両OSの生成済みSQL。旧ソースの関数body MD5、owner、NOLOGIN・membershipなし、既存遅延receipt trigger、UTF8/PG17/read committed、明示GUC、空履歴のinstall gate。両OSに新規2表: `destination_fence_event_v1`（append-only CAS履歴、revision連続、直前digest、停止/変更ref、full XID）、`destination_attempt_v1`（署名許可・予約request、exact JSONB command digest、slot、operation、先行nonexecution、terminal decision、full XID）。強制RLS、immutable row/truncate、public ACLなし。既存の承認消費正本・鍵・任命正本は変更しない。Civ側の停止行は実行先の制御証拠であってPersona側管理正本の代替ではない。

ロック順: Persona lifecycle 12400421002 → appointment (124004,21001) → `operation_receipt_v1` SHARE ROW EXCLUSIVE。Civilizationは同receipt tableの同じロック。fence進行、attempt、非実行確定、読取はその順序を固定。既存record_stageも同じreceipt tableを使用。実行と停止が同じローカル境界で直列化される設計。fence世代の進行はCAS、同TXで作ったfenceを実行許可に利用しない。停止は同じmanifest、有効化は新しいmanifest。Persona側有効化は実A pin確認を通す。Civ側の許可は独立した信頼済み発行者の署名を前提とし、Persona側の確定予約を実際に確認する発行者を次の統合で必須にする。Persona側destinationではSQL自身が確定予約のexact readを再照合する。

`record_fenced_stage_v1` はexact raw digest、reservation、署名proofの構造、slot、現fenceを照合してattemptと既存record_stageを同じTXで保存する。旧 `record_stage_v1` を呼び出す経路にも `operation_receipt_v1` の必須BEFORE INSERT triggerが働き、同TXの一致するattemptなしでは拒否する。既存record_stage本体は凍結したまま。遅延制約は孤立attempt、異なるXID、command不一致、期限・停止を拒否する。署名の真偽はNode検証境界で担当し、SQLのbyte/digest照合を暗号検証と呼ばない。所有者の直接テーブル操作・関数呼出が可能な信頼境界のため、runtimeへのgrantは一切行わない。

`close_unexecuted_stage_v1` は同じロック内で同slot receiptの不存在を確認し、署名付きclosureで永続nonexecution行を作る。遅れて同operationを書き込む経路は拒否される設計。代替操作は、確定済みの直前nonexecution・新しい復旧grant・新しいoperation・exact slot linkが必要。前の消費を自動再試行しない（consume_intentのreplacementは拒否）。局所DBの`absent`、通信不能、期限経過だけでは再送できない。局所成功はreadで別XIDから確認する。`classifyStopFences` は両OSのexact committed停止証拠がある場合に `STOP_FENCES_OBSERVED_HOLD`、一方でも不明なら `STOP_UNCONFIRMED_HOLD`。A control停止の正本照合・物理経路を統合するまでは全体停止完了を宣言しない。

## 4. 試験・GO
既存527件＋新規37件 = 564件 PASS（Node TAP、合成署名、模擬接続、静的SQL・再生成一致）。全旧ファイルSHA256不変。新規PG17本体は未実行。DDLが有効であること、SQLロックの実動作、途中commit応答消失時の復旧はAWS隔離試験を必須とする。実root・実鍵・本番Auth・UI・Git保存は未実行。

次の一括検証は、旧C fixtureが直接record_stageを呼ぶ方式を改変せず凍結し、fresh DB用統合fixtureを別パッケージにする。新規予約・fenceを最初のreceipt前に導入。以下を実証するまでruntime capabilityを有効にしない。

| AWSでの必須条件 | 期待 |
|---|---|
| 不承認install / rollback / 原本body・ACL drift | 拒否、既存基盤保持 |
| 未確定予約 / 他OS予約 / 改変raw・permit・世代 / 期限 | 拒否 |
| raw record_stage呼出・孤立attempt | receiptなし、rollback |
| 六段階・期限切れ後復旧・同時消費 | 署名・現任命・予約・receipt一致 |
| destination write先行 vs stop先行 | 前者は歴史確定、後者拒否 |
| closureと同slot writeの競合 | 排他、非実行確定後の遅延write拒否 |
| 新attemptの誤link / 前attempt未知 / 初回消費の再実行 | 拒否 |
| COMMIT応答消失・再起動・片側停止未確定 | exact別TX観測のみ、再送禁止 |
| 実行用TLS専用権限・現Auth・MFA・現在の5役任命/鍵 | すべて必須、所有者login禁止 |
| Peer DB unavailable / 復元時世代巻戻し | HOLD、独立設定の証明が必要 |

未実装: 独立した許可発行者の正本読取/署名発行経路、現Auth/5役の専用runtime認可、専用TLS書込capability、停止完了のA正本と両DBの統合判定、失われた応答のオーケストレーション、歴史import。隔離fixture、派生AWSランナー、Git永続化の一括実装はこの境界の統合後に行う。本コンポーネントは本番導入用スクリプトではない。
