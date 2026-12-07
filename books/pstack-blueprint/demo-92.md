---
title: "92. 公共施設の一覧画面を見本どおりに直す"
---

一覧の見た目を直すとき、差分の判断を担当者の目だけに任せると、画面幅によって結論が変わります。ここでは承認済みの見本を先に固定し、実際に描画した画像で修正を確かめます。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Visual parity](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-18-visual-parity) |
| 機能スキル | [/typescript-best-practices](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-50-typescript-best-practices)、[/no-comments](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-51-no-comments)、[/unslop](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-52-unslop)、[/bro](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-53-bro)、[/technical-writing](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-54-technical-writing) |
| 原則 | [subtract-before-you-add](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-70-subtract-before-you-add)、[minimize-reader-load](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-71-minimize-reader-load) |

![公共施設の画面を、二つの幅で見本に揃える。見本と寸法を先に固定。780×440と360×660で撮影。同じ画素を比べる。旧版の相違は246,607画素と188,867画素。表示の差を直す。旧CSSを除き、見本のCSSに置換。同条件で再撮影。両方の寸法で見本との差が0画素。](/images/pstack-blueprint/illustrations/demo-92.png)

本文の実演記録をもとにした説明図。

## 見本と検査を先に固定する

見本は `reference.html`。変更対象は `old.html` で、両者の見出しと表示順は同じです。Visual parity に沿って幅780×高さ440と360×660を比べます。Chrome 158.0.8127.37で画像を撮り、RGBAでいずれかの成分が異なる画素を数え、両方が0なら合格としました。

| 画面 | 旧版と見本の相違画素 | 修正版と見本の相違画素 |
|---|---:|---:|
| 780×440 | 246,607 | 0 |
| 360×660 | 188,867 | 0 |

![360×660の旧版。カードが横幅を超えていないかも確認する](/images/pstack-blueprint/ch92/old-360.png)

![360×660の修正版。承認済みの見本と相違画素は0](/images/pstack-blueprint/ch92/new-360.png)

見本と旧版のマークアップは同一で、差はCSSにありました。古いスタイルの上に上書きを重ねる案を避け、旧CSSを除いて見本のCSSを入れました。Subtract Before You Add を適用した箇所です。

## 型と文章でメンテナンスの判断を減らす

`/typescript-best-practices` を使い、一覧の型を `any[]` から `readonly Facility[]` に移しました。`lookupFacility(index)` は配列の添字で施設を取得します。戻り値の型は `Facility | undefined` で、範囲外の添字では `undefined` が返ります。Minimize Reader Load の適用です。著者が別途 TypeScript 5.9.3 の厳密モードで検査し、終了コード0を確認しました。

`/no-comments` に沿って Comment Sicko に別途レビューを依頼し、処理名を言い換える取得関数の説明コメントを削りました。担当のレビューに追加指摘はなく、例外として残すコメントはありませんでした。

`/technical-writing` では、保守担当が追試する目的に合わせて手順書を作りました。`/unslop` で重複する前置きを削り、`/bro` で画像差分の説明を平易にしました。練習用の元文は「ブラウザー検証を実施することで、表示の一貫性を確保し、品質の向上に寄与することが重要です。」です。短くすると「ブラウザーで2つの幅を見比べます。」、口頭の説明では「ブラウザーで開いて、見本と同じに見えるか見てください。」になりました。

この章で確認した表示は固定した2画面です。この実装と型検査を非公開の教材PR #6に載せ、head `e16943e` のCIを確認しました。CIは見本と修正版のHTMLが一致することと型を検査します。相違画素0はChromeで別に実測した結果です。

## 手元で確かめる

引き継ぎ先で追試するときは、承認済みの見本・旧版・修正版を別ファイルで用意します。Chromeを同一バージョン・倍率で揃え、画面幅ごとの画像を撮ります。追試では `tsc --strict --noUncheckedIndexedAccess --noEmit facilities.ts` を実行します。この設定では配列の添字アクセスに `undefined` が型として現れ、戻り値の注釈を外しても呼び出し側が欠損を扱う必要があります。実行時の範囲外アクセスを防ぐ仕組みではありません。画像の合格条件は同じ大きさで相違画素0です。

Chromeの開発者ツールで端末ツールバーを表示し、倍率1、同じブラウザーとフォントで各HTMLを指定の幅・高さに開きます。「スクリーンショットをキャプチャ」で表示領域をPNGに保存し、Pillowが入ったPythonで `python pixel-diff.py new-360.png reference-360.png` と実行します。見本と同じなら出力は `0` です。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

:::details old.html

```html:old.html
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width, initial-scale=1"><title>公共施設一覧</title><style>body{background:#fff;color:#333;font:16px sans-serif}main{width:600px;margin:auto}article{margin:20px;border:1px solid gray;padding:8px}</style><main><h1>公共施設一覧</h1><article><h2>図書館</h2><p>学習室あり · 09:00–19:00</p></article><article><h2>市立体育館と屋内運動場</h2><p>休館日 月曜 · 09:00–20:00</p></article></main>
```

:::

:::details reference.html

```html:reference.html
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width, initial-scale=1"><title>公共施設一覧</title><style>body{margin:0;background:#f1f5f3;color:#17372a;font:16px sans-serif}main{max-width:580px;margin:auto;padding:24px}h1{font-size:28px;margin:0 0 20px}article{background:white;border:1px solid #afc6b9;border-radius:10px;padding:16px;margin:0 0 12px}h2{font-size:18px;margin:0 0 8px}p{margin:0}</style><main><h1>公共施設一覧</h1><article><h2>図書館</h2><p>学習室あり · 09:00–19:00</p></article><article><h2>市立体育館と屋内運動場</h2><p>休館日 月曜 · 09:00–20:00</p></article></main>
```

:::

:::details new.html

```html:new.html
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width, initial-scale=1"><title>公共施設一覧</title><style>body{margin:0;background:#f1f5f3;color:#17372a;font:16px sans-serif}main{max-width:580px;margin:auto;padding:24px}h1{font-size:28px;margin:0 0 20px}article{background:white;border:1px solid #afc6b9;border-radius:10px;padding:16px;margin:0 0 12px}h2{font-size:18px;margin:0 0 8px}p{margin:0}</style><main><h1>公共施設一覧</h1><article><h2>図書館</h2><p>学習室あり · 09:00–19:00</p></article><article><h2>市立体育館と屋内運動場</h2><p>休館日 月曜 · 09:00–20:00</p></article></main>
```

:::

:::details facilities.ts

```ts:facilities.ts
export type Facility = {
  readonly name: string;
  readonly hours: string;
};

export const facilities: readonly Facility[] = [
  { name: '図書館', hours: '学習室あり · 09:00–19:00' },
  { name: '市立体育館と屋内運動場', hours: '休館日 月曜 · 09:00–20:00' },
];

export const lookupFacility = (index: number): Facility | undefined => facilities[index];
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
