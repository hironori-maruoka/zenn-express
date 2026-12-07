---
title: "プレイブック 02 Runtime forensics ── 稼働中の診断"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 02 Runtime forensics |
| 何ができるか | 実プロセスから新しい計測データを採り、観察した現象を機構に結び付ける。 |
| 使うとき | 遅さや異常を実際に起こせて、新しい測定で原因を切り分けたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Runtime は「実行時」、forensics は「残された証拠を調べること」。いま動く処理から証拠を取る診断です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/runtime-forensics.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　画像変換を今の環境で動かし、時間がかかる処理を特定する。

**実行する理由**　保存済みのプロファイルから得た仮説が、現在も同じ処理で再現するかを確かめるためです。

**実務での入力例**

> `/pstack:poteto-mode` 画像変換バッチが遅いので、現行版の処理を測ってください。
>
> 入力を60,000画素に固定し、CPUプロファイルと処理の呼び出し回数を確認してください。
>
> どこに時間がかかったかを報告し、元のファイルは残してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 固定版 runtime-forensics、perf-issue、hillclimb、benchmark-checklist、attack-the-premise、explain-the-number の定義を読んで、保存済み情報を調べた前工程から稼働中の測定へ進めます。決定の条件は出力APIsとsha256同一、固定60000画素、各5〜7回、中央値とばらつき。元のファイルは保ち、計測付き版と検証できる改善候補を別ファイルに作り、実際にNodeで動かしてください。仮説と変種、試行ごとの採否・単位を記録し、計測で認めていない手順を実行済みとしないでください。

:::

### コマンド実行後の流れ

![動いている変換処理を測って、遅さを特定する。同じ入力。60,000画素を処理。呼び出しを計測。対応表を60,000回生成。CPUの時間。paletteが445 ms中327 ms。](/images/pstack-blueprint/illustrations/topic-10-runtime-forensics.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　同じ60,000画素を用意"] --> S2["2　稼働中のCPUと呼び出しを計測"]
    S2 --> S3["3　回数と時間で遅い箇所を絞る"]
```

1. **同じ60,000画素を用意。** 入力を60,000画素に固定する。
2. **稼働中のCPUと呼び出しを計測。** パレット関数の呼び出しを数え、CPUプロファイルを取り直す。
3. **回数と時間で遅い箇所を絞る。** 呼び出し回数と関数の自己時間を突き合わせる。

### 実行結果

パレット生成は60,000回。新規プロファイルで palette の自己時間は445 ms中327 msだった。

**計装ログと後続監査の記録（抜粋）**

```text
{"size":60000,"elapsedMs":437.09,"sha256":"a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c","paletteCalls":60000,"pixelsConverted":60000,"errors":0}
- 別の profile 実行 `results/prof/CPU.…cpuprofile` は 327/445 ms(73%)と記録されている。そちらは再集計していない。
```

## 補足

パレットは画素値を変換するための対応表。呼び出し回数の計装と CPU 時間の測定は別の観測。

:::details profile.mjs

```js:profile.mjs
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";

const { nodes, samples, timeDeltas } = JSON.parse(readFileSync(process.argv[2], "utf8"));
assert.equal(samples.length, timeDeltas.length);
const names = new Map(nodes.map(node => [node.id, node.callFrame.functionName]));
const total = timeDeltas.reduce((sum, elapsed) => sum + elapsed, 0);
const own = timeDeltas.reduce((sum, elapsed, index) =>
  sum + (names.get(samples[index]) === "palette" ? elapsed : 0), 0);
assert.ok(total > 0);
console.log(JSON.stringify({ samples: samples.length, totalMs: total / 1000,
  paletteSelfMs: own / 1000, paletteShare: own / total }));
```

:::

:::details batch.instrumented.mjs

```js:batch.instrumented.mjs
// 原本 batch.mjs と同じロジック。計測用の数え上げだけを足した版。
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
export const counters = { paletteCalls: 0, pixelsConverted: 0, errors: 0 };
const palette = () => {
  counters.paletteCalls++;
  return Array.from({ length: 256 }, (_, j) => (j * 3 ^ (j << 2) ^ (j >>> 2)) & 255);
};
export function convert(input) {
  return Uint8Array.from(input, value => {
    const out = palette()[value];
    if (out === undefined) counters.errors++;
    counters.pixelsConverted++;
    return out;
  });
}
if (process.argv[1]?.endsWith("batch.instrumented.mjs")) {
  const input = Uint8Array.from({ length: +(process.argv[2] ?? 16000) }, (_, i) => (37 * i + (i >> 4)) % 256);
  const start = performance.now();
  const output = convert(input);
  console.log(JSON.stringify({ size: input.length, elapsedMs: +(performance.now() - start).toFixed(3), sha256: createHash("sha256").update(output).digest("hex"), ...counters }));
}
```

:::
