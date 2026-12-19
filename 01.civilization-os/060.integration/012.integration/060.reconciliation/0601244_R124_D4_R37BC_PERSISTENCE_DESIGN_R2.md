# R124-D4 R37BC — 独立契約パッケージの永続保存契約 R2

2026-12-19 JST。R37BC詳細設計R1（commit `4d43c3c82d1843708a43ccfb3de7999e12fdb37e`、SHA256 `fa5c111d6dbfcfa0913aa6cdecf7f7fc58e850b8bff0616b2c8fd4f71121d9ff`）の第4節の実装保存ゲートのみを追補・変更する。署名・証拠・DB・Auth・実行権限の契約は変更しない。R30旧原本未回収。RELEASE_GATE=HOLD。

## 1. 確認済み事実

R37BC R2: 内包7ファイル一致、単体52/52 PASS、固定原本4本一致、設計書remote保存PASS。R3実行ログ: LOCAL_BRANCH=main、LOCAL_HEAD=4e2e4602704dc4f06845dfa2bc82cda67d4fcbd4、UPSTREAM=origin/refs/heads/main、REMOTE_TIP=1a89242005a48475e73d48e2351de65035fccfad、HISTORY_RELATION=LOCAL_ANCESTOR_OR_EQUAL、LOCAL_PARENT_GIT_OWNER=IMPLEMENTATION_ROOT、LOCAL_ANCHOR_SHA256=PASS、LOCAL_INDEX_ANCHOR=UNTRACKED、LOCAL_INDEX_PARENT_FILE_COUNT=0、ANCHOR_IGNORE_RULE=NONE、LOCAL_KNOWN_ANCHOR_HISTORY=NONE、REMOTE_DEPLOYMENT_ROOT=040000:tree、REMOTE_PARENT=ABSENT、REMOTE_ANCHOR=ABSENT。旧rootがGit管理されていないことが現時点の原因であり、旧root全体の安全性・公開可否・完全性は未検証。

R2原本 SHA256 `a061f8ebd567235945e2baa84f06fa2355cc88654b2827594b0549ad08e07032` を照合し、7ファイルのimportを確認した。Node標準モジュールと同一package内の明示ファイルのみを使用する。旧アンカーは実行時依存ではない。

## 2. 恒久的な保存ゲートの変更（新規設計判断）

旧原本をGitへ一括追加して保存ゲートを満たすことは行わない。R37BCの保存位置はR1通り `00.civilization-deployment/civilization-event-worker/growth-applied-delivery-sealed-contract-v1` とする。Gitのtreeは空フォルダを保存しないため、親tree未登録時はこの独立packageの7ファイルだけの追加によって親treeを生成してよい。旧アンカーはローカル実装所有・来歴確認のため引き続きSHA256で固定する。remoteに旧アンカーが既に存在する場合は従来通りregular blobと同一SHA256を要求する。remote側に存在しないことはこの独立packageの保存を妨げない。旧実装のGit登録は別の責任範囲とする。

必須条件: 固定原本4本・既存設計・新規7ファイルのSHA256照合、52件の単体試験（synthetic signed fixtureのみ）、同一実装repo所有、ローカルの旧アンカー固定hash、既存remote deployment rootがtree、parentとanchorの中間要素は不在または通常tree、既存anchorがあれば完全一致、既知のremote commitが現remote tipの祖先。main/origin以外への切替は禁止。既存componentは不在または7ファイル完全一致のみ許可。旧原本や無関係なファイル・commitをpushしない。ソースコード、実装配置、起動配線は変更しない。

設計追補を先に正式設計repoへ採番・保存・push・照合する。実装repoはremote最新treeから隔離indexで7ファイルだけの追加commitを生成し、通常pushで確定させる。remote確認後にローカルへ排他的に保存する。既存HEAD/index/作業ファイル維持。競合・枝移動・hash不一致はHOLD。remote確定済みの場合は削除やforce pushで取り消さず、ローカル新規作成物だけを失敗時にrollbackする。再実行は完全一致の場合のみ許可。

## 3. 未完了・禁止事項

旧rootのGit永続保存、既存配備コードの来歴整合、R35 trigger移行、private DB/Auth、承認消費DB、復旧任命契約、物理DB、実日seal、正常日確定、AWS UI試験は別途管理する。R37BCの独立package保存を旧root整合や正式承認の完了扱いとしない。今回AWS、本番DB、既存サービス、R28/R33凍結原本にはアクセスしない。R37A実証は2026-12-20 09:00 JST以降。RELEASE_GATE=HOLD。
