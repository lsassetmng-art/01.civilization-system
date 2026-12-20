# R124-D4 R37B — 封印済み審査・承認の正常書込統合fixture設計 R1

2026-12-20 JST / RELEASE_GATE=HOLD / R30旧原本未回収。試験専用。実行権限付与やproduction composition rootではない。

## 1. 根拠・到達点

- R37O R2 AWS報告 `R22_R124_D4_R37B_REAL_SEAL_OWNER_PAIR_R2_suhopVQ7.txt` SHA256 `d48926fb724effdb566db25f98453212860cd8ff3c8b17bf8a8ee4487b0ac39b`。27–57行: R33原本、6 seal、canonical bytes、owner pair、異常拒否、再起動同一根拠 PASS。58–77行: clone削除、原本/サービス/runtime/RPM保護、exit 0。正式承認・本番Auth未実施。R1の実際に落ちたassertは旧ログでは確定不能だが、直列化不一致訂正後の統合はPASS。
- R37O R2設計 SHA256 `5068d2fac2f5631a919dbbaac2cba92ab7df367c66ea35b4dce7938abd415fbf`。実コード `owner-bridge.mjs` SHA256 `93913fbed41bf3ce7ca49dd4156c8129a71e10277991b57a3d9a0e11da983366` は5個のephemeral鍵で観測pairを発行・検証するが、戻り値は根拠とdigestだけ。cloneも削除されるため、成功ログを承認入力にできない。
- R37B Authority V2実コード `sealed-authority-service.mjs` SHA256 `8db54165a4695dc39d66398aa598d1c17001d99888dff82830c6a51a991b98c7`。審査のcommit・承認側の保存済み審査再読・独立者binding照合を実装済み。PG17専用port R2はSQL/TLS/ACL 12件PASS、正常書込未実施。
- R36 archive `R124_D4_R37_SOURCE_20261219_152046.tar.gz` 内 `R124_D4_R36_APPLIED_REVIEW_AUTHORITY.sh` の `appointment-real.test.mjs` と `adapt-fixture.cjs`（1248–1279、1860–1867行）を確認。R31正規任命の直後にR36試験を呼び、続けて2役の任命を失効させる。旧試験の最終状態では有効任命によるR37B正常書込はできない。

## 2. 今回の正式な試験部品

新規 `growth-applied-delivery-sealed-write-fixture-v1`。R37O R2の固定owner bridgeを派生し、元の検証・異常拒否・90秒期限を保持。試験専用deploymentを変更。鍵は5系統独立のephemeral鍵、private keyを戻さない。1 roundでreview/approval各1回だけ署名できるclosureとし、レビュー・承認の署名bodyは固定済みBCバイト契約を利用する。review/approval actorと任命は外部の信頼済み隔離runnerが用意する。両者の独立性を要求し、4つのportインスタンスを共有しない。

`run-write-fixture.mjs` は同じroundで (1) owner bytes検証 (2) 審査署名とAuthority V2審査サービス (3) commit後の独立正本read・8項目完全一致 (4) 確定receiptから承認署名とAuthority V2承認サービス (5) commit後の独立正本read・7項目完全一致 (6) review正本再読を行う。実際のAuthority V2とBCを呼び出す。書込口・読取口・Auth verifierは呼出元が注入し、本部品にDSN/秘密/SQL/アプリ入口を持たせない。正本readは書込応答のコピーで代用してはならない。commit応答不明・正本read不一致・失効等では後段を停止し、自動再試行しない。新しいroundを無条件再試行の手段に使わない。署名・読取成功も解除/消費/配送/日次確定を許可しない。

## 3. 次のAWS統合試験の固定条件

R37P R2の成功済み回帰を変更せず、正常書込専用の新しい隔離runnerを設ける。R31正規prepare/executeで作成した有効な審査者B・承認者Aを使用し、旧試験の失効処理前に試験するか、新しいfixtureで両任命を発行する。ownerによる任命直書き、失効回避、古い期限延長、既存試験のcount/digest guardの緩和は禁止。既存R36/R37PのSQL原本・role gates・ACL、HTTPS Auth verifier fixture、4専用TLSを使用。先に合成owner bytesで正常書込を実証し、実日seal bytesは別の新しいR37O cloneの独立owner readで得る。cloneを跨ぐ場合はprivate一時領域の厳格な所有者・権限・SHA256・削除検証、署名/秘密/認証tokenの公開ログやGit保存禁止を条件とする。可能なら同一AWS隔離オーケストレーション内で実施する。owner読取は正本の8/7フィールドを取得。確定後の全バイト、再起動、失効/別人性/重複/rollback/commit不明、旧行・旧ACL・業務正本保護まで確認。実Auth、本番鍵、物理DB分離、AWS UIは別判定。

R37Cは消費実行者・復旧実行者の任命/操作権限が未承認。R37CのDDL・書込roleは本書では追加しない。正常日確定回帰は2026-12-21 09:00 JST以降。R37A/R37OのPASSは維持する。

## 4. 検証・永続保存

新規fixture4ファイルのみ。既存BC7、Authority V2 3、R37O R2 8ファイルを固定照合（ローカル・リモート）。既存R37O R2設計の実remote hash確認。単体試験はBC52、Authority V2 37、owner bridge12、新規fixture15、合計116。新規15件は生成署名と合成owner bytes・模擬DB/Auth/正本readerで試験する。実PG17正常書込/実日sealとの書込接続は今回実行しない。新規設計書とコードを既存の限定Git保存gateで永続化する。既存原本や作業を上書きしない。

### 新規実装SHA256
```text
3ac430b5f81d031e9c9a7de27a5e643e13f2d7a79613aef7b30d98a1030d2258  README.md
b1f78e42262552d92c4fcedc73d1510f7ae8f0b3f10a68ebacc37966d94a45fb  owner-write-fixture.mjs
c36a3eceebdb285a0bd1960ea718c4932695ec7f1c7fc28c7c617114453b1d6c  run-write-fixture.mjs
1f311550abb671331f32e8f12ffc93447ad30d7ec5a1218e0ecf55dd6856a0c1  run-write-fixture.test.mjs
```
