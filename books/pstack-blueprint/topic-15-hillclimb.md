---
title: "プレイブック 07 Hillclimb ── 反復改善"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 07 Hillclimb |
| 何ができるか | 目標と守る動作を伝えると、AIが変更案を一段ずつ試し、同じ条件で変化を測り、採否を記録しながら終了条件まで進める。 |
| 使うとき | 同じ条件で複数の案を試し、測定結果を見ながら数値目標まで改善を重ねたいとき。たとえば、同じ画像を返したまま変換を速くしたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Hillclimb は「坂を登る」。候補を測り、良い変更を積み重ねる進め方を表しています。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/hillclimb.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　画像変換の出力を保ったまま、速くなった変更だけを一段ずつ重ねる。

**実行する理由**　改善案の実装・計測・採否の記録をまとめて任せ、目標に届いたかを証拠で判断するためです。依頼する人は、速くしたい処理、守る出力、終了条件を決めます。AIは直し方を考えて試し、依頼した人は実測と採否の根拠を確認します。

この教材では、画像を表す6万個の画素の値をまとめて変換します。旧版は、元の色番号を変換後の値に対応づける表（パレット）を、画素を読むたびに作り直していました。同じ表を6万回作っていたため、まずこの繰り返しを減らしました。

![旧版は画素ごとに同じ表を作る。Aは表を一度作って共有する。Bは表の値を1バイトずつ持ち、先に用意した出力先へ順に書き込む。3方式とも同じ画素の値を返す。](/images/pstack-blueprint/ch94/hillclimb-pixels.png)

教材コードをもとにした説明図です。6万画素のうち4画素を選び、値をグレーの濃さで描きました。

**実務での入力例**

> `/pstack:poteto-mode` 画像変換が遅いです。同じ出力を保ったまま速くしてください。
>
> 同じ6万画素で元の処理と各改善案を7回ずつ測り、何を変え、どの案を残したか記録してください。
>
> 少なくとも2案を試してください。出力がすべて元と同じで、起動を除いた画像変換時間の真ん中の値（中央値）が1ミリ秒未満になったら終了です。

この入力例の1ミリ秒という目標は、後述する再測定で使った条件です。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 固定版 runtime-forensics、perf-issue、hillclimb、benchmark-checklist、attack-the-premise、explain-the-number の定義を読んで、保存済み情報を調べた前工程から稼働中の測定へ進めます。決定の条件は出力APIsとsha256同一、固定60000画素、各5〜7回、中央値とばらつき。元のファイルは保ち、計測付き版と検証できる改善候補を別ファイルに作り、実際にNodeで動かしてください。仮説と変種、試行ごとの採否・単位を記録し、計測で認めていない手順を実行済みとしないでください。

:::

### コマンド実行後の流れ

**変更は2段、初回の比較は1セットです。** 公式手順では、まず遅さを再現する入力を選び、改善の指標・目標値・試行回数の下限を決めます。処理が軽い入力と重い入力とで測定結果に差が出ることを確かめて測り方を固定し、変更前の速度とテストの合格を記録します。

担当エージェントに変更を一つずつ任せます。ばらつきを超えて改善し、守るべき動作も確認できた変更を残します。条件を満たさない変更は戻し、採否を記録してから次の変更に着手します。

目標値と試行回数の下限を満たせば終了です。試しやすい案を試し切り、残る案の効果が費用に見合わないときは、最初に決めた目標に対して未達と判定し、行き詰まった理由を報告して終了します。

この実演の初回は、同じ条件で測って採否を決める考え方を使った一括比較です。Claude Code自身がAと、Aの変更を含むBを先に別ファイルへ書き、元の処理と合わせて一つの計測コマンドで比較しました。Bを推奨し、元のファイルへ反映する判断を依頼者に返したところで対話は終わりました。

```mermaid
flowchart TD
    S1["1　元の処理を調べ、表の作成が6万回と確認"] --> S2["2　候補Aと、Aの変更を含むBを別ファイルに作る"]
    S2 --> S3["3　元・A・Bをまとめて測り、Aは元と、BはAと比較"]
    S3 --> S4["4　別の作業コピーで再測定し、Bの目標達成を確認"]
```

1. **元の処理から、どこを変えるか絞る。** 元の処理は画素を読むたびに表を作ります。回数を数える処理を加えた検査では、6万画素に対して表の生成は6万回でした。
2. **候補AとBを別ファイルに作る。** Aは起動時に表を一度だけ作り、全画素で使い回します。BはAの変更を含み、表の値を1バイトずつ格納し、出力先を先に確保して順に書き込みます。
3. **元・A・Bをまとめて測り、二つの変更を評価する。** Aを元と、BをAと比べました。両方とも全計測で出力が一致し、改善候補の最も遅い回でも比較相手の最も速い回を下回ったので、AとBを候補として残しました。
4. **後の再測定で、止める条件を確認する。** 別の作業コピーで、先に「2案以上、変換時間の中央値が1ミリ秒未満、出力がすべて一致」を決めました。表を作り直したままループの書き方だけを変えた2案は、各7回測っても元の処理と測定範囲が重なり、明確な改善が見えないため見送りました。その後に元の処理とA・Bを測り直すと、Bが目標を満たしたので終了しました。

### 実行結果

![元の処理、A、Bを順に1回ずつ測る組を7巡し、初回は合計21回計測した。出力がすべて一致し、Aは元より、BはAより毎回速かったので、2件を改善候補として残した。](/images/pstack-blueprint/ch94/hillclimb-benchmark.png)

初回の計測ログから作成した図です。図の点1つが、Node.jsを起動して同じ6万画素を変換する1回の計測を表します。各版の時間は、変換関数を呼ぶ直前から戻るまでを7回測った中央値です。旧版は変換中に表を作り、A・Bは関数を呼ぶ前に一度だけ表を作ります。A・Bの表を作る時間も含めた比較には、後述の起動から終了までの時間を使います。

初回の比較では、Aの最も遅い回（4.161 ms）が元の最も速い回（372.494 ms）より短く、Bの最も遅い回（0.558 ms）もAの最も速い回（3.681 ms）より短くなりました。6万画素の出力は全21回で一致しました。出力項目の名前と、呼び出し側に公開する関数名 `convert` も元と同じだったため、AとBを改善候補として残しました。

| どの版か | 何を変えたか | 初回の変換時間 | 後の再測定 |
| --- | --- | ---: | ---: |
| 元の処理 | 全画素で同じ表を作り直す | 401.003 ms | 421.970 ms |
| 改善1・A | 表を一度作り、全画素で使い回す | 3.876 ms | 3.895 ms |
| 改善2・B | Aを残し、表の配列と出力先への書き込みを変える | 0.481 ms | **0.489 ms** |

| 何を数えたか | 回数 |
| --- | --- |
| 初回に採否を記録した変更 | **2件。AとBを改善候補として残した** |
| 初回の計測 | **21回。元・A・Bを1回ずつ測る組を7巡** |
| その後に見送った案 | ループの書き方だけを変えた**2案**。元の処理と合わせて各7回 |
| 最後の再測定 | **21回。元・A・Bを各7回** |

初回の採否は `results/decision.tsv` に記録しました。初回と最後の再測定では、それぞれ21回分の出力から作った照合用の値（SHA-256）がすべて同じでした。

再測定でBの変換時間は最大 `1.086 ms` でした。合格条件に使ったのは7回の中央値で、`0.489 ms` は目標の1ミリ秒を下回りました。プログラムの起動から終了までの時間も、中央値で元の約0.45秒からBの約0.026秒に縮まりました。いずれも、この教材の6万画素を使った測定です。

**再測定のログ（抜粋）**

```text
total errors: 0 | pixels per run: 60000 | runs per variant: 7
original: elapsedMs median=421.970 min=412.291 max=438.675 | process wall ms median=451.1 min=439.1 max=466.9
candidate-a: elapsedMs median=3.895 min=3.653 max=4.201 | process wall ms median=29.7 min=29.2 max=33.0
candidate-b: elapsedMs median=0.489 min=0.480 max=1.086 | process wall ms median=26.0 min=24.5 max=29.3
```

## 補足

`batch.mjs` は旧版、`batch.candidate-a.mjs` は表を一度作る版、`batch.candidate-b.mjs` はその改善に配列と書き込み方の変更を重ねた版です。末尾の `bench.mjs` は、公開教材向けに測定値やハッシュの妥当性チェックを加えた版です。本文の数値には、初回とその後の再測定で保存した記録を使いました。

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
