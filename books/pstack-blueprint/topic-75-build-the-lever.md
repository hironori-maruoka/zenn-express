---
title: "原則 10 build-the-lever ── 人の反復を道具に渡す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 10 build-the-lever |
| 何ができるか | 同じ確認を安全に繰り返せるよう、スクリプトや小さな検査に切り出す。 |
| 使うとき | 同じ手作業や確認が繰り返され、道具や自動検査へ置き換えられるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Lever は「てこ」。繰り返す作業や検証を少ない手間でできる道具の比喩です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-build-the-lever/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　帳票の単位と行数を確認する検査を作る。

**実行する理由**　毎回の目視確認で見落としていた条件を、担当が替わっても同じ方法で検証できるようにするためです。

**実務での入力例**

> `/pstack:poteto-mode` 毎朝の日報で、単位と行数を手で見ています。
>
> 単位の欠落とゼロ行の取りこぼしを検出できる検査を作ってください。
>
> 正しい出力と誤った出力で結果が分かれることも確認してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 日次帳票の専用スキルを設計してください。固定版 authoring-a-skill、build-the-lever、encode-lessons-in-structure の定義を読み、Cursor内蔵create-skillがない場合はその差を明記して、report-skill/SKILL.md と再実行可能な検査を作ってください。単位の欠落を検出し、ゼロを見落とさないことを確認してください。リモート投稿はしません。

:::

### コマンド実行後の流れ

![毎回目で見ていた帳票条件を検査に渡す。帳票。単位・行数・明細を照合。正常と失敗を試す。単位欠落やゼロ件行の欠落を拒否。同じ検査を使う。生成時と教材PR #11のCI。](/images/pstack-blueprint/illustrations/topic-75-build-the-lever.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　単位・行数・明細を照合する検査を作る"] --> S2["2　欠落・余分な行・ゼロ行を試す"]
    S2 --> S3["3　帳票生成と教材CIで同じ検査を使う"]
```

1. **単位・行数・明細を照合する検査を作る。** Claude Codeが、入力の通貨単位・行数・明細と出力を比べる帳票スキルとチェッカーを作る。
2. **欠落・余分な行・ゼロ行を試す。** 著者が後続の教材検査で単位欠落、件数違い、余分な行、0行の脱落を渡す。
3. **帳票生成と教材CIで同じ検査を使う。** 実際の帳票生成に使い、そのチェッカーを教材PRのCIでも呼ぶ。

### 実行結果

既存の欠落例は拒否され、有効な帳票は通過。教材PR #11の検査も通った。

**教材の検査ログ（抜粋）**

```text
PASS good
PASS missing-unit
PASS zero-count-omitted
```

## 補足

毎回目で読む代わりに、単位・件数・明細をチェッカーで点検し、CIからも呼び出す。

:::details records/pr11-ci.txt

```text:records/pr11-ci.txt
PR #11, workflow chapter-exercises, run 46661473851, conclusion=success
CHECKED_OUT_SHA=f62e8b93d820fc1868f4bc261e6d7402ab2fb0fd
CHECK lessons/96-skill
PASS good
PASS missing-unit
PASS dropped-zero-row
PASS extra-total
```

:::

:::details ci/check.sh

```bash:ci/check.sh
bash report-skill/test.sh
```

:::

:::details .github/workflows/lessons.yml

```yaml:.github/workflows/lessons.yml
name: chapter-exercises
on:
  pull_request:
    paths:
      - 'lessons/**'
permissions:
  contents: read
jobs:
  chapter:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: |
          set -e
          printf 'CHECKED_OUT_SHA=%s\n' "$(git rev-parse HEAD)"
          for lesson in lessons/*; do
            test -f "$lesson/check.sh" || continue
            printf '\nCHECK %s\n' "$lesson"
            (cd "$lesson" && bash check.sh)
          done
```

:::

:::details data.json

```json:data.json
{"currency":"JPY","rows":[{"department":"A","amount":0},{"department":"B","amount":1500}]}
```

:::

:::details report-skill/SKILL.md

````markdown:report-skill/SKILL.md
---
name: report-skill
description: Write the daily report (日次帳票) from a data.json of department amounts. Use when asked for a daily report, 日次帳票, or 日次レポート. Always states the unit and the input and output counts.
---

# 日次帳票

入力は `{"currency": "JPY", "rows": [{"department": "A", "amount": 0}, ...]}` の形。

次の形式で `report.md` を書く。

```
単位: JPY
入力件数: 2
出力件数: 2
- A: 0
- B: 1500
```

- `単位` は入力の `currency` をそのまま書く。円か千円かを推測しない。
- 入力と過不足なく同じ行を出力する。明細の行頭は「- 」とし、空行を除き、例にない見出し・集計・重複行は加えない。`amount` が 0 の行も省かない。
- `入力件数` は `rows` の件数、`出力件数` は書いた行の件数。

書いたら必ず実行する。失敗したら直してから返す。

```
python3 report-skill/check_report.py data.json report.md
```

過去の差戻し: `docs/incidents.md`(単位の明示漏れが2回)。
````

:::

:::details report-skill/check_report.py

```python:report-skill/check_report.py
#!/usr/bin/env python3
"""Check a daily report against its data.json and list deviations."""
from collections import Counter
import json
import re
import sys


def check(data, report):
    errors = []
    expected = Counter((row["department"], row["amount"]) for row in data["rows"])
    expected_count = len(data["rows"])
    fields = report.splitlines()

    units = [line.removeprefix("単位:").strip() for line in fields if line.startswith("単位:")]
    if len(units) != 1:
        errors.append("単位の行が1件必要")
    elif units[0] != data["currency"]:
        errors.append(f"単位が入力と違う: {units[0]} != {data['currency']}")

    for label in ("入力件数", "出力件数"):
        prefix = f"{label}:"
        values = [line.removeprefix(prefix).strip() for line in fields if line.startswith(prefix)]
        if len(values) != 1 or not re.fullmatch(r"\d+", values[0]):
            errors.append(f"{label}の数値を1件書く")
        elif int(values[0]) != expected_count:
            errors.append(f"{label}が {values[0]}、期待 {expected_count}")

    entries = Counter()
    for line in fields:
        if not line.startswith("- "):
            if line.strip() and not line.startswith(("単位:", "入力件数:", "出力件数:")):
                errors.append(f"書式の異なる行: {line}")
            continue
        match = re.fullmatch(r"- (.+?):\s*(-?\d+)\s*", line)
        if not match:
            errors.append(f"書式の異なる行: {line}")
            continue
        department, amount = match.groups()
        entries[department, int(amount)] += 1

    for (department, amount), multiplicity in (expected - entries).items():
        errors.append(f"必要な行が不足: {department}={amount}（{multiplicity}行）")
    for (department, amount), multiplicity in (entries - expected).items():
        errors.append(f"余分な行: {department}={amount}（{multiplicity}行）")
    return errors


if __name__ == "__main__":
    if len(sys.argv) != 3:
        sys.exit("usage: check_report.py data.json report.md")
    with open(sys.argv[1], encoding="utf-8") as f:
        data = json.load(f)
    with open(sys.argv[2], encoding="utf-8") as f:
        report = f.read()
    errs = check(data, report)
    for error in errs:
        print("NG:", error)
    print("OK" if not errs else f"{len(errs)} problem(s)")
    sys.exit(1 if errs else 0)
```

:::

:::details report-skill/test.sh

```bash:report-skill/test.sh
#!/usr/bin/env bash
# Rerunnable inspection: skill structure plus good and bad reports. Run from anywhere.
set -u
cd "$(dirname "$0")/.."
fail=0
t=$(mktemp -d)
trap 'rm -rf "$t"' EXIT

expect() { # name want_exit report_text
  printf '%s\n' "$3" > "$t/r.md"
  python3 -I report-skill/check_report.py data.json "$t/r.md" > "$t/out" 2>&1
  got=$?
  if [ "$got" = "$2" ]; then echo "PASS $1"; else echo "FAIL $1 (exit $got, want $2)"; cat "$t/out"; fail=1; fi
}

# skill structure
head -4 report-skill/SKILL.md | grep -q '^name: report-skill$' && echo "PASS frontmatter name" || { echo "FAIL frontmatter name"; fail=1; }
head -4 report-skill/SKILL.md | grep -q '^description: .' && echo "PASS frontmatter description" || { echo "FAIL frontmatter description"; fail=1; }
[ -f report-skill/check_report.py ] && [ -f docs/incidents.md ] && echo "PASS referenced files exist" || { echo "FAIL referenced files"; fail=1; }

expect good 0 $'単位: JPY\n入力件数: 2\n出力件数: 2\n- A: 0\n- B: 1500'
expect missing-unit 1 $'入力件数: 2\n出力件数: 2\n- A: 0\n- B: 1500'
expect wrong-unit 1 $'単位: 千円\n入力件数: 2\n出力件数: 2\n- A: 0\n- B: 1500'
expect dropped-zero-row 1 $'単位: JPY\n入力件数: 2\n出力件数: 1\n- B: 1500'
expect dropped-zero-but-count-claims-2 1 $'単位: JPY\n入力件数: 2\n出力件数: 2\n- B: 1500'
expect zero-count-omitted 1 $'単位: JPY\n入力件数: 2\n- A: 0\n- B: 1500'

expect extra-total 1 $'単位: JPY\n入力件数: 2\n出力件数: 3\n- A: 0\n- B: 1500\n- 合計: 1500'
expect duplicate-line 1 $'単位: JPY\n入力件数: 2\n出力件数: 3\n- A: 0\n- B: 1500\n- B: 1500'
expect malformed-extra-line 1 $'単位: JPY\n入力件数: 2\n出力件数: 2\n- A: 0\n- B: 1500\n- 合計: 1,500'
expect reversed-order 0 $'単位: JPY\n入力件数: 2\n出力件数: 2\n- B: 1500\n- A: 0'

expect alternate-bullet-total 1 $'単位: JPY\n入力件数: 2\n出力件数: 2\n- A: 0\n- B: 1500\n* 合計: 1500'
expect plain-total-line 1 $'単位: JPY\n入力件数: 2\n出力件数: 2\n- A: 0\n- B: 1500\n合計: 1500'

exit $fail
```

:::

:::details docs/incidents.md

```markdown:docs/incidents.md
# 模擬インシデント記録
A: 0121日次は amount を円か千円か明示せず差戻し。
B: 0128週次も金額の単位を明示せず差戻し。
教材用の合成記録。
```

:::
