---
title: "プレイブック 10 Visual parity ── 表示の同等性"
---

比較する画面の状態とスクリーンショットを先に固定し、同じ条件でピクセル差分を計算する。

## 使うとき

新しい案を選ぶ UI の試作は Prototype で扱う。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、施設一覧を、承認済みの見本と同じ表示にする場面を扱います。

### 操作

1. 同じChromeで見本・旧版・修正版を780×440と360×660で撮る。
2. RGBAの1成分でも違う画素を数える。
3. 修正版が両画面で0になることを確認する。

### 実行結果

旧版の相違画素は780×440で246,607、360×660で188,867、修正版はいずれも0。教材PR #6はHTMLと型を検査した。

![360×660で見本との差が0になった画面](/images/pstack-blueprint/ch92/new-360.png)

## この章で追試する

画像比較には Python と Pillow を使います。Chromeで同じ倍率の画面を固定し、見本 reference.html と修正版 new.html を360×660で撮影して、同じ場所に reference-360.png と new-360.png を保存します。780×440でもファイル名を変えて同様に比較します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
python pixel-diff.py reference-360.png new-360.png
```

画像を撮る前に `python -m pip install Pillow` で比較ツールの依存を入れます。ChromeでHTMLを開き、DevToolsのデバイスツールバーを有効にします。`Responsive` を選び、幅と高さを `360×660` にします。デバイスツールバーのメニューでDPRの設定を表示し、`1` にします。ページのズームは100%に戻し、すべて同じChrome・OS・フォントで撮ります。DevToolsのコマンドメニュー（Windowsでは `Ctrl+Shift+P`）から `Capture screenshot` を選び、表示領域だけをPNGとして保存します。`780×440` に設定し直し、同じ手順を繰り返します。

比較は `python pixel-diff.py reference-360.png old-360.png` と `python pixel-diff.py reference-360.png new-360.png`。780の2組も同様です。旧版は差が出ることを確認するための入力、修正版は差が0になるかを調べる入力です。

## 判断の要点

HTMLが同じというCIの証拠と、実画像の見た目が同じという証拠は用途が異なる。

## 教材ファイル

:::details reference.html

```html:reference.html
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width, initial-scale=1"><title>公共施設一覧</title><style>body{margin:0;background:#f1f5f3;color:#17372a;font:16px sans-serif}main{max-width:580px;margin:auto;padding:24px}h1{font-size:28px;margin:0 0 20px}article{background:white;border:1px solid #afc6b9;border-radius:10px;padding:16px;margin:0 0 12px}h2{font-size:18px;margin:0 0 8px}p{margin:0}</style><main><h1>公共施設一覧</h1><article><h2>図書館</h2><p>学習室あり · 09:00–19:00</p></article><article><h2>市立体育館と屋内運動場</h2><p>休館日 月曜 · 09:00–20:00</p></article></main>
```

:::

:::details old.html

```html:old.html
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width, initial-scale=1"><title>公共施設一覧</title><style>body{background:#fff;color:#333;font:16px sans-serif}main{width:600px;margin:auto}article{margin:20px;border:1px solid gray;padding:8px}</style><main><h1>公共施設一覧</h1><article><h2>図書館</h2><p>学習室あり · 09:00–19:00</p></article><article><h2>市立体育館と屋内運動場</h2><p>休館日 月曜 · 09:00–20:00</p></article></main>
```

:::

:::details new.html

```html:new.html
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width, initial-scale=1"><title>公共施設一覧</title><style>body{margin:0;background:#f1f5f3;color:#17372a;font:16px sans-serif}main{max-width:580px;margin:auto;padding:24px}h1{font-size:28px;margin:0 0 20px}article{background:white;border:1px solid #afc6b9;border-radius:10px;padding:16px;margin:0 0 12px}h2{font-size:18px;margin:0 0 8px}p{margin:0}</style><main><h1>公共施設一覧</h1><article><h2>図書館</h2><p>学習室あり · 09:00–19:00</p></article><article><h2>市立体育館と屋内運動場</h2><p>休館日 月曜 · 09:00–20:00</p></article></main>
```

:::

:::details pixel-diff.py

```python:pixel-diff.py
from pathlib import Path
from PIL import Image
import sys

left, right = [Image.open(Path(path)).convert("RGBA") for path in sys.argv[1:]]
if left.size != right.size:
    raise SystemExit(f"image sizes differ: {left.size} and {right.size}")
print(sum(a != b for a, b in zip(left.getdata(), right.getdata())))
```

:::

[プレイブック「Visual parity」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/visual-parity.md)
