# R124-D4 R37 原本照合・実装境界メモ

2026-12-19 / READ ONLY / RELEASE_GATE=HOLD

## 実施証拠
- 受領した tar.gz 内は R35/R36 の2本。R30原本は未収録。
- R35/R36 `bash -n` および `--self-test` を隔離ローカル環境で実行、終了コード0。
- R35: 8 storage + 13 observation + 14 auth classifier + 10 envelope groups PASS。
- R36: 9 review + 8 appointment + 105 signature + 14 auth classifier + 10 envelope groups PASS、分割転送試験PASS、R31 10/R36 16 payload hash PASS。
- R35/R36の共通5原本 `applied-approval.mjs`, `applied-evidence.mjs`, `applied-owner-observation.mjs`, `review-storage-record.mjs`, `review-approval-storage.sql` のバイト一致。
- AWS・DB・IAM・Gitへ接続なし。R35/R36入力を変更していない。

## 原本のSHA256
b87c983022a8be623372827be72b12cb9390a66174b830220e3a74d205b99826  R124_D4_R35_APPLIED_REVIEW_STORAGE.sh
f0246befea1e2aaabd13cc677c09a095ed3a7ab9eeb2627f7fee1f5fae1e56a9  R124_D4_R36_APPLIED_REVIEW_AUTHORITY.sh

## 原本から確定した制約
- R31_REVIEW.md（R36内包、行1343付近）：未seal審査は許可、承認は拒否。seal取得後に現在証拠を再観測し、新しい審査を作る。旧審査の書換えは禁止。署名結果は非終局。人間の審査/承認鍵、観測2鍵、receipt鍵を分離。承認署名は120秒以内。
- R35 review-approval-storage.sql（R36内包1470–1584）：追記専用review/approval、round_id UNIQUE、承認1件/review、decision_id UNIQUE。prepare_approval_row_v1 は未封印審査を拒否し、同一証拠/round/receipt/有効期限、別binding/Civ/Persona/任命/鍵を要求。seal bytesのSHA256一致はseal真実性の独立検証とは異なる。消費テーブルはこのDDLに存在しない。
- R36 review-write.sql（1643–1688）：validate_unsealed_review_v1 は seal_validation_sha256 のJSON nullを必須にし、runtimeへのGRANTは未封印審査check/record/recheckの3関数のみ。
- R36 review-write-service.mjs（1690–1720）：署名・Auth・Persona/Civ権限を検証して単一Persona commit。結果不明時は自動再試行しない。分散原子性の保証なし。
- R36_REVIEW.md（1868付近）：模擬署名観測の隔離TLSのみ。実Auth、独立seal、物理別DB、正式承認は未検証。

## R37に残る設計入力
R30承認済み設計原本（R124_D4_R30_APPLIED_DELIVERY_RESOLUTION_CONTRACT.md）未取得。独立sealの検証・発行/保管主体、正式承認消費・intent/source receipt/completion/exceptionの正本所有者とキー、失敗・再開・結果不明の遷移は原本で確定させる。未封印review/roundの後付け昇格を禁止し、新しい封印後reviewへ接続する。R31/R35/R36原本は置換しない。

このメモは原本照合記録であり、R30の代替設計書でもR37実装の承認でもない。
