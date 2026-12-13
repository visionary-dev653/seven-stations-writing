# 排错

## 找不到作品

    python3 bin/qizhan status

看 works/ 下实际目录名。`new` 生成的目录是「日期-slug」，例如 2026-12-14-my-first-piece。命令里可以只写 slug，脚本会按后缀匹配。

如果匹配到多个，写完整目录名。

## check 不通过

先看哪一项是 ✗。最常见的四个：

1. **还有 TODO**：模板里的 TODO 是给作者填的，填完要删掉整行。
2. **brief 少于 150 字**：不是字数越多越好，是五格都要有内容。
3. **没有「反差」/「事实」/「来源」**：检查模板里的对应小节标题有没有被改掉。
4. **draft 少于 1000 字**：先写完，不要边写边删；短图文可以改阈值，但不要在初稿阶段改。

## next 被拒绝

当前站的产物还有 TODO。填完、删掉 TODO 再 next；确实要跳过加 --force，但跳过之后 check 仍会失败。

## Python 版本

需要 Python 3.8+。检查：

    python3 --version

只用标准库，不需要 pip install。

## 中文 slug

CLI 会把中文转成连字符，可能得到 untitled。建议用英文 slug：

    python3 bin/qizhan new ai-writing-notes

标题可以后填；目录名用英文更稳。

## 模板里的 {{DATE}} 没替换

只有用 CLI 创建的文件才会替换。手动复制模板时，自己把 {{DATE}}、{{SLUG}}、{{TITLE}} 改成实际值，并删掉 {{ 占位检查会失败。

## 我不小心覆盖了 draft-v1

draft-v1 是初稿，理论上不该改。如果已经覆盖，用 git 恢复：

    git checkout -- works/2026-12-14-my-piece/draft-v1.md

没有 git 就认了；下次先复制一份 draft-v1 再改。

## 在纯聊天里用不了 CLI

正常。把 WORKFLOW.md、standards/card.md 和当前站的模板贴进对话，让 agent 按模板提问；文件由你保存。agent 不应该假装能读写本地文件。

## 链接打不开

开源版文档之间的链接都是相对路径；如果你只下载了单个文件，链接会失效。下载整个仓库，或用 GitHub 网页阅读。
