---
title: "スキル 34 /make-bot-ui ── ボット操作の画面を作る"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 34 `/make-bot-ui` |
| 何ができるか | ボタンからサーバー経由で対象ボットを呼び、Webhookの起動結果を実際に確かめる。 |
| 使うとき | チャットからしか起動できない処理に、入力欄と結果を確認できる画面を付けるとき。 |
| 呼び出し方 | `/pstack:make-bot-ui` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | UI は User Interface（ユーザーインターフェース）の略。ボットに依頼を送る操作画面を作るという名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/make-bot-ui/SKILL.md) |

## 実演

### 実行環境

画面のバックエンドにはローカルのCodexを使用。

### コマンドの概要と意図

**コマンド概要**　ボタンからローカルの日付集計を呼べる画面を作る。

**実行する理由**　担当が集計コマンドを覚えずに使え、日付の失敗や成功を画面で確認できるようにするためです。

**実務での入力例**

> `/pstack:make-bot-ui` 日付を選んでボタンを押すと、サーバーでその日のデータを集計したいです。
>
> 入力はサーバーで検証し、送信鍵はブラウザーに渡さないでください。
>
> 合成データだけでローカル確認し、外部起動は行わないでください。

:::details 実演で使った入力（当時の記録）

この入力を受けたClaude Codeは教材を作成し、起動は承認待ちで止まりました。画面操作と起動結果は、別に行ったローカルのCodex検証で確認しました。

> /pstack:make-bot-ui 固定版 make-bot-ui と boundary-discipline を実ファイルから読み、教材のボタンからサーバー内の合成データを日付で集計するところまでローカルで実行してください。ブラウザーに送信鍵を渡さず、サーバーで入力を検証してください。Cursor AutomationsとGrok Botの起動環境はありません。外部への通信・鍵発行・ルーチン作成はせず、ローカル確認を公式機能の完了と数えないでください。

:::

### コマンド実行後の流れ

![ローカルの代替実演で、ボタンからCodexを動かす。ブラウザーで期間を指定。集計する3日を選ぶ。WebhookからCodexを起動。WebhookとCodexのログに同じイベントIDを記録。結果を返す。日別合計200・50・300と同じイベントIDを表示。](/images/pstack-blueprint/illustrations/topic-64-make-bot-ui.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Codeが画面とサーバーを作る"] --> S2["2　著者が別のCodex実演を起動"]
    S2 --> S3["3　ブラウザーで期間を入力"]
    S3 --> S4["4　サーバーからWebhookでCodexを起動"]
    S4 --> S5["5　各段を同じイベントIDで照合"]
```

1. **Claude Codeが画面とサーバーを作る。** Claude Codeが定義を読み、教材の画面とサーバーを作る。Pythonでの起動が承認待ちになった段階で終了。
2. **著者が別のCodex実演を起動。** 著者が別のCodex検証を起動する。
3. **ブラウザーで期間を入力。** Chromeで期間を入力し、同一端末内のサーバーへ日付だけを送る。
4. **サーバーからWebhookでCodexを起動。** サーバーから認証付きのWebhookを1回送り、Codexを起動する。
5. **各段を同じイベントIDで照合。** Webhook、実行、画面の同じイベントIDを照合する。

### 実行結果

別に行ったCodexでの検証結果です。Webhookは200、Codexは終了0。画面の合計200・50・300が独立計算と一致し、キーなしは401だった。

![集計結果とイベントIDが表示された画面](/images/pstack-blueprint/ch100/codex-webhook.png)

**記録から抜粋（必要な項目を表示）**

```text
{"totals": {"2026-11-01": 200, "2026-11-02": 50, "2026-11-03": 300}, "event": "83154e4388175986"}
```

## 補足

入力は集計の開始日・終了日。イベントIDで画面側と実行側の記録を照合した。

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
