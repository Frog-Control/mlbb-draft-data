# MLBB 正式サーバー パッチ履歴

Mobile Legends: Bang Bang の正式サーバー（Original Server）のパッチノート履歴。
アドバンスサーバーは含まない。

- `patches.json` — 2026年分の正式サーバーパッチ 13件（2026-01-28 〜 2026-12-02）
- 各パッチ：バージョン、日付、日本語要約、リワーク/新ヒーロー、バフ・ナーフ・調整（ヒーローごと、確認できた範囲でスキル名と数値 before → after）、装備・戦場・モード変更、出典URL、検索用テキスト（`search_text`、日英キーワード）
- 並び順：日付の新しい順
- `2.2.23-additional`（2026-12-02）はバージョン番号が変わらない追加バランス調整のため、別エントリにしている

## 注意点

- 数値は出典間で食い違うことがある（スキル行単位で数えるか、ヒーロー単位で数えるか等）。確認できなかったものは捏造せず、概要のみにしている。
- 2.2.23-additional の Mathilda / Popol and Kupa の数値は、正式サーバー原文が途中で切れているためアドバンスサーバー 2.3.36 からの推定。`detail` 内に注記あり。
- 2.2.23 の Masha スキル2 / Atlas の防御ボーナス、2.2.16 の Aulus / Argus のウルト数値は、mlbbcore が現行スキル文との不一致を注記している。`detail` 内に注記あり。
- 日付がソース間で1日程度ずれるものがある（2.1.95-adjustments、2.1.90、2.1.67、2.1.47）。`summary` 内に注記あり。
- 2025年以前のパッチは未収集。mlbbhub には古いパッチが113件ある。

## 出典

- mlbbhub.com/patch-notes
- mlbb.tools/patch-notes
- mobile-legends.fandom.com（Patch Notes）
- mlbbcore.com
- timesaver.gg/blog/mlbb-patch-notes（2.2.23 追加調整）
- 各パッチの `source_url` 参照

## 更新方法

新しい正式サーバーパッチが出たら `patches.json` の先頭にエントリを追加し、このリポジトリへ push する。バージョン番号が変わらない追加調整も、別エントリ（例：`2.2.23-additional`）として追加する。
