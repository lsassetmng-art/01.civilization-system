# DESIGN PERSISTENCE GATE

status: canonical
scope: global
component: design-persistence-gate
owner: Boss
prepared_by: ChatGPT

## PURPOSE
All Civilization System development shall preserve design and verification evidence as part of the normal completion gate. This supplements 0100001_DESIGN_DOCUMENT_STANDARD and the existing versioning, naming, directory and Git rules; it does not change ownership or runtime contracts.

## RULE
- Before implementation, write or revise the design in the responsible OS's canonical design layer, or the shared rules layer for global rules. Use the existing directory and naming standards. Record owner, scope, revision, status, dependencies, responsibility boundary and acceptance criteria. A cross-OS contract has one owning document and references from other OSs; do not duplicate canonical truth.
- Save design changes at each decision, not only at release. Record source SHA256 and approval status. A recovered, proposed or unapproved contract must not be marked canonical/approved solely because it has been saved. Preserve the original and append a new revision for changes. Distinguish implementation notes, source snapshots, reports and design from one another. Keep technical notes and evidence in the appropriate existing meta/operations area; download files are not durable storage.
- Every change shall have a trace from design revision/hash to implementation revision/hash, verification evidence and unresolved gates. An absent original is explicitly recorded; reconstruction is not evidence of original approval. Save the actual test result, including failures, rollback and scope. Never equate isolated, synthetic or unit PASS with production or UI verification.
- Commit only the intended design/evidence changes to the established design repository; use its approved branch and remote. Verify the committed bytes and remote revision. Do not force push, include unrelated modifications, or change credentials. If remote confirmation is unavailable, retain the local commit and mark persistence incomplete. Do not overwrite conflicting files; stop and resolve via a new approved revision. If a pre-commit save fails, restore only files/index entries created by that operation.
- Prior to implementation, require DESIGN_SAVED and DESIGN_SHA256 and approval of the required design. Before declaring the engineering stage complete, require DESIGN_TRACEABILITY and DESIGN_GIT_PERSISTED as well. All gates are evidence-based; missing original/approval/remote verification remains HOLD. Existing release/security/UI gates remain independently binding.

## FINAL RULE
DESIGN_SAVED=PASS; DESIGN_SHA256=PASS; DESIGN_TRACEABILITY=PASS; DESIGN_GIT_PERSISTED=PASS are required completion evidence. A rule document alone is not CI enforcement. Each OS's workflow must apply the gate, and any future automated enforcement must preserve its existing repository and authority boundaries.
