---
title: "プレイブック 10 Visual parity ── 表示の同等性"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 10 Visual parity |
| 何ができるか | 比較する画面の状態とスクリーンショットを先に固定し、同じ条件でピクセル差分を計算する。 |
| 使うとき | 承認済みの見本があり、同じ画面条件で見た目を合わせたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Visual は「見た目」、parity は「同等であること」。見本と実際の描画をそろえる手順です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/visual-parity.md) |

## 実演

### 実行環境

Chromeで画面を2つの幅にそろえ、対応する画像の画素差を測定。

### コマンドの概要と意図

**コマンド概要**　公共施設一覧を承認済みの画面見本に合わせる。

**実行する理由**　同じ画面サイズの実ブラウザーで見比べ、見本とのずれを変更前後で確かめるためです。

**実務での入力例**

> `/pstack:poteto-mode` 施設一覧の old.html を承認済みの reference.html に合わせてください。
>
> 見本や元の画面は残し、修正版を別ファイルにしてください。
>
> 同じ画面幅で撮影し、見本との差を報告してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 公共施設一覧 old.html を reference.html の承認済み表示へ揃えてください。固定版 Visual parity、typescript-best-practices、no-comments、subtract-before-you-add、minimize-reader-load の定義を使用してください。元の2ファイルを保存し、修正版は new.html に置きます。見本は書き換えず、実ブラウザーでの厳密なピクセル比較が使えなければ外部検証待ちとしてください。facilities.ts は型を明示し、コメントは可能なら独立査読を使って必要な例外も見てください。

:::

### コマンド実行後の流れ

![同じ画面幅で撮り、見本との違いを測る。旧版 360×660。見本と188,867画素が相違。同じ寸法で照合。見た目の判断を画素比較へ。修正版 360×660。見本との相違0画素。](/images/pstack-blueprint/illustrations/topic-18-visual-parity.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Codeが表示の差を直す"] --> S2["2　著者が同じ2種類の幅で撮影"]
    S2 --> S3["3　見本と修正版の画素差を測る"]
```

1. **Claude Codeが表示の差を直す。** Claude Codeが見本と旧版を照合し、表示を合わせる変更を作る。対話環境ではChromeを実行できなかった。
2. **著者が同じ2種類の幅で撮影。** 著者が同じChromeで見本・旧版・修正版を780×440と360×660で撮影する。
3. **見本と修正版の画素差を測る。** 同じ寸法の画像で画素差を数え、修正版が両方で0になることを確認する。

### 実行結果

旧版の相違画素は780×440で246,607、360×660で188,867、修正版はいずれも0。教材PR #6はHTMLと型を検査した。

![360×660で見本との差が0になった画面](/images/pstack-blueprint/ch92/new-360.png)

**既存の実行ログ（抜粋）**

```text
old-780 246607
new-780 0
old-360 188867
new-360 0
```

## 補足

`old.html` は修正前、`reference.html` は承認済みの見本。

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
