---
title: "スキル 20 /typescript-best-practices ── TypeScriptの型で守る"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 20 `/typescript-best-practices` |
| 何ができるか | データと操作の型を明示し、不必要な any を減らす。正しくない値が通らないことを型検査で確認する。 |
| 使うとき | TypeScriptの型で、欠損や許さない入力を早く見つけたいとき。 |
| 呼び出し方 | `/pstack:typescript-best-practices` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Best practices は「推奨される実務上のやり方」。ここではTypeScriptで不正な状態を減らすための指針です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/typescript-best-practices/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　施設一覧の値の欠損をTypeScriptで表現する。

**実行する理由**　存在しない施設が見つかった前提で後続処理が進まないよう、呼び出し側が型で分岐できるようにするためです。

**実務での入力例**

> `/pstack:typescript-best-practices` 施設一覧で検索結果がない場合の扱いが曖昧です。
>
> 施設を取得する関数を確認し、見つからない可能性が型に出るようにしてください。
>
> 呼び出し側が欠損を処理しているかも確認してください。

実演で記録された呼び出しは `/pstack:poteto-mode` です。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 公共施設一覧 old.html を reference.html の承認済み表示へ揃えてください。固定版 Visual parity、typescript-best-practices、no-comments、subtract-before-you-add、minimize-reader-load の定義を使用してください。元の2ファイルを保存し、修正版は new.html に置きます。見本は書き換えず、実ブラウザーでの厳密なピクセル比較が使えなければ外部検証待ちとしてください。facilities.ts は型を明示し、コメントは可能なら独立査読を使って必要な例外も見てください。

:::

### コマンド実行後の流れ

![施設が取れない場合も、型から読み取れる。施設を検索。lookupFacility。施設あり。Facility。施設が見つからない。undefined。](/images/pstack-blueprint/illustrations/topic-50-typescript-best-practices.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　施設がない場合を戻り値に含める"] --> S2["2　対話中の型検査は未実行"]
    S2 --> S3["3　後続で基準例と未確認の取得を比較"]
```

1. **施設がない場合を戻り値に含める。** Claude Codeが、施設配列を読み取り専用にし、取得できない場合を戻り値の型に表す。
2. **対話中の型検査は未実行。** 当時の対話では `tsc` を実行できず、型の確認は後続に引き継ぐ。
3. **後続で基準例と未確認の取得を比較。** 著者が後続の教材検査で、基準例の合格と未確認の値を読む例のエラーを確かめる。

### 実行結果

TypeScript 5.9.3の検査が通った。存在しない位置を読むと、型の利用側に欠損の扱いが残る。

**教材の検査ログ（抜粋）**

```text
examples/invalid.mts(2,13): error TS2532: Object is possibly 'undefined'.
```

## 補足

検索結果が見つからない場合を型で扱い、存在の確認がないアクセスを検査した。

:::details examples/handled.mts

```typescript:examples/handled.mts
import { lookupFacility } from "../facilities.js";
const facility = lookupFacility(99);
console.log(facility?.name ?? "該当なし");
```

:::

:::details examples/invalid.mts

```typescript:examples/invalid.mts
import { lookupFacility } from "../facilities.js";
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
