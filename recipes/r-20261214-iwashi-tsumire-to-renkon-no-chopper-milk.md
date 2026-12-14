---
listed: false
id: r-20261214-iwashi-tsumire-to-renkon-no-chopper-milk
title: いわしつみれとれんこんのチョッパーミルクスープ
version: 1
supersedes: null
status: draft
created: '2026-12-14'
request: req-20261214-1636-lthd
generated_by: {model: claude-code, prompt_version: 11}
type: dinner
servings: {adults: 2, kids: 1}
time: {budget: 60, planned: 17, active: 10, raw_estimate: 16, speed_factor: 1.06}
image_text: 白いミルクスープに、ふっくらしたいわしつみれと米粒くらいのれんこんが浮かぶ。バターの香りでやさしい味。
dishes:
- {name: いわしつみれとれんこんのチョッパーミルクスープ, role: side}
equipment: [gas-l, pot20, kettle]
ingredients:
- {name: いわしつみれ, qty: 6, unit: 個, grams: 120, pantry: いわしつみれ, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: true}
- {name: れんこん, qty: 0.5, unit: 節, grams: 100, pantry: れんこん, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: true}
- {name: バター, qty: 10, unit: g, grams: 10, pantry: バター, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: false}
- {name: 水, qty: 200, unit: ml, grams: 200, pantry: null, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: false}
- {name: 牛乳, qty: 300, unit: ml, grams: 309, pantry: 牛乳, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: false}
- {name: 鶏がらスープの素, qty: 1, unit: 小さじ, grams: 2.5, pantry: 鶏がらスープの素, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: false}
- {name: こしょう, qty: null, unit: 少々, grams: null, pantry: こしょう, for: いわしつみれとれんこんのチョッパーミルクスープ, substitute: null, use_up: false}
tags: [スープ, 牛乳, チョッパー, 鍋ひとつ, 使い切り]
salt: {total_g: 1.4, adult_per_serving_g: 0.6, kid_g: 0.3}
kid: {rule: separate, cut: つみれは 1cm 角に切る。れんこんはチョッパーで米粒くらいなのでそのまま, note: 牛乳を入れて温まったら、鶏がらスープの素とこしょうを入れる前に取り分ける。つみれの塩気だけで十分。冷ましてから}
keep: {fridge_days: 1, freezer: false, reheat: 鍋で弱火、沸騰させずに湯気が立つまで温める}
timeline:
- {minute: 0, lane: hands, text: 電気ケトルで水を沸かす}
- {minute: 1, lane: hands, text: れんこんをチョッパーで刻む・つみれを半分に切る}
- {minute: 4, lane: gas-l, text: バターでれんこんを炒める}
- {minute: 6, lane: gas-l, text: 湯とつみれを入れ、蓋をして弱火で 5 分}
- {minute: 11, lane: gas-l, text: 牛乳を入れて温め、子どもの分を取り分け}
- {minute: 13, lane: gas-l, text: 鶏がらスープの素で味をととのえる}
- {minute: 14, lane: hands, text: 盛り付け}
- {minute: 16, lane: hands, text: 完成}
steps:
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 1
  title: 湯を沸かす
  kind: prep
  tag: null
  minutes: 1
  start: 0
  heat: null
  text: 電気ケトルで水 200ml を沸かす。
  cue: ケトルのスイッチが切れたら沸いている
  caution: null
  timer: null
  kid: null
  ingredients: [水]
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 2
  title: れんこんを刻む
  kind: prep
  tag: cut
  minutes: 3
  start: 1
  heat: null
  text: れんこん 1/2 節は皮をむいて 2cm 角に切り、ぶんぶんチョッパーで 15 回ほど引いて米粒くらいに刻む。いわしつみれ 6 個は半分に切る。
  cue: れんこんが米粒くらいにそろい、大きな塊が残っていない
  caution: null
  timer: null
  kid: 子どもの分のつみれは、あとで 1cm 角に切る
  ingredients: [れんこん, いわしつみれ]
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 3
  title: れんこんを炒める
  kind: heat
  tag: stir-fry
  minutes: 2
  start: 4
  heat: {equipment: gas-l, level: 中火}
  text: 鍋（pot20）にバター 10g を中火で溶かし、刻んだれんこんを 1〜2 分炒める。
  cue: れんこんが透き通り、バターの香ばしい匂いがする
  caution: バターが茶色くなる前にれんこんを入れる
  timer: null
  kid: null
  ingredients: [バター, れんこん]
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 4
  title: つみれを煮る
  kind: wait
  tag: simmer
  minutes: 5
  start: 6
  heat: {equipment: gas-l, level: 弱火}
  text: 沸いた湯 200ml といわしつみれを入れ、蓋をして弱火で 5 分煮る。
  cue: つみれがふっくら浮き、割ると中まで熱く色が均一（中心まで火が通っている）
  caution: null
  timer: 300
  kid: null
  ingredients: [水, いわしつみれ]
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 5
  title: 牛乳を入れて取り分け
  kind: heat
  tag: simmer
  minutes: 2
  start: 11
  heat: {equipment: gas-l, level: 弱火}
  text: 牛乳 300ml を入れ、弱火で沸騰させずに温める。子どもの分（つみれ 1 個とスープ お玉 1 杯）を先に器に取り分ける。
  cue: 鍋の縁に小さな泡が出て湯気が立つ。表面に膜が張る前
  caution: 沸騰させると牛乳が分離する。ふつふつしたらすぐ弱める
  timer: null
  kid: 味付け前に取り分け、つみれは 1cm 角に切って冷ます
  ingredients: [牛乳]
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 6
  title: 味をととのえる
  kind: heat
  tag: season
  minutes: 1
  start: 13
  heat: {equipment: gas-l, level: 弱火}
  text: 鶏がらスープの素 小さじ 1 を溶かし入れ、こしょう少々で味をととのえて火を止める。
  cue: 味見して、ほんのり塩気とつみれのうまみがある
  caution: null
  timer: null
  kid: null
  ingredients: [鶏がらスープの素, こしょう]
- dish: いわしつみれとれんこんのチョッパーミルクスープ
  n: 7
  title: 盛り付け
  kind: serve
  tag: serve
  minutes: 2
  start: 14
  heat: null
  text: 大人 2 人分を器に盛る。子どもの分はぬるくなったのを確かめて出す。
  cue: つみれとれんこんが均等に入っている
  caution: null
  timer: null
  kid: 冷ましてから。スプーンで
  ingredients: []
cleanup:
  dishwasher: []
  hand: [pot20]
  note: チョッパーの刃はれんこんのでんぷんが乾く前にすぐ水で流す。牛乳の鍋は湯を張っておく
photo: null
stats: {cooked: 0, r_avg: null, f_avg: null, last: null}
detail: full
together: [r-20261214-gyukoma-niku-to-renkon-kabocha-no-amame-]
---

一緒に作る: `r-20261214-gyukoma-niku-to-renkon-kabocha-no-amame-`（1 レシピ 1 品。副菜・汁物は別のレシピ）

## 段取り表（17 分）

| 分 | ガスコンロ左 | 手 |
|---|---|---|
| 0 |  | 電気ケトルで水を沸かす |
| 1 |  | れんこんをチョッパーで刻む・つみれを半分に切る |
| 4 | バターでれんこんを炒める |  |
| 6 | 湯とつみれを入れ、蓋をして弱火で 5 分 |  |
| 11 | 牛乳を入れて温め、子どもの分を取り分け |  |
| 13 | 鶏がらスープの素で味をととのえる |  |
| 14 |  | 盛り付け |
| 16 |  | 完成 |

## 材料（大人 2・子 1）

| 材料 | 量 | 用途 | 在庫名 |
|---|---|---|---|
| いわしつみれ | 6 個（120g） | いわしつみれとれんこんのチョッパーミルクスープ 使い切り | いわしつみれ |
| れんこん | 0.5 節（100g） | いわしつみれとれんこんのチョッパーミルクスープ 使い切り | れんこん |
| バター | 10 g | いわしつみれとれんこんのチョッパーミルクスープ | バター |
| 水 | 200 ml（200g） | いわしつみれとれんこんのチョッパーミルクスープ | — |
| 牛乳 | 300 ml（309g） | いわしつみれとれんこんのチョッパーミルクスープ | 牛乳 |
| 鶏がらスープの素 | 1 小さじ（2.5g） | いわしつみれとれんこんのチョッパーミルクスープ | 鶏がらスープの素 |
| こしょう | 少々 | いわしつみれとれんこんのチョッパーミルクスープ | こしょう |

塩分: 合計 1.4g ・ 大人 1 人分 0.6g ・ 子ども 0.3g

## 手順

### いわしつみれとれんこんのチョッパーミルクスープ
1. **湯を沸かす（1 分 / prep）** 電気ケトルで水 200ml を沸かす。
   - 材料: 水 200 ml（200g）
   - 目安: ケトルのスイッチが切れたら沸いている
2. **れんこんを刻む（3 分 / prep）** れんこん 1/2 節は皮をむいて 2cm 角に切り、ぶんぶんチョッパーで 15 回ほど引いて米粒くらいに刻む。いわしつみれ 6 個は半分に切る。
   - 材料: れんこん 1/2 節（100g）・いわしつみれ 6 個（120g）
   - 目安: れんこんが米粒くらいにそろい、大きな塊が残っていない
   - 🍼 子どもの分のつみれは、あとで 1cm 角に切る
3. **れんこんを炒める（2 分 / heat）** ガスコンロ左・中火 鍋（pot20）にバター 10g を中火で溶かし、刻んだれんこんを 1〜2 分炒める。
   - 材料: バター 10 g・れんこん 1/2 節（100g）
   - 目安: れんこんが透き通り、バターの香ばしい匂いがする
   - ⚠ バターが茶色くなる前にれんこんを入れる
4. **つみれを煮る（5 分 / wait）** ガスコンロ左・弱火 沸いた湯 200ml といわしつみれを入れ、蓋をして弱火で 5 分煮る。
   - 材料: 水 200 ml（200g）・いわしつみれ 6 個（120g）
   - 目安: つみれがふっくら浮き、割ると中まで熱く色が均一（中心まで火が通っている）
   - ⏱ 5 分
5. **牛乳を入れて取り分け（2 分 / heat）** ガスコンロ左・弱火 牛乳 300ml を入れ、弱火で沸騰させずに温める。子どもの分（つみれ 1 個とスープ お玉 1 杯）を先に器に取り分ける。
   - 材料: 牛乳 300 ml（309g）
   - 目安: 鍋の縁に小さな泡が出て湯気が立つ。表面に膜が張る前
   - ⚠ 沸騰させると牛乳が分離する。ふつふつしたらすぐ弱める
   - 🍼 味付け前に取り分け、つみれは 1cm 角に切って冷ます
6. **味をととのえる（1 分 / heat）** ガスコンロ左・弱火 鶏がらスープの素 小さじ 1 を溶かし入れ、こしょう少々で味をととのえて火を止める。
   - 材料: 鶏がらスープの素 小さじ 1（2.5g）・こしょう 適量
   - 目安: 味見して、ほんのり塩気とつみれのうまみがある
7. **盛り付け（2 分 / serve）** 大人 2 人分を器に盛る。子どもの分はぬるくなったのを確かめて出す。
   - 目安: つみれとれんこんが均等に入っている
   - 🍼 冷ましてから。スプーンで

## 子どもの分

- 取り分け: separate ・ 大きさ: つみれは 1cm 角に切る。れんこんはチョッパーで米粒くらいなのでそのまま
- 牛乳を入れて温まったら、鶏がらスープの素とこしょうを入れる前に取り分ける。つみれの塩気だけで十分。冷ましてから

## 保存・翌日

- 冷蔵 1 日 ・ 冷凍 不向き
- 温め直し: 鍋で弱火、沸騰させずに湯気が立つまで温める

## 片付け

- 食洗機: —
- 手洗い: 鍋
- チョッパーの刃はれんこんのでんぷんが乾く前にすぐ水で流す。牛乳の鍋は湯を張っておく

## 作ったときのメモ

