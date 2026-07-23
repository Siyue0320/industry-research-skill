# research-an-industry

> 把陌生行业的资料收集，变成有证据、可验证、能指导行动的决策结论。

`research-an-industry` 是一个面向 Codex、Claude Code 和 Agent Skills 兼容客户端的通用行业研究 Skill。你只需给出想研究的行业和需要做出的决定，它会先界定行业边界、提出待验证假设、判断生命周期，再按阶段重点分析商业模式、市场规模、产业链、竞争格局、护城河、估值、外部因素和景气度。

它不是一份固定的“行业报告模板”，也不是让 AI 罗列百科知识。它的目标是帮助投资者、创业者、研究人员、战略与咨询从业者、求职转行者回答一个更实际的问题：**研究完这个行业之后，我应该如何判断和行动？**

> 当前版本依据 [Matt Pocock 的 `writing-great-skills`](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-great-skills) 完成了一轮结构重构：以流程可预测性为目标，为每个步骤增加可检查的完成标准，收敛重复规则，并强化按条件加载参考资料。

## 兼容平台

| 平台 | 安装形态 | 显式调用 | 状态 |
| --- | --- | --- | --- |
| Codex | 全局 `~/.codex/skills/` 或项目 `.codex/skills/` | `$research-an-industry` | 主要支持 |
| Claude Code | 全局 `~/.claude/skills/` 或项目 `.claude/skills/` | `/research-an-industry`，也可自然语言触发 | 主要支持 |
| Claude.ai / Claude API | 上传 `dist/research-an-industry.skill` | 按客户端界面或 API 调用 | 标准包支持 |
| 其他 Agent Skills 客户端 | 导入 `research-an-industry/` 或 `.skill` 包 | 由客户端决定 | 基础规范兼容，需自行验证 |

核心目录遵循 [Agent Skills](https://agentskills.io) 的基础结构，只依赖 `SKILL.md` 的 `name`、`description` 和相对路径 references，不绑定特定搜索工具、浏览器、数据库或其他 Skill。`agents/openai.yaml` 只为 Codex/OpenAI 提供可选 UI 元数据，其他客户端可以忽略。

## 为什么需要这个 Skill

直接让 AI“研究某个行业”，经常会得到一份看似完整但难以使用的报告：

- 行业边界和数据口径不清楚；
- PEST、市场规模、竞争格局等模块机械堆叠；
- 不区分行业阶段，所有行业都套用同一套重点；
- 关键数字没有来源，事实、推断和假设混在一起；
- 只有“前景广阔、竞争激烈”等描述，没有明确判断；
- 报告完成后，不知道下一步该验证什么、持续跟踪什么；
- 没有交付前审计，无法知道多少关键结论仍缺证据。

这个 Skill 增加了一套研究纪律：**先明确决策，再提出假设；先判断生命周期，再分配研究重点；先核验证据，再输出结论。**

## 谁需要它

| 使用者 | 常见问题 | Skill 能提供什么 |
| --- | --- | --- |
| 个人投资者、行业研究员 | 这个行业是否值得继续研究？增长、估值和风险在哪里？ | 生命周期、产业链、竞争格局、估值、催化剂和景气度指标 |
| 创业者、产品负责人 | 需求是否真实？市场够不够大？商业模式能否盈利？ | 用户需求、TAM/SAM/SOM、单位经济模型、进入壁垒和验证实验 |
| 企业战略、商业分析人员 | 公司是否应该进入某个行业或细分市场？ | 行业边界、增长驱动、可选路径、能力缺口和进入建议 |
| 咨询顾问、金融从业者 | 如何快速形成结构化行业认知并与专家沟通？ | 假设树、证据账本、产业链地图和标准研究结构 |
| 求职者、转行者 | 哪个细分方向更有前景？我的背景适合哪些岗位？ | 赛道比较、公司与岗位地图、能力差距和进入路径 |
| 学生、内容创作者、问题解决者 | 如何避免资料堆砌，形成有依据的行业观点？ | 检索路径、来源核验、观点提炼和结论先行的表达方式 |

## 能拿来做什么

### 1. 快速了解陌生行业

建立行业定义、细分赛道、产业链、主要参与者和核心术语，识别当前最值得深入研究的问题。

### 2. 判断行业处于哪个阶段

结合渗透率、增速、供给结构、产品标准化和集中度，判断行业处于导入、成长、成熟还是衰退阶段，并据此调整分析重点。

### 3. 验证商业模式

分析客户、付费方、使用频次、价格弹性、成本结构和单位经济模型，判断一个模式能否从 0 到 1、从亏损走向盈亏平衡。

### 4. 测算市场规模

区分 TAM、SAM、SOM，使用需求导向、供给导向或供需匹配方法，展示公式、数据来源、关键假设、情景区间和敏感性。

### 5. 分析竞争格局和产业链

研究同行之间如何分配市场份额，以及上下游如何分配利润；识别集中度、产能周期、议价能力、关键瓶颈和真实护城河。

### 6. 支持具体决策

为投资、创业、战略、咨询、求职转行等不同场景调整输出，最终给出结论、关键证据、风险、反方观点、证伪条件和下一步行动。

### 7. 建立持续跟踪体系

把一次性报告转化为可更新的研究系统，列出领先或同步反映基本面的景气度指标、数据源、更新频率和失效条件。

### 8. 审计研究质量

交付前统计核心结论、关键数字、来源覆盖、冲突证据和未验证假设；不满足门槛时继续补证、降低置信度或删除结论。

## 它如何工作

```mermaid
flowchart LR
    A["明确决策问题"] --> B["界定行业边界"]
    B --> C["初步扫描并暂定生命周期"]
    C --> D["建立阶段化假设"]
    D --> E["搜集证据并修正生命周期"]
    E --> F["按阶段完成重点分析"]
    F --> G["形成决策结论"]
    G --> H["质量审计后交付"]
```

生命周期决定研究重点：

| 生命周期 | 首要研究问题 |
| --- | --- |
| 导入期 | 技术前提和商业模式是否可行？ |
| 成长期 | 市场能否继续扩大，扩张瓶颈是什么？ |
| 成熟期 | 谁能守住利润，产业链如何分配价值？ |
| 衰退期 | 替代和收缩速度如何，是否存在第二增长曲线？ |

完整研究覆盖八个维度，但不会机械地让每部分等长：生命周期、可行性、规模性、防守性、盈利性、估值、外部因素、景气度。

## 你会得到什么

标准输出通常包含：

1. 决策问题和一句话结论；
2. 行业边界、地域、时间和统计口径；
3. 生命周期判断及证据；
4. 商业模式与单位经济模型；
5. TAM、SAM、SOM 及增长路径；
6. 产业链、主要玩家和利润分配；
7. 竞争格局、护城河和替代风险；
8. 政策、经济、社会文化和技术驱动；
9. 估值或商业价值判断；
10. 景气度跟踪指标；
11. 反方证据、未知项和证伪条件；
12. 下一步行动及完整来源；
13. 核心结论与关键数字的质量审计摘要。

每项重要结论应标记为“已证实事实”“基于事实的推断”或“尚待验证假设”。资料不足时，Agent 应降低置信度并指出补证路径，而不是补写一个看似确定的答案。

## 如何提问

推荐在提示词中包含以下信息：

```text
使用 $research-an-industry 研究【行业/细分赛道】。
我的目的：【需要做出的决定】。
范围：【地区、时间、产业链环节】。
重点：【最关心的问题】。
深度：【快速扫描 / 标准研究 / 深度研究】。
请输出：【报告、比较表、研究提纲、跟踪表等】。
```

只说“研究光模块行业”也可以，但 Agent 应先追问会改变研究方向的信息。描述得越具体，最终结论越有用。

Codex 使用 `$research-an-industry`，Claude Code 使用 `/research-an-industry`；不显式调用时，两者都可以根据描述自动触发。

### 研究深度

以下为默认中文正文预算，不含来源和附录，用户要求优先：

| 深度 | 默认篇幅 | 适合场景 |
| --- | --- | --- |
| 快速扫描 | 800～1500 字，最多 5 个关键发现 | 会前准备、初步筛选、建立基础认知 |
| 标准研究 | 3000～6000 字，重点深入 2～4 个维度 | 投资初筛、创业判断、战略与转行比较 |
| 深度研究 | 按模块交付，执行摘要不超过 1000 字 | 市场测算、公司级比较、正式决策支持 |

## 使用示例

### 快速进入陌生行业

```text
使用 $research-an-industry 快速扫描中国光模块行业。我需要在 30 分钟内建立基础认知，以便参加一次行业交流。请说明行业边界、产业链、主要玩家、核心术语、当前生命周期、三个关键争议和建议追问专家的问题。
```

### 投资研究

```text
使用 $research-an-industry 研究中国半导体设备行业，判断未来三年最值得继续跟踪的细分环节。重点分析国产化率、市场空间、竞争格局、技术壁垒、估值风险和订单景气度。区分事实、推断和假设，并列出可能推翻结论的指标。这不是个性化投资建议。
```

### 创业机会验证

```text
使用 $research-an-industry 判断在中国二线城市开设宠物专科医院是否值得验证。测算 TAM、SAM、SOM，分析客户需求、获客路径、客单价、复购、医生供给、单位经济模型和竞争壁垒。最后设计一个成本可控的最小验证实验。
```

### 企业战略

```text
使用 $research-an-industry 评估一家传统连接器厂商是否应进入高速铜缆市场。研究 2026—2029 年全球市场，比较自建、收购和合作三种进入方式，列出所需能力、供应链约束、主要风险、里程碑和停止条件。
```

### 求职或转行

```text
使用 $research-an-industry 比较中国半导体设备与光模块行业，帮助我选择转行方向。我的背景是 5 年 B2B 软件销售，常驻深圳，希望进入销售或解决方案岗位。请比较行业阶段、人才需求、目标公司、岗位能力、可迁移经验、能力缺口和未来 90 天行动计划。
```

### 市场规模测算

```text
使用 $research-an-industry 测算 2028 年中国工业机器视觉市场的 TAM、SAM 和 SOM。分别使用自上而下与自下而上方法，展示公式、单位、来源、假设和保守/基准/乐观情景，并解释两种结果不一致的原因。
```

### 两个行业对比

```text
使用 $research-an-industry 比较人形机器人与工业机器人行业。我的目的是决定未来一年优先研究哪个方向。请统一比较口径，从生命周期、商业化可行性、市场规模、产业链、竞争壁垒、估值和景气度进行比较，最后给出选择建议和证伪条件。
```

## 完整案例

### AI 数据中心高速光模块行业报告

这个标准研究案例完整展示了 Skill 如何从一个宽泛主题，推进到行业边界、生命周期、假设树、证据核验、市场规模测算、产业链、证伪条件和质量审计。报告研究全球 AI 数据中心 800G/1.6T 高速光模块，重点观察中国供应链与 2026—2028 年市场情景。

- [在线阅读完整 HTML 报告](https://siyue0320.github.io/industry-research-skill/examples/ai-datacenter-optical-modules/)
- [查看报告 HTML 源文件](docs/examples/ai-datacenter-optical-modules/index.html)

### 中国数字地图与位置服务行业报告：以高德为核心案例

这个学习型案例展示了如何把“研究高德地图”重新定义为“中国数字地图与位置服务行业研究”，并处理分层生命周期、市场规模口径变化、公司披露缺口、事实/推断/假设、反方证据与证伪条件。

- [在线阅读完整 HTML 报告](https://siyue0320.github.io/industry-research-skill/examples/amap-location-services/)
- [查看报告 HTML 源文件](docs/examples/amap-location-services/index.html)

行业研究内容由 `research-an-industry` 组织和约束；HTML 视觉呈现使用 [Kami](https://github.com/tw93/Kami) Long Doc 模板完成。研究方法与排版工具相互独立。

## 安装

克隆仓库：

```bash
git clone https://github.com/Siyue0320/industry-research-skill.git
cd industry-research-skill
```

也可以直接下载 GitHub ZIP，解压后使用其中的 `research-an-industry` 目录。

### Codex

全局安装后对所有项目可用。

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force .\research-an-industry "$env:USERPROFILE\.codex\skills\research-an-industry"
```

macOS / Linux：

```bash
mkdir -p ~/.codex/skills
cp -R ./research-an-industry ~/.codex/skills/research-an-industry
```

项目级安装：

```bash
mkdir -p .codex/skills
cp -R ./research-an-industry .codex/skills/research-an-industry
```

通过 `$research-an-industry` 显式调用，也可以直接描述行业研究任务触发。

### Claude Code

全局安装：

```bash
mkdir -p ~/.claude/skills
cp -R ./research-an-industry ~/.claude/skills/research-an-industry
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\research-an-industry "$env:USERPROFILE\.claude\skills\research-an-industry"
```

项目级安装：

```bash
mkdir -p .claude/skills
cp -R ./research-an-industry .claude/skills/research-an-industry
```

Claude Code 支持 Skill 热加载；通过 `/research-an-industry` 或自然语言调用。

### Claude.ai、Claude API 与其他客户端

优先[下载 `research-an-industry.skill`](./dist/research-an-industry.skill)并上传。该文件是标准 ZIP 结构的 Agent Skill 包，内部包含完整 `research-an-industry/` 目录。

若客户端不支持 `.skill` 上传，按其文档导入 `research-an-industry/` 文件夹。不同客户端的自动触发、工具权限和文件输出行为可能不同，应先用快速扫描示例验证。

## 仓库结构

```text
industry-research-skill/
├── README.md
├── LICENSE
├── docs/
│   ├── index.html
│   └── examples/
│       ├── ai-datacenter-optical-modules/
│       │   └── index.html
│       └── amap-location-services/
│           └── index.html
├── dist/
│   └── research-an-industry.skill
└── research-an-industry/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── framework.md
        ├── market-sizing.md
        ├── output-templates.md
        ├── quality-audit.md
        ├── research-method.md
        ├── source-directory.md
        ├── source-quality.md
        └── worked-example.md
```

- `SKILL.md`：核心执行流程、参考资料触发条件和逐步完成标准。
- `agents/openai.yaml`：Codex/OpenAI Skill 列表使用的展示名称、简介和默认提示词，不承载研究逻辑或运行时能力。
- `framework.md`：生命周期驱动的行业分析框架。
- `market-sizing.md`：TAM、SAM、SOM 测算方法。
- `research-method.md`：假设树、证据账本和表达方法。
- `source-quality.md`：信息源优先级、核验和引用规则。
- `source-directory.md`：中国、全球、公司、专利、学术和付费数据库的具体检索入口。
- `output-templates.md`：通用及投资、创业、战略、求职模板。
- `quality-audit.md`：量化检查来源覆盖、数字口径、冲突和证伪条件。
- `worked-example.md`：用虚构数据完整演示从决策问题到审计结论的过程。

Skill 采用渐进式加载：主文件只保留执行流程，Agent 根据任务按需读取 references，避免把无关内容全部加载进上下文。

## 适用边界

这个 Skill 提供研究框架和执行纪律，但不能替代：

- 专业数据库、实时行情和付费行业资料；
- 实地调研、客户访谈和专家访谈；
- 法律、医疗、审计或个性化金融建议；
- 对来源真实性和数据口径的人工复核。

Agent 没有联网能力或用户没有提供资料时，应明确证据缺口，不能把模型记忆当作实时事实。

## 方法来源与版权

本项目受肖璟《如何快速了解一个行业》的问题意识和方法论启发，并结合 AI Agent 的检索、核验、推理和交付特点进行了独立整理、重新表达与扩展，不包含原书正文。

如果希望理解框架背后的完整论证、新能源汽车案例和作者的研究经验，建议购买并阅读正版书籍。

Skill 的当前信息架构参考了 [Matt Pocock 的 `writing-great-skills`](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-great-skills)，重点应用了 Predictability、Completion Criterion、Single Source of Truth、Progressive Disclosure 和正向指令等原则。该参考用于改进 Skill 的组织与执行确定性，不改变本项目的行业研究方法来源。

## License

MIT
