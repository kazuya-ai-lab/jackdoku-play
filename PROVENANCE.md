# Distribution Provenance

このリポジトリの`index.html`は、Private開発リポジトリで検証済みとなったPlaytest Package ArtifactをそのままWeb配布へ昇格したものです。

## Current distribution

- Source repository: `kazuya-ai-lab/jackdoku` (Private)
- Source `main` commit: `4ba4e316f2173882ff78fd372ee123aa73bfab71`
- Source change: `feat(puzzle): レベル7,000まで拡張 (#44)`
- Playtest Package run: `#26`（success）
- Playtest Package workflow run ID: `47913285162`
- Artifact ID: `16101517590`
- Artifact: `Jackdoku.html`
- Artifact size: `4316988 bytes`
- Artifact SHA-256: `d661a888f36a858439d39b500a20c2bd17dc9299532efcd75e691dabe9256494`
- Artifact Git Blob SHA-1: `1908f69264bec07ee06b53f727c03fc12ed30fa8`
- Playable levels: `7000`
- Board progression: `5x5`〜`9x9`
- Level 161〜7000: `9x9`
- Level 1〜200 Published prefix SHA-256: `9fc0e8c60ca3695f667c08bd54b049d8cfcb2c302cb9b5cd7dab5e4dc6c0681b`
- Level 1〜5000 Compatibility prefix SHA-256: `eb99b37af8caeca69f639d3bbbafbdf2f946096e0a8c9f52bf729a603f17174d`
- Primary input: Single Tap / Click = ×, Double Tap / Double Click = Jack, Swipe / Drag = bulk ×
- Single Tap arbitration window: `200ms`
- Level Select: 50件Paging / 140 pages
- Text selection: ゲームUIで抑止（Touch calloutも抑止）
- Display theme: system / light / dark、設定値をSave v2に互換保存
- Light board: 外枠とRegion境界4方向を各辺CSS 3px→1.5px、通常Cell gridを1px→0.5pxへ半減。Region境界は隣接セルが両側へ描画。Darkの線幅・配色は維持
- Dark board: 9色を眩しさを抑えた中間暗色（L*約43〜45、平均相対輝度は前版比で約72%減）に変更。Regionの色相差・×とのコントラストを確保。外枠とRegion境界は3px・#98a6b0、×は#e4e8e8。眼精疲労軽減の実感は実機で評価する
- Responsive gameplay: Smartphone portrait / 低背DesktopでLevel、Dogs、Controls、Tutorial、Helpを省略せずViewport高さへ収める
- Scroll behavior: コンパクトスマホ画面のページスクロール / Bounceを抑止。Dialog内スクロール、ピンチ拡大、低背画面Fallbackを維持
- Distribution target: `index.html`

## Promotion rule

1. Private開発リポジトリの`main`からPlaytest Packageを生成する。
2. Automated VerificationがGreenであることを確認する。
3. ArtifactのSHA-256を確認する。
4. Artifactを内容変更せず`index.html`としてこのPublic配布リポジトリへ昇格する。
5. Source commit / Artifact digestを本ファイルへ記録する。
6. Human Review後、Squash Mergeする。

Web配布用の都合でゲーム内容を直接編集しない。修正が必要な場合はPrivate開発リポジトリへ戻して検証し、新しいAccepted Buildを再昇格する。
