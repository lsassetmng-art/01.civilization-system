# R124-D4 R37C — V4任命専用SQL・TLS接続 R1

2026-12-20 JST。5権限分離設計の実装承認済。本番導入・権限付与の承認ではない。旧R30原本は未回収。RELEASE_GATE=HOLD。

## 1. 根拠・責任境界

- 0601263 `R124_D4_R37C_APPOINTMENT_SERVICE_DESIGN_R1.md`（commit `495d6d60c4c7ed2b2974d1737fbf0ec04e158f41`、SHA256 `fd9e9f7afacf487434d9833505f52b3ee89bc53e7e13237f00f9f3d8abddc8df`）。サービス実装commit `d216df8cda540418b01795b1e24f049406f39fd4`。既存21ファイルをlocal/remoteで照合。0601261保存設計・0601262相当のPG17設計（同名一意）も維持する。
- V4 owner保存試験12/12、旧行ACL・再起動PASS（R22_R124_D4_R37C_V4_APPOINTMENT_JIpiyJhr.txt 346–364, 400–423）。専用サービスは合成署名・模擬port 34/34。今回のSQL/TLSは追加実装であり、実DBでの検証とは分ける。
- PersonaOSの共有任命・操作承認・V4署名証拠を再利用する。既存owner SQLのcheck/prepare/recordをSECURITY DEFINERの固定入口から呼ぶ。既存行・関数・trigger・権限は上書きしない。checkはowner validator成功後のauthorizing_event_idを返す。readApprovalは既存操作承認正本からV4のみ取得。readRecordはeventとV4 evidenceをjoinし、serviceが要求する7項目（approvalには5項目を内包）をDB正本から構成する。要求値をそのまま返さない。
- CivilizationOSは既存R31のlock/resolve helper（R31 civ-applied-appointment.sql SHA256 `0d6626ef11c6ec0887aad6e43399e05a7aa27587e5990bb8e01f3ae8cc3213e3`）を使用。actorはhandoff/session/binding、targetは対象accountをFOR NO KEY UPDATEしてactiveとrevocation不存在を確認。V4サービスR1に従い任命と失効の両方で対象現bindingを要求する。失効済bindingの管理失効例外は未定義、HOLD維持。

## 2. 固定権限・SQL導入

| DB | NOLOGIN capability | 許可する固定操作 |
|---|---|---|
| Persona | r37c_v4_appointment_prepare | check, prepare, readApproval |
| Persona | r37c_v4_appointment_execute | check, record, readApproval, readRecord |
| Civilization | r37c_v4_civ_prepare | actor, target |
| Civilization | r37c_v4_civ_execute | actor, target |

ownerによる明示的install gate、READ COMMITTED、非superuser owner、空の専用NOLOGIN role（相互membershipなし）、既存関数のowner/security/body MD5を必須条件にする。Persona V4 owner関数3本のbody MD5は現物から算出、Civilization helperのMD5はR31固定契約から照合する。owner checkは実行時にも繰り返す。新規SQLはトランザクション単位で導入し、PUBLIC EXECUTEを剥奪、限定関数のみにGRANT。関連schemaの直接table/column/sequence権限、想定外function EXECUTE、第三者ACLを導入時検査。LOGIN作成、membership付与、実DBへの適用は今回行わない。新しい専用roleのDB全体の実効権限・接続権限はPG17試験と導入審査で確認する。SQL自身はEd25519を検証しないため信頼済み署名検証サービスにしかLOGINを付与しない。R31/R37Bその他の権限と共有しない。

## 3. TLS port

固定4種のfactory、信頼済みClientと接続設定をcomposition rootから受ける。CAとrejectUnauthorized=true、PG環境上書き・TLS無効化を拒否。実database・session_user・TLS、loginの属性・単一SET可能membership、capability属性、READ COMMITTEDを確認。queryは固定SQL・bind parameterのみ。prepare側にはrecord/readRecordを持たせず、execute側にはprepareを持たせない。Civilization側はcommitや書込入口を持たない。COMMIT/ROLLBACKは実command acknowledgementを要求し、同一TXの再送を禁止する。closeは接続を破棄する。DBのエラー詳細や秘密情報を通常ログへ出さない。

鍵registryの正本と物理接続は現時点で未確定。Persona portは必ず信頼済みregistry `readAppointmentKeys(body)` を要求し、欠落時は生成を拒否する。返却結果は既存V4サービスの厳格照合へ渡すだけとし、要求値から期待結果を生成するfallbackは実装しない。registry自体の所有・署名鍵所属・有効/失効・同一TXもしくは再読の保証は別途設計と実装が必要。実Auth接続、鍵registry、LOGIN付与、PG17試験の全部を満たすまで運用接続不可。分散原子性を主張しない。

## 4. 検証・保存

新規23件は模擬Client・静的SQL原本照合。固定capability、CA設定、DB/login/role拒否、registry欠落・異常拒否、SQL引数と正本応答、結果不明COMMITの再送防止、close、3本の関数body pin、SQLの限定GRANTを検証する。既存190件回帰。実PG17未実行。次回、隔離AWSでSQL導入ゲート・rollback・全4専用TLS・ACL・正常任命/失効・競合・再起動を検証する（registryが実装されるまでは正常書込を本番接続と判定しない）。設計書と新規5ファイルのみ限定commit、再実行・既存作業保護・競合拒否。承認消費DB、runtime認可、owner read ports、正常日確定回帰、物理DB分離、実Auth、AWS UIは未完了。

R37C_V4_PRIVATE_PORTS=CODE_ONLY / KEY_REGISTRY=NOT_IMPLEMENTED / PG17=NOT_RUN / RELEASE_GATE=HOLD。

## 5. 新規実装原本SHA256
99a14123eeff41b2a12923ccafe26b43a5144834dbc7df75b428da3a3b88b140  README.md
97f89b6bf4e33ea118d77c62d77341cf292ca6a135402dbac5e96075537b7a79  appointment-pg.mjs
19984f40de86b7cfedd087a4de1614074ec19857ff34b510868f8a32bd02f940  appointment-pg.test.mjs
fd0a6d9b21215de8477efb72538e8c59fe6534a0acc4ac1e988ccdd887999537  civ-v4-appointment-ports.sql
d38c788aa7bf9e519e04c79dc9090bcb5a534f3411e9d1d19ade8be2cc7f2c2f  persona-v4-appointment-ports.sql
