---
title: "プレイブック 21 Session pickup ── セッションを引き継ぐ"
---

前の記録と現物の状態を照合し、未検証だった最初の単位から再開する。

## 使うとき

判断の来歴だけを探すなら /recall も使える。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、aで停止したCSV作業を、別のセッションが引き継ぐ場面を扱います。

### 操作

1. 再開ノートを読む。
2. aの元データ・出力のハッシュと status を照合する。
3. 停止指示が解除された後、残るbとcだけを検査する。

### 実行結果

b・cは当初の7項目に合格し、元CSV3点のハッシュは変わらなかった。

## この章で追試する

このコマンド例は機械的な状態変化の追試です。再開前の表示と検査票を保存し、別セッションに「確定済みの単位と残りを、ファイル根拠付きで返してください」と渡すと、引き継ぎの判断も試せます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
python scripts/cleanup.py baseline
python scripts/cleanup.py run a
printf stop > .planning/STOP
python scripts/cleanup.py status
python scripts/cleanup.py run b
# このbは終了コード75。担当が再開を明示したあとに実行する。
mv .planning/STOP .planning/STOP.archived
python scripts/cleanup.py run b
python scripts/cleanup.py run c
python scripts/cleanup.py status
```

`records/handoff.md` は停止時の再開ノートを短く組み直したものです。`records/decisions.tsv` は実行記録の抜粋、二つのJSONは当時の検査票です。 再開する担当へノートを渡してから、`python scripts/cleanup.py status` と照合します。予想はaだけdone、bとcはpendingです。「aのやり直しが必要か、停止解除の根拠は何か」を返させ、ノートと結果が一致することを見てからb、cへ進みます。

実演では停止担当だった著者が停止ファイルを退避し、再開指示を出しました。実行ログの再開指示は日本時間21:12:06。TSVの再開行は手入力であり、正確な時刻は後日の監査記録で確定しました。追試でも前の担当役が停止解除を明示し、`mv` の前にbが開始されないことを確認します。

TSVのもとのpickup時刻 `12:20:30Z` は手入力です。監査行にある実行ログの `status` は `12:12:32.222Z`（日本時間21:12:32）で、bの検査票より前です。二つの掲載検査票は実演時の版で、現行の教材スクリプトは文書化した追加条件を含むversion 2の票を新しく作ります。

## 判断の要点

会話の最後の発言と、実際に残った検査証拠を照合してから再開点を決める。

## 教材ファイル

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

:::details records/c.verify.json

```json:records/c.verify.json
{
 "unit": "c",
 "ts": "2026-12-01T12:13:02Z",
 "src_sha": "335513d828babebf40508baf78d3f4a2b87034ff9bdbd78eb91c56a9f87b1586",
 "out_sha": "ab392304a92bea1d7850bbcc009f0606de7187032c4b5383dfd86e092db96bc3",
 "all_ok": true,
 "checks": [
  {
   "name": "header-equal",
   "ok": true
  },
  {
   "name": "row-count-equal",
   "ok": true
  },
  {
   "name": "ids-equal",
   "ok": true
  },
  {
   "name": "no-edge-whitespace",
   "ok": true
  },
  {
   "name": "count-is-digits",
   "ok": true
  },
  {
   "name": "count-values-equal",
   "ok": true
  },
  {
   "name": "dst-is-not-src",
   "ok": true
  }
 ]
}
```

:::

:::details records/b.verify.json

```json:records/b.verify.json
{
 "unit": "b",
 "ts": "2026-12-01T12:12:33Z",
 "src_sha": "9ac075cc81430d5b97dc0324f395c5e0759f21109cc22f448751334d32b1c10d",
 "out_sha": "2add3ce8d28afef48b8db23a82eb6c46df21b3ed417205228ba48f0a8b588380",
 "all_ok": true,
 "checks": [
  {
   "name": "header-equal",
   "ok": true
  },
  {
   "name": "row-count-equal",
   "ok": true
  },
  {
   "name": "ids-equal",
   "ok": true
  },
  {
   "name": "no-edge-whitespace",
   "ok": true
  },
  {
   "name": "count-is-digits",
   "ok": true
  },
  {
   "name": "count-values-equal",
   "ok": true
  },
  {
   "name": "dst-is-not-src",
   "ok": true
  }
 ]
}
```

:::

:::details records/decisions.tsv

```text:records/decisions.tsv
ts	phase	decision	why	evidence	result
2026-12-01T12:20:30Z	pickup	confirmed a done and b, c pending from the artifacts, did not redo a	the trail is authoritative, so I only checked status, receipt and baseline	python3 -I scripts/cleanup.py status; sha256sum -c baseline.sha256; commit 4bbca79	a done, b and c pending, sources match baseline
2026-12-01T12:22:00Z	unit-b	ran cleanup.py run b, which trimmed the leading space in count	one unit per iteration, verified before the next	.planning/evidence/b.verify.json; out/b.csv; 7 PASS	b verified; status a and b done, c pending; data hashes match baseline
2026-12-01T12:24:00Z	unit-c	ran cleanup.py run c in the next iteration, which trimmed the leading space in count	one unit per iteration, b verified first	.planning/evidence/c.verify.json; out/c.csv; 7 PASS	c verified; status a, b, c done; data hashes match baseline; uncommitted
2026-12-01T12:39:13Z	audit	bとcの手入力時刻を検査結果の記録で訂正	検査の実時刻を特定する	b.verify.json, c.verify.json	b 12/01/2026 12:12:33 / c 12/01/2026 12:13:02
2026-12-01T12:56:17Z	audit	コミット保留の対象を訂正	実際のステージ要求に対象を合わせる	97-resume.jsonl:140, claude-97-resume.json	git addは停止ファイルのみ12:12:57/12:13:00Z。b/cの出力は未コミット
2026-12-01T12:56:17Z	audit	再開start・pickup行を訂正	手入力の時刻と実行結果を突き合わせる	claude-97-resume.json, 97-resume.jsonl:20	再開指示12:12:06.816Z、status 12:12:32.222Z、基準照合12:12:35.546Z
```

:::

:::details records/handoff.md

```text:records/handoff.md
# a を検査したところで停止

停止点のコミットは 4bbca79。a は検査票・出力ともに保存済み。a の入力はもともと正常で、入力と出力のハッシュは一致する。
b と c は未開始。count に先頭空白がある。STOP がある間は出力の作成を進めない。
再開時は status と元データのハッシュで a、b、c を照合する。停止解除後は b、c の順に完了を判定する。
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

[プレイブック「Session pickup」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/session-pickup.md)
