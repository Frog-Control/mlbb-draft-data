# MLBB 正式サーバー パッチ履歴

Mobile Legends: Bang Bang の正式サーバー（Original Server）のパッチノート履歴。
アドバンスサーバーは含まない。

- `patches.json` — 2019〜2026年分の正式サーバーパッチ 122件（2019-06-27 〜 2026-12-24。2019年分6件、2020年分15件、2021年分17件、2022年分18件、2023年分13件、2024年分20件、2025年分18件、2026年分15件）
- 各パッチ：バージョン、日付、日本語要約、リワーク/新ヒーロー、バフ・ナーフ・調整（ヒーローごと、確認できた範囲でスキル名と数値 before → after）、装備・戦場・モード変更、出典URL、検索用テキスト（`search_text`、日英キーワード）
- 並び順：日付の新しい順
- `2.2.23-additional`（2026-12-02）はバージョン番号が変わらない追加バランス調整のため、別エントリにしている
- `2.2.38`（2026-12-16、シーズン43開始）はmlbbhubの正式サーバー版ページから収録。新ヒーローDori＋バフ27・ナーフ7・調整6。Sunの基礎HP・基礎物理攻撃力の変更は正式版パッチノートに記載がないが、ゲーム内ではLv1 HP2600・物理攻撃121（アドバンス値と一致）を確認済みのため、Sunのdetailに注記した。Obsidiaの基礎物理攻撃力120→112は正式版にも記載あり。
- `2.2.38-additional`（2026-12-24）はゲーム内「ステータス調整」告知スクショに基づき収録。バフ: Kaja・Karrie・Baxia、ナーフ: Xavier・Kalea・Marcel、調整: Freya。告知分に基礎ステータス変更はない。悟空（Sun）の基礎HP2600→2500・基礎物理攻撃121→114への巻き戻しは告知なし（無言変更）で、2026-12-25のゲーム内スクショで確認しナーフとして併記。外部パッチノートサイトでは2026-12-25時点で掲載を確認できていない。

## 注意点

- 数値は出典間で食い違うことがある（スキル行単位で数えるか、ヒーロー単位で数えるか等）。確認できなかったものは捏造せず、概要のみにしている。
- 2.2.23-additional の Mathilda / Popol and Kupa の数値は、正式サーバー原文が途中で切れているためアドバンスサーバー 2.3.36 からの推定。`detail` 内に注記あり。
- 2.2.23 の Masha スキル2 / Atlas の防御ボーナス、2.2.16 の Aulus / Argus のウルト数値は、mlbbcore が現行スキル文との不一致を注記している。`detail` 内に注記あり。
- 日付がソース間で1日程度ずれるものがある（2.1.95-adjustments、2.1.90、2.1.67、2.1.47、2.1.30）。`summary` 内に注記あり。
- 2025年中盤はバージョン表記がソース間でずれる（mlbbhubの2.1.18／1.9.99／1.9.90はFandomではいずれも1.9.91表記、mlbbhubの1.9.64bはFandomでは1.9.68）。バージョンと日付はmlbbhub一覧を基準とし、ずれは各パッチの `summary` に注記した。1.9.90の日付もmlbbhub 2025-06-18／Fandom 2025-06-15とずれる。
- 2025年分の一部は数値を確認できず概要のみにした箇所がある（例：1.9.90の装備14件の大半、2.1.18のRoaming Blessing再編の詳細数値）。該当箇所は `detail` / `items` 内に注記あり。1.9.42dはスキン命名修正のみ、1.9.42cはイベント告知のみで、ヒーロー変更はない。
- 2024年分もバージョン・日付はmlbbhub一覧を基準とした。1.9.20dはmlbb.toolsでは1.9.32表記・2024-11-06公開、1.9.20eは一部出典で1.9.34表記、1.8.78b／1.8.78cはFandomでは「Patch Notes 1.8.80」のFirst／Second Patchとして掲載され、表記がずれる。ずれは各パッチの `summary` に注記した。mlbbhubのADJ表示は年によってヒーロー＋装備＋エンブレムの合計だったりスキル行単位だったりするため、件数はヒーロー単位に統一し、数え方の違いを注記した。
- 2024年分の一部は数値を確認できず概要のみにした（例：1.9.20eのMiya、1.8.92のAlice／Gloo／Beatrix／Wanwan、1.8.92cはZhuxinの注記1件のみ確認）。1.9.20c・1.9.06c・1.9.06bはバグ修正のみ、1.8.78bはシステム最適化・バグ修正のみで、ヒーロー変更はない。Corrosion Scythe（1.8.66）の攻撃速度やVale（1.9.20d）のダメージ上限など、出典間で数値が食い違うものは両方を注記した。
- 2023年分もバージョン・日付はmlbbhub一覧を基準とし、Liquipediaを補完出典として数値・分類の突き合わせに使った（1.8.22・1.8.20b・1.8.20・1.8.08・1.7.82bではLiquipediaの詳細ページに到達できず未使用、その旨を各 `summary` に注記）。1.8.20bはFandomで「Balance Adjustment Patch Notes 1.8.20」、1.8.30b／1.8.20bは一部出典で大文字B表記。1.7.82bの日付は出典により2023-06-04／06-05と1日ずれる。mlbbhubのADJ表示はスキル行単位等のため、件数はヒーロー単位に統一し、数え方の違いを注記した。1.8.22はバグ修正のみでヒーロー変更はない。
- 2023年分の一部は数値を確認できず概要のみにした（例：1.8.44のValeリワーク後数値・Selena、1.8.20bのWanwan／Rafaela、1.7.94のChang'e／Eudora、1.7.58のGloo）。出典間で数値が食い違うもの（1.7.94のBenedetta旧値、1.7.82のAlpha、1.7.68のFredrinn等）は両方を注記した。Fandom転記ミス（1.8.08のAulus／Nana／Ling見出し、1.8.47のBalmond対象スキル等）は他出典で補正し注記した。
- ヒーロー名は現在の名称で統一した。2023年分では当時名称との違いはAamonが当時の出典で「Amon」と表記されていたケースのみで、該当箇所に注記し、検索キーワードにも両名称を入れた。
- 2022年分もバージョン・日付はmlbbhub一覧を基準とし、Fandom・ONE Esports・AllMeta等で補完・突き合わせた（Liquipediaは1.7.32b／1.7.32cのmlbbhub本文がLiquipedia適応と明記されている分を除き、詳細ページに到達できず・レート制限のため未使用、その旨を各 `summary` に注記）。日付はFandom等と1日ずれるものが多く（1.7.44系、1.7.32、1.6.84、1.6.72、1.6.66系、1.6.58等）、ずれは各 `summary` に注記した。mlbbhubのADJ表示は装備込み・スキル行単位等が混在するため、件数はヒーロー単位に統一し、数え方の違いを注記した。ヒーロー変更なしのパッチはない（最少は1.6.50bのBeatrix 1件）。
- 2022年分の一部は数値を確認できず概要のみにした（例：1.7.44のHanabiリワーク数値、1.7.32のFredrinn／Minotaur／Floryn／Gatotkacaの一部、1.6.94のリワーク3件のスキル数値、1.6.58のDiggie／Silvanna／Yinの一部）。出典間で数値・対象スキル・分類が食い違うもの（1.7.44のClaude対象スキル、1.7.20のPharsa／Julian／Natalia／Badang、1.6.94のPaquito対象スキル・Leomordウルト名、1.6.72のAamon／Badang分類表記等）は両方を注記した。
- 2022年分の名称の扱い：ヒーロー名は現在の名称で記録した。Aamonは1.6.72の当時出典で「Amon」表記（注記＋検索キーワードに両名称）。Edithは当時も正式サーバー出典ではEdith表記で、Phylaxは搭乗メカの名称だったため「当時はPhylax」とは書かず、その旨を注記し両名称で検索できるようにした。スキル名の変更・ゆれは、Vexanaリワーク前の旧スキル名（Necromancy Spell／Charmed Specter／Nether Snare／Cursed Oath）、Grockパッシブ名変更（Ancestral Gift→Earthen Force）、Badangスキル1（Qigong Fist／Fist Wind）、Yinスキル1（Charged Punch／Frenzy Strike）、Leomordウルト名（Phantom Steed／Phantom Seed）等をdetailに併記し、検索キーワードにも両名称が入るようにした。
- 2021年分もバージョン・日付はmlbbhub一覧を基準とし、Fandom・GamingOnPhone・ONE Esports・BlueStacks等で補完・突き合わせた。Liquipediaは1.5.46／1.5.38bで補完に使い、それ以外は該当ページを確認できないか429で到達できず未使用、その旨を各 `summary` に注記した。日付はFandom等と1〜3日ずれるものが多く（1.6.42は延期で12/21〜12/24表記が混在、1.6.34、1.6.10、1.5.96、1.5.88、1.5.78、1.5.70、1.5.62、1.5.52等）、ずれは各 `summary` に注記した。mlbbhubのADJ表示はヒーロー＋装備＋エンブレム等の合計を含むことがあるため、件数はヒーロー単位に統一し、数え方の違いを注記した。ヒーロー変更なしのパッチはない（最少は1.5.88bのEudora 1件）。
- 2021年分の一部は数値を確認できず概要のみにした（例：1.6.18のIrithel／Popol and Kupa／Natan／Moskov／Hanabi／Karrie／Clint／Yu Zhong／Hayabusa、1.5.88のGolden Staff／Wind of Nature／Winter Truncheon、1.5.78のNana／Paquito、1.5.52のBarats、1.5.62bのBeatrix／Argusの一部）。出典間で数値・分類が食い違うもの（1.6.26bのNana、1.5.88bのEudora、1.5.78のRuby、1.5.46のBrody／Carmilla等）は両方を注記した。Fandom本文に他パッチの内容が混在するもの（1.6.26、1.6.18）やアドバンスサーバー記事（1.6.34、1.5.78、1.5.52等）は正式サーバー分から除外し注記した。
- 2021年分の名称の扱い：ヒーロー名は現在の名称で記録した。Aamonは当時一部出典で「Amon」表記（1.6.42・1.6.34に注記＋検索キーワードに両名称）。EdithのPhylaxは搭乗メカの名称で旧名ではないため、その旨を注記し両名称で検索できるようにした。スキル名の変更・ゆれは、Baneスキル2（Rum→Ale→Sea Ink）、Grangerパッシブ（Caprice→Capriccio）、Beatrixパッシブ（Mecha Genius→Mechanical Genius）、Lesleyパッシブ（Lethal Shot／Lethal Damage）、Martisウルト（Decimate／Decimation）、Aulusスキル2（The Power of Axe／Cleaving Axe）、Minotaurパッシブ（Rage Mode／Rage Incarnate）、Alphaウルト（Spear of Alpha／Alpha, Charge!）、Winter Truncheon（現Winter Crown）、Estesスキル1（Blessing of the Moon Goddess／Moonlight Immersion）、Clintウルト当時名（Grenade Bombardment）等をdetailに併記し、検索キーワード／search_textにも両名称が入るようにした。
- 2020年分もバージョン・日付はmlbbhub一覧を基準とし、Fandom・公式原文転記（PinoyGamer等）・ONE Esports・GamingOnPhone等で補完・突き合わせた。Liquipediaは1.5.24bでmlbbhub本文がLiquipedia適応と明記されている分を除き、詳細ページを確認できず未使用、その旨を各 `summary` に注記した。日付・表記は出典とずれるものがあり（1.5.16は09-20／09-22、1.5.16bはFandomヒーロー履歴で1.5.18・10-12表記、1.5.08は08-25／08-24、1.5.24は10-25／10-26、1.4.60は03-18／03-17等）、ずれは各 `summary` に注記した。mlbbhubのADJ表示はヒーロー＋装備・新ヒーロー／リワーク等を含むことがあるため、件数はヒーロー単位（新ヒーロー／リワークのキット概要とバグ修正のみの収録を含む）に統一し、数え方の違いを注記した。1.4.94bはバグ修正・最適化のみでヒーロー変更はない。
- 2020年分の一部は数値を確認できず概要のみにした（例：1.5.38のHarleyパッシブ持続時間・Baratsパッシブ防御低下量、1.5.16のTigrealスキル1再設計の具体数値、1.4.86／1.4.76／1.4.70の一部、1.4.44のDyrroth）。出典間で数値・分類が食い違うもの（1.5.32のBrody／Esmeralda／Hunter's Knife、1.5.24のKhufra、1.5.16bのMiya、1.5.08のPopol and Kupa／Claude、1.4.86のLuo Yi／Ruby等）は両方を注記した。アドバンスサーバー分の混在（1.5.38、1.5.32、1.5.24b、1.4.50等）は正式サーバー分から除外し注記した。
- 2020年分の名称の扱い：ヒーロー名は現在の名称で記録した。Luo Yiはアドバンスサーバーでは当初「Yi」という名称で正式登場時に改名された旨を注記し両名称で検索できるようにした。スキル名の変更・ゆれは、Alice旧スキル名（Blood Ancestry／Flowing Blood／Blood Awe／Blood Ode→現Crimson Blood Banquet／Crimson Gleam／Doom Waltz／Throne of Ruin）、Alphaウルト（Spear of Alpha→現Alpha, Charge!）、Clint旧スキル2（Heel Rope→Trapping Recoil）、Baratsパッシブ（I AM BIG!→現Big Guy）、Yi Sun-shinウルト（Dauntless Fleet→現Mountain Shocker）、Natalia旧ウルト（Cold-blooded Strangling→The Hunt）、Karina／Lolita／Belerick／Badang／Masha等の旧スキル名、Grockパッシブ（Ancestral Gift→Earthen Force）、Badangスキル1（Qigong Fist→現Fist Wind）、Estesスキル1（Blessing of the Moon Goddess／Moonlight Immersion）等をdetailに併記し、検索キーワード／search_textにも両名称が入るようにした。装備名もWinter Truncheon（現Winter Crown）、当時のジャングル装備（Hunter's Knife／Curse Sword／Pillager Axe／Nimble Blade／Raptor Machete）、ローム装備の旧名等を併記した。
- 2019年分もバージョン・日付はmlbbhub一覧を基準とし、Fandom・公式原文転載（PinoyGamer等）・mlbbanalytics等で補完・突き合わせた。Liquipedia・mlbb.toolsでは2019年分の該当詳細ページを確認できず未使用（1.4.20はLiquipediaでリリース日のみ確認）、その旨を各 `summary` に注記した。日付・表記は出典とずれるものがあり（1.4.20はFandom一覧で10-17、1.4.06はFandom一覧で[Advance Server]表記、1.3.96はFandom一覧で[Advance Server]表記、1.3.90の転載記事公開日は06-29等）、ずれは各 `summary` に注記した。mlbbhubのADJ表示は本文欠落等でヒーロー単位の集計と一致しないことが多いため、件数はヒーロー単位に統一し、数え方の違いを注記した。1.3.90は表示最適化のみ4件で、Lylia・X.Borgは当時アドバンスサーバーのみのため正式サーバー分から除外した（正式導入は1.3.96）。1.4.36のPinoyGamer等転載、1.4.20のWanwan／Pharsa、1.4.06のValir／Baxiaなど、アドバンスサーバー分の混在は正式サーバー分から除外し注記した。
- 2019年分の一部は数値を確認できず概要のみにした（例：1.4.36のAlpha／Hildaのクールダウン旧値、1.4.28のKadita／X.Borgの具体数値、1.3.96のLightning Truncheon係数・Lolita旧値・Lunox／Leomordの減少量）。出典間で数値・内容が食い違うもの（1.4.36のX.Borg基礎HP、1.4.20のGord／Flameshot／Vengeance、1.4.06のBruno正式導入時期等）は両方を注記した。
- 2019年分の名称の扱い：ヒーロー名は現在の名称で記録した。Silvannaの称号（Imperial Knightress→現Imperial Knightess）、Lyliaの称号（Little Wizard→現Little Witch）とアドバンス告知時のスキル名（Shadow Crystal／Black Shoe→現Shadow Energy／Black Shoes）、Bruno旧スキル名（Flying Tackle→現Slide、Wave of the World→現Worldie）、Badang旧スキル名（Qigong Fist／Wind Fist→現Fist Wind、Fist Crack→現Fist Break）、Natalia旧ウルト（Cold-blooded Strangling→現The Hunt）、Lolita旧スキル名（Guardian's Bulwark→現Guardian's Reflection、Charge→現Power Charge）、Rafaela旧スキル1（Love Waves→現Light of Retribution）、Kaja旧スキル2（Lightning Bomb→現Soaring）等をdetailに併記し、検索キーワード／search_textにも両名称が入るようにした。装備名もDeadly Blade、Courage Mask／Awe Mask等の旧Roaming装備名、Raptor Machete／Beast Killer等の旧ジャングル装備名を併記した。
- 全件最終チェック（2026-12-15）：全120件でバージョン重複なし、日付降順維持、JSON有効、enrich.py再実行でハッシュ不変を確認した。名称変更ヒーローはhero／new_hero／revampが現在の名称で統一されていることを確認し、注記が不足していたBadangのFist Crack（1.8.92・1.7.68・1.7.08・1.4.76・1.4.70）、KajaのLightning Bomb（1.7.32・1.6.10・1.4.70・1.4.44）、Winter Truncheon（1.8.78）の計10件に現在の名称との併記を追加した。

## 出典

- mlbbhub.com/patch-notes
- mlbb.tools/patch-notes
- mobile-legends.fandom.com（Patch Notes）
- mlbbcore.com
- timesaver.gg/blog/mlbb-patch-notes（2.2.23 追加調整）
- mlbb.wiki、kazukiofficial.com、mlbbanalytics.com、Liquipedia、allmeta.gg、ONE Esports、gamingonphone.com、blooing.com、player.one、PinoyGamer、BlueStacks、HTH Gaming、Gamepur、Pocket Gamer、Spin.ph（2019〜2025年分の一部）
- 各パッチの `source_url` 参照

## 更新方法

新しい正式サーバーパッチが出たら `patches.json` の先頭にエントリを追加し、このリポジトリへ push する。バージョン番号が変わらない追加調整も、別エントリ（例：`2.2.23-additional`）として追加する。

## 引き継ぎ文書

メンテナンスを引き継ぐ場合は、まず [HANDOVER.md](HANDOVER.md) を読んでください。
データの正本、上書き禁止リスト、スコア仕様、更新運用がまとめてあります。
