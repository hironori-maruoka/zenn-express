---
title: "プレイブック 06 Perf issue ── 性能問題"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 06 Perf issue |
| 何ができるか | 出力の正しさを先に固定し、ボトルネックを観察し、変更前後を同じ条件で測る。 |
| 使うとき | 時間や資源の使い方を改善したいとき。改善を繰り返す場合は Hillclimb も使う。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Perf は performance（性能）の略。Perf issue は「性能上の問題」です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/perf-issue.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　一つのボトルネックを計測し、出力を保って改善する。

**実行する理由**　同じ負荷で前後を測ると、処理を省いたり別の区間を測ったりして速く見えるケースと、本当の改善を区別できるためです。

遅い処理を特定して一度の修正を測り直す場合はPerf issueが候補です。公式手順では変更前後のトレースを採り、`benchmark-checklist` で計測値を点検し、最後にPRを準備します。目標まで改善を反復する場合はHillclimbが候補です。この例はローカルの検証で止めます。

**実務での入力例**

> `/pstack:poteto-mode` 画像変換バッチが遅いので、一番時間がかかる処理を特定して直してください。
>
> 変更前後のCPUプロファイルを採り、計測は同じ60,000画素で各7回。出力は同じにしてください。
>
> 計測条件を点検し、変換時間の中央値・範囲と出力ハッシュを示してください。
>
> 今回はローカルの検証までで、pushやPR作成は不要です。

当時の入力には、関連する手順と原則を明示した検証条件も含まれます。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 固定版 runtime-forensics、perf-issue、hillclimb、benchmark-checklist、attack-the-premise、explain-the-number の定義を読んで、保存済み情報を調べた前工程から稼働中の測定へ進めます。決定の条件は出力APIsとsha256同一、固定60000画素、各5〜7回、中央値とばらつき。元のファイルは保ち、計測付き版と検証できる改善候補を別ファイルに作り、実際にNodeで動かしてください。仮説と変種、試行ごとの採否・単位を記録し、計測で認めていない手順を実行済みとしないでください。

:::

### コマンド実行後の流れ

![画像変換の初回計測で、処理を変えて比べる。旧版　画素ごとに表を作る。中央値　変換401.003 ms／全体426.3 ms。候補A　表を1回作って共用。中央値　変換3.876 ms／全体29.5 ms。候補B　出力先を先に確保して順に書く。Aを引き継ぎ、表も1枠1バイトに変更。中央値　変換0.481 ms／全体25.7 ms。比較の結果。同じ60,000画素を各版7回処理。全21回の出力ハッシュが一致。](/images/pstack-blueprint/illustrations/topic-14-perf-issue.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　旧版のパレット生成を計測"] --> S2["2　生成を減らした候補を測る"]
    S2 --> S3["3　変換時間と同一出力を照合"]
```

1. **旧版のパレット生成を計測。** 旧版でCPUプロファイルを採り、計装で60,000画素に対してパレットを60,000回作っていることを確かめる。
2. **生成を減らした候補を測る。** パレットを一度だけ作る版と型付き配列版を用意し、各7回測る。
3. **変換時間と同一出力を照合。** 変換本体の中央値と出力SHA-256を比較する。

### 実行結果

当時の計測は、60,000画素を各版7回、毎回新しいNode.jsプロセスで実行した結果です。各欄は中央値（最小–最大）です。

| 版 | 変換本体（ms） | 起動を含むプロセス全体（ms） |
| --- | --- | --- |
| 旧版 | 401.003（372.494–422.632） | 426.3（399.6–460.8） |
| 候補A | 3.876（3.681–4.161） | 29.5（28.1–33.8） |
| 候補B | 0.481（0.418–0.558） | 25.7（23.9–27.5） |

21回すべてで出力のSHA-256が一致しました。値は `a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c` です。下の抜粋と章末の初回計測ログは同じ計測を示します。改善後のCPUプロファイルは、この実演の記録では確認できません。

**記録から抜粋（必要な項目を表示）**

```text
{"variant": "original", "runs": 7, "convertMedianMs": 401.003, "processMedianMs": 426.3}
{"variant": "candidate-a", "runs": 7, "convertMedianMs": 3.876, "processMedianMs": 29.5}
{"variant": "candidate-b", "runs": 7, "convertMedianMs": 0.481, "processMedianMs": 25.7}
```

## 補足

旧版は各画素でパレットを作り、候補は表を先に作って再利用する。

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

:::details 初回計測ログ（records/runs.tsv）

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
