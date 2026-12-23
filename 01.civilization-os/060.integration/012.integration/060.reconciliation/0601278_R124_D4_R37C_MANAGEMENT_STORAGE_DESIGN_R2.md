# R124-D4 R37C 管理面保存 PG17 R2 — 恒久修正

2026-12-23 JST。0601277 R1を凍結し、R2を唯一の次回隔離試験候補とする。R1実装commit f9bcffc827a7ccdabbdd66db53e45d02327481d3、設計commit f9a7a8b8115ecde2e562f18a4069bbf9c04a0d31。元設計SHA256 9bfda8f9ac5d39e731b6568f486587f6fb533a8afebe530d93a8987d68730410。承認済み独立変更管理方式と本番別承認の範囲は不変。R30原本欠落、RELEASE_GATE=HOLD。

## 1. 失敗と復元

報告 R22_R124_D4_R37C_MANAGEMENT_PG17_mcL41392.txt SHA256 e6099896acf924ddbba9d1e994b880daecb371aa3714e1779bd34e0ac4c23cee。AWS STS PASS、SSM転送14/14、最終試験失敗。既存registry/evidence回帰PASS、未承認導入拒否PASS。管理面rollback試験SQLの186行で trailing junk after numeric literal at or near 9a。原本 read_current_root_v1 の2つの正規表現終端が破損し、ACL検査とCOMMIT文が関数本体内に二重混入していた。文字列置換時のJavaScript置換特殊トークン（ドル記号とシングルクォート）の誤解釈と整合する。生成時の厳密な原因履歴は未保存。WORK_CLEANUP, STAGE_CLEANUP, R29_TEST_CLUSTER_CLEANUP, R23_DEV_SERVICES_RESTORED, HOST_RPM_BASELINE PASS。実DBアクセス・IAM変更なし。隔離クラスタ削除が確認されているため追加の破壊的rollbackは不要。R1の失敗したSQLは再利用禁止。

## 2. 修正と責務

新パッケージ growth-applied-delivery-key-management-storage-v2。正規表現の終端をリテラルで修復し、混入した二重ACL/COMMITのみ除去。R1 SQL SHA256 c7696ddb18f1b095342bd0d6deec101ace85ee6326d46147040f4011093c919a、R2 SQL SHA256 0c144bef308c781e48ab4209b94dc59e4d2da30d29cdad1a29acaf42799ef155。同一SQL関数・署名・証拠・ロック・所有者・管理面スキーマを維持し、実運用への権限付与なし。R1 SQLは未導入のため新規隔離クラスタに対する完全導入ファイルであり、既存本番への更新DDLではない。R1の9ファイルと0601277をSHA256で固定し、Git履歴改変・既存worktree上書きなし。

## 3. 再試験

既存561件＋管理面27件＋新規構造回帰3件=591件。正確なroot guard、唯一のCOMMIT/ACL、関数境界、破損再現と改変拒否を確認。展開21ファイルと必須26 markerを固定し、旧SQLや旧SSM計画を再送せず新規隔離実行。PG17未承認導入拒否、完全DDL rollbackと本導入、全7操作、ACL、旧root、取消・失効・消費、TLS実接続、並行単一消費、別TX拒否、停止後rollback、再起動、削除を再試験。構造回帰はPostgreSQL構文解析の代替ではない。AWS実行結果までPG17未検証。

## 4. 運用境界

R1実行報告は変更せず凍結。R2は新しいSSM plan、報告名と隔離publication。AWS認証は端末入力を専用にする。実承認者・実root・本番DB・実鍵・実runtime capability・外部停止フェンス・現Auth・V4任命・配送承認消費・AWS UIは別ゲート。
