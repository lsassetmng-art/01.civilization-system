# R124 D4 R37D — 正常日完了証拠・独立サービス障害競合契約 R1

## AWS確認済み証拠（2026-12-28 JST）
- R3 独立サービス隔離統合成功報告 `R22_R124_D4_R37D_BUSINESS_SERVICE_PG17_R3_TX_ABORT_87hk82fV.txt` SHA256 `c69ad0da6b9cc74131bd67b50cfb6a36fa6f713fe1912e7c4c79cf7cfa26c023`。設計0601302/0601303、設計commit 0300b0fdcdea39d70d46c67335e367c456bec7cf、実装commit 6526d52f0cbecc33d0f97aaea5d53bf8c9787210（先行確認済み）。R3の8独立process、実PG17正常/復旧12段階、先行12段階および両側の旧経路実TCP切断、専用復旧読取、証拠再起動、既存3service復元PASS。全体停止・実運用root設定・本番Auth等は別判定。
- 正常日成功報告 `R22_R124_D4_R37D_NORMAL_DAY_PG17_R1_PvSNBJvK.txt` SHA256 `a93e8917eea8721ad2fd787bcffeb0ee21a3e0e95241914151c229640a266253`。最終SSM 4fd1fb8e-482f-4c8f-a108-8df1c2f59396、`FINAL_RESULT=PASS_R37D_NORMAL_DAY_PG17_ISOLATED`、`LOCAL_EXIT_CODE=0`、`R23_REMOTE_LOG_HASH=PASS`。R8の元の凍結DBを起動せず独立clone。2026-12-19部分日core不変、2026-12-20通常日、六軸および証拠のexact比較、rollback、再起動後再実行、元の31成果物・凍結元不変・clone削除・Web3service復元PASS。証拠manifest SHA256 `e294386fefe0a5b10c5e89d57aeb32922b3f93ce6ae123137c8d3f382bf8e723`。正常日単独のCPB3回帰完了。新経路の障害競合回帰および本番全体導入とは区別する。隔離AWS報告を再実行・上書き・削除しない。原本は保持する。

## 実コードの責任境界
R1 distribution SHA256 `54cb97f63f69e7a1774fdb4791187ca356244145df5587358ace9f32f782cc5d` 内の stage manifest SHA256 `7cb8c4ef553115b3ac67434a893bd51b60a3edf1830c2e1afb641a22b9b30b3e`。R3 distribution SHA256 `d0a6d98c5e07d1b36ac206840ed8c66c240a0689891b0e80bd4a5d5e7a50244a`。
- `growth-applied-delivery-package-d-service-transport-v1/coordinator.mjs` SHA256 `12d0522e9dfa036787aee7c17546988fcc289162bbdc7461709b4eaccda5deb6`。Persona先行、Civilization後続、両接続check、書込先COMMIT、残りrollback/close。書込先COMMIT応答が確定したwriteは、対向cleanup失敗でもCOMMITTED。issue/admissionでcleanup未確認ならUNKNOWN。
- R3 `role-ipc.mjs` SHA256 `2dabaa4014fc29d6a08ca1627b3194d92f32b7b812da868b70ccd59dedd25408`。同じsocket/TX上のrollback完了が厳密に確認できた場合だけ確定失敗を通知。COMMIT不明をrollback扱いしない。
- `role-db.mjs` SHA256 `b9c079a6ff755e51961ab9016653a2636ec59e9ce1fb2105868fab409f063fe3`。実DBの同一PID/XIDチェックは各操作に含まれるが、別クラスタでの最終checkと相手COMMITは単一原子的操作ではない。
- `growth-applied-delivery-package-c-permit-issuance-v1/issued-writer.mjs` SHA256 `84afee03721fdb11be4d132a2feaa2724d1fbf669e0a3f9ff94467e8d2e365b4`。永続send claim後に書込先TX、未知結果ではexact recovery照合のみ。retry_allowed/releaseは常にfalse。
- `growth-applied-delivery-package-c-destination-fence-v1/fence.mjs` SHA256 `6513992e6f35a4d7e13ee7ad7cd47867eb06dc5f112cffe2975208feefb10664`。`classifyStopFences` はdeployment/revision/manifest/change_ref一致・両owner別のブランド付きcommitted disabled fenceの時だけSTOP_FENCES_OBSERVED_HOLD。それ以外STOP_UNCONFIRMED_HOLD。いずれもrelease=false。Persona管理正本の確認も全体停止判定には別途必要。
- Persona destination fence SQL SHA256 `3a5365c81a6c081cbe5cbba55120f2423933a76478477d47d99ca10fc1ae905c`、Civilization `3ef9a6368c165e7b20f5b899fea50750f6a69f45dc53208583f916d0760260ec`。局所ロックとreceipt/attempt constraint triggerが確定時の局所停止境界を守る。対向DBロックを局所COMMITまで無条件に保証することはできない。

## 今回の試験と結果
既存実装は無変更。試験用Linux UID/GID 31401–31405、実Unix socket、実プロセスSIGKILL、固定fault barrierを使用。元R3のIPCとcoordinatorを実際にロード。DB応答は合成port、business callbackは定数で、実DB行・実署名・実TLS・業務更新を試験したものではない。fault-boundary.test.mjs 16 subcase + 親test=17 PASS。R3既存関連process 15 PASS、停止fence関連37 PASS、合計69 PASS。全930件再試験ではない。再現runner初回はumaskで別UIDがコードを読めず失敗。失敗tempは削除、fixture専用実行時umask 022と読み取り可能な固定codeを使って再実行し全69件PASS。秘密dir・鍵・DB資格情報の本番権限は変更していない。

- 最終check以前の認可拒否: ROLLED_BACK / 合成commitなし。実プロセス死亡: UNKNOWN / 合成commitなし。
- 両方向の対象COMMIT要求消失/応答消失（合成port）: UNKNOWN。合成commit記録なし/ありを区別。対象COMMIT要求は最大1、非対象commitなし。
- 最終check応答後、実対向processをSIGKILL: issueはUNKNOWNだが合成commit記録1。両OSのwriteは局所commit記録1とCOMMITTED。これは現コードの挙動を正確に記録した試験であり、全体原子化やAWS実DBの競合安全性PASSを意味しない。

## 次のAWS統合GO条件
前回R3の業務12段階と両OS回帰を維持。新たな隔離fixtureで、事前確定の操作ID・claimに対し、対向DB backend/role worker死亡を最終check前と後に確実に発生させる。試験barrierは試験専用で、本番RPCにfault操作を追加しない。書込先commitの要求消失/応答消失は実TCP/TLSを用い、別接続の確定receipt/attempt/claimを確認する。接続不明、receipt不在、片側停止では再送も全体停止完了も許可しない。局所commitが既に確定した場合は証拠を維持し、誤ったrollback判定・再送・二重成長を禁止。stop-first/write-firstの順序を両DBの局所fenceと確定証拠で検査し、全体停止は同一change_ref/manifest/revisionの両fenceとPersona管理正本の確認が必要。既存の認可失効・期限・署名受付と不明時の復旧規則を緩めない。必要に応じて独立サービスの停止制御責任境界の追加設計が必要。無条件の対向ロック保持を前提にした成功判定はしない。

失敗時は隔離DB停止・削除とWebサービス3件復元、既存原本・IAM・RPM不変を確認。AWSメモリ閾値維持。増強なし。実AWSの新規障害競合・停止完了統合判定・UI試験・本番導入は未実施。設計・試験コードと正常日成功報告のGit保存は次の統合パッケージに集約（この成果物では未保存）。主要工程13/15=86.7%、RELEASE_GATE=HOLD。
