---
id: r-20261206-hotate-to-tamanegi-no-funwari-tamagotoji
title: ホタテと玉ねぎのふんわり卵とじ
version: 1
supersedes: null
status: draft
created: '2026-12-06'
request: req-20261206-2123-7vsg
generated_by: {model: claude-code, prompt_version: 11}
type: dinner
servings: {adults: 2, kids: 1}
time: {budget: 0, planned: 13, active: 8, raw_estimate: 13, speed_factor: 1.05}
image_text: だしを含んだ黄色いふんわり卵の間から、白いホタテと透き通った玉ねぎがのぞく。湯気とだしの香りが立つ、やさしい色の小鉢。
dishes:
- {name: ホタテと玉ねぎのふんわり卵とじ, role: side}
equipment: [kettle, gas-l, pot20, bowl-m]
ingredients:
- {name: ホタテ, qty: 4, unit: 個, grams: 100, pantry: ホタテ, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
- {name: 玉ねぎ, qty: 0.25, unit: 個, grams: 50, pantry: 玉ねぎ, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
- {name: 卵, qty: 2, unit: 個, grams: 100, pantry: 卵, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
- {name: 水, qty: 200, unit: ml, grams: 200, pantry: null, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
- {name: だしパック, qty: 1, unit: 袋, grams: 8, pantry: だしパック, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
- {name: みりん, qty: 1, unit: 小さじ, grams: 6, pantry: みりん, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
- {name: 醤油, qty: 1, unit: 小さじ, grams: 6, pantry: 醤油, for: ホタテと玉ねぎのふんわり卵とじ, substitute: null, use_up: false}
tags: [卵, ホタテ, だし, 鍋ひとつ, 副菜, 子ども取り分け]
salt: {total_g: 0.87, adult_per_serving_g: 0.37, kid_g: 0.15}
kid: {rule: shared, cut: ホタテは 1cm 角、玉ねぎは 5mm に刻む。卵はスプーンで崩す, note: 全体を薄味（醤油 小さじ 1）にして子どもの分もそのまま。卵は液が残らないまで完全に固める。冷ましてから出す}
keep: {fridge_days: 1, freezer: false, reheat: レンジ 600W で 1 分、卵まで湯気が立つまで。できれば当日に食べ切る}
timeline:
- {minute: 0, lane: hands, text: 電気ケトルで水 200ml を沸かす}
- {minute: 2, lane: gas-l, text: 鍋に湯とだしパック、弱火で 3 分}
- {minute: 2, lane: hands, text: ホタテを 4 等分、卵を溶く}
- {minute: 5, lane: gas-l, text: だしパックを取り、玉ねぎ・ホタテを煮る}
- {minute: 8, lane: gas-l, text: 調味して溶き卵を回し入れ、蓋をして弱火}
- {minute: 11, lane: hands, text: 子どもの分を取り分けて刻み、盛り付け}
- {minute: 13, lane: hands, text: 配膳}
steps:
- dish: ホタテと玉ねぎのふんわり卵とじ
  n: 1
  title: 湯を沸かす
  kind: prep
  tag: null
  minutes: 2
  start: 0
  heat: null
  text: 電気ケトルで水 200ml を沸かす。
  cue: ケトルのスイッチが切れ、湯気が勢いよく出る
  caution: null
  timer: 120
  kid: null
  ingredients: [水]
- dish: ホタテと玉ねぎのふんわり卵とじ
  n: 2
  title: だしを取る
  kind: wait
  tag: simmer
  minutes: 3
  start: 2
  heat: {equipment: gas-l, level: 弱火}
  text: 鍋（pot20）に湯を移してだしパック 1 袋を入れ、ガスコンロ左の弱火で 3 分煮出す。その間にホタテ 4 個を 4 等分に切り、卵 2 個をボウル（中）で溶く。
  cue: だしが薄い琥珀色になり、かつおの香りがする
  caution: null
  timer: 180
  kid: ホタテの子どもの分は 1cm 角に
  ingredients: [だしパック, ホタテ, 卵]
- dish: ホタテと玉ねぎのふんわり卵とじ
  n: 3
  title: 玉ねぎとホタテを煮る
  kind: heat
  tag: simmer
  minutes: 3
  start: 5
  heat: {equipment: gas-l, level: 中火}
  text: だしパックを取り出し、主菜で切った玉ねぎの薄切り 1/4 個とホタテを入れ、中火で 3 分煮る。
  cue: 玉ねぎが透き通り、ホタテの表面が白くなって身が少し縮む
  caution: null
  timer: null
  kid: null
  ingredients: [玉ねぎ]
- dish: ホタテと玉ねぎのふんわり卵とじ
  n: 4
  title: 卵でとじる
  kind: heat
  tag: simmer
  minutes: 3
  start: 8
  heat: {equipment: gas-l, level: 弱火}
  text: みりん 小さじ 1・醤油 小さじ 1 を入れ、弱火に落として溶き卵を菜箸に伝わせて回し入れる。蓋をして弱火で 2〜3 分、火を止める。
  cue: 卵の表面まで固まり、揺すっても液状の卵が流れない
  caution: 強火だと卵が固く縮む。弱火で蓋をして、表面まで火を通す
  timer: null
  kid: 子どもの分は卵が完全に固まったのを確かめてから
  ingredients: [みりん, 醤油]
- dish: ホタテと玉ねぎのふんわり卵とじ
  n: 5
  title: 取り分けて盛る
  kind: serve
  tag: serve
  minutes: 2
  start: 11
  heat: null
  text: 子どもの分を小鉢に取り、ホタテを 1cm 角、玉ねぎを 5mm に刻む。残りを 2 つの器に汁ごと盛る。
  cue: 卵がふんわり盛り上がり、だしが器の底に少し溜まっている
  caution: null
  timer: null
  kid: 冷ましてから出す
  ingredients: []
cleanup:
  dishwasher: [bowl-m]
  hand: [pot20]
  note: 鍋は卵がこびりつく前に、ぬるま湯を張っておく
photo: null
stats: {cooked: 0, r_avg: null, f_avg: null, last: null}
detail: full
together: [r-20261206-gyumomoniku-to-kabocha-no-bulgogi-fu-ita]
---

一緒に作る: `r-20261206-gyumomoniku-to-kabocha-no-bulgogi-fu-ita`（1 レシピ 1 品。副菜・汁物は別のレシピ）

## 段取り表（13 分）

| 分 | ガスコンロ左 | 手 |
|---|---|---|
| 0 |  | 電気ケトルで水 200ml を沸かす |
| 2 | 鍋に湯とだしパック、弱火で 3 分 | ホタテを 4 等分、卵を溶く |
| 5 | だしパックを取り、玉ねぎ・ホタテを煮る |  |
| 8 | 調味して溶き卵を回し入れ、蓋をして弱火 |  |
| 11 |  | 子どもの分を取り分けて刻み、盛り付け |
| 13 |  | 配膳 |

## 材料（大人 2・子 1）

| 材料 | 量 | 用途 | 在庫名 |
|---|---|---|---|
| ホタテ | 4 個（100g） | ホタテと玉ねぎのふんわり卵とじ | ホタテ |
| 玉ねぎ | 0.25 個（50g） | ホタテと玉ねぎのふんわり卵とじ | 玉ねぎ |
| 卵 | 2 個（100g） | ホタテと玉ねぎのふんわり卵とじ | 卵 |
| 水 | 200 ml（200g） | ホタテと玉ねぎのふんわり卵とじ | — |
| だしパック | 1 袋（8g） | ホタテと玉ねぎのふんわり卵とじ | だしパック |
| みりん | 1 小さじ（6g） | ホタテと玉ねぎのふんわり卵とじ | みりん |
| 醤油 | 1 小さじ（6g） | ホタテと玉ねぎのふんわり卵とじ | 醤油 |

塩分: 合計 0.87g ・ 大人 1 人分 0.37g ・ 子ども 0.15g

## 手順

### ホタテと玉ねぎのふんわり卵とじ
1. **湯を沸かす（2 分 / prep）** 電気ケトルで水 200ml を沸かす。
   - 材料: 水 200 ml（200g）
   - 目安: ケトルのスイッチが切れ、湯気が勢いよく出る
   - ⏱ 2 分
2. **だしを取る（3 分 / wait）** ガスコンロ左・弱火 鍋（pot20）に湯を移してだしパック 1 袋を入れ、ガスコンロ左の弱火で 3 分煮出す。その間にホタテ 4 個を 4 等分に切り、卵 2 個をボウル（中）で溶く。
   - 材料: だしパック 1 袋（8g）・ホタテ 4 個（100g）・卵 2 個（100g）
   - 目安: だしが薄い琥珀色になり、かつおの香りがする
   - ⏱ 3 分
   - 🍼 ホタテの子どもの分は 1cm 角に
3. **玉ねぎとホタテを煮る（3 分 / heat）** ガスコンロ左・中火 だしパックを取り出し、主菜で切った玉ねぎの薄切り 1/4 個とホタテを入れ、中火で 3 分煮る。
   - 材料: 玉ねぎ 1/4 個（50g）
   - 目安: 玉ねぎが透き通り、ホタテの表面が白くなって身が少し縮む
4. **卵でとじる（3 分 / heat）** ガスコンロ左・弱火 みりん 小さじ 1・醤油 小さじ 1 を入れ、弱火に落として溶き卵を菜箸に伝わせて回し入れる。蓋をして弱火で 2〜3 分、火を止める。
   - 材料: みりん 小さじ 1（6g）・醤油 小さじ 1（6g）
   - 目安: 卵の表面まで固まり、揺すっても液状の卵が流れない
   - ⚠ 強火だと卵が固く縮む。弱火で蓋をして、表面まで火を通す
   - 🍼 子どもの分は卵が完全に固まったのを確かめてから
5. **取り分けて盛る（2 分 / serve）** 子どもの分を小鉢に取り、ホタテを 1cm 角、玉ねぎを 5mm に刻む。残りを 2 つの器に汁ごと盛る。
   - 目安: 卵がふんわり盛り上がり、だしが器の底に少し溜まっている
   - 🍼 冷ましてから出す

## 子どもの分

- 取り分け: shared ・ 大きさ: ホタテは 1cm 角、玉ねぎは 5mm に刻む。卵はスプーンで崩す
- 全体を薄味（醤油 小さじ 1）にして子どもの分もそのまま。卵は液が残らないまで完全に固める。冷ましてから出す

## 保存・翌日

- 冷蔵 1 日 ・ 冷凍 不向き
- 温め直し: レンジ 600W で 1 分、卵まで湯気が立つまで。できれば当日に食べ切る

## 片付け

- 食洗機: ボウル（中）
- 手洗い: 鍋
- 鍋は卵がこびりつく前に、ぬるま湯を張っておく

## 作ったときのメモ

