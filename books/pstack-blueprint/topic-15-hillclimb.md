---
title: "プレイブック 07 Hillclimb ── 反復改善"
---

測定条件、目標、試行回数の下限を決め、変更を一つずつ試し、証拠で採否を決める。

## 使うとき

そもそもの原因が不明なら診断や Perf issue から始める。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、画像変換をどこまで速くすれば終えてよいか決める場面を扱います。

### 操作

1. 2案以上、最良の中央値1 ms未満、出力ハッシュ一致を終了条件にする。
2. 候補Bは候補Aの改善の上に追加した版。3つの版を別プロセスで7回ずつ実行する。
3. 採用した二案を別コミットで教材PR #9へ載せる。

### 実行結果

終了条件を定めた追試で候補Aは3.895 ms、Bは0.489 ms。二案を比較し、ハッシュが一致した時点で止めた。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node bench.mjs
```

## 判断の要点

速い計測が一度出たことより、打ち切り条件のすべてを満たしたかを確認する。

## 教材ファイル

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

:::details batch.candidate-a.mjs

```js:batch.candidate-a.mjs
// 候補A: 「もう一度やらない」。パレットを一度だけ作り、convert の形は原本のまま。
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
const table = Array.from({ length: 256 }, (_, j) => (j * 3 ^ (j << 2) ^ (j >>> 2)) & 255);
export function convert(input) {
  return Uint8Array.from(input, value => table[value]);
}
if (process.argv[1]?.endsWith("batch.candidate-a.mjs")) {
  const input = Uint8Array.from({ length: +(process.argv[2] ?? 16000) }, (_, i) => (37 * i + (i >> 4)) % 256);
  const start = performance.now();
  const output = convert(input);
  console.log(JSON.stringify({ size: input.length, elapsedMs: +(performance.now() - start).toFixed(3), sha256: createHash("sha256").update(output).digest("hex") }));
}
```

:::

:::details batch.candidate-b.mjs

```js:batch.candidate-b.mjs
// 候補B: 候補Aに加え、Uint8Array のパレットと確保済み出力への単純ループ(「より安くやる」)。
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
const table = Uint8Array.from({ length: 256 }, (_, j) => (j * 3 ^ (j << 2) ^ (j >>> 2)) & 255);
export function convert(input) {
  const out = new Uint8Array(input.length);
  for (let i = 0; i < input.length; i++) out[i] = table[input[i]];
  return out;
}
if (process.argv[1]?.endsWith("batch.candidate-b.mjs")) {
  const input = Uint8Array.from({ length: +(process.argv[2] ?? 16000) }, (_, i) => (37 * i + (i >> 4)) % 256);
  const start = performance.now();
  const output = convert(input);
  console.log(JSON.stringify({ size: input.length, elapsedMs: +(performance.now() - start).toFixed(3), sha256: createHash("sha256").update(output).digest("hex") }));
}
```

:::

:::details bench.mjs

```js:bench.mjs
// 固定ハーネス: 60000画素、各 RUNS 回、A,B,C,A,B,C... の交互実行。1回ごとに新しい node プロセス。
// 原本と sha256・出力キー・export 名が違えば不採用。結果は results/runs.tsv に追記される。
import { spawnSync } from "node:child_process";
import { appendFileSync, mkdirSync, writeFileSync } from "node:fs";
import { performance } from "node:perf_hooks";

const SIZE = 60000, RUNS = 7;
const files = { original: "batch.mjs", "candidate-a": "batch.candidate-a.mjs", "candidate-b": "batch.candidate-b.mjs" };
const names = Object.keys(files);
mkdirSync("results", { recursive: true });
const tsv = "results/runs.tsv";
writeFileSync(tsv, "run\tvariant\telapsed_ms\twall_ms\tsha256\tkeys\texports\terrors\n");
const rows = Object.fromEntries(names.map(n => [n, []]));
let errors = 0, ref = null;

const exportsOf = f => spawnSync("node", ["-e", `import("./${f}").then(m=>console.log(Object.keys(m).join(",")))`], { encoding: "utf8" }).stdout.trim();
const exp = Object.fromEntries(names.map(n => [n, exportsOf(files[n])]));
for (let r = 1; r <= RUNS; r++) {
  for (const n of names) {
    const t0 = performance.now();
    const p = spawnSync("node", [files[n], String(SIZE)], { encoding: "utf8" });
    const wall = performance.now() - t0;
    let e = 0, o = {};
    try { o = JSON.parse(p.stdout); } catch { e++; }
    const valid = p.status === 0 && o?.size === SIZE && exp[n] === "convert"
      && Number.isFinite(o.elapsedMs) && /^[a-f0-9]{64}$/.test(o.sha256);
    if (!valid) e++;
    if (ref === null && !valid) {
      throw new Error("The original did not produce a valid timing and SHA-256 baseline");
    }
    const keys = Object.keys(o ?? {}).join(",");
    ref ??= { sha: o.sha256, keys };
    if (o?.sha256 !== ref.sha || keys !== ref.keys) e++;
    errors += e;
    rows[n].push({ el: o?.elapsedMs, wall });
    appendFileSync(tsv, [r, n, o?.elapsedMs, wall.toFixed(1), o?.sha256, keys, exp[n], e].join("\t") + "\n");
  }
}
const med = a => { const s = [...a].sort((x, y) => x - y); return s[s.length >> 1]; };
console.log("reference sha256:", ref.sha, "| output keys:", ref.keys, "| exports:", JSON.stringify(exp));
console.log("total errors:", errors, "| pixels per run:", SIZE, "| runs per variant:", RUNS);
process.exitCode = errors > 0 ? 1 : 0;
for (const n of names) {
  const el = rows[n].map(x => x.el), wl = rows[n].map(x => x.wall);
  console.log(`${n}: elapsedMs median=${med(el).toFixed(3)} min=${Math.min(...el).toFixed(3)} max=${Math.max(...el).toFixed(3)} | process wall ms median=${med(wl).toFixed(1)} min=${Math.min(...wl).toFixed(1)} max=${Math.max(...wl).toFixed(1)}`);
}
```

:::

[プレイブック「Hillclimb」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/hillclimb.md)
