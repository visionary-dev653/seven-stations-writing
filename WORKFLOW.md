# 写作工作流

版本 v1.0.0 · 2026-12-14
产出：已发布的作品。

## 0. 一句话

七个站，四个深度块，一篇 10–12 小时。人写，AI 查，闸门可 kill。

这套工作流是标准的一种落地，不是标准本身；不搭它，标准照样能用。开源版只有一页卡；全文标准、案例库和逐句改稿在 Pro 版。

## 1. 三条原则

1. **人写，AI 查。** 初稿必须作者写。AI 可以做：找证据、给结构选项、按已定角度扩写、L1/L2 检查、对抗审稿、标题候选、数据诊断。AI 不可以做：实测、教程、第一手体验、代写初稿。
2. **每个闸门可以 kill。** 30 分钟救不活，回选题池。沉没成本不是理由。
3. **没复盘不算跑完，没发布不算作品。** 文档、提纲、草稿都不算产出。

## 2. 七个站

| 站 | 名称 | 产物 | 闸门（一句话） | 谁 |
| --- | --- | --- | --- | --- |
| 0 | 选题池 | 候选清单 | HKR 至少 2；一句反差；至少 1 个一手观察或 3 个来源 | 作者 |
| 1 | 立项 | brief.md | 读者具体；反差成立；3 个可核查事实；红线清楚 | 作者 |
| 2 | 取材 | evidence.md | 至少 5 件可溯源材料；至少 1 条反方；数字有单位 | 作者 + 助手 |
| 3 | 结构 | outline.md | 3 句内给反常；3 个转折；1 个一寸 | 作者 |
| 4 | 初稿 | draft-v1.md | 一次写完；至少 1000 字；不回头改 | 作者 |
| 5 | 改稿 | draft-v2.md + revision-log.md | 评分至少 75；无否决；冷读五问答完 | 作者 + 编辑 |
| 6 | 包装发布 | publish.md | 七问至少 6；标题正文一致；最后一句不超过 15 字 | 作者 |
| 7 | 复盘 | retro.md + _log.csv | 预测/实际/一句归因/至多一条规则 | 作者 |

选题池是常驻的，不占一篇的工时；其余七站是一篇的流水线。

## 3. 四个深度块

| 块 | 时间 | 站 | 产出 |
| --- | --- | --- | --- |
| A | 4h | 1 + 2 | brief + evidence |
| B | 4h | 3 + 4 | outline + draft-v1 |
| C | 3h | 5 + 6 | draft-v2 + publish |
| D | 0.5h | 7（T+7） | retro + log |

一篇 10–12 小时。超过 15 小时，不改文章，改流程：换题、缩范围、减证据、降字数。

## 4. 状态模型

- 一篇一个目录：works/日期-slug/。
- 文件就是状态；不需要数据库、不需要看板。
- 当前站在哪：最后一个已创建且非空的产物。CLI 用 python3 bin/qizhan status。
- 闸门：python3 bin/qizhan check <slug>，或人工按模板末尾的 checklist。未通过时退出码为 1，方便脚本和 CI 拦截；只想看输出、不中断，加 --soft。
- next 在当前产物还有 TODO 时会拒绝；确需跳过加 --force。
- 跨篇状态：_log.csv。版本记录：CHANGELOG.md。
- 不建「进行中」这种抽象状态；看文件。

## 5. 跑一轮

1. 开一篇：python3 bin/qizhan new <slug>
2. 填 brief.md，删掉 TODO 行；check 过闸门 1。
3. next 建 evidence.md；取材，过闸门 2。
4. next 建 outline.md；写三版结构，选一版；过闸门 3。
5. next 建 draft-v1.md；作者一次写完。
6. next 建 revision-log.md；改稿，写 draft-v2.md；过闸门 5。
7. next 建 publish.md；标题、摘要、七问；发布；过闸门 6。
8. T+7：next 建 retro.md；填数据、归因、一条规则；更新 _log.csv；过闸门 7。

命令只是脚手架；没有 CLI 就手动复制 _templates/ 里的对应文件，改名去掉编号。

## 6. 闸门

| 闸门 | 问题 | 不过怎么办 |
| --- | --- | --- |
| 1 立项 | 这篇非写不可吗？ | 换题，或缩到 600 字 |
| 2 取材 | 5 件材料在哪？ | 继续研究；缩范围；不硬写 |
| 3 结构 | 3 句内有反常吗？ | 重排；换主体形态；加转折 |
| 4 初稿 | 写完了吗？ | 不回头，先写完；卡住标 [?] |
| 5 改稿 | 像活人吗？ | 按五遍/七遍改；不行就重写 |
| 6 发布 | 七问过 6 吗？ | 回改挂掉的那一环；4 个以下换题 |
| 7 复盘 | 学到什么？ | 不写「数据不好」；写具体归因 |

闸门是 kill 点，不是打分点。过不了就停，不要带着问题上下一站。

## 7. 目录

    seven-stations-writing/
      README.md
      START-HERE.md
      WORKFLOW.md
      standards/
        card.md
      _templates/
        01-brief.md ... 07-retro.md
      examples/starter/
        brief.md ... retro.md
      works/
        2026-12-14-my-piece/
          brief.md
          evidence.md
          outline.md
          draft-v1.md
          draft-v2.md
          revision-log.md
          publish.md
          retro.md
      _swipe/
      prompts/
      docs/
      bin/qizhan
      _log.csv

## 8. 在任何 agent 里用

- 核心只有 Markdown + CSV + 可选 Python。不依赖 DSH、MCP、某个模型、某个 GUI。
- 入口文件：

| 平台 | 入口 |
| --- | --- |
| Codex / AntiGravity / 通用 | AGENTS.md |
| Claude Code | CLAUDE.md |
| Gemini CLI | GEMINI.md |
| Cursor | .cursor/rules/qizhan.mdc |
| DSH / Claude skills | SKILL.md |
| 纯聊天 | 上传 WORKFLOW.md + standards/card.md + _templates/ |

- 所有入口只做一件事：让 agent 读 WORKFLOW.md，用 bin/qizhan 管状态，不要发明状态。
- 换平台：复制整个文件夹；如果平台要别的规则文件名，复制 AGENTS.md 改个名。不要把规则复制进多个文件，否则一定漂移。
- 没有文件工具的纯聊天：把 WORKFLOW.md、card.md 和当前站的模板贴进对话；产物由人保存。agent 仍然不写初稿。
- Claude 网页、ChatGPT 这类没有项目文件系统的对话，也走「纯聊天」这一行，不要假装能读写本地文件。

## 9. 四个角色

| 角色 | 做什么 | 不做什么 |
| --- | --- | --- |
| 作者 | 角度、一手观察、判断、语气、拍板 | 不把初稿外包 |
| 助手 | 扫题、找证据、结构选项、L1/L2、核对、标题候选、数据 | 不写 draft-v1，不替作者下判断 |
| 编辑 | 对抗审稿，按 prompts/editor.md 五问；可否决 | 不重写全文，不夸 |
| 工头 | 建目录、查产物、提醒闸门、更新 log | 不写内容 |

一个人可以戴四顶帽子，但一次只戴一顶；审稿时尤其要换帽子。

## 10. 迭代

- 一篇一记：retro.md 写预测/实际/归因；_log.csv 加一行。
- 十篇一改：看 top 3 失败模式；最多改一条规则；写进 CHANGELOG.md。
- 一季一版：删掉连续十篇没触发的规则；版本 +0.1。
- 规则不是写出来的，是打出来的。没有数据支撑的规则，不进标准。

_log.csv 列：date, slug, title, prototype, predicted_score, predicted_like_rate, predicted_share_rate, actual_like_rate, actual_share_rate, complete_rate, top_failure, rule_change, standard_version, status, url。

## 11. 反模式

- 先建系统再写：工作流是写出来的，不是设计出来的。
- AI 代写初稿：省 2 小时，毁掉整篇的「有人在里面生活过」。
- 标准膨胀：每次只加一条能执行的规则；不加口号。
- 完美主义：闸门 5 过 75 就发；88 分是范文，不是每篇的目标。
- 无复盘：没有归因的发布，只是运气。

## 12. 快速开始

    python3 bin/qizhan new my-first-piece
    # 填 brief.md，删 TODO
    python3 bin/qizhan check my-first-piece
    python3 bin/qizhan next my-first-piece

没有 Python：复制 _templates/01-brief.md 到 works/日期-slug/brief.md，逐站往下。
