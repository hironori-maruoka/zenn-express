---
title: "原則 22 guard-the-context-window ── 親担当の文脈を守る"
---

大量の調査は範囲を分けて担当に渡し、親には要点と追跡可能な根拠を戻す。

## 使うとき

委任先が実行できる状態と返す証拠を明確にする。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、12,000行のCSVから、主担当が必要な集計だけを受け取る場面を扱います。

### 操作

1. 別担当に全行の確認を依頼する。
2. 主担当には先頭5行と、件数・最初の行番号・SHA-256だけを返す。
3. 著者が同じ入力を独立に集計して結果を照合する。

### 実行結果

要修整87件、最初の該当行137、ハッシュ一致。主担当は全行を会話に取り込まなかった。

## この章で追試する

分担を追試するときは、数の多い合成CSVに「修正が必要な行」の条件を固定し、別セッションへファイルを渡します。主担当の入力には先頭5行だけを置き、戻る回答を件数・行番号・入力SHA-256に固定します。

教材のCSV生成は、137の倍数を `needs-trim`、ほかを `clean` として12,000行を書きます。ヘッダーを行番号に含めません。

```bash
python3 make-csv.py
head -n 5 inputs.csv
python3 audit-csv.py
```

集計担当へは「`inputs.csv` の全件を調べ、ヘッダーを除いた行数、`needs-trim` の件数と最初のデータ行番号、生バイトのSHA-256を返してください。全行は出力しないでください」と依頼します。主担当には最初の5行と集計だけを渡します。著者側で `audit-csv.py` を別に実行し、12,000行・87件・137行目と両者のハッシュを照合します。

## 判断の要点

量を減らすときは根拠も消さず、後から必要な行や元ファイルを特定できる値を返す。

## 教材ファイル

:::details audit-csv.py

```python:audit-csv.py
from pathlib import Path
from hashlib import sha256
import csv

raw = Path("inputs.csv").read_bytes()
lines = raw.decode("utf-8").splitlines()
rows = list(csv.DictReader(lines))
hits = [n for n, row in enumerate(rows, 1) if row["status"] == "needs-trim"]
print(f"rows={len(rows)} needs_trim={len(hits)} first={hits[0]}")
print(sha256(raw).hexdigest())
```

:::

:::details make-csv.py

```python:make-csv.py
from pathlib import Path

with Path("inputs.csv").open("w", encoding="utf-8", newline="\n") as stream:
    stream.write("id,status\n")
    for index in range(1, 12001):
        status = "needs-trim" if index % 137 == 0 else "clean"
        stream.write(f"{index},{status}\n")
```

:::

[原則「guard-the-context-window」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-guard-the-context-window/SKILL.md)
