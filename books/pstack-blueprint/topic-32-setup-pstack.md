---
title: "スキル 02 /setup-pstack ── 役割のモデル設定"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 02 `/setup-pstack` |
| 何ができるか | 利用できる選択肢と推論予算を確認し、役割表を承認後に設定へ保存する。 |
| 使うとき | 初回の導入時や、役割ごとのモデル・推論予算を見直すとき。 |
| 呼び出し方 | `/pstack:setup-pstack` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Setup は「設定すること」。pstack の役割別モデルと推論予算を設定する名前です。pstack 自体の命名の由来は公式資料で確認できません。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/setup-pstack/SKILL.md) |

## 実演

### 実行環境

通常の設定と分離した作業環境で、承認後にだけ役割設定を書いた。

### コマンドの概要と意図

**コマンド概要**　Claude Codeのユーザー共通のpstackモデル設定を準備する。

**実行する理由**　役割ごとの候補と、今後のClaude Codeセッションにも適用される設定を、書き込む前に確認するためです。

**実務での入力例**

> `/pstack:setup-pstack` Claude Codeのユーザー共通設定を作りたいです。
>
> 予算は medium — high reasoning を選びます。役割別に設定案を見せてください。
>
> ~/.claude/rules/pstack-models.md への書き込みは承認まで待ってください。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:setup-pstack この教材のpstack設定を初めて作りたい。推論予算はユーザーの選択として medium — high reasoning を選びます。Claude Codeで確認できるモデルと労力を反映した全役割の案を見せ、私が役割を承認するまで止めてください。教材の作業ファイルの変更、PR、追加スキルの作成は今は不要です。

**入力 2**

> 教材の操作役として、予算 medium を維持し、表示された役割の構成を承認します。ただし、実起動を確認していない opus と fable は使わず、各ロールの各席を inherit-parent にしてください。別ベンダーの審査を満たせない点も確認しました。この選択を教材の隔離済みルールファイルに続けて書いてください。追加の検証スキルと形式検証スキルは作らなくて結構です。

:::

### コマンド実行後の流れ

![役割のモデル設定が別プロジェクトにも届く。役割を指定。medium、親を継承する役割など。設定ファイル。pstack-models.mdへ保存。別セッション。設定とArenaの3席を確認。](/images/pstack-blueprint/illustrations/topic-32-setup-pstack.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　役割ごとのモデル設定案を返す"] --> S2["2　隔離環境で対象ファイルだけ保存"]
    S2 --> S3["3　別プロジェクトで設定の反映を確認"]
```

1. **役割ごとのモデル設定案を返す。** `/pstack:setup-pstack` で役割案を出し、別ターンで承認した内容を渡す。
2. **隔離環境で対象ファイルだけ保存。** 初回の書き込みは保護対象だったため止まる。隔離した実行環境の対話では、当該ファイルへの書き込みだけを個別に承認し、保存する。
3. **別プロジェクトで設定の反映を確認。** 別の検証用プロジェクトを起動して、予算・役割・Arenaの席数が読み込まれたことを確認する。

### 実行結果

設定は13行。別セッションはmedium、親を継承する役割、Arenaの3席を回答した。

**記録から抜粋（必要な項目を表示）**

```text
File created successfully at: ~/.claude/rules/pstack-models.md (file state is current in your context — no need to Read it back)

起動時に渡されている pstack model rule（`.claude/rules/pstack-models.md`）の記載は次のとおりです。

- **budget 行**: `# budget: medium (high)`
- **feature, refactoring の値**: `inherit-parent`
- **arena runners の席数**: 3 席（`inherit-parent, inherit-parent, inherit-parent`）
```

## 補足

`pstack-models.md` は役割ごとのモデルと推論予算を設定するファイル。
