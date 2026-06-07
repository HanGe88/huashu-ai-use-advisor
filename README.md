# 花叔 AI 使用顾问 Skill

一个非官方的 Claude Code Skill：把花叔 / Huashu / alchaincyf 公开作品中可观察到的 AI 使用方法，整理成可以执行、验证、复用的 AI 工作流顾问。

> **非官方声明 / Disclaimer**  
> 本项目不是花叔官方项目，不代表花叔本人，也不模拟、扮演或代言花叔。它只是基于公开仓库、README、`SKILL.md`、references、demo、Orange Book 等公开材料，整理其中可观察到的方法模式。所有个人名称、项目名称、商标和作品归其各自权利人所有。如需更正、删除或补充来源，请通过 GitHub Issue 联系。

## 这个 Skill 解决什么问题？

很多人用 AI 时卡在“再给我一个更好的 prompt”。但真正稳定的 AI 使用，往往需要：

- 明确 source of truth；
- 区分源文件和衍生产物；
- 先过事实 / 资产闸门；
- 把审美和质量判断变成检查点；
- 用 eval 和 baseline 比较实际输出；
- 把跑通的流程沉淀成 Skill、README、examples、scripts、demo。

这个 Skill 就是帮你把这些动作做成一套可复用的工作流。

## 适合哪些场景？

| 你的问题 | Skill 会怎么帮 |
|---|---|
| 需求很模糊，不知道怎么让 AI 做 | 先分类任务、媒介、风险和 source of truth |
| AI 输出很泛、很假、很 AI 味 | 用反 slop 表诊断：缺上下文、缺资产、缺 proof、缺验证 |
| 一个任务每周都重复做，但结果不稳定 | 判断要不要 Skill 化，并给 `SKILL.md` 包结构和 eval prompts |
| 想用多个 agent 协作 | 拆分调研、制作、评审、验证、打包工作线 |
| 想把工作流开源 / 分享 | 补 README、安装路径、examples、evals、限制、license 和 proof surface |
| 想改进已有 Skill 或 prompt | 用 baseline → 单变量修改 → 独立评审 → 保留/回滚的 Darwin ratchet |
| 要做 deck / landing page / launch video | 先过事实、品牌资产、媒介和导出验证闸门 |

## 它不是什么？

这个项目不会：

- 扮演花叔；
- 用“我是花叔”的口吻回答；
- 声称知道花叔的私人动机、私人工作流、收入、客户或生活；
- 把粉丝数、榜单、客户、媒体报道等公开声明写成已核验事实；
- 用“高级感”“天才”“更专业一点”替代可执行工作流；
- 在没有真实渲染、导出、测试前声称产物已经可交付。

更准确的定位是：

> 这是一个基于公开作品的工作流蒸馏，不是官方授权说明，也不是私人方法论证明。

## 核心方法

### 1. 源文件 / 产物分离

先判断什么是 source of truth，什么是衍生产物。

例子：

```text
Markdown → HTML / DOCX / PDF
HTML → deck / PDF / PPTX / video
SKILL.md → references / examples / evals / README / demo
```

### 2. 事实 / 资产闸门

涉及产品、品牌、公司、排名、客户、数据、logo、截图时，先要来源。

没有来源时，不要假装高保真：

```text
未知 → 标未知
缺资产 → 诚实占位
未验证 → 写 caveat
```

### 3. 可见变体，而不是抽象形容词

不要让用户在“极简 / 高级 / 科技感”里盲选。方向不清时，先生成 2-3 个有不同锚点的具体方案。

### 4. 判断力变成检查点

把“质量好不好”“像不像 AI 写的”“能不能公开发”转成：

- STOP 点；
- checklist；
- rubric；
- 反模式；
- fallback；
- 真实媒介验证。

### 5. Skill / package 飞轮

重复流程不要只写 prompt，而是沉淀成：

```text
SKILL.md
references/
examples/
evals/
README.md
scripts/ 或 demo/（如有必要）
```

### 6. Darwin ratchet

改进不是随机加提示词，而是：

```text
baseline → 找最弱维度 → 改一个变量 → 独立评审 → 保留 / 回滚 → 平台期停止
```

## 安装

### 用户级安装

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/HanGe88/huashu-ai-use-advisor.git ~/.claude/skills/huashu-ai-use-advisor
```

然后重启 Claude Code，或重新打开会话。

### 项目级安装

如果只想在某个项目里使用：

```bash
mkdir -p .claude/skills
git clone https://github.com/HanGe88/huashu-ai-use-advisor.git .claude/skills/huashu-ai-use-advisor
```

## 快速开始

安装后，可以这样问：

```text
用花叔 AI 使用顾问帮我看一下，这个任务怎么用 AI 做得更稳定？
```

```text
我这个 landing page 很 AI 味，帮我按花叔方法诊断和重建。
```

```text
这个工作流我每周都做，要不要整理成 Skill？怎么设计？
```

```text
我想把一次成功的 Agent 工作流开源，除了 README 还应该有什么？
```

```text
帮我安全地写一段关于花叔公开作品的方法论介绍，不要过度吹捧。
```

```text
我们要做一个 90 秒 launch video，CEO 要公开展示。能不能直接让 agent 写 HTML 动画？还是应该先做什么？
```

## 包结构

```text
huashu-ai-use-advisor/
├── SKILL.md
├── README.md
├── LICENSE
├── SECURITY.md
├── UPSTREAM.md
├── references/
│   ├── evidence-matrix.md
│   ├── mental-models.md
│   ├── decision-heuristics.md
│   ├── expression-dna.md
│   ├── anti-patterns.md
│   ├── motion-video-workflow.md
│   └── research/
│       └── INDEX.md
├── examples/
│   └── examples.md
└── evals/
    ├── evals.json
    └── expected-behaviors.md
```

### 主要文件

| 文件 | 作用 |
|---|---|
| `SKILL.md` | Claude Code 读取的核心行为说明 |
| `references/evidence-matrix.md` | 公开材料来源、证据边界和置信度 |
| `references/research/INDEX.md` | 调研来源地图和已知缺口 |
| `references/mental-models.md` | 从公开作品提炼出的心智模型和限制 |
| `references/decision-heuristics.md` | 具体判断规则 |
| `references/anti-patterns.md` | 常见失败模式和修复方式 |
| `references/motion-video-workflow.md` | 高风险 launch video / 带解说动画预制作流程 |
| `examples/examples.md` | 示例任务和顾问模式 |
| `evals/evals.json` | 中文测试用例 |
| `evals/expected-behaviors.md` | 期望行为和失败信号 |

## Eval 结果

当前项目自测结果：

| Eval | 覆盖内容 | 结果 |
|---|---|---|
| `v1-cn` | Skill 化、反 AI slop、deck、文档管线、身份边界、公开打包等 10 个中文场景 | with-skill 平均通过率 `0.96`；baseline `0.56`；delta `+0.40` |
| `motion v1.1 focused eval` | 高风险 launch video / motion 预制作场景 | passRate `1.0` |

这些分数是项目自测结果，不是第三方认证。它们的意义是：相比普通 AI 工作流建议，本 Skill 更倾向于输出证据边界、source/product split、闸门、验证计划和可复用 package。

测试用例在：

```text
evals/evals.json
evals/expected-behaviors.md
```

## 来源和归因

本 Skill 的方法整理参考了花叔 / Huashu / alchaincyf 的公开作品中可观察到的模式，尤其是：

| 公开作品 / 方向 | 本 Skill 中吸收的模式 |
|---|---|
| `nuwa-skill` | 蒸馏人物 / 主题时，提取心智模型、启发式、表达 DNA、反模式和边界 |
| `agent-skills-orange-book` | Skill 是给 Agent 执行的工作手册 / app，不是一次性 prompt |
| `darwin-skill` | baseline、单变量修改、独立评审、keep/revert 的改进循环 |
| `huashu-design` | HTML 作为设计媒介、真实资产协议、可见变体、媒体验证、motion/video 工作流 |
| `huashu-md-html` | Markdown as source，HTML/DOCX/PDF as products，文档生产和分发管线 |
| 生成型 Skills 示例 | 人物 / 主题 Skill 的结构、Agentic Protocol、证据边界 |

请以各上游仓库的原始 license 和说明为准。本项目不复制上游仓库代码，只整理公开材料中可观察到的工作流模式和使用边界。更详细的来源和 license 观察见 [UPSTREAM.md](UPSTREAM.md)。

## 使用边界

- 如果任务涉及当前事实，请重新查证。
- 如果任务涉及品牌、产品、客户、数据、排名，请先过事实 / 资产闸门。
- 如果任务涉及网页、PPT、视频、PDF、DOCX，请在真实媒介中打开、渲染、导出或测试。
- 如果任务涉及人物或公开身份，请区分已核验事实、公开自述和未验证声明。
- 如果没有运行 eval，就不要声称 Skill 已经改善输出。

## English summary

`huashu-ai-use-advisor` is an unofficial Claude Code Skill that distills publicly observable AI workflow patterns from Huashu/alchaincyf's public works. It does not impersonate Huashu, claim private knowledge, or present unverified public claims as facts. It helps users design evidence-bounded, verifiable, reusable AI workflows with source/product splits, fact/asset gates, anti-slop checks, evals, and packaging patterns.

## 许可证

MIT License. See [LICENSE](LICENSE).

## 反馈和更正

如果你发现：

- 来源引用不准确；
- 表述容易被误解为官方或代言；
- 某条公开声明需要移除或降级；
- Skill 行为存在过度推断；

请开 GitHub Issue。这个项目宁可降低声明强度，也不做无证据的权威化包装。
