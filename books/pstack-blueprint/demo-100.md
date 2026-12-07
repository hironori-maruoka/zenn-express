---
title: "100. 操作画面からWebhookでCodexを起動する"
---

利用者が日付を入れてボタンを押すと、指定した期間の集計結果が出る小さな操作画面を作ります。同じ画面からボットを起動するには、入力の扱いと送信の権限を分ける必要があります。まずローカル集計を確認し、続いてボタンからWebhookを経由してCodexを起動します。固定版のGrok Botによる起動は別途実演予定です。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Feature](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-12-feature)（設計・実装の検査） |
| 機能スキル | [/make-bot-ui](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-64-make-bot-ui)（定義参照・Codexで起動を代替）、[/show-me-your-work](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-65-show-me-your-work)（イベントIDで証拠を照合） |
| 原則 | [boundary-discipline](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-77-boundary-discipline)（ローカルで確認）、[prove-it-works](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-82-prove-it-works)（実ブラウザーから全経路を確認） |

Featureでは、ボタンを1回押すと処理が1回起動し、同じ範囲の集計結果が画面に出ることを合格条件としました。固定版の `/make-bot-ui` に沿って、ページ用サーバーとWebhookの受信口を分けました。`/show-me-your-work` に沿って、同じイベントIDに送信とCodexの結果を結び付けました。

![ローカルの代替実演で、集計の起動と結果を追う。画面操作。集計の日付を指定。WebhookからCodexを起動。WebhookとCodexのログに同じイベントIDを記録。結果と証拠。日別合計200・50・300と同じイベントIDを画面に表示。](/images/pstack-blueprint/illustrations/demo-100.png)

本文の実演記録をもとにした説明図。

## ブラウザーからローカル集計する

Claude Codeで `/make-bot-ui` と Boundary Discipline の定義を確認し、教材用の画面、HTTPサーバー、入力検査を作りました。サーバーをループバックで起動し、著者がChromeで「集計」をクリックしました。日付2件を送った1回のPOSTにブラウザー側のAuthorizationヘッダーはなく、画面が日別合計を表示することを確認しました。別のHTTP検査で正常系と異常系も確認しました。

| 操作または入力 | 実行結果 |
|---|---|
| 11月1〜3日 | 200　日別の合計は200、50、300 |
| 11月2日だけ | 200　50 |
| 合成データのない範囲 | 200　空の結果 |
| 開始日が終了日より後 | 400 |
| 無効な日付・本文の型・余分な項目・長すぎる日付範囲 | 400 |
| 1,025バイトの本文 | 400　`bad body size` |

ブラウザーは日付だけをサーバーへ送り、受け取ったJSONを表示します。日付形式、順序、本文サイズをサーバー側で検査します。配信鍵を扱う処理は置いていません。実際に接続するときも、Webhookの送信はサーバー側の責任になります。

![Chromeで日付を送信し、3日分の合計が表示されたところ](/images/pstack-blueprint/ch100/aggregate.png)

## pstackのボット連携で確認する範囲

固定版の `/make-bot-ui` はCursor AutomationsとGrok Botを使います。この章は、同じ操作目的をローカルのWebhook受信口と `codex exec` で確かめました。ページ用サーバーがループバックの受信口に1回POSTし、受信口は検査済みの日付と合成データを別のCodexセッションへ渡します。起動時に作った送信キーはサーバーのメモリーに置きます。

Chromeで押した1回の集計で、ブラウザーから送った本文は日付2件だけでした。認証済みのWebhookはHTTP 200、Codex CLIの終了コードは0で、両方のログと画面に同じイベントIDが残りました。Codexが返した日別合計200・50・300を、サーバーの独立した計算と照合しました。処理を起動しない試験入力は200、送信キーを付けないPOSTは401でした。実装は非公開の教材PR #13に載せました。head `7009ba0` のCIはPythonの構文とローカル集計を検査し、Codex起動はChromeを使った手元の試行で確認しました。 [Codex CLIをスクリプトから起動する方法](https://developers.openai.com/blog/codex-as-a-platform)

![Webhook経由でCodexを起動し、合計とイベントIDを表示した結果](/images/pstack-blueprint/ch100/codex-webhook.png)

この実演は同じ端末のループバック上です。Grok Botのルーチン管理、専用フォームでのキー登録、Tailnetからの接続はGrok Botで別途実演予定です。

## 手元で確かめる

自分の操作画面で見る項目は、押したボタン、ブラウザーから送った本文、サーバーの応答です。教材のルートで `python dashboard/server.py` を実行し、ブラウザーで `http://127.0.0.1:8765/` を開きます。既定の日付のまま「集計」を押せば、3日分の合計200・50・300が表示されます。HTTPの正常・異常系をまとめて確かめるには `python dashboard/check.py` を実行します。Codexも起動する追試では、Codex CLIにサインインし、教材ルートで `python dashboard/codex_webhook.py 8766` を実行します。起動ログの `probe` は200、`missingKey` は401を表示します。`http://127.0.0.1:8766/` で「集計」を1回押し、3日分の合計とイベントIDをログと照合します。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

:::details dashboard/core.py

```python:dashboard/core.py
from collections import defaultdict
from datetime import date
import re

SYNTHETIC = [
    {"date": "2026-11-01", "amount": 120},
    {"date": "2026-11-01", "amount": 80},
    {"date": "2026-11-02", "amount": 50},
    {"date": "2026-11-03", "amount": 200},
    {"date": "2026-11-03", "amount": 25},
    {"date": "2026-11-03", "amount": 75},
]


def parse_request(raw):
    """Boundary: untrusted JSON object -> (start, end) dates. Raises ValueError."""
    if not isinstance(raw, dict) or set(raw) != {"start", "end"}:
        raise ValueError("body must be exactly {start, end}")
    for value in raw.values():
        if not isinstance(value, str) or not re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", value):
            raise ValueError("start/end must be YYYY-MM-DD")
    try:
        start = date.fromisoformat(raw["start"])
        end = date.fromisoformat(raw["end"])
    except (TypeError, ValueError):
        raise ValueError("start/end must be YYYY-MM-DD")
    if start > end:
        raise ValueError("start must not be after end")
    if (end - start).days > 366:
        raise ValueError("range too long")
    return start, end


def sum_by_date(rows, start, end):
    """Pure: trusted types only."""
    totals = defaultdict(int)
    for r in rows:
        d = date.fromisoformat(r["date"])
        if start <= d <= end:
            totals[r["date"]] += r["amount"]
    return dict(sorted(totals.items()))
```

:::

:::details dashboard/index.html

```html:dashboard/index.html
<!doctype html><meta charset="utf-8"><title>Daily sum</title>
<h1>合成データの日別集計</h1>
<input id="s" value="2026-11-01"> – <input id="e" value="2026-11-03">
<button id="go">集計</button>
<pre id="out"></pre>
<script>
document.getElementById('go').onclick = async () => {
  const r = await fetch('/api/aggregate', {method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({start: s.value, end: e.value})});
  out.textContent = JSON.stringify(await r.json(), null, 2);
};
</script>
```

:::

:::details dashboard/server.py

```python:dashboard/server.py
import json, sys
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
from core import SYNTHETIC, parse_request, sum_by_date

PAGE = (Path(__file__).parent / "index.html").read_bytes()
MAX_BODY = 1024


class Handler(BaseHTTPRequestHandler):
    def _send(self, code, body, ctype="application/json"):
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/":
            self._send(200, PAGE, "text/html; charset=utf-8")
        else:
            self._send(404, b'{"error":"not found"}')

    def do_POST(self):
        if self.path != "/api/aggregate":
            return self._send(404, b'{"error":"not found"}')
        try:
            n = int(self.headers.get("Content-Length", "0"))
            if not 0 < n <= MAX_BODY:
                raise ValueError("bad body size")
            start, end = parse_request(json.loads(self.rfile.read(n)))
        except ValueError as e:  # Includes JSONDecodeError and UnicodeDecodeError.
            return self._send(400, json.dumps({"error": str(e)}).encode())
        totals = sum_by_date(SYNTHETIC, start, end)
        self._send(200, json.dumps({"totals": totals}).encode())

    def log_message(self, *a):
        pass


if __name__ == "__main__":
    port = int(sys.argv[1]) if len(sys.argv) > 1 else 8765
    HTTPServer(("127.0.0.1", port), Handler).serve_forever()
```

:::

:::details dashboard/check.py

```python:dashboard/check.py
import json, threading, urllib.request, urllib.error
from http.server import HTTPServer
from server import Handler

srv = HTTPServer(("127.0.0.1", 0), Handler)
port = srv.server_address[1]
threading.Thread(target=srv.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{port}"


def post(body):
    data = body if isinstance(body, bytes) else json.dumps(body).encode()
    req = urllib.request.Request(base + "/api/aggregate", data, {"Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=5) as r:
            return r.status, json.load(r)
    except urllib.error.HTTPError as e:
        return e.code, json.load(e)


with urllib.request.urlopen(base + "/") as r:
    html = r.read().decode()
    print("GET /", r.status)
print("browser page mentions key/token/bearer:", any(w in html.lower() for w in ("key", "token", "bearer", "authorization")))

cases = [
    ("ok full range", {"start": "2026-11-01", "end": "2026-11-03"}),
    ("ok single day", {"start": "2026-11-02", "end": "2026-11-02"}),
    ("ok empty range", {"start": "2026-12-01", "end": "2026-12-02"}),
    ("reversed", {"start": "2026-11-03", "end": "2026-11-01"}),
    ("bad date", {"start": "bad", "end": "2026-11-01"}),
    ("compact date", {"start": "20261101", "end": "2026-11-01"}),
    ("week date", {"start": "2026-11-01", "end": "2026-W45-2"}),
    ("non-string", {"start": 1, "end": 2}),
    ("extra field", {"start": "2026-11-01", "end": "2026-11-03", "key": "x"}),
    ("too long", {"start": "2020-01-01", "end": "2026-11-03"}),
    ("array", [1]),
    ("not json", b"notjson"),
    ("invalid utf-8", b'{"start":"\xff","end":"2026-11-03"}'),
    ("body too large", b" " * 1025),
]
totals = {
    "ok full range": {"2026-11-01": 200, "2026-11-02": 50, "2026-11-03": 300},
    "ok single day": {"2026-11-02": 50},
    "ok empty range": {},
}
for name, body in cases:
    status, outcome = post(body)
    print(f"{name:15} ->", status, outcome)
    assert status == (200 if name in totals else 400), name
    if name in totals:
        assert outcome == {"totals": totals[name]}, (name, outcome)
    if name == "body too large":
        assert outcome["error"] == "bad body size"
srv.shutdown()
```

:::



:::details dashboard/codex_webhook.py

```python:dashboard/codex_webhook.py
import hashlib
from hmac import compare_digest
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json
from pathlib import Path
import secrets
import subprocess
from tempfile import TemporaryDirectory
from threading import Thread
from urllib.error import HTTPError
from urllib.request import Request, urlopen
from server import PAGE
from core import SYNTHETIC, parse_request, sum_by_date

TOKEN = secrets.token_urlsafe(32)

def encode(value):
    return json.dumps(value, ensure_ascii=False).encode("utf-8")

def agent(start, end, event):
    with TemporaryDirectory(prefix="pstack-codex-event-") as directory:
        result = Path(directory) / "result.json"
        cmd = ["codex", "exec", "--ephemeral", "--ignore-user-config",
               "--skip-git-repo-check", "--sandbox", "read-only",
               "-C", directory, "-o", str(result), "-"]
        prompt = ("Return ONLY a JSON object mapping each date in the inclusive range to its sum. "
                  "Use only the supplied rows, do not use tools, and omit dates with no rows. "
                  + json.dumps({"start": start, "end": end, "rows": SYNTHETIC}))
        completed = subprocess.run(cmd, input=prompt, encoding="utf-8",
                                   capture_output=True, timeout=80, check=True)
        answer = json.loads(result.read_text(encoding="utf-8"))
        print(json.dumps({"event": event, "codexExit": completed.returncode,
                          "resultSha256": hashlib.sha256(encode(answer)).hexdigest()}), flush=True)
        return answer

class Handler(BaseHTTPRequestHandler):
    def log_message(self, *_):
        pass

    def reply(self, status, value, kind="application/json"):
        body = value if isinstance(value, bytes) else encode(value)
        self.send_response(status)
        self.send_header("Content-Type", kind)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def body(self):
        length = int(self.headers.get("Content-Length", "0"))
        if not 0 < length <= 1024:
            raise ValueError("bad body size")
        return json.loads(self.rfile.read(length))

class Receiver(Handler):
    def do_POST(self):
        if self.path != "/wake":
            return self.reply(404, {})
        if not compare_digest(self.headers.get("Authorization", ""), "Bearer " + TOKEN):
            return self.reply(401, {"error": "unauthorized"})
        try:
            data = self.body()
            if data == {"action": "probe"}:
                return self.reply(200, {"ignored": True})
            if not isinstance(data, dict) or set(data) != {"start", "end", "event"}:
                raise ValueError("unexpected webhook fields")
            event = data.pop("event")
            start, end = parse_request(data)
        except (ValueError, TypeError):
            return self.reply(400, {"error": "invalid event"})
        try:
            result = agent(start.isoformat(), end.isoformat(), event)
            if result != sum_by_date(SYNTHETIC, start, end):
                raise ValueError("Codex response did not match the synthetic input")
        except (ValueError, subprocess.SubprocessError, OSError):
            return self.reply(502, {"error": "Codex invocation failed"})
        self.reply(200, {"totals": result, "event": event})

class Page(Handler):
    def do_GET(self):
        return self.reply(200, PAGE, "text/html; charset=utf-8") if self.path == "/" else self.reply(404, {})

    def do_POST(self):
        if self.path != "/api/aggregate":
            return self.reply(404, {})
        try:
            payload = self.body()
            parse_request(payload)
        except (ValueError, TypeError):
            return self.reply(400, {"error": "invalid date range"})
        payload["event"] = secrets.token_hex(8)
        try:
            forwarded = call(self.server.wake, payload)
        except (OSError, TimeoutError, ValueError, HTTPError):
            return self.reply(502, {"error": "routine failed"})
        print(json.dumps({"event": payload["event"], "webhook": 200, "browserHadAuthorization": bool(self.headers.get("Authorization"))}), flush=True)
        self.reply(200, forwarded)

def call(url, payload):
    req = Request(url, data=encode(payload), headers={
        "Content-Type": "application/json", "Authorization": "Bearer " + TOKEN})
    with urlopen(req, timeout=90) as response:
        return json.load(response)

def main():
    import sys
    with ThreadingHTTPServer(("127.0.0.1", 0), Receiver) as back:
        Thread(target=back.serve_forever, daemon=True).start()
        wake = "http://127.0.0.1:%d/wake" % back.server_port
        assert call(wake, {"action": "probe"}) == {"ignored": True}
        try:
            urlopen(Request(wake, data=b'{"action":"probe"}'), timeout=3)
        except HTTPError as error:
            assert error.code == 401
        with ThreadingHTTPServer(("127.0.0.1", int(sys.argv[1])), Page) as front:
            front.wake = wake
            print('{"probe":200,"missingKey":401,"ready":true}', flush=True)
            try:
                front.serve_forever()
            finally:
                back.shutdown()

if __name__ == "__main__":
    main()
```

:::
