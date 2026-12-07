---
title: "スキル 21 /no-comments ── コメントを点検する"
---

コードの説明を繰り返すコメントを見直し、必要な理由や制約を残す。独立した査読の指摘を照合する。

## 使うとき

文章一般の整理には /unslop。

Claude Codeの入口名は `/pstack:no-comments` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、施設の取得関数に、コードと同じ意味を繰り返すコメントがある場面を扱います。

### 操作

1. /pstack:no-comments に沿って別担当に対象行をレビューさせる。
2. 処理名を言い換えていただけのコメントを消す。
3. 型検査とレビュー結果を確認する。

### 実行結果

取得関数のコメントを1か所削った。例外として残すコメントの追加指摘はなかった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
npx --yes --package typescript@5.9.3 -- tsc --strict --noUncheckedIndexedAccess --noEmit facilities.ts
```

Claude Codeに渡す入力例です。

> /pstack:no-comments を使ってください。目的は「施設の取得関数に、コードと同じ意味を繰り返すコメントがある」です。/pstack:no-comments に沿って別担当に対象行をレビューさせる。入力、判断根拠、確認できた範囲を返してください。

教材の `before/comment-case.ts` は、実演で見つけた「取得関数名を言い換えるコメント」を短く再現したものです。このファイルを `/pstack:no-comments` に渡し、「処理名だけから分かるコメントと、実装だけでは分からない理由を分類し、削除を提案してください」と頼みます。例の先頭1行だけを削り、`tsc --strict --noUncheckedIndexedAccess --noEmit before/comment-case.ts` を削除前後で実行して結果を比較します。実演素材の型検査も上のコマンドで試せます。

## 判断の要点

何をするかは型と名前で伝え、残すコメントにはコードから分からない制約や理由を置く。

## 教材ファイル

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

[機能スキル「/no-comments」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/no-comments/SKILL.md)
