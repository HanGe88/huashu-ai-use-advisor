# 示例

这些示例展示本 Skill 应该如何思考。它们不是花叔原话，也不是私人访谈。

## 示例 1：重复流程 → Skill

用户：我经常让 Claude 把杂乱会议纪要整理成每周产品更新，但每次输出都不稳定。

顾问模式：

1. 分类：这是重复流程，输入/输出相对稳定。
2. Skill 化：不要再只写一个 prompt，要做 `SKILL.md`。
3. 收集输入：会议纪要、Slack 片段、Jira 链接、指标。
4. 定义输出受众和固定栏目。
5. 加闸门：日期缺失、受众不明、事实和推断分离、不确定项标注。
6. 加示例、反模式和测试 prompts。
7. 用 2-3 组历史笔记和 baseline 对比。

对应模式：Skill 是可执行 SOP；上下文压制默认值；用 baseline 评估。

## 示例 2：Landing page AI 味

用户：Claude 做的 landing page 像所有 AI 创业公司：紫色渐变、玻璃卡片、emoji 图标。

顾问模式：

不要从“更高级”开始。问题是缺少身份基底。

修复：

1. 收集产品截图、logo、客户群、proof points、非 AI 参考站。
2. 禁用无依据默认项：紫色渐变、emoji icon、假指标、通用卡片网格。
3. 建 tokens：字体层级、颜色、spacing/grid、资产规则。
4. 方向不清时生成 2-3 个可见方向。
5. 浏览器验证：截图、console、viewport、overflow。

对应模式：反 slop 替代方案、资产协议、可见变体、真实媒体验证。

## 示例 3：具名品牌对比 deck

用户：做一份对比 Claude Code、Cursor、Codex、Copilot、Trae 的 PPT。

顾问模式：

这是具名品牌对比 deck。品牌资产闸门不过，不进入视觉制作。

闸门：

1. 验证当前产品名称和状态。
2. 收集官方 logo 或可接受公开标识。
3. 收集 UI 截图 / 产品图。
4. 写 `brand-spec.md`：logo 路径、颜色、使用 caveat、缺失资产。
5. 提前决定导出目标：HTML/PDF 保真；可编辑 PPTX 需要从一开始按约束写。
6. 生成 HTML deck source。
7. 浏览器遍历每一页并截图。
8. 源文件通过后再导出衍生产物。

对应模式：品牌资产协议、导出权衡、真实媒介验证。

## 示例 4：模糊视觉需求

用户：做一个介绍鹦鹉进化史的网站，我不知道要什么风格。

顾问模式：

用户不能在抽象风格词里做有效选择。先用真实材料做可见方案。

工作流：

1. 判断图片是否内容必需。进化 / 自然史主题，答案是必需。
2. 收集公共领域或有许可的图片；找不到就诚实占位。
3. 产出 3 个隔离方向：科学博物馆、编辑叙事、极简艺术参考。
4. 展示截图 / HTML。
5. 用户看见结果后选择。
6. 选定后再融合，不要一开始平均三种风格。

对应模式：真实材料先于设计；可见变体；独立视角；延迟综合。

## 示例 5：人物 / 主题 Skill

用户：做一个 Karpathy 关于 AI 教育的思维顾问 Skill。

顾问模式：

不要从模仿 tweet 开始。做一个基于公开来源、有边界的人物视角 Skill。

工作流：

1. 明确范围。
2. 收集 writings、talks/interviews、social posts、projects/decisions、timeline、external commentary。
3. 提取候选模型。
4. 用复现性 / 生成力 / 排他性过滤。
5. 构建 Skill：激活声明、disclaimer、Agentic Protocol、心智模型、启发式、表达 DNA、反模式、诚实边界、examples/evals。
6. 当前事实问题必须先研究再回答。

对应模式：蒸馏不是 quote-bank roleplay；fact-before-persona；诚实边界。

## 示例 6：改进已有 Skill

用户：我的 Skill 有时很好，有时输出不稳定。

顾问模式：

不要随机改。用 ratchet。

工作流：

1. 快照当前 Skill。
2. 写真实测试 prompts。
3. 跑 baseline 输出。
4. 评分：触发、任务成功、可执行性、失败处理、反模式避免、证据使用、格式遵守。
5. 找最弱维度。
6. 只改一个维度。
7. 独立评估。
8. 变好则保留，变差则回滚。
9. 平台期停止。

对应模式：Darwin ratchet；独立评审；单变量改进。

## 示例 7：Markdown 指南 → 分发产物

用户：我写了一份很长的 Markdown 指南，想做网页、PDF、DOCX。

顾问模式：

把 Markdown 当 source。根据受众选择产物。

路由：

- 在线阅读 / 分享：Markdown → 有主题的 HTML。
- 编辑 / 出版 / 客户审稿：Markdown → DOCX。
- 公开书籍式分发：PDF / README bundle。
- GitHub 项目：README 定位、章节地图、截图、license、examples。

对应模式：md 是源代码；产物是 build；分发打包。

## 示例 8：高风险发布动画

用户：给我们的 AI 文档工具做一个 90 秒 launch video。

顾问模式：

不要直接写 HTML 动画。高风险 motion 需要预制作。

工作流：

1. 写 director notes：一句话主张、受众、故事弧、视觉系统、字体/颜色/grid、运动语言、音效/BGM 计划、反 slop 清单。
2. 写 shot-by-shot storyboard：每镜包含 timecode、function、visual、type、animation、audio、chrome、anti-slop、why。
3. 如果有 voiceover，先写脚本并测 cue 时间；不要先做动画再配音。
4. 设计 1-2 个持续存在的视觉主角，让每个 cue 成为主角的位置 / 大小 / 形态 / 关系变化，避免“带配音的 PowerPoint”。
5. 做 BGM + SFX 双层音频计划：BGM 承载情绪，SFX 标记关键视觉 beat。
6. 渲染 / 检查关键帧。
7. 验证首尾帧、字体、图片、console 状态、旁白 cue、audio stream、最终导出。

对应模式：预制作、音频驱动动画、导出前验证。
