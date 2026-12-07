---
title: "スキル 20 /typescript-best-practices ── TypeScriptの型で守る"
---

データと操作の型を明示し、不必要な any を減らす。正しくない値が通らないことを型検査で確認する。

## 使うとき

原則の type-system-discipline は型を使う設計判断に注目する。

Claude Codeの入口名は `/pstack:typescript-best-practices` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、施設一覧の添字アクセスで、見つからない場合を型に出す場面を扱います。

### 操作

1. anyの一覧を readonly Facility[] にする。
2. lookupFacility の戻り値を Facility または undefined とする。
3. tsc --strict --noUncheckedIndexedAccess --noEmit で検査する。

### 実行結果

TypeScript 5.9.3の検査が通った。存在しない位置を読むと、型の利用側に欠損の扱いが残る。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
npx --yes --package typescript@5.9.3 -- tsc --strict --noUncheckedIndexedAccess --noEmit facilities.ts
```

欠損を無視する例の `examples/invalid.mts` と、扱う例の `examples/handled.mts` を保存します。

```bash
npx --yes --package typescript@5.9.3 -- tsc --strict --noUncheckedIndexedAccess --noEmit examples/invalid.mts
npx --yes --package typescript@5.9.3 -- tsc --strict --noUncheckedIndexedAccess --noEmit examples/handled.mts
```

前者は `Object is possibly 'undefined'`（TS2532）で止まり、後者は通ります。

## 判断の要点

型で守る境界と、実行中に範囲外が起きるかどうかを分ける。

## 教材ファイル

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

[機能スキル「/typescript-best-practices」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/typescript-best-practices/SKILL.md)
