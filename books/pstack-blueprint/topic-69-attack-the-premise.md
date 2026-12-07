---
title: "原則 04 attack-the-premise ── 失敗が重なったら前提を測る"
---

共通の仮定で試した二案が成立しないとき、その仮定自体の観測方法を作る。

## 使うとき

次の手段を増やす前に何が変わると仮定が棄却されるか決める。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、「速いループへ変えればよい」という前提を実測で検査する場面を扱います。

### 操作

1. 毎画素のパレット生成を残してmapと添字ループを測る。
2. 7回の測定範囲を旧版と比べる。
3. 採用基準を満たさなければ、反復される処理そのものを調べる。

### 実行結果

mapの中央値386.7 ms、添字ループ395.3 msに対して同一比較の旧版は402.9 ms。範囲が重なり基準を満たさなかった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node compare-loops.mjs
```

先に採用基準を固定します。同じ60,000画素を7回ずつ処理し、全出力のSHA-256が一致すること。その上で変更案の最も遅い回が旧版の最も速い回より速ければ採用候補です。中央値が良く見えても `candidate.max >= original.min` なら採用を保留します。上の出力の `max` と `min` から判定できます。

`records/loop-controls.jsonl` は中央値402.9、386.7、395.3 msを得た当時の3行です。各版を同じNodeプロセス内で順番に7回ずつ走らせ、固定した60,000画素の結果を比べました。章の `compare-loops.mjs` は同じ3版と同じ固定入力を各反復で順に呼ぶ形へ組み直した追試版です。測定値を再取得して採用判断を行うための教材で、当時と同じ数値になる必要はありません。起動を含む別プロセスで測る性能値とも区別します。

## 判断の要点

速そうな実装を選ぶ前に、機構を変えると観測がどう変わるかを試す。

## 教材ファイル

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

[原則「attack-the-premise」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-attack-the-premise/SKILL.md)
