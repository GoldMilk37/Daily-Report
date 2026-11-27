# 写日报 Skill · Daily Report for DSH

一个给 AI Agent 用的中文工作日报写作技能（Skill）。固定 8 条、条条不复重、紧贴最近实际工作、每条带具体证据，写出来能直接贴进钉钉、邮件或周会材料。

适配 **DeepSeek Harness（DSH）** 的 Skill 机制，也可以把 `SKILL.md` 当作普通的写作指令，喂给任何支持自定义提示词的 AI 工具。

## 输出长什么样

```
1、完成会谈准备模块改动前的数据备份，把 storage/app.db 与 storage/meeting_briefs 整目录复制到独立位置，记录当前 33 场会议、3 个已审核模板和 1 份 docx 的基线，为后续改接口字段、改匹配计分留一个可回滚的起点。

2、核对会议库的审核状态分布，33 场会议里 4 场为 approved、1 场 pending，其余 28 场 review_status 为空，说明历史数据多数没走审核流，模板准入不能只靠前端过滤，需要在接口层补校验。

3、盘点模板资产现状，3 个模板全部 approved、coverage 都是 8/8、industry 字段全空、quality_score 全为 0，版本表各有 create 与 approved 两条快照，使用与反馈记录均为 0，匹配和评价链路还没有真实数据支撑。

4、复现模板创建入口的空下拉，读 list_meetings 的 SELECT 确认只取了 id、title、company、meeting_date、status、created_at 六列，缺 review_status，前端按该字段过滤后结果恒空，问题在接口契约不在渲染。

5、梳理模板相关权限，发现页面入口按 isAdmin 控制、独立路由没有 adminOnly、写接口走 admin_guard、会议详情的存为模板只对最高管理员开放，四处口径不一致，成员输地址能进页面但写操作全被拒。

6、固定模板语义开关为关闭以稳定复现，同时确认精线索工商档案与联网检索可用、嵌入服务未配置，先按无语义分的口径跑通全链路，把语义缺失登记为降级项，避免环境问题混进业务判断。

7、搭建验收证据目录与样本公司，按阶段建五个子目录分别存 docx、截图与数据库断言输出，准备三家测试公司覆盖有工商数据、无数据、行业差异大三种输入，让后续匹配与降级验证都有稳定样本。

8、核对 doc01 的 4.15、4.16 两节与 README 的会谈准备、会议模板两行，匹配条数文档写 5 而实现默认 3、模板要求写已审核但接口不校验、反馈与统计页面隐藏后文档未改，三处口径列入同步清单，本轮先记录不改。
```

## 核心规则

| 规则 | 说明 |
|---|---|
| **固定 8 条** | 不多不少，不凑数也不合并成 7 条 |
| **不复重** | 8 条主题互不重复，且不与 `ledger.md` 里往期已用主题重复；撞题的那条必须重写 |
| **结合最近工作** | 素材优先级：用户给的记录 > 对话里真实做过的事 > 记录里的待推进线头 > 项目目录现状 |
| **每条带证据** | 至少一项可核实信息：数量、路径、表名/字段名、接口名、版本号、报错原文 |
| **三段式 + 落点** | 每条 = 动作/发现 → 证据性细节 → 问题判断、风险或下一步 |
| **不按日期叙事** | 不写"今天/昨天"，用"继续/推进/完善/补充"表示进度 |
| **单条 80-140 字** | 整篇 700-1000 字，编号 `1、`-`8、`，不分小点、不写 AI 腔 |
| **对话直出** | 正文直接在对话里输出，不落文件、不放代码块（除用户要求存档） |
| **不虚构** | 数字、版本、路径、字段必须来自真实素材 |

## 安装

### 方式一：装成项目级技能（推荐）

把仓库里的 `SKILL.md` 和 `references/` 放进项目的技能目录，目录名保持 `daily-report`：

```
<你的项目>/.dsh/skills/daily-report/
├── SKILL.md
└── references/
    ├── example.md
    └── ledger-template.md
```

用命令行复制（Windows PowerShell）：

```powershell
$target = "<你的项目>/.dsh/skills/daily-report"
New-Item -ItemType Directory -Path "$target/references" -Force
Copy-Item ".\SKILL.md" "$target/SKILL.md"
Copy-Item ".\references\*" "$target/references/" -Recurse
```

### 方式二：装成全局技能

放到用户的 DSH 配置目录，之后所有项目都能用：

```powershell
$target = "$env:USERPROFILE/.dsh/skills/daily-report"
New-Item -ItemType Directory -Path "$target/references" -Force
Copy-Item ".\SKILL.md" "$target/SKILL.md"
Copy-Item ".\references\*" "$target/references/" -Recurse
```

### 方式三：不需要 DSH

`SKILL.md` 本身就是一份完整的写作指令。把正文贴进任意 AI 对话的系统提示词里，再给它当天的工作记录，就能产出同样风格的日报。

## 使用

装好后在 AI 对话里直接说：

- `写日报`
- `更新日报，把今天的数据清洗部分补进去`
- `这几块帮我整理成日报：……`

技能会先读 `daily-report/ledger.md`（如果存在），拿到往期已用主题和未闭环线头，再产出 8 条不重复、带证据的条目，并把这一篇写回记录文件。

> `ledger.md` 是你本地的运行状态（个人工作记录），**不在本仓库里**。首次使用时把 `references/ledger-template.md` 复制为 `ledger.md` 放在 `SKILL.md` 同目录即可，或者直接让技能自己创建。

## 为什么能"不复重"

普通提示词写日报，写两篇就变成车轱辘话。这个技能用一份 `ledger.md` 解决：每一篇的 8 个主题、类型和"下一步线头"都会被记下来，下一篇动笔前先对照，撞题就换切口。于是同一件事可以沿时间推进——同一个会议模板功能，从"资产盘点"写到"接口契约修正"，再写到"权限口径统一"，每次都有新证据，而不是换个说法复述。

## 目录结构

```
Daily-Report/
├── SKILL.md                        # 技能主文件（规则、流程、自检清单）
├── README.md                       # 本文件
├── LICENSE                         # MIT
├── .gitignore                      # 排除本地 ledger.md
├── .gitattributes                  # 统一 LF
└── references/
    ├── example.md                  # 8 条样例、5 条基准、续写示范、反面写法
    └── ledger-template.md          # ledger.md 空模板
```

## 适用与不适用

**适合**：日常技术工作汇报、需要连续多天产出且不能重复的日报、把零散记录整理成条理清楚的条目、开发/排查/盘点类工作。

**不适合**：需要严格按日期或工时统计的考勤型日报；需要量化指标（KPI、OKR 进度）的管理报表——这类内容素材要求不同，建议另建技能。

## License

[MIT](LICENSE)
