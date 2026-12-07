---
title: "原則 04 attack-the-premise ── 失敗が重なったら前提を測る"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 04 attack-the-premise |
| 何ができるか | 共通の仮定で試した二案が成立しないとき、その仮定自体の観測方法を作る。 |
| 使うとき | 同じ前提から出た複数の修正が、同じ検査条件を満たさないとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Premise は「前提」。Attack the Premise は、案が従っている前提そのものを検証するという表現です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-attack-the-premise/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　画像変換が遅い原因を、ループの書き方も含めて検証する。

**実行する理由**　同じ原因を前提にした候補が効かないとき、書き方の違いと画素ごとに繰り返す仕事を切り分けるためです。

**実務での入力例**

> `/pstack:poteto-mode` 画像変換のループを書き換えても、あまり速くなりません。
>
> ループの種類だけを変えた比較と、パレット生成回数の計測をしてください。
>
> 時間の差を説明できる原因と、次に除ける仕事を示してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 固定版 runtime-forensics、perf-issue、hillclimb、benchmark-checklist、attack-the-premise、explain-the-number の定義を読んで、保存済み情報を調べた前工程から稼働中の測定へ進めます。決定の条件は出力APIsとsha256同一、固定60000画素、各5〜7回、中央値とばらつき。元のファイルは保ち、計測付き版と検証できる改善候補を別ファイルに作り、実際にNodeで動かしてください。仮説と変種、試行ごとの採否・単位を記録し、計測で認めていない手順を実行済みとしないでください。

:::

### コマンド実行後の流れ

![ループが原因という前提を、同条件で測る。旧版。中央値402.9 ms。mapに変更。中央値386.7 ms、範囲は重なる。添字ループ。中央値395.3 ms、範囲は重なる。](/images/pstack-blueprint/illustrations/topic-69-attack-the-premise.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　パレット生成を残してループを比較"] --> S2["2　測定範囲が重なるか照合"]
    S2 --> S3["3　ループが原因という前提を調べ直す"]
```

1. **パレット生成を残してループを比較。** 毎画素のパレット生成を残してmapと添字ループを測る。
2. **測定範囲が重なるか照合。** 7回の測定範囲を旧版と比べる。
3. **ループが原因という前提を調べ直す。** 採用基準を満たさなければ、反復される処理そのものを調べる。

### 実行結果

mapの中央値386.7 ms、添字ループ395.3 msに対して同一比較の旧版は402.9 ms。範囲が重なり基準を満たさなかった。

**既存の実行ログ（抜粋）**

```text
{"name":"original","n":7,"min":380.7165339999997,"median":402.87915999999996,"max":510.71940500000005,"sameHash":true}
{"name":"ordinary-map","n":7,"min":375.5986759999996,"median":386.7029789999997,"max":464.5776430000001,"sameHash":true}
{"name":"index-loop","n":7,"min":383.62557899999956,"median":395.32175199999983,"max":443.95100600000114,"sameHash":true}
```

## 補足

`map` と添字ループの書き方だけを変える案は、各画素でパレットを作る処理を共通して残す。

:::details records/loop-controls.jsonl

```text:records/loop-controls.jsonl
{"name":"original","n":7,"min":380.7165339999997,"median":402.87915999999996,"max":510.71940500000005,"sameHash":true}
{"name":"ordinary-map","n":7,"min":375.5986759999996,"median":386.7029789999997,"max":464.5776430000001,"sameHash":true}
{"name":"index-loop","n":7,"min":383.62557899999956,"median":395.32175199999983,"max":443.95100600000114,"sameHash":true}
```

:::

:::details compare-loops.mjs

```js:compare-loops.mjs
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
import { convert } from "./batch.mjs";
const input = Uint8Array.from({ length: 60000 }, (_, i) => (37*i+(i>>4))%256);
const table = () => Array.from({length:256},(_,j)=>(j*3^(j<<2)^(j>>>2))&255);
const variants = {
  original: convert,
  "ordinary-map": a => Uint8Array.from(Array.from(a).map(n=>table()[n])),
  "index-loop": a => {const out=new Uint8Array(a.length);for(let i=0;i<a.length;i++)out[i]=table()[a[i]];return out},
};
const expected=createHash("sha256").update(convert(input)).digest("hex");
const samples = Object.fromEntries(Object.keys(variants).map(name => [name, []]));
for (let i = 0; i < 7; i++) {
  for (const [name, operation] of Object.entries(variants)) {
    const start = performance.now();
    const output = operation(input);
    samples[name].push(performance.now() - start);
    if (createHash("sha256").update(output).digest("hex") !== expected) throw Error(name);
  }
}
for (const [name, times] of Object.entries(samples)) {
  times.sort((a, b) => a - b);
  console.log(JSON.stringify({name, n: 7, min: times[0], median: times[3], max: times[6], sameHash: true}));
}
```

:::

:::details batch.mjs

```js:batch.mjs
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
const palette = () => Array.from({ length: 256 }, (_, j) => (j * 3 ^ (j << 2) ^ (j >>> 2)) & 255);
export function convert(input) {
  return Uint8Array.from(input, value => palette()[value]);
}
if (process.argv[1]?.endsWith("batch.mjs")) {
  const input = Uint8Array.from({ length: +(process.argv[2] ?? 16000) }, (_, i) => (37 * i + (i >> 4)) % 256);
  const start = performance.now();
  const output = convert(input);
  console.log(JSON.stringify({ size: input.length, elapsedMs: +(performance.now() - start).toFixed(3), sha256: createHash("sha256").update(output).digest("hex") }));
}
```

:::
