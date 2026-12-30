# 共笔 CoWrite

一套用中文讨论选题、写文章和改稿的 AI 写作指引。适用于 ChatGPT 网页版、DeepSeek Harness（DSH）和 Codex。

> 我有个困惑。听老师讲题，每一步我都懂，轮到自己做，却连第一步都想不到。这里有什么值得写的？先和我聊，别急着写正文。

共笔可以陪你分辨这两种“懂”有什么差别，回到某一道题，看看究竟在哪里卡住了。你也可以直接给它材料，让它写一篇初稿，或请它以初读者的眼光挑出最让人困惑的一段。

## 开始使用

[下载全部文件](https://github.com/GOD-123-del/cowrite/archive/refs/heads/main.zip)并解压，按你使用的平台选一种方式。无需单独安装依赖或运行脚本。

### ChatGPT 网页版

- **项目方式**　在侧栏新建项目，在项目设置中粘贴[项目指令](ChatGPT/项目指令.txt)全文，把[共笔写作手册](ChatGPT/共笔写作手册.txt)上传为项目资料。以后在该项目里直接提要求。
- **插件方式**　如果账号有「插件 → 添加 ZIP 文件」入口，导入下载目录中的 `ChatGPT/CoWrite-Plugin.zip`，保留这个内层 ZIP 的原样。新对话中输入 `@` 选择「共笔 CoWrite」。如果没有该入口，可以使用上面的项目方式。

### DeepSeek Harness 和 Codex

把解压后的 **[cowrite](cowrite/) 子文件夹** 整个复制到个人技能目录。若目录不存在可以新建。已有同名技能时先备份自己的配置。

| 平台 | 复制后入口文件的位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\cowrite\SKILL.md` |
| macOS / Linux | `~/.agents/skills/cowrite/SKILL.md` |

在 DSH 本地会话里输入 `/cowrite`，在 Codex CLI 或 IDE 扩展中输入 `$cowrite`，空一格后写要求。没有显示时，检查目录是否多套了一层，再开一个新会话。

## 怎么和共笔合作

- **找素材**　“我手里只有这几段零散的笔记。哪一处你还想听我往下说？为什么？”
- **讲清楚原理**　“写给高中生看。读者算完这个数，究竟能解释什么现象？把缺的那步写清楚。”
- **独立审稿**　“请把第一节和结尾放在一起读。我的判断标准变了吗？先指出原句，不用改稿。”

想保留自己的口吻，可以给一段自己满意的文字。使用本地技能时，也可以在安装后的 `profiles/author.md` 中记录偏好。私人样稿和偏好请保存在自己的设备上。

## 写作材料

[共同构思](cowrite/references/dialogue.md) · [文风与节奏](cowrite/references/style.md) · [随笔与杂文](cowrite/references/prose.md) · [独立审稿](cowrite/references/review.md)

[随笔细读](cowrite/examples/essays.md) · [杂文细读](cowrite/examples/zawen.md) · [科普细读](cowrite/examples/science.md)

细读材料提供编者的阅读分析、作品出处和用于评论的短引文。引用作品的权利归相应权利人所有。请通过各篇所附链接阅读原文。

## 平台说明

[ChatGPT 项目](https://help.openai.com/en/articles/10169521) · [ChatGPT 插件](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [DSH 技能目录](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/skill-filesystem/README.zh.md) · [Codex 技能](https://learn.chatgpt.com/docs/build-skills)
