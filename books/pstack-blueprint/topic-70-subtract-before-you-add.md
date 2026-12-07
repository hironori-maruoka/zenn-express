---
title: "原則 05 subtract-before-you-add ── 足す前に消す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 05 subtract-before-you-add |
| 何ができるか | 不要になった規則やコードを先に外し、新しい変更が担う責任を絞る。 |
| 使うとき | 新しい指定や分岐を足す前に、既存の不要な指定を外せないか確かめるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Subtract before you add は「足す前に引く」。不要な設定を先に外してから新しい変更を入れる原則です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-subtract-before-you-add/SKILL.md) |

## 実演

### 実行環境

Chromeで固定寸法の描画を取得し、見本との画素差を測定。

### コマンドの概要と意図

**コマンド概要**　古い施設一覧のCSSを減らしてから見本へ合わせる。

**実行する理由**　既存の上書きが残ると修正の影響を追いづらいので、余計な指定を外してから差を確認するためです。

**実務での入力例**

> `/pstack:poteto-mode` 施設一覧を見本に合わせたいのですが、古いCSSの上書きが重なっています。
>
> 不要な指定を先に特定して外し、見本と同じ画面幅で差を見てください。
>
> 比較用に元のファイルは残してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 公共施設一覧 old.html を reference.html の承認済み表示へ揃えてください。固定版 Visual parity、typescript-best-practices、no-comments、subtract-before-you-add、minimize-reader-load の定義を使用してください。元の2ファイルを保存し、修正版は new.html に置きます。見本は書き換えず、実ブラウザーでの厳密なピクセル比較が使えなければ外部検証待ちとしてください。facilities.ts は型を明示し、コメントは可能なら独立査読を使って必要な例外も見てください。

:::

### コマンド実行後の流れ

![競合するCSSを取り除いて見本に揃える。旧版 360×660。見本と188,867画素が相違。変更。余分な上書き規則を整理。修正版。360×660と780×440で相違0。](/images/pstack-blueprint/illustrations/topic-70-subtract-before-you-add.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Codeが見本と旧CSSを照合"] --> S2["2　著者が旧版と修正版を同寸法で撮影"]
    S2 --> S3["3　見本との差が消えたか画素比較"]
```

1. **Claude Codeが見本と旧CSSを照合。** Claude Codeが見本と旧版を照合し、表示を合わせる変更を作る。対話環境ではChromeを実行できなかった。
2. **著者が旧版と修正版を同寸法で撮影。** 著者が同じChromeで見本・旧版・修正版を780×440と360×660で撮影する。
3. **見本との差が消えたか画素比較。** 同じ寸法の画像で画素差を数え、修正版が両方で0になることを確認する。

### 実行結果

相違画素は780×440で246,607、360×660で188,867から両方0。上書き規則の追加を積み重ねずに揃った。

![旧CSSで描画した360×660の比較元](/images/pstack-blueprint/ch92/old-360.png)

**既存の実行ログ（抜粋）**

```text
old-780 246607
new-780 0
old-360 188867
new-360 0
```

## 補足

修正前のCSSの不要な指定を外してから、見本の描画と比較した。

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
