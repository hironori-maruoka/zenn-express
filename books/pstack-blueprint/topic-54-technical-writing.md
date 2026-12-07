---
title: "スキル 24 /technical-writing ── 読者の用途に合わせて書く"
---

用途を決め、読者に必要な操作、説明、参照を分かる形で配置する。

## 使うとき

文中の冗長さだけを直すなら /unslop。

Claude Codeの入口名は `/pstack:technical-writing` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、施設一覧の保守担当が、翌日一人で検査を再現できる手順を書く場面を扱います。

### 操作

1. /pstack:technical-writing に保守担当向けの手順、見本ファイル、確認する二つの画面寸法を渡す。
2. 生成文書にファイル比較、順序確認、ブラウザーでの見比べを記載した。
3. 著者が別環境で画像の比較を行い、相違画素0を確認した。

### 実行結果

当時の手順書には2寸法での目視比較と、実行したファイル検査・未実行のブラウザー検査の区別が入った。その後、著者が画面を撮影し、見本と同じ寸法で相違画素0と確かめた。

## この章で追試する

画像比較には Python と Pillow を使います。Chromeで同じ倍率の画面を固定し、見本 reference.html と修正版 new.html を360×660で撮影して、同じ場所に reference-360.png と new-360.png を保存します。780×440でもファイル名を変えて同様に比較します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
python pixel-diff.py reference-360.png new-360.png
```

画像を撮る前に `python -m pip install Pillow` で比較ツールの依存を入れます。ChromeでHTMLを開き、DevToolsのデバイスツールバーを有効にします。`Responsive` を選び、幅と高さを `360×660` にします。デバイスツールバーのメニューでDPRの設定を表示し、`1` にします。ページのズームは100%に戻し、すべて同じChrome・OS・フォントで撮ります。DevToolsのコマンドメニュー（Windowsでは `Ctrl+Shift+P`）から `Capture screenshot` を選び、表示領域だけをPNGとして保存します。`780×440` に設定し直し、同じ手順を繰り返します。

比較は `python pixel-diff.py reference-360.png old-360.png` と `python pixel-diff.py reference-360.png new-360.png`。780の2組も同様です。旧版は差が出ることを確認するための入力、修正版は差が0になるかを調べる入力です。

実演で作った引き継ぎ文書の抜粋は `records/handoff-excerpt.md` です。生成を再度試すなら、`/pstack:technical-writing` に「保守担当向けに、承認済み `reference.html` と `new.html` を検査するhow-toを書いてください。780×440と360×660を撮り、差0を合格にし、コマンドで確認したことと画面を開かないと確認できないことを書き分けてください」と依頼します。当時の生成文書はファイル比較と目視での合格条件までを扱っています。画素数で同等性を見る入口は、この章の追試として追加したものです。

## 判断の要点

説明文の完成は、読者が必要とする操作・入力・判断の三つが書けているかで確かめる。

## 教材ファイル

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

[機能スキル「/technical-writing」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/technical-writing/SKILL.md)
