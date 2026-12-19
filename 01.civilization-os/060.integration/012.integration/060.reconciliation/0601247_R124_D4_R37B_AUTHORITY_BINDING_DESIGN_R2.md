# R124-D4 R37B — 承認時の審査者binding再照合 詳細設計 R2

2026-12-20 JST。R1（0601246, bcfb31aa83c6284cae13751a9e68022ec460c86f）を補足し、v1の実装（0a19e0b9e6558f1785242c53b0126cc1bd7bacb2）を保持する。R30旧原本未回収。RELEASE_GATE=HOLD。

## 1. 根拠と修正
R1のport契約は承認者の subject(ref,bodyJSON) を前後確認するが、既存審査者の binding を照合する操作を持たない。R1設計3節では別途確定としている。R36 の civ-review-authority.sql は seal=null かつ審査 operation に限定され、封印済み承認には転用できない。R31 civ-applied-appointment.sql の既存 account/identity_binding/revocation 照合・account 行ロックの境界を維持する。

## 2. v2 service
承認時のみ、正本の8項目の保存済み審査レコードから署名検証済み canonical body を得る。callerから審査者ID・binding・審査行を受け取らない。既存のPersona側任命照合に加え、Civilization側の同じTXで subject(承認者) の直後に reviewerSubject(審査者body JSON) を呼ぶ。書込前と最終recheck後の2回。期待値は署名された審査の actor_binding_id。欠落、例外、不一致はcommit前失敗としてrollbackし、未知結果を再試行しない。審査処理に承認用portを要求しない。既存の期限・署名・保存済み行再読・承認者独立性・HOLD flagsは維持。

## 3. 次のDB/Auth実装条件
reviewerSubject は専用承認login/roleの固定private SQLを呼ぶ。同一Civilization TX内で、審査者の binding_id/civilization_id/persona_user_id の完全一致、active account、binding未失効を owner ロックと共に確認する。承認者と審査者の別人性は既存署名契約で照合。審査時のMFAは審査記録時の検証責任、承認時のMFAは承認者の実session検証責任。審査者の旧handoff tokenを承認時に要求・保存しない。審査者の過去sessionを現在有効と偽装しない。新規SQLはR31/R36 owner、既存lock順序、権限分離と整合させる。DB portは未実装であり、新権限は付与しない。v1は履歴保持用で新規承認のcomposition rootに登録しない。

## 4. 永続保存と試験
既存BC7・storage5・authority v1 3ファイルのローカル/リモート固定ハッシュを照合。v2独立package 3ファイルと本書だけを追加し、既存HEAD/index/worktree・R28/R33を維持。新規v2単体37件、既存BC52件を検証。旧R1単体32件は前回PASS（このスクリプトでは再実行しない）。新規5件は初回/再確認のbinding不一致、例外、port欠落、審査専用portでの互換性。実Auth/PG17/実日seal/消費DB/物理分離/UIは未実証。

## 5. 固定ハッシュ
```
936d744833ff72ccca86b2f20c5a36f6427949854f195443e951dcf952352bc4  README.md
8db54165a4695dc39d66398aa598d1c17001d99888dff82830c6a51a991b98c7  sealed-authority-service.mjs
b21035ab1eb6cae3b24d3ae736083d59d7a5488cb91c6be62689ba9bb25889c2  sealed-authority-service.test.mjs
```
