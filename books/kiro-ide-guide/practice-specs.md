---
title: "第8章　Chat・Plan・Specsで調査からテストまで試す"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 左上「IDEと会話」 | Editor View・Chat／Sessions・コンテキスト・Plan・モデル・推論量 | 根拠ファイルと残件を引き継ぎ、翌日に同じ調査を再開する。 [ケース01](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B901-%25E7%25BF%258C%25E6%2597%25A5%25E3%2581%25AB%25E3%2582%25B3%25E3%2583%25BC%25E3%2583%2589%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E5%2586%258D%25E9%2596%258B%25E3%2581%2599%25E3%2582%258B) |
| 上段中央「仕様・作業の分担」 | Feature Spec・Analyze Requirements・Specの文書・Markdown Review・タスク実行 | 相反する要件を実装前に解消し、合意した期待値を設計とタスクへ反映する。 [ケース02](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B902-%25E7%259F%259B%25E7%259B%25BE%25E3%2581%2597%25E3%2581%259F%25E4%25BB%2595%25E6%25A7%2598%25E3%2582%2592%25E5%25AE%259F%25E8%25A3%2585%25E5%2589%258D%25E3%2581%25AB%25E8%25A7%25A3%25E6%25B6%2588%25E3%2581%2599%25E3%2582%258B) |
| 上段中央「仕様・作業の分担」 | Quick Spec・Bugfix Spec | 小さな変更と既存の不具合に合うSpecを選び、それぞれを実装・確認する。 [ケース03](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B903-%25E5%25B0%258F%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%25A8%25E4%25B8%258D%25E5%2585%25B7%25E5%2590%2588%25E3%2581%25AB%25E5%2590%2588%25E3%2581%2586spec%25E3%2582%2592%25E9%2581%25B8%25E3%2581%25B6) |
| 右上「検証・PR前レビュー」 | 検証・Spec Correctness | CSVの期待結果を、具体例と性質のテストで確認する。 [ケース02](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B902-%25E7%259F%259B%25E7%259B%25BE%25E3%2581%2597%25E3%2581%259F%25E4%25BB%2595%25E6%25A7%2598%25E3%2582%2592%25E5%25AE%259F%25E8%25A3%2585%25E5%2589%258D%25E3%2581%25AB%25E8%25A7%25A3%25E6%25B6%2588%25E3%2581%2599%25E3%2582%258B)・[ケース03](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B903-%25E5%25B0%258F%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%25A8%25E4%25B8%258D%25E5%2585%25B7%25E5%2590%2588%25E3%2581%25AB%25E5%2590%2588%25E3%2581%2586spec%25E3%2582%2592%25E9%2581%25B8%25E3%2581%25B6) |

![章の位置は IDEと会話、仕様・作業の分担。図の流れは ケース01。根拠を添えて調査を再開 → ケース02。相反する要件を解消 → ケース03。小変更と不具合のSpec → 右上へ渡す証拠。受理・不正行・回帰結果。](/images/kiro-ide-guide/figures/practice-specs-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png)

[最初にローカル教材を作る](#%25E3%2583%25AD%25E3%2583%25BC%25E3%2582%25AB%25E3%2583%25AB%25E6%2595%2599%25E6%259D%2590%25E3%2582%2592%25E4%25BD%259C%25E3%2582%258B)

ここからが実践編です。Kiro IDEは最新の1.xを推奨します。本書で扱う機能には、プラン・リージョン・段階提供によって利用できる条件が異なるものがあります。各ケースに入る前に公式の提供条件と、対象の設定が見えることを確認してください。どのケースも、新しく用意した開始点から始められます。 [IDE更新履歴](https://kiro.dev/changelog/ide/)繰り返す比較では、同じ開始点を別名で作ってください。

## ローカル教材を作る

Node.js 24とnpmを使います。下のコード全体を `init-lab.mjs` として保存します。`node init-lab.mjs kiro-case-01` のように、最後の引数に新しいフォルダ名を指定すると、教材の開始点が作成されます。以降のコマンドはその教材フォルダから実行します。使用するCSVは `sku,name` の2列の合成入力です。教材は検証結果を返す小さなHTTPサーバーで、永続化や引用符付きCSVの一般的な処理を扱う場合は実際のプロジェクトの要件やパーサーを使います。

:::details 教材作成スクリプト init-lab.mjs
~~~javascript
import { mkdirSync, writeFileSync } from "node:fs";
import { dirname, join, resolve } from "node:path";

if (process.argv.length !== 3) {
  throw new Error("Usage: node init-lab.mjs <new-directory>");
}
const root = resolve(process.argv[2]);
mkdirSync(root);
const files = {
  "package.json": "{\n  \"name\": \"kiro-ide-lab\",\n  \"private\": true,\n  \"type\": \"module\",\n  \"engines\": {\n    \"node\": \">=24\"\n  },\n  \"scripts\": {\n    \"dev\": \"node server.mjs\",\n    \"test\": \"node --test tests/csv.test.mjs tests/report.test.mjs\",\n    \"test:api\": \"node --test tests/api.test.mjs\",\n    \"test:bom\": \"node --test tests/bom.test.mjs\",\n    \"report\": \"node tools/report.mjs fixtures/incident.log\",\n    \"test:ci-profile\": \"node --test tests/ci-profile.test.mjs\"\n  }\n}",
  "AGENTS.md": "# 教材ワークスペース\n\n- Node.js 24で動作する合成データ教材です。\n- APIルートの変更では `npm run test:api` を実行してください。\n- CSVパーサーの変更では `npm test` と `npm run test:bom` を実行してください。\n- 実行したコマンドと終了結果を報告してください。\n",
  "src/routes/catalog/import.ts": "export function validateCatalogItem(input: { sku?: string }) {\n  if (typeof input.sku !== \"string\" || input.sku.trim() === \"\") {\n    // API規約の実習用に、既存の応答形式を残してある。\n    return { status: 400, body: { error: \"SKU required\" } };\n  }\n  return { status: 201, body: { sku: input.sku.trim() } };\n}\n",
  "src/csv.mjs": "export function analyzeCsv(csv) {\n  const [header, ...lines] = csv.split(/\\r?\\n/);\n  if (header !== \"sku,name\") throw new Error(\"Expected header sku,name\");\n  const accepted = [];\n  const rejected = [];\n  const seen = new Set();\n  for (const [index, line] of lines.entries()) {\n    if (line === \"\") continue;\n    const columns = line.split(\",\");\n    const [sku, name] = columns.map((value) => value.trim());\n    if (columns.length !== 2 || !sku || !name || seen.has(sku)) {\n      rejected.push(index + 2);\n      continue;\n    }\n    accepted.push({ sku, name });\n    seen.add(sku);\n  }\n  return { accepted, rejected };\n}\n",
  "tests/csv.test.mjs": "import assert from \"node:assert/strict\";\nimport { readFileSync } from \"node:fs\";\nimport test from \"node:test\";\nimport { analyzeCsv } from \"../src/csv.mjs\";\n\ntest(\"normal values and invalid line number\", () => {\n  const csv = readFileSync(new URL(\"../fixtures/mixed.csv\", import.meta.url), \"utf8\");\n  assert.deepEqual(analyzeCsv(csv), {\n    accepted: [{ sku: \"A-01\", name: \"ノート\" }, { sku: \"A-03\", name: \"ペン\" }],\n    rejected: [3],\n  });\n});\n\ntest(\"repeated SKU is rejected within a file\", () => {\n  assert.deepEqual(analyzeCsv(\"sku,name\\nA-01,ノート\\nA-01,ペン\\n\"), {\n    accepted: [{ sku: \"A-01\", name: \"ノート\" }],\n    rejected: [3],\n  });\n});\n",
  "tests/api.test.mjs": "import assert from \"node:assert/strict\";\nimport test from \"node:test\";\nimport { validateCatalogItem } from \"../src/routes/catalog/import.ts\";\n\ntest(\"missing SKU follows the API error contract\", () => {\n  const { status, body } = validateCatalogItem({});\n  assert.equal(status, 422);\n  assert.equal(body.error?.code, \"INVALID_INPUT\");\n  assert.equal(typeof body.error?.message, \"string\");\n  assert.ok(body.error.message.length > 0);\n});\n\ntest(\"valid item keeps the success contract\", () => {\n  assert.deepEqual(validateCatalogItem({ sku: \" A-01 \" }), {\n    status: 201, body: { sku: \"A-01\" },\n  });\n});\n",
  "tests/bom.test.mjs": "import assert from \"node:assert/strict\";\nimport test from \"node:test\";\nimport { analyzeCsv } from \"../src/csv.mjs\";\n\ntest(\"a UTF-8 BOM at the start does not change import results\", () => {\n  const csv = \"sku,name\\nA-05,消しゴム\\n\";\n  assert.deepEqual(analyzeCsv(\"\\ufeff\" + csv), analyzeCsv(csv));\n});\n",
  "tools/report.mjs": "import { readFileSync } from \"node:fs\";\nimport { pathToFileURL } from \"node:url\";\n\nexport function summarizeLog(text) {\n  const lines = text.split(/\\r?\\n/);\n  return lines.flatMap((line, index) => {\n    const entry = line.match(/^(\\S+)\\s+ERROR\\s+(.+)$/);\n    return entry ? [{ line: index + 1, timestamp: entry[1], message: entry[2] }] : [];\n  });\n}\n\nif (process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href) {\n  const path = process.argv[2];\n  if (!path) throw new Error(\"Provide the path to a log file.\");\n  process.stdout.write(JSON.stringify(summarizeLog(readFileSync(path, \"utf8\")), null, 2) + \"\\n\");\n}\n",
  "tests/report.test.mjs": "import assert from \"node:assert/strict\";\nimport { readFileSync } from \"node:fs\";\nimport test from \"node:test\";\nimport { summarizeLog } from \"../tools/report.mjs\";\n\ntest(\"the report preserves the source line and timestamp\", () => {\n  const log = readFileSync(new URL(\"../fixtures/incident.log\", import.meta.url), \"utf8\");\n  assert.deepEqual(summarizeLog(log), [\n    { line: 2, timestamp: \"2026-12-07T08:04:03Z\", message: \"Empty SKU at row 3\" },\n  ]);\n});\n",
  "fixtures/mixed.csv": "sku,name\nA-01,ノート\n,定規\nA-03,ペン\n",
  "fixtures/incident.log": "2026-12-07T08:04:01Z INFO import started\n2026-12-07T08:04:03Z ERROR Empty SKU at row 3\n2026-12-07T08:04:10Z INFO import finished\n",
  "fixtures/incident-second.log": "2026-12-07T09:10:00Z INFO import started\n2026-12-07T09:10:02Z ERROR Unexpected column count at row 5\n",
  "docs/imports.md": "# CSV取り込み\n\nSKUと商品名を入力します。\n",
  ".devcontainer/devcontainer.json": "{\n  \"name\": \"Kiro IDE Lab\",\n  \"image\": \"mcr.microsoft.com/devcontainers/javascript-node:24-bookworm\",\n  \"forwardPorts\": [\n    4174\n  ]\n}",
  "server.mjs": "import { createServer } from \"node:http\";\nimport { analyzeCsv } from \"./src/csv.mjs\";\nimport { validateCatalogItem } from \"./src/routes/catalog/import.ts\";\n\nconst page = '<!doctype html><html lang=\"ja\"><meta charset=\"utf-8\"><title>商品CSVの検証</title>' +\n  '<h1>商品CSVの検証</h1><label for=\"csv\">取り込むCSV</label><br>' +\n  '<textarea id=\"csv\" rows=\"6\" cols=\"38\">sku,name\\nA-01,ノート\\n,定規\\nA-03,ペン</textarea><br>' +\n  '<button id=\"run\">検証する</button><pre id=\"result\" aria-live=\"polite\"></pre>' +\n  '<script>document.querySelector(\"#run\").onclick = async () => {' +\n  'const csv = document.querySelector(\"#csv\").value;' +\n  'const res = await fetch(\"/api/catalog/csv\", { method: \"POST\", body: csv });' +\n  'document.querySelector(\"#result\").textContent = JSON.stringify(await res.json(), null, 2);' +\n  '};</script></html>';\n\nconst server = createServer(async (req, res) => {\n  if (req.method === \"GET\" && req.url === \"/\") {\n    res.writeHead(200, { \"Content-Type\": \"text/html; charset=utf-8\" }).end(page);\n    return;\n  }\n  if (req.method !== \"POST\" || ![\"/api/catalog/item\", \"/api/catalog/csv\"].includes(req.url)) {\n    res.writeHead(404).end();\n    return;\n  }\n  const json = (status, body) => res.writeHead(status, {\n    \"Content-Type\": \"application/json; charset=utf-8\",\n  }).end(JSON.stringify(body));\n  try {\n    req.setEncoding(\"utf8\");\n    let input = \"\";\n    for await (const chunk of req) {\n      input += chunk;\n      if (input.length > 32_768) {\n        json(413, { error: \"Input too large\" });\n        return;\n      }\n    }\n    if (req.url === \"/api/catalog/csv\") {\n      json(200, analyzeCsv(input));\n    } else {\n      const value = JSON.parse(input);\n      if (value === null || typeof value !== \"object\" || Array.isArray(value)) {\n        json(400, { error: \"Expected an object\" });\n        return;\n      }\n      const { status, body } = validateCatalogItem(value);\n      json(status, body);\n    }\n  } catch {\n    json(400, { error: \"Invalid input\" });\n  }\n});\n\nserver.listen(Number(process.env.PORT ?? 4174), \"127.0.0.1\", () => {\n  const address = server.address();\n  console.log(\"Lab: http://127.0.0.1:\" + address.port);\n});\n",
  "tools/ci-profile.mjs": "export function prepareForImport(csv, profile) {\n  // 教材用の旧仕様。端末側の取り込み補助だけがBOMを除いていた。\n  if (profile === \"desktop\") return csv.replace(/^\\uFEFF/, \"\");\n  if (profile === \"ci\") return csv;\n  throw new Error(\"Use desktop or ci as LAB_IMPORT_PROFILE\");\n}\n",
  "tests/ci-profile.test.mjs": "import assert from \"node:assert/strict\";\nimport test from \"node:test\";\nimport { analyzeCsv } from \"../src/csv.mjs\";\nimport { prepareForImport } from \"../tools/ci-profile.mjs\";\n\ntest(\"BOM input is accepted in the recorded profile\", () => {\n  const profile = process.env.LAB_IMPORT_PROFILE ?? (process.platform === \"win32\" ? \"desktop\" : \"ci\");\n  console.log(\"profile=\" + profile + \" node=\" + process.version + \" platform=\" + process.platform);\n  const csv = \"\\ufeffsku,name\\nA-05,消しゴム\\n\";\n  assert.deepEqual(analyzeCsv(prepareForImport(csv, profile)), {\n    accepted: [{ sku: \"A-05\", name: \"消しゴム\" }],\n    rejected: [],\n  });\n});\n",
  "tools/batch.mjs": "import { readFileSync } from \"node:fs\";\nimport { setTimeout as wait } from \"node:timers/promises\";\nimport { analyzeCsv } from \"../src/csv.mjs\";\n\nconst roundCount = Number(process.argv[2] ?? 12);\nconst interval = Number(process.argv[3] ?? 10_000);\nconst id = process.argv[4] ?? \"csv-lab\";\nif (!Number.isInteger(roundCount) || roundCount < 1 || roundCount > 20 ||\n    !Number.isInteger(interval) || interval < 0 || interval > 20_000) {\n  throw new Error(\"Use 1–20 rounds and a 0–20000 ms interval.\");\n}\nconst csv = readFileSync(new URL(\"../fixtures/mixed.csv\", import.meta.url), \"utf8\");\nfor (let round = 1; round <= roundCount; round += 1) {\n  const { accepted, rejected } = analyzeCsv(csv);\n  console.log(JSON.stringify({ id, at: new Date().toISOString(), round,\n    accepted: accepted.length, rejected: rejected.length,\n    state: round === roundCount ? \"complete\" : \"running\" }));\n  if (round < roundCount) await wait(interval);\n}\n",
  "issue-intake-power/plugin.json": "{\n  \"$schema\": \"https://agent-plugins.org/schemas/1.0.0/plugin.schema.json\",\n  \"name\": \"issue-intake\",\n  \"version\": \"1.0.0\",\n  \"description\": \"固定した検証用Issueを読み、障害の引き継ぎを作る\",\n  \"author\": {\n    \"name\": \"教材チーム\"\n  },\n  \"keywords\": [\n    \"issue triage\",\n    \"障害切り分け\"\n  ]\n}",
  "issue-intake-power/mcp.json": "{\n  \"$schema\": \"https://agent-plugins.org/schemas/1.0.0/mcp.schema.json\",\n  \"mcpServers\": {\n    \"issue-snapshot\": {\n      \"type\": \"stdio\",\n      \"command\": \"node\",\n      \"args\": [\n        \"${PLUGIN_ROOT}/issue-server.mjs\"\n      ]\n    }\n  }\n}",
  "issue-intake-power/skills/incident-handoff/SKILL.md": "---\nname: incident-handoff\ndescription: 教材用Issueを読み、障害切り分けの引き継ぎメモを作る。\n---\nget_issue_snapshotで指定のIssueを読む。\n根拠URL、再現条件、次に集める証拠の順に書く。\n記載のない情報は「未確認」と書く。Issueには投稿しない。\n",
  "issue-intake-power/issue-server.mjs": "import readline from \"node:readline\";\nimport { readFileSync } from \"node:fs\";\nimport { spawnSync } from \"node:child_process\";\n\nconst getJson = (name) => JSON.parse(readFileSync(new URL(name, import.meta.url), \"utf8\"));\nconst mode = process.argv[2] ?? \"snapshot\";\nif (![\"snapshot\", \"github\"].includes(mode)) throw new Error(\"Use snapshot or github.\");\nconst source = getJson(mode === \"github\" ? \"./github-source.json\" : \"./issue.json\");\n\nfunction readIssue(number) {\n  if (!Number.isInteger(number) || number !== source.number) throw new Error(\"Issue not found.\");\n  if (mode === \"snapshot\") return source;\n  if (!/^[A-Za-z0-9][A-Za-z0-9-]*$/.test(source.owner) ||\n      !/^[A-Za-z0-9][A-Za-z0-9_.-]*$/.test(source.repository)) {\n    throw new Error(\"Invalid GitHub repository.\");\n  }\n  const endpoint = \"repos/\" + source.owner + \"/\" + source.repository + \"/issues/\" + number;\n  const result = spawnSync(\"gh\", [\"api\", \"--hostname\", \"github.com\", \"--method\", \"GET\", endpoint], {\n    encoding: \"utf8\", input: \"\", timeout: 15_000, windowsHide: true,\n  });\n  if (result.status !== 0) throw new Error(\"GitHub read failed. Check the approved CLI account and repository access.\");\n  const issue = JSON.parse(result.stdout);\n  return { number: issue.number, title: issue.title, url: issue.html_url,\n    body: issue.body, updatedAt: issue.updated_at };\n}\nconst methods = {\n  initialize(params) {\n    return { protocolVersion: params.protocolVersion ?? \"2025-11-25\",\n      capabilities: { tools: {} },\n      serverInfo: { name: \"issue-snapshot\", version: \"1.0.0\" } };\n  },\n  ping() { return {}; },\n  \"tools/list\"() {\n    return { tools: [{\n      name: \"get_issue_snapshot\",\n      description: \"Read the one Issue configured by the lab maintainer.\",\n      inputSchema: { type: \"object\", properties: { number: { type: \"integer\" } },\n        required: [\"number\"], additionalProperties: false },\n    }] };\n  },\n  \"tools/call\"({ name, arguments: input }) {\n    try {\n      if (name !== \"get_issue_snapshot\") throw new Error(\"Unknown read tool.\");\n      return { content: [{ type: \"text\", text: JSON.stringify(readIssue(input?.number)) }] };\n    } catch (error) {\n      return { isError: true, content: [{ type: \"text\", text: error.message }] };\n    }\n  },\n};\n\nconst lines = readline.createInterface({ input: process.stdin, crlfDelay: Infinity });\nfor await (const line of lines) {\n  let request;\n  try {\n    request = JSON.parse(line);\n  } catch {\n    console.log(JSON.stringify({ jsonrpc: \"2.0\", id: null, error: { code: -32700, message: \"Parse error\" } }));\n    continue;\n  }\n  if (request.id === undefined) continue;\n  const handler = Object.hasOwn(methods, request.method) ? methods[request.method] : undefined;\n  const response = { jsonrpc: \"2.0\", id: request.id };\n  try {\n    if (handler) response.result = handler(request.params ?? {});\n    else response.error = { code: -32601, message: \"Method not found\" };\n  } catch {\n    response.error = { code: -32602, message: \"Invalid params\" };\n  }\n  console.log(JSON.stringify(response));\n}\n",
  "issue-intake-power/issue.json": "{\n  \"number\": 42,\n  \"title\": \"商品CSVの取り込みに失敗する\",\n  \"url\": \"https://example.invalid/kiro-lab/issues/42\",\n  \"body\": \"空SKUを含むCSVでエラーが起きる。失敗時のログは未添付。\"\n}",
  "issue-intake-power/github-source.json": "{\n  \"owner\": \"your-org\",\n  \"repository\": \"kiro-lab\",\n  \"number\": 42\n}"
};
for (const [name, content] of Object.entries(files)) {
  const path = join(root, name);
  mkdirSync(dirname(path), { recursive: true });
  writeFileSync(path, content.trimEnd() + "\n", { encoding: "utf8", flag: "wx" });
}
console.log(root);
~~~
:::

~~~bash
node init-lab.mjs kiro-case-01
cd kiro-case-01
git init
git add .
git -c user.name="Kiro Lab" -c user.email="lab@example.invalid" commit -m "Start lab"
npm test
~~~

`npm test` はCSVの通常入力2件とログの整形1件を確認します。ケース04の `npm run test:api` とケース03の `npm run test:bom` には、修正前に失敗するテストを含めています。著者側の環境のNode.js 24で、通常テスト3件の成功と、APIおよびBOMの意図した失敗を確認しました。別コピーで修正して、CIプロファイルでのNode.jsテスト7件、端末プロファイルでの回帰、ローカルHTTPの画面・CSV結果・422/201応答を確認しました。教材用のMCPサーバーは標準入出力からのIssue取得と未登録Issueの拒否を、バッチはUTCログと受理2件・不正1件をローカルで確認しました。Kiro IDE 1.xでの操作に関する結果は、各ケースの「合格条件」に沿って採取してください。

## ケース01　翌日にコード調査を再開する

地図の左上「IDEと会話」で、Editor Viewの調査資料をChatのPlanに渡し、Sessionsから続きを開きます。

**準備。** [ローカル教材を作る](#%25E3%2583%25AD%25E3%2583%25BC%25E3%2582%25AB%25E3%2583%25AB%25E6%2595%2599%25E6%259D%2590%25E3%2582%2592%25E4%25BD%259C%25E3%2582%258B)でCSV教材を生成し、`npm test` が通る状態から始めます。

**困りごと**　商品CSVのエラーが、画面と実装のどちらに由来するかを調べかけている。

**Chatと新規セッション。** 入力欄の働き方の選択肢に`Plan`があります。右上の`+`は新しいセッションを始めるボタンです。ケース01で再開するときはSessionsから既存の調査を探します。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=11)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 11](https://speakerdeck.com/inariku/kiro-ide-intro)*

1. 教材をKiro IDEで開きます。ターミナルで `npm test` を実行します。`src/csv.mjs` の `analyzeCsv` を開き、必要なら `tests/csv.test.mjs` をJavaScriptデバッガから実行して、`rejected.push` の前で行番号を見ます。Kiroパネルを開き、Chatで使うモデル・推論量を記録します。利用状況の表示を開ける環境では、試行前後の使用量とクレジットの表示も控えます。表示されない場合は使用量を未観測と記録します。
2. Chatに `src/csv.mjs`、`tests/csv.test.mjs`、端末のテスト出力を添付します。索引で定義や呼び出し元を探す場合は、得られたパスをエディターで照合します。Planを選び、次の依頼を出します。

   > 商品CSVの不正行の番号を決めている処理を調べてください。根拠のファイルと式を示し、実画面で確認する点を一つ残してください。

3. 応答の根拠と残件を確認してからIDEを閉じ、開き直してSessionsで同じ会話を選びます。

**合格条件**　ヘッダーを含む行番号を `index + 2` で求めている根拠と、画面確認という残件を再添付せずにたどれます。Planの前後でソースの差分が増えていないことを確認します。 [IDE Chat](https://kiro.dev/docs/ide/chat/) · [Built-in agents](https://kiro.dev/docs/cli/chat/help-agent/)

## ケース02　矛盾した仕様を実装前に解消する

地図の上段中央「仕様・作業の分担」でFeature Specの要件を直し、右上のSpec Correctnessへ合格条件を渡します。

**準備。** [ローカル教材を作る](#%25E3%2583%25AD%25E3%2583%25BC%25E3%2582%25AB%25E3%2583%25AB%25E6%2595%2599%25E6%259D%2590%25E3%2582%2592%25E4%25BD%259C%25E3%2582%258B)で、ケース01とは別のフォルダにCSV教材を生成します。

**困りごと**　部分取込の要件を決めてから、実際の結果に結び付けたい。

**要件を分析する画面。** `requirements.md`を開き、`Analyze Requirements`を実行したときの指摘を見ます。この実習で確認するのは、CSVを部分受理するか全件拒否するかの矛盾です。

@[speakerdeck](4bf31bbf6ae64bff84a56790f6d0864b?slide=17)

*画面資料：[稲田大陸（AWS Japan）「仕様駆動開発入門」p. 17](https://speakerdeck.com/inariku/kiro-spec-driven-development-intro)*

1. 新しい教材フォルダで、要件先行のFeature Specを作成します。下の依頼にある二つの方針を入力し、生成された要件の両案を確認します。生成時に片方へ整理された場合は、競合する二つの要件を教材の試行用に明記してからAnalyze Requirementsを実行します。
2. チームの判断を「正常行だけを処理し、不正行の行番号を返す」とします。Markdown Reviewで該当要件にコメントし、修正された `requirements.md` を確認して設計へ進みます。
3. `design.md` に、行単位の検証と正常・不正の振り分けを書きます。`tasks.md` から、まず検証タスクを選んで実行します。初期教材のパーサーにはすでに部分受理の処理があるため、現行の結果も合格条件と照らします。Spec Correctnessでは、生成した正常・不正の行について、正常な商品ID・値と不正行の番号が期待値に一致することを性質として確かめます。
4. 入力の正解は、たとえば「3行に1つSKUを空にする」と、CSVを生成する側で決めます。実装結果から正解を作ると、同じ誤りを共有します。たとえば行数が1〜30の入力を順に作り、3の倍数にあたる行のSKUを空にします。採用したプロパティベーステストのタスクを選択して実際に実行し、生成条件、テストのファイルとコマンド、実行結果を対応づけます。

> 商品CSVの部分取込を仕様化します。不正行が一つでもあれば全件拒否する案と、正常行だけ処理して不正行の行番号を返す案があります。実装前にこの矛盾を解消してください。

**合格条件**　両案の矛盾が要件の修正で解消され、文書とテストを相互にたどれます。`fixtures/mixed.csv` では `A-01` と `A-03` を受理し、3行目を不正と判定します。プロパティベーステストでは、生成入力ごとの期待値と実際の結果を照合します。 [Analyze Requirements](https://kiro.dev/docs/specs/analyze-requirements/) · [Spec Correctness](https://kiro.dev/docs/specs/correctness/)

![ローカル教材のNode.js通常テストは3件が成功、失敗は0件](/images/kiro-ide-guide/figures/specs-evidence.jpg)
*教材をNode.jsで動かした基準結果です。KiroでSpec Correctnessを試したときは、生成された入力を使ったテスト結果を手順4で別に採ります。*

## ケース03　小変更と不具合に合うSpecを選ぶ

地図の上段中央「仕様・作業の分担」で、同じCSV機能でも追加と不具合でSpecを切り替えます。

### Quick Specで小さな追加を作る

新しい教材を開き、Quick Specで「`GET /api/catalog/sample` から、先頭行が `sku,name` のサンプルCSVを `text/csv` で返す。内容は例示1行でよい」と依頼します。生成された3文書と選んだタスクを確認します。実装後、`npm run dev` を起動して `curl -i http://127.0.0.1:4174/api/catalog/sample` で確認します。PowerShellでは必要に応じて `curl.exe` を使います。

**合格条件**　生成した3文書から同じ受け入れ条件をたどれます。実装後はHTTP 200、`text/csv`、期待した見出しと1行の本文が得られます。

### Bugfix SpecでBOMの回帰を確認する

別の教材を開きます。`npm test` が成功する一方で `npm run test:bom` が失敗する状態を記録し、Bugfix Specで次の3行を伝えます。

- 現状。UTF-8 BOM付きCSVは、ヘッダーが認識されずエラーになる。
- 期待。先頭のBOM付きデータも、同じ内容のBOMなしデータと同じ結果になる。
- 維持する動作。BOMなしの行判定と重複チェックは変わらない。

**合格条件**　修正後に `npm run test:bom` と `npm test` が両方成功し、差分が先頭のBOMの取り扱いに対応します。教材では `analyzeCsv` がヘッダーを分ける前に入力先頭のBOMを除けば、この回帰テストが通ります。 [Kiro Specs](https://kiro.dev/docs/specs/) · [Bugfix Specs](https://kiro.dev/docs/specs/bugfix/)
