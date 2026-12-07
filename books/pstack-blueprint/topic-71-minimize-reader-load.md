---
title: "原則 06 minimize-reader-load ── 読者が追う距離を短くする"
---

判断箇所を見つけるまでの段数を減らし、状態や根拠を必要な場所に置く。

## 使うとき

単に行数が少ないことより、追いやすさの変化を見る。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、施設を探す利用側が、欠損をどう扱うべきか迷わないコードにする場面を扱います。

### 操作

1. anyを使った一覧と取得関数を読む。
2. readonly Facility[] と、Facilityがない場合を含む戻り値を明示する。
3. 範囲外を考慮した型検査を通す。

### 実行結果

利用側が Facility または undefined と理解できるシグネチャになり、厳密な型検査を通った。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
npx --yes --package typescript@5.9.3 -- tsc --strict --noUncheckedIndexedAccess --noEmit facilities.ts
```

教材の `examples/before.ts` は `any` だった利用側の負荷を示すために作った短い例です。`.name` が存在するという根拠を型から読めません。`examples/after.mts` では `facility` の型に `undefined` が現れ、代替表示を利用側で読めます。上のコマンドの末尾を `examples/after.mts` に変えると、その利用例も検査できます。

## 判断の要点

読み手の負荷を減らす変更には、読者が追わずに済む判断が具体的にある。

## 教材ファイル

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

[原則「minimize-reader-load」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-minimize-reader-load/SKILL.md)
