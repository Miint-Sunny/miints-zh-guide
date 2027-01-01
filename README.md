# miints-zh-guide

> 自用的规范，按我自己的需要整理，没有针对特定的模型、工具或场景做优化。内容随时会改，不保证兼容旧版本。

供 AI agent 使用的中文书面语规范，包括软件开发和日常工作两类。安装后，Claude Code、Codex 等工具在写中文界面文字、提交说明、文档、邮件和报告之前，会先读这份规范再动笔。

用来解决以下问题：

- 按钮、报错和通知写得像聊天，或者像公告。
- 提交说明和文档里出现口语、比喻和自造的词。
- 报告先讲背景、后讲结论，没有验证过的内容写成已经完成。
- 代写的邮件和通知里，自行增加用户没有提到的期限和承诺。
- 修改已有的文字时，把没有问题的原文也改掉，或者丢失原文里的条件。

日常对话、学术论文、文学创作、广告和合同条款不在范围内。

以下是 Claude Sonnet 按本规范写出的结果，没有修改。

界面提示，第二条换行后的“撤销”是按钮：

| 口头说法 | 结果 |
|---|---|
| 导入的时候文件太大要提示一下，最多 20 兆，让他压一压再传 | 无法导入文件。文件超过 20 MB，请压缩后重新导入。 |
| 清空回收站以后给个撤销，就 5 分钟内有效 | 回收站已清空，5 分钟内可以撤销<br>撤销 |

检查购物网站里已有的文字，需要改的才改。“确定要删除吗？”是删除收货地址时的确认框标题：

| 原文 | 新文字 | 理由 |
|---|---|---|
| 暂无订单 | 暂无订单（保留） | 写明了具体对象，符合空状态的写法。 |
| 你的帐号被冻结啦，快去找客服吧！ | 账号已被冻结，请联系客服 | “帐号”是错别字；“啦”“吧”和感叹号太口语；“快去找客服”改为“请联系客服”；“你的”可以省略。 |
| 已复制链接 | 已复制链接（保留） | 写明了动作和对象，含义清楚。 |
| 确定要删除吗？ | 删除收货地址？ | 原标题没有写删除什么。确认框标题应写明动作和对象。按钮“确定”建议同时改为“删除”，“取消”保留。 |
| 上传失败，文件不能超过上限 50MB | 无法上传文件。文件超过 50 MB 的上限，请压缩后重新上传。 | “不能超过上限”语义重复；原文没有写下一步怎么做；数字与单位之间应加空格。 |
| 正在同步，请稍候… | 正在同步，请稍候…（保留） | 写明了当前状态和用户需要做的事，表达通顺。 |

提交说明：

> 搜索框以前每敲一个字就请求一次后端，手快的话一秒七八次，后端顶不住老是 429。现在改成停下来 300 毫秒再请求。300 是试出来的，200 的时候还是偶尔会 429，500 就感觉卡了。

```text
fix: 搜索框改为停止输入 300 毫秒后再请求后端

原来搜索框每输入一个字符就请求一次后端，输入快时每秒可达七八次，后端无法承受，经常返回 429。

现在改为停止输入 300 毫秒后再发送请求。300 毫秒是试验得出的值：200 毫秒时仍偶尔返回 429，500 毫秒时感觉卡顿。
```

任务回报：

> 那个导出乱码的我改完了，是编码没指定，改成 UTF-8 带 BOM 了，我自己电脑上 Excel 打开是好的，WPS 没试，线上还没发。

```text
导出乱码的问题已修改，在我的电脑上用 Excel 打开导出的文件，显示正常。WPS 未验证。修改还没有发布，线上目前仍是修改前的版本。

原因是导出时没有指定编码，现在改为 UTF-8 带 BOM。
```

全员群里的通知：

> 1 月 15 号晚上八点到第二天早上六点整栋楼停电检修，大家下班前把电脑关了，冰箱里的东西也拿走，机房有备用电源不受影响，有问题找行政小李。

```text
停电通知：1月15日 20:00 至 1月16日 06:00 整栋楼停电检修

请大家在1月15日下班前关闭电脑，并取走放在冰箱里的物品。

机房有备用电源，不受本次停电影响。

如有问题，请找行政小李。
```

## 包含的内容

仓库名是 `miints-zh-guide`，skill 的名称是 `chinese-writing-guide`，位于 [skills/chinese-writing-guide](skills/chinese-writing-guide)。

| 类别 | 文件 | 内容 |
|---|---|---|
| 入口 | [SKILL.md](skills/chinese-writing-guide/SKILL.md) | 哪些内容要用、打开哪一份，以及两类都适用的写法和检查 |
| 开发 | [references/ui.md](skills/chinese-writing-guide/references/ui.md) | 软件和网站界面：修改已有的文字、按钮、报错、空状态、通知和短信、数据界面、登录和付费、AI 功能、命令行 |
| 开发 | [references/docs.md](skills/chinese-writing-guide/references/docs.md) | 软件工程：提交说明、PR、代码审查意见、issue、更新日志、API 文档、需求和设计、运维手册、注释、日志、规则文件等 |
| 开发 | [references/readme-guide.md](skills/chinese-writing-guide/references/readme-guide.md) | README：开头、内容和顺序、功能和安装的写法、中英文两份的放法，附一份完整的示例 |
| 开发 | [references/terms.md](skills/chinese-writing-guide/references/terms.md) | 规范字形、容易混用的动词、状态词、固定用语、各平台的叫法 |
| 开发 | [references/legal-cn.md](skills/chinese-writing-guide/references/legal-cn.md) | 中国大陆对 AI 生成标识、自动续费、个人信息、广告、短信和备案号的要求 |
| 日常工作 | [references/work.md](skills/chinese-writing-guide/references/work.md) | 邮件、群消息、通知、申请、方案、述职和自评、制度、操作步骤、知识库、客户函件 |
| 日常工作 | [references/slides-tables.md](skills/chinese-writing-guide/references/slides-tables.md) | 演示稿、表格、图表、电子表格和会议材料 |
| 日常工作 | [references/review.md](skills/chinese-writing-guide/references/review.md) | 修改意见、逐条回复、修订稿、精简长文、反馈问题 |
| 两类共用 | [references/reports.md](skills/chinese-writing-guide/references/reports.md) | 汇报和报告：任务回报、周报、调研、选型、数据分析、故障复盘、会议纪要等 16 种 |
| 两类共用 | [references/format.md](skills/chinese-writing-guide/references/format.md) | 标点、空格、数字、日期，默认写法和例外，以及聊天、邮件、Word 等位置各用什么格式 |
| 维护 | [references/sources.md](skills/chinese-writing-guide/references/sources.md) | 规则的来源，以及各家写法冲突时的取舍 |

agent 先读 `SKILL.md`，再按要写的内容打开对应的文件，不会一次读完全部内容。

## 安装

前提条件：Git，以及支持 [Agent Skills](https://agentskills.io/specification) 的工具。

1. 下载仓库：

   ```bash
   git clone https://github.com/Miint-Sunny/miints-zh-guide.git
   ```

2. 把 `chinese-writing-guide` 目录复制到工具的 skill 目录。Claude Code 的目录是 `~/.claude/skills/`：

   ```bash
   mkdir -p ~/.claude/skills
   cp -R miints-zh-guide/skills/chinese-writing-guide ~/.claude/skills/
   ```

   Codex 的目录是 `~/.codex/skills/`，其他工具的目录见各自的文档。

3. 新开一个会话，让它写一条中文提交说明。如果它在动笔前读取了 `chinese-writing-guide`，表示安装成功。

更新时先删除 skill 目录里旧的 `chinese-writing-guide`，在仓库里运行 `git pull`，再重新复制。

## 使用方法

- **写新内容**：照常布置任务，不需要提到规范的名称。
- **修改已有的文字**：例如“用 chinese-writing-guide 检查设置页的文案，列出需要修改的地方”。规范要求保留没有问题的原文，改动多处时附对照表，供你核对。
- **项目有自己的规定**：项目已有的术语表、文案规范和提交格式优先于本规范。写在项目的 `AGENTS.md` 里，不需要修改 skill。
- **英文界面**：本规范只管中文。英文界面文字可以使用 [better-writing](https://github.com/jakubkrehel/skills/tree/main/skills/better-writing)，两份可以同时安装。

### 没有自动读取时

有些工具不会主动查看 skill。Codex 0.180.0 的 skill 列表默认只显示名称，看不到说明，也建议按本节设置。在全局或项目的 `CLAUDE.md`、`AGENTS.md` 里加入以下内容，并把路径改为实际的安装位置：

```markdown
写中文界面文字，或者写给别人和 agent 看的中文内容（提交说明、PR、文档、报告、任务说明、代码注释，以及替我写的邮件、消息、通知等）之前，先读 `chinese-writing-guide`，任务没有提到文字要求也要读。和我的日常对话不用它。技能列表里没有时，直接读 `~/.claude/skills/chinese-writing-guide/SKILL.md`。
```

## 规则的来源

规则参考了一百多份公开资料，归纳后重新编写，包括国家标准、法规，以及 Ant Design、华为、微软、苹果、OpenHarmony、PingCAP、Google、GitLab 等公开的规范和手册。主要来源、许可和取舍见 [sources.md](skills/chinese-writing-guide/references/sources.md)，没有公开规范、由本规范自定的内容也在其中列出。

## 已知的限制

- 自动读取只在 Claude Code、Codex 和 Antigravity 上实测过，后两个加了“没有自动读取时”一节的规则。其他工具没有测试。
- 一次修改很多条已有的文字时，agent 仍可能改动没有问题的原文。用 80 条界面文字测试 Codex，其中 40 条没有问题，两次都只保留了 25 条。请对照原文逐条核对。
- 中国大陆的法定要求只整理了与界面文字有关的条款，按 2026-12-24 的现行文本核对，不是法律意见。发布产品前请查阅现行条文。
- 一次任务通常读取两个文件，共约 8 千至 1.6 万字，会占用相应的上下文。

## 参与贡献

遇到不通顺或不准确的写法，请提交 issue，附上原句、使用的场合和你认为更合适的写法。修改规则的 PR 请写明依据：公开规范的链接，或者按原规则写出来的错误结果。

## 许可证

[MIT](LICENSE)
