# R124 D4 R37D — 独立サービス COMMIT要求・応答遮断 PG17 R1

## 入力・責任範囲
- 書込障害R1 AWS報告 SHA256 `31f8cd9ffdea0755fc2bf4c056f91a418a5fcf00a1317b1a453823842fb68e9b`。SSM最終 `b21b6124-00a4-4377-b542-ba39cbe1890f`、全31ステップ成功、独立8サービス、両OS書込前後4ケース、復旧30件、隔離削除、Web復元、終了0。原本保持。
- 既存write runner SHA256 `52d5bec9104f7650e74514c03210aa3d66a71b9fa5ff86b70ddd540849438860`。設計0601311～0601314、write-fault-v1 18ファイルの既存Git証拠は変更しない。既存R1/R3/R2_PROOFFIX/WRITE_R1の原本から再生成する。
- 新規試験専用派生パッケージ `growth-applied-delivery-package-d-commit-cut-v1`。通常のrole-db.mjs、main.mjs、service.mjs、認可、SQL、署名、停止の業務契約は不変。root supervisorがdispatch/relayだけ試験専用mainへ振り分ける。既存8 UID・鍵・DB資格情報分離を維持。試験環境のloopbackのみ。通常IPCに任意SQLや障害操作を追加しない。

## 通信遮断
- `fixture-commit-client` はTXごとに新規raw TCP proxyを作る。TLS終端・復号なし。固定login/app/database/role/CA、実書込SQLのoperation_id、最後のidentity SQLのPID/full XID一致が必須。fixture制御の一回限りのplanと独立管理接続の両クラスタ・TLS・relation lock・PID/backend_start/full XID照合後だけarm。方向はtoServerまたはtoClient。遮断証拠はoperation_id/PID/XID/方向/blockedBytes/cut。認証tokenはfixtureのloopback制御専用、役割configを0600で保持、診断に出さない。通常経路への展開禁止。
- `toServer`: 書込先XID aborted、業務行/receipt/attemptなし、対向XID aborted。`toClient`: 書込先XID committed、同一XIDの業務行/receipt/attempt各1、対向XID aborted。どちらもCOMMIT ACKなし、既存runtimeの結果はNOT_OBSERVED_HOLDまたはCOMMITTED_OBSERVED_HOLD、retry_allowed/execution_authorized/release=false。先行予約・操作claim・発行・署名受付・送信claimは保持。既存verifyWriteで独立照合。遮断報告だけを成功証拠としない。
- Persona×2・Civilization×2の4シナリオ、既存業務経路で実行。先行書込を含む追加8操作（成功6、書込なし2）。旧30 receipt（Persona21/Civ9）に追加6（Persona5/Civ1）、計36（Persona26/Civ10）。発行/署名44、予約46、global claim56、dispatch41。旧30件の照合は追加操作IDを除外した件数も検査、旧4書込ケースと新4遮断ケースの復旧判定を再起動後にも確認。既存の全186 markerに4遮断・1復旧markerを追加する。全191件欠落拒否。
- 既存ローカル実TLS合成DB試験11件、前回21件ログ、生成root 51モジュール、stage 7ファイル、Bash/ESM構文、runner自己試験191件。実AWSでの追加4ケースは未実施。Git保存はTermux実行で別コミット、既存HEAD/index保護。

## 安全条件・残課題
Web3件一時停止と復元、メモリ閾値、隔離DB削除、RPM/IAM不変、AWS認証を別実行。正常日CPB3は証拠のみ照合。書込先と対向DBを混同しない。今回のランナーは両OS停止競合の新規同時試験を含まない。既存の停止拒否・停止フェンス判定は回帰するが、write-first/stop-firstの実ロック待機とPersona管理正本・両フェンス確定証拠は別のAWS GO条件。UI未実施。本番DB/Auth/実root/実鍵/実配送は禁止。RELEASE_GATE=HOLD、主要13/15。失敗時は既存隔離cleanup、既存原本変更なし。送信不明は再送禁止。
