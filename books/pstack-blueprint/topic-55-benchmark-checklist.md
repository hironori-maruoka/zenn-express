---
title: "スキル 25 /benchmark-checklist ── 性能計測を検査する"
---

負荷、測定単位、反復、ばらつき、出力の同等性を見て測定を評価する。

## 使うとき

仮説から改善を何回も試す手順は Hillclimb。

Claude Codeの入口名は `/pstack:benchmark-checklist` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、性能表を受け取った人が、同条件で測られたか検査する場面を扱います。

### 操作

1. 採用候補の測定で60,000画素、各版7回、交互実行を確認する。
2. 出力のSHA-256とエラー数も見る。
3. 変換本体と親プロセスが測る実時間を分けて報告する。

### 実行結果

独立した /benchmark-checklist の照合で、21実行、出力一致、エラー0と、1スレッドでの比較が確認できた。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node bench.mjs
```

上の計測で出た `runs.tsv` と `bench.mjs` を別セッションへ渡し、`/pstack:benchmark-checklist` に「入力サイズ、各版の回数、起動条件、ハッシュ、エラー、計装の有無を確かめ、変換本体と起動込みの中央値を区別してください」と依頼します。実演の照合では、計装版は原因切り分けとして分け、比較は固定入力・新規プロセス・単一スレッドの範囲で採用しました。当時の判定は `records/audit-excerpt.md` で確認できます。

## 判断の要点

数字の見栄えより、負荷、繰り返し、測定区間、検査結果がそろっているかを見る。

## 教材ファイル

:::details records/audit-excerpt.md

```text:records/audit-excerpt.md
## 判定(測った範囲のみ)

**faster(高速化)**。範囲は次のとおり。
- 60,000 画素の固定入力で、1 回ごとに新しい node v24.11.0 プロセス(コールド)を使った場合。
- WSL2 上の 32 論理 CPU。ロードアベレージは 0.14 で、実行は単一スレッド。

| 版 | convert の elapsedMs(中央値、範囲) | プロセス wall(中央値) |
| --- | --- | --- |
| original | 421.970 ms (412.291–438.675) | 451.1 ms |
| candidate-a | 3.895 ms (3.653–4.201) | 29.7 ms |
| candidate-b | 0.489 ms (0.480–1.086) | 26.0 ms |

- 上は新追試の値で、各版 7 回。
- convert の elapsedMs は original → a が約 108 倍、original → b が約 863 倍。
- プロセス全体の wall では original → b が約 17 倍(451.1 → 26.0 ms)。
- 範囲は重ならない。a の最大 4.201 ms は original の最小 412 ms より遥かに小さい。b の最大 1.086 ms は a の最小 3.653 ms より小さい。

この判定が**及ばない範囲**:
- 他の入力サイズ。
- ウォーム状態(steady state)。
- 本番の並行度や本番設定。
- candidate-b の残り時間の限界。0.489 ms は短すぎて profile しておらず、限界は未同定。

## 2 系列を混ぜない

- **系列 1: 元の計測(2026-12-01 21:00 頃)**
  - 出典は `results/runs.tsv` と `results/decision.tsv`。
  - original 401.003 ms(372.494–422.632)、a 3.876 ms(3.681–4.161)、b 0.481 ms(0.418–0.558)、各 n=7。
  - 中央値 401.003 は、runs.tsv の 7 値を並べ替えた 4 番目と一致した。
- **系列 2: 新追試(input 先頭の時刻 12:49Z = 21:49 JST)**
  - 出典は `benchmark-audit-input.txt` の 13〜16 行目(上表)。
  - 追試の生の per-run 行は、手元のファイルに残っていない。`runs.tsv` の更新時刻は 21:00 のままである。
  - したがって追試の中央値/最小/最大は、サマリ行を信じるしかなく、**生データからの再計算はできていない**。
  - `freshRuns: 21, attempts: 2, bestMedianMs: 0.489` を出したラッパは、提供ファイルに無い。
- 2 系列の差は、original が +5%(401.0 → 422.0)、a と b はほぼ同じである。系列 1 の original の範囲(372–423)に系列 2 の中央値は収まる。
- 数値は系列ごとに別に引用する。平均や統合はしていない。
- **loop 様式比較(input の 4〜7 行目)** は第 3 の別系列である。
  - original 439.9 / ordinary-map 431.5 / index-loop 442.3 ms(中央値、n=7)。
  - これは `bench.mjs` のものではない。`ordinary-map` と `index-loop` のソースはワークスペースに無く、再現できない。
  - 3 つとも約 430〜440 ms で、範囲が重なる(414–518)。「ループの書き方は限界ではない」という裏付けにはなるが、この系列の数値は上の表と混ぜない。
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

[機能スキル「/benchmark-checklist」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/benchmark-checklist/SKILL.md)
