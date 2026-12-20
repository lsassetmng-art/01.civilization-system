# R124-D4 R37W — 封印済み審査・承認正常書込 PG17隔離統合 R2

2026-12-20 JST / RELEASE_GATE=HOLD / R30旧原本未回収。試験専用、実行権限付与・本番composition rootではない。

## 1. 確定根拠と対象

- R37W fixture設計 0601255、Git `60a003ef06e45c67cf3aff84e79014ad5ab4dfae`、SHA256 `8b9a505525fe2cdc6bcc99403a7caaf9ff7b51134508259f981415675a8ffd9e`。実装 `6a9bdf1442ea440bcfbdcb685445c774c6ce41ce`。Termuxログ: 52+37+12+15=116 PASS、4ファイル保存、正のPG17書込未実施。
- R37P R2設計 0601250、Git `8740b3cb18c8293911890d3243b2e8e22b484d8d`、SHA256 `993e48cb0b89ffdf1d7f19b7a90da51542fb684c80441028b3a58b81678d9eee`。既存R37P R2のAWS SQL/TLS/ACL 12件、保存DB11件、旧証拠・ACL・restart・cleanup PASS。訂正版writer SQLを使う。
- R36固定runner `f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9` から固定storage runner `b6d2296567c7c72442cc6b2aa0dade5ac411c69f3ebc8338eb0913d831982240`、R37P R2 runner `98600aec1efb3f43270e293063bcbd976e0f16f90bdcc509f2d606e0c8d0583a` を既存のderiveで再生成。R31 appointment-real.test.mjs `2685858da6504315267b902949a3102ebcfa6b5ae31bb1446236aca8828c1843` の正規署名・prepare/execute・既存履歴確認までを独立派生。旧試験では後続で審査/承認任命を失効させ、Bのbindingを失効させるため、同じ終了状態では正常書込不能。

## 2. 独立clone方式（今回の設計判断）

既存R37P R2を上書きせず、初期化・R31/R36 install・専用login準備後、従来TLS回帰の開始前に停止済みdisposable PG17クラスタを一時コピーする。稼働PGは一つのみ。元のクラスタは同じwork領域内の別名で停止・保全し、cloneのみを同一socket/loopback設定で起動。PG17.11、data_directory、所有経路、symlink不存在、空き容量、元ファイル全SHA256を検査。clone上で既存owner-gated storage SQLとprivate SQL3本、4専用TLS loginを導入する。元のクラスタ・R28/R33凍結DB・productionには接続しない。

cloneではR31の既存最初の3試験を正規手続で実行して有効なB審査/A承認任命2件を発行する。元のHTTPS fixture server、固定Auth verifier、実PG17 session/appointment/binding照合、独立4 TLS port、Authority V2、R37W runIsolatedSealedWriteFixtureを利用。owner正本読取はfixture専用superuser socketでcommit後に別接続から実施する。実運用owner read権限を追加しない。合成owner bytesは既存R37W unit fixtureから生成する。各negativeは新規合成roundであり、同一commit不明roundの再実行ではない。

## 3. 検証と判定

1. 有効任命: R31署名・prepare/execute 3件、両任命lookup・履歴・独立者確認。
2. MFA不足の審査拒否、確定行0件維持。
3. 実TLSのINSERT後recheck障害注入、明示rollback完了、両確定行0件維持。
4. 正常審査と正常承認の各commit、8/7項目正本一致、審査参照・receipt一致、確定行1+1、保護業務データ不変。
5. 再起動後の全行digest一致。clone停止・削除。停止中に元のクラスタ全ファイルmanifestを再生成して完全一致確認し復元。新規role不存在・新規行0件確認。
6. 復元された元の試験DBで従来R36、R37B、R37P R2全回帰・件数・digest・ACL判定を変更せず実行。元の外側cleanup・既存3サービス/RPM/runtime保護判定を維持。失敗時は元のrunnerのdisposable work/cluster cleanupに委ね、shutdown未確認時は削除しない。

必須新規marker: `R37W_APPOINTMENTS_ACTIVE=PASS`、`R37W_POSITIVE_TLS_PASS=4`（MFA拒否、INSERT rollback、正常審査承認、owner読取と保護状態の4確認）、`R37W_POSITIVE_RESTART_EXACT=PASS`、`R37W_ORIGINAL_FIXTURE_RESTORED=PASS`。旧判定を含むSSM envelope/exit 0を要求。成功名は `PASS_R37W_PG17_SYNTHETIC_AUTHORIZED_WRITE_AND_REGRESSION` とし、実日seal書込やproduction承認と区別する。

## 4. 永続保存・配布前検証

新規試験コード4ファイル。既存31ファイルをSHA256固定し、ローカル/remote完全一致を要求。既存R37WとR37P R2設計remote hash照合。正規化・署名・サービス・DB adapterの既存単体試験（52+37+15+13=117）、派生runnerの構文・既存自己試験を実行。実PG17はAWS隔離試験でのみ判定。設計と4ファイルを限定Git保存してからAWSへ送る。失敗時は結果レポートから診断し、AWS認証・SSM応答不明のみ既存のreceiptによる--resumeを使用する。正常終了済み試験の無条件再実行は禁止。

## 5. R1障害記録・恒久修正

R1 Termux実行は4/31原本、SQL本体5、単体117、派生runner自己試験PASS後、`RESULT=HOLD:PRIVATE_PORT_DESIGN_HASH` で停止。設計・実装の新規保存とAWS送信前の停止。DB rollback不要。原因は参照設計SHA256の転記欠落（61文字、誤値 `993e48cb0b89ffdf1d7f19b7a90da51542fb684c41028b3a58b81678d9eee`）。

参照設計2本の実原本を内包し、64桁形式と実バイトを事前照合。実行時・自己試験とも同じ関数で、既知commitの祖先関係、参照元commitおよび取得済みremote tipの100644 blobとSHA256を確認。自己試験は旧pin・64桁不一致・remote tipでの改変を拒否する。新規試験コード4ファイル、派生runner、SQL、AWS判定はR1と同一。設計書R2、コードpackage v1維持。PG17実動作は未検証。

## 6. 非対象・残課題

実日seal owner bytesからの正常書込は別工程（R37O cloneの実バイトと任命を安全に接続する必要がある）。実Auth、本番署名鍵、物理DB分離、消費・復旧権限、R37C DB、正常日確定回帰、AWS UIは未完了。本試験の正常書込は合成証拠と隔離HTTPS Auth fixtureに限定。本番承認、隔離解除、配送再開、日次確定、成長再適用を許可しない。

### 新規実装SHA256

```text
08c4c6917f66287d67710dc2ef4b4df79c289d7cb792eaf6c3563245df7ed2d1  README.md
8bd060bbfd2e1545d3232cea1fd7c2658761f5e6ab59176042eb0e2ddd47a51b  derive-positive-runner.cjs
28e5cac6a747c7068b300a5c49377077224563fef3b9b4384f5365d95b2751a5  positive-write.mjs
65754477545e1d63d52e786a8939f6735a2867b8a791b4a9cff72a7b10c9a281  run-positive-clone.sh
```
