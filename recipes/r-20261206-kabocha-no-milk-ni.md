---
id: r-20261206-kabocha-no-milk-ni
title: かぼちゃのミルク煮
version: 1
supersedes: null
status: draft
created: '2026-12-06'
request: req-20261206-2137-dutm
generated_by: {model: claude-code, prompt_version: 11}
type: dinner
servings: {adults: 2, kids: 1}
time: {budget: 0, planned: 16, active: 8, raw_estimate: 16, speed_factor: 1.05}
image_text: 黄色いかぼちゃがほんのり白いミルクの煮汁に包まれ、角が少しほどけてとろりとしている。バターの艶がのる。
dishes:
- {name: かぼちゃのミルク煮, role: side}
equipment: [gas-l, pot20]
ingredients:
- {name: かぼちゃ, qty: 0.125, unit: 個, grams: 200, pantry: かぼちゃ, for: かぼちゃのミルク煮, substitute: null, use_up: false}
- {name: 牛乳, qty: 150, unit: ml, grams: 155, pantry: 牛乳, for: かぼちゃのミルク煮, substitute: null, use_up: false}
- {name: 水, qty: 50, unit: ml, grams: 50, pantry: null, for: かぼちゃのミルク煮, substitute: null, use_up: false}
- {name: 砂糖, qty: 1, unit: 小さじ, grams: 3, pantry: 砂糖, for: かぼちゃのミルク煮, substitute: null, use_up: false}
- {name: バター, qty: 5, unit: g, grams: 5, pantry: バター, for: かぼちゃのミルク煮, substitute: null, use_up: false}
tags: [副菜, 牛乳, かぼちゃ, 鍋ひとつ, 子ども取り分け]
salt: {total_g: 0.08, adult_per_serving_g: 0.03, kid_g: 0.02}
kid: {rule: 同じ味で取り分ける（shared。塩を入れない）, cut: 子どもの分はフォークで粗くつぶすか 1cm 角。皮は外す, note: 甘めのミルク味で食べやすい。手づかみなら 1cm 角のまま。冷ましてから出す}
keep: {fridge_days: 2, freezer: true, reheat: レンジ 600W で 1 人分 1 分、途中で混ぜて湯気が立つまで。牛乳が分離しないよう温めすぎない}
timeline:
- {minute: 0, lane: hands, text: かぼちゃの種とわたを取り 2cm 角に切る}
- {minute: 3, lane: gas-l, text: pot20 にかぼちゃ・水・牛乳・砂糖を入れて中火}
- {minute: 5, lane: gas-l, text: 弱火で蓋をずらして 8 分煮る（放っておく）}
- {minute: 5, lane: hands, text: まな板と包丁を洗い、器と子ども用のフォークを出す}
- {minute: 13, lane: gas-l, text: バターを入れて少し崩す}
- {minute: 14, lane: hands, text: 子どもの分をつぶして冷まし、盛り付け}
- {minute: 16, lane: hands, text: 配膳}
steps:
- dish: かぼちゃのミルク煮
  n: 1
  title: かぼちゃを切る
  kind: prep
  tag: cut
  minutes: 3
  start: 0
  heat: null
  text: かぼちゃ 1/8 個の種とわたをスプーンで取り、皮を所々むいて 2cm 角に切る。
  cue: 切り口の大きさがそろい、皮がまだらに残っている
  caution: 固いので包丁の刃元を入れ、峰に手を添えて押し切る
  timer: null
  kid: null
  ingredients: [かぼちゃ]
- dish: かぼちゃのミルク煮
  n: 2
  title: ミルクで煮始める
  kind: heat
  tag: simmer
  minutes: 2
  start: 3
  heat: {equipment: gas-l, level: 中火}
  text: pot20 にかぼちゃ・水 50ml・牛乳 150ml・砂糖 小さじ 1 を入れて中火にかける。
  cue: 鍋の縁がふつふつと泡立ってくる
  caution: 牛乳は沸くと吹きこぼれる。縁が泡立ったらすぐ弱火へ
  timer: null
  kid: null
  ingredients: [かぼちゃ, 水, 牛乳, 砂糖]
- dish: かぼちゃのミルク煮
  n: 3
  title: 弱火で煮る
  kind: wait
  tag: simmer
  minutes: 8
  start: 5
  heat: {equipment: gas-l, level: 弱火}
  text: 弱火にして蓋を少しずらし、8 分煮る。途中で 1 回お玉で上下を返す。
  cue: 竹串がすっと通り、煮汁が少しとろりとしている
  caution: null
  timer: 480
  kid: null
  ingredients: []
- dish: かぼちゃのミルク煮
  n: 4
  title: バターで仕上げる
  kind: heat
  tag: season
  minutes: 1
  start: 13
  heat: {equipment: gas-l, level: 弱火}
  text: バター 5g を入れて溶かし、お玉でかぼちゃを 2〜3 個軽く崩して煮汁にとろみを付ける。
  cue: バターが溶けて表面に艶が出て、煮汁が黄色くとろりとする
  caution: null
  timer: null
  kid: 子どもの分はここで取り出してフォークで粗くつぶす
  ingredients: [バター]
- dish: かぼちゃのミルク煮
  n: 5
  title: 盛り付け
  kind: serve
  tag: serve
  minutes: 2
  start: 14
  heat: null
  text: 器に煮汁ごと盛る。子どもの分は皮を外し、冷ましてから出す。
  cue: かぼちゃの角が少しほどけ、ミルクが全体にからんでいる
  caution: null
  timer: null
  kid: 冷ましてから出す
  ingredients: []
cleanup:
  dishwasher: []
  hand: [pot20]
  note: 包丁・まな板・お玉・計量スプーンも洗う。牛乳の鍋は焦げ付く前にすぐ水を張る
photo: null
stats: {cooked: 0, r_avg: null, f_avg: null, last: null}
detail: full
together: [r-20261206-iwashi-tsumire-to-uzura-no-tamago-no-kin]
---

一緒に作る: `r-20261206-iwashi-tsumire-to-uzura-no-tamago-no-kin`（1 レシピ 1 品。副菜・汁物は別のレシピ）

## 段取り表（16 分）

| 分 | ガスコンロ左 | 手 |
|---|---|---|
| 0 |  | かぼちゃの種とわたを取り 2cm 角に切る |
| 3 | pot20 にかぼちゃ・水・牛乳・砂糖を入れて中火 |  |
| 5 | 弱火で蓋をずらして 8 分煮る（放っておく） | まな板と包丁を洗い、器と子ども用のフォークを出す |
| 13 | バターを入れて少し崩す |  |
| 14 |  | 子どもの分をつぶして冷まし、盛り付け |
| 16 |  | 配膳 |

## 材料（大人 2・子 1）

| 材料 | 量 | 用途 | 在庫名 |
|---|---|---|---|
| かぼちゃ | 0.125 個（200g） | かぼちゃのミルク煮 | かぼちゃ |
| 牛乳 | 150 ml（155g） | かぼちゃのミルク煮 | 牛乳 |
| 水 | 50 ml（50g） | かぼちゃのミルク煮 | — |
| 砂糖 | 1 小さじ（3g） | かぼちゃのミルク煮 | 砂糖 |
| バター | 5 g | かぼちゃのミルク煮 | バター |

塩分: 合計 0.08g ・ 大人 1 人分 0.03g ・ 子ども 0.02g

## 手順

### かぼちゃのミルク煮
1. **かぼちゃを切る（3 分 / prep）** かぼちゃ 1/8 個の種とわたをスプーンで取り、皮を所々むいて 2cm 角に切る。
   - 材料: かぼちゃ 1/8 個（200g）
   - 目安: 切り口の大きさがそろい、皮がまだらに残っている
   - ⚠ 固いので包丁の刃元を入れ、峰に手を添えて押し切る
2. **ミルクで煮始める（2 分 / heat）** ガスコンロ左・中火 pot20 にかぼちゃ・水 50ml・牛乳 150ml・砂糖 小さじ 1 を入れて中火にかける。
   - 材料: かぼちゃ 1/8 個（200g）・水 50 ml（50g）・牛乳 150 ml（155g）・砂糖 小さじ 1（3g）
   - 目安: 鍋の縁がふつふつと泡立ってくる
   - ⚠ 牛乳は沸くと吹きこぼれる。縁が泡立ったらすぐ弱火へ
3. **弱火で煮る（8 分 / wait）** ガスコンロ左・弱火 弱火にして蓋を少しずらし、8 分煮る。途中で 1 回お玉で上下を返す。
   - 目安: 竹串がすっと通り、煮汁が少しとろりとしている
   - ⏱ 8 分
4. **バターで仕上げる（1 分 / heat）** ガスコンロ左・弱火 バター 5g を入れて溶かし、お玉でかぼちゃを 2〜3 個軽く崩して煮汁にとろみを付ける。
   - 材料: バター 5 g
   - 目安: バターが溶けて表面に艶が出て、煮汁が黄色くとろりとする
   - 🍼 子どもの分はここで取り出してフォークで粗くつぶす
5. **盛り付け（2 分 / serve）** 器に煮汁ごと盛る。子どもの分は皮を外し、冷ましてから出す。
   - 目安: かぼちゃの角が少しほどけ、ミルクが全体にからんでいる
   - 🍼 冷ましてから出す

## 子どもの分

- 取り分け: 同じ味で取り分ける（shared。塩を入れない） ・ 大きさ: 子どもの分はフォークで粗くつぶすか 1cm 角。皮は外す
- 甘めのミルク味で食べやすい。手づかみなら 1cm 角のまま。冷ましてから出す

## 保存・翌日

- 冷蔵 2 日 ・ 冷凍 可
- 温め直し: レンジ 600W で 1 人分 1 分、途中で混ぜて湯気が立つまで。牛乳が分離しないよう温めすぎない

## 片付け

- 食洗機: —
- 手洗い: 鍋
- 包丁・まな板・お玉・計量スプーンも洗う。牛乳の鍋は焦げ付く前にすぐ水を張る

## 作ったときのメモ

