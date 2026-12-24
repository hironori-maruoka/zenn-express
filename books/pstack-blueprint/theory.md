---
title: "第1部　pstackの全体像とアイコン目次"
---

## pstackとは

**pstackは、AIに開発を任せるときの手順や判断基準をまとめたプラグインです。** 人が目的と合格条件を伝えると、AIは依頼に合う手順を選び、作業と検証を進めます。最後に人が、成果と検証の記録を見て、合格条件を満たしたかを確かめます。

[全体地図](#全体地図) / [アイコンで探す](#アイコン目次) / [準備と起動](#コマンドを試す前に)

![AIに任せる仕事の進め方を再利用する。人が依頼。欲しい成果と合格条件。pstackが手順を選ぶ。プレイブック・スキル・原則。人が確かめる。成果と検証の記録。](/images/pstack-blueprint/illustrations/theory.png =1080x629)

## 全体地図

地図の上段には、依頼から完了までの流れを示しました。その下に、仕事の流れを決める**プレイブック**、個々の作業に使う**スキル**、判断を支える**原則**が左から順に並んでいます。

[![pstack v0.15.49の機能地図。依頼から完了までの流れ、22のプレイブック、35の機能スキル、24の原則、導入・運用・拡張を示す図](/images/pstack-blueprint/feature-map.png =1280x720)](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/)

[全体地図を開く](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/) · [原則24件の一覧から選ぶ](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/#principles)

## コマンドを試す前に

[第8章　Claude Codeの起動](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack#claude-code%E3%81%A7%E8%A9%A6%E3%81%99) / [第90章　実演と同じ版の入手](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90#%E5%9B%BA%E5%AE%9A%E7%89%88%E3%82%92%E7%94%A8%E6%84%8F%E3%81%99%E3%82%8B)

## アイコン目次

アイコンや名前を選ぶと、各章の解説と実演が開きます。コマンド名でもページ内検索できます。

| [プレイブック](#プレイブック) | [スキル](#スキル) | [原則](#原則) |
| :---: | :---: | :---: |
| [![プレイブック　22項目](/images/pstack-icon-index/playbooks.png =200x158)](#プレイブック) | [![スキル　35項目](/images/pstack-icon-index/skills.png =200x158)](#スキル) | [![原則　24項目](/images/pstack-icon-index/principles.png =200x158)](#原則) |

### プレイブック

[調査と診断](#調査と診断) / [開発と改善](#開発と改善) / [スキル作成](#スキルの作成と評価)
[PRの提出と統合](#prの提出と統合) / [中断と引き継ぎ](#中断と引き継ぎ)

#### 調査と診断

| 原因だけを調べる | 実行中に測る | 記録を読み解く |
| :---: | :---: | :---: |
| [![P01　原因だけを調べる（第9章）](/images/pstack-icon-index/p01-investigation.png =200x165)Investigation](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-9-investigation>) | [![P02　実行中に測る（第10章）](/images/pstack-icon-index/p02-runtime-forensics.png =200x165)Runtime forensics](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-10-runtime-forensics>) | [![P03　記録を読み解く（第11章）](/images/pstack-icon-index/p03-trace-forensics.png =200x165)Trace forensics](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-11-trace-forensics>) |

#### 開発と改善

| 機能を追加する | 不具合を直す | 遅さの原因を直す |
| :---: | :---: | :---: |
| [![P04　機能を追加する（第12章）](/images/pstack-icon-index/p04-feature.png =200x165)Feature](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-12-feature>) | [![P05　不具合を直す（第13章）](/images/pstack-icon-index/p05-bug-fix.png =200x165)Bug fix](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-13-bug-fix>) | [![P06　遅さの原因を直す（第14章）](/images/pstack-icon-index/p06-perf-issue.png =200x165)Perf issue](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-14-perf-issue>) |

| 目標まで改善を重ねる | 動作を保って整理する |
| :---: | :---: |
| [![P07　目標まで改善を重ねる（第15章）](/images/pstack-icon-index/p07-hillclimb.png =240x198)Hillclimb](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-15-hillclimb>) | [![P08　動作を保って整理する（第16章）](/images/pstack-icon-index/p08-refactoring.png =240x198)Refactoring](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-16-refactoring>) |

| 試作品を作る | 見た目をそろえる |
| :---: | :---: |
| [![P09　試作品を作る（第17章）](/images/pstack-icon-index/p09-prototype.png =240x198)Prototype](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-17-prototype>) | [![P10　見た目をそろえる（第18章）](/images/pstack-icon-index/p10-visual-parity.png =240x198)Visual parity](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-18-visual-parity>) |

#### スキルの作成と評価

| スキルを作る・直す | 候補名を伏せて比べる |
| :---: | :---: |
| [![P11　スキルを作る・直す（第19章）](/images/pstack-icon-index/p11-authoring-a-skill.png =240x198)Authoring a skill](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-19-authoring-a-skill>) | [![P12　候補名を伏せて比べる（第20章）](/images/pstack-icon-index/p12-eval.png =240x198)Eval](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-20-eval>) |

#### PRの提出と統合

| PRを出す | 検査や指摘を追う | 検証して統合する |
| :---: | :---: | :---: |
| [![P13　PRを出す（第21章）](/images/pstack-icon-index/p13-opening-a-pr.png =200x165)Opening a PR](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-21-opening-a-pr>) | [![P14　検査や指摘を追う（第22章）](/images/pstack-icon-index/p14-babysit.png =200x165)Babysit](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-22-babysit>) | [![P15　検証して統合する（第23章）](/images/pstack-icon-index/p15-shipping.png =200x165)Shipping](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-23-shipping>) |

| 独立したPRを並行で進める | 依存するPRを順に検証する |
| :---: | :---: |
| [![P16　独立したPRを並行で進める（第24章）](/images/pstack-icon-index/p16-autopilot-full.png =240x198)Autopilot-full](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-24-autopilot-full>) | [![P17　依存するPRを順に検証する（第25章）](/images/pstack-icon-index/p17-autopilot-stack.png =240x198)Autopilot-stack](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-25-autopilot-stack>) |

#### 中断と引き継ぎ

| 離席中も進める | 安全に中断する |
| :---: | :---: |
| [![P18　離席中も進める（第26章）](/images/pstack-icon-index/p18-autonomous-run.png =240x198)Autonomous run](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-26-autonomous-run>) | [![P19　安全に中断する（第27章）](/images/pstack-icon-index/p19-pause-safely.png =240x198)Pause safely](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-27-pause-safely>) |

| 段階に分けて計画する | 前回の作業を引き継ぐ | 作業場所を片付ける |
| :---: | :---: | :---: |
| [![P20　段階に分けて計画する（第28章）](/images/pstack-icon-index/p20-multi-phase-plan.png =200x165)Multi-phase plan](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-28-multi-phase-plan>) | [![P21　前回の作業を引き継ぐ（第29章）](/images/pstack-icon-index/p21-session-pickup.png =200x165)Session pickup](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-29-session-pickup>) | [![P22　作業場所を片付ける（第30章）](/images/pstack-icon-index/p22-worktree-cleanup.png =200x165)Worktree cleanup](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-30-worktree-cleanup>) |

[アイコン目次に戻る](#アイコン目次)

### スキル

[依頼の整理](#導入と依頼の整理) / [履歴と進捗](#仕組み・履歴・進捗) / [設計と分担](#設計・分担・レビュー)
[実装と文章](#実装と文章) / [計測と検証](#計測と検証) / [運用と改善](#運用と継続改善)

上段はCursor、下段はClaude Codeのコマンドです。

#### 導入と依頼の整理

| 手順を選ぶ |
| :---: |
| [![S01　手順を選ぶ（第31章）](/images/pstack-icon-index/s01-poteto-mode.png =240x198)/poteto-mode](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-31-poteto-mode>) |
| `/pstack:poteto-mode` |

| 役割別にモデルを選ぶ | 使い方を知る |
| :---: | :---: |
| [![S02　役割別にモデルを選ぶ（第32章）](/images/pstack-icon-index/s02-setup-pstack.png =240x198)/setup-pstack](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-32-setup-pstack>) | [![S03　使い方を知る（第33章）](/images/pstack-icon-index/s03-poteto-help.png =240x198)/poteto-help](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-33-poteto-help>) |
| `/pstack:setup-pstack` | `/pstack:poteto-help` |

| AIの理解を確かめる | 依頼を具体化する |
| :---: | :---: |
| [![S04　AIの理解を確かめる（第34章）](/images/pstack-icon-index/s04-in-your-own-words.png =240x198)/in-your-own-words](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-34-in-your-own-words>) | [![S05　依頼を具体化する（第35章）](/images/pstack-icon-index/s05-sharpen.png =240x198)/sharpen](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-35-sharpen>) |
| `/pstack:in-your-own-words` | `/pstack:sharpen` |

| 問いを立て直す | 新しい手順を組み立てる |
| :---: | :---: |
| [![S06　問いを立て直す（第36章）](/images/pstack-icon-index/s06-reframe.png =240x198)/reframe](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-36-reframe>) | [![S07　新しい手順を組み立てる（第37章）](/images/pstack-icon-index/s07-figure-it-out.png =240x198)/figure-it-out](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-37-figure-it-out>) |
| `/pstack:reframe` | `/pstack:figure-it-out` |

#### 仕組み・履歴・進捗

| 処理の流れを追う | 実装の理由を探る |
| :---: | :---: |
| [![S08　処理の流れを追う（第38章）](/images/pstack-icon-index/s08-how.png =240x198)/how](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-38-how>) | [![S09　実装の理由を探る（第39章）](/images/pstack-icon-index/s09-why.png =240x198)/why](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-39-why>) |
| `/pstack:how` | `/pstack:why` |

| 仕組みを教わる | 過去の判断を探す |
| :---: | :---: |
| [![S10　仕組みを教わる（第40章）](/images/pstack-icon-index/s10-teach.png =240x198)/teach](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-40-teach>) | [![S11　過去の判断を探す（第41章）](/images/pstack-icon-index/s11-recall.png =240x198)/recall](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-41-recall>) |
| `/pstack:teach` | `/pstack:recall` |

| 進捗をつかむ | 進捗を動画にする |
| :---: | :---: |
| [![S12　進捗をつかむ（第42章）](/images/pstack-icon-index/s12-ketchup.png =240x198)/ketchup](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-42-ketchup>) | [![S13　進捗を動画にする（第43章）](/images/pstack-icon-index/s13-ketchup-video.png =240x198)/ketchup-video](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-43-ketchup-video>) |
| `/pstack:ketchup` | `/pstack:ketchup-video` |

#### 設計・分担・レビュー

| 構造を設計する | 複数の案を競わせる |
| :---: | :---: |
| [![S14　構造を設計する（第44章）](/images/pstack-icon-index/s14-architect.png =240x198)/architect](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-44-architect>) | [![S15　複数の案を競わせる（第45章）](/images/pstack-icon-index/s15-arena.png =240x198)/arena](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-45-arena>) |
| `/pstack:architect` | `/pstack:arena` |

| 作業を分担する |
| :---: |
| [![S16　作業を分担する（第46章）](/images/pstack-icon-index/s16-swarm.png =240x198)/swarm](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-46-swarm>) |
| `/pstack:swarm` |

| 反証を探す | 影響範囲を調べる |
| :---: | :---: |
| [![S17　反証を探す（第47章）](/images/pstack-icon-index/s17-interrogate.png =240x198)/interrogate](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-47-interrogate>) | [![S18　影響範囲を調べる（第48章）](/images/pstack-icon-index/s18-blast-radius.png =240x198)/blast-radius](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-48-blast-radius>) |
| `/pstack:interrogate` | `/pstack:blast-radius` |

#### 実装と文章

| 先に失敗するテストを書く | 型で誤りを防ぐ |
| :---: | :---: |
| [![S19　先に失敗するテストを書く（第49章）](/images/pstack-icon-index/s19-tdd.png =240x198)/tdd](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-49-tdd>) | [![S20　型で誤りを防ぐ（第50章）](/images/pstack-icon-index/s20-typescript-best-practices.png =240x198)/typescript-best-practices](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-50-typescript-best-practices>) |
| `/pstack:tdd` | `/pstack:typescript-best-practices` |

| コメントを見直す | 冗長な表現を削る |
| :---: | :---: |
| [![S21　コメントを見直す（第51章）](/images/pstack-icon-index/s21-no-comments.png =240x198)/no-comments](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-51-no-comments>) | [![S22　冗長な表現を削る（第52章）](/images/pstack-icon-index/s22-unslop.png =240x198)/unslop](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-52-unslop>) |
| `/pstack:no-comments` | `/pstack:unslop` |

| 平易に言い直す | 読み手に合わせて書く |
| :---: | :---: |
| [![S23　平易に言い直す（第53章）](/images/pstack-icon-index/s23-bro.png =240x198)/bro](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-53-bro>) | [![S24　読み手に合わせて書く（第54章）](/images/pstack-icon-index/s24-technical-writing.png =240x198)/technical-writing](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-54-technical-writing>) |
| `/pstack:bro` | `/pstack:technical-writing` |

#### 計測と検証

| 測定条件を点検する |
| :---: |
| [![S25　測定条件を点検する（第55章）](/images/pstack-icon-index/s25-benchmark-checklist.png =240x198)/benchmark-checklist](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-55-benchmark-checklist>) |
| `/pstack:benchmark-checklist` |

| 状態の変化を図にする |
| :---: |
| [![S26　状態の変化を図にする（第56章）](/images/pstack-icon-index/s26-statechart.png =240x198)/statechart](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-56-statechart>) |
| `/pstack:statechart` |

| 動作確認の手順を作る | 動作確認の手順を直す |
| :---: | :---: |
| [![S27　動作確認の手順を作る（第57章）](/images/pstack-icon-index/s27-create-verification-skill.png =240x198)/create-verification-skill](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-57-create-verification-skill>) | [![S28　動作確認の手順を直す（第58章）](/images/pstack-icon-index/s28-maintain-verification-skill.png =240x198)/maintain-verification-skill](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-58-maintain-verification-skill>) |
| `/pstack:create-verification-skill` | `/pstack:maintain-verification-skill` |

| 形式検証の手順を作る | 形式検証の手順を直す |
| :---: | :---: |
| [![S29　形式検証の手順を作る（第59章）](/images/pstack-icon-index/s29-create-formal-verification-skill.png =240x198)/create-formal-verification-skill](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-59-create-formal-verification-skill>) | [![S30　形式検証の手順を直す（第60章）](/images/pstack-icon-index/s30-maintain-formal-verification-skill.png =240x198)/maintain-formal-verification-skill](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-60-maintain-formal-verification-skill>) |
| `/pstack:create-formal-verification-skill` | `/pstack:maintain-formal-verification-skill` |

#### 運用と継続改善

| 自分の作業を定型化する |
| :---: |
| [![S31　自分の作業を定型化する（第61章）](/images/pstack-icon-index/s31-automate-me.png =240x198)/automate-me](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-61-automate-me>) |
| `/pstack:automate-me` |

| 仕事を振り返る | ミスの再発を防ぐ |
| :---: | :---: |
| [![S32　仕事を振り返る（第62章）](/images/pstack-icon-index/s32-reflect.png =240x198)/reflect](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-62-reflect>) | [![S33　ミスの再発を防ぐ（第63章）](/images/pstack-icon-index/s33-correct.png =240x198)/correct](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-63-correct>) |
| `/pstack:reflect` | `/pstack:correct` |

| ボットの操作画面を作る | 判断の根拠を残す |
| :---: | :---: |
| [![S34　ボットの操作画面を作る（第64章）](/images/pstack-icon-index/s34-make-bot-ui.png =240x198)/make-bot-ui](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-64-make-bot-ui>) | [![S35　判断の根拠を残す（第65章）](/images/pstack-icon-index/s35-show-me-your-work.png =240x198)/show-me-your-work](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-65-show-me-your-work>) |
| `/pstack:make-bot-ui` | `/pstack:show-me-your-work` |

[アイコン目次に戻る](#アイコン目次)

### 原則

[進め方](#進め方) / [設計の判断](#設計の判断)
[検証の判断](#検証の判断) / [分業と学びの共有](#分業と学びの共有)

#### 進め方

| 必要な分だけ直す | 先にデータの形を決める |
| :---: | :---: |
| [![R01　必要な分だけ直す（第66章）](/images/pstack-icon-index/r01-laziness-protocol.png =240x198)laziness-protocol](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-66-laziness-protocol>) | [![R02　先にデータの形を決める（第67章）](/images/pstack-icon-index/r02-foundational-thinking.png =240x198)foundational-thinking](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-67-foundational-thinking>) |

| 前提から設計し直す | 共通の前提を疑う |
| :---: | :---: |
| [![R03　前提から設計し直す（第68章）](/images/pstack-icon-index/r03-redesign-from-first-principles.png =240x198)redesign-from-first-principles](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-68-redesign-from-first-principles>) | [![R04　共通の前提を疑う（第69章）](/images/pstack-icon-index/r04-attack-the-premise.png =240x198)attack-the-premise](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-69-attack-the-premise>) |

| 足す前に減らす | 読む人の負担を減らす |
| :---: | :---: |
| [![R05　足す前に減らす（第70章）](/images/pstack-icon-index/r05-subtract-before-you-add.png =240x198)subtract-before-you-add](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-70-subtract-before-you-add>) | [![R06　読む人の負担を減らす（第71章）](/images/pstack-icon-index/r06-minimize-reader-load.png =240x198)minimize-reader-load](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-71-minimize-reader-load>) |

| 成果まで確かめる | 使う人から考える |
| :---: | :---: |
| [![R07　成果まで確かめる（第72章）](/images/pstack-icon-index/r07-outcome-oriented-execution.png =240x198)outcome-oriented-execution](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-72-outcome-oriented-execution>) | [![R08　使う人から考える（第73章）](/images/pstack-icon-index/r08-experience-first.png =240x198)experience-first](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-73-experience-first>) |

| 別の設計も試す | 繰り返す作業を道具に任せる |
| :---: | :---: |
| [![R09　別の設計も試す（第74章）](/images/pstack-icon-index/r09-exhaust-the-design-space.png =240x198)exhaust-the-design-space](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-74-exhaust-the-design-space>) | [![R10　繰り返す作業を道具に任せる（第75章）](/images/pstack-icon-index/r10-build-the-lever.png =240x198)build-the-lever](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-75-build-the-lever>) |

#### 設計の判断

| 業務のルールを表す | 境界で入力を確かめる |
| :---: | :---: |
| [![R11　業務のルールを表す（第76章）](/images/pstack-icon-index/r11-model-the-domain.png =240x198)model-the-domain](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-76-model-the-domain>) | [![R12　境界で入力を確かめる（第77章）](/images/pstack-icon-index/r12-boundary-discipline.png =240x198)boundary-discipline](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-77-boundary-discipline>) |

| 型で不正な組み合わせを防ぐ | 再送しても結果を変えない |
| :---: | :---: |
| [![R13　型で不正な組み合わせを防ぐ（第78章）](/images/pstack-icon-index/r13-type-system-discipline.png =240x198)type-system-discipline](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-78-type-system-discipline>) | [![R14　再送しても結果を変えない（第79章）](/images/pstack-icon-index/r14-make-operations-idempotent.png =240x198)make-operations-idempotent](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-79-make-operations-idempotent>) |

| 利用側を移して旧APIを消す | 共有する前に分ける |
| :---: | :---: |
| [![R15　利用側を移して旧APIを消す（第80章）](/images/pstack-icon-index/r15-migrate-callers-then-delete-legacy-apis.png =240x198)migrate-callers-then-delete-legacy-apis](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-80-migrate-callers-then-delete-legacy-apis>) | [![R16　共有する前に分ける（第81章）](/images/pstack-icon-index/r16-separate-before-serializing-shared-state.png =240x198)separate-before-serializing-shared-state](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-81-separate-before-serializing-shared-state>) |

#### 検証の判断

| 実際に動かして示す | 根本原因を直す | 確かめられる単位で進む |
| :---: | :---: | :---: |
| [![R17　実際に動かして示す（第82章）](/images/pstack-icon-index/r17-prove-it-works.png =200x165)prove-it-works](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-82-prove-it-works>) | [![R18　根本原因を直す（第83章）](/images/pstack-icon-index/r18-fix-root-causes.png =200x165)fix-root-causes](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-83-fix-root-causes>) | [![R19　確かめられる単位で進む（第84章）](/images/pstack-icon-index/r19-sequence-verifiable-units.png =200x165)sequence-verifiable-units](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-84-sequence-verifiable-units>) |

| 外から見える動作を試す | 数値の根拠を示す |
| :---: | :---: |
| [![R20　外から見える動作を試す（第85章）](/images/pstack-icon-index/r20-test-behavior-not-implementation.png =240x198)test-behavior-not-implementation](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-85-test-behavior-not-implementation>) | [![R21　数値の根拠を示す（第86章）](/images/pstack-icon-index/r21-explain-the-number.png =240x198)explain-the-number](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-86-explain-the-number>) |

#### 分業と学びの共有

| 判断材料を絞る | 返事を待つ間は別の作業へ | 学びを仕組みに残す |
| :---: | :---: | :---: |
| [![R22　判断材料を絞る（第87章）](/images/pstack-icon-index/r22-guard-the-context-window.png =200x165)guard-the-context-window](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-87-guard-the-context-window>) | [![R23　返事を待つ間は別の作業へ（第88章）](/images/pstack-icon-index/r23-never-block-on-the-human.png =200x165)never-block-on-the-human](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-88-never-block-on-the-human>) | [![R24　学びを仕組みに残す（第89章）](/images/pstack-icon-index/r24-encode-lessons-in-structure.png =200x165)encode-lessons-in-structure](<https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-89-encode-lessons-in-structure>) |

[アイコン目次に戻る](#アイコン目次)
