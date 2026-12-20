# R124-D4 R37B — 実日seal観測接続・隔離統合設計 R1

2026-12-20 JST / RELEASE_GATE=HOLD。R30原本未回収。R37A成功を記録し、R37Bの封印済み観測の実バイト接続だけを検証する。実審査・承認・消費の許可ではない。

## 1. 検証済み根拠
- R37A実行報告 `R22_R124_D4_R37A_SEAL_EXECUTION_SdCNIDHX.txt` SHA256 `c59f781f8e080004c86a54c9a7e2b6c88e4872cd37bdb11e255ad543893af3b7`、2026-12-20 12:35 JST、25–51行: 6 seal、独立検証、受信再観測、許可外テーブル不変、輸送未解決拒否、再起動一致、clone削除、凍結原本・サービス・RPM・runtime不変、隔離PASS。52–64行: 本番DB/Auth・正式承認・UI未実施、SSMハッシュ/判定PASS、exit 0。
- R33凍結manifest `5bfa238ffa387cb7c649f320a4d37295a31961ad87398b7c9a32da1e9cae7494`。前回seal観測digest `899de11ee88a40c2e5a3cb085ffe020b7dd38391b6631ca8e2a5211645bcddfe`、前回実行result `924e7642257005b3bf6d5bdc166391e4bf08b77ca4cc43d7d3ec14c6a78ed648` は検証履歴であり、次回の署名入力ではない。前回cloneは削除済み。seal生成時刻等が異なる新cloneのdigestに前回値を強制しない。
- 0601242 R37A設計 SHA256 `45aa2171b56c32d7a6ebe777f4fbc664a120234ede228b09d32acfea95dd5fb3`、R37Aローカルrunner SHA256 `0d8d07a1b9c20871832d040225fe818ce2a0c883c62ea7aac7c07a95708de640`、R33 source verifier SHA256 `5d78c1b9ec4089b26a8138ad9e9ef33bc6e039b17717f993a6976f2f8030fe1d`。既存R37BC 7ファイルは固定byte比較、R37B private ports PG17 R2実装 `ccdf193e154e6fe5e1c7b0b4cbbb83eb69c83737`、R37C recovery設計 `a2fb1adf6dd9516d9b88cc9334273beeef8a0087` / SHA256 `de73023179268f03fa0f3bd7bb5c5212d38b1f80469617d2c3c948d6e512d02f`、実装 `ba85e8ce432570f58b3814829781d5936eb7ee0f`。

## 2. 隔離実証構成
1. R37A成功runnerを固定ハッシュから派生。R33凍結原本・既存PG17.11 runtime・AWS認証・SSM receipt/再開・clone削除・既存サービス不変の既存契約を維持する。旧runnerは上書きしない。SSMのglobal pending lockは共有し、今回のactive識別だけを分離。既存R37Aの成功条件にR37Oの4条件を追加する。
2. R33 `verify-producer-seal.mjs` をclone内で固定SHA256照合し、既存署名/全manifest/membership検証と同じsource transactionから取得した `strict_bytes`、対象元署名観測 `JSON.stringify(original.evidence)`、確定seal観測を追加出力する。元署名観測の再直列化は既存digestと一致する場合のみ許容。異なる場合はHOLD。元のR33ファイルは変更しない。新規source verifierは読取専用、原本の検証を緩和しない。
3. 受信側は独立したREAD ONLY REPEATABLE READ SQLで正本を再読し、`(b-'observation_sha256')::text` のDB SHA256と元バイトを確認。R32凍結受信観測とも完全一致。新規round・独立Ed25519 fixture鍵を生成し、source→receiverの署名digest/有効期限/対象連鎖を構築。既存R37BC verifierで20項目、seal bytes、HOLD flagsを検証。別round・署名改変・期限切れも拒否する。これは同一cloneのfixture ownerによる統合であり、本番owner署名権限、独立実鍵保管、物理DB/owner分離は未実証。fixture鍵を保存・配布しない。
4. 同一clone再起動後、source元バイト完全一致、receiver元バイトdigest、20項目の完全一致、新規round/署名digestの相違を要求。既存R37Aの日次輸送未解決拒否・全許可外データ保護・環境保護を維持。報告には状態とdigestのみを出し、生の観測・鍵・署名はcloneから搬出しない。成功・失敗時とも既存のclone cleanupとHOLD契約を維持する。

## 3. 保存と検証
既存BC 7ファイルをローカル・リモート照合し、新規独立試験package6ファイルだけをGit保存する。新規設計書を同じ設計フォルダに永続保存する。R37A原本、旧package、既存作業を変更しない。単体11件、既存BC52件、派生runnerのBash構文・R37A認証/SSM/保存自己試験、Git保存・再実行・競合拒否を検証。R33 source派生は固定実コードから構文確認済み。新規AWS試験は未実施。

## 4. 非対象・次ゲート
今回の隔離観測は正常審査・正常承認の書込ではない。R37B正の書込はR31正規手続で新規有効任命を作り、Authority V2 + 4専用TLS + 検証済みAuth境界で別途実証する必要がある。実Auth、実鍵、物理DB分離、R37C消費/復旧権限とDDL、正常日回帰（2026-12-21 09:00 JST以降）、AWS UIは未実施。正式承認・消費・隔離解除・配送再開・日次確定を行わない。

## 5. 固定試験package SHA256

```text
abf35c7b2da5ab2636cd330219a15a743ef3c49deaf74153eb144a28e270a53b  README.md
1239c3d869a03fda38d137434fb0a95c082d3ce24f1e1f77a845877989570848  derive-runner.cjs
e1e874e8ba2e5cc6d8ac612678ccbba684c6cb4779249021659bdd941832b955  derive-source.cjs
50d3f46416db27a7a555f55e4fc15c9cdaffc9ccc3b4d92712d33fd917e283d4  observe-fixture.mjs
93913fbed41bf3ce7ca49dd4156c8129a71e10277991b57a3d9a0e11da983366  owner-bridge.mjs
0b89acd42c3a57a07717c3cf4e750a293ba8341072114e2b8b22c168e2ec774f  owner-bridge.test.mjs
```
