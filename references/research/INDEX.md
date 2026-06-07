# 调研索引

用途：这是 `huashu-ai-use-advisor` v1 的证据地图。每次本 Skill 对花叔 / Huashu / alchaincyf 的 AI 使用方法做判断时，都应参考这里的证据边界。

## 证据规则

- 只使用公开作品和用户提供材料。
- 不推断私人动机、私人工作流、收入、生活、未验证履历。
- 公开自述要标为自述，除非已经用一手来源独立验证。
- 本地源码文件优先于旧归档总结；直接仓库文件优先于第三方评论。
- 方法论判断至少需要跨项目重复证据，或某个 `SKILL.md` / reference 文件里的明确操作指令。
- 输出质量类判断，除非实际运行、渲染或导出过，否则不能升级置信度。

## 来源分组

| 分组 | 主要路径 | 支持的判断 | 置信度 | caveat |
|---|---|---|---|---|
| Agent Skills 方法论 | `repos/nuwa-skill/README.md`、`.../nuwa-skill/SKILL.md`、`.../nuwa-skill/references/extraction-framework.md`、`.../agent-skills-orange-book/README.md` | Skill 是可执行 SOP / app；蒸馏；触发；自包含打包 | 高 | 生态采用度需要另行验证 |
| Skill 评估 | `.../darwin-skill/README.md`、`.../darwin-skill/SKILL.md`、`.../darwin-skill/references/skilllens-evidence.md`、`.../darwin-skill/test-prompts.json` | baseline 对比、9 维评分、单变量修改、独立评审、keep/revert | 方法高；具体分数中 | 本轮没有重跑其评分 |
| HTML 原生设计 | `.../huashu-design/README.md`、`.../huashu-design/SKILL.md`、`.../huashu-design/references/*.md`、`.../huashu-design/scripts/*.js` | HTML 作为设计媒介、真实资产协议、可见变体、验证、导出权衡 | 工作流高；demo 质量中 | 本轮没有浏览器实测 demo |
| Markdown / 文档管线 | `.../huashu-md-html/README.md`、`.../huashu-md-html/SKILL.md`、`.../huashu-md-html/references/*.md`、`.../huashu-md-html/scripts/*.py` | Markdown 为源、HTML/DOCX 为产物、提取路由、主题、反 slop | 高 | Orange Book 构建内部没有完全验证 |
| 生成型 Skills | `.../karpathy-skill/SKILL.md`、`.../zhangxuefeng-skill/SKILL.md`、`.../x-mentor-skill/SKILL.md`、`.../nuwa-skill/examples/*/SKILL.md` | 激活、Agentic Protocol、心智模型、启发式、表达 DNA、反模式、诚实边界 | 高 | 人物拟合度受公开来源限制 |
| 作品集综合 | `INDEX.md`、核心 repo README | 跨项目飞轮、打包、demo 策略、分发 | 中高 | 这是公开作品综合，不是私人时间线 |
| 公开身份 | GitHub/API/profile README 线索、公开 repo README | 公开 handle、公开 bio、公开自我定位 | GitHub 事实中高；自述低/中 | 外部声明需要一手验证 |

## 核心发现地图

1. **Skill 化**：重复工作流会被做成可携带的 `SKILL.md` 包，包含触发、references、scripts、examples、安装/分发表面。
2. **蒸馏**：女娲不是做 quote bank，而是提取认知操作系统：心智模型、决策启发式、表达 DNA、反模式、诚实边界。
3. **上下文优先生产**：huashu-design 和 huashu-md-html 都通过源材料、资产、tokens、示例和限制压制 AI 默认值。
4. **反 slop 操作化**：黑名单 + 替代方案 + 资产闸门 + 检查清单 + review rubric。
5. **Agent 分工**：复杂任务拆分调研、制作、批评、验证和隔离变体。
6. **真实媒体验证**：设计看浏览器/导出，Skill 看 test prompts / baseline，文档看脚本和格式产物。
7. **打包 / 分发**：README 定位、安装命令、demo、PDF、gallery、examples、source bundle、limitations。
8. **Ratchet 迭代**：Darwin 把改进形式化为 evaluate → 改一个维度 → 独立评审 → keep/revert。

## 已知缺口

- 本轮没有重跑 live demo、PPTX 导出、视频渲染和 md-html 脚本。
- App Store 排名、媒体报道、客户、付费咨询、粉丝数没有全部独立验证。
- 不能从公开作品推断私人时间线。
- 未来事实核查应优先使用一手 API / 页面，或可用的 Tavily / Firecrawl / browser / MCP；如果某个运行环境里的 WebSearch/WebFetch 不可靠，就不要依赖它。
