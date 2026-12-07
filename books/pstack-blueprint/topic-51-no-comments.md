---
title: "スキル 21 /no-comments ── コメントを点検する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 21 `/no-comments` |
| 何ができるか | コードの説明を繰り返すコメントを見直し、必要な理由や制約を残す。独立した査読の指摘を照合する。 |
| 使うとき | コードと同じ内容を繰り返すコメントを点検し、必要な説明を残すとき。 |
| 呼び出し方 | `/pstack:no-comments` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | No comments は直訳すると「コメントなし」。この教材ではコードの意味を書き直しただけのコメントを点検します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/no-comments/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　施設取得のコードと重複しているコメントを見直す。

**実行する理由**　説明とコードを別々に追う負担を減らし、設計理由などコードから読めない情報は残すためです。

**実務での入力例**

> `/pstack:no-comments` 施設を取得する関数に、処理を言い直すコメントが多くあります。
>
> コードと同じ意味のコメントを絞り、その場で読めない理由や制約は残してください。

実演で記録された呼び出しは `/pstack:poteto-mode` です。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 公共施設一覧 old.html を reference.html の承認済み表示へ揃えてください。固定版 Visual parity、typescript-best-practices、no-comments、subtract-before-you-add、minimize-reader-load の定義を使用してください。元の2ファイルを保存し、修正版は new.html に置きます。見本は書き換えず、実ブラウザーでの厳密なピクセル比較が使えなければ外部検証待ちとしてください。facilities.ts は型を明示し、コメントは可能なら独立査読を使って必要な例外も見てください。

:::

### コマンド実行後の流れ

![取得関数を読めば分かる注釈を1件減らす。見直す前。コードと同じ説明が重なる。手入れ。取得関数の重複注釈を1件削除。後続の検査。変更したあとも型を検査。](/images/pstack-blueprint/illustrations/topic-51-no-comments.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　コードと同じことを述べる注釈を探す"] --> S2["2　注釈を1件削除し残りを再点検"]
    S2 --> S3["3　後続の型検査で変更前後を確認"]
```

1. **コードと同じことを述べる注釈を探す。** Claude Codeが取得関数にある説明とコードを照合し、処理を言い直しているコメントを1件見つける。
2. **注釈を1件削除し残りを再点検。** 対象コメントを削除し、残ったコメントを別の視点で点検する。
3. **後続の型検査で変更前後を確認。** 当時の対話では `tsc` は未実行。後続の教材の型検査で変更前後を確認する。

### 実行結果

取得関数のコメントを1か所削った。例外として残すコメントの追加指摘はなかった。

**当時の応答（抜粋）**

```text
**目的:** `old.html` を `reference.html` の承認済み表示に揃え、修正版を `new.html` に置く。`facilities.ts` は型を明示し、コメントは独立査読にかける。
- 「Get a facility item…」というコメントは、コードの言い直しなので削除しました。
- **型検査**: `tsc` がないため `facilities.ts` はコンパイルしていません。目視確認のみです。
```

## 補足

同じ意味のコメントを削っても、型や関数の実行条件が変わらないことを確認した。

:::details before/comment-case.ts

```typescript:before/comment-case.ts
// 施設一覧から指定した場所の施設を取得する。
export function getFacilityAt(facilities: readonly string[], index: number) {
  return facilities[index];
}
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
