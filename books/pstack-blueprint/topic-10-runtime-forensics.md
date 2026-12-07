---
title: "プレイブック 02 Runtime forensics ── 稼働中の診断"
---

実プロセスから新しい計測データを採り、観察した現象を機構に結び付ける。

## 使うとき

保存資料だけを渡されたときは Trace forensics が入口になる。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、遅い画像変換の現在の実行を調べる場面を扱います。

### 操作

1. 入力を60,000画素に固定する。
2. パレット関数の呼び出しを数え、CPUプロファイルを取り直す。
3. 呼び出し回数と関数の自己時間を突き合わせる。

### 実行結果

パレット生成は60,000回。新規プロファイルで palette の自己時間は445 ms中327 msだった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node --cpu-prof --cpu-prof-name=baseline.cpuprofile batch.instrumented.mjs 60000
node profile.mjs baseline.cpuprofile
```

`profile.mjs` は、サンプルごとのノードIDを関数名へ引き、`palette` 自身に当たったサンプルの `timeDeltas` だけを足します。各差分はマイクロ秒なので1,000で割るとミリ秒になります。`paletteShare` の分母はサンプル差分の合計です。値は実行ごとに変わります。

## 判断の要点

計装は原因を調べる作業。速度改善を計るときは計装を外す。

## 教材ファイル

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

[プレイブック「Runtime forensics」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/runtime-forensics.md)
