# R124-D4 R37C — V4任命登録・実行サービス R1

2026-12-20 JST。5権限分離設計承認済み。本番導入承認ではない。旧R30原本未回収。RELEASE_GATE=HOLD。

## 1. 根拠と実証範囲

- 保存設計0601261、commit `18f2851d5b697fad896fab190457ade13ae33718`、SHA256 `8653ce0e1520269cd3f5a655ca2a699bdd996999c73ce6b0a671023255400959`。保存実装commit `6b82c712387be1a8c7141378c5595ceea5272633`。既存18ファイルを固定照合する。
- V4 PG17統合設計 `R124_D4_R37C_APPOINTMENT_PG17_DESIGN_R1.md` SHA256 `6eb7b174b94678338ad1f293bc093cb75e27d31da4f4f983efb9134aa2e7d965`。remoteに同名文書が一意かつ実バイト一致することを保存時の必須条件にする。
- 実報告 `R22_R124_D4_R37C_V4_APPOINTMENT_JIpiyJhr.txt` SHA256 `9a96e6ada35d0afcc400eb2c3a3d8fb4ce0182efcfbccec16e06a112995f4e5d`。346–364行: 未承認導入拒否・rollback・12件のowner保存試験・旧行ACL・再起動PASS。400–423行: cluster削除、3サービスとRPM維持、終了0。実runtime認可はNOT_RUN。報告原文や認証情報を公開Gitへ転記しない。
- R36アーカイブ内のR31 `appointment-service.mjs` は固定prepare/executeモードとPersona→Civilizationの順序を採用（原本SHA256 `13632c9a2554722fdf13a4644719feda9042c8910172f6147be9e6c7f4367093`）。V4ではこの登録/実行分離を維持し、既存V4 storage adapterと署名verifierを直接再利用。既存R31/V4 SQLと関数は変更しない。

## 2. 責任分離と固定サービス

`createV4AppointmentPrepareService` と `createV4AppointmentExecuteService` を分ける。信頼済みcomposition rootのみがdeployment、公開管理鍵、Auth verifier、Persona/Civilization DB portを設定する。各モードは専用credentialを使用し、相互のDB操作権限を持たないことを後続SQL/TLSで実証する。HTTPなどからconfig/claims/port/鍵を受理しない。入力は署名済みapproval、accessToken、handoffRefのみ。署名・期限・deploymentをDB前に検証し、証拠の不変snapshotを生成する。Authは初回とcommit前に検証、aal2・sub・session一致とclaimsサイズ/形状を確認。Persona DBの`check`は同一TXで現任命管理者ID・session・共通任命ロックを照合する。`checkKeys`は信頼済み鍵registryから管理鍵の有効性と対象鍵の所属・roleを確認する。失効は元任命に記録された鍵を要求し、対象操作鍵が現在有効であることまでは要求しない。鍵registryの正本・物理接続は未実装。Civilization DBの`actor`はhandoff/sessionと本人binding、`target`は対象bindingを確認・ロックする。今回、任命/失効とも対象の現binding一致を要求する保守的設計とした。失効したbindingの例外的な管理失効は今回扱わず、別途責任境界を定義するまでHOLD。現行R31の旧ロールを流用しない。

## 3. port契約・TX順序

Persona `begin` はREAD COMMITTED、専用login・role・DB・TLSを確認したTXを返す契約。`check(evidence,claims)` は署名中のauthorizing_event_id、`checkKeys(body)` は管理鍵/対象操作鍵/対象binding/role/event_kind/revokes_event_idの正本照合結果を返す。`prepare(evidence,claims)` は共有操作承認に追記しapproval_refを返す。`record(evidence,claims)` は既存V4 owner SQLで承認を一回消費してイベント・署名証拠を同じTXで追加しevent_idを返す。prepareのみのポートにrecord/readRecord権限を持たせない。executeは既にcommitされた操作承認の正本を先に取得・全項目照合する。両モードで書込後とcommit前に`readApproval`でapproval_ref/event_id/approved_event/signed_envelope/valid_until_epochを照合。executeは`readRecord`で操作承認、共有event（recorded_atを除く16項目）、V4 body、canonical/signature bytes、操作鍵fingerprint、signed_sha256を比較する。DB adapterは行から生成し、要求引数をそのまま返してはならない。DB時刻・期限の再確認は既存owner SQLを再利用する。Personaのロック取得後にCivilizationの読み取り専用actor/target照合を行い、保持したままPersonaだけcommit、Civilizationはrollback。分散原子性・外部鍵registryとの原子性は主張しない。実鍵registry、actor/target lock、ACL、TLS、readbackの実装・検証が必須。各portはCOMMIT/ROLLBACKの実応答を検証して文字列で返す。応答不明なら自動再送もrollback成功の主張もしない。commit確認後のcleanup失敗は確定結果を再分類せずcleanup_confirmed=falseを返す。closeまで失敗した場合の接続破棄/独立照会はcomposition rootの責任。署名・claim・tokenはログに出さない。

## 4. 検証・次工程

合成Ed25519署名と模擬portsで34件（3権限各prepare/execute、失効、署名/本人/MFA/session/鍵不一致、binding、正本readback、rollback、commit応答不明、cleanup）を実行する。既存156件回帰。実DB接続・実Authなし。Git保存は隔離indexで設計と新規3ファイルのみを個別commitし、既存作業を保護。既存18ファイルのlocal/remote実バイトを固定。実PG17 owner保存PASSは維持するが、今回のサービスはまだ実PG17で動作検証していない。次はV4専用登録/実行SQL wrapperと専用TLS port、鍵registry・Civilization側の照合、競合/失効・不明commitのAWS実証。承認消費の正本DDL・実行認可・owner read portsは別の未実装工程。正常日確定回帰、物理DB分離、実Auth、AWS UIを省略しない。

R37C_V4_APPOINTMENT_SERVICE=CODE_UNIT_ONLY / R37C_V4_PRIVATE_PORTS=NOT_IMPLEMENTED / R37C_RUNTIME_AUTHORIZATION=NOT_IMPLEMENTED / R37C_CONSUMPTION_DB=NOT_IMPLEMENTED / RELEASE_GATE=HOLD。

## 5. 新規実装原本SHA256
34b8c34a1d6ce4846fa3c302efc4aa2b017501982295f2f8cea93491b3aba6d6  README.md
45ea2d4f19bff1158e69a896256ed52c3440d57fb2cd4d46c1b6125b981cc276  appointment-service.mjs
71a1252fec59a6c977a632cd3c07f64239bb69f2554532823acc34bb41cef7b8  appointment-service.test.mjs
