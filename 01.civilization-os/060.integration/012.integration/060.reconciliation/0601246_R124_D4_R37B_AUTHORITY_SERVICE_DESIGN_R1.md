# R124-D4 R37B — 封印済み審査・承認のトランザクション統括 詳細設計 R1

2026-12-20 JST。R37BC R1/R2、R37B storage migration R1の追加工程。旧R30原本は未回収。RELEASE_GATE=HOLD。新規サービス契約の詳細化であり、復旧権限や承認消費権限は追加しない。

## 1. 確定根拠と範囲

R37BC独立7ファイルのremote commit `c0bad8b8b653d298e768cfcc2d69d3b7dd72340a`。保存設計R2 `17053875b18d64108b4fb5ed7fdbf8b81e5a5560`。R37B storage migration設計 SHA256 `16201a8c4b2253a6495c27d635e1d56f518a5c7735846bc70c51f5554e3ac723`、SQL SHA256 `7a59027c2ddd05d9d9fdfd0f4525361e0756543f80163acff964e2331147b2b3`。既存R36の固定原本内 `review-write-service.mjs` と `review-write-pg.mjs` の順序/終了状態およびR31/R37BC署名検証を再利用する。既存テーブル・SQL・R36未封印サービス・凍結原本を変更しない。

利用者が貼付した2026-12-20 R37B AWS結果: R36 TLS 8、未承認install拒否、migration rollback、旧行ACL、storage fixture 11、restart exact storage、cluster cleanup、dev services restored、RPM baseline、R23 verdict PASS、`PASS_R37B_PG17_SEALED_STORAGE_SYNTHETIC_ONLY`。元報告 `R22_R124_D4_R37B_SEALED_STORAGE_5gjv2qcM.txt` 全文は未提供であり、ここでは貼付済みの結果だけを記録する。実seal/実Auth/専用portの成功を意味しない。

## 2. サービス責任と入力

独立package `00.civilization-deployment/civilization-event-worker/growth-applied-delivery-sealed-authority-v1`。既存 `growth-applied-delivery-sealed-contract-v1` のモジュールを直接importし、二重実装しない。審査と承認を別factoryとし、信頼済み設定のoperation別persona/civilization portおよびAuth検証器だけを受ける。factoryはまだ既存アプリから呼ばない。role/鍵管理、JWT/JWKS、実session/任命、TLS接続、SQL、fresh owner observationの取得はport/ownerの責任。テスト用portを本番に登録しない。

review入力は pair, selector, review, accessToken, handoffRef。approval入力は approval, accessToken, handoffRef のみ。caller-supplied storedReview/receipt/claimsの追加は禁止。署名されたapproval内のreview_receipt_sha256は既存R31項目だが、期待値は正本から取得した審査行によって確定する。accessor/Proxy/余分fieldを拒否。署名検証後の正規バイトからimmutable snapshotを構成し、await後にcallerから再取得しない。approvalはEd25519署名とversion/deployment/基本fieldをDB開始前に検証し、完全なR31/R37BC検証は保存済み審査取得後に行う。

## 3. 信頼済みport契約（新規詳細設計。今回SQL/接続は未実装）

審査・承認は別の専用login/role/TLSと別のCivilization subject portで配線する。service factoryだけではrole分離を証明しない。各beginはREAD COMMITTED・固定DB/role・TLS検証を強制。Persona→Civilizationの順序、R31任命ロック(124004,21001)、本人binding lockを維持。審査側の承認権限、承認側の審査登録権限、旧R36権限からの昇格は禁止。DB adapterはprivate SQLだけを呼び、直接テーブル権限を持たない。サービスへportを渡すのは信頼済みcomposition rootのみ。

- authVerifier.verifyAccessToken(token): 検証済みPersona claim object。JWT署名/issuer/audience/exp、実session確認を別途強制。service側でaal2, sub, session_idおよびJSONサイズ4096以下を再確認。callerのclaimsを受けない。
- personaDb.begin(): operation-specific transaction。approval側 loadReview(review_id) は正本rowをロック付きで取得し、既存sealed-record.mjsの8項目のhex/ID recordとして返す。任意のJSONを正本として受けない。approval行は同一TX内で書き込む。
- check(record, claimsJSON): 現任命・本人・期限・seal版・operation・正本を検証。返値 `{actor_appointment_id, reviewer_appointment_id}`。reviewer_appointment_idはreview時null、approval時は保存済みreviewの任命が現在有効であることをDB側で確認して返す。後者は今回の明示的なfail-closed詳細判断であり、R30旧文言を復元したものではない。
- civilizationDb.begin().subject(handoffRef,bodyJSON): 現在のCivilization session/binding/Persona subjectをロック付きで確認してbinding_idを返す。承認時の審査者側bindingの有効性も別途private portの追加設計と試験で確定する。
- record(record, claimsJSON): 事前確認をSQL側でも強制し、R35 v2 trigger下の正本に1行だけ追記。reviewはreview_receipt_sha256、approvalはapproval signed_sha256を返す。
- recheck(record, claimsJSON): 現任命再確認、同一TXで保存された全バイトの再照合を行い、checkと同じ2IDにrecord_digestを加えた値を返す。
- commit(): DBのCOMMIT確定応答を検証してからresolveする。応答不明はrejectし、自動再送しない。rollback()/close(): トランザクション終了と接続破棄。read-onlyのCivilization subject TXはcommitしない。

## 4. 実装済みサービス順序

入力・署名事前検証→Auth1→期限再照合→Persona begin→(approvalのみlocked review読み取り・全署名/証拠照合)→現任命check→Civilization begin/subject→期限・署名再照合→record→Auth2→期限・署名再照合→(approvalのみlocked review再取得・全項目一致)→recheckと記録digest一致→Civilization subject再照合→最終期限・署名再照合→Persona commit→Civilization rollback/close。審査と承認で結果の型を分離し、全4flag false。commit不明は `R37_AUTHORITY_COMMIT_OUTCOME_UNKNOWN`、commit前失敗はrollbackし、rollback応答不明を `R37_AUTHORITY_ROLLBACK_UNCONFIRMED` と分離。その他 `R37_AUTHORITY_DENIED`。確認済みcommitはcleanup失敗で未commit扱いにしない。例外にtoken/claim/署名データを出さない。serviceは再試行ループを持たない。別呼び出しの重複/不明結果解決はDB一意性とread-only正本確認が必須で、今回実装していない。

## 5. 検証・永続保存

新規3ファイルのみ。生成Ed25519署名と模擬Auth/DB portを使う単体試験32件。順序、改変、getter、MFA、任命、本人、write/recheck digest、保存済みreviewの再読、審査者任命不一致、rollback不明、commit不明、cleanupを検証する。旧52件も再実行する。実日seal/実Auth/PG17 port/TLS・権限・同時実行・障害注入の統合試験は別途。保存済みBC7ファイルとstorage5ファイルをlocal/remote SHA256照合し、storage設計原本のremote SHA256照合後、設計書を先に既存reconciliationフォルダに採番・保存。独立index・通常pushで3ファイルだけ追加し、remote bytesを照合してlocalへ排他的に保存。既存HEAD/index/worktreeを維持し、衝突時はHOLD。旧R30原本の欠落、復旧任命・期限切れ後の継続、承認消費DB、実日seal、正常日確定、物理分離、実Auth、AWS UIは未完了。

固定実装原本 SHA256:
```
00edfd17ac0cb5c5ef0792b4ca5d262e39d15014aa19c0951bf1955f0e889a4b  README.md
2b87e8227b60d46a5f97932820f02f2b76c0e6c92f7600eb5c3e5bf835bcb09d  sealed-authority-service.mjs
b0770a09afb3047e2fc1ff2cc7be57b6b65bbe61a4dcd2504d247be6ff1d2475  sealed-authority-service.test.mjs
```
