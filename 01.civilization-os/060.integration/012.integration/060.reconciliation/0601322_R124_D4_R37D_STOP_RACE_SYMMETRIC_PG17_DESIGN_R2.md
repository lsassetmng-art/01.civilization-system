# 0601322 R124 D4 R37D STOP RACE SYMMETRIC PG17 R2

## 目的・原本
R1 AWS報告 SHA256 `0e96dc620da7be34198c0ba60030a9129fccff436113f2159439f77e284f08f1`、SSM 32段階、最終command `8fa85696-6afb-4123-b13b-b2bbea219c2f`、終了0。Personaの終端停止確定、両方向の実停止競合rollback、管理面停止先行のPersona独立予約拒否、三停止証拠・37書込証拠がPASS。Civilization終端停止確定とfresh permit直接拒否は0601320の対象外であり、R2で補完する。
R1派生原本SHA256 `ce3f4c9d7159069d9f2f39b71c8d2281ada533526800cd04170314df5e0aa925`。R1設計・報告3件のGit保存 `a1e5f6ef7cbb3253bac79bc69041c3e6cefef990`、R1コード10件 `f0ddcd2df2a476f193c979f8376857d41ebc9356` 確認済。正常日CPB3は以前の成功証拠を保持し再確定しない。R1の停止済みfixtureを再開しない。

## 責任境界
既存二物理PG17.11クラスタと8独立サービスを新規隔離fixtureで再利用。追加は試験fixtureの派生、Civilization fresh permit証拠制御、照合・保存のみ。既存業務SQL・認可・停止SQL・署名契約・接続権限・実行サービスは変更しない。本番DB・本番Auth・実root・実鍵・実配送・IAM変更なし。EC2は既存Web3件の停止/復元でメモリを確保。通常UIは本試験範囲外。

## 直接試験
1. 正常六段階、回復六段階、予約・書込・COMMIT遮断、両方向停止競合rollbackを回帰。既存R1終端試験のPersona側の成功証拠はR1報告から継承。
2. 別のowner fixtureでCivilization write_source_receipt に必要な consume_intent、attest_intent を正式な経路で確定し、stage 2の署名済みpermitを発行。実owner TXの書込成功応答、明示ROLLBACK、独立読取で対象source/attempt/receipt不存在を確認する。同じpermitで停止後の `P0001 / R37C_C_PERMIT_STALE_FENCE` を必須にする。期限切れ、別SQLSTATE、別operation、COMMIT、再試行を拒否。両DBの時刻を前後照合。owner probeは独立サービス経由の発行拒否と別判定であり、直接owner probeを実運用の認可として使わない。
3. 独立8サービスで別々の2つのintentについて先行2段階を確定。stop-first側のstage 2を正規のlive authorityで事前検証し、対象operationの不存在を確認。terminal-write側のstage 2の最終確認後にPersona管理面停止TXとCivilization局所停止TXを起動し、双方の実ロック待機を立証。Civilization書込先行のCOMMIT確定・対向TX rollbackを独立照合。その後停止TX2件を確定し、管理面に待機していたstop-firstのCivilization対象issuerがrollback、対象operationの関連16表が不存在であることを確認。Persona局所停止を同一change_refで確定。3つの確定済み停止証拠を照合する。停止は一度限り。
4. R1からの追加書込は6件（terminalの変更で+2、stop-first前提で+2、owner probe前提で+2）。Persona32、Civilization11、計43。署名受付52（Persona38、Civilization14）、予約54、権限claim64、発行claim53、発行record52、送信claim48、承認19、Persona consumption intent13。既存の関連表・署名受付照合を維持し、再起動後に全43件、同じ三停止証拠、stop-first operation不存在、Civilization fresh permit発行/予約確定証拠と書込不存在を照合。R1の37件markerをR2の43件markerに置換し、混同しない。
5. 追加試験のみ最大75秒の操作有効期間、owner probeの承認寿命90秒。既存の120秒上限・観測期限・通常10秒の署名を維持。期限不足はHOLD。失敗時は隔離DB rollback/cleanup、Web3件復元。通信不明・停止不明の自動再送は禁止。

## 検証・保存
新規12件＋既存34件の合成応答回帰46件、派生7ファイルの構文検査、202必須markerの欠落拒否。AWS実機とは別。新規marker: R37D_STOP_WRITE_FIRST_CIVILIZATION_COMMITTED、R37D_STOP_FIRST_CIVILIZATION_INDEPENDENT_WAIT_DENIED、R37D_STOP_CIVILIZATION_FRESH_PERMIT_ROLLBACK、R37D_STOP_CIVILIZATION_FRESH_PERMIT_DENIED、R37D_STOP_SYMMETRIC_RESTART_EXACT_43。R1の成功報告と完了計画を事前照合する。Git保存は0601321/0601322と新規package `growth-applied-delivery-package-d-stop-race-symmetric-v2` のみに限定し、旧原本・HEAD/index保持。AWS実機・UI未実施。RELEASE_GATE=HOLD。
