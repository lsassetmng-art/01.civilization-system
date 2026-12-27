# R124 D4 R37D — 両OS実業務COMMIT切断・独立署名受付 R1

2026-12-27 JST。AWS隔離fixture限定。既存A/B/C・D業務R3を凍結し、本番DB・Auth・実root設定・実鍵発行・実配送・既存サービスを変更しない。RELEASE_GATE=HOLD。

## 1. 根拠と完了済み範囲
- R3報告 `R22_R124_D4_R37D_BUSINESS_COINSTALL_PG17_R3_6xa71k2W.txt` SHA256 `38b62f0ef41618c497cf78895f3fa66780d84055d8defe770603183f21dbd0d5`。L484–551: 業務DB物理分離・履歴・ACL・正常/復旧六段階・Civ実業務TCP切断・独立再起動・cleanup PASS。L570–571/604–618: 最終PASS、exit0、production未アクセス、IAM不変。D全体の完了ではない。
- Git確定設計 `0601299_R124_D4_R37D_BUSINESS_COINSTALL_DESIGN_R3.md` commit `77700a0a75dc8c85c87dadabf448bb360034ed66` blob `3a4930713157148c6f052a7ef2f52ea412dfb5b7` SHA256 `8f8663912c54e5e3dfbbb4716593f7d4c911252046be58a19735da2697539b95`。R3コードcommit `109d2d9b1175fc494b2c662a020cd9a170afbf72`。今回保存前に既存設計・ローカル/リモート251ファイルのSHA256を検証する。
- 既存 `runtime.mjs` はissuer/dispatch/peer/relay/両復旧readerの資格情報と2署名関数を同一processで合成。 `transport.mjs` はPersona lifecycle lock→Civ lock、認可の前後再検査、target COMMIT、他方rollbackの順で両TXを保持する。`permit-issuance.mjs` はCLAIM確定→ISSUE TX内でlive auth/予約/停止確認→署名→live recheck→発行記録確定→独立readback。署名者が旧read_permit_issue_v1又はrequire_pin_v1を呼ぶと同じadvisory lockの再取得待ちになるため、新境界でこれらを呼ばない。既存の検証済み実装を上書きしない。

## 2. 両OSの実業務COMMIT応答切断
- 前回 `growth-applied-delivery-package-d-business-fault-both-v1` の22件を再利用。R3の固定2原本から生成する。正常系n=2（Civ配送元証拠）とn=4（Persona完了証拠）の専用TLS接続だけを対象に、TLS非終端のTCP proxyでサーバー→クライアントの応答を遮断する。遮断バイト、COMMIT一回、UNKNOWN、別TXの確定行/permit一致、書込時刻、再送禁止を検証。既存の全24段階を維持。実業務COMMIT要求側切断は別の残課題（専用試験表では両方向PASS済み）。
- `derive-runner.cjs` は旧R3 AWSランナーSHA256 `740bbb4701d19e02146e005c3cf3e6ba1c345bd68afa8d8e351709861fa9a4a6` を照合し、新規3点のみを追加。`R37D_BUSINESS_REAL_PERSONA_COMMIT_CUT=PASS` を最終判定に追加する。

## 3. 署名受付の永続DB契約
- `growth-applied-delivery-package-d-claim-bound-signer-v1/persona-signer-admission.sql`。Personaの既存permit_issue_claim_v1・global_reservation_v1を唯一の発行/予約正本として再利用。新しいsigner_admission_v1は独立署名受付の一回性を記録する追記専用journalであり、発行・実行確定の代替正本ではない。operation_id PK、admission_id UNIQUE、canonical_sha256 UNIQUE、destination、admitted_at、writer_xid。FORCE RLS、owner read/insert、行/truncate不変trigger。既存claim/recordがあるDBへの導入は拒否し、歴史移行は別設計とする。
- r37d_c_sign_persona_v1 / r37d_c_sign_civilization_v1 はNOLOGIN、NOINHERIT、NOSUPERUSER、NOBYPASSRLS等。テーブルの直接権限なし。公開するのは固定署名受付/確定観測関数2個だけ。SET LOCAL ROLEから対象sideを決め、任意side・任意本文・任意SQLの入口を作らない。既存ownerへのmembershipなし。新規のACLが想定外ならinstall rollback。
- 受付は他TXで確定済みのclaimとreservationだけを対象とし、pg_xact_status、operation/selector、manifest/command digest、期限、既存canonical vectorとSHA256、sideを照合。発行recordが既にある場合は拒否。admission_idとwriter_xidを別TXで確認する。既存発行処理のadvisory lockを再取得しない。秘密鍵はSQL/DBに保存しない。署名受付記録を削除、再利用しない。
- このjournalは独立した署名受付境界であり、現在の生きた任命や停止状態を単独で認可するものではない。現認可・両OS lock・署名前後の再検査・発行recordの既存契約を維持する。既存のowner/fixture署名経路を削除しない。新しい署名経路を全実運用書込に強制する統合は未完了。

## 4. 署名・専用接続
- `claim-bound-signer.mjs`: trustedConfig（deployment/destination/pinned Ed25519 public key）と対応するprivate KeyObjectのみを固定。受付はoperation_idとcanonical_sha256の2項目に限定。本文は専用DB portが返した確定claimから復元し、既存fenceBytes('permit')で同じbyte列を生成、hash/鍵fp/部署/side/期限を厳密に照合する。任意bytes署名・外部指定鍵・期限切れを拒否。既存issuer側adapterは自分のbyte列からselectorを作り、返却signatureを固定公開鍵で検証する。署名だけで実行許可・release・retryを返さない。
- `admission-pg.mjs`: 専用TLS（CA必須、平文禁止、PG環境上書き禁止）、session_user/effective role/単一membership・同一PID/XID・read committedを検査。受付INSERTのCOMMIT確定後に新規connection/TXで同一admission・本文をreadback。COMMIT不明・別TX不一致・cleanup失敗はHOLD。再送しない。相互不一致や停止時の発行判断は既存issuerが引き続き拒否する。
- AWS隔離fixtureは従来の合成権限16回の発行（Persona12、Civ4）を専用署名受付に接続する。wrong side/digest・同一操作二重受付の拒否、実DB journal件数・claimリンク・再起動digest一致、ログイン削除を必須とする。従来の別12回の隔離HTTPS認証正常/復旧fixtureは旧経路を維持し、全24段階の回帰を減らさない。独立署名者のOSユーザー・秘密鍵・資格情報はまだ同一fixture processで扱う。この試験を物理サービス分離や実Auth完成と判定しない。

## 5. AWS統合と保存
- `derive-fixture.cjs`/`derive-runner.cjs` はハッシュ固定の一意な差替え。旧R3、両OS切断、専用署名受付を順に派生し、既存stage原本不変。新規AWS展開3+5ファイル。必須marker155件（旧151+Persona切断1+署名導入ACL/受付TLS/再起動3）。既存全回帰を維持。Gitは新規2package・18ファイルと本設計を分離commit、HEAD/index不変、競合時拒否。
- 配布側試験: Node v22.16.0、821+22+44=887件すべてPASS、fail/cancel/skip/todo=0。新規44件は署名契約、模擬専用接続、静的SQL検査。AWS runnerの結果marker欠落拒否155件、展開照合、Git保存自己試験PASS。配布側にPG17がないため新規SQL実DB動作は未確認。AWS実行前はD全体を完了扱いにしない。

## 6. 未完了・次のGO条件
- 今回実行は隔離PG17の新規SQLと両OS実業務通信断を対象とする。実運用の秘密鍵分離、別OS実行主体、独立署名サービス/書込サービスの保護された接続経路、全正常/復旧経路への必須適用、片側切断後の認可/停止競合、正常日回帰、AWS UI、production Auth/実配送は未完了。既存AWSランナーはcivilizationユーザーで試験するため、別OSユーザーの隔離はこの試験で証明できない。AWSホストのアカウント/サービス設定は無断で変更しない。
- 本番導入・実root設定・実鍵発行は別承認。主要工程13/15=86.7%。RELEASE_GATE=HOLD。
