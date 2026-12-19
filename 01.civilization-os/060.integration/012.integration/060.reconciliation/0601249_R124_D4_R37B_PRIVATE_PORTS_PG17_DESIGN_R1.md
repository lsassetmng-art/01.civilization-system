# R124-D4 R37B — private ports AWS PG17隔離実証設計 R1

2026-12-20 JST。RELEASE_GATE=HOLD。前提設計0601248（commit b72718782fa85c790d6b6e1c527fec63d259c879、SHA256 77205a976291648b8bd140c30a3ac41622579d8e037fc356a125d03dc81aa92c）および実装commit 75798ce8a776876647d79b73b46fb4f57e359e81。R30旧原本未回収を維持する。

## 1. 責任範囲と固定原本
R37B storage migration R1の既存導出器をそのまま再利用し、R36原本 SHA256 f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9 と既存BC7ファイル、storage5ファイルから旧runner SHA256 b6d2296567c7c72442cc6b2aa0dade5ac411c69f3ebc8338eb0913d831982240 を再生成する。private ports v1の6ファイルのローカル・リモートハッシュを確認する。固定SQL、既存契約、既存runner、既存アプリは上書きしない。新runnerは旧storage fixtureの完了後にのみ試験を追加する。既存R36とR37B storageの成功markerを維持し、新markerをSSM署名相当の結果照合（ハッシュ・対象・終了コード・明示marker）に追加する。AWS IAM・RPM変更なし、既存隔離ランタイムを再利用。

## 2. 導入・rollback・TLS試験
PG17.11 disposable clusterのdata_directory、loopback、バージョンを確認後、4専用NOLOGINロールを作成。明示install flagなし拒否、同一SQLの最終COMMITだけをROLLBACKにした導入試験、新規関数不在・既存正本不変の照合後、正式SQL3本をowner別に導入する。失敗時は隔離cluster全体を停止・破棄する。既存DBには接続しない。fixture専用4LOGINを単一membership、INHERIT FALSE / SET TRUEで作成し、pg_hbaをloopback hostssl限定とする。TLS証明書検証を有効にした既存固定pg adapterで次の12件を実行する。

1. 承認専用portの封印済み審査8項目完全一致取得。先行storage fixtureの実時刻で有効な署名済みrowを使用。期限切れ時はHOLDとし、時計変更・期限延長・skipによる成功扱いは禁止。
2. 未封印審査取得拒否。
3. 未存在審査取得拒否。
4. 4専用TLS portの接続・role・提供capability照合。
5. 審査MFAなし拒否。
6. 承認MFAなし拒否。
7. 不正Authの直接書込入口拒否。
8. 承認専用の有効binding照合（fixtureの既存有効主体）。
9. 失効済みbinding照合拒否。
10. 両Civilization主体入口の不正要求拒否。
11. 4専用roleの他operation権限、正本直接読取、ownerへの昇格拒否。
12. 誤った専用loginによるadapter接続拒否。

本試験は正本の実時刻・実TLS・実SQLの検証であり、実日sealや実Persona Authを使用した人間の承認成功試験ではない。既存R31 fixtureが試験中に任命を失効させるため、今回は権限を持つ新規審査/承認の正常書込、任命失効競合、commit不明時のDB回復を試験しない。別ゲートで有効な実任命・署名・Authと統合する。旧テーブルのrow・ACL・RLS・制約・trigger・関数および既存証拠digestを前後比較。新関数・schema ACL・membershipのdigestを再起動前後比較。R28/R33凍結原本未アクセス、実装の本番配線なし、AWS UI未実施。

## 3. 永続保存・実行ゲート
正式設計書をreconciliationの既存命名規則で保存し、独立試験package growth-applied-delivery-sealed-private-ports-integration-v1 の4ファイルのみGit保存する。既存worktree/index/HEADを保持。既存byte契約・storage・private portsの固定ローカル/リモート原本を照合し、リモート祖先関係・番号・ファイル競合を検査。設計と試験コードの保存後にAWSへ送信する。SSM結果不明時は既存receiptを保持し、自動再送なし。--resumeは既存receiptを照合し再取得する。失敗時はAWSの隔離cluster cleanupと既存サービス・RPMの状態を報告で確認する。保存済み設計/試験ソースは試験失敗時も監査記録として保持し、本番導入を許可しない。

## 4. GO条件
R37P_INSTALL_ROLLBACK_PASS=3、R37P_PRIVATE_TLS_PASS=12、R37P_RESTART_EXACT=PASS、R37P_OLD_EVIDENCE_ACL=PASS、および既存全marker・SSM結果照合PASS。新規SQL・実TLS試験は作成時点では未実証。R37Aの実日seal、R37Bの実Auth・正常書込、R37C承認消費DB、物理DB分離・障害復旧、AWS UIは独立未完了ゲート。
