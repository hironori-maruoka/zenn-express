---
title: "原則 05 subtract-before-you-add ── 足す前に消す"
---

不要になった規則やコードを先に外し、新しい変更が担う責任を絞る。

## 使うとき

消す対象と利用者の既存の動作は確認する。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、施設一覧の見た目をそろえるとき、既存のCSSの取り除き方を先に試す場面を扱います。

### 操作

1. 見本と旧版のマークアップを比較する。
2. 原因がCSSと分かったら、古いスタイルを外して見本の指定を入れる。
3. 二つの幅で描画し、画素差を確かめる。

### 実行結果

相違画素は780×440で246,607、360×660で188,867から両方0。上書き規則の追加を積み重ねずに揃った。

![旧CSSで描画した360×660の比較元](/images/pstack-blueprint/ch92/old-360.png)

## この章で追試する

画像比較には Python と Pillow を使います。Chromeで同じ倍率の画面を固定し、見本 reference.html と修正版 new.html を360×660で撮影して、同じ場所に reference-360.png と new-360.png を保存します。780×440でもファイル名を変えて同様に比較します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
python pixel-diff.py reference-360.png new-360.png
```

画像を撮る前に `python -m pip install Pillow` で比較ツールの依存を入れます。ChromeでHTMLを開き、DevToolsのデバイスツールバーを有効にします。`Responsive` を選び、幅と高さを `360×660` にします。デバイスツールバーのメニューでDPRの設定を表示し、`1` にします。ページのズームは100%に戻し、すべて同じChrome・OS・フォントで撮ります。DevToolsのコマンドメニュー（Windowsでは `Ctrl+Shift+P`）から `Capture screenshot` を選び、表示領域だけをPNGとして保存します。`780×440` に設定し直し、同じ手順を繰り返します。

比較は `python pixel-diff.py reference-360.png old-360.png` と `python pixel-diff.py reference-360.png new-360.png`。780の2組も同様です。旧版は差が出ることを確認するための入力、修正版は差が0になるかを調べる入力です。

## 判断の要点

何を外しても必要な振る舞いが残るか、検査を使って一つずつ判断する。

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

[原則「subtract-before-you-add」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-subtract-before-you-add/SKILL.md)
