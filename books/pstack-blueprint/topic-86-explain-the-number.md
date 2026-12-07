---
title: "原則 21 explain-the-number ── 数値の根拠を説明する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 21 explain-the-number |
| 何ができるか | どこからどこまで測ったか、単位、反復、ばらつき、数値で変わる判断を示す。 |
| 使うとき | 計測値を報告・比較するときに、何をどう測った数字か説明する必要があるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Explain the Number は「数字の意味を説明する」。計測の範囲、条件、比較対象を数値と一緒に示します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-explain-the-number/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　画像変換で採用する改善と、報告できる数値を判断する。

**実行する理由**　変換本体の速度差を、Node.jsの起動を含む処理全体の速度差として伝えないためです。

**実務での入力例**

> `/pstack:benchmark-checklist` 画像変換の候補Bを採用できるか判断し、レビュー向けに速度を報告したいです。
>
> 同じ入力で出力が一致し、起動込みの中央値が旧版の半分以下なら採用候補にします。
>
> 変換本体と起動込みの範囲を分け、旧版と候補Bで時間がかかる処理をどこまで特定できたかも示してください。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:poteto-mode 固定版 runtime-forensics、perf-issue、hillclimb、benchmark-checklist、attack-the-premise、explain-the-number の定義を読んで、保存済み情報を調べた前工程から稼働中の測定へ進めます。決定の条件は出力APIsとsha256同一、固定60000画素、各5〜7回、中央値とばらつき。元のファイルは保ち、計測付き版と検証できる改善候補を別ファイルに作り、実際にNodeで動かしてください。仮説と変種、試行ごとの採否・単位を記録し、計測で認めていない手順を実行済みとしないでください。

**入力 2**

> /pstack:benchmark-checklist 固定版 /benchmark-checklist を最初に Read し、本教材60,000画素の再試行の raw evidence benchmark-audit-input.txt と bench.mjs、batch.instrumented.mjs を実際に照合してください。物理限界はあくまでCPUバッチなので、桁と処理数を照合し、clock速度など未確認なら書く。元の計測と新追試の結果を混ぜず、計装と本計測を分け、測った範囲の判定と7項目の根拠を benchmark-audit.md に保存してください。ファイル1つ以外なし。

:::

### コマンド実行後の流れ

![「何倍速いか」は測った区間で変わる。初回計測　各版7回の中央値。同じ60,000画素で旧版とBを比較。変換本体。401.003 → 0.481 ms。約834倍。起動から終了まで。426.3 → 25.7 ms。約17倍。](/images/pstack-blueprint/illustrations/topic-86-explain-the-number.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　入力サイズと出力の同一性を固定"] --> S2["2　変換本体だけで比較"]
    S2 --> S3["3　起動を含む全体の比較も報告"]
```

1. **入力サイズと出力の同一性を固定。** 60,000画素、各版7回、エラー0と出力一致を示す。
2. **変換本体だけで比較。** 変換本体の401.003 msと0.481 msを比較する。
3. **起動を含む全体の比較も報告。** 起動を含む426.3 msと25.7 msも別に比べる。

### 実行結果

最初の計測では、60,000画素を各版7回処理しました。旧版と候補Bの中央値を比較すると、変換本体は約834倍、起動を含むプロセス全体は約17倍の差でした。範囲も同じ試行の記録です。

| 測定区間 | 旧版の中央値（最小–最大） | 候補Bの中央値（最小–最大） |
| --- | --- | --- |
| 変換本体（ms） | 401.003（372.494–422.632） | 0.481（0.418–0.558） |
| プロセス全体（ms） | 426.3（399.6–460.8） | 25.7（23.9–27.5） |

同じ60,000画素の計装では旧版がパレットを60,000回作り、別採取したCPUプロファイルではパレット生成の自己時間が全サンプル時間の約73%を占めました。候補Bの残り時間の主因は特定していません。出力が一致し、プロセス全体の中央値が25.7 msまで短くなったため、掲載した入力例の採用条件を満たします。報告では、約17倍をバッチ全体、約834倍を変換本体の改善として示します。2つ目の入力で監査した再測定は、ここに載せた初回の数値とは別です。

**記録から抜粋（必要な項目を表示）**

```text
{"variant": "original", "runs": 7, "convertMedianMs": 401.003, "processMedianMs": 426.3}
{"variant": "candidate-a", "runs": 7, "convertMedianMs": 3.876, "processMedianMs": 29.5}
{"variant": "candidate-b", "runs": 7, "convertMedianMs": 0.481, "processMedianMs": 25.7}
```

## 補足

変換本体の時間と、別プロセスが測る起動込みの時間は測定区間が異なる。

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
