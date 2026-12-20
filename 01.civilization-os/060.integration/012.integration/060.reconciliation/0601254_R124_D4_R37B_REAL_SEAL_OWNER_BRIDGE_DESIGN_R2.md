# R124-D4 R37B — 実日seal観測接続・隔離統合設計 R2

2026-12-20 JST / RELEASE_GATE=HOLD / R30原本未回収。R1を置換せず履歴保存。

## 1. 障害記録と確認済み原本
- R1 AWS報告 R22_R124_D4_R37B_REAL_SEAL_OWNER_PAIR_ePa7nTQz.txt SHA256 77a6d114fc92594ef7c6a5b6082d79860770f355af115f8e045b483560854052: 27–34行で凍結原本・SQL・6 seal PASS、独立検証 AssertionError。35–50行でclone削除、凍結原本・サービス・runtime不変、HOLD、exit 2。本番接続なし。R37A単独PASSは維持。
- 原本取得 R37O_R2_SOURCE_odLlf38X.txt SHA256 8732b968c31c68212042ea019f0a12ee0b9410f440386abfe7a545cf959e251a: 7、26–27行。元署名観測 digest は sha(canonicalize(evidence))。R1 derive-source は JSON.stringify(original.evidence) を使用していた。直列化契約の不一致は確定、R1で落ちた具体的assertはログ不足で未確定。
- R1設計 SHA256 0578bf7e10f60f6894abefe7960c31d3a37eb6a3d9a473d022ab9128357b6e37、R1 runner SHA256 467976f21edd4e0fc5f5de62f172fc5081868187e30f413b2bef5a20767f6a9d。R33 source verifier 5d78c1b9ec4089b26a8138ad9e9ef33bc6e039b17717f993a6976f2f8030fe1d、元署名原本 9afd12d6c45d5119dbc5cfceea45f498ad1b88b7733b56da9250b849dfddbbbe、canonicalizer d7a30813c2708531a950fd91f3729d5c9bd3260a86ad8b8dc2d4b9d1d2c7edae、wire-fidelity 1668173cf24e6d8b5d2005b16a7b896d74181b9373bf185a0d9a5e184a3d8834 はR33 capture固定値。

## 2. 恒久修正
- R33元署名検証成功後に、同じ event-signature.mjs の canonicalize を直接呼ぶ。helperは元署名観測の返却digestとUTF-8バイトを照合し、完全一致のみ許可。digestを再定義しない。元署名evidenceの正本、source/receiver DB bytes、sealの既存JSON直列化、既存署名契約は変更しない。
- 派生source verifierに固定原本からのみ変更を追加し、clone内でも元署名とcanonicalizerのSHA256を検証。観測対象、独立seal、署名検証、受信側正本、再起動、輸送未解決拒否、cleanup/HOLDの既存契約を維持。
- AWS送信前、TermuxでR33と同じ3ファイルを固定照合・一時コピーし、実canonicalizeによる5件回帰（R1方式のdigest不一致を含む）を必須とする。環境内自己試験は代替の整列fixture関数で5件を試験し、実canonicalizer試験とは区別。既存署名52件、owner bridge 12件。AWSで実元署名観測の同一バイト確認を必須成功markerとする。
- 安全診断は固定エラー名と派生ファイルの行・列のみ。assertの実値、鍵、署名、証拠本文は出力しない。R2の実行stateをR1から分離し、global pending lockは共有。未確定送信の再送禁止を維持。

## 3. 永続保存・非対象
新規設計書、独立R2試験package8ファイルのみを保存し、R1、R33、R37A、R37BC、既存作業を上書きしない。R1設計・コードは履歴として維持。設計保存と実装保存後にAWS隔離試験。実日sealと模擬owner鍵による観測統合であり、有効任命による正常書込・実Auth・消費・復旧権限・物理分離・AWS UIは未実証。本番DB/鍵/権限を変更しない。

## 4. 新規パッケージ固定SHA256

```text
c5780c05ba59b48aa58cf77d812238ce6399dd30f00293cd3a5785674b60fdd6  README.md
d8896298732aeb341e34435742d7078eadf6881794fd0fb8e30504b1b3fd72c5  derive-runner.cjs
cfddbe76eb1c2837bfddcc24a026627a69acf78ad59adbee3436420b374be5f0  derive-source.cjs
57925018808b010851bf412a55765cf5272e5b9001a59075675ae8c0dbf7c608  observe-fixture.mjs
93913fbed41bf3ce7ca49dd4156c8129a71e10277991b57a3d9a0e11da983366  owner-bridge.mjs
2bd93f0b2741c146634714de937c269f1f407cd0c9c6a245e23454b2ece109bb  owner-bridge.test.mjs
91615bc110623adeca17bf59372bf016d9cb1943a3639e054f052a28c873e4fd  original-observation-bytes.mjs
c7542d63bd2ba2d30a85d4663acad4c0c104a1f06a9183b472b524b70f8e32b5  original-observation-bytes.test.mjs
```
