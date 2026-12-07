---
title: "スキル 13 /ketchup-video ── 進捗を短い動画にする"
---

作業の画面や差分を使い、要点を絵と字幕で示す。

## 使うとき

テキストだけで足りるものには /ketchup が軽い。

Claude Codeの入口名は `/pstack:ketchup-video` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、長い作業記録を19秒の字幕付き動画にする場面を扱います。

### 操作

1. /pstack:ketchup-video で停止、再開、検査完了の三場面を選ぶ。
2. 証拠と字幕を照合してMP4を描画する。
3. 全フレームをデコードし、時系列と再生時間を確かめる。

### 実行結果

MP4を19秒・456フレームでデコードできた。掲載のアニメーションも停止から完了まで同じ順に進む。

![停止、再開、検査終了の3場面](/images/pstack-blueprint/ch97/resume-animation.gif)

## この章で追試する

まず `/pstack:ketchup-video` に「aの検査完了で停止。解除後、bの count は `3,C, 4` から `3,C,4` に、cは `5,E, 6` から `5,E,6` に変わった。bとcは検査済みで未コミット。これを3場面の字幕と表示へ落としてください」と渡します。採用した流れは「aで停止 → 解除してbを検査 → cも検査。コミットは保留」です。

次は字幕案を映像にして確認します。下の教材は記録された三つの場面を再構成する合成カードです。PythonとFFmpeg（`ffmpeg` と `ffprobe`）を使います。掲載のアニメーションは元の実演で描画したものです。

```bash
python3 -m pip install Pillow
python3 make-cards.py
ffmpeg -v error -loop 1 -framerate 24 -t 6 -i stage-1.png \
  -loop 1 -framerate 24 -t 6 -i stage-2.png \
  -loop 1 -framerate 24 -t 7 -i stage-3.png \
  -filter_complex "[0:v][1:v][2:v]concat=n=3:v=1:a=0" \
  -c:v libx264 -pix_fmt yuv420p replay.mp4
ffmpeg -v error -i replay.mp4 -f null -
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=duration,nb_read_frames -of default=noprint_wrappers=1 replay.mp4
```

期待値は `duration=19.000000` と `nb_read_frames=456`。再生して6秒と12秒で場面が切り替わり、未コミットの扱いが最後に出ることを確認します。

## 判断の要点

字幕の案はセッション、描画とデコードは著者の実行結果である。

## 教材ファイル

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

[機能スキル「/ketchup-video」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/ketchup-video/SKILL.md)
