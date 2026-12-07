---
title: "プレイブック 03 Trace forensics ── 保存済みトレースの診断"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 03 Trace forensics |
| 何ができるか | 保存されたプロファイルやログの採取条件を読み、ソースに対応づけ、分かる範囲を説明する。 |
| 使うとき | 保存済みの計測やログを受け取り、その記録から何が確定できるか知りたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Trace は「実行の痕跡」。Runtime forensics と対になる名前で、こちらは保存された記録を調べます。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/trace-forensics.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　保存済みのCPUプロファイルとコード履歴を照合する。

**実行する理由**　本番と同じ条件で取り直せないとき、手元の資料で言えることと、再計測が必要な仮説を分けるためです。

**実務での入力例**

> `/pstack:poteto-mode` 遅かった画像変換バッチのCPUプロファイルが残っています。
>
> この記録とコードから、どの処理に時間が集中したかを調べてください。
>
> プロファイルは取り直さず、判断できない点も挙げてください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 保存されたCPUプロファイルを、固定版の trace-forensics プレイブックに沿って調査してください。既存の .cpuprofile とコードから、確定事項と仮説を分け、プロファイルを再採取しないでください。/why の定義を読み、現在の小さい入力向けの方針の根拠をコードと履歴から示し、稼働時に確かめることを挙げてください。変更は不要です。

:::

### コマンド実行後の流れ

![保存されたCPUの記録から重い関数を見つける。保存トレース。baseline.cpuprofile。関数に時間を割り当てる。paletteは481 ms中389 ms。観測の範囲。時間の約81％。画素数は未特定。](/images/pstack-blueprint/illustrations/topic-11-trace-forensics.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　保存済みのサンプルを関数に割当"] --> S2["2　パレット関数の時間を集計"]
    S2 --> S3["3　記録にある根拠の範囲を確かめる"]
```

1. **保存済みのサンプルを関数に割当。** .cpuprofile のノードIDとサンプルを対応付ける。
2. **パレット関数の時間を集計。** palette のサンプルに対応する timeDeltas を合計する。
3. **記録にある根拠の範囲を確かめる。** 入力画素数が記録されているかを確かめる。

### 実行結果

palette の自己時間は389 ms、全体481 msで約81%。入力画素数は特定できなかった。

**既存の実行ログ（抜粋）**

```text
- 保存済み profile(`baseline.cpuprofile`)の自己時間を再集計した。`palette`(batch.mjs:2)が 388.8 ms / 480.8 ms = 80.9%。GC は 14.6 ms(3.0%)。`decision.tsv` の 389/481 ms(81%)と一致する。
```

## 補足

`.cpuprofile` はサンプルと関数の対応を記録した CPU プロファイル。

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
