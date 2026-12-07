---
title: "プレイブック 03 Trace forensics ── 保存済みトレースの診断"
---

保存されたプロファイルやログの採取条件を読み、ソースに対応づけ、分かる範囲を説明する。

## 使うとき

採取条件が足りない仮説は、後で稼働中の計測を組んで検証する。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、受け取った保存済みCPUプロファイルから遅い箇所を探す場面を扱います。

### 操作

1. .cpuprofile のノードIDとサンプルを対応付ける。
2. palette のサンプルに対応する timeDeltas を合計する。
3. 入力画素数が記録されているかを確かめる。

### 実行結果

palette の自己時間は389 ms、全体481 msで約81%。入力画素数は特定できなかった。

## この章で追試する

以下は自分で保存トレースを作る準備です。作成後は別セッションで「この保存済みプロファイルを再計測せずに調べ、palette の自己時間、記録時間、入力サイズが分かるかを返してください」と依頼します。時間そのものは環境や実行で変動します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node --cpu-prof --cpu-prof-name=baseline.cpuprofile batch.mjs 60000
node profile.mjs baseline.cpuprofile
```

`profile.mjs` は、サンプルごとのノードIDを関数名へ引き、`palette` 自身に当たったサンプルの `timeDeltas` だけを足します。各差分はマイクロ秒なので1,000で割るとミリ秒になります。`paletteShare` の分母はサンプル差分の合計です。値は実行ごとに変わります。

## 判断の要点

後から計測した数値と比較するときは、入力と起動条件が同じかを別に確認する。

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

[プレイブック「Trace forensics」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/trace-forensics.md)
