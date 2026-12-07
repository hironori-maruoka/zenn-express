---
title: "94. 遅い画像変換バッチの原因を測り、改善を積み上げる"
---

60,000画素の合成入力を変換する教材で、実装が遅い理由をプロファイルから調べ、出力を保ったまま二段階で改善します。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Trace forensics](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-11-trace-forensics)、[Runtime forensics](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-10-runtime-forensics)、[Perf issue](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-14-perf-issue)、[Hillclimb](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-15-hillclimb) |
| 機能スキル | [/why](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-39-why)、[/benchmark-checklist](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-55-benchmark-checklist) |
| 原則 | [attack-the-premise](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-69-attack-the-premise)、[explain-the-number](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-86-explain-the-number) |

![画像変換の遅さを調べ、出力を保って速くする。保存済みCPU記録。paletteが全体の約81％。入力サイズは未特定。新しく60,000画素を変換。同じ色の対応表を60,000回作ると確認。候補A・Bを比較。Aは表を1回だけ作る。Bは表を1バイト配列にし、確保済み出力へ書く。初回の結果。出力は全21回一致。起動込みの中央値は426.3 → 25.7 ms（旧版→B）。](/images/pstack-blueprint/illustrations/demo-94.png)

本文の実演記録をもとにした説明図。

## 保存済みデータと取り直したデータを照合する

Trace forensics の工程で、保存済みのV8プロファイルを読みました。対象関数 `palette` の自己時間は389 ms、記録時間481 msの約81%でした。コードでは画素ごとに256要素のパレットを作り直していました。保存済みプロファイルから入力サイズは特定できません。`/why` で履歴を見ても教材の初期コミット1件だけだったため、設計者がその実装を選んだ経緯は不明です。別の小さな履歴教材では `/why` が2件の実コミットと差分を読み、固定パレットをバッチごとの入力に変えた理由を特定しました。印刷と画面でパレットが違い、共有すると次のバッチに誤った値を持ち越すためです。この記録は、性能を測った教材の設計理由には使っていません。

Runtime forensics の工程では、カウンタを加えて入力を60,000画素に固定しました。パレットの生成と変換した画素はいずれも60,000回。新規プロファイルでも `palette` の自己時間が445 ms中327 msを占めました。

## 改善を一段ずつ測る

Perf issue の測定で、画素数・出力のハッシュ・測定区間を固定しました。Hillclimb の試行は各実装を順に入れ替え、毎回新しいNodeプロセスで7回ずつ実行しました。候補の中央値が下がり、最大値も一つ前の最小値より小さいときに採用します。

| 実装 | 変換本体の中央値 | 最小〜最大 | 起動と待機を含む実時間の中央値 |
|---|---:|---:|---:|
| 旧版 | 401.003 ms | 372.494〜422.632 ms | 426.3 ms |
| A　パレットをモジュール読み込み時に一度作る | 3.876 ms | 3.681〜4.161 ms | 29.5 ms |
| B　さらに型付き配列と確保済み出力にする | 0.481 ms | 0.418〜0.558 ms | 25.7 ms |

変換本体の計測は各版で convert の呼び出しを囲みます。旧版の画素ごとのパレット生成はこの区間に入ります。AとBはパレットをモジュール読み込み時に作るため、変換本体の区間に入りません。親プロセスが測る実時間には、起動とモジュール初期化が入ります。

21回すべてで変換結果のSHA-256が旧版と一致しました。AとBを採用し、Bを推奨にしました。Explain the Number が効くのは、変換本体の約834倍と、プロセス全体の約17倍を区別する場面です。起動なども含む処理では、改善後の本体以外が全体時間の多くを占めます。

Attack the Premise の対象は「どのループ記法なら速いか」という問いの前に、パレットを毎画素作る必要があるかを見ることです。著者が別の同一プロセス比較で、毎画素の生成を残した通常配列の `map` と添字付きループを各7回測ると、中央値はそれぞれ386.7 msと395.3 msでした。同じ比較での旧版は402.9 msで、両案とも測定範囲は旧版に重なり、最大値が旧版の最小値を下回る採用条件を満たしませんでした。

順序も追試しました。別の作業コピーで先に「候補を少なくとも2案検査し、最小の中央値が1 ms未満、全出力のハッシュが一致したら終了」と定めました。二つのループ案が同じ採用条件を満たさないことを計測し、その後に計装で毎画素の生成を改めて確認しました。続けてA・Bを測るとAの中央値は3.895 ms、Bは0.489 ms。各版7測定の21回すべてで出力が一致し、2案の検査を終えて停止しました。`/benchmark-checklist` を独立のセッションで呼び、追試の区間、エラー0、1スレッド、32論理CPUと低い機器負荷、変換画素の実数と出力ハッシュを照合しました。速度はこの合成入力での結果です。候補Bは型付き配列と出力の先行確保を組み合わせた効果です。二つの寄与は個別に測っていません。チェックリストの独立照合は元計測と追試の後に実行しました。続くCodexでの引き継ぎでは、原因を除いた版を非公開の教材PR #8に載せました。試行順を残したPR #9では、候補AとBを別コミットにしました。各PRのhead `8d4bc86` と `f24492f` でActionsを実行し、60,000画素の出力ハッシュが全版で一致しました。上の中央値はローカルで測定した値です。

## 手元で確かめる

自分のバッチで試すときは、`node --cpu-prof batch.mjs 60000` のように固定入力でプロファイルを採ります。計装したプロセスの所要時間は改善倍率の計算から外します。旧版・候補の出力ハッシュは、変換本体の時間と一緒に残します。

保存済みのプロファイルを自分で作る場合は、教材フォルダーで `node --cpu-prof --cpu-prof-name=baseline.cpuprofile batch.mjs 60000` と起動し、次に「取得済みの `baseline.cpuprofile` を Trace forensics で調べ、再計測せずに `palette` の自己時間と `batch.mjs` の対応箇所を返してください」と依頼します。出力に関数名、自己時間、呼び出し元の行がそろうことを確かめます。二つのループ案は `node compare-loops.mjs`、パレット生成の回数は `node batch.instrumented.mjs 60000`、採用候補3版の比較は `node bench.mjs` で確かめられます。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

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

:::details compare-loops.mjs

```js:compare-loops.mjs
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
import { convert } from "./batch.mjs";
const input = Uint8Array.from({ length: 60000 }, (_, i) => (37*i+(i>>4))%256);
const table = () => Array.from({length:256},(_,j)=>(j*3^(j<<2)^(j>>>2))&255);
const variants = {
  original: convert,
  "ordinary-map": a => Uint8Array.from(Array.from(a).map(n=>table()[n])),
  "index-loop": a => {const out=new Uint8Array(a.length);for(let i=0;i<a.length;i++)out[i]=table()[a[i]];return out},
};
const expected=createHash("sha256").update(convert(input)).digest("hex");
const samples = Object.fromEntries(Object.keys(variants).map(name => [name, []]));
for (let i = 0; i < 7; i++) {
  for (const [name, operation] of Object.entries(variants)) {
    const start = performance.now();
    const output = operation(input);
    samples[name].push(performance.now() - start);
    if (createHash("sha256").update(output).digest("hex") !== expected) throw Error(name);
  }
}
for (const [name, times] of Object.entries(samples)) {
  times.sort((a, b) => a - b);
  console.log(JSON.stringify({name, n: 7, min: times[0], median: times[3], max: times[6], sameHash: true}));
}
```

:::
