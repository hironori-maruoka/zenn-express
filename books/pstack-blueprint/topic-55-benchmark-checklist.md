---
title: "スキル 25 /benchmark-checklist ── 性能計測を検査する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 25 `/benchmark-checklist` |
| 何ができるか | 負荷、測定単位、反復、ばらつき、出力の同等性を見て測定を評価する。 |
| 使うとき | 性能比較の数字を採用する前に、負荷・反復・測定範囲などの条件を照合するとき。 |
| 呼び出し方 | `/pstack:benchmark-checklist` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Benchmark は比較の基準や測定、checklist は「点検表」。測定値を比較できる条件がそろったかを確認します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/benchmark-checklist/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　画像変換のベンチマーク結果と計測条件を監査する。

**実行する理由**　処理だけの時間と起動込みの時間が混ざった数字を、性能改善の根拠として使わないようにするためです。

**実務での入力例**

> `/pstack:benchmark-checklist` 60,000画素で測った画像変換の結果をレビューしてください。
>
> 生データとスクリプトから、条件、出力の一致、計装と本計測の違いを確認してください。
>
> 高速化を裏付けられるかを先に判断し、その判断がどの測定条件に限られるか添えてください。

:::details 実演で使った入力（当時の記録）

> /pstack:benchmark-checklist 固定版 /benchmark-checklist を最初に Read し、本教材60,000画素の再試行の raw evidence benchmark-audit-input.txt と bench.mjs、batch.instrumented.mjs を実際に照合してください。物理限界はあくまでCPUバッチなので、桁と処理数を照合し、clock速度など未確認なら書く。元の計測と新追試の結果を混ぜず、計装と本計測を分け、測った範囲の判定と7項目の根拠を benchmark-audit.md に保存してください。ファイル1つ以外なし。

:::

### コマンド実行後の流れ

![再測定の集計を、二つの測定区間で読む。各版7回の中央値。同じ60,000画素、毎回新しいNode.js。変換本体のみ。旧版421.970 → B 0.489 ms。起動から終了まで。旧版451.1 → B 26.0 ms。](/images/pstack-blueprint/illustrations/topic-55-benchmark-checklist.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　同条件の再測定かを監査"] --> S2["2　出力一致とエラー数を照合"]
    S2 --> S3["3　測定区間別に高速化の範囲を判断"]
```

1. **同条件の再測定かを監査。** 採用候補の測定で60,000画素、各版7回、交互実行を確認する。
2. **出力一致とエラー数を照合。** 出力のSHA-256とエラー数も見る。
3. **測定区間別に高速化の範囲を判断。** 変換本体と親プロセスが測る実時間を分けて報告する。

### 実行結果

監査の判定は、60,000画素の固定入力を各回新しいNode.jsプロセスで処理した範囲での高速化です。再測定で旧版と候補Bの中央値を比べると、変換本体は421.970 msから0.489 msへ、起動込みは451.1 msから26.0 msへ短縮しました。

監査担当は再測定のサマリで、各版7回、全出力一致、エラー0、単一スレッドでの比較を確認しました。監査時に渡された再測定の資料には各回の生ログがなく、中央値と範囲はサマリの値です。初回計測は別の記録として照合しました。

**教材の検査ログ（抜粋）**

```text
total errors: 0 | pixels per run: 60000 | runs per variant: 7
```

## 補足

`bench.mjs` は3方式を測る教材。pstackのスキルには、すでに測った結果と計測条件を渡した。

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
