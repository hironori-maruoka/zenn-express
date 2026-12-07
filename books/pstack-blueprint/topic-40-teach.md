---
title: "スキル 10 /teach ── 仕組みを教える"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 10 `/teach` |
| 何ができるか | 処理の流れと設計の理由をつなぎ、対象読者の知識に合わせて説明する。 |
| 使うとき | 仕組みの動きと設計の理由を、読み手に合わせて一つの説明にまとめるとき。 |
| 呼び出し方 | `/pstack:teach` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Teach は「教える」。処理の流れと設計の理由を読み手に引き渡す名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/teach/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　帳票の手順と設計理由を引き継ぎ資料にまとめる。

**実行する理由**　次の担当が、操作を再現できるだけでなく、単位を必須にする理由も説明できるようにするためです。

**実務での入力例**

> `/pstack:teach` 新しい担当に日次帳票を引き継ぎたいです。
>
> 現行の作り方と、過去の失敗から単位が必須になった理由を一つにまとめてください。
>
> 初回に使うコマンドと、合格・不合格の見分け方も入れてください。

:::details 実演で使った入力（当時の記録）

> /pstack:teach 先に別セッションで /pstack:how と /pstack:why を直接起動して得た出力を how-output.md、why-output.md に置きました。固定版 /teach とこの2出力の両方を読み、作る仕組み、コード上の手順、過去の失敗が設計に与えた理由を一つの説明にして teach-handoff-final.md に書いてください。ネスト呼び出しが disable-model-invocation で拒否されたため書籍著者が両出力を個別に取得したことと、引き継ぎ先の実行コマンド、観察できる合格・不合格を含めてください。新規ファイル作成以外に変更しない。

:::

### コマンド実行後の流れ

![手順と理由をまとめ、次の帳票担当に渡す。作成担当。帳票の明細と単位を書く。日次・週次の扱いを伝える。確認担当。欠落した模擬帳票は差し戻す。単位を必須にした理由も添える。](/images/pstack-blueprint/illustrations/topic-40-teach.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　別で取得したhowとwhyを読む"] --> S2["2　帳票の手順と単位の理由を一つにする"]
    S2 --> S3["3　著者が引き継ぎ用の検査を確認"]
```

1. **別で取得したhowとwhyを読む。** Claude Codeが、すでに別セッションで作成済みの `/how` と `/why` の出力を読む。
2. **帳票の手順と単位の理由を一つにする。** 帳票の作り方と、単位を必須にした理由を `teach-handoff-final.md` にまとめる。
3. **著者が引き継ぎ用の検査を確認。** 著者が後続の教材検査でチェッカーが仕様どおりに合否を返すことを確認する。

### 実行結果

引き継ぎ文書は、帳票を書く担当と内容を検査するチェッカーの役割を分けました。単位が書かれていなかった模擬帳票は、日次と週次で各1件が差し戻されています。この2件を、単位を必須にした判断の根拠として示しました。

**当時の応答（抜粋）**

```text
- 単位の明示は `docs/incidents.md` の差戻し2件で裏付けられます。
```

## 補足

`how-output.md` は処理の流れ、`why-output.md` は採用理由の調査結果。

:::details records/git-history.txt

```text:records/git-history.txt
git show --name-status --oneline 07d4f88
07d4f88 Chapter 96 fixture
A	README.md
A	data.json
A	docs/incidents.md
```

:::

:::details teach-handoff.md

```text:teach-handoff.md
当時の未コミット資料から判断理由の抜粋。現在の検査手順は本章本文を参照。

## 判断の理由

**単位をそのまま写し、推測しない。** `docs/incidents.md` に、単位の明示漏れで差し戻された記録が 2 件あります（0121 の日次、0128 の週次）。どちらも円か千円かが書かれていませんでした。金額は数字だけだと桁を誤読されるので、検査は単位行の有無と一致の両方を見ます。

**amount が 0 の行も出す。** `data.json` の部門 A は 0 です。0 の行を省くと、「0 だった」と「データが来なかった」の区別が読み手に付かなくなります。README にも「出力件数のゼロを落とさない」とあります。検査は、行が欠けていれば `行が欠落または値違い` で落とします。

**件数を 2 つ書く。** 入力件数と出力件数が並んでいると、行が落ちたことを読み手も検査も気付けます。

**検査を必ず実行する。** SKILL.md は「書いたら必ず実行する。失敗したら直してから返す」としています。書いた本人の目視では、0 の行が抜けたことに気付きにくいからです。

## 検査自体の確認

`report-skill/test.sh` が、良い報告 1 件と悪い報告 5 件（単位なし、単位違い、0 の行の脱落、件数だけ 2 のまま行が欠ける、出力件数なし）で、検査が期待どおりの終了コードを返すかを確かめます。検査を変えたらこれを回してください。

## 履歴と限界

- ローカル履歴は `07d4f88 Chapter 96 fixture` の 1 コミットだけです。ここで追えるのは `README.md`、`data.json`、`docs/incidents.md` までです。`report-skill/` は未コミットなので、SKILL.md と検査の変更理由は履歴からは辿れません。判断の理由は上のとおりファイルの記述から読み取ったもので、書いた人の意図を直接確認したものではありません。
- インシデント記録は教材用の合成データです。
- `check_report.py` は、単位が 1 語（空白なし）であること、金額が整数であることを前提にしています。小数の金額や空白を含む単位が来る場合は、検査の改修が要ります。
- `pstack:how` と `pstack:why` は Skill ツールで呼べませんでした（`disable-model-invocation` により拒否）。この文書はその 2 つのスキルの出力ではなく、ファイルを直接読んで書いたものです。
- この文書を書いた時点で `test.sh` と `check_report.py` は実行していません（実行の承認が得られなかったため）。動作の記述はコードを読んだ内容に基づきます。
```

:::

:::details README.md

```text:README.md
# Reporting fixture
2回同じ誤りが起きた教材履歴は docs/incidents.md。報告に単位と入力件数を明示し、出力件数のゼロを落とさない。
```

:::

:::details records/teach-handoff-excerpt.md

````markdown:records/teach-handoff-excerpt.md
## 要点

この文書は教え方を組み立てた当時の記録です。以下の「当時の検査」は掲載する改良版チェッカーと検査範囲が異なります。

日次帳票は、`data.json` の部門別金額を `report.md` に書き写したものです。書くのは SKILL.md に従う人かエージェントで、`check_report.py` が元データと突き合わせます。`report.md` を作るプログラムはありません。機械的に動くのは検査だけです。

## 作る仕組み

1. `data.json` を読みます。例は `{"currency":"JPY","rows":[{"department":"A","amount":0},{"department":"B","amount":1500}]}` です。
2. `report.md` を次の形で書きます(`report-skill/SKILL.md:12-18`)。

   ```
   単位: JPY
   入力件数: 2
   出力件数: 2
   - A: 0
   - B: 1500
   ```

3. 規則は3つです(`SKILL.md:20-22`)。単位は `currency` をそのまま写し、円か千円かを推測しません。`amount` が 0 の行も省きません。入力件数は `rows` の件数、出力件数は実際に書いた行数です。
4. 書いたら検査を実行し、失敗したら直してから返します(`SKILL.md:24-28`)。

## コード上の手順

`check_report.py` は引数2つ(`data.json` と `report.md`)を読みます。引数の数が違えば usage を出して終了します。`check(data, report)` が4つを見ます。

| 検査 | 内容 |
| --- | --- |
| 単位 | `単位:` 行があり、値が `currency` と一致する |
| 入力件数 | `入力件数:` の値が `len(rows)` と一致する |
| 出力件数 | 当時は `- 部門: 金額` に合う行の実数と照合した。掲載版では元データの件数と照合し、帳票の明細は別に検査する |
| 行の存在 | `rows` の全 `(部門, 金額)` が報告に入っている。0 の行が欠ければ NG |

NG は `NG: ...` を1行ずつ出し、最後に `OK` か `N problem(s)` を出します。終了コードは成功 0、失敗 1 です。

当時は、件数が実数と合っていれば、重複や余分な明細も通りました。掲載版は元データと帳票の明細を出現回数まで照合するため、重複・余分・欠落を拒否します。行順は検査の対象外です。

## なぜこうなっているか

- **単位の明示。** 記録で裏付けられます。`docs/incidents.md` に、単位を書かずに差し戻された事例が2件あります(0121 日次、0128 週次)。同じ誤りが2回起きたため、SKILL.md は単位を `currency` から写すと定め、検査は単位行の有無と一致を見ます。
- **0 の行を省かない。** 「ゼロを落とさない」という文言は README と SKILL.md にあります。ただし 0 の行の脱落が実際の事故になった記録はありません。0 を省くと「0 だった」と「データが来なかった」が区別できなくなる、という理由は、未コミットの旧 `teach-handoff.md` にある書いた側の説明です。採用時の意図を示す記録ではないので、推測として扱ってください。
- **件数を2つ書く。** 採用理由は記録にありません。`incidents.md` に件数の問題は出てきません。入力と出力を並べて行の脱落を見つけやすくする狙い、という読みは、検査の構造と旧 `teach-handoff.md` からの推測です。当時のチェッカーは出力件数を実際の行数と照合し、件数だけ2のまま行を落とす書き方を捕まえました。掲載の追試版でも、帳票の行と元データの全行を別途照合して拒否します。
- **検査を必ず走らせる。** 書いた本人の目視では 0 の行の欠落に気付きにくいから、というのも旧 `teach-handoff.md` の説明で、推測の扱いです。

履歴はローカルに `07d4f88 Chapter 96 fixture` の1コミットだけです。これは `README.md`、`data.json`、`docs/incidents.md` を足したものです。`report-skill/` は未コミットで、SKILL.md と検査を誰がいつなぜ書いたかは辿れません。インシデント記録は教材用の合成データです。
````

:::

:::details records/why-output.md

```text:records/why-output.md
## 結論

通貨単位、金額0の行、入力件数と出力件数を報告で求める理由は、記録上は次の二つに分かれます。

- 単位の明示は、記録で裏付けられます。
- 0の行と二つの件数は、理由の一部がファイルに書かれています。ただし、採用を決めた時点の議論は履歴に残っていません。

## 履歴の範囲

- コミットは `07d4f88 "Chapter 96 fixture"` の1件だけです（作成者 pstack book lab）。これは `README.md`、`data.json`、`docs/incidents.md` を一度に追加したものです。
- コミットメッセージは題名だけで、理由は書かれていません。PR や議論の記録もありません。
- `report-skill/`、`docs/editor-history/`、`teach-handoff.md`、`eval-plan.md` は未コミットです。SKILL.md と `check_report.py` が、いつ誰によってなぜ書かれたかは履歴から辿れません。

## 項目ごとの根拠

**1. 通貨単位**
- 記録で確認できる根拠:
  - `docs/incidents.md`: 「A: 0121日次は amount を円か千円か明示せず差戻し」「B: 0128週次も金額の単位を明示せず差戻し」。同じ誤りが2回あります。
  - `README.md`: 「2回同じ誤りが起きた教材履歴は docs/incidents.md。報告に単位と入力件数を明示し…」。
  - `SKILL.md`: 「過去の差戻し: docs/incidents.md(単位の明示漏れが2回)」。「単位は入力の currency をそのまま書く。円か千円かを推測しない」。
  - コード: `check_report.py` は `単位:` 行の有無と、`data.json` の `currency` との一致を検査します。
- 判断: 理由は、差戻しが2回起きたことだと言えます。これは記録の文言と一致します。

**2. 金額0の行**
- 記録で確認できる根拠:
  - `README.md`: 「出力件数のゼロを落とさない」。
  - `SKILL.md`: 「全行を出力する。amount が 0 の行も省かない」。
  - `data.json`: 部門Aが0です。
  - コード: `check_report.py` は行の脱落を `行が欠落または値違い` で落とします。
  - `test.sh`: `dropped-zero-row` のケースがあります。
- 記録で確認できない点:
  - `incidents.md` の2件は単位の問題だけで、0の行の脱落は記録されていません。0の行を落とした事故があったかは不明です。
  - `README.md` と `SKILL.md` に「落とさない」とあるのは確認できます。それを決めた経緯は不明です。
- 推測: 0の行を省くと「0だった」と「データが来なかった」が区別できなくなる、という理由です。これは未コミットの `teach-handoff.md` にあります。ただし、それは書いた側の説明です。採用時の意図を直接示す記録ではありません。

**3. 入力件数と出力件数**
- 記録で確認できる根拠:
  - `README.md`: 「単位と入力件数を明示し」。
  - `SKILL.md` の description: 「Always states the unit and the input and output counts」。
  - コード: `check_report.py` は、入力件数が `rows` の件数と一致するかを見ます。出力件数は当時のチェッカーで実際に書いた行数と照合しました。掲載した追試版では、申告した入力件数と出力件数をいずれも元データの行数と比べ、帳票の行も別途照合します。
  - `test.sh`: 件数だけ2のまま行が欠ける `dropped-zero-but-count-claims-2` のケースがあります。
- 記録で確認できない点: 件数を2つ求める採用理由は不明です。`incidents.md` に件数の問題は出てきません。
- 推測: 入力と出力の件数を並べて、行の脱落を読み手と検査の両方が見つけられるようにする狙いだと考えられます。これは `teach-handoff.md` の説明と、検査ロジックの構造からの推測です。
```

:::

:::details records/how-output.md

```text:records/how-output.md
## 生成の流れ

- 入力は `data.json:1` の 1 行 JSON です。`currency` が `JPY` で、`rows` は A=0 と B=1500 の 2 件です。
- `report-skill/SKILL.md:10` が「次の形式で `report.md` を書く」と指示します。形式は `SKILL.md:12-18` にあります。
  - 行は `単位: JPY`、`入力件数: 2`、`出力件数: 2`、`- A: 0`、`- B: 1500` の順です。
- 規則は 3 つです。
  - `SKILL.md:20`: 単位は `currency` をそのまま書きます。円か千円かを推測しません。
  - `SKILL.md:21`: `amount` が 0 の行も省きません。
  - `SKILL.md:22`: 入力件数は `rows` の件数、出力件数は書いた行数です。
- `SKILL.md:24-28`: 書いた後に `python3 report-skill/check_report.py data.json report.md` を実行し、失敗したら直してから返します。
- `SKILL.md:3` の description が、「日次帳票」などの依頼で skill が起動する条件です。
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
