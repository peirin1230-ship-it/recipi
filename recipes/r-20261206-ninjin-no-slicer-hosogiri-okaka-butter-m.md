---
listed: false
id: r-20261206-ninjin-no-slicer-hosogiri-okaka-butter-m
title: にんじんのスライサー細切り おかかバター蒸し
version: 1
supersedes: null
status: draft
created: '2026-12-06'
request: req-20261206-2141-gfn7
generated_by: {model: claude-code, prompt_version: 11}
type: dinner
servings: {adults: 2, kids: 1}
time: {budget: 0, planned: 13, active: 8, raw_estimate: 12, speed_factor: 1.05}
image_text: 細くそろったオレンジ色のにんじんが、バターでつやよく小鉢にこんもり盛られている。上にかつお節がふわりとのる。
dishes:
- {name: にんじんのスライサー細切り おかかバター蒸し, role: side}
equipment: [gas-l, pot20]
ingredients:
- {name: にんじん, qty: 1, unit: 本, grams: 150, pantry: にんじん, for: にんじんのスライサー細切り おかかバター蒸し, substitute: null, use_up: false}
- {name: バター, qty: 10, unit: g, grams: 10, pantry: バター, for: にんじんのスライサー細切り おかかバター蒸し, substitute: null, use_up: false}
- {name: 水, qty: 2, unit: 大さじ, grams: 30, pantry: null, for: にんじんのスライサー細切り おかかバター蒸し, substitute: null, use_up: false}
- {name: 醤油, qty: 1, unit: 小さじ, grams: 6, pantry: 醤油, for: にんじんのスライサー細切り おかかバター蒸し, substitute: null, use_up: false}
- {name: 砂糖, qty: 0.5, unit: 小さじ, grams: 1.5, pantry: 砂糖, for: にんじんのスライサー細切り おかかバター蒸し, substitute: null, use_up: false}
- {name: かつお節, qty: 2, unit: g, grams: 2, pantry: かつお節, for: にんじんのスライサー細切り おかかバター蒸し, substitute: null, use_up: false}
tags: [副菜, にんじん, スライサー, バター, 子ども取り分け]
salt: {total_g: 1.0, adult_per_serving_g: 0.45, kid_g: 0.05}
kid: {rule: separate, cut: にんじんを 1cm の長さに刻む, note: 蒸して柔らかくなった段階（醤油の前）で取り分ける。バターの甘い香りだけで食べやすい。冷ましてから出す}
keep: {fridge_days: 2, freezer: true, reheat: レンジ 600W で 1 人分 40 秒。湯気が立つまで}
timeline:
- {minute: 0, lane: hands, text: にんじんをスライサーで 1.2mm 細切り}
- {minute: 4, lane: gas-l, text: 鍋でバターとにんじんを炒める（中火）}
- {minute: 5, lane: gas-l, text: 水を入れて蓋、弱火で蒸す}
- {minute: 9, lane: hands, text: 子どもの分を取り分ける}
- {minute: 10, lane: gas-l, text: 醤油・砂糖を絡める}
- {minute: 11, lane: hands, text: 小鉢に盛ってかつお節}
- {minute: 12, lane: hands, text: できあがり}
steps:
- dish: にんじんのスライサー細切り おかかバター蒸し
  n: 1
  title: にんじんを細切り
  kind: prep
  tag: cut
  minutes: 4
  start: 0
  heat: null
  text: にんじん 1 本の皮をピーラーでむき、スライサー（1.2mm 細切り）で細切りにする。
  cue: 細切りの長さがそろい、太い切れ端が無い
  caution: スライサーは最後の 2cm を包丁で切る（指を守る）
  timer: null
  kid: null
  ingredients: [にんじん]
- dish: にんじんのスライサー細切り おかかバター蒸し
  n: 2
  title: バターで炒める
  kind: heat
  tag: stir-fry
  minutes: 1
  start: 4
  heat: {equipment: gas-l, level: 中火}
  text: 鍋（pot20）を中火にかけ、バター 10g を溶かしてにんじんを入れ、1 分炒める。
  cue: バターが泡立ち、にんじん全体につやが出る
  caution: null
  timer: null
  kid: null
  ingredients: [バター]
- dish: にんじんのスライサー細切り おかかバター蒸し
  n: 3
  title: 蓋をして蒸す
  kind: wait
  tag: simmer
  minutes: 4
  start: 5
  heat: {equipment: gas-l, level: 弱火}
  text: 水 大さじ 2 を入れてすぐ蓋をし、弱火で 4 分蒸す（レンジより鍋で蒸した方がにんじんが柔らかくなる）。
  cue: 菜箸でつまむとくたっと曲がり、芯の固さが無い。水けがほぼ無くなる
  caution: null
  timer: 240
  kid: null
  ingredients: [水]
- dish: にんじんのスライサー細切り おかかバター蒸し
  n: 4
  title: 子どもの分を取り分ける
  kind: prep
  tag: kid
  minutes: 1
  start: 9
  heat: null
  text: 火を止めずに、子どもの分（1/5 ほど）を小皿に取る。
  cue: 取り分けた分が湯気を立てている
  caution: null
  timer: null
  kid: 1cm の長さに刻み、冷ましてから出す
  ingredients: []
- dish: にんじんのスライサー細切り おかかバター蒸し
  n: 5
  title: 醤油と砂糖を絡める
  kind: heat
  tag: season
  minutes: 1
  start: 10
  heat: {equipment: gas-l, level: 弱火}
  text: 醤油 小さじ 1 と砂糖 小さじ 1/2 を加えて全体を混ぜ、火を止める。
  cue: 汁けが無くなり、にんじんに薄く色がつく
  caution: null
  timer: null
  kid: null
  ingredients: [醤油, 砂糖]
- dish: にんじんのスライサー細切り おかかバター蒸し
  n: 6
  title: 盛ってかつお節
  kind: serve
  tag: serve
  minutes: 1
  start: 11
  heat: null
  text: 小鉢に盛り、かつお節 2g をのせる。
  cue: かつお節が湯気でゆらゆら動く
  caution: null
  timer: null
  kid: null
  ingredients: [かつお節]
cleanup:
  dishwasher: []
  hand: [pot20]
  note: スライサーの刃は流水でブラシを使って手洗い
photo: null
stats: {cooked: 0, r_avg: null, f_avg: null, last: null}
detail: full
together: [r-20261206-banamei-ebi-to-tamago-no-fuwafuwa-chuka-]
---

一緒に作る: `r-20261206-banamei-ebi-to-tamago-no-fuwafuwa-chuka-`（1 レシピ 1 品。副菜・汁物は別のレシピ）

## 段取り表（13 分）

| 分 | ガスコンロ左 | 手 |
|---|---|---|
| 0 |  | にんじんをスライサーで 1.2mm 細切り |
| 4 | 鍋でバターとにんじんを炒める（中火） |  |
| 5 | 水を入れて蓋、弱火で蒸す |  |
| 9 |  | 子どもの分を取り分ける |
| 10 | 醤油・砂糖を絡める |  |
| 11 |  | 小鉢に盛ってかつお節 |
| 12 |  | できあがり |

## 材料（大人 2・子 1）

| 材料 | 量 | 用途 | 在庫名 |
|---|---|---|---|
| にんじん | 1 本（150g） | にんじんのスライサー細切り おかかバター蒸し | にんじん |
| バター | 10 g | にんじんのスライサー細切り おかかバター蒸し | バター |
| 水 | 2 大さじ（30g） | にんじんのスライサー細切り おかかバター蒸し | — |
| 醤油 | 1 小さじ（6g） | にんじんのスライサー細切り おかかバター蒸し | 醤油 |
| 砂糖 | 0.5 小さじ（1.5g） | にんじんのスライサー細切り おかかバター蒸し | 砂糖 |
| かつお節 | 2 g | にんじんのスライサー細切り おかかバター蒸し | かつお節 |

塩分: 合計 1.0g ・ 大人 1 人分 0.45g ・ 子ども 0.05g

## 手順

### にんじんのスライサー細切り おかかバター蒸し
1. **にんじんを細切り（4 分 / prep）** にんじん 1 本の皮をピーラーでむき、スライサー（1.2mm 細切り）で細切りにする。
   - 材料: にんじん 1 本（150g）
   - 目安: 細切りの長さがそろい、太い切れ端が無い
   - ⚠ スライサーは最後の 2cm を包丁で切る（指を守る）
2. **バターで炒める（1 分 / heat）** ガスコンロ左・中火 鍋（pot20）を中火にかけ、バター 10g を溶かしてにんじんを入れ、1 分炒める。
   - 材料: バター 10 g
   - 目安: バターが泡立ち、にんじん全体につやが出る
3. **蓋をして蒸す（4 分 / wait）** ガスコンロ左・弱火 水 大さじ 2 を入れてすぐ蓋をし、弱火で 4 分蒸す（レンジより鍋で蒸した方がにんじんが柔らかくなる）。
   - 材料: 水 大さじ 2（30g）
   - 目安: 菜箸でつまむとくたっと曲がり、芯の固さが無い。水けがほぼ無くなる
   - ⏱ 4 分
4. **子どもの分を取り分ける（1 分 / prep）** 火を止めずに、子どもの分（1/5 ほど）を小皿に取る。
   - 目安: 取り分けた分が湯気を立てている
   - 🍼 1cm の長さに刻み、冷ましてから出す
5. **醤油と砂糖を絡める（1 分 / heat）** ガスコンロ左・弱火 醤油 小さじ 1 と砂糖 小さじ 1/2 を加えて全体を混ぜ、火を止める。
   - 材料: 醤油 小さじ 1（6g）・砂糖 小さじ 1/2（1.5g）
   - 目安: 汁けが無くなり、にんじんに薄く色がつく
6. **盛ってかつお節（1 分 / serve）** 小鉢に盛り、かつお節 2g をのせる。
   - 材料: かつお節 2 g
   - 目安: かつお節が湯気でゆらゆら動く

## 子どもの分

- 取り分け: separate ・ 大きさ: にんじんを 1cm の長さに刻む
- 蒸して柔らかくなった段階（醤油の前）で取り分ける。バターの甘い香りだけで食べやすい。冷ましてから出す

## 保存・翌日

- 冷蔵 2 日 ・ 冷凍 可
- 温め直し: レンジ 600W で 1 人分 40 秒。湯気が立つまで

## 片付け

- 食洗機: —
- 手洗い: 鍋
- スライサーの刃は流水でブラシを使って手洗い

## 作ったときのメモ

