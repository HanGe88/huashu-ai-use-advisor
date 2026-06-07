# 证据矩阵

当本 Skill 对“花叔式 AI 使用方法”做判断时，使用这个矩阵。优先使用高置信度证据；涉及自述、旧数据或未实测质量时必须说明 caveat。

| 判断 | 证据 | 来源路径 | 置信度 | 顾问中如何使用 |
|---|---|---|---|---|
| Skill 是给 Agent 执行的工作手册 / app，不是一次性 prompt。 | Agent Skills Orange Book 把 `SKILL.md` 描述为模块化、可触发、可分享；使用员工手册 / app 类比。 | `repos/agent-skills-orange-book/README.md`; `.../Agent-Skills-The-Complete-Guide-v260411.pdf` | 高 | 只在重复流程且输入/输出稳定时建议 Skill 化。 |
| Skill 结构有发现层和执行层。 | frontmatter 的 `name` 和高触发 description；Markdown body 承载步骤、问题、输出格式、限制。 | `.../agent-skills-orange-book/Agent-Skills-The-Complete-Guide-v260411.pdf` | 高 | 同时编码触发条件和执行协议。 |
| 女娲是蒸馏，不是浅层角色扮演。 | 女娲强调提取认知操作系统；生成型 Skills 使用心智模型、启发式、表达 DNA、反模式、边界。 | `.../nuwa-skill/README.md`; `.../nuwa-skill/SKILL.md`; `.../nuwa-skill/references/extraction-framework.md` | 高 | 提取 workflow 怎么思考，而不是表层语气。 |
| 心智模型需要证据过滤。 | 跨域复现、生成力、排他性；弱声明降级。 | `.../nuwa-skill/references/extraction-framework.md` | 高 | 不把每个观察都升级为模型。 |
| 高风险 / 人物视角任务应先调研再综合。 | 女娲使用 6 条 research tracks：著作、访谈、社交、外部评价、决策、时间线。 | `.../nuwa-skill/SKILL.md`; `.../nuwa-skill/README.md` | 高 | 综合前先收集来源。 |
| 自包含打包本身就是产品的一部分。 | 女娲要求 research/source 文件保存在 skill 目录内，复制整个目录即可独立使用。 | `.../nuwa-skill/SKILL.md` | 高 | 推荐 `SKILL.md` + `references/` + `scripts/` + `examples/` + evals。 |
| 事实 / 人物任务需要 Agentic Protocol。 | 生成型 Skills 会先判断问题类型，对当前/事实问题先研究，再通过模型和表达回答。 | `.../karpathy-skill/SKILL.md`; `.../zhangxuefeng-skill/SKILL.md`; `.../nuwa-skill/examples/*/SKILL.md` | 高 | 区分事实和解释；先研究再进入顾问语气。 |
| Darwin 把改进形式化为 ratchet。 | 评估、找最弱维度、改一个维度、commit、独立 judges、keep/revert。 | `.../darwin-skill/README.md`; `.../darwin-skill/SKILL.md` | 高 | 用可测 delta 改进 Skills / artifacts。 |
| 编辑者不应是最终评审者。 | Darwin 警告同上下文自编辑/自评分，要求独立 judges / 分离评估。 | `.../darwin-skill/SKILL.md`; `.../darwin-skill/references/skilllens-evidence.md` | 高 | 拆分 authoring、review、verification。 |
| 有效 Skill 要编码失败和风险。 | Darwin rubric 评分 failure modes、actionable specificity、anti-pattern blacklists、fallback branches。 | `.../darwin-skill/SKILL.md`; `.../darwin-skill/README.md` | 高 | 加“如果 X 失败，做 Y”和禁止模式。 |
| Huashu Design 把 HTML 当设计媒介。 | README 和 SKILL 列出原型、deck、动画、信息图、PDF/PNG/SVG/MP4/PPTX 输出。 | `.../huashu-design/README.md`; `.../huashu-design/SKILL.md` | 高 | 按媒介 / 输出类型分类视觉任务。 |
| 真实资产高于抽象风格规范。 | 品牌资产协议：assets > specs；logo / 产品图 / UI 截图高于颜色 / 字体。 | `.../huashu-design/references/brand-asset-protocol.md`; `.../huashu-design/SKILL.md` | 高 | 要求或获取品牌 / 产品 / UI 资产，否则标占位。 |
| 可见变体优于抽象风格选择。 | huashu-design fallback 生成 3 个独立视觉方向。 | `.../huashu-design/README.md`; `.../huashu-design/SKILL.md` | 高 | 方向不清时产出 2-3 个具体方案。 |
| 反 slop 是操作系统，不是审美偏好。 | design / md-html 禁止通用 AI pattern，并提供真实资产、tokens、grid、诚实占位等替代方案。 | `.../huashu-design/references/content-guidelines.md`; `.../huashu-md-html/references/anti-ai-slop.md`; `.../huashu-md-html/references/design-tokens.md` | 高 | 把 slop 诊断为缺上下文、假事实、通用审美或未验证输出。 |
| 视觉输出必须在浏览器 / 导出媒介里验证。 | verification docs 要求 Playwright 截图、console、viewport、slide traversal、keyframes、export validation。 | `.../huashu-design/references/verification.md`; `.../slide-decks.md`; `.../video-export.md` | 高 | 没渲染 / 导出前，不声称视觉交付能用。 |
| 高风险 launch film 先写 director notes 再做动画。 | launch-film-director-notes 明确高规格视觉作品要先写 Director's Statement、Visual System、Story Arc、Shot-by-Shot Storyboard、Production Manifest；实战教训是先写 HTML 会变成程序员视角动画。 | `.../huashu-design/references/launch-film-director-notes.md`; `.../huashu-design/SKILL.md` | 高 | 对 CEO 公开展示、品牌宣传片、launch trailer，不直接给 HTML 动画 prompt，先给预制作包。 |
| 带解说动画要由真实 cue 和连续视觉主角驱动。 | voiceover-pipeline 把“带配音的 PowerPoint”列为失败模式，要求 1-2 个 hero element 贯穿全片、scene 之间 morph、先生成 voiceover/timeline，再按 cue 驱动画面。 | `.../huashu-design/references/voiceover-pipeline.md`; `.../huashu-design/SKILL.md` | 高 | 带旁白 / 90 秒视频任务必须要求 hero continuity、cue timing、音轨验证。 |
| 动画音频需要 BGM + SFX 分层和 audio stream 验证。 | audio-design-rules 强调 SFX 标记视觉 beat、BGM 承载情绪；SKILL.md 和 video-export 要求导出前/后检查音频流。 | `.../huashu-design/references/audio-design-rules.md`; `.../huashu-design/references/video-export.md`; `.../huashu-design/SKILL.md` | 高 | 不把无声动画当成品；给 BGM/SFX/cue/audio stream 检查。 |
| 导出格式会反过来改变上游设计。 | 可编辑 PPTX 需要从一开始遵守约束；PDF 更保真；视频有 record vs seek 路径。 | `.../huashu-design/references/editable-pptx.md`; `.../video-export.md` | 高 | 早问目标格式，并选择源架构。 |
| Markdown 是源，HTML/DOCX 是产物。 | huashu-md-html 明确“md 是源代码，html/docx 是产物”；脚本实现转换路线。 | `.../huashu-md-html/README.md`; `.../huashu-md-html/SKILL.md`; `.../huashu-md-html/scripts/*.py` | 高 | 保留可编辑源文件，生成多渠道 build。 |
| 公开指南本身是分发产物。 | Orange Book repo 使用 README 定位、双语 PDF、章节地图、截图、作者上下文、license。 | `.../claude-code-orange-book/README.md`; `.../hermes-agent-orange-book/README.md`; `.../obsidian-ai-orange-book/README.md` | 模式高 | 内部构建流程未完全深读。 |
| 作品集呈现出飞轮结构。 | 女娲造 Skill，Darwin 改 Skill，huashu-design 做 demo，md-html 打包文档，Orange Books 分发。 | `INDEX.md`; 核心 README | 中高 | 这是公开作品综合，不是私人时间线证明。 |
| 公开身份声明必须有边界。 | GitHub profile / README 自述产品、书、粉丝、App Store 第一；只有部分 GitHub/API 事实已验证。 | discovery context; public repo READMEs | 中 | 排名、客户、媒体、粉丝数发布前需一手验证。 |
