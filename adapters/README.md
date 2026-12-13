# 适配器

| 平台 | 根目录文件 | 说明 |
| --- | --- | --- |
| Codex / AntiGravity / 通用 | AGENTS.md | 项目级 agent 的通用入口 |
| Claude Code | CLAUDE.md | 指向 AGENTS.md |
| Gemini CLI | GEMINI.md | 指向 AGENTS.md |
| Cursor | .cursor/rules/qizhan.mdc | 项目规则 |
| DSH / Claude skills | SKILL.md | 作为 skill 加载 |

## 原则

- 一个源：WORKFLOW.md。
- 入口只指路，不复制规则。
- 新平台：复制 AGENTS.md，改文件名；如果平台支持 frontmatter，再加 3 行。
- 不要让两个入口各自维护一套规则；漂移从第二份规则开始。

## 纯聊天

Claude 网页、ChatGPT 这类没有项目文件系统的对话，上传 WORKFLOW.md、standards/card.md 和当前站的模板；状态由人记，agent 不假装能读写本地文件。
