# 来源与取舍

规则由下列公开规范归纳后重写，不是原文摘录。收集日期：界面部分 2026-12-23，软件工程、汇报和报告以及界面补充部分 2026-12-24，日常工作部分 2026-12-30。2026-12-25 用本规范 1.0.0 逐条检查了几个实际产品的中文，约 1.1 万条，把规则没有写到的情况补充进来。

## 没有公开规范、由本规范自定的内容

以下内容没有找到专门的公开规范，或者只有社区经验。规则由相近的内容推出，可以按实际需要调整：

- **界面**：登录失败不透露哪一项有误，撤销时限的写法，命令行中文提示的标点，促销通知的用语。2026-12-25 增加：同时给用户和模型看的文字，结果不确定时的写法，插件和扩展的介绍。2026-12-30 增加：修改已有文字时怎样判断要不要改，提问和确认的区别。
- **软件工程**：需求文档和需求类 issue 的结构，变更记录、升级指南、配置说明和测试用例，给 agent 的任务说明和工具说明。设计文档的结构参考了 RFC 模板。
- **README**：没有查到专门规定中文 README 写法的官方规范。规则依据通用的 README 指南，并参考了 23 个知名项目的中文 README（2026-12-25 调查）。应用、插件和内部项目的侧重，以及翻译腔的改写，由本规范自定。
- **汇报和报告**：任务回报、评测报告、给客户的一般说明、在对话里交付的总结。周报、月报、进度汇报、请求决定和项目总结只有社区经验；交接参考了 Google SRE 的事件交接要求。
- **日常办公**：中文的工作邮件、群消息、内部通知、述职、转正总结和称呼，没有查到权威规范。规则参考了 GitLab 的团队手册和个人经验，其余由本规范归纳，只作默认写法。
- **演示稿和会议**：没有查到中文的公开规范。演示稿参考了微软和 Duarte 的说明，会议参考了 GitLab 的手册。标题写结论的做法有对照研究，本次只读到摘要。
- **精简和反馈问题**：精简后逐项核对、写明希望对方确认什么，没有查到公开依据。这两项和评测部分的几条，参考了一份私人分享的工作写作规范，只借用方法。
- **默认和例外、按显示的位置选格式**：场景的划分由本规范归纳。飞书和企业微信的支持范围按官方文档，没有逐个平台实测。
- **第一人称**：PingCAP 不推荐用“我”，Google 的代码审查示例和社区的周报写法使用“我”。本规范允许在报告、PR 和审查意见里用“我”，说明是谁的判断。

GB/T 8567、9385、9386、38634.3 等软件文档国家标准没有取得正文，本规范没有引用。

## 界面文字：各家冲突时的取舍

| 事项 | 各家写法 | 本规范 | 理由 |
|---|---|---|---|
| 语体 | Semi 主张像真人说话；京东主张介于书面语和口语之间；华为、有赞、Arco 要求避免口语化 | 书面、客观，同时避免公文腔 | 报错、设置和操作说明需要准确，口语容易含糊 |
| 称呼 | Ant、Semi、有赞、钉钉、Arco、微软、苹果用“你”；华为、WordPress 用“您” | 优先省略，必要时用“你”，产品统一用“您”的跟随产品 | 多数一致 |
| 冒号、问号、括号 | 微软的软件界面用半角；国家标准和多数规范用全角 | 全角，访问键括号除外 | 符合国家标准和多数产品 |
| 省略号 | 国家标准用“……”；微软多用三个点；华为的规则写“半角三点”，例子用“…”；Ant、Arco、苹果用“…” | 界面用单个“…”，文档用“……” | 界面空间有限，且 Ant、Arco、苹果一致；文档按国家标准 |
| 引号 | 国家标准用“ ”；WordPress 用「」 | “ ” | 符合国家标准 |
| 中英文间空格 | 多数规范要求加；有赞的短文本、OpenHarmony 的 README 模板不加 | 加 | 多数一致 |
| 进行中 | 微软用“正在…”；部分产品用“…中” | 句子用“正在…”，短状态标签用“…中” | 按元素区分，不混用 |
| 报错开头 | 微软用“无法…”；国内产品常用“…失败” | 优先“无法…”，状态词可用“失败” | 说明具体，适用范围广 |
| 空状态 | “暂无…”“没有…”“还没有…”都有使用 | “暂无…”；已经统一用其他写法的产品，沿用原有写法 | 符合书面语；同一产品内一致更重要 |
| 大模型的用量单位 | “token”“Token”“词元”都有使用 | 界面和一般的文字写 token，公告和特别正式的文字写“词元” | 按读者和场合区分 |
| 确认框标题 | 华为用“是否删除…？”；Semi、Arco 用动作加对象 | 动作＋对象＋？ | 更短，能与按钮对应 |
| 功能开关 | Semi 用“启用、停用”；部分产品用“开启、关闭” | 启用、停用 | 与打开、关闭窗口区分 |
| 错误码 | Ant 允许在异常页展示；多数规范不展示 | 放进“详细信息”，命令行写在末尾 | 不影响阅读，也便于排查 |
| 数值范围 | 有赞省略前一个单位；国家标准允许省略不会误解的单位，但百分号、万、亿不省略 | 百分号、万、亿不省略 | 符合国家标准，避免歧义 |
| 注销 | 法规写“注销账号”；苹果写“删除账户” | 注销账号 | 与法规一致 |

## 软件工程：各家冲突时的取舍

| 事项 | 各家写法 | 本规范 | 理由 |
|---|---|---|---|
| 提交标题的格式 | 约定式提交用 `类型: 描述`；PingCAP 用 `子系统: 改动`；tech-prose、Google 不要求 | 沿用仓库已有的格式 | 避免同一仓库出现两种写法 |
| 更新日志 | 约定式提交主张由提交自动生成；Keep a Changelog 反对直接用提交记录 | 单独写，不直接使用提交记录 | 读者不一定了解代码 |
| 审查意见的标签 | Conventional Comments 用 `issue (blocking):` 等英文标签；Google 用“小问题”“可选” | 必须修改、建议修改、仅供参考 | 中文读者能直接看懂是否影响合入 |
| 日志的语言 | OpenHarmony 要求英文；阿里巴巴手册未规定 | 沿用项目已有的写法 | 取决于检索和告警工具 |
| 注释的署名和日期 | 阿里巴巴手册要求写，其他来源没有规定 | 沿用项目的写法，没有规定的不写 | 提交记录里已有，并且更准确 |
| 注释标点 | zh-dev-writing 建议半角；tech-prose 用全角 | 默认全角；文件里已有注释统一用半角的，沿用半角 | 与正文一致 |
| 句长 | 阮一峰：分句 20 字以内、最长 40 字，整句不超过 100 字；OpenHarmony：整句不超过 50 字；PingCAP：整句不超过 100 字 | 分句尽量 20 字、最长 40 字，整句一般不超过 60 字 | 避免过长，也不把因果拆成零散的短句 |
| README 的默认语言 | standard-readme 把 `README.md` 留给英文；Gitee 的模板默认写中文，英文放在 `README.en.md` | 按主要读者选择，已有命名的沿用 | 23 份中文 README 里，10 份是默认页，13 份是另外的文件，没有统一的惯例 |
| README 的长度 | GitHub 建议只放开始使用和参与开发的内容；Make a README 认为宁长勿短；standard-readme 要求超过 100 行加目录 | 首页只放必要内容，长内容放到单独的文档，不要求手写目录 | GitHub 会自动生成目录 |
| README 的表情符号 | 23 份中文 README 里，12 份的标题使用，11 份不使用 | 不用来装饰；修改已有的 README 时不单独调整 | 不增加信息，读屏软件还会逐个读出 |
| 决策记录的标题 | Nygard 用短名词短语；MADR 概括问题和方案 | 简短，能看出决定的内容 | 便于在列表中查找 |

## 汇报和报告：各家冲突时的取舍

| 事项 | 各家写法 | 本规范 | 理由 |
|---|---|---|---|
| 语气 | PingCAP 主张对话式；统计局主张通俗平实；审计指南接近公文 | 书面语，把判断和因果讲清楚，不刻意生动 | 口语容易含糊，公文腔难读 |
| 结论的位置 | GB/T 7713.3 把结论放在主体之后；多数经验要求结论先行 | 第一段写结论 | 读者最先需要结论；较长的报告用摘要兼顾两者 |
| 标题 | 统计局、tech-prose 直接写结论；研究和审计报告用名称 | 只有一个主要结论的写判断，其他写对象和类型 | 多项结论难以用一句话概括，归档后也需要按名称查找 |
| 复盘是否定责 | Google SRE 不指责个人和团队；阿里云包含定级和定责 | 正文不指责个人和团队 | 避免当事人隐瞒信息；定责按组织自己的制度 |
| 模糊的说法 | 统计局要求少用“可能、大概”；审计指南要求不用“几个、少数、大量” | 有依据的保留，没有依据的改为数字；没有统计过的，写没有统计 | 删去限定词会把推测写成事实 |
| 周报的版式和长度 | 有的只用段落，有的用列表；从一屏到 1000 字不等 | 一屏以内，因果用句子，并列用列表 | 便于快速阅读 |

## 日常工作：各家冲突时的取舍

| 事项 | 各家写法 | 本规范 | 理由 |
|---|---|---|---|
| 表头里的单位 | CY/T 170 写“名称/单位”；英国政府分析部门写在列名后的括号里 | 写在括号里 | 与界面表单标签的写法一致。正式出版物照标准 |
| 表格标题 | 英国统计部门写结论；CY/T 170 写主题 | 汇报写结论，正式出版物写主题 | 读者和用途不同 |
| 没有数据的单元格 | CY/T 170 允许留空或写“—”；英国政府分析部门要求说明原因 | 写 `--` 或说明原因，不留空 | 避免被当作零 |
| 坏消息的顺序 | 写作教材主张先铺垫；多数经验主张结论先行 | 内部直接写结论，对外可以先说明来意 | 内部需要尽快处理，对外还要顾及关系 |
| 常见问题 | 英国政府数字服务不主张使用问答体；客服和培训中常用 | 默认并入正文 | 读得更快，也不与正文重复 |

## 来源

界面：

| 来源 | 链接 | 许可 |
|---|---|---|
| Ant Design 设计规范 | https://ant.design/docs/spec/copywriting-cn | MIT |
| Ant Design X（AI 界面） | https://github.com/ant-design/x/tree/main/packages/x/docs/spec | MIT |
| Semi Design 内容指南 | https://semi.design/zh-CN/experience/content-guidelines | MIT |
| Arco Design 样式指南和组件规范 | https://github.com/arco-design/arco-design/tree/main/site/docs_spec | MIT |
| TDesign 组件设计文档 | https://github.com/Tencent/tdesign-common/tree/develop/docs/web/design | MIT |
| 有赞 Zan Design 内容策略 | https://design.youzan.com/strategy/principle.html | 未标明 |
| 京东用户体验文案 | https://www.uisdc.com/copywriting-design-2 | 未标明 |
| 华为 HarmonyOS 界面用语 | https://developer.huawei.com/consumer/cn/doc/doccenter-ux-design/design-ui-language-0000001795698453 | 未标明 |
| 微信小程序设计指南 | https://developers.weixin.qq.com/miniprogram/design/ | 版权归腾讯 |
| 支付宝小程序设计指南 | https://opendocs.alipay.com/mini/00murg.md | 未标明 |
| 抖音小程序设计规范 | https://developer.open-douyin.com/docs/resource/zh-CN/mini-app/design/design-specification/visual-specification/Common-Control | 未标明 |
| 百度智能小程序设计指南 | https://smartprogram.baidu.com/opensourcedocs/design/foundation/writing/ | 署名-禁止演绎 |
| 钉钉产品设计规范 | https://open.dingtalk.com/document/services/product-design-specification.md | 未标明 |
| 飞书设计规范 | https://open.feishu.cn/document/design-specification/component---data-entry/button/button-overview | 未标明 |
| 微软简体中文本地化风格指南 | https://learn.microsoft.com/en-us/globalization/reference/microsoft-style-guides | 版权归微软 |
| Windows 应用写作风格 | https://learn.microsoft.com/zh-cn/windows/apps/design/style/writing-style | 版权归微软 |
| 苹果人机界面指南（简体中文） | https://developer.apple.com/cn/design/human-interface-guidelines/writing | 版权归苹果 |
| WordPress 简体中文翻译规范 | https://cn.wordpress.org/team/handbook/translation-style-guide/ | 未标明 |
| 命令行界面指南（clig 中文版） | https://clig.onev.dev/ | CC BY-SA 4.0 |
| 阿里云短信模板规范 | https://help.aliyun.com/zh/sms/user-guide/verification-code-template-specifications | 版权归阿里云 |
| Google 搜索：标题链接、页面描述 | https://developers.google.com/search/docs/appearance/title-link?hl=zh-cn | CC BY 4.0 |
| 国家统计局：百分数与百分点 | https://www.stats.gov.cn/zs/tjws/tjbk/202301/t20230101_1912934.html | 版权归发布方 |
| WCAG 2.1 简体中文授权翻译 | https://www.w3.org/Translations/WCAG21-zh/ | W3C |
| 理解 WCAG 2.2：名称包含可见的标签文字 | https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html | W3C |
| 中文文案排版指北 | https://github.com/sparanoid/chinese-copywriting-guidelines | MIT |
| W3C 中文排版需求 | https://www.w3.org/TR/clreq/ | W3C |
| GB/T 15834—2011 标点符号用法 | https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7FE25D3A7E05397BE0A0AB82A | 版权归标准发布方 |
| GB/T 15835—2011 出版物上数字用法（按报批稿核对） | https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7DA87D3A7E05397BE0A0AB82A | 版权归标准发布方 |

法定要求（对应 [legal-cn.md](legal-cn.md)，按 2026-12-24 能够查到的现行文本核对）：

| 规定 | 施行日期 | 链接 |
|---|---|---|
| 人工智能生成合成内容标识办法 | 2025年9月1日 | https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm |
| GB 45438—2025 人工智能生成合成内容标识方法 | 2025年9月1日 | https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=F32EA2A561F1886CD8D606513512D547 |
| 互联网信息服务深度合成管理规定 | 2023年1月10日 | https://www.cac.gov.cn/2022-12/11/c_1672221949354811.htm |
| 人工智能拟人化互动服务管理暂行办法 | 2026年7月15日 | https://www.cac.gov.cn/2026-04/10/c_1777558395078289.htm |
| 网络交易监督管理办法（2025年修正） | 修正部分2025年5月1日 | https://www.samr.gov.cn/zw/zfxxgk/fdzdgknr/fgs/art/2025/art_4b47c79b8d994a42bba4835997688faa.html |
| 消费者权益保护法实施条例 | 2024年7月1日 | https://www.gov.cn/zhengce/content/202403/content_6940158.htm |
| 互联网平台价格行为规则 | 2026年4月10日 | https://www.gov.cn/gongbao/2026/issue_12606/202603/content_7061753.html |
| 工业和信息化部关于进一步提升移动互联网应用服务能力的通知 | 2023年2月印发 | https://www.gov.cn/zhengce/zhengceku/2023-03/02/content_5744106.htm |
| 个人信息保护法 | 2021年11月1日 | https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm |
| App违法违规收集使用个人信息行为认定方法 | 2019年11月印发 | https://www.cac.gov.cn/2019-12/27/c_1578986455686625.htm |
| 电信和互联网用户个人信息保护规定 | 2013年9月1日 | https://www.cac.gov.cn/2012-07/29/c_133142088.htm |
| 互联网弹窗信息推送服务管理规定 | 2022年9月30日 | https://www.gov.cn/zhengce/zhengceku/2022-09/09/content_5709179.htm |
| 互联网广告管理办法 | 2023年5月1日 | https://www.samr.gov.cn/zw/zfxxgk/fdzdgknr/fgs/art/2023/art_d93a579afd45413e8576e4623fab348f.html |
| 广告法（2021年修正，地方市场监管局刊载） | 2015年9月1日 | https://amr.sz.gov.cn/xxgk/zcwj/scjgfg/gggl/jlglfl/content/post_12438601.html |
| 通信短信息服务管理规定 | 2026年5月1日 | https://www.gov.cn/gongbao/2026/issue_12766/202605/content_7070600.html |
| 非经营性互联网信息服务备案管理办法（2024年修订） | 2005年3月20日 | https://www.miit.gov.cn/gyhxxhb/jgsj/cyzcyfgs/bmgz/xxtxl/art/2024/art_84a0cfa0ebd049bbbe751dca9a008e56.html |
| 工业和信息化部关于开展移动互联网应用程序备案工作的通知 | 2023年印发 | https://www.gov.cn/zhengce/zhengceku/202308/content_6897341.htm |
| 互联网信息服务算法推荐管理规定 | 2022年3月1日 | https://www.cac.gov.cn/2022-01/04/c_1642894606364259.htm |

软件工程：

| 来源 | 链接 | 许可 |
|---|---|---|
| 中文技术文档的写作规范（阮一峰） | https://github.com/ruanyf/document-style-guide | 公共领域 |
| OpenHarmony 写作风格指南和文档模板 | https://github.com/openharmony/docs/tree/master/zh-cn/contribute | CC BY 4.0 |
| openEuler 文档写作规范 | https://docs.openeuler.org/zh/docs/common/contribute/documentation_writing_specifications.html | 未确认 |
| 阿里巴巴 Java 开发手册：注释、日志 | https://github.com/alibaba/p3c/tree/master/p3c-gitbook | Apache-2.0 |
| PingCAP 提交、注释和发布说明规范 | https://github.com/pingcap/community/tree/master/contributors | Apache-2.0 |
| PingCAP 中文技术文档风格指南 | https://github.com/pingcap/docs-cn/blob/master/resources/pingcap-style-guide-zh.pdf | 未标明 |
| Kubernetes 中文文档样式指南 | https://github.com/kubernetes/website/blob/main/content/zh-cn/docs/contribute/style/style-guide.md | CC BY 4.0 |
| GitHub 文档：PR、README、安全公告 | https://docs.github.com/zh | CC BY 4.0 |
| Google 工程实践中文翻译 | https://github.com/xindoo/eng-practices-cn | CC BY 3.0 |
| Google 开发者文档风格指南、错误信息课程 | https://developers.google.com/style | CC BY 4.0 |
| Mozilla 缺陷报告指南 | https://bugzilla.mozilla.org/page.cgi?id=bug-writing.html | 未确认 |
| Conventional Comments | https://conventionalcomments.org/ | CC BY 3.0 |
| Keep a Changelog 1.1.0 简体中文版 | https://keepachangelog.com/zh-CN/1.1.0/ | MIT |
| 约定式提交 1.0.0、约定式分支 1.1.0 | https://www.conventionalcommits.org/zh-hans/v1.0.0/ | CC BY 3.0、CC BY 4.0 |
| 架构决策记录：Nygard、MADR、AWS | https://github.com/adr/madr | 未确认 |
| Git 官方中文翻译的术语表 | https://github.com/git/git/blob/master/po/zh_CN.po | GPL-2.0 |
| standard-readme（有中文版） | https://github.com/RichardLitt/standard-readme/blob/main/spec.zh-CN.md | MIT |
| Make a README | https://www.makeareadme.com/ | MIT |
| 开源指南：发起开源项目 | https://opensource.guide/zh-hans/starting-a-project/ | CC BY 4.0 |
| Google 风格指南：READMEs | https://github.com/google/styleguide/blob/gh-pages/docguide/READMEs.md | CC BY 3.0 |
| AWS、华为云运维手册实践 | https://support.huaweicloud.com/usermanual-caf/caf_01_0150.html | 版权归发布方 |
| zh-dev-writing、tech-prose | https://github.com/kuoruan/tech-prose | MIT |

汇报和报告：

| 来源 | 链接 | 许可 |
|---|---|---|
| Google SRE：事后总结 | https://sre.google/sre-book/postmortem-culture/ | CC BY-NC-ND 4.0 |
| Google SRE：事件管理与交接 | https://sre.google/sre-book/managing-incidents/ | CC BY-NC-ND 4.0 |
| 阿里云故障复盘规范 | https://help.aliyun.com/zh/well-architected/fault-recovery | 版权归阿里云 |
| Atlassian 事件沟通模板 | https://www.atlassian.com/zh/incident-management/incident-communication/templates | 未标明 |
| GB/T 7713.3—2014 科技报告编写规则 | https://lib.tsinghua.edu.cn/wj/GBT7713_3-2014.pdf | 版权归标准发布方 |
| 内部审计实务指南第 3101 号：审计报告（2020年起代替第 3 号） | https://shjch.sdsmu.edu.cn/_upload/article/files/9f/94/a948786745eb84ead05a7aaf4172/a94dd74d-d6da-4483-8d3e-ca921acea0ea.pdf | 版权归发布方 |
| Google：优秀的数据分析 | https://developers.google.com/machine-learning/guides/good-data-analysis?hl=zh-cn | 未确认 |
| 华为云测试报告编写注意事项 | https://support.huaweicloud.com/bestpractice-testman/cloudtest_14_0006.html | 版权归华为云 |
| AWS 架构决策记录流程 | https://docs.aws.amazon.com/zh_cn/prescriptive-guidance/latest/architectural-decision-records/adr-process.html | 未标明 |
| 湖北省统计局：统计分析报告写作 | http://tjj.hubei.gov.cn/ztzl/wqzl/tjkf/zjtj/201910/t20191025_21171.shtml | 未标明 |
| 周报写作：zhbehx、shenqixiaofu | https://github.com/zhbehx/weekly-report | MIT |
| Humanizer-zh、humanizer-zh-cn | https://github.com/op7418/Humanizer-zh | MIT |

日常工作：

| 来源 | 链接 | 许可 |
|---|---|---|
| 党政机关公文处理工作条例 | https://www.gov.cn/gongbao/content/2013/content_2344541.htm | 官方文件 |
| 劳动合同法第四条 | https://www.gov.cn/gongbao/content/2007/content_711013.htm | 官方文件 |
| 民法典第 472、473、476 条 | https://www.cac.gov.cn/2020-06/01/c_15925617772683192.htm | 官方文件 |
| GitLab 团队手册：沟通、会议 | https://handbook.gitlab.com/handbook/communication/ | 未确认 |
| Google re:Work：目标和关键结果 | https://rework.withgoogle.com/en/guides/set-goals-with-okrs | 未确认 |
| KCS：知识库文章结构 | https://library.serviceinnovation.org/KCS/KCS_v6/KCS_v6_Practices_Guide/030/040/010/020 | 未确认 |
| 英国政府数字服务：为什么不写常见问题 | https://gds.blog.gov.uk/2013/07/25/faqs-why-we-dont-have-them/ | 未确认 |
| CY/T 170—2019 学术出版规范 表格 | https://publishmedia.cbpt.cnki.net/portal/minio/webs/Editor/2021/0111/dhdz/8e27e533-f3f5-4d19-ae50-d4df4d2878ad.pdf | 版权归标准发布方 |
| 英国政府分析部门：电子表格、图表和表格 | https://analysisfunction.civilservice.gov.uk/policy-store/releasing-statistics-in-spreadsheets/ | 未确认 |
| 英国国家统计局：图表文字 | https://service-manual.ons.gov.uk/data-visualisation/guidance/chart-text | 未确认 |
| PLOS：回复审稿意见的十条规则 | https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005730 | 开放获取 |
| HEDS 3.0：人工评测记录表 | https://arxiv.org/html/2412.07940v1 | 未确认 |
| Anthropic：AI agent 的评测 | https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents | 未确认 |
| Simon Tatham：怎样有效地报告缺陷 | https://www.chiark.greenend.org.uk/~sgtatham/bugs.html | OpenContent |
| 飞书卡片：富文本组件 | https://open.feishu.cn/document/feishu-cards/card-json-v2-components/content-components/rich-text.md | 未确认 |
| 企业微信：消息推送配置 | https://developer.work.weixin.qq.com/document/path/99110 | 未确认 |
| MDN：`text-autospace` | https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-autospace | CC BY-SA 2.5 |
| 开源 skill：chinese-official-writing、bys-work-report、qu-ai-wei、humanizer | https://github.com/gongyu0918-debug/chinese-official-writing-skill | MIT |

界面部分另外参考了 14 份公开的界面文案规范和 skill 的规则分类。其中包括 zh-dev-writing、tech-prose、yizishi、product-ui-copy（MIT）和 apple-ux-writing（Apache-2.0）。未使用禁止商用或没有许可证的仓库的原文。
