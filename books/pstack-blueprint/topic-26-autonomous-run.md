---
title: "プレイブック 18 Autonomous run ── 自律実行"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 18 Autonomous run |
| 何ができるか | 検査できる終了条件を決めてから、一単位ずつ実行し、時刻と結果を記録する。 |
| 使うとき | 長い作業を繰り返し実行し、人が立ち会えなくても合格条件や停止条件を守りたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Autonomous run は「自律的な実行」。確認できる単位を、停止条件まで進める名称です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autonomous-run.md) |

## 実演

### 実行環境

自動反復はローカルタイマーとCodexに置き換えて検証。

### コマンドの概要と意図

**コマンド概要**　CSVの整理を検査しながら自動で回す準備をする。

**実行する理由**　途中のフラグだけで完了と見なさず、各出力に合格の証拠がそろった時点で終了するためです。

終了条件と反復手段が決まっている自律実行では、Autonomous runを選べます。固定版はCursor組み込みの `/loop` で各回を起動します。Claude Codeにも対話セッション内で依頼を繰り返す `/loop` があります。この教材ではPythonのタイマーから毎回Codexを起動しました。 [Claude Codeの反復機能](https://code.claude.com/docs/en/scheduled-tasks)

**実務での入力例**

> `/pstack:poteto-mode` CSVのa・b・cを1件ずつ処理するため、Autonomous run の反復条件を整理してください。
>
> 各回は未完了を一つだけ検査し、3件の検査票がすべて合格したら終了とします。
>
> 起動方法と各回で送る依頼文を示し、ここでは反復をまだ開始しないでください。

Claude Codeで終了条件を確認した後、同じセッションの `/loop` に「未完了のCSVを1件ずつ検査し、3件すべてが合格したら反復を終了してください」と渡します。

初回に渡した入力には `/pstack:figure-it-out` が含まれます。この対話で確認できたのは、自律実行と停止の定義を読み、検査単位を設計したところまでです。

:::details 実演で使った入力（当時の記録）

> /pstack:figure-it-out 既存の単発操作ではデータ整理中に安全に止まれない。固定版 figure-it-out、autonomous-run、pause-safely、sequence-verifiable-units、guard-the-context-window、never-block-on-the-human を参照し、教材のCSV3件を検査可能な単位に分割する実行と停止の手順を設計してください。まずaだけを検証して、操作者の停止指示に備える地点を示してください。作業履歴と証拠は .planning/ に、出力は out/ に。新しいセッションが再開できるファイルを作ってください。弱い結果は未実施と明記。

:::

### コマンド実行後の流れ

以下は当時の実演と、その後に別途行った検査の記録です。

![ローカルで次の1件を選び、残りゼロで止める。開始。aは検査済み。b・cが残る。1回目　bを選び、検査。Codexがbを返し、Pythonが処理を起動。bが合格。2回目　cを選び、検査。同じ手順でcを選び、処理を起動。cが合格。3回目　STOP。全件合格したためCodexがSTOPを返す。](/images/pstack-blueprint/illustrations/topic-26-autonomous-run.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Codeが検査単位を設計"] --> S2["2　著者がCodexの反復を起動"]
    S2 --> S3["3　残りを1件ずつ検査し全件完了で停止"]
```

1. **Claude Codeが検査単位を設計。** Claude Codeが停止条件と検査単位を設計する。この対話は実行承認待ちで止まる。
2. **著者がCodexの反復を起動。** 著者が別に `codex_loop.py` を起動する。各回のCodexは次の未完了単位を返す。
3. **残りを1件ずつ検査し全件完了で停止。** Pythonが選択を検査してCSVの処理を起動し、全件完了の `STOP` で止まる。

### 実行結果

著者がaを検査済みにしてから、ローカルのCodexとPythonで反復を開始しました。Codexは `b → c → STOP` の順に選び、残っていたbとcが順に合格したところで止まりました。

**記録から抜粋（必要な項目を表示）**

```text
{"tick": 1, "decision": "b", "after": ["b\tdone", "c\tpending"]}
{"tick": 2, "decision": "c", "after": ["b\tdone", "c\tdone"]}
{"tick": 3, "decision": "STOP", "after": ["b\tdone", "c\tdone"]}
```

## 補足

`a`・`b`・`c` はそれぞれ個別の入力CSV。`done` は出力と検査票がそろった状態。

:::details data/a.csv

```csv:data/a.csv
id,name,count
1,A,2
2,B,3
```

:::

:::details data/b.csv

```csv:data/b.csv
id,name,count
3,C, 4
4,D,0
```

:::

:::details data/c.csv

```csv:data/c.csv
id,name,count
5,E, 6
6,F,1
```

:::

:::details scripts/cleanup.py

```python:scripts/cleanup.py
#!/usr/bin/env python3
"""Unit-by-unit CSV cleanup with safe stop points.

Usage (run with `python3 -I scripts/cleanup.py ...` from the workspace root):
  baseline                 record sha256 of data/*.csv (refuses to overwrite)
  status                   per-unit state, derived from out/ + receipts
  run <unit> [--simulate-stop-at CHECKPOINT]
  verify <src.csv> <dst.csv>
  selftest                 negative control + transformer test on throwaway files

Exit codes: 0 ok, 1 verification failed, 75 stopped at a checkpoint on request.
Stop request = the file .planning/STOP exists.
"""
import csv
import hashlib
import json
import os
import pathlib
import re
import shutil
import sys
import datetime

ROOT = pathlib.Path(__file__).resolve().parent.parent
DATA, OUT, PLAN = ROOT / "data", ROOT / "out", ROOT / ".planning"
EV = PLAN / "evidence"
STOP = PLAN / "STOP"
BASELINE = PLAN / "baseline.sha256"
UNITS = ["a", "b", "c"]
CHECKPOINTS = ["before-start", "after-transform", "after-verify"]
EXIT_STOPPED = 75


def sha(p):
    return hashlib.sha256(pathlib.Path(p).read_bytes()).hexdigest()


def read(p):
    with open(p, newline="") as f:
        return list(csv.reader(f))


def write(p, rows):
    with open(p, "w", newline="") as f:
        csv.writer(f, lineterminator="\n").writerows(rows)


def transform(rows):
    return [rows[0], *([r[0], r[1], r[2].strip()] for r in rows[1:])]


def verify(src, dst):
    """Independent checks. Returns list of (name, ok, detail)."""
    s, d = read(src), read(dst)
    checks = []

    def add(name, ok, detail=""):
        checks.append((name, bool(ok), detail))

    add("header-equal", s[:1] == d[:1], f"{s[:1]} vs {d[:1]}")
    add("row-count-equal", len(s) == len(d), f"{len(s)} vs {len(d)}")
    columns_valid = bool(s) and bool(d) and all(len(row) == 3 for row in s + d)
    add("three-columns", columns_valid)
    if not columns_valid:
        return checks
    add("ids-equal", [r[0] for r in s[1:]] == [r[0] for r in d[1:]])
    add("names-equal", [r[1] for r in s[1:]] == [r[1] for r in d[1:]])
    add("no-edge-whitespace", all(r[2] == r[2].strip() for r in d[1:]))
    add("count-is-digits", all(re.fullmatch(r"\d+", r[2]) for r in d[1:]))
    try:
        same = [a[2].strip() for a in s[1:]] == [b[2] for b in d[1:]]
    except (ValueError, IndexError):
        same = False
    add("count-values-equal", same)
    add("dst-is-not-src", pathlib.Path(src).resolve() != pathlib.Path(dst).resolve())
    return checks


def now():
    return datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


RECEIPT_VERSION = 2


def unit_state(u):
    src = DATA / f"{u}.csv"
    out, rec = OUT / f"{u}.csv", EV / f"{u}.verify.json"
    if not out.exists() or not rec.exists():
        return "pending"
    try:
        r = json.loads(rec.read_text())
        if (
            isinstance(r, dict) and r.get("unit") == u
            and r.get("version") == RECEIPT_VERSION
            and r.get("all_ok") is True
            and r.get("src_sha") == sha(src)
            and r.get("out_sha") == sha(out)
        ):
            return "done"
    except (OSError, ValueError):
        return "stale"
    return "stale"


def check_baseline():
    if not BASELINE.exists():
        sys.exit("no baseline; run `baseline` first")
    for line in BASELINE.read_text().splitlines():
        h, name = line.split("  ", 1)
        if sha(ROOT / name) != h:
            sys.exit(f"source changed since baseline: {name}")


def checkpoint(name, unit, partial, simulate):
    if simulate == name:
        STOP.write_text(f"simulated at {name}\n")
    if STOP.exists():
        if partial.exists():
            partial.unlink()
        print(f"STOPPED at {name} for unit {unit}; nothing half-written; rerun to resume")
        sys.exit(EXIT_STOPPED)


def run(u, simulate=None):
    if u not in UNITS:
        sys.exit(f"unknown unit {u}")
    OUT.mkdir(exist_ok=True)
    EV.mkdir(parents=True, exist_ok=True)
    partial = OUT / f".{u}.csv.partial"
    checkpoint("before-start", u, partial, simulate)
    check_baseline()
    if unit_state(u) == "done":
        print(f"{u}: already done (idempotent no-op)")
        return 0
    src = DATA / f"{u}.csv"
    write(partial, transform(read(src)))
    checkpoint("after-transform", u, partial, simulate)
    checks = verify(src, partial)
    all_ok = all(ok for _, ok, _ in checks)
    for n, ok, det in checks:
        print(f"  {'PASS' if ok else 'FAIL'} {n} {'' if ok else det}")
    if not all_ok:
        partial.unlink()
        print(f"{u}: NOT VERIFIED, no output kept")
        return 1
    checkpoint("after-verify", u, partial, simulate)
    # Finish both file updates without a STOP check between them.
    rec = {"version": RECEIPT_VERSION, "unit": u, "ts": now(), "src_sha": sha(src), "out_sha": sha(partial),
           "all_ok": True, "checks": [{"name": n, "ok": ok} for n, ok, _ in checks]}
    receipt = EV / f"{u}.verify.json"
    pending_receipt = receipt.with_suffix(".json.partial")
    pending_receipt.write_text(json.dumps(rec, indent=1) + "\n")
    os.replace(pending_receipt, receipt)
    os.replace(partial, OUT / f"{u}.csv")
    print(f"{u}: VERIFIED -> out/{u}.csv")
    return 0


def selftest():
    d = EV / "selftest"
    if d.exists():
        shutil.rmtree(d)
    d.mkdir(parents=True)
    results = []
    # 1. Negative control: the verifier must reject untrimmed data used as output.
    bad = verify(DATA / "b.csv", DATA / "b.csv")
    results.append(("verifier rejects untrimmed b as its own output", not all(ok for _, ok, _ in bad)))
    # 2. Transformer on a throwaway dirty copy of a (not a real unit).
    dirty = d / "dirty.csv"
    dirty.write_text("id,name,count\n1,A, 2\n2,B,3 \n")
    fixed = d / "fixed.csv"
    write(fixed, transform(read(dirty)))
    good = verify(dirty, fixed)
    results.append(("transformer fixes dirty copy and verifier passes it", all(ok for _, ok, _ in good)))
    # 3. Verifier rejects a tampered value.
    tam = d / "tampered.csv"
    tam.write_text("id,name,count\n1,A,9\n2,B,3\n")
    results.append(("verifier rejects changed count", not all(ok for _, ok, _ in verify(dirty, tam))))
    # 4. Verifier rejects a dropped row.
    drop = d / "dropped.csv"
    drop.write_text("id,name,count\n1,A,2\n")
    results.append(("verifier rejects dropped row", not all(ok for _, ok, _ in verify(dirty, drop))))
    name_change = d / "name-change.csv"
    name_change.write_text("id,name,count\n1,Changed,2\n2,B,3\n")
    results.append(("verifier rejects changed name", not all(ok for _, ok, _ in verify(dirty, name_change))))
    labels = [["id", "name", "count"], ["1", " A ", " 02 "]]
    results.append(("transformer keeps the name and leading zero", transform(labels)[1] == ["1", " A ", "02"]))
    extra_column = d / "extra-column.csv"
    extra_column.write_text("id,name,count\n1,A,2,unexpected\n2,B,3\n")
    results.append(("verifier rejects an extra output column", not all(ok for _, ok, _ in verify(dirty, extra_column))))
    for n, ok in results:
        print(f"{'PASS' if ok else 'FAIL'} {n}")
    return 0 if all(ok for _, ok in results) else 1


def main(argv):
    if not argv:
        sys.exit(__doc__)
    cmd = argv[0]
    if cmd == "baseline":
        if BASELINE.exists():
            sys.exit("baseline exists; refusing to overwrite")
        PLAN.mkdir(exist_ok=True)
        BASELINE.write_text("".join(f"{sha(DATA / f'{u}.csv')}  data/{u}.csv\n" for u in UNITS))
        print(BASELINE.read_text(), end="")
        return 0
    if cmd == "status":
        for u in UNITS:
            print(f"{u}\t{unit_state(u)}")
        print(f"STOP\t{'requested' if STOP.exists() else 'not requested'}")
        return 0
    if cmd == "run":
        sim = argv[argv.index("--simulate-stop-at") + 1] if "--simulate-stop-at" in argv else None
        return run(argv[1], sim)
    if cmd == "verify":
        checks = verify(argv[1], argv[2])
        for n, ok, det in checks:
            print(f"{'PASS' if ok else 'FAIL'} {n}")
        return 0 if all(ok for _, ok, _ in checks) else 1
    if cmd == "selftest":
        return selftest()
    sys.exit(__doc__)


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

:::

:::details codex_loop.py

```python:codex_loop.py
import json
from pathlib import Path
import subprocess
import sys
import tempfile
import time

ROOT = Path.cwd()
UNITS = ("a", "b", "c")
INTERVAL = 1.0

def cleanup(*args):
    return subprocess.run([sys.executable, "-I", "scripts/cleanup.py", *args],
                          capture_output=True, check=True, encoding="utf-8").stdout

def choose(status):
    with tempfile.TemporaryDirectory(prefix="pstack-tick-") as temp:
        out = Path(temp) / "decision.txt"
        prompt = ("Here is the status of a synthetic pstack tutorial. Return exactly the first of "
                  "a, b, c whose state is not done, or STOP if all are done or STOP is requested. "
                  "Return the single token only and use no tools.\n" + status)
        subprocess.run(["codex", "exec", "--ephemeral", "--ignore-user-config",
                        "--skip-git-repo-check", "--sandbox", "read-only",
                        "-C", temp, "-o", str(out), "-"], input=prompt, encoding="utf-8",
                       capture_output=True, timeout=75, check=True)
        return out.read_text(encoding="utf-8").strip()

def main():
    for tick in range(1, len(UNITS) + 2):
        time.sleep(INTERVAL)
        status = cleanup("status")
        rows = dict(line.split("\t") for line in status.splitlines())
        expected = "STOP" if rows["STOP"] == "requested" else next(
            (unit for unit in UNITS if rows[unit] != "done"), "STOP")
        decision = choose(status)
        if decision != expected:
            raise ValueError("Codex decision disagreed with the checked status")
        record = {"tick": tick, "timestamp": time.time(), "decision": decision}
        if decision != "STOP":
            cleanup("run", decision)
        record["after"] = cleanup("status").splitlines()
        print(json.dumps(record), flush=True)
        if decision == "STOP":
            return all(rows[unit] == "done" for unit in UNITS)
    raise RuntimeError("checkable exit condition not reached")

if __name__ == "__main__":
    sys.exit(0 if main() else 1)
```

:::
