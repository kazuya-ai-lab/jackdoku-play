# jackdoku-play

Jackdokuのスマートフォン・Web配布用リポジトリです。

開発ソースはPrivateリポジトリ`kazuya-ai-lab/jackdoku`で管理し、このPublicリポジトリには検証済みの生成物と配布メタデータのみを配置します。

## Play

https://kazuya-ai-lab.github.io/jackdoku-play/

## Distribution policy

- ゲーム実装はこのPublicリポジトリで直接修正しません。
- Private側でBuild / Test / Distribution Checkを完了したArtifactだけを昇格します。
- `PROVENANCE.md`にSource commit、Workflow Run、Artifact digestを記録します。
- `Verify Distribution` Workflowで`PROVENANCE.md`のSHA-256と`index.html`実体を照合します。
- GitHub Pagesは`main` / `/(root)`から配信します。

## Current distribution

- Source: `kazuya-ai-lab/jackdoku` `4ba4e316f2173882ff78fd372ee123aa73bfab71`
- Source change: PR #44 `feat(puzzle): レベル7,000まで拡張`
- Source workflow: Playtest Package Run #26（検証成功）
- Playable levels: 7,000（Level 5,001〜7,000を追加）
- Board progression: 5×5〜9×9
- Level 161〜7,000: 9×9
- Level Select: 50件Paging / 140 pages
- Save v2: 公開済み5,000問の問題と順序を維持。Level 5,000の途中セーブから再開でき、クリア後に5,001を解放
- Single Tap / Click: ×（Double Tap判定待機 200ms）
- Double Tap / Double Click: Jack Russell Terrier
- Swipe / Drag: ×を一括入力
- 入力Mode切替Button: 非提供
- Right Click: Jack Russell Terrier（PC）
- Text selection: ゲームUIで抑止（Touch calloutも抑止）
- Theme: 端末設定に追従 / ライト / ダーク（設定をSave v2へ保存）
- Light board: 外枠・Region境界をCSS 3px→1.5px、通常Cell gridを1px→0.5pxに調整（ダークモードは従来どおり）
- Dark board: 眩しさを抑えた低輝度・色相の異なる9色へ変更。外枠とRegion境界は柔らかいスレートグレー #98a6b0、×はオフホワイト #e4e8e8。境界線の幅3pxを維持
- Compact layout: スマホ縦画面・低背PCでHeader / Level / Dogs / Board / Actions / Tutorial / Helpを残して画面高さに収める（極端に短い画面はスクロール許容）
- Scroll control: 1画面表示中は盤面外の縦スワイプによるページ移動・跳ね返りを抑制。Dialog内スクロールとピンチ拡大を維持
- Hint: Player UIでは非提供
- Status: `Level / Dogs`のみ（TREATS / TIMEなし）
- Artifact size: 4,316,988 bytes
- Artifact SHA-256: `d661a888f36a858439d39b500a20c2bd17dc9299532efcd75e691dabe9256494`
- Pages deployment: PR Merge後に`main`から自動再配信
