---
title: "スキル 17 /interrogate ── 反証を探して確かめる"
---

対抗する観点から故障の根拠を求め、実行して確かめた指摘を報告する。

## 使うとき

変更の影響範囲を絞る調査は /blast-radius。

Claude Codeの入口名は `/pstack:interrogate` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、「件数は配列の長さ」という扱いを反対側から確かめる場面を扱います。

### 操作

1. /pstack:interrogate の条件を別の二つのセッションに渡す。
2. 普通の配列と、穴のある配列を同じ実装へ渡す。
3. 差が仕様違反か、仕様が未定義かを判断する。

### 実行結果

穴のある配列は長さ3に対して存在する要素が2。穴の扱いは未定義のため修正を保留した。

## この章で追試する

疎な配列の反例は次の1行でも作れます。これは仕様を決めるための入力で、コードを直す操作ではありません。

```bash
node --input-type=module -e 'const rows = ["A",,"C"]; console.log(rows.length, Object.keys(rows).length)'
```

以下は整形・計数を個別に確かめるローカル検査です。PRを試す場合は自分の検証用リポジトリでブランチを分け、CIログには git rev-parse HEAD の結果を記録します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node checks/format-probe.mjs
node checks/count-probe.mjs
```

Claude Codeに渡す入力例です。

> /pstack:interrogate を使ってください。目的は「「件数は配列の長さ」という扱いを反対側から確かめる」です。/pstack:interrogate の条件を別の二つのセッションに渡す。入力、判断根拠、確認できた範囲を返してください。

## 判断の要点

反例をあぶり出す作業と、どちらを仕様として採るかの判断を分ける。

## 教材ファイル

:::details checks/format.mjs

```js:checks/format.mjs
export const format = (name) => String(name).trim();
```

:::

:::details checks/count.mjs

```js:checks/count.mjs
export const count = (rows) => rows.length;
```

:::

:::details checks/format-probe.mjs

```js:checks/format-probe.mjs
import assert from "node:assert/strict";
import {format} from "./format.mjs";
const nonAscii = String.fromCodePoint(26085,26412,35486);
assert.equal(format("  a  b  "),"a  b");
assert.equal(format(" "+nonAscii+" "),nonAscii);
console.log(JSON.stringify({formatted:"a  b",unicodePreserved:true,pass:2}));
```

:::

:::details checks/count-probe.mjs

```js:checks/count-probe.mjs
import assert from "node:assert/strict";
import {count} from "./count.mjs";
assert.equal(count([]),0);
assert.equal(count(["x","y"]),2);
console.log(JSON.stringify({empty:0,two:2,pass:2}));
```

:::

[機能スキル「/interrogate」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/interrogate/SKILL.md)
