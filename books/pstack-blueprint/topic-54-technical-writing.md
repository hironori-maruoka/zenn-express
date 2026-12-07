---
title: "スキル 24 /technical-writing ── 読者の用途に合わせて書く"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 24 `/technical-writing` |
| 何ができるか | 用途を決め、読者に必要な操作、説明、参照を分かる形で配置する。 |
| 使うとき | 保守担当や利用者が、文章から実際の作業や判断をできるようにするとき。 |
| 呼び出し方 | `/pstack:technical-writing` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Technical writing は「技術文書を書くこと」。読者が作業を再現できる記述を扱います。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/technical-writing/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　施設一覧の表示確認を引き継ぎ手順にする。

**実行する理由**　翌日の担当が著者に聞かなくても、どの画像を比べ、何をもって合格とするか分かるようにするためです。

**実務での入力例**

> `/pstack:technical-writing` 施設一覧の画面を承認済みの見本と比べる手順を残してください。
>
> 撮影幅、比較する対象、合格条件、まだ検査していない点を順に書いてください。

:::details 実演で使った入力（当時の記録）

> /pstack:technical-writing 固定版の technical-writing、unslop、bro の定義をそれぞれ直接読んで使い、公共施設一覧の保守担当が見本どおりの表示を追試できる短い handoff.md を教材に用意してください。まず定型句が混ざる前の文と短くした文を残し、同じ意味を平易に言うbroの例も残します。独立ブラウザー検証を実行済みと仮定せず、検査結果と受付条件を分けてください。

:::

### コマンド実行後の流れ

![引き継ぎ手順に、画面幅と確認結果を残す。見本の条件。780×440と360×660。手順書。目視の手順と検査範囲を記す。著者が実測。同じ寸法で相違画素0。](/images/pstack-blueprint/illustrations/topic-54-technical-writing.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　見本と確認用の画面幅を渡す"] --> S2["2　比較の手順を書き出す"]
    S2 --> S3["3　著者が後続で同じ画像比較を試す"]
```

1. **見本と確認用の画面幅を渡す。** /pstack:technical-writing に保守担当向けの手順、見本ファイル、確認する二つの画面寸法を渡す。
2. **比較の手順を書き出す。** 生成文書にファイル比較、順序確認、ブラウザーでの見比べを記載した。
3. **著者が後続で同じ画像比較を試す。** 著者が別環境で画像の比較を行い、相違画素0を確認した。

### 実行結果

当時の手順書には2寸法での目視比較と、実行したファイル検査・未実行のブラウザー検査の区別が入った。その後、著者が画面を撮影し、見本と同じ寸法で相違画素0と確かめた。

**記録から抜粋（必要な項目を表示）**

```text
5. 幅 780、高さ 440 で見比べます。余白、枠線、文字の大きさが同じなら合格です。
6. 幅 360、高さ 660 で見比べます。カードが横にはみ出さなければ合格です。
new-780 0
new-360 0
```

## 補足

`handoff.md` は次の保守担当に比較方法と判断できる範囲を伝える文書。

:::details records/handoff-excerpt.md

```text:records/handoff-excerpt.md
## 追試の手順

1. `cmp new.html reference.html` を実行します。出力が空なら、2 つのファイルは同じです。
2. `grep -c -E 'https?://|<link|<script|@import|url\(' new.html` を実行します。結果が `0` なら、外部リソースはありません。
3. `grep -o '<h2>[^<]*</h2>' new.html` を実行します。`図書館`、`市立体育館と屋内運動場` の順に出れば、名称と順序は保たれています。
4. ブラウザーで `new.html` と `reference.html` を並べて開きます。
5. 幅 780、高さ 440 で見比べます。余白、枠線、文字の大きさが同じなら合格です。
6. 幅 360、高さ 660 で見比べます。カードが横にはみ出さなければ合格です。

## 検査結果

2026-12-01 に、この作業場所で手順 1 から 3 を実行しました。

| 手順 | 結果 |
| --- | --- |
| 1 | `cmp` の出力は空でした。SHA-256 は両方 `7a7ddf26…4bfcf9e1` でした。 |
| 2 | 一致数は `0` でした。 |
| 3 | `図書館`、`市立体育館と屋内運動場` の順に出ました。 |

手順 4 から 6 は実行していません。この環境にはブラウザーがなく、`tsc` もありません。独立したブラウザー検証は未実施です。ファイルが同一であることは、描画が同じであることの根拠にはなりますが、画面で見た結果ではありません。
```

:::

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
