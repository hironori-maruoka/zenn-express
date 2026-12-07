---
title: "原則 06 minimize-reader-load ── 読者が追う距離を短くする"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 06 minimize-reader-load |
| 何ができるか | 判断箇所を見つけるまでの段数を減らし、状態や根拠を必要な場所に置く。 |
| 使うとき | コードや資料を読む人が、必要な情報や例外を離れた場所まで探しているとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Reader load は「読み手にかかる負荷」。Minimize は、その負荷を小さくする意味です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-minimize-reader-load/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　施設取得のコードで欠損時の分岐を読み取りやすくする。

**実行する理由**　呼び出し側が複数の関数や暗黙の既定値を追わずに、見つからない場合の動きを判断できるようにするためです。

**実務での入力例**

> `/pstack:poteto-mode` 施設IDに対応する項目がないとき、画面がどう動くのかコードから追いにくいです。
>
> 値を取得する箇所で欠損の経路を明示してください。
>
> 画面の動きと見た目が保たれているかも確かめてください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 公共施設一覧 old.html を reference.html の承認済み表示へ揃えてください。固定版 Visual parity、typescript-best-practices、no-comments、subtract-before-you-add、minimize-reader-load の定義を使用してください。元の2ファイルを保存し、修正版は new.html に置きます。見本は書き換えず、実ブラウザーでの厳密なピクセル比較が使えなければ外部検証待ちとしてください。facilities.ts は型を明示し、コメントは可能なら独立査読を使って必要な例外も見てください。

:::

### コマンド実行後の流れ

![利用者がコードを追わずに、欠損の可能性を知る。読む場所。lookupFacilityの戻り値。Facility。対象の施設を取得。undefined。対象の施設が存在しない。](/images/pstack-blueprint/illustrations/topic-71-minimize-reader-load.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　施設取得で型が曖昧な箇所を読む"] --> S2["2　施設がない場合を戻り値に明示"]
    S2 --> S3["3　範囲外の値を扱う型検査を確認"]
```

1. **施設取得で型が曖昧な箇所を読む。** anyを使った一覧と取得関数を読む。
2. **施設がない場合を戻り値に明示。** readonly Facility[] と、Facilityがない場合を含む戻り値を明示する。
3. **範囲外の値を扱う型検査を確認。** 範囲外を考慮した型検査を通す。

### 実行結果

利用側が Facility または undefined と理解できるシグネチャになり、厳密な型検査を通った。

**当時の応答（抜粋）**

```text
- `any[]` を `readonly Facility[]` に替え、`Facility` 型を `export` しました。
- `lookupFacility` の戻り値は `Facility | undefined` と明示しました。範囲外の添字も型に出ています。
- `lookupFacility` はこのリポジトリ内に呼び出し元がありません。ただし `export` された公開 API なので、削除せず残しました。不要なら消してかまいません。
```

## 補足

呼び出し側にとって必要なのは、配列を変更できるかと、検索結果が存在しない可能性。

:::details examples/after.mts

```typescript:examples/after.mts
import { lookupFacility } from "../facilities.js";

const facility = lookupFacility(99);
console.log(facility?.name ?? "該当なし");
```

:::

:::details examples/before.ts

```typescript:examples/before.ts
const facilities: any[] = [{ name: "図書館", hours: "09:00–19:00" }];
const lookupFacility = (index: number) => facilities[index];
console.log(lookupFacility(99).name);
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
