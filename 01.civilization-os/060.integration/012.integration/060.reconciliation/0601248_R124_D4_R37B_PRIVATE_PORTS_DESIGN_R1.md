# R124-D4 R37B — 封印済み審査・承認 private DB port 詳細設計 R1

2026-12-20 JST。RELEASE_GATE=HOLD。旧R30原本未回収。確定済み0601247設計 (`af4e486420ed269a352d241b73c9fe26b941c63f`) と authority v2 package (`28f36fd59d61382ea50f4e3389fd0e04fd8aa480`) の接続契約を具体化する。R31/R35/R36及びR37B storage migration v2は変更しない。R37Aの実日seal、R37C消費・復旧契約は別ゲート。

## 1. 実コード根拠
R36固定原本 SHA256 `f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9` 内の `persona-review-authority.sql`, `civ-review-authority.sql`, `review-write.sql`, `review-write-pg.mjs`, R31 `persona-applied-appointment.sql`, `civ-applied-appointment.sql` を照合した。R37B保存移行SQL SHA256 `7a59027c2ddd05d9d9fdfd0f4525361e0756543f80163acff964e2331147b2b3` のv2 triggerを固定し、R35 decoder、R31 appointment lookup、Persona session verifier、Civilization handoff/binding helperは実関数本体の既存MD5 pinを維持。既存関数やテーブルの上書きなし。

## 2. 所有者別の移行
| SQL | 実行owner | 明示install flag |
|---|---|---|
| persona-sealed-authority.sql | persona_admin_storage_owner_v1 | persona_admin.sealed_authority_install_approved=yes |
| civ-sealed-authority.sql | civilization_auth_owner | civilization.sealed_authority_install_approved=yes |
| sealed-write.sql | persona_applied_delivery_storage_owner_v1 | persona_admin.sealed_write_install_approved=yes |

各SQLは独立したDDL transaction、install gate、PUBLIC EXECUTE revoke、ACL検査を持つ。owner以外の既存ロールには権限を追加しない（storage ownerへ新しいauthority bridgeのEXECUTEを付与する）。審査・承認専用NOLOGINロールを各DBで準備し、権限分離を検証する。`r37b_sealed_review_writer_v1`, `r37b_sealed_approval_writer_v1`, `r37b_civ_sealed_review_v1`, `r37b_civ_sealed_approval_v1`。4ロールはNOLOGIN/NOINHERIT/NOSUPERUSER/NOCREATEDB/NOCREATEROLE/NOREPLICATION/NOBYPASSRLS、導入前はmembershipなし。各専用loginの作成・membershipはこのpackageのSQLに含めない。実行は隔離fixtureのみ別runnerで行う。本番配線やロール付与は許可しない。3 SQL間の分散原子性はないため、隔離導入失敗時はcluster全体を破棄し、既存原本・サービス不変を確認する。

## 3. PersonaOS側
R31の現任命 lookup と integration.private_verify_persona_session_v1 を固定して再利用。現在の署名期限、aal2、sub、session_id、任命ID一致を検査する。承認時の審査者情報は呼出側から受け取らず、R35正本の封印済み審査rowから取得して現任命を照合する。先にR31共通advisory xact lock (124004,21001) を取得する。review rowは追記専用・変更禁止であるため、row更新権限を追加するSELECT FOR UPDATEは行わない。advisory xact lockとSELECTのAccessShareLock、既存immutable trigger/RLS、後段の全バイト再読で一貫性を保つ。これは0601247のlocked readを具体化する設計判断であり、AWSでロック競合・DDL/RLS driftを検証する。承認側だけに8項目の封印済みreview取得口を付与。check/record/recheckはoperation別固定関数、再確認はcanonical/signature/両観測/ seal bytes/ receiptまたはapproval digestを正本照合する。旧R36未封印ロールとは分離し、review/approvalの二重登録は既存一意制約で拒否する。隔離解除、消費、配送、成長、日次確定の権限はない。

## 4. CivilizationOS側
既存R36 handoff subject helperとR31のtarget binding lock方式を再利用。review/approval別の主体入口は現在のsession/bindingを照合する。approval専用reviewerSubjectは保存済み審査のbinding/civilization/persona userをaccount行のFOR NO KEY UPDATEでロックして、active accountとbinding未失効を確認する。審査時の古いhandoff/tokenを再要求しない。Persona→Civilizationのロック順序を維持。Civilization TXはrollbackで終える。

## 5. TLS adapter と信頼境界
4つの固定kindのみ。既存locked node-postgres Clientを信頼済みcomposition rootから渡す。DSN/環境変数fallback禁止、明示CA、TLS証明書検証、database/session_user/SSL確認、専用loginの単一membership・専用NOLOGIN role属性の確認、READ COMMITTED・固定SET LOCAL ROLE・固定SQL・パラメータbinding・timeoutを使用する。approvalにしかloadReview/reviewerSubjectを持たせない。Civilization portにはcommit/writeが存在しない。commit応答がCOMMITでない場合は失敗としてservice側HOLD。自動再送なし。SQLは一般公開の認証APIではなく、既存R36と同じく署名・JWTの検証済みデータを受ける専用service trust boundaryである。SQL単独でEd25519/JWTの署名検証はしない。専用DB loginを一般ユーザー・外部API・他サービスへ渡してはならない。実Auth検証器と鍵の配線、loginの実権限/ネットワーク制限は未実装・未実証の別ゲート。

## 6. 試験と永続保存
既存BC52・authority v2 37件、新規PG adapterの模擬Client13件を一括実行する。SQLの実PG17構文/owner gates/ACL/旧行とtriggerの不変性/rollback/実TLS/実Auth/同時実行/失効は未検証。AWS isolated runnerの作成・実行を次のGO条件とする。SQLの実行・ログイン作成は本スクリプトには含めない。R37Aの実日seal試験を優先できるよう、今回AWS資源は使わない。独立設計書を正式reconciliationフォルダへ保存し、既存18ファイル(BC7/storage5/authority v1 3/v2 3)をローカル・リモート照合後、新規package6ファイルのみをisolated indexでGit保存する。HEAD/index/worktreeの既存作業を保持、競合時HOLD。R30の旧原本不足を維持する。

## 7. 固定実装ハッシュ
```text
d0038a44230f0bea1953e228dbf407acd38d07a37617abb315ef22dda01a399d  README.md
a83d13615f2d0189a7a12342f8f4146cfd131f1da2f3731dcb875d523c5e4037  persona-sealed-authority.sql
c266868856d98a9a251877f9a2fa0ba9df3ee5eb0512ebd5dd29ccbd70149917  civ-sealed-authority.sql
ef00fca901dbd9781d173dab15e9259a7f4f2c37825bfbd20630e5501fc84723  sealed-write.sql
15a313919b2449ced8f067d979bf82830145748001fa24629c993782cfda73a7  sealed-authority-pg.mjs
3c5a604d892f13ed7d872f0b4aa39c0c9c83753f31d2873cab406885bb1a78fa  sealed-authority-pg.test.mjs
```
