---
listed: '2026-12-08T21:23:08+09:00'
id: r-20261208-hotate-to-uzura-tamago-no-butter-shoyu-y
title: ほたてとうずら卵のバター醤油焼き
version: 1
supersedes: null
status: tried
created: '2026-12-08'
request: req-20261208-2118-musb
generated_by: {model: claude-code, prompt_version: 11}
type: recipe_detail
servings: {adults: 2, kids: 1}
time: {budget: 60, planned: 36, active: 6, raw_estimate: 34, speed_factor: 0.96}
image_text: こんがり焼き目のついたほたてとうずらの卵が、バターのつやをまとって並んでいる。上にかつお節がふわりとのっている。
dishes:
- {name: ほたてとうずら卵のバター醤油焼き, role: side}
equipment: [gas-r, fp26]
ingredients:
- {name: ほたて, qty: 6, unit: 個, grams: 120, pantry: ほたて, for: ほたてとうずら卵のバター醤油焼き, substitute: null, use_up: false}
- {name: 調理済みうずらの卵, qty: 6, unit: 個, grams: 60, pantry: 調理済みうずらの卵, for: ほたてとうずら卵のバター醤油焼き, substitute: null, use_up: false}
- {name: バター, qty: 10, unit: g, grams: 10, pantry: バター, for: ほたてとうずら卵のバター醤油焼き, substitute: null, use_up: false}
- {name: 醤油, qty: 0.5, unit: 小さじ, grams: 3, pantry: 醤油, for: ほたてとうずら卵のバター醤油焼き, substitute: null, use_up: false}
- {name: かつお節, qty: 2, unit: g, grams: 2, pantry: かつお節, for: ほたてとうずら卵のバター醤油焼き, substitute: null, use_up: false}
tags: [副菜, ほたて, 卵, バター, 子ども取り分け]
salt: {total_g: 0.6, adult_per_serving_g: 0.3, kid_g: 0.1}
kid: {rule: separate, cut: 醤油の前に ほたて 1 個・うずらの卵 1 個を取り分け、ほたては 1cm 角、うずらの卵は必ず 4 等分, note: バターの風味だけで薄味。丸いうずらの卵は窒息しやすいので丸ごと出さない。冷ましてから出す}
keep: {fridge_days: 1, freezer: false, reheat: レンジ 600W で 30 秒。ほたては温めすぎると固くなるので短く、湯気が立てばよい}
timeline:
- {minute: 27, lane: hands, text: ほたての水けを拭き、うずらの卵を半分に切る}
- {minute: 29, lane: gas-r, text: フライパンにバター、ほたてを並べて片面 2 分触らない}
- {minute: 31, lane: gas-r, text: 返してうずらの卵を加え 1 分 30 秒。子どもの分を取り分ける}
- {minute: 33, lane: gas-r, text: 醤油を回し入れて火を止め、かつお節をのせて盛る}
- {minute: 34, lane: hands, text: 盛り付け完了}
steps:
- dish: ほたてとうずら卵のバター醤油焼き
  n: 1
  title: 下ごしらえ
  kind: prep
  tag: cut
  minutes: 2
  start: 27
  heat: null
  text: ほたて 6 個の水けをキッチンペーパーで拭く。調理済みうずらの卵 6 個は縦半分に切る。
  cue: ほたての表面がさらっと乾いている
  caution: 水けが残ると焼き目が付かずはねる
  timer: null
  kid: null
  ingredients: [ほたて, 調理済みうずらの卵]
- dish: ほたてとうずら卵のバター醤油焼き
  n: 2
  title: ほたてを焼く
  kind: wait
  tag: sear
  minutes: 2
  start: 29
  heat: {equipment: gas-r, level: 中火}
  text: フライパン（fp26）を gas-r の中火で 1 分予熱し、バター 10g を溶かしてほたてを並べ、2 分触らない。
  cue: ふちがこんがり茶色になり、横から見て下半分が白く不透明
  caution: 動かすと焼き目が付かない。2 分は触らない
  timer: 120
  kid: null
  ingredients: [バター]
- dish: ほたてとうずら卵のバター醤油焼き
  n: 3
  title: 返してうずらを温める
  kind: heat
  tag: sear
  minutes: 2
  start: 31
  heat: {equipment: gas-r, level: 中火}
  text: ほたてを返し、うずらの卵を加えて 1 分 30 秒焼く。ここで子どもの分を取り分ける。
  cue: ほたてを指で押すと弾力があり、中心まで白く不透明（中まで火が通った目安）
  caution: null
  timer: null
  kid: ほたて 1 個は 1cm 角、うずらの卵 1 個は 4 等分にして冷ます
  ingredients: []
- dish: ほたてとうずら卵のバター醤油焼き
  n: 4
  title: 醤油で仕上げて盛る
  kind: serve
  tag: season
  minutes: 1
  start: 33
  heat: null
  text: 火を止めて 醤油 小さじ 1/2 を鍋肌から回し入れてからめ、器に盛ってかつお節 2g をのせる。
  cue: 醤油の焦げた香りがふわっと立つ
  caution: null
  timer: null
  kid: null
  ingredients: [醤油, かつお節]
cleanup:
  dishwasher: []
  hand: [fp26]
  note: フライパンは冷めてから手洗い
photo: photos/r-20261208-hotate-to-uzura-tamago-no-butter-shoyu-y/20261209-1.jpg
stats: {cooked: 1, r_avg: 80, f_avg: 4.3, last: '2026-12-09'}
detail: full
together: [r-20261208-gyu-momo-to-tofu-no-nikudofu-fu-gobo-iri]
---

一緒に作る: `r-20261208-gyu-momo-to-tofu-no-nikudofu-fu-gobo-iri`（1 レシピ 1 品。副菜・汁物は別のレシピ）

## 段取り表（36 分）

| 分 | ガスコンロ右 | 手 |
|---|---|---|
| 27 |  | ほたての水けを拭き、うずらの卵を半分に切る |
| 29 | フライパンにバター、ほたてを並べて片面 2 分触らない |  |
| 31 | 返してうずらの卵を加え 1 分 30 秒。子どもの分を取り分ける |  |
| 33 | 醤油を回し入れて火を止め、かつお節をのせて盛る |  |
| 34 |  | 盛り付け完了 |

## 材料（大人 2・子 1）

| 材料 | 量 | 用途 | 在庫名 |
|---|---|---|---|
| ほたて | 6 個（120g） | ほたてとうずら卵のバター醤油焼き | ほたて |
| 調理済みうずらの卵 | 6 個（60g） | ほたてとうずら卵のバター醤油焼き | 調理済みうずらの卵 |
| バター | 10 g | ほたてとうずら卵のバター醤油焼き | バター |
| 醤油 | 0.5 小さじ（3g） | ほたてとうずら卵のバター醤油焼き | 醤油 |
| かつお節 | 2 g | ほたてとうずら卵のバター醤油焼き | かつお節 |

塩分: 合計 0.6g ・ 大人 1 人分 0.3g ・ 子ども 0.1g

## 手順

### ほたてとうずら卵のバター醤油焼き
1. **下ごしらえ（2 分 / prep）** ほたて 6 個の水けをキッチンペーパーで拭く。調理済みうずらの卵 6 個は縦半分に切る。
   - 材料: ほたて 6 個（120g）・調理済みうずらの卵 6 個（60g）
   - 目安: ほたての表面がさらっと乾いている
   - ⚠ 水けが残ると焼き目が付かずはねる
2. **ほたてを焼く（2 分 / wait）** ガスコンロ右・中火 フライパン（fp26）を gas-r の中火で 1 分予熱し、バター 10g を溶かしてほたてを並べ、2 分触らない。
   - 材料: バター 10 g
   - 目安: ふちがこんがり茶色になり、横から見て下半分が白く不透明
   - ⏱ 2 分
   - ⚠ 動かすと焼き目が付かない。2 分は触らない
3. **返してうずらを温める（2 分 / heat）** ガスコンロ右・中火 ほたてを返し、うずらの卵を加えて 1 分 30 秒焼く。ここで子どもの分を取り分ける。
   - 目安: ほたてを指で押すと弾力があり、中心まで白く不透明（中まで火が通った目安）
   - 🍼 ほたて 1 個は 1cm 角、うずらの卵 1 個は 4 等分にして冷ます
4. **醤油で仕上げて盛る（1 分 / serve）** 火を止めて 醤油 小さじ 1/2 を鍋肌から回し入れてからめ、器に盛ってかつお節 2g をのせる。
   - 材料: 醤油 小さじ 1/2（3g）・かつお節 2 g
   - 目安: 醤油の焦げた香りがふわっと立つ

## 子どもの分

- 取り分け: separate ・ 大きさ: 醤油の前に ほたて 1 個・うずらの卵 1 個を取り分け、ほたては 1cm 角、うずらの卵は必ず 4 等分
- バターの風味だけで薄味。丸いうずらの卵は窒息しやすいので丸ごと出さない。冷ましてから出す

## 保存・翌日

- 冷蔵 1 日 ・ 冷凍 不向き
- 温め直し: レンジ 600W で 30 秒。ほたては温めすぎると固くなるので短く、湯気が立てばよい

## 片付け

- 食洗機: —
- 手洗い: フライパン
- フライパンは冷めてから手洗い

## 作ったときのメモ

- 2026-12-09 ・ 54 分（見込み 36）・ R 80 ・ F 4.3 ・ そのまま ・ 📷 20261209-1.jpg
