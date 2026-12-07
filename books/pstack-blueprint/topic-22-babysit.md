---
title: "プレイブック 14 Babysit ── PRを見守る"
---

モードを宣言し、CIとレビューを見て、修正したら対象の新しいSHAを確認する。

## 使うとき

マージ命令は別に必要で、出荷は Shipping の承認条件に従う。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、同じ整形PRで、古い失敗と修正後の合格を追う場面を扱います。

### 操作

1. driveを宣言し固定版の watch-pr --pr 1 を起動する。
2. 失敗原因の整形処理だけを直して同じブランチへpushする。
3. 新headで監視し、判定が変わるかを見る。

### 実行結果

81ce7d4 で BLOCKER / failing-checks、8a8d1be で READY。

## この章で追試する

以下は整形・計数を個別に確かめるローカル検査です。PRを試す場合は自分の検証用リポジトリでブランチを分け、CIログには git rev-parse HEAD の結果を記録します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node checks/format-probe.mjs
node checks/count-probe.mjs
```

GitHub側の結果は、自分の検証用非公開リポジトリでPRを作成したあと、次のように現行headを記録して照合します。説明中の番号は実演記録の番号です。

```bash
gh pr view "$PR_NUMBER" --json headRefOid,baseRefName,state
bun "$PSTACK_PLUGIN_DIR/skills/poteto-mode/scripts/watch-pr/watch-pr" \
  --owner "$OWNER" --repo "$REPO" --pr "$PR_NUMBER" --status-only
```

BunとGitHub CLIが必要です。`gh auth status` で教材リポジトリを見られることを確認します。`PSTACK_PLUGIN_DIR` は固定版配布物の `harness/pstack/claude-code`、`OWNER` と `REPO` は自分のリポジトリの所有者名と名前です。watch-prのパスは上のコマンドのとおりで、`bun "$PSTACK_PLUGIN_DIR/skills/poteto-mode/scripts/watch-pr/watch-pr" --help` で起動を確かめます。

最初の失敗から変化を監視する場合は、同じPRで `--status-only` を外して起動し、CIが落ちたheadを記録します。別の端末で失敗した整形だけを直してpushし、再度 `gh pr view "$PR_NUMBER" --json headRefOid` で返る新headとwatch-prの判定を照合します。教材PRのdriveはこの順でした。

同じテストを旧版と修正版に当てます。最初は意図した失敗で終了コード1、次は合格で0です。変更は `return String(name);` に `.trim()` を足した1行で、内側の二つの空白は保持します。

```bash
node --test before/format.test.mjs before/foundation.test.mjs
node --test after/format.test.mjs after/foundation.test.mjs
```

PRで追試する場合は、`before/` の3ファイルを作業ルートへ置いてCIを落とし、同じPRで `format.mjs` だけ `after/` 版に差し替えます。`records/checks.txt` に各head、失敗した出力、監視結果を載せています。

CI用には教材のコピー先とは別に、検証用リポジトリの新しい作業場所を使います。赤を作る最初のコミットのテストファイルは `before/` から写した `format.test.mjs` と `foundation.test.mjs` の2つです。`before/` ・ `after/` のディレクトリそのものはCI用の場所に置きません。

## 判断の要点

READYは統合可能性の判定。マージは所有者の承認を得た別操作として扱う。

## 教材ファイル

:::details records/checks.txt

```text:records/checks.txt
run 46661186456
CHECKED_OUT_SHA=81ce7d44ca43c687b9ea9fef880810115b938232
test: format trims the outside while preserving internal whitespace
+ '  room  A  '
- 'room  A'
tests 2, failed 1; watch-pr: BLOCKER / failing-checks

run 46661839672
CHECKED_OUT_SHA=8a8d1be89dff6cf4e8b3908860eb9b1f3d456732
tests 2, failed 0; watch-pr: READY
```

:::

:::details .github/workflows/verify.yml

```yaml:.github/workflows/verify.yml
name: verify
on:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  practice:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: |
          printf 'CHECKED_OUT_SHA=%s\n' "$(git rev-parse HEAD)"
          node --test
```

:::

:::details after/foundation.test.mjs

```js:after/foundation.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";

test("synthetic test runner is connected", () => assert.equal([1, 2].length, 2));
```

:::

:::details after/format.test.mjs

```js:after/format.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { format } from "./format.mjs";

test("format trims the outside while preserving internal whitespace", () => {
  assert.equal(format("  room  A  "), "room  A");
});
```

:::

:::details after/format.mjs

```js:after/format.mjs
export function format(name) {
  return String(name).trim();
}
```

:::

:::details before/foundation.test.mjs

```js:before/foundation.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";

test("synthetic test runner is connected", () => assert.equal([1, 2].length, 2));
```

:::

:::details before/format.test.mjs

```js:before/format.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { format } from "./format.mjs";

test("format trims the outside while preserving internal whitespace", () => {
  assert.equal(format("  room  A  "), "room  A");
});
```

:::

:::details before/format.mjs

```js:before/format.mjs
export function format(name) {
  return String(name);
}
```

:::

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

[プレイブック「Babysit」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/babysit.md)
