---
title: "97. 長いデータ整理を安全に止め、別のセッションで再開する"
---

長い作業を止めても、すでに確認したデータは残し、別のセッションで次から進めたい場面があります。この教材ではCSVを3ファイルに分け、確認結果をファイル単位で持つ仕組みを使います。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Autonomous run](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-26-autonomous-run)（ローカルタイマーとCodexで代替）、[Pause safely](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-27-pause-safely)、[Session pickup](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-29-session-pickup)、[Worktree cleanup](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-30-worktree-cleanup)（教材内で著者が実行） |
| 機能スキル | [/figure-it-out](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-37-figure-it-out)、[/recall](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-41-recall)、[/ketchup](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-42-ketchup)、[/ketchup-video](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-43-ketchup-video)（字幕案。描画は著者）、[/show-me-your-work](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-65-show-me-your-work) |
| 原則 | [guard-the-context-window](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-87-guard-the-context-window)、[never-block-on-the-human](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-88-never-block-on-the-human)、[sequence-verifiable-units](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-84-sequence-verifiable-units) |

![長い作業を、CSV一件の区切りで次へ渡す。aを検査して停止。bは開始前で止まり、途中ファイルはなし。別セッションで再開。記録を照合しbとcだけ検査。検査結果を渡す。bとcは合格。コミットは保留。](/images/pstack-blueprint/illustrations/demo-97.png)

本文の実演記録をもとにした説明図。

## 安全な区切りで止める

`/figure-it-out` と Autonomous run を参照し、元データを変更しない、1単位ずつ出力する、検査に合格した出力だけを確定するという条件を設けました。各ファイルは、元CSVと出力のハッシュを検査結果と照合して完了を判断します。`/pstack:figure-it-out` を直接起動し、完了フラグを信じる案とハッシュを照合する案を検討しました。著者が退避したコピーの `out/a.csv` をわざと書き換えると、完了フラグは `done` のままで、ハッシュ方式は `stale` と判定しました。Sequence Verifiable Units を適用した区切りです。

最初のClaude Codeセッションは実行の承認待ちで止まりました。その後、著者が a を検査し、停止指示を置いて b を実行しました。処理は b の開始前に終了コード75で止まり、b の途中ファイルは作られませんでした。Pause safely の停止時点をコミット `4bbca79` と再開ノートに残しました。

## 別セッションで残りを再開する

Session pickup の別セッションは、a の結果と残っている b・c を確認してから作業を再開しました。停止指示を著者が退避した後、b と c の先頭空白を一つずつ取り除き、それぞれ7項目の検査に通りました。元CSV3件のハッシュは変わっていません。

`/recall` で再開ノートと以前の判断を当たり、`/ketchup` で完了・保留を整理しました。`/show-me-your-work` では判断をTSVに残しました。証拠の作成時刻とTSVの手入力時刻にずれがあったため、章ではファイルの結果と実行順を根拠にしています。例えば、b の検査結果には `2026-12-01T12:12:33Z` とハッシュが残りました。この記録を根拠にTSVへ訂正行を追記しました。b と c は検査まで済み、コミットは保留した時点を掲載します。Never Block on the Human の考え方が、保留できる操作と続けられる検証に現れます。

## 証拠を渡し、後片付けを確認する

`/ketchup-video` のセッションは停止・再開・検査終了の字幕案を作りました。著者が証拠をもとに字幕付きMP4を描画して、全456フレームをエラーなくデコードしました。再生時間は19秒です。以下のアニメーションは、字幕と3場面を同じ順で確認できるようMP4から作ったものです。

![aで停止し、再開後にbとcを順に検証した記録のアニメーション](/images/pstack-blueprint/ch97/resume-animation.gif)

Worktree cleanup の確認として、この教材専用の2ツリーを著者が用意しました。使用中のセッションがないと分かる自作ツリーのうち、クリーンな1件だけを通常の `git worktree remove` で除去し、変更のある1件が一覧とディスクに残ることを確認しました。同じ停止地点を別の作業フォルダーに復元し、著者のローカルタイマーで自動反復も確認しました。bは予約から約0.501秒後に始まり、bの検査合格から約0.500秒後にcが始まりました。cの検査も通り、元データのハッシュは保たれました。この試行は著者が用意したタイマーで実行しています。Guard the Context Window の試行では、合成CSV 12,000行を別担当だけに集計させました。主担当は先頭5行と短い集計結果を確認しました。要修整87件、最初の該当行137、ファイルのSHA-256を著者が独立に検算して一致しました。TSVは検査結果の時刻を追記して訂正しました。別のCodexセッションに、Claude Codeの実トレースとTSVを照合させました。初回参照の誤り、再開・追記・検査の前後関係、承認待ちになったファイルを指摘されたため、元の行を残して訂正を追記しました。

利用上限後の追試では、タイマーが各回で別の `codex exec` を起動し、`status` から次の単位を選ばせました。aを検査済みにしてから開始した結果、Codexの返答は `b → c → STOP` の順で、各回後の記録は `a,b → a,b,c → a,b,c` が完了でした。スクリプトは先頭の未検査単位と選択が一致するときだけ実行し、全件を検査した条件で停止します。固定版が指定するCursorの `/loop` と同じホスト機能を使う工程は残しています。

## 手元で確かめる

追試の要点は、安全な停止の前後で `status` と各出力のハッシュを控えることです。新しい作業場所へ章末の元CSV3点を保存した直後に `python3 -I scripts/cleanup.py baseline`、`python3 -I scripts/cleanup.py run a` の順に実行します。空の `.planning/STOP` を作って同じコマンドを `run b` に変えると、終了コード75で止まります。停止を解除するときは `.planning/STOP` を `.planning/STOP.archived` に移し、`run b` と `run c` を順に実行します。最後に `status` で全件を確かめます。Codexによる反復を追試するときは新しい作業コピーでaまで確定し、Codex CLIにサインインした状態で教材ルートから `python codex_loop.py` を実行します。基準は作成時点のCSVを記録するので、それより前の変更を検出するには信頼できる元ファイルと照合します。停止中は b を途中まで作らず、再開後は a の出力を作り直す必要もありません。

掲載コードは独立レビュー後に、名前とIDを保存し、数値欄の前後空白だけを除くことを明示しています。名前を変えたり列を追加したりした出力も拒否する検査を追加し、掲載版の1単位の検査は9条件です。本文前半の7条件は最初の実演時点の記録です。追試では検査結果JSONを途中までの内容に置き換えると、`status` が `stale` と表示し、同じ単位の再実行で検査結果を作り直せます。検査結果を作った後に元CSVを変えると、`status` はその単位を `stale` と表示し、`run` は基準ハッシュとの不一致で停止します。追試は使い捨てのコピーで行い、元CSVの内容を復元して `done` に戻ることを確認します。検査票と出力はファイルごとに確定します。二つの更新の間に異常終了した場合は、出力がなければ `pending`、古い出力と検査票が食い違えば `stale` となります。その単位を再実行して確定します。すでに同じ内容の出力が残っていて新しい検査票のハッシュと一致する場合は `done` です。`done` が示すのは検査済みの内容がそろっていることです。検査条件を変えたときは検査票の版を更新し、前の版の票を再検査します。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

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

