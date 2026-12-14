---
listed: false
id: r-20261214-renkon-to-edamame-no-goma-mayo-ae
title: れんこんと枝豆のごまマヨ和え
version: 1
supersedes: null
status: draft
created: '2026-12-14'
request: req-20261214-1640-m97k
generated_by: {model: claude-code, prompt_version: 11}
type: dinner
servings: {adults: 2, kids: 1}
time: {budget: 60, planned: 13, active: 9, raw_estimate: 12, speed_factor: 1.06}
image_text: 白い半月のれんこんと緑の枝豆が、ごまマヨでまとまる。白ごまの粒が全体に散って香ばしい。
dishes:
- {name: れんこんと枝豆のごまマヨ和え, role: side}
equipment: [kettle, fp26, gas-r, bowl-m]
ingredients:
- {name: れんこん, qty: 0.5, unit: 節, grams: 100, pantry: れんこん, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
- {name: 冷凍枝豆, qty: 0.25, unit: 袋, grams: 60, pantry: 冷凍枝豆, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
- {name: 水, qty: 400, unit: ml, grams: 400, pantry: null, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
- {name: 酢, qty: 1, unit: 小さじ, grams: 5, pantry: 酢, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
- {name: マヨネーズ, qty: 1, unit: 大さじ, grams: 12, pantry: マヨネーズ, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
- {name: 白ごま, qty: 2, unit: 小さじ, grams: 6, pantry: 白ごま, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
- {name: 醤油, qty: 0.5, unit: 小さじ, grams: 3, pantry: 醤油, for: れんこんと枝豆のごまマヨ和え, substitute: null, use_up: false}
tags: [副菜, 和え物, チョッパー, 時短]
salt: {total_g: 0.8, adult_per_serving_g: 0.4, kid_g: 0.0}
kid: {rule: separate, cut: れんこんはぶんぶんチョッパーで 5mm 以下に刻む。枝豆は薄皮をむいて半分に割る, note: 和える前に取り分ける。味付けはしない。冷ましてから出す}
keep: {fridge_days: 2, freezer: false, reheat: 冷たいまま食べる。水けが出たら軽く混ぜる}
timeline:
- {minute: 0, lane: hands, text: 電気ケトルで水 400ml を沸かす。れんこんの皮をむき 3mm の半月切り}
- {minute: 3, lane: gas-r, text: フライパンにケトルの湯と酢を入れ、れんこんを中火で 3 分茹でる}
- {minute: 6, lane: gas-r, text: 冷凍枝豆を加えて 1 分。ザルにあげる}
- {minute: 7, lane: hands, text: 枝豆をさやから出す。子どもの分を取り分けてチョッパーで刻む}
- {minute: 10, lane: hands, text: 大人の分をごまマヨで和えて盛る}
- {minute: 12, lane: hands, text: 配膳}
steps:
- dish: れんこんと枝豆のごまマヨ和え
  n: 1
  title: れんこんを切る
  kind: prep
  tag: cut
  minutes: 3
  start: 0
  heat: null
  text: 電気ケトルで水 400ml を沸かす。れんこん 1/2 節をピーラーで皮をむき、縦半分にして 3mm 厚の半月切りにする。
  cue: 厚さがそろい、穴の形がきれいに出ている
  caution: null
  timer: null
  kid: null
  ingredients: [水, れんこん]
- dish: れんこんと枝豆のごまマヨ和え
  n: 2
  title: れんこんを茹でる
  kind: wait
  tag: boil
  minutes: 3
  start: 3
  heat: {equipment: gas-r, level: 中火}
  text: フライパン（fp26）にケトルの湯と酢 小さじ 1 を入れ、ガスコンロ右の中火でれんこんを 3 分茹でる。
  cue: れんこんが白く透き通り、竹串が少し抵抗を残して通る
  caution: null
  timer: 180
  kid: null
  ingredients: [酢]
- dish: れんこんと枝豆のごまマヨ和え
  n: 3
  title: 枝豆を加える
  kind: heat
  tag: boil
  minutes: 1
  start: 6
  heat: {equipment: gas-r, level: 中火}
  text: 冷凍枝豆 1/4 袋を加えて 1 分茹で、ザルにあげて水けを切る。
  cue: 枝豆が鮮やかな緑になり、さやが温まっている
  caution: null
  timer: null
  kid: null
  ingredients: [冷凍枝豆]
- dish: れんこんと枝豆のごまマヨ和え
  n: 4
  title: 子どもの分を刻む
  kind: prep
  tag: kid
  minutes: 3
  start: 7
  heat: null
  text: 枝豆をさやから出す。和える前に、れんこん数切れと枝豆少しを取り分け、れんこんはぶんぶんチョッパーで 5mm 以下に刻み、枝豆は薄皮をむいて半分に割る。
  cue: れんこんが米粒〜5mm くらいの細かさになっている
  caution: れんこんはかたさが残るので、子どもの分は必ず細かく刻む
  timer: null
  kid: 味付けなし。冷ましてから出す
  ingredients: []
- dish: れんこんと枝豆のごまマヨ和え
  n: 5
  title: 和える
  kind: prep
  tag: season
  minutes: 2
  start: 10
  heat: null
  text: ボウル（中）にマヨネーズ 大さじ 1、白ごま 小さじ 2、醤油 小さじ 1/2 を混ぜ、大人の分のれんこんと枝豆を和える。
  cue: 全体に白くからみ、底に水けがたまっていない
  caution: null
  timer: null
  kid: null
  ingredients: [マヨネーズ, 白ごま, 醤油]
- dish: れんこんと枝豆のごまマヨ和え
  n: 6
  title: 盛り付け
  kind: serve
  tag: serve
  minutes: 2
  start: 12
  heat: null
  text: 小鉢に盛って配膳する。
  cue: 白と緑がまんべんなく見える
  caution: null
  timer: null
  kid: null
  ingredients: []
cleanup:
  dishwasher: [bowl-m]
  hand: [fp26]
  note: ぶんぶんチョッパー・ザル・小鉢は食洗機へ、包丁とまな板は手洗い
photo: null
stats: {cooked: 0, r_avg: null, f_avg: null, last: null}
detail: full
together: [r-20261214-iwashi-tsumire-to-uzura-no-tamago-no-kab]
---

一緒に作る: `r-20261214-iwashi-tsumire-to-uzura-no-tamago-no-kab`（1 レシピ 1 品。副菜・汁物は別のレシピ）

## 段取り表（13 分）

| 分 | ガスコンロ右 | 手 |
|---|---|---|
| 0 |  | 電気ケトルで水 400ml を沸かす。れんこんの皮をむき 3mm の半月切り |
| 3 | フライパンにケトルの湯と酢を入れ、れんこんを中火で 3 分茹でる |  |
| 6 | 冷凍枝豆を加えて 1 分。ザルにあげる |  |
| 7 |  | 枝豆をさやから出す。子どもの分を取り分けてチョッパーで刻む |
| 10 |  | 大人の分をごまマヨで和えて盛る |
| 12 |  | 配膳 |

## 材料（大人 2・子 1）

| 材料 | 量 | 用途 | 在庫名 |
|---|---|---|---|
| れんこん | 0.5 節（100g） | れんこんと枝豆のごまマヨ和え | れんこん |
| 冷凍枝豆 | 0.25 袋（60g） | れんこんと枝豆のごまマヨ和え | 冷凍枝豆 |
| 水 | 400 ml（400g） | れんこんと枝豆のごまマヨ和え | — |
| 酢 | 1 小さじ（5g） | れんこんと枝豆のごまマヨ和え | 酢 |
| マヨネーズ | 1 大さじ（12g） | れんこんと枝豆のごまマヨ和え | マヨネーズ |
| 白ごま | 2 小さじ（6g） | れんこんと枝豆のごまマヨ和え | 白ごま |
| 醤油 | 0.5 小さじ（3g） | れんこんと枝豆のごまマヨ和え | 醤油 |

塩分: 合計 0.8g ・ 大人 1 人分 0.4g ・ 子ども 0.0g

## 手順

### れんこんと枝豆のごまマヨ和え
1. **れんこんを切る（3 分 / prep）** 電気ケトルで水 400ml を沸かす。れんこん 1/2 節をピーラーで皮をむき、縦半分にして 3mm 厚の半月切りにする。
   - 材料: 水 400 ml（400g）・れんこん 1/2 節（100g）
   - 目安: 厚さがそろい、穴の形がきれいに出ている
2. **れんこんを茹でる（3 分 / wait）** ガスコンロ右・中火 フライパン（fp26）にケトルの湯と酢 小さじ 1 を入れ、ガスコンロ右の中火でれんこんを 3 分茹でる。
   - 材料: 酢 小さじ 1（5g）
   - 目安: れんこんが白く透き通り、竹串が少し抵抗を残して通る
   - ⏱ 3 分
3. **枝豆を加える（1 分 / heat）** ガスコンロ右・中火 冷凍枝豆 1/4 袋を加えて 1 分茹で、ザルにあげて水けを切る。
   - 材料: 冷凍枝豆 1/4 袋（60g）
   - 目安: 枝豆が鮮やかな緑になり、さやが温まっている
4. **子どもの分を刻む（3 分 / prep）** 枝豆をさやから出す。和える前に、れんこん数切れと枝豆少しを取り分け、れんこんはぶんぶんチョッパーで 5mm 以下に刻み、枝豆は薄皮をむいて半分に割る。
   - 目安: れんこんが米粒〜5mm くらいの細かさになっている
   - ⚠ れんこんはかたさが残るので、子どもの分は必ず細かく刻む
   - 🍼 味付けなし。冷ましてから出す
5. **和える（2 分 / prep）** ボウル（中）にマヨネーズ 大さじ 1、白ごま 小さじ 2、醤油 小さじ 1/2 を混ぜ、大人の分のれんこんと枝豆を和える。
   - 材料: マヨネーズ 大さじ 1（12g）・白ごま 小さじ 2（6g）・醤油 小さじ 1/2（3g）
   - 目安: 全体に白くからみ、底に水けがたまっていない
6. **盛り付け（2 分 / serve）** 小鉢に盛って配膳する。
   - 目安: 白と緑がまんべんなく見える

## 子どもの分

- 取り分け: separate ・ 大きさ: れんこんはぶんぶんチョッパーで 5mm 以下に刻む。枝豆は薄皮をむいて半分に割る
- 和える前に取り分ける。味付けはしない。冷ましてから出す

## 保存・翌日

- 冷蔵 2 日 ・ 冷凍 不向き
- 温め直し: 冷たいまま食べる。水けが出たら軽く混ぜる

## 片付け

- 食洗機: ボウル（中）
- 手洗い: フライパン
- ぶんぶんチョッパー・ザル・小鉢は食洗機へ、包丁とまな板は手洗い

## 作ったときのメモ

