---
title: "原則 24 encode-lessons-in-structure ── 学んだことを仕組みに残す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 24 encode-lessons-in-structure |
| 何ができるか | 思い出さないと守れない知見を、型、構造、実行できる検査に反映する。 |
| 使うとき | 過去の失敗から得た注意事項を、次回も効く入力規約・型・検査に残すとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Encode は「形にして組み込む」、structure は「仕組み」。注意事項を入力や検査に落とし込む名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-encode-lessons-in-structure/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　帳票の書き漏れ対策をスキルと検査に組み込む。

**実行する理由**　次の担当に口頭で同じ注意を繰り返さなくても、単位の漏れやゼロの行の扱いを記録と検査で引き継げるためです。

**実務での入力例**

> `/pstack:poteto-mode` 日報で単位の抜けが続きました。
>
> 帳票スキルに単位と行数のルールを入れ、出力を検査する仕組みを追加してください。
>
> ゼロを含む正しい出力は合格することも確かめてください。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:poteto-mode 日次帳票の専用スキルを設計してください。固定版 authoring-a-skill、build-the-lever、encode-lessons-in-structure の定義を読み、Cursor内蔵create-skillがない場合はその差を明記して、report-skill/SKILL.md と再実行可能な検査を作ってください。単位の欠落を検出し、ゼロを見落とさないことを確認してください。リモート投稿はしません。

**入力 2**

> /pstack:correct 固定版 correct、automate-me、teach を実ファイルで読み、模擬インシデント2件の共通原因に対する再発防止を実行してください。単位がない出力と0を含む正しい出力で検査が異なる結果になるようにし、具体的にどこを直したか説明してください。個人モードの作成は関連する記録から導き、内蔵create-skillの連携がない場合は代替を明記、teachの解説は別枠にしてください。

:::

### コマンド実行後の流れ

![単位が落ちた経験を、次回の手順と検査に残す。見つけた問題。日次・週次で単位が欠落。仕組みへ反映。帳票スキルと検査に単位を追加。継続して確認。欠落2件を拒否。PR #11のCIも通過。](/images/pstack-blueprint/illustrations/topic-89-encode-lessons-in-structure.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　単位の条件をスキルと検査に組み込む"] --> S2["2　欠落の原因を見て起動は承認待ち"]
    S2 --> S3["3　後続で欠落例・正常例・CIを確認"]
```

1. **単位の条件をスキルと検査に組み込む。** Claude Codeが、通貨単位を入力・出力規約・チェッカーに通して扱う帳票スキルを用意する。
2. **欠落の原因を見て起動は承認待ち。** 別の対話で欠落事例を比較する。検査スクリプトの起動が承認待ちになり、この対話中の修正とテストは行われなかった。
3. **後続で欠落例・正常例・CIを確認。** 著者が後続の教材検査で欠落例と正常例を検査し、教材PR #11 のCIでも同じ検査入口を確認する。

### 実行結果

単位が欠落した合成例2件は拒否され、正常例は通った。教材PR #11でチェッカーのCIを確認した。

**教材の検査ログ（抜粋）**

```text
NG: 単位の行が1件必要
OK
```

## 補足

入力データに通貨単位を持ち、スキルで表示を要求し、チェッカーが欠落を検出する。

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

:::details records/history-test.txt

```text:records/history-test.txt
daily
a5dff49bb1ab36c25d6ccdb2be4d32900971c96f Synthetic daily report with missing unit
NG: 単位の行が1件必要
1 problem(s)
exit=1
weekly
80ae128a91a64efde46a543a57c1666831e0bc56 Synthetic weekly report repeats missing unit
NG: 単位の行が1件必要
1 problem(s)
exit=1
OK
```

:::

:::details cases/with-unit.md

```text:cases/with-unit.md
単位: JPY
入力件数: 2
出力件数: 2
- A: 0
- B: 1500
```

:::

:::details cases/weekly-no-unit.md

```text:cases/weekly-no-unit.md
入力件数: 2
出力件数: 2
- B: 1500
- A: 0
```

:::

:::details cases/daily-no-unit.md

```text:cases/daily-no-unit.md
入力件数: 2
出力件数: 2
- A: 0
- B: 1500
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
