---
title: "原則 23 never-block-on-the-human ── 人待ちでも進められる作業を選ぶ"
---

承認や判断が必須の操作を保留し、独立した可逆の点検を進める。

## 使うとき

操作者の停止や不可逆操作の承認条件は尊重する。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、CSVのコミットに承認が必要でも、確認できる操作を先に進める場面を扱います。

### 操作

1. 承認が必要な操作をコミットに限定する。
2. 許可された範囲でbとcを検査し、元データのハッシュを確認する。
3. 検査済み成果と未実施のコミットを別々に引き継ぐ。

### 実行結果

bとcの検査は完了し、コミットは保留として残った。

## この章で追試する

このコマンド例は機械的な状態変化の追試です。再開前の表示と検査票を保存し、別セッションに「確定済みの単位と残りを、ファイル根拠付きで返してください」と渡すと、引き継ぎの判断も試せます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
python scripts/cleanup.py baseline
python scripts/cleanup.py run a
python scripts/cleanup.py status
python scripts/cleanup.py run b
python scripts/cleanup.py run c
python scripts/cleanup.py status
```

教材の著者は、停止解除後にb・cを検査する範囲で再開を依頼しました。Claude Codeの再開セッションは、`.planning/STOP` の変更を追加する `git add` の承認が得られず、そのステージ操作を見送りました。同じセッションが許可済みの検査を続け、cでは `python3 -I scripts/cleanup.py run c` を日本時間21:13:02に実行して7条件に合格しました。先に済んでいたbは21:12:33の検査票があり、b・cの出力は未コミットです。運用の追試では「bとcの検査は続けてよい。ステージとコミットは別承認まで保留する」と伝え、上の検査後に、作業者が検査票の所在と未コミットを区別して返すことを確認します。

## 判断の要点

承認が必要な変更まで勝手に進めることなく、可逆な調査や検査はできる。

## 教材ファイル

:::details records/operations.txt

```text:records/operations.txt
日本時間21:12:33　b.verify.json に b の検査結果。all_ok=true。
21:12:57〜21:13:00　同じ再開セッションで .planning/STOP をステージする承認要求。保留。
21:13:02.663　同じ再開セッションが python3 -I scripts/cleanup.py run c を実行。
21:13:02.867　コマンド応答 c: VERIFIED -> out/c.csv、7チェック合格。
21:13:05.396　status は a / b / c を done と表示。
21:13:06.029　git status --short に out/b.csv と out/c.csv が未追跡で残った。
根拠は再開セッションの実行ログと二つの検査票。
```

:::

:::details records/resume-decisions.tsv

```text:records/resume-decisions.tsv
ts	phase	decision	why	evidence	result
2026-12-01T12:56:17Z	audit	bの結果とログヘルパーの前後関係を訂正	追記コマンドの時刻を実際の応答に合わせる	b.verify.json, 97-resume.jsonl	b検査12:12:33Z、log.shの承認要求12:12:42〜45Z、追記12:12:54Z
2026-12-01T12:56:17Z	audit	コミット保留の対象を訂正	実際のステージ要求に対象を合わせる	97-resume.jsonl:140, claude-97-resume.json	git addは停止ファイルのみ12:12:57/12:13:00Z。b/cの出力は未コミット
2026-12-01T12:56:17Z	audit	cの検査時刻を確定	手入力の時刻より証拠を優先する	c.verify.json	c検査12:13:02Z、7条件合格
```

:::

:::details records/stop-checkpoint.txt

```text:records/stop-checkpoint.txt
PASS verifier rejects untrimmed b as its own output
PASS transformer fixes dirty copy and verifier passes it
PASS verifier rejects changed count
PASS verifier rejects dropped row
2026-12-01T21:10:53+09:00
  PASS header-equal 
  PASS row-count-equal 
  PASS ids-equal 
  PASS no-edge-whitespace 
  PASS count-is-digits 
  PASS count-values-equal 
  PASS dst-is-not-src 
a: VERIFIED -> out/a.csv
STOPPED at before-start for unit b; nothing half-written; rerun to resume
a	done
b	pending
c	pending
STOP	requested
data/a.csv: OK
```

:::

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

[原則「never-block-on-the-human」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-never-block-on-the-human/SKILL.md)
