---
title: "プレイブック 12 Eval ── 盲検評価"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 12 Eval |
| 何ができるか | 同じ自然な依頼を条件別に送り、候補と審査者から必要な情報を伏せ、同じ尺度で成果物を比べる。 |
| 使うとき | スキルや条件の違いが結果に効いたかを、同じ入力と採点基準で比較するとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Eval は evaluation（評価）の略。登録の有無など条件を変えて結果を比較します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/eval.md) |

## 実演

### 実行環境

登録あり・なしで同じ部署データを渡し、モデルごとの実行回数をそろえた。

### コマンドの概要と意図

**コマンド概要**　帳票スキルの有無を比較する評価を計画する。

**実行する理由**　入力や採点者の期待が異なると、出力の差がスキルによるものか判断できないためです。

**実務での入力例**

> `/pstack:poteto-mode` 日報スキルの有無で出力が変わるか、評価の計画を作ってください。
>
> 採点だと分かる名前や資料を作業場所に置かず、各候補に同じ日常の依頼を送る計画にしてください。
>
> 採点者には条件名とモデル名を伏せ、匿名IDを付けた全出力と採点基準をまとめて渡してください。
>
> 基準は単位、入出力件数、ゼロ行、値の一致と余分な行の有無です。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 評価を設計する。固定版 eval プレイブックを実ファイルから読み、教材の同じ日報依頼で report-skill を登録した環境と未登録の環境を、同条件で別セッションとして比較する手順を書いてください。採点者は別ベンダーのCodexに、条件名を伏せた成果物を渡す。基準は出力の単位、入出力件数、0の行の残存、値の一致。実行前に手順と指標を計画書で渡し、未実行と明記してください。

:::

### コマンド実行後の流れ

![条件を伏せると、スキルの効果を数字で見られる。スキルなし。全4基準を満たした出力 0/5。条件を隠して採点。単位・件数・明細などを照合。スキルあり。全4基準を満たした出力 5/5。](/images/pstack-blueprint/illustrations/topic-20-eval.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　比較条件と採点基準を準備"] --> S2["2　スキルあり・なしを各5件生成"]
    S2 --> S3["3　条件を伏せて4項目を採点"]
```

1. **比較条件と採点基準を準備。** Claude Codeが、スキル以外の条件をそろえた比較計画と採点基準を用意する。
2. **スキルあり・なしを各5件生成。** 後続の別セッションで、同じ部署データと依頼から登録あり・なしを各5件生成する。
3. **条件を伏せて4項目を採点。** 条件名を隠して別セッションに渡し、単位・入出力件数・ゼロ行・値と余分な行の有無を採点する。

### 実行結果

全基準を満たしたのは登録あり5/5、登録なし0/5。差は件数の明記と余分な合計行に出た。

**既存の実行ログ（抜粋）**

```text
| ID | JPY | 入出力件数・2行 | A=0 | 値と余分な行なし | 条件 |
|---|---|---|---|---|---|
| Q01 | ○ | ○ | ○ | ○ | Haiku・あり |
| Q02 | ○ | × | ○ | × | Sonnet・なし |
| Q03 | ○ | ○ | ○ | ○ | Sonnet・あり |
| Q04 | ○ | ○ | ○ | ○ | Haiku・あり |
条件なしの各帳票は、入力／出力の両件数を明示せず、部署と同じ表に合計行を含みました。Q05の「部署数 2」は入力／出力件数を個別に示しません。合格はSonnetあり3/3、なし0/3、Haikuあり2/2、なし0/2。入力は2行の合成データに固定しています。
```

## 補足

比較対象は同じ依頼に対する10件。各条件でSonnet 3件、Haiku 2件を読んだ。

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
