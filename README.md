# goal-polisher

AI と一緒に決めるゴール・目的・価値・課題を、長い初版から始めて、芯だけの20字前後の一文へ磨いていくスキルです。どの AI にも渡せます。

ゴールは、最初は分からないことが前提です。最初から正しい一文を当てようとせず、やりとりの中で削る・足す・入れ替えるを繰り返して、芯の部分を見つけます。

スローガン・キャッチコピー・芸術的な文章には向きません。

## 使い方

[Agent Skills](https://agentskills.io/specification) の形式（`SKILL.md` ＋ `assets/`）で書いてあります。

- Claude Code: `goal-polisher` フォルダごと `~/.claude/skills/` に置きます。ゴールを決める場面で自動で使われます。「goal-polisher でゴールを決めて」と頼んでも動きます。
- ほかの AI: `goal-polisher/SKILL.md` の本文を、AI への指示に貼ってください。
- ゴールを書く場所が決まっていなければ、`goal-polisher/assets/goal-template.md` の欄を使ってください。

## ファイル

- `goal-polisher/SKILL.md` ― ゴールの磨き方（AI が従う決まり）
- `goal-polisher/assets/goal-template.md` ― ゴール・版・自信度・版の記録を書く欄

## 20字の出典

このやり方は、Zettelkasten のパーマネントノートのタイトルを20文字前後で付ける規則から来ています。20字前後という目安は、浅田すぐる『すべての知識を「20字」でまとめる 紙1枚！独学法』から借りています。日本語は20字あれば伝えたい内容を表せる、20字に近づかないときは主題が2つ以上混ざっている、という考え方です。

## ライセンス

MIT です。書き換え・再配布・仕事での利用も自由です（[LICENSE](LICENSE)）。
