# miints-zh-guide

> 自用的规范，按我自己的需要整理，没有针对特定的模型、工具或场景做优化。内容随时会改，不保证兼容旧版本。

供编程 agent 使用的中文书面语规范。安装后，Claude Code、Codex 等工具在写中文界面文字、提交说明、文档和报告之前，会先读这份规范再动笔。

用来解决以下问题：

- 按钮、报错和通知写得像聊天，或者像公告。
- 提交说明和文档里出现口语、比喻和自造的词。
- 报告先讲背景、后讲结论，没有验证过的内容写成已经完成。

日常对话、学术论文、文学创作和广告不在范围内。

以下是 Claude Sonnet 按本规范写出的结果，没有修改。

界面提示：

| 口头说法 | 结果 |
|---|---|
| 导入的时候文件太大要提示一下，最多 20 兆，让他压一压再传 | 无法导入文件。文件超过 20 MB，请压缩后重新导入。 |
| 清空回收站以后给个撤销，就 5 分钟内有效 | 回收站已清空，5 分钟内可以撤销 |

提交说明：

> 搜索框以前每敲一个字就请求一次后端，手快的话一秒七八次，后端顶不住老是 429。现在改成停下来 300 毫秒再请求。300 是试出来的，200 的时候还是偶尔会 429，500 就感觉卡了。

```text
fix: 搜索框改为停止输入 300 毫秒后再请求后端

原来搜索框每输入一个字符就请求一次后端，输入快时每秒请求七八次，
后端处理不过来，经常返回 429。

现在停止输入 300 毫秒后再发送请求。间隔经试验确定：设为 200 毫秒时
仍偶尔返回 429，设为 500 毫秒时能感觉到卡顿。
```

任务回报：

> 那个导出乱码的我改完了，是编码没指定，改成 UTF-8 带 BOM 了，我自己电脑上 Excel 打开是好的，WPS 没试，线上还没发。

```markdown
**状态：待验证**（本地验证通过，尚未发布到线上）

- **问题和原因**：导出的内容出现乱码，原因是导出时没有指定编码。
- **修改**：导出编码指定为 UTF-8（带 BOM）。
- **验证**：在我的电脑上用 Excel 打开导出文件，内容显示正常。
- **未验证**：用 WPS 打开的显示效果。
- **未完成**：尚未发布到线上，线上导出的乱码问题仍然存在。
```

## 包含的内容

仓库名是 `miints-zh-guide`，skill 的名称是 `chinese-writing-guide`，位于 [skills/chinese-writing-guide](skills/chinese-writing-guide)。

| 文件 | 内容 |
|---|---|
| [SKILL.md](skills/chinese-writing-guide/SKILL.md) | 入口和共同规则：选择文件、统一名称、口语与书面语对照、核对事实、统一格式 |
| [references/ui.md](skills/chinese-writing-guide/references/ui.md) | 软件和网站界面：按钮、报错、空状态、通知和短信、数据看板、登录和付费、AI 功能、命令行 |
| [references/docs.md](skills/chinese-writing-guide/references/docs.md) | 软件工程：提交说明、PR、代码审查意见、issue、更新日志、API 文档、设计文档、注释、日志、规则文件等 |
| [references/readme-guide.md](skills/chinese-writing-guide/references/readme-guide.md) | README：开头、内容和顺序、功能和安装的写法、中英文两份的放法，附一份完整的示例 |
| [references/reports.md](skills/chinese-writing-guide/references/reports.md) | 汇报和报告：任务回报、周报、调研、选型、数据分析、故障复盘、会议纪要等 16 种 |
| [references/terms.md](skills/chinese-writing-guide/references/terms.md) | 规范字形、容易混用的动词、状态词、固定用语、各平台的叫法 |
| [references/format.md](skills/chinese-writing-guide/references/format.md) | 标点、空格、数字、日期、长度上限、快捷键、变量、无障碍名称 |
| [references/legal-cn.md](skills/chinese-writing-guide/references/legal-cn.md) | 中国大陆对 AI 生成标识、自动续费、个人信息、广告和短信的要求 |
| [references/sources.md](skills/chinese-writing-guide/references/sources.md) | 规则的来源，以及各家写法冲突时的取舍 |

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
- **修改已有的文字**：例如“用 chinese-writing-guide 检查设置页的文案，列出需要修改的地方”。
- **项目有自己的规定**：项目已有的术语表、文案规范和提交格式优先于本规范。写在项目的 `AGENTS.md` 里，不需要修改 skill。
- **英文界面**：本规范只管中文。英文界面文字可以使用 [better-writing](https://github.com/jakubkrehel/skills/tree/main/skills/better-writing)，两份可以同时安装。

### 没有自动读取时

有些工具不会主动查看 skill。在全局或项目的 `CLAUDE.md`、`AGENTS.md` 里加入以下内容，并把路径改为实际的安装位置：

```markdown
写中文界面文字，或者写给别人和 agent 看的中文内容（提交说明、PR、文档、报告、任务说明、代码注释等）之前，先读 `chinese-writing-guide`，任务没有提到文字要求也要读。日常对话不用它。技能列表里没有时，直接读 `~/.claude/skills/chinese-writing-guide/SKILL.md`。
```

## 规则的来源

规则参考了 140 多份公开资料，归纳后重新编写，包括国家标准、法规，以及 Ant Design、华为、微软、苹果、OpenHarmony、PingCAP、Google 等公开的规范。主要来源、许可和取舍见 [sources.md](skills/chinese-writing-guide/references/sources.md)，没有公开规范、由本规范自定的内容也在其中列出。

## 已知的限制

- 自动读取只在 Claude Code 和 Codex 上实测过，其他工具没有测试。
- 中国大陆的法定要求只整理了与界面文字有关的条款，按 2026-12-24 的现行文本核对，不是法律意见。发布产品前请查阅现行条文。
- 一次任务通常读取两个文件，约 1 万至 1.4 万字，会占用相应的上下文。

## 参与贡献

遇到不通顺或不准确的写法，请提交 issue，附上原句、使用的场合和你认为更合适的写法。修改规则的 PR 请写明依据：公开规范的链接，或者按原规则写出来的错误结果。

## 许可证

[MIT](LICENSE)
