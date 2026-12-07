---
title: "スキル 31 /automate-me ── 自分の作業方式を定型化する"
---

履歴と利用者の希望から、繰り返し使う個人モードを作る。

## 使うとき

タスク固有の小さなスキルを書く作業は Authoring a skill。

Claude Codeの入口名は `/pstack:automate-me` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、帳票を頼むたびに入力条件を説明しているので、自分の作業方式を定型化する場面を扱います。

### 操作

1. /pstack:automate-me に繰り返している操作と修正事例を渡す。
2. 質問に、模擬担当として読者、単位の出所、返してほしい検査結果を回答する。
3. 生成したモードを隔離環境に登録し、短い依頼で使う。

### 実行結果

試運転で読者と単位が確認され、未実施の検査が未実施と報告された。

## この章で追試する

チェッカーの追試はBashとPython 3.9以降で行います。Claude Codeで帳票生成を試す場合は、登録ありの作業場所で report-skill の SKILL.md と check_report.py を .claude/skills/report-skill/ に置き、SKILL.md に書かれたチェッカーのパスもその場所へ合わせます。比較する登録なしの場所にも同じ data.json と docs/incidents.md を置きます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
bash report-skill/test.sh
```

Claude Codeに渡す入力例です。

> /pstack:automate-me を使ってください。目的は「帳票を頼むたびに入力条件を説明しているので、自分の作業方式を定型化する」です。/pstack:automate-me に繰り返している操作と修正事例を渡す。入力、判断根拠、確認できた範囲を返してください。

`/pstack:automate-me` に「合成の日次記録では支払い照合担当に、週次では経費監査担当に渡した。どちらも単位の出所を調べ、提出時に検査結果と未確認点を返した。何を毎回の規約にできるか、確認質問を出してください」と渡します。模擬の担当者として `records/editor-answers.md` の回答を返し、確認後に作られたモードを教材の `.claude/skills/editor-mode/SKILL.md` と比べます。対話を新しく始めて `/editor-mode` に「日次か週次か未定です。開始前に確かめることと、未確認点を示してください」と頼むと、読者、単位と出所、検査の順に確認する案が出ました。実行記録の抜粋は `records/editor-mode-probe.md` です。

## 判断の要点

質問と回答は非対話モードで著者が別段階でつないだ。個人の実データは使っていない。

## 教材ファイル

:::details records/editor-mode-probe.md

```text:records/editor-mode-probe.md
**作業前に確かめること**
1. **読者**: 日次なら支払い照合担当、週次なら経費監査担当です。どちらの帳票か確認し、読者を確定してから作ります。今は未確定です。
2. **単位**: この教材では日次も週次も JPY です。実務ではデータの currency を先に確認します。今は未確定です。
3. **単位の出所**: 元の資料か定義を確認し、記録に残します。

**手順**
1. 上の3点を確認します。
2. 日次と週次で同じ規約を使い、帳票を作ります。
3. チェッカーか検査を実行します。
4. 結果を提出します。

**提出で示す内容**
- チェッカーまたは検査の結果。
- 未確認点。この場面では次の3つが残っています。
  - 単位の出所が未確認です。
  - 検査を実行できていません。
  - 読者に関する前提が確認できていません。

GitHub や Zenn などへの公開は、教材責任者から明示の返答があるまで行いません。返答がなければ承認待ちと報告します。
```

:::

:::details records/editor-answers.md

```text:records/editor-answers.md
# 模擬の編集担当役の回答

- 質問1は A・B・C・D。日次と週次に共通の規約です。
- 週次の読者は経費監査担当。単位はこの教材では日次も週次もJPYですが、実務ではデータの currency を確認してから書きます。
- 未確認点は、単位の出所が未確認、検査を実行できていない、読者に関する前提が確認できていない、のうち実際に残ったものです。
- 公開操作はGitHubやZennなどへの外部の書き込みです。日次にも適用し、承認は教材責任者から明示の返答があったときだけです。
```

:::

:::details .claude/skills/editor-mode/SKILL.md

```text:.claude/skills/editor-mode/SKILL.md
---
name: editor-mode
description: Use when the user says "editor mode" or /editor-mode, to produce daily and weekly reports in the editor role's conventions.
disable-model-invocation: true
---

# Editor mode

帳票は日次も週次も同じ規約で作る。帳票の種類ごとに規約を分けない。

## 着手前

- 読者を確認してから作る。日次の読者は支払い照合担当、週次の読者は経費監査担当。
- 単位を確認してから作る。この教材では日次も週次も JPY。実務では、書く前にデータの currency を確認する。
- 単位の出所となる元の資料か定義を確認し、記録に残す。

## 提出

提出時は、チェッカーまたは検査の結果と、未確認点を短く返す。

未確認点には、実際に残ったものだけを書く。

- 単位の出所が未確認。
- 検査を実行できていない。
- 読者に関する前提が確認できていない。

残っていない項目は書かない。

## 公開操作

GitHub や Zenn などへの外部の書き込みは、教材責任者から明示の返答があったときだけ行う。日次にも週次にも適用する。返答がなければ公開せず、承認待ちと報告する。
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

[機能スキル「/automate-me」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/automate-me/SKILL.md)
