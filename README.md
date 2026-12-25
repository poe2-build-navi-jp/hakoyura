# はこゆら（Wobble Box）

かたむく木の箱にブロックを積んで、横一列をそろえて消す対戦パズルです。ブラウザで遊べます（日本語・英語）。

**遊ぶ：** https://hakoyura.pages.dev/

名前は「箱がゆらゆら」から。

## ルール

- 箱は16×16マス。木のブロックを落とすと、置いた位置の重さで箱がかたむき、限界を超えると90°回ります。支えのないブロックは形のまま落ち、横一列そろうと消えます。
- 回った直後に消すと「回し消し」（スコア2倍、石を1こ多く送る）。止め釘で次の回転を1回止められます（最初3本）。
- 2列以上・連鎖・回し消しで相手に石（おじゃま）を送ります。来る石は自分の消しで相殺できます。新しいブロックを出せなくなったら負けです。
- 消すとフィーバーゲージがたまり、満タンで12秒間スコアと石が2倍。
- 6こに1こはアイテムつき：釘（止め釘+1）、爆（自分の石をくだく）、止（来る石を消して6秒落下停止）、回（相手の箱を強制回転）。

## モード

- CPUとたいせん：強さ3段階、CPUの性格は毎回ランダム（攻め・守り・バランス・れんさ）。
- ひとりで せりあがり：床から石がせり上がってきます。
- 今日のチャレンジ：3分間。日付ごとに全員同じブロックの順番。

## 操作

- スマホ：左右にフリックで移動（なぞると指についてくる）、タップで回転、上にフリックで逆回転、下にフリックで落とす。下のボタンは回転・落とす・釘。
- キーボード：←→移動、↓少し下げる、↑かXで回転、Zで逆回転、スペースで落とす、Cで止め釘、Pで一時停止、Mで音。

記録はブラウザの中（localStorage）にだけ保存します。広告・課金はありません。

## ファイルと公開

公開は Cloudflare Pages（プロジェクト `hakoyura`）で、公開URLは https://hakoyura.pages.dev/ です。公開するファイルは次の3つです。

- `index.html`：ゲーム本体
- `favicon.svg`：タブのアイコン（90°回転マーク）
- `logo.png`：ホーム画面のアイコンとリンクカードの画像（90°回転マーク）

`.nojekyll` は以前の配信用の空ファイルで、公開には使いません。

## English

**Wobble Box** is a falling-block battle puzzle you play in the browser. Drop wooden blocks into a box that tips with their weight; when it tips too far it spins 90° and everything tumbles. Clear rows, build chains and send stones to your rival.

**Play:** https://hakoyura.pages.dev/ (the game switches to English automatically when your browser is not set to Japanese; use the EN button to switch any time)

- Modes: Battle the CPU (Easy / Normal / Hard, a new rival personality every match), Solo: Rising stones, and Today's challenge (3 minutes, same pieces for everyone each day).
- Items: P Pin (+1 pin), B Bomb (smash your stones), S Stop (cancel incoming stones and freeze the fall), ↻ Spin (force your rival's box to spin).
- Touch: flick left or right to move (drag and the piece follows), tap to turn, flick up to turn back, flick down to drop. Buttons: Turn, Drop, Pin.
- Keyboard: ← → move, ↓ soft drop, ↑ or X turn, Z turn back, Space drop, C pin, P pause, M sound.

Records are kept only in your browser (localStorage). No ads, no purchases.
