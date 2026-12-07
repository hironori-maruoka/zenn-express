---
title: "スキル 31 /automate-me ── 自分の作業方式を定型化する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 31 `/automate-me` |
| 何ができるか | 履歴と利用者の希望から、繰り返し使う個人モードを作る。 |
| 使うとき | 繰り返し伝えている個人の作業手順やレビュー観点を、使い回せる形にするとき。 |
| 呼び出し方 | `/pstack:automate-me` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Automate me は「私の作業を自動化して」。自分の繰り返し方から専用モードを作る名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/automate-me/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　編集履歴を基に、帳票作りの個人ルールを聞き取る。

**実行する理由**　実際の依頼に表れる好みと、本人に確認すべき例外を分けてから自動化するためです。

**実務での入力例**

> `/pstack:automate-me` 日次帳票のたびに、同じ形式を伝えています。
>
> 既存の編集例を見て、次回に引き継ぐルールを決めるための質問を出してください。
>
> 私が答えるまで設定の保存は待ってください。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:automate-me この教材で /automate-me の規約の聞き取りを実際に二段階で行います。固定版の実ファイルを読んで、docs/editor-history/ の合成記録2件だけを根拠に、教材の編集担当役へ確認すべきことを聞く質問を2問出してください。回答はまだ渡していません。既存のdraftや別セッションの回答は見ず、スキルを保存せず、質問を出した時点で停止。実在のユーザー・他のワークスペース情報は一切使わないでください。CLIの print で対話ツールが使えない場合は質問を最終応答に出し、次に著者が編集担当役として答えます。

**入力 2**

> /pstack:automate-me 固定版 /automate-me と unslop の定義を読み、先に編集担当役へ出した質問の記録 automate-questions.md と、そこに対する別の実際の回答 automate-answers.md を読みます。質問と答えが同時に与えられた想定ではなく、この2回に分かれた実演です。何を確定、何を除外したかを短く示し、合意したモードの内容を editor-mode-v2.md に通常のファイルとして保存してください。Claude Codeのprintでは対話ツールが使えず、create-skillもないので、それぞれ著者の橋渡し・手動形式で補いました。実在の人の環境は使用しない。登録と試運転は別の著者の担当。この一つだけを書いて停止。

**入力 3**

> /editor-mode 帳票編集の模擬場面です。単位も読者も未確定で、検査は未実施です。まず作業前に何を確かめるかと、提出で示す内容だけ、作業の手順を短く返してください。

:::

### コマンド実行後の流れ

![帳票の好みを、次回も質問できるルールにする。編集履歴。毎回調整する項目を拾う。本人の回答。読者・単位の方針を聞く。別セッションで確認。日次・週次の読者と単位を尋ねる。](/images/pstack-blueprint/illustrations/topic-61-automate-me.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　編集履歴から担当者に質問する"] --> S2["2　回答を受けて規約案を保存"]
    S2 --> S3["3　著者が登録し別セッションで確認"]
```

1. **編集履歴から担当者に質問する。** 合成した編集担当の作業記録を読み、作業前に何を確認するかを質問する。
2. **回答を受けて規約案を保存。** 別の入力で回答を渡し、Claude Codeが規約の候補をファイルに保存する。
3. **著者が登録し別セッションで確認。** 著者がその候補を登録し、別セッションで `/editor-mode` を動かして返答を確認する。

### 実行結果

後続の登録済みモードの試運転では、帳票の読者と単位について何を確認すべきかを提示し、まだ確定していない点と未実行の検査を明示しました。

**記録から抜粋（必要な項目を表示）**

```text
1. **読者**: 日次なら支払い照合担当、週次なら経費監査担当です。どちらの帳票か確認し、読者を確定してから作ります。今は未確定です。
2. **単位**: この教材では日次も週次も JPY です。実務ではデータの currency を先に確認します。今は未確定です。
3. **単位の出所**: 元の資料か定義を確認し、記録に残します。
- 単位の出所が未確認です。
- 読者に関する前提が確認できていません。
```

## 補足

「編集担当」は教材の合成人物。`automate-questions.md` は最初の質問、`automate-answers.md` は別のターンで得た回答を保存する。その後に登録した `/editor-mode` を試した。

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
