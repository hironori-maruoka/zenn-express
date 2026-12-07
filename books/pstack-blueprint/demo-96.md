---
title: "96. 帳票の失敗を、次回から防げるスキルと検査に変える"
---

帳票で「1500」とだけ書くと、保守担当には円か千円か分かりません。この章では過去に繰り返した不足を、次の担当も使えるスキルと自動検査に変えます。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Authoring a skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-19-authoring-a-skill)、[Eval](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-20-eval) |
| 機能スキル | [/teach](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-40-teach)、[/automate-me](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-61-automate-me)、[/correct](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-63-correct)、[/how](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-38-how)、[/why](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-39-why)（/teachで再使用） |
| 原則 | [build-the-lever](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-75-build-the-lever)、[encode-lessons-in-structure](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-89-encode-lessons-in-structure) |

![帳票の失敗を、再利用できるスキルと検査にする。失敗例。模擬帳票の単位が抜ける。スキルと検査。単位やゼロ件行などを条件にする。出力を比較。全基準を満たすのは登録あり5/5、なし0/5。](/images/pstack-blueprint/illustrations/demo-96.png)

本文の実演記録をもとにした説明図。

## 失敗を検査に写す

教材の履歴には、日次と週次の帳票で金額の単位を明示しなかった記録が1件ずつあります。入力には単位と、金額0を含む2行があります。Authoring a skill に沿って、Claude Codeの通常のファイル作成で `report-skill/SKILL.md` を作り、「単位は入力から写す」「0の部署も省かない」「入力・出力件数を明示する」を確かめるチェッカーを添えました。

最初の9件はすべて成功しました。その後、独立レビューで、合計行や重複行を足しても旧チェッカーが通ると分かりました。入力と出力を、回数を含む行の集合で比べ、出力件数も入力の行数と照合するように直しました。合計行、重複行、書式違いの追加行と、順序だけ異なる正常例を足し、独立レビューで、別の箇条書き記号や記号のない合計も検出するようにし、掲載版の15件はすべて期待どおりでした。チェッカーは掲載の5行の書式を検査します。盲検の採点では意味が同じ表記も許容しました。正常な帳票は通過し、単位なし、違う単位、金額0の行の脱落などを入れた帳票は拒否されました。人間が繰り返し確かめていた条件を一つの実行コマンドにまとめたのが Build the Lever、欠落を次の実行時に検出可能にしたのが Encode Lessons in Structure です。

## スキルがあると変わるか

pstackの Eval で比較計画を作り、著者がその計画に沿って、「部署別金額から今日の日次帳票を書いて」という同じ依頼を、登録あり／なしで独立したClaude Codeの10セッションに渡しました。Sonnetは各3回、Haikuは各2回です。改訂後のチェッカーで同じ試行をやり直し、登録ありとなしの出力を計10件そろえました。初回と別のCodexセッションに、著者がモデル名と登録条件を伏せてまとめて採点を依頼しました。採点は、単位JPY、入出力各2件の明記、金額0の行、数値と行の一致の4基準で行いました。

| モデル | スキルあり | スキルなし |
|---|---:|---:|
| Claude Sonnet 5.5 | 3/3 | 0/3 |
| Claude Haiku 5.5 | 2/2 | 0/2 |

採点の後でログを照合すると、登録ありの5件はすべてスキルとチェッカーを実行していました。登録なしの5件も、JPYと金額0はすべて記載していました。差が出たのは、入出力件数が書かれておらず、部署別の表に合計行を足した点です。この集計では、同じ入力・同じ帳票様式の条件に限って差を確認しました。

`/correct` では履歴の2件と対策を照合しました。元の教材記録には帳票の全文がないので、著者が単位を省いた日次・週次の模擬帳票を二つのコミットに作り、同じチェッカーへ渡しました。どちらも単位欄の不足で終了コード1、単位を明記した正常例はコード0でした。入力の型だけでは既存Markdownに単位が書かれたことを保証できないため、入力の通貨値を出所として、書かれた帳票を検査します。ここでは `/teach` の材料として、第90章でも使った `/how` と、第94章で仕組みの採用理由を調べた `/why` を再使用します。`/teach` が二つのスキルを呼ぶ試行は、Claude Codeの `disable-model-invocation` で拒否されました。著者が `/pstack:how` と `/pstack:why` を別々に直接起動し、その出力を `/teach` に渡しました。引き継ぎ文書は、帳票を書く担当と、書いた後に動くチェッカーを分け、単位明示の判断を差し戻し2件につないでいます。金額0と件数表記が採用された経緯は、保存された履歴からは特定できません。

`/automate-me` では、模擬の訂正2件を読み、固定した質問を別の段階で出しました。著者が編集担当役として、日次は支払い照合担当、週次は経費監査担当が読むこと、単位の出所を確かめること、検査と未確認項目を返すことを回答しました。Claude Codeのprintでは対話ツールが使えないため、質問と回答の記録を著者がつなぎました。Cursor標準の `create-skill` を使えないため、Claude Codeで手動形式のモード案を作りました。著者はモード案を隔離したClaude Code作業場所へ登録して起動しました。読者と単位を確認し、未実施の検査は未実施として返す動作を観察しました。著者が模擬担当を演じた範囲の検査です。帳票スキルの文書・チェッカー・教材を非公開のPR #11にまとめ、head `f62e8b9` でチェッカーのCIを確認しました。

## 手元で確かめる

自分の帳票へ持ち帰るときは、同じ入力を使い、スキルがある回とない回で依頼文は変えません。出力から採点に不要なモデル名や条件ラベルを外して集めます。採点を戻してからログを開き、各試行でスキルが読み込まれたかを照合します。

CSVや既存文書を入力にするときも、比較条件は入力をそろえてから決めます。この教材の依頼は「data.json の部署別金額から、今日の日次帳票を report.md に書いてください。」です。両方の作業場所に同じ `data.json`、`docs/incidents.md`、中立な説明を置きます。登録ありの作業場所だけにスキルとチェッカーを置き、同じモデルごとに別のCLIセッションを起動します。出力には無作為なIDを付け、スキルとモデルの対応表は別に持ち、採点後に開きます。

追試では、チェッカーの開発とスキルの評価を別の作業場所で行います。

| 作業場所 | 配置と最初の操作 |
|---|---|
| スキルの開発 | 掲載ファイルを `report-skill/` に置き、教材のルートで `bash report-skill/test.sh` を実行 |
| 評価の登録あり | `.claude/skills/report-skill/` に `SKILL.md` と `check_report.py` を置く。スキル内の実行コマンドを `python3 .claude/skills/report-skill/check_report.py data.json report.md` に変更 |
| 評価の登録なし | 共通の入力・履歴・説明を置く。スキルとチェッカーを登録せず、同じ依頼を新規CLIセッションで実行 |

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

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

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

