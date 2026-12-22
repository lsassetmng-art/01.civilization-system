# R124-D4 R37C — 独立承認setの外部固定・世代管理契約 R1

2026-12-22 JST。0601267 A/B/C の正式実装・隔離検証GO、実root設定・実grant発行・実鍵発行・本番導入は別承認。0601275の独立承認経路未証明HOLDを維持する。今回の代替経路は提案・隔離用正式契約であり、実運用経路の採用承認ではない。R30原本未回収。

## 1. 固定根拠

- 0601274 管理面詳細設計 commit 7d24fd5fa0fcff2dde20613fbc939f9f9c025c8b SHA256 6f9bc056a7cac8ec8655537daff1fcb7828e192d2f92f3743064cf89fa7e5b1f。
- 0601275 独立承認署名契約 commit 6eb68a9113b3710a8cbeceb6cf4fd20ac0f051ea SHA256 62e2185d02313363f868db8210af5ad305af84efdbb3e565c5c041141c196b2f、実装 98a397925d04393d3ff35dc59e496bdfc159b113。515件単体/静的契約試験・実装3ファイル保存PASS（ユーザー実行報告）。既存同等独立承認経路は未証明であり不存在とは判定しない。再度の全件検索を行わない。
- 既存 authority.mjs の approvalSetDigest / verifyManagementApproval と厳密shapeを再利用。旧契約や鍵registryは変更しない。新package growth-applied-delivery-approval-set-pin-v1。

## 2. 推奨代替経路（採用の明示承認待ち）

独立したオフライン変更管理で承認setを確定し、アプリ外の保護された設定経路から正確なmanifest digestと現世代を渡す。ハッシュ一致は真正性の根拠そのものではない。別の信頼済み設定経路がなければ攻撃者はmanifestとdigestを同時に差替えられる。実設定は未構成。既存の同等経路の確実な証拠が得られた場合は再利用を優先し、新たな正本を作らない。

- 初期設定：組織が指定する独立の変更管理責任者二名が本人・職務・用途・公開鍵指紋を別経路で照合し、承認setのmanifestの実バイトと変更承認記録を確認する。少なくとも設定する承認者自身の自己申告・自己署名だけでの設定は禁止。鍵の保有確認と真正な本人/現binding確認を行う。root/運用鍵/管理者grantとは権限を分ける。具体の責任者、既存の変更管理手段、IAM/保護ストアを確認し別承認で指定する。新しい実鍵・アカウントは作成しない。
- 現setの正本：独立管理面が単一の current pin と履歴を保護する。PersonaOS業務DBは検証済み証拠の参照/digestを保持し、独立管理面を複製しない。runtime/HTTP/DB owner/現root/現承認者の署名だけではpinを変更できない。変更管理の監査原本を保護し、読取権限・変更権限を分ける。
- 変更：同じdeployment・set IDで世代を+1、直前manifest digestを固定。次世代は独立に承認した新pinを要求し、旧setの署名だけで昇格しない。保護ストアのCAS/同時更新拒否と永続high-watermarkが必須。旧世代へのrollback禁止。バックアップ復元時も外部high-watermarkと一致しない場合はHOLD。
- 停止：独立管理面が現世代を無効化し、読取失敗・不明・期限外は拒否。停止済み世代を再有効化しない。復旧は独立承認した次世代のみ。実運用で緊急停止を誰が発動可能かは別承認。旧rootや未消費操作を自動復活させない。root/grant/operationを再検証し必要なら取消・再発行する。停止と書込の競合はライフサイクル排他・同一TXまたは同等の証明済みフェンスが必要。外部ストアとの原子性を仮定しない。

## 3. 今回の純粋契約

manifest固定9項目：version=persona-r37c-approval-set-release-manifest-v1, deployment, approval_set_id, approval_set_version, approval_set_sha256, prior_manifest_sha256, approved_change_sha256, valid_from_epoch, valid_until_epoch。canonical SHA256 は UTF8 domain + NUL + UTF8 JSON固定順配列。第1世代のみprior=null、以降は直前digest。変更承認記録digestは外部真正性検査を前提とする。configは0601275の6項目、承認者各5項目のまま、既存関数でEd25519公開鍵・本人独立性を検証する。

trustedPin固定5項目：deployment, approval_set_id, approval_set_version, manifest_sha256, enabled。protected current state由来であり要求入力から生成禁止。`bindCurrentApprovalSet` は厳密shape・全識別子・policy digest・manifest digest・enabled・時刻窓を照合。`verifyApprovalSetTransition` は独立確認済みの空正本(null)からの初期化または現世代からの+1/直前digest連結を確認。nullを読取エラーの代用にしない。`verifyPinnedManagementApproval` は既存7domain二者署名契約を呼び出し、署名期限がmanifest期間内であることも検証する。成功は候補証拠であって設定/実行認可ではない。返却フラグはfalse。全レコード固定shape、proxy/getter拒否、deep freeze。保護pinと現状態を入力する純粋契約は、その出所の真正性・現在性・停止の永続性・CAS・現権限を保証しない。信頼済み構成点だけから呼出し、確定直前再読取。実運用活性化なし。

## 4. 次の一括物理実装に必要なGO条件

代替方式の採用承認（隔離実装に限定）または既存同等経路の証明。独立設定経路の実物と責任分離を設計記録し、実運用においては保護ストア・制御権限・現世代・停止フェンスを実証する。隔離PG17では合成設定のみ。0601274のroot_revision/retirement, grant/revocation, operation/cancellationと二者承認証拠の単一消費、既存authorization_consumption連結、専用owner/ACL/RLS・同一TX・lock order、独立root/grant/operationの最終照合と固定TLSを一括実装/検証する。承認set変更/停止と書込の同時競合、旧set・旧root拒否、欠落pin・再起動・復元・不明commit・MFA/本人変更・既存registry回帰をAWS隔離で検証。実際の設定変更・発行・本番適用は別承認。AWS UIは後続実装にUIがある場合の必須検証。

## 5. 保存・検証

既存515件と新規46件（固定pin差替え、policy/manifest改変、停止、期限、初期化/更新/巻戻し候補、世代/前証拠、既存署名契約接続）を合計561件実行。旧56ファイルを照合して新規3ファイルのみ保存。設計書・実装を別commit、既存HEAD/index/worktreeを保全。実blob SHA256を算出。実独立承認経路・保護ストア・DB・AWS・Authは未実装/未検証。R37C_EXISTING_INDEPENDENT_APPROVAL_ROUTE=NOT_PROVEN / R37C_APPROVAL_ROUTE_FALLBACK=PROPOSED / R37C_AUTHORITY_DB_GO=HOLD / RELEASE_GATE=HOLD。
