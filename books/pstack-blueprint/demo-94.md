---
title: "94. 遅い画像変換バッチの原因を測り、改善を積み上げる"
---

6万画素の画像を変換するプログラムで、処理のどこに時間がかかっているかを調べます。同じ結果を返す二つの改善案を比べ、どちらを勧めるかを決めます。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Trace forensics](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-11-trace-forensics)、[Runtime forensics](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-10-runtime-forensics)、[Perf issue](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-14-perf-issue)、[Hillclimb](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-15-hillclimb) |
| 機能スキル | [/why](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-39-why)、[/benchmark-checklist](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-55-benchmark-checklist) |
| 原則 | [attack-the-premise](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-69-attack-the-premise)、[explain-the-number](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-86-explain-the-number) |

![画像変換の遅さを調べ、出力を保って速くする。保存済みCPU記録。paletteが全体の約81％。入力サイズは未特定。新しく60,000画素を変換。同じ色の対応表を60,000回作ると確認。候補A・Bを比較。Aは表を1回だけ作る。Bは表を1バイト配列にし、確保済み出力へ書く。初回の結果。出力は全21回一致。起動込みの中央値は426.3 → 25.7 ms（旧版→B）。](/images/pstack-blueprint/illustrations/demo-94.png)

図は初回に、元のプログラムと二つの改善案をまとめて比較した記録です。案を一つずつ試し、結果を見て次の案を決める手順は[第15章の追加実験](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-15-hillclimb)で追えます。

## 保存済みデータと取り直したデータを照合する

Trace forensics の工程で、保存済みのV8プロファイルを読みました。対象関数 `palette` の自己時間は389 ms、記録時間481 msの約81%でした。コードでは画素ごとに256要素のパレットを作り直していました。保存済みプロファイルから入力サイズは特定できません。`/why` で履歴を見ても教材の初期コミット1件だけだったため、設計者がその実装を選んだ経緯は不明です。別の小さな履歴教材では `/why` が2件の実コミットと差分を読み、固定パレットをバッチごとの入力に変えた理由を特定しました。印刷と画面でパレットが違い、共有すると次のバッチに誤った値を持ち越すためです。この記録は、性能を測った教材の設計理由には使っていません。

Runtime forensics の工程では、カウンタを加えて入力を60,000画素に固定しました。パレットの生成と変換した画素はいずれも60,000回。新規プロファイルでも `palette` の自己時間が445 ms中327 msを占めました。

## 初回は二つの改善案をまとめて比較した

最初の依頼では、元のファイルを残して改善案を別ファイルに作るよう指定しました。Claude Codeは、計測前に二つの候補を用意しました。

- **A**　色の対応表を起動時に一度だけ作り、すべての画素で使い回す。
- **B**　Aに加えて、表の各値を1バイトで持ち、先に確保した出力先に順に書き込む。

Perf issueの手順に沿って、入力と測定区間を固定しました。元の処理、A、Bの順に1回ずつ測り、これを7巡しました。毎回Node.jsを起動し直すので、計測は合計21回です。

| 実装 | 変換の中央値 | 変換の最小〜最大 | 起動込みの中央値 |
|---|---:|---:|---:|
| 旧版 | 401.003 ms | 372.494〜422.632 ms | 426.3 ms |
| A | 3.876 ms | 3.681〜4.161 ms | 29.5 ms |
| B | 0.481 ms | 0.418〜0.558 ms | 25.7 ms |

「変換」は関数 `convert` を呼び出してから結果が返るまでの時間です。旧版はその間に対応表を作ります。AとBは関数を呼ぶ前に表を作るので、その時間は右端の「起動込み」にだけ含まれます。

全21回で出力のハッシュ値（SHA-256）が旧版と一致しました。変換時間は旧版、A、Bの順に短くなり、測定範囲も重なりませんでした。AとBを改善候補として記録し、最も速かったBを勧めました。

ただし、Bは表の持ち方と書き込み方を同時に変えています。この比較だけでは、どちらがどれだけ効いたかは分かりません。

**初回は、Bを元のファイルに反映するかどうかをClaude Codeが依頼者に尋ねたところで終了しました。** この時点では速度の目標も、最低何案試すかも指定していませんでした。

Explain the Numberの観点では、何の時間を比べたかが重要です。旧版からBへの改善は、変換本体だけなら約834倍、起動から終了までなら約17倍です。変換が速くなると、起動などにかかる時間の割合が大きくなります。

## 追試では先に終了条件を決めた

Hillclimbでは、案を試すたびに、変更を残すか戻すかを決めます。さらに、どこまで改善し、最低何案を試したら終えるかも先に決めます。今回は別の作業コピーで、次の条件を設定しました。

- 改善候補を少なくとも2案試す。
- 最も速い候補の変換時間が、7回の中央値で1ミリ秒を下回る。
- すべての計測で、出力のハッシュ値が旧版と一致する。

最初に試したのは、画素を順に読むループの書き方を変える2通りの方法です。どちらも、処理時間のばらつきが旧版と重なり、はっきりした改善は確認できませんでした。

そこで、ループの中で**毎回同じ対応表を作る必要があるのか**を調べました。これがAttack the Premiseの使いどころです。実際に数えると、6万画素に対して対応表も6万回作っていました。

次に、旧版と、初回に作った候補A・Bを改めて測りました。

| 追試で比べた版 | 変換時間の中央値 | 終了条件との照合 |
| --- | ---: | --- |
| 旧版 | 421.970 ms | 比較の基準 |
| A | 3.895 ms | まだ1ミリ秒を超えている |
| B | 0.489 ms | 1ミリ秒を下回った |

A・Bの2案を調べ、Bが時間の目標を満たし、旧版を含む全21回で出力が一致しました。**追試は、先に決めた三つの条件がそろったので終了しました。** Bの最も遅い回は1.086ミリ秒でした。今回の目標は7回の中央値に対して設定しています。

:::details 測定条件と、その後の確認

ループの書き方を比べる実験では、同じNode.jsプロセスの中で各案を7回ずつ測りました。追試では、旧版が439.928ミリ秒、通常配列の `map` が431.517ミリ秒、添字付きループが442.313ミリ秒でした。別の同一プロセスでの比較でも、それぞれ402.9、386.7、395.3ミリ秒で、測定範囲が重なりました。上の表は各回ともNode.jsを起動し直した値です。

初回と追試の後、独立のセッションで `/benchmark-checklist` を呼び、追試の測定区間、エラー0、1スレッド、32論理CPUと低い機器負荷、変換画素数と出力ハッシュを照合しました。ここで示した時間は、教材の合成入力を使ったローカルでの実測値です。

続くCodexでの作業では、原因を除いた版を非公開の教材PR #8に載せました。試行順を残したPR #9では、候補AとBを別コミットにしました。各PRのhead `8d4bc86` と `f24492f` でActionsを実行し、6万画素の出力ハッシュが全版で一致しました。

:::

## 手元で確かめる

自分のバッチで試すときは、`node --cpu-prof batch.mjs 60000` のように固定入力でプロファイルを採ります。計装したプロセスの所要時間は改善倍率の計算から外します。旧版・候補の出力ハッシュは、変換本体の時間と一緒に残します。

保存済みのプロファイルを自分で作る場合は、教材フォルダーで `node --cpu-prof --cpu-prof-name=baseline.cpuprofile batch.mjs 60000` と起動し、次に「取得済みの `baseline.cpuprofile` を Trace forensics で調べ、再計測せずに `palette` の自己時間と `batch.mjs` の対応箇所を返してください」と依頼します。出力に関数名、自己時間、呼び出し元の行がそろうことを確かめます。二つのループ案は `node compare-loops.mjs`、パレット生成の回数は `node batch.instrumented.mjs 60000`、旧版と候補A・Bの比較は `node bench.mjs` で確かめられます。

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
// 同じ6万画素で、元・A・Bを1回ずつ測る組をRUNS巡する。計測するたびにNode.jsを起動する。
// 元の版とsha256・出力キー・export名が異なれば不採用。実行のたびにresults/runs.tsvを作り直し、計測結果を順に記録する。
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
