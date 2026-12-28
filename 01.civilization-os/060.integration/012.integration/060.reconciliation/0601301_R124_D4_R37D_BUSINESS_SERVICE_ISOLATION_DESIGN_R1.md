# R124 D4 R37D 独立署名・配送サービス統合設計 R1

## 適用範囲・前提
- 先行 AWS 隔離検証: `PASS_R37D_PG17_BUSINESS_CLAIM_SIGNER_ISOLATED_FIXTURE_ONLY`、終了0、報告SHA256 `8fabe347d559f3f4b6989b509fddc3e7a158309bc0748a581019152daa3d9c51`。設計0601300、実装 tip 75e125bc788dadc5f2facfc55ef420587e954727。既存A/B/C、D業務DB物理分離、両OS実業務COMMIT切断は先行PASS。
- 今回は既存のAWS隔離PG17.11ランナーの追加検証。実root/実鍵発行、本番DB、実配送、実Life同意、UI、リリース承認は対象外。既存実装・データ・署名契約・SQLは不変。正常日・CPB3は別GO条件として残す。

## 責任範囲・起動境界
- rootの既承認SSM隔離ランナー: 41の実行モジュールの原本をSHA256固定し、root所有の一時リリースに展開。先行の固定pg package.json/lockから scripts・bin linksなし、独立npm cache/homeで依存を復元。コードと全展開ファイルのmanifestを照合。RPM変更、恒久ユーザー作成、sudo追加をしない。root/npmの依存取得が不能、ランタイム差、権限・メモリ条件不成立ならHOLD。
- 8ワーカー: Persona署名・Civilization署名・発行・送信・本人参照・配送元書込・両OS復旧読取。固定UID/GID 31301–31308、独立資格情報・鍵、専用ソケット、固定エントリ。未使用UID/GID・既存プロセス照合、capabilityなし、no-new-privs、親死亡時SIGKILL、補助グループなし。coordinatorは31309で必要な8グループのみ。資格情報/秘密鍵なし。実行公開鍵とfixture Auth設定はtrusted setupから受ける。
- root brokerは隔離fixtureのtrusted setup専用。root所有の固定ソケット、既存civilizationグループ限定、単一接続、逐次ID・サイズ制限、provision/execute/inspect/close以外拒否。任意コマンド、パス、SQLを受け付けない。本番APIではない。既存試験setupは合成鍵・試験DB資格情報を生成・保持するため、実鍵の独立生成や本番サービス管理の実証とは区別する。root brokerは信頼境界内。
- root専用排他ロック。起動前393216KiB、起動/実行前98304KiBのMemAvailable。異常停止時にワーカー・coordinatorを停止し、全停止・UID不在・正規一時ディレクトリ照合後のみ削除。未確定停止ではロック・必要な証拠を残しHOLD。再送なし。既存サービス管理とPG cleanupは先行ランナーを維持。

## 業務統合
- 既存24段階のうち合成fixtureの12段階（両OS実TCP切断を含む）は従来経路で回帰。A/Bで正規登録・任命された3役と試験HTTPS Authを用いる正常/復旧12段階を独立8プロセス経由に置換。署名は確定済みclaimの専用受付から、既存署名契約で実施する。
- 認可不成立、正常経路、期限切れ後復旧、毎段階の固定読取を試験する。専用復旧readerから両OSの確定証拠を照合。既存署名受付16件 + 新経路12件 =28件を操作ID/宛先で完全一致させ、再起動後も照合する。既存の業務停止試験・履歴不変・両DB再起動・独立クラスタcleanupを維持。
- 未検証: 新経路実PG17、実Auth、本番OSユーザー/鍵、独立ワーカーの障害注入によるDBロック喪失競合、新経路の実TCP切断（先行経路で両OS検証済み）、正常日・CPB3、AWS UI。異なるクラスタ間でのロック喪失からCOMMITまでの競合を、局所停止フェンスだけで全体原子化したと主張しない。発行/送信claimの永続化とCOMMIT不明の照合・再送禁止を維持。

## 証拠・GO条件
- 2026-12-28作業: 既存887契約 + 8 topology + Linux root専用35（従来24、新規11）=930件のローカル回帰 PASS。DB応答はmock。既存296ファイル原本照合PASS。AWS派生4ファイル・root closure41ファイル照合、SSM必須161 marker欠落拒否試験。配布側はTermuxで実行可能な895件を再実行し、root専用35はローカル試験原本・ログを固定。AWS上の実8プロセスは本番ではない隔離試験として実行する。
- AWS marker: R37D_SUPERVISOR_ROOT_RELEASE, R37D_SERVICE_EIGHT_PROCESS, R37D_SERVICE_LIVE_STAGES_12, R37D_SERVICE_RECOVERY_READERS, R37D_SERVICE_FIXTURE_CLEANUP, R37D_SUPERVISOR_HOST_CLEANUP はすべてPASS必須。既存155 markerを維持。最終 `PASS_R37D_PG17_BUSINESS_SERVICE_ISOLATED_FIXTURE_ONLY`、LOCAL_EXIT_CODE=0、IAM_MUTATION=NONE、PRODUCTION_DB=NOT_ACCESSED を必須とする。AWS実行前はHOLD。

## 先行分離設計原本
以下の2設計を本書に統合保存する。内容は先行設計の試験範囲として保持し、上記の統合境界と未検証事項が優先する。

---

# R124 D4 R37D — 独立署名プロセス境界 R1

2026-12-27 JST。既存A/B/C・D隔離実PG17検証済み原本を変更しない。RELEASE_GATE=HOLD。本番DB・Auth・実root・実鍵・実配送は別承認。AWSホストアカウント/IAM/サービスの変更なし。

## 1. 根拠
- `R22_R124_D4_R37D_BUSINESS_CLAIM_SIGNER_PG17_R1_0BKyNKKM.txt` SHA256 `8fabe347d559f3f4b6989b509fddc3e7a158309bc0748a581019152daa3d9c51`。L406 signer install ACL、L423–424 両OS実業務COMMIT応答切断、L446 claim TLS、L454 再起動、L485–486/519–533 最終PASS・exit 0・既存サービス維持・production未アクセス。送信不明からのresumeはL4–21。既存fixtureの署名鍵は同一processであり、物理署名サービス分離は未完了。
- 参照原本 `growth-applied-delivery-package-d-claim-bound-signer-v1/{claim-bound-signer,admission-pg}.mjs` と `growth-applied-delivery-package-c-dedicated-transport-v1/runtime.mjs`。既存署名受付が別TXで確定したclaimだけを復元すること、現任命・停止確認と発行recordはissuerが担当することを維持。署名側で既存advisory lockを再取得しない。
- 既存stage/pkg 296ファイルのSHA256を `original-source-pins.sha256` に記録。全回帰の前後で原本と作業コピーが同一であることを確認。旧SQL・旧署名契約・旧fixtureは上書きしない。

## 2. 責任分離・構成
新規 `growth-applied-delivery-package-d-signer-process-v1`。Persona用署名process、Civilization用署名process、issuer実行processのUID/GIDを別々にする。同一ホストのUnix domain socketだけを利用。各署名processは自身の鍵、専用admission DB接続設定、対応する公開鍵pinだけを保持する。両者のadmission正本は既存Persona DBのside別限定関数を利用するため、Civilization署名processもその限定接続先を使用する。issuerには各署名鍵・各admission DB資格情報を渡さない。issuerのgroupは自身のgroupおよび両署名socket groupに限定し、署名者の追加groupは禁止。署名者同士のsocket/秘密ファイルへのアクセスを禁止する。

`local-path.mjs`: 正規化された絶対path、非symlink、直接親の所有者/権限、root所有かつ非書込の上位directoryを検査。root所有sticky directoryは隔離試験用に許容。`service.mjs`: mode0700の秘密directory、uid/gid一致、mode0600・nlink=1の通常ファイル、O_NOFOLLOW、最大64KiB。鍵と接続設定はprocess起動時の保護されたファイルからだけ読取。秘密鍵BufferはKeyObject化後消去（Node/OSの全コピー消去を保証するものではない）。PG/NODE/LD上書き環境変数は拒否し、supervisorもexec前に環境を消去する責任を持つ。rootや同一UIDの侵害に対する隔離は主張しない。

`signer-ipc.mjs`: 親mode0750・socket mode0660、side別uid/gid、既存socketがあれば自動削除せずHOLD。1接続1 canonical JSON request（operation_id / canonical_sha256のみ）、最大256bytes、半閉じ後に処理、署名response最大512bytes、正規表現・canonical encoding照合、同時署名1件、接続上限8、サーバ8秒・クライアント既定10秒の絶対deadline。未知結果はHOLDし再送しない。既存admissionのcommit・別TX readbackと一意journalを再利用する。署名応答が届かなくても自動再発行しない。issuer側は公開鍵による署名検証を必須とする。

`main.mjs`: 固定service entrypoint。指定された保護configの一つだけを使用。既存lock済みpg moduleをroot管理されたrelease配下から解決する。起動前に依存lock、コード所有者と書込権限、実行環境をsupervisorで照合する。SIGTERMでsocket停止。`issuer-adapter.mjs` は秘密鍵のない署名client。`runtime-isolated.mjs` は旧createDedicatedStageRuntimeの認可・TX・復旧処理を再利用する新しい組立入口。任意signers引数を受けず、異なるUID/GID/socket、固定公開鍵、issuer group、destinationの一致を検査して両署名portを固定する。この新入口を使用した正常/復旧処理に適用。旧入口の排除・本番routing切替は未実施。

## 3. 検証と再現
Node v22.16.0。`process-isolation.test.mjs` は使い捨てLinux root試験環境でsetprivを利用し、実UID/GID 31101/31102/31103/31104の署名者・issuer・外部者を起動する。アカウント追加なし。root管理の一時directoryに合成鍵を生成。`process-fixture.mjs` のDB応答だけは合成で、本番mainからは読み込まない。実Unix socket・実EACCES・実Ed25519署名・process再起動を確認。直接秘密読取拒否、両署名者相互の読取拒否、外部者のsocket接続EACCES、任意body拒否、誤鍵拒否、重複受付、固定runtime組立、秘密file mode/symlink/UID不一致拒否、再起動後の合成一回性を含む12件（親test1+subtest11）。

既存887件+新規12件=899件PASS（fail/cancel/skip/todo 0）。`regression.tap` と `isolation.tap` を同梱。既存296ファイルSHA256前後一致。初回の分離試験はコピー対象の依存モジュール漏れで失敗し、使い捨て試験directoryを削除。依存範囲を修正して再実行した。実PG17動作は既存同一process claim signerの報告までがPASS。今回の別process版はAWS未実行、Git未保存。

## 4. 未完了・次のGO条件
AWSでは実署名processを別UID/GIDで起動し、root管理されたコード/固定pg依存とsocket/鍵/専用loginを配布し、合成鍵のみを利用する隔離試験に接続する必要がある。既存AWS runnerはcivilization UIDで動作するため、別UID起動のsupervisorは未実装。ホストの実アカウント変更を行わない実行方式を実コードに照らして確定する。全正常/復旧経路で新runtimeを使用すること、旧入口による迂回拒否、真のDB admissionのCOMMIT不明と署名service切断、現任命・停止競合、独立署名鍵保管、配送/peer/relay/reader資格情報のサービス別分離、実業務COMMIT要求切断、正常日全体回帰、AWS UIが残る。今回のissuerは依然として既存transportの複数DB資格情報を保持する。2つの署名processが独立したことだけでD全体完了としない。主要工程13/15=86.7%。本番導入・実root設定・実鍵発行は別承認。

---

# R124 D4 R37D — 署名・配送サービス資格情報分離 R1

2026-12-28 JST。RELEASE_GATE=HOLD。本番導入・実root設定・実鍵発行・実配送は別承認。AWS・Gitへの変更は今回未実施。

## 1. 根拠・原本
- R37D claim signer のAWS成功報告（2026-12-27、R22_R124_D4_R37D_BUSINESS_CLAIM_SIGNER_PG17_R1_0BKyNKKM.txt）。両OS業務COMMIT応答切断、署名受付SQL/TLS、再起動・証拠照合はPASS。旧fixtureは同一process内の署名。前回独立署名process R1は899件ローカル試験PASS、AWS未実施。
- 固定元スクリプト `R37D_BUSINESS_CLAIM_SIGNER_PG17_R1.sh` SHA256 `1c76cd599e585f2e594d526b02c8235bdf6806bbf563b5b45af66bce03011a2b`。C専用接続 `transport.mjs` SHA256 `5e4b7875646a76fe76f88545ead0b2caf3d8f73bab284d5c2f2aaf18562089b9`。前回 `R37D_SIGNER_PROCESS_ISOLATION_R1.zip` SHA256 `1652c85750beef87ce77b337607cd21dee6a54b5b633239172270fd1dce5f2fc`。旧stage/pkg 296ファイルと配布payloadのハッシュを試験前後に照合した。

## 2. 責任分離
新規 `growth-applied-delivery-package-d-service-transport-v1`。署名者2つ（既存独立署名process）、DB接続役割6つ（issuer、dispatch、peer、relay、persona_reader、civilization_reader）、配送実行coordinatorを分ける。役割ごとのLinux UID/GIDは独立。coordinatorにDBのpassword・秘密署名鍵を渡さない。認可の正本・署名検証・既存DB ACLは変更しない。coordinatorは依然として信頼された認可構成であり、ユーザー入力のSQL、任意コールバック、任意の接続設定を外部APIとして公開しない。署名者2つのadmissionは既存Persona DBの限定roleを利用する。

|役割|接続先|責任|
|---|---|---|
|issuer|Persona|予約、発行claim、発行記録、認可照合|
|dispatch|Persona|送信claim、Persona書込、認可照合|
|peer|Civilization|本人binding、参照、停止ロック|
|relay|Civilization|配送元書込、本人binding、停止ロック|
|persona_reader|Persona|復旧証拠の限定読取|
|civilization_reader|Civilization|復旧証拠の限定読取|
|署名者2つ|Personaの限定admission|確定claimの署名、一回性|
|coordinator|固定Unix socket 8個|既存の署名・認可・TXオーケストレーション|

`derive.mjs` はハッシュ固定の旧transportから `role-db.mjs` と `coordinator.mjs` を生成。旧Persona先行ロック→Civilizationロック→書込先COMMIT→他方rollback・closeの順序を保持。予約のブランドはcoordinator内部に維持し、IPCには準備済みraw/selectorを送る。DB workerは固定domainのSHA256とreservationRequestを再検査し、旧SQL入口だけを呼ぶ。署名、auth、書込前後照合の既存実行処理は同じ順序・コードを再利用する。旧入口は変更していないため、routing切替と旧入口の運用上の排除は未実施。

`role-ipc.mjs`: role-bound begin handshake、固定操作名・引数個数、役割別allowlist、1接続1TX、逐次フレームID、40MiB最大フレーム・2048操作・120秒の絶対期限、同時接続上限2。予期しないフレーム・異なるrole・任意SQL・peer書込は拒否。socket 0660、親0750、上位の保護path・uid/gid検査を再利用。異常終了時は実行中処理の終了を待ってrollback（finish試行後は再COMMIT/rollbackを発行しない）・closeを試みる。DBの既存タイムアウトも維持する。COMMIT不明の場合は旧UNKNOWN/HOLD判定を保持し、再送しない。IPCの40MiB制限でJSON展開後の大きい正当な入力も安全拒否され得るためAWS負荷・サイズ検証が必要。

`service.mjs` / `main.mjs`: 専用roleの設定ファイルだけを読む。秘密dir 0700、file 0600、uid/gid一致、通常file、nlink=1、O_NOFOLLOW、上限64KiB、環境上書き拒否、role固有の既存TLS/session/membership確認。起動前のroot所有release・固定pg lock・環境消去・capability除去は信頼supervisorの責任。資格情報はIPCレスポンスに含めない。root侵害・同一UID侵害からの保護は主張しない。

`provision-check.mjs`: root限定の読み取り前検査。6役割のuid/gid/socket・login/passwordの一意性、各OS内のhost/port/database/CA一致、OS間の接続先・database・CA相違を検査し、公開endpointのみ返す。接続先情報の検査は実cluster IDの証明ではない。実クラスタ判定は既存Dゲートで別途必要。署名者設定との一括配布・supervisorへの組込は未完了。

`runtime.mjs`: 8役割のuid/gid/socketの相違、coordinatorのgroup集合、socketの所有者/権限、署名公開鍵4種類の相違を検査。DB config、Client、任意signers引数を受けない。既存認可・発行・書込・復旧の流れは固定原本と比較済み。runtimeの正常系を実DB・認証と結合する試験は未実施。

## 3. 検証結果
Node v22.16.0、使い捨てLinux root環境。既存899件 + 新規20件（実UID/GID process試験12件、topology・派生原本試験8件）=919件PASS、fail/cancel/skip/todo 0。`regression-919.tap`、`process.tap`、`topology.tap` を同梱。旧296ファイル・旧payloadは試験前後一致。実UID/GID 31201–31206、署名者31211/31212、coordinator31220を利用し、ホストアカウント追加なし。6役割の秘密設定読取拒否、相互socket/秘密アクセス拒否、誤role拒否、両OS書込先の選択、独立読取、peer書込拒否、coordinator異常終了rollback、模擬COMMIT応答消失UNKNOWN、8endpointの同時組立と構成不正拒否を確認。DBは合成fixture。署名者は前回の実Unix socket実装を利用。8endpointの試験は起動・組立・アクセス境界のみで、実認可から全六段階を実行したものではない。前回までのAWS PASSを新規service版のPASSに流用しない。

## 4. GO条件・未完了
- AWS隔離supervisorで8processを一括起動/停止し、既存service・IAM・ホストaccount・runtimeを変更しない方式の実装と復元確認。root権限が必要な起動境界は別途既存AWS実行原本に合わせる。新規コード・前回署名processのGit永続保存は未実施。
- 実PG17のrole別TLS、専用署名admission、実Auth fixtureの正常/復旧全24段階、現任命と停止の競合、実service切断・COMMIT要求/応答消失、DB backend停止時のロック解放、対向ロック喪失時の書込境界を確認。片方の停止のみを全体停止と判定しない。実運用権限を開放しない。
- 正常日回帰、既存の未完了CPB3等の必要範囲確認、AWS UI中心の試験、リリース判定。主要工程13/15=86.7%。既存C/D隔離試験完了と本番準備完了を区別する。
