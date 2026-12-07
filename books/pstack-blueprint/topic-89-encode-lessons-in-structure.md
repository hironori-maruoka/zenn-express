---
title: "原則 24 encode-lessons-in-structure ── 学んだことを仕組みに残す"
---

思い出さないと守れない知見を、型、構造、実行できる検査に反映する。

## 使うとき

過去にミスした入力が実際に拒否されるところまで確認する。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、帳票の単位を毎回注意しても抜ける問題を、工程そのものに反映する場面を扱います。

### 操作

1. 入力にcurrencyを持たせ、スキルに出力必須と書く。
2. チェック処理で単位欠落を模した二つの合成例と正常例を試す。
3. 帳票生成後やCIで同じチェックを使えるようにする。

### 実行結果

単位が欠落した合成例2件は拒否され、正常例は通った。教材PR #11でチェッカーのCIを確認した。

## この章で追試する

チェッカーの追試はBashとPython 3.9以降で行います。Claude Codeで帳票生成を試す場合は、登録ありの作業場所で report-skill の SKILL.md と check_report.py を .claude/skills/report-skill/ に置き、SKILL.md に書かれたチェッカーのパスもその場所へ合わせます。比較する登録なしの場所にも同じ data.json と docs/incidents.md を置きます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
bash report-skill/test.sh
```

二つのNG入力は過去の模擬事例の共通条件を残した追試用です。AとBの値と件数は合っているので、単位の欠落だけで落ちることが分かります。

```bash
python3 report-skill/check_report.py data.json cases/daily-no-unit.md
python3 report-skill/check_report.py data.json cases/weekly-no-unit.md
python3 report-skill/check_report.py data.json cases/with-unit.md
```

日次と週次はどちらも単位欠落の指摘で終了コード1、正常例は `OK` で終了コード0です。

`records/history-test.txt` は当時の合成履歴2件のコミットID、各終了コード、正常例の結果です。掲載の `cases/` は同じ欠落を試すために組み直した教材です。

教材PR #11の `chapter-exercises` ワークフローはheadの `f62e8b93d820fc1868f4bc261e6d7402ab2fb0fd` をチェックアウトし、 `lessons/96-skill/check.sh` から `bash report-skill/test.sh` を実行しました。`records/pr11-ci.txt` にCIログの抜粋を載せています。自分のリポジトリで再利用するなら、ワークフローを `.github/workflows/` に置き、教材の `report-skill/`、`data.json`、`docs/` と `ci/check.sh` の内容を `lessons/96-skill/` に置きます。`ci/check.sh` はコピー先では `check.sh` にします。

掲載のワークフローには、途中の教材が失敗したらその場でCIを止める `set -e` を明示しました。`records/pr11-ci.txt` は元のGitHub実行の記録です。

## 判断の要点

「次から注意する」を、違反すると検査で止まり、使い回せる条件に変える。

## 教材ファイル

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

[原則「encode-lessons-in-structure」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-encode-lessons-in-structure/SKILL.md)
