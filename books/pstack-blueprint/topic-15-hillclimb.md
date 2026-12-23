---
title: "プレイブック 07 Hillclimb ── 反復改善"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 07 Hillclimb |
| 何ができるか | AIが改善案を一つずつ試します。効果があった変更を残し、そこから次の案を試します。 |
| 使うとき | 「画像の変換結果を保ったまま、処理時間を1ミリ秒未満にしたい」のように、守る動作と数値目標があるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Hillclimb は「坂を登る」。これまでに到達した最もよい地点から、次の一歩を試します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/hillclimb.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　6万画素の画像を1枚、1ミリ秒未満で変換します。変換後の色は、どの画素も元のプログラムと同じになることが条件です。

**実行する理由**　今回の実験では、最初の変更で処理時間が約488ミリ秒から約3.6ミリ秒に縮まりました。100倍以上速くなっても、まだ目標には届きません。ここから何を試し、どこで終えるかを決めるのがHillclimbです。

**実務での入力例**

> `/pstack:poteto-mode` Hillclimbで、画像の変換時間を短くしてください。変換後の画素はすべて元のプログラムと同じにしてください。
>
> 改善案を一つずつ試し、変更前と変更後を同じ6万画素で7回ずつ測ってください。毎回、変更を残すか戻すかと、その理由を記録してください。
>
> 少なくとも2案を試し、変換時間の中央値が1ミリ秒を下回ったら終了です。起動時間は含めません。

### コマンド実行後の流れ

**改善案を一つ試し、残すか戻すかを決める。ここまでがHillclimbの1回です。** 同じプログラムを7回動かすのは、たまたま速かった1回に惑わされないためです。

```mermaid
flowchart TD
    A["1案を試し、前後を測る"] --> B("同じ出力で速くなった？")
    B -->|はい| C["変更を残す"]
    B -->|いいえ| D["直前の版に戻す"]
    C --> E("2案以上試した？<br/>中央値は1ミリ秒未満？")
    D --> E
    E -->|どちらかが未達| A
    E -->|両方を達成| F["終了"]
    style C fill:#e1f6ed,stroke:#35856a,color:#11523d
    style D fill:#fff1da,stroke:#c47c2d,color:#743e08
```

1. **測り方を決める。** 同じ入力を使い、変換の開始から終了までを測ります。7回の値を小さい順に並べ、真ん中の4番目を中央値とします。
2. **一つだけ変える。** AIは「どこをどう変えれば速くなるか」という仮説を一つ立て、担当のエージェントにその変更を任せます。
3. **残すか戻すかを決める。** 今回は出力が一致し、変更後の最も遅い回が変更前の最も速い回よりも短ければ採用します。見送った案は次の変更に混ぜません。
4. **続けるか決める。** 1案目で目標に届いても、最低2案という約束があるので次の案を試します。逆に、2案試してもまだ遅ければ、別の案を考えます。

### 実行結果

[第94章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-94)の教材で、**改善案を一つずつ試す追加実験**を行いました。ここでは採否の判断に絞り、補足のスクリプトで各案を比較しました。

このプログラムは、たとえば色番号1を7に、2を14に置き換えます。どの画素でも対応は同じなのに、元のプログラムは画素を一つ読むたびに、全256色の対応表を作り直していました。

| 試したこと | 中央値（変更前 → 後） | 判断 |
| --- | ---: | --- |
| 1案目　表を全画素で使い回す | 487.919 → 3.574 ms | **採用**。まだ目標に届かない |
| 2案目　表の各値を1バイトにする | 3.996 → 3.787 ms | **見送り**。効果が不明 |
| 3案目　出力先を先に確保する | 4.047 → 0.352 ms | **採用**。目標に到達 |

**2案目は、数字が下がったのになぜ戻したのか。** 変更前のままでも、7回の計測値は3.584〜4.859ミリ秒にばらつきました。変更後は3.558〜4.239ミリ秒。二つの範囲が重なるので、今回の基準では見送りです。

そこで、**3案目は1案目のコードから始めました。** 変換後の6万画素を入れる場所を先に用意し、そこへ順に書き込むと、中央値は0.352ミリ秒になりました。

各案の変更前後を7回ずつ測った全42回で、出力は元と一致しました。3案を試して目標も達成したので、**1案目と3案目の変更を残して終了**しました。

:::details 1案目の変更後と2案目の変更前で、なぜ時間が違うのか

新しい案を試すたびに、比較の基準となる版も測り直したためです。表の3.574、3.996、4.047ミリ秒はいずれも1案目のコードを測った値です。

:::

#### 第94章では、なぜ一度の比較で終わったのか

最初に依頼したのは、元のファイルを残し、改善候補を別ファイルに作って比較するところまでです。Claude CodeはAとBを先に作って一緒に測り、最も速かったBを元のファイルに反映するか、依頼者に尋ねました。そこで対話が終わりました。

つまり、**初回はAの結果を見て次の案を決めるという反復を行っていません。** 「2案以上、1ミリ秒未満」という終了条件を決めたのは、その後の追試です。

:::details 初回の依頼と比較結果（第94章の記録）

> /pstack:poteto-mode 固定版 runtime-forensics、perf-issue、hillclimb、benchmark-checklist、attack-the-premise、explain-the-number の定義を読んで、保存済み情報を調べた前工程から稼働中の測定へ進めます。決定の条件は出力APIsとsha256同一、固定60000画素、各5〜7回、中央値とばらつき。元のファイルは保ち、計測付き版と検証できる改善候補を別ファイルに作り、実際にNodeで動かしてください。仮説と変種、試行ごとの採否・単位を記録し、計測で認めていない手順を実行済みとしないでください。

![初回の候補Aは対応表を一度作って共有し、候補BはAに表の持ち方と書き込み方の変更を加えた。](/images/pstack-blueprint/ch94/hillclimb-pixels.png)

初回のBは、今回の追加実験でいう2案目と3案目の変更を同時に含んでいます。Bの結果だけでは、それぞれの効果を分けて判断できません。

![初回は元の処理・A・Bを順に7巡して計21回測定。変換時間の中央値は401.003、3.876、0.481ミリ秒。](/images/pstack-blueprint/ch94/hillclimb-benchmark.png)

:::

## 補足

公式手順では、まず遅さを再現し、軽い入力と重い入力の違いを測れるか確かめます。`/benchmark-checklist` で測り方を点検して固定し、変更前の数値とテスト結果を記録します。各案の採否と理由を `decision.tsv` に残し、採用した変更ごとにコミットします。

改善が続かないときは、別の原因を探ります。残った案にかかる手間が効果に見合わなければ、目標を下げずに、どこまで届いて何が残ったかを報告します。

### 追加実験を手元で試す

追加実験はWindows上のNode.js v24.11.0で行いました。下の5ファイルを同じフォルダーに保存し、1行ずつ実行してください。実行環境によって時間や判断は変わります。

```sh
node step.mjs batch.mjs batch.candidate-a.mjs
node step.mjs batch.candidate-a.mjs batch.table-only.mjs
node step.mjs batch.candidate-a.mjs batch.write-only.mjs
```

各コマンドの出力にある `median` は変更前と変更後の中央値、`accept` は採否、`kept` は次の出発点になるファイルです。上の順番は、1案目を採用し、2案目を見送ったときのものです。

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

:::details batch.table-only.mjs

```js:batch.table-only.mjs
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
const table = Uint8Array.from({ length: 256 }, (_, j) => (j * 3 ^ (j << 2) ^ (j >>> 2)) & 255);
export function convert(input) {
  return Uint8Array.from(input, value => table[value]);
}
if (process.argv[1]?.endsWith("batch.table-only.mjs")) {
  const input = Uint8Array.from({ length: +(process.argv[2] ?? 16000) }, (_, i) => (37 * i + (i >> 4)) % 256);
  const start = performance.now();
  const output = convert(input);
  console.log(JSON.stringify({ size: input.length, elapsedMs: +(performance.now() - start).toFixed(3), sha256: createHash("sha256").update(output).digest("hex") }));
}
```

:::

:::details batch.write-only.mjs

```js:batch.write-only.mjs
import { createHash } from "node:crypto";
import { performance } from "node:perf_hooks";
const table = Array.from({ length: 256 }, (_, j) => (j * 3 ^ (j << 2) ^ (j >>> 2)) & 255);
export function convert(input) {
  const out = new Uint8Array(input.length);
  for (let i = 0; i < input.length; i++) out[i] = table[input[i]];
  return out;
}
if (process.argv[1]?.endsWith("batch.write-only.mjs")) {
  const input = Uint8Array.from({ length: +(process.argv[2] ?? 16000) }, (_, i) => (37 * i + (i >> 4)) % 256);
  const start = performance.now();
  const output = convert(input);
  console.log(JSON.stringify({ size: input.length, elapsedMs: +(performance.now() - start).toFixed(3), sha256: createHash("sha256").update(output).digest("hex") }));
}
```

:::

:::details step.mjs

```js:step.mjs
import { spawnSync } from "node:child_process";
import { strict as assert } from "node:assert";
const [base, next] = process.argv.slice(2);
const names = [base, next];
const samples = [[], []];
const digest = "a727ff23aee08df270ade26b72bcdf9d3b0ec411de7323eb1146ec7f590f3a4c";
for (const name of names) {
  const lib = await import("./" + name);
  assert.deepEqual(Object.keys(lib), ["convert"]);
  const reference = await import("./batch.mjs");
  for (const input of [new Uint8Array(0), Uint8Array.of(3, 3, 127, 0, 255), Uint8Array.from({length:256}, (_,i)=>i)]) {
    assert.deepEqual(lib.convert(input.slice()), reference.convert(input.slice()));
  }
}
for (let i=0; i<7; i++) {
  for (let j=0; j<2; j++) {
    const p = spawnSync(process.execPath, [names[j], "60000"], {encoding:"utf8"});
    assert.equal(p.status, 0);
    const rec = JSON.parse(p.stdout);
    assert.deepEqual(Object.keys(rec), ["size", "elapsedMs", "sha256"]);
    assert.equal(rec.size, 60000);
    assert.equal(rec.sha256, digest);
    assert.ok(Number.isFinite(rec.elapsedMs) && rec.elapsedMs > 0);
    samples[j].push(rec.elapsedMs);
  }
}
const times = samples.map(a => [...a].sort((a,b)=>a-b));
const accept = times[1][6] < times[0][0];
console.log(JSON.stringify({time:new Date().toISOString(),node:process.version,system:process.platform,names,samples,median:times.map(s=>s[3]),accept,kept:names[Number(accept)],sameOutput:true,errors:0}));
```

:::

### 初回の一括比較を手元で試す

第94章の初回と同じ3通りを比較するには、`batch.mjs` と `batch.candidate-a.mjs` に次の2ファイルを加えて、`node bench.mjs` を実行します。`bench.mjs` には公開教材向けのエラーチェックを加えています。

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
