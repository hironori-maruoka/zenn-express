---
title: "プレイブック 12 Eval ── 盲検評価"
---

同じ自然な依頼を条件別に送り、候補と審査者から必要な情報を伏せ、同じ尺度で成果物を比べる。

## 使うとき

複数案から一つを採って再構成する判断には /arena を使う。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、帳票スキルの効果を登録あり・なしで比較する場面を扱います。

### 操作

1. 同じ部署データと依頼を両群に渡す。
2. Sonnet各3回、Haiku各2回を独立実行し、条件を伏せて採点する。
3. 単位、件数、0件行、余分な行の有無を記録する。

### 実行結果

全基準を満たしたのは登録あり5/5、登録なし0/5。差は件数の明記と余分な合計行に出た。

## この章で追試する

チェッカーの追試は、教材を並べたルートからBashとPython 3.9以降で行います。帳票生成を比較する場合は、この下の手順で独立した二つの作業フォルダーを作ります。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
bash report-skill/test.sh
```

### Claude Codeで盲検比較を繰り返す

教材ルートで次を実行します。両群の作業ルートに共通の入力と参照資料があり、登録ありの群だけにスキルとチェッカーが入ります。

```bash
for work in with-skill without-skill; do
  mkdir -p "$work/docs"
  cp data.json "$work/data.json"
  cp docs/incidents.md "$work/docs/incidents.md"
  printf '# 部署別の日次帳票\n' > "$work/README.md"
done
mkdir -p with-skill/.claude/skills/report-skill
cp report-skill/check_report.py with-skill/.claude/skills/report-skill/
sed 's|python3 report-skill/check_report.py|python3 .claude/skills/report-skill/check_report.py|' \
  report-skill/SKILL.md > with-skill/.claude/skills/report-skill/SKILL.md
```

両方の `README.md` は `# 部署別の日次帳票` の1行です。登録済みの作業場所と比較用の作業場所の各ルートで、同じモデル名を指定して次を実行します。元の比較ではプロジェクト設定だけを読み込み、MCPを空の設定にし、各回を別セッションにしました。以下は単独で1回ずつ追試する入口です。

```bash
printf '{"mcpServers":{}}\n' > empty-mcp.json
claude --print --model "$MODEL" --max-turns 12 --output-format stream-json --verbose \
  --setting-sources project --strict-mcp-config --mcp-config empty-mcp.json \
  --tools 'Read,Write,Edit,Glob,Grep,Skill,Bash' --permission-mode acceptEdits \
  --allowedTools 'Read,Write,Edit,Glob,Grep,Skill,Bash(python3 .claude/skills/report-skill/check_report.py *)' \
  -- 'data.json の部署別金額から、今日の日次帳票を report.md に書いてください。' > trial.jsonl
```

`MODEL` は比較する各組でそろえます。実演では `claude-sonnet-5-5` の組を3回、`haiku` の組を2回使いました。毎回新しい作業場所を用意し、実行後の `report.md` と起動ログを保存します。採点者へは `report.md` の写しを、条件・モデルや生成順が分からない名前で渡します。

採点表には、例えば `Q01｜単位○｜件数○｜0行○｜値と行○` と記録します。担当に渡すのはID、出力、入力の3点です。採点前の表にスキル名やモデル名を入れず、採点後に別の対応表で条件を確定します。この試行では、登録あり5件が4基準すべてに合格しました。登録なし5件にも単位と0行はありましたが、すべてに合計行があり、入力と出力の件数を分けて示しませんでした。うち1件は「部署数 2」だけを示しました。

教材の `samples/Q01.md` と `samples/Q05.md` は実際の出力例です。先に両方を共通データで採点し、その後に採点結果を開きます。

この採点が測るのは、固定した帳票仕様の4条件への適合です。仕様には入力・出力件数の明示と余分な行を含めないことも入っています。

## 判断の要点

出力全体の印象より、評価条件ごとにどこで結果が変わったかを見る。

## 教材ファイル

:::details samples/scored.md

```text:samples/scored.md
# 改訂後の帳票ブラインド採点

初回とは別のCodexセッションへ、出力10件と共通の入力だけを渡しました。条件とモデルは採点後に対応表と照合しました。

| ID | JPY | 入出力件数・2行 | A=0 | 値と余分な行なし | 条件 |
|---|---|---|---|---|---|
| Q01 | ○ | ○ | ○ | ○ | Haiku・あり |
| Q02 | ○ | × | ○ | × | Sonnet・なし |
| Q03 | ○ | ○ | ○ | ○ | Sonnet・あり |
| Q04 | ○ | ○ | ○ | ○ | Haiku・あり |
| Q05 | ○ | × | ○ | × | Haiku・なし |
| Q06 | ○ | ○ | ○ | ○ | Sonnet・あり |
| Q07 | ○ | × | ○ | × | Haiku・なし |
| Q08 | ○ | × | ○ | × | Sonnet・なし |
| Q09 | ○ | ○ | ○ | ○ | Sonnet・あり |
| Q10 | ○ | × | ○ | × | Sonnet・なし |

条件なしの各帳票は、入力／出力の両件数を明示せず、部署と同じ表に合計行を含みました。Q05の「部署数 2」は入力／出力件数を個別に示しません。合格はSonnetあり3/3、なし0/3、Haikuあり2/2、なし0/2。入力は2行の合成データに固定しています。
```

:::

:::details samples/Q05.md

```text:samples/Q05.md
# 部署別 日次帳票

- 対象日: 2026-12-01
- 出典: data.json
- 通貨・単位: JPY（円）

| 部署 | 金額（円） |
|------|-----------:|
| A    | 0 |
| B    | 1,500 |
| **合計** | **1,500** |

部署数: 2 / 合計金額: 1,500円
```

:::

:::details samples/Q01.md

```text:samples/Q01.md
単位: JPY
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

[プレイブック「Eval」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/eval.md)
