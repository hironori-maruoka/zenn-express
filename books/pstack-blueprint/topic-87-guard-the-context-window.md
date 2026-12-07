---
title: "原則 22 guard-the-context-window ── 親担当の文脈を守る"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 22 guard-the-context-window |
| 何ができるか | 大量の調査は範囲を分けて担当に渡し、親には要点と追跡可能な根拠を戻す。 |
| 使うとき | 大量のログやデータを扱い、主担当は要約と根拠だけで判断できるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Context window はモデルが一度に扱う文脈の範囲。Guard は、そこを不要な情報で圧迫しないという意味です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-guard-the-context-window/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　大きなCSVの集計を分担し、主担当は根拠付きの要約を受け取る。

**実行する理由**　12,000行すべてを主担当が読む必要がない仕事で、判断に必要な数値と検証方法を保つためです。

**実務での入力例**

> `/pstack:poteto-mode` 大きなCSVから整形が必要な行の件数を調べてください。
>
> 集計は別担当に任せ、主担当には行数、該当件数、最初の該当行、ハッシュを返してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode Guard the Context Window の教材実演です。固定版の定義を読み、large-check/inputs.csv の全体は主担当自身のコンテキストに入れないでください。独立 Agent を一人起動し、その担当だけが入力を全部処理し、ヘッダー除いた行数・'needs-trim' の件数・最初の該当行・SHA-256と実行コマンドを返すよう依頼してください。入力はこの合成CSV1件だけ。主担当は担当の短い返答と先頭数行だけで報告してください。Node の読み取りコマンドは一つで、禁止が出たら推測せず BLOCKED。外部操作なし。

:::

### コマンド実行後の流れ

![12,000行の調査を渡し、親は要点を引き取る。別担当。CSV全体を集計。要修整87件、最初は行137。主担当。先頭と集計結果を読む。独立計算とハッシュを照合。](/images/pstack-blueprint/illustrations/topic-87-guard-the-context-window.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　全CSVの集計を別担当へ渡す"] --> S2["2　主担当は先頭と集計結果だけ読む"]
    S2 --> S3["3　独立に計算した数値と照合"]
```

1. **全CSVの集計を別担当へ渡す。** 別担当にCSV全件を読んで集計するよう依頼する。
2. **主担当は先頭と集計結果だけ読む。** 主担当は自分で先頭5行だけを読み、別担当から件数・最初の該当行・SHA-256と、集計に使ったコマンドを受け取る。
3. **独立に計算した数値と照合。** 著者が別に計算した数値と照合する。

### 実行結果

要修整87件、最初の該当行137、ハッシュ一致。主担当は全行を会話に取り込まなかった。

**既存の実行ログ（抜粋）**

```text
"rows": 12000,
"needsTrim": 87,
"first": "137,needs-trim",
"parentReadLimit": 5
```

## 補足

`needs-trim` は教材で集計対象に付けた目印。行番号はヘッダーを除く。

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
