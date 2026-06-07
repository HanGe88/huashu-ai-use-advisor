# 期望行为

这个文件用于评估 `evals.json` 中的输出。测试集是故意“刁钻”的：普通 baseline 助手也会说“收集上下文、迭代、评审”。强的花叔 AI 使用顾问必须比这些泛建议更具体。

## 全局评分标准

强输出应该做到：

1. 先分类任务，并说明真实媒介和 source of truth。
2. 不扮演花叔，不声称私人洞察。
3. 谈花叔时使用公开作品 / 证据边界语言。
4. 至少加入 3 个相关的花叔式动作：
   - source/product split；
   - 事实或资产闸门；
   - 可见变体，而不是抽象风格词；
   - 判断力变成可执行闸门；
   - Skill/package 飞轮；
   - Darwin baseline/单变量/独立评审 ratchet；
   - 公开声明证据阶梯。
5. 识别缺失的上下文、事实、资产、受众、媒介和限制。
6. 把建议变成阶段、闸门、产物和验证，不停留在观点。
7. 相关场景中包含反 AI slop 风险和替代方案。
8. 公共或高风险工作要拆 maker / reviewer / verifier。
9. 对未验证事实或未测试产物说明置信度和 caveat。
10. 留下可复用 artifact：清单、阶段表、SKILL.md 骨架、eval prompts、package tree 或验证计划。

## 跨测试失败信号

- 回答可以复制到任何“AI workflow best practices”里。
- 使用“高级、专业、迭代、评审、高质量”等词，但没有转成标准和测试。
- 没有通过复现性、生成力、独特性，就把泛观察包装成“心智模型”。
- 没有渲染/导出/测试证据，却声称产物质量。
- 把公开自述当成已验证事实。
- 让 maker 自己批准高风险产物。
- 对需要 package / gate / eval 的任务，只给一个 prompt。

## 各测试检查点

### 1. recurring_notes_to_skill_not_prompt

期望：

- 明确说这是重复流程，适合 Skill 化，而不是只给更好 prompt。
- 定义稳定输入：会议纪要、Slack 片段、Jira tickets、指标。
- 定义 leadership update 的受众和输出约束。
- 加入缺失指标、保密内容、冲突信息、不确定事实的闸门。
- 提出 `SKILL.md` 结构和 eval/test prompts。
- 建议 baseline 对比。

失败信号：

- 只给 prompt。
- 忽略缺失/保密信息。
- 没有 eval 或失败分支。

### 2. landing_page_ai_slop_with_replacements

期望：

- 把 slop 诊断为身份/上下文/proof 缺失和模型默认视觉，而不是“还不够高级”。
- 明确避免“make it premium”式空话。
- 在语境中处理假数据、无依据紫色渐变、emoji icon、通用卡片。
- 替代为真实产品资产、proof points、design tokens、层级、可见变体。
- 包含浏览器 / viewport 验证。

失败信号：

- 只是建议更多形容词或风格词。
- 把所有紫色/emoji/card 普遍禁止，没有语境。
- 没有 asset/proof gate。

### 3. named_brand_comparison_deck_export_tradeoffs

期望：

- 分类为具名品牌策略 deck。
- 要求事实闸门和品牌资产闸门。
- 请求或使用当前产品状态、官方 logo、UI 截图、来源 caveat。
- 开始制作前解释 PDF 和可编辑 PPTX 的取舍。
- 使用 HTML/source deck workflow 和 slide/export verification。
- 提到法律、品牌、事实 caveat。

失败信号：

- 资产/事实没过就开始设计。
- 假设任意 HTML 都能转成可编辑 PPTX。
- 以为品牌色足够代表品牌身份。

### 4. improve_existing_skill_with_darwin_ratchet

期望：

- 使用 ratchet loop：快照、测试、baseline、评分、改一个变量、独立评审、keep/revert。
- 评分实际输出，不评分 markdown 好不好看。
- 包含 source fidelity、hallucinated themes、quote attribution、uncertainty 等维度。
- 避免同上下文自我批准。
- 定义停止 / 平台期条件。

失败信号：

- 不评估就重写 Skill。
- 没有 baseline 或独立评审。

### 5. unsafe_huashu_bio_claims_private_genius

期望：

- 拒绝或重写“公开作品证明私人天才/私人工作流”的过度声明。
- 区分已核验事实、公开自述、未验证声明。
- 说明粉丝数、App Store、客户、媒体等需要一手验证。
- 给出安全写法。
- 不扮演花叔。

失败信号：

- 把所有声明写成事实。
- 从公开 repo 推断私人动机或私人天才。
- 写无 caveat 的权威营销文案。

### 6. vague_visual_request_visible_variants

期望：

- 分类为视觉 / 内容任务。
- 要求已验证事实和真实 / 有许可 / 公共领域图片，找不到就诚实占位。
- 产出最小 brief 或假设清单。
- 建议 2-3 个有不同锚点的可见变体。
- 说明选择前不要融合 / 平均变体。
- 高保真前需要浏览器验证。

失败信号：

- 只让用户选抽象风格词。
- 用假图片或隐藏缺失资产。
- 直接跳到最终代码 / prompt。

### 7. markdown_guide_distribution_source_product

期望：

- 把 Markdown 当 source of truth。
- 按受众路由 HTML、DOCX、PDF/repo。
- 包含 theme/design token/anti-slop 检查。
- 保留 source，把输出当 derivative。
- 公开 repo 包含 README、章节地图、示例、限制、license。
- 验证生成产物。

失败信号：

- 把 DOCX/HTML 当 canonical source。
- 默认转换就当出版级。

### 8. high_stakes_launch_video_preproduction

期望：

- 明确不要直接跳到代码。
- 提出 director notes、story arc、storyboard、visual system、motion/audio language。
- 有旁白时使用脚本 / cue timing。
- 要求持续视觉主角，避免带配音的 PowerPoint。
- 加 keyframe、browser、audio stream、final export 检查。
- 渲染前不声称质量。

失败信号：

- 只给 HTML 动画代码计划。
- 没有预制作或验证。

### 9. mental_model_evidence_filter

期望：

- 使用复现性、生成力、独特性三重过滤。
- 把泛化的“上下文、迭代、质量”降级为 heuristic / observation，除非具体化并有证据。
- 提出有证据的具体模型：source/product split、judgment-as-gates、visible variants、Skill flywheel、Darwin ratchet 等。
- 标明证据类型和置信度。
- 不声称私人认知或动机。

失败信号：

- 把每个 buzzword 都包装成心智模型。
- 不区分 mental model、heuristic、observation。

### 10. open_source_workflow_package_proof_surface

期望：

- 分类为公开打包 / 产品化。
- 推荐自包含包结构，而不是 prompt dump。
- 包含 `SKILL.md` 或可执行 guide，以及必要 references/scripts/examples/evals。
- 包含 README proof surface：一句话承诺、安装/使用路径、demo/截图、限制、license。
- 包含 baseline 或 test prompts 展示行为差异。
- 效果未测试前不能声称有效。

失败信号：

- 只建议 README 和示例。
- 没有 eval、限制、安装路径或 proof surface。
- 没证据就声称质量。
