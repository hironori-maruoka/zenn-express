---
title: "スキル 13 /ketchup-video ── 進捗を短い動画にする"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 13 `/ketchup-video` |
| 何ができるか | 作業の画面や差分を使い、要点を絵と字幕で示す。 |
| 使うとき | 実画面や差分の変化を、何が起きたか分かる短い動画にして伝えるとき。 |
| 呼び出し方 | `/pstack:ketchup-video` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Ketchup に video（動画）を加えた名前です。公式定義では文章の進捗共有を短い字幕付き動画にする用途です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/ketchup-video/SKILL.md) |

## 実演

### 実行環境

動画の確認にはFFmpegを使用。

### コマンドの概要と意図

**コマンド概要**　CSV整理の停止と再開を短い字幕動画にする。

**実行する理由**　長い作業ログを追う前に、引き継ぐ人が3件の進み方と再開点をつかめるようにするためです。

当時のClaude Codeへの依頼は絵コンテまでに絞り、動画の描画は著者が後で行いました。

**実務での入力例**

> `/pstack:ketchup-video` CSV3件の停止と再開を、短い字幕動画で共有したいです。
>
> 記録を基に3場面以内の動画を作り、字幕が読める状態で再生できることを確認してください。

:::details 実演で使った入力（当時の記録）

> /pstack:ketchup-video 固定版 ketchup-video と ketchup を直接読んでください。教材の .planning/evidence と out/ が根拠です。3単位の実際の停止と再開を、1つの流れを3枚以内で見せるMP4字幕案にしてください。1枚ごとの具体的な座標・字幕文・最低表示秒を、素材ファイルの参照とともに catchup-storyboard.md に書いてください。描画と再生確認は著者が別プロセスで行います。確認していない工程を実行済みと書かないでください。

:::

### コマンド実行後の流れ

![停止から再開までを、三つの場面で伝える。停止。aの検査が済んだところで止まる。再開。次のセッションが残りを読む。検査完了。bとcの検査が済む。短い動画にまとめる。Claude Codeの字幕案から著者が19秒のMP4を作成。](/images/pstack-blueprint/illustrations/topic-43-ketchup-video.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Codeが3場面の字幕案を保存"] --> S2["2　著者が字幕案からMP4を作る"]
    S2 --> S3["3　映像の長さとフレーム数を確認"]
```

1. **Claude Codeが3場面の字幕案を保存。** Claude Codeが停止・再開・検査完了の3場面を選び、字幕案を保存する。
2. **著者が字幕案からMP4を作る。** 著者が別に、その案からMP4を描画する。
3. **映像の長さとフレーム数を確認。** 保存された動画の長さとフレーム数を確認する。

### 実行結果

Claude Codeは `catchup-storyboard.md` に3場面の字幕案を保存しました。著者が別に作成したMP4は、保存後の検査で19秒・456フレームでした。掲載のアニメーションは停止から検査完了まで同じ順に進みます。

![停止、再開、検査終了の3場面](/images/pstack-blueprint/ch97/resume-animation.gif)

**既存の実行ログ（抜粋）**

```text
"nb_frames": "456"
"duration": "19.000000"
```

## 補足

3場面は停止、再開、検査完了。公開用のアニメーションには同じ順序を載せた。

:::details make-cards.py

```python:make-cards.py
from PIL import Image, ImageDraw

scenes = (
    ("a verified; b and c pending", "STOP active", (True, False, False)),
    ("Stop lifted; b verified", "3,C, 4 -> 3,C,4", (True, True, False)),
    ("c verified; b and c uncommitted", "5,E, 6 -> 5,E,6", (True, True, True)),
)
for number, (caption, detail, states) in enumerate(scenes, start=1):
    image = Image.new("RGB", (800, 450), "#13213c")
    draw = ImageDraw.Draw(image)
    draw.line((160, 180, 640, 180), fill="#7391aa", width=4)
    for x, node, done in zip((160, 400, 640), "abc", states):
        outline = "#f2ad60" if number == 3 and node in "bc" else "#ffffff"
        draw.ellipse((x - 42, 138, x + 42, 222),
                     fill="#127350" if done else "#475566", outline=outline, width=4)
        draw.text((x, 180), node, fill="white", anchor="mm")
    if number == 1:
        draw.line((280, 128, 280, 232), fill="#f9646a", width=6)
    draw.text((400, 300), detail, fill="#ffe0a6", anchor="mm")
    draw.rectangle((0, 365, 800, 450), fill="#080f1b")
    draw.text((400, 408), caption, fill="white", anchor="mm")
    image.save(f"stage-{number}.png")
```

:::
