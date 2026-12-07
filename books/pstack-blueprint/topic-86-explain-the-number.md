---
title: "原則 21 explain-the-number ── 数値の根拠を説明する"
---

どこからどこまで測ったか、単位、反復、ばらつき、数値で変わる判断を示す。

## 使うとき

速さの指標だけで正しさを省かない。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、性能改善の数字を、読者が意味を取り違えずに使える文にする場面を扱います。

### 操作

1. 60,000画素、各版7回、エラー0と出力一致を示す。
2. 変換本体の401.003 msと0.481 msを比較する。
3. 起動を含む426.3 msと25.7 msも別に比べる。

### 実行結果

変換本体は約834倍、起動込みは約17倍だった。測定区間によって改善率が変わった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node bench.mjs
```

当時の7回の測定範囲は、変換本体が旧版372.494〜422.632 ms、候補B 0.418〜0.558 ms。起動込みは旧版399.6〜460.8 ms、候補B 23.9〜27.5 msです。改善率は版ごとに7回の**中央値同士**を割った値です。`records/runs.tsv` に元の21行を載せています。手元で実行した値は、当時の測定とは別の系列として比べます。

オリジナルの `records/runs.tsv` は全行で `exports` が空欄です。この表から確認できるのは各行のハッシュ、出力キー、記録されたエラー数、測定値です。公開関数名は同時期の判断ログに `exports=convert` と記録されています。追試用の `bench.mjs` はこの項目も実際に調べ、測定結果に書き出す版です。

判断ログの掲載時に、残り時間を起動だけへ帰属させていた注記を訂正しました。起動・モジュール初期化・ハッシュ計算・JSON出力・親プロセスの待機などの内訳は個別に測っていません。

## 判断の要点

「何が何倍か」に加えて、入力条件と時間に含めた処理を書いてから数字を伝える。

## 教材ファイル

:::details records/decision.tsv

```text:records/decision.tsv
id	hypothesis	change	before	after	delta	tests	verdict	note
0	palette() rebuilt per pixel is the limiter (premise)	none; instrumented batch.instrumented.mjs + fresh --cpu-prof	-	paletteCalls=60000 for 60000 px; palette self 327 ms of 445 ms (73%) in profile	-	sha256 equal, errors=0	premise confirmed	profile run is not a reported timing; saved baseline.cpuprofile showed 389 of 481 ms (81%)
1	do not redo it: build the table once (mantra 2)	batch.candidate-a.mjs	401.003 ms median (372.494-422.632, n=7, 60000 px)	3.876 ms median (3.681-4.161, n=7)	-397.127 ms (-99.0%, about 103x)	sha256 equal, keys equal, exports=convert, errors=0 in 7/7	kept (passes: median lower and max 4.161 < original min 372.494)	elapsedMs of cold node process, includes JIT warmup; process wall 426.3 -> 29.5 ms median
2	do it cheaper: Uint8Array table + preallocated output loop (mantra 7), on top of 1	batch.candidate-b.mjs	3.876 ms median (A)	0.481 ms median (0.418-0.558, n=7)	-3.395 ms vs A (-87.6%); -400.522 ms vs original (-99.9%)	sha256 equal, keys equal, exports=convert, errors=0 in 7/7	kept (max 0.558 < A min 3.681)	process wall 25.7 ms median (23.9-27.5); remaining wall time includes other work such as startup and process output; not measured separately
```

:::

:::details records/runs.tsv

```text:records/runs.tsv
run	variant	elapsed_ms	wall_ms	sha256	keys	exports	errors
1	original	422.632	460.8	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
1	candidate-a	4.161	33.8	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
1	candidate-b	0.494	25.1	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
2	original	412.582	441.7	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
2	candidate-a	3.935	31.3	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
2	candidate-b	0.494	27.5	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
3	original	372.494	399.6	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
3	candidate-a	3.681	28.1	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
3	candidate-b	0.418	25.7	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
4	original	391.775	419.2	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
4	candidate-a	3.928	28.5	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
4	candidate-b	0.476	25.7	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
5	original	388.603	416.4	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
5	candidate-a	3.745	30.0	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
5	candidate-b	0.481	23.9	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
6	original	404.535	429.9	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
6	candidate-a	3.694	29.5	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
6	candidate-b	0.452	26.7	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
7	original	401.003	426.3	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
7	candidate-a	3.876	29.0	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
7	candidate-b	0.558	25.4	a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c	size,elapsedMs,sha256		0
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

[原則「explain-the-number」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-explain-the-number/SKILL.md)
