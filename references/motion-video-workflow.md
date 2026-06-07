# Motion / Video 工作流

这个 reference 用于高风险动画、launch video、带解说视频、公开发布 demo。它不是让本 Skill 变成 `huashu-design` 的动画执行器，而是把公开作品中可观察到的 motion 判断，转成 AI 工作流顾问可复用的闸门。

证据边界：以下模式来自本地公开仓库 `huashu-design` 的 `SKILL.md`、`references/launch-film-director-notes.md`、`references/voiceover-pipeline.md`、`references/animation-best-practices.md`、`references/animation-pitfalls.md`、`references/audio-design-rules.md`、`references/video-export.md`。这能支撑“公开作品呈现出的工作流”，不能证明私人创作过程。

## 何时触发

用户提到这些词时，优先用本工作流：

- launch video / launch film / 产品发布动画 / 品牌宣传片 / hero animation / trailer；
- CEO、公开展示、发布会、B 站、X、官网首屏、宣传片；
- 60-90 秒或更长的动画；
- 带旁白、解说、音轨、BGM、SFX；
- “能不能直接让 agent 写 HTML 动画？”

反触发：如果只是一个很短的 loading 动效、按钮 hover、内部低风险 demo，不要过度工程化；给轻量动画 brief 和验证清单即可。

## 一句话原则

高风险 motion 不是“先写 HTML 再调好看”，而是：

```text
Director notes → story arc → storyboard / shot list → visual system → audio / cue plan → HTML motion source → keyframe verification → browser render → video/audio export verification
```

没有预制作，就会变成“带配音的 PowerPoint”：每段是独立 slide，靠 fade 切换，画面和声音只是并排存在，没有连续运动叙事。

## 预制作闸门

进入代码前，至少要过这 6 个闸门：

| 闸门 | 必须回答 | 失败时怎么做 |
|---|---|---|
| Thesis | 观众看完只记住哪一句？ | 先写一句话主张，不写动画 |
| Audience | CEO / 客户 / 开发者 / 投资人分别要看见什么？ | 拆受众承诺，删除无关镜头 |
| Story arc | setup → escalation → payoff 如何推进？climax 在第几秒？ | 先画 3 幕情绪曲线 |
| Visual system | 色彩、字体、grid、运动语言、chrome 元素从哪里来？ | 先做 design tokens，不在 HTML 里临时发明 |
| Hero element | 哪 1-2 个视觉主角从头到尾贯穿？它们如何 morph？ | 答不上就不能写代码 |
| Audio plan | 有无旁白、BGM、SFX；cue 和视觉 beat 如何对齐？ | 先写 cue sheet，不做无声半成品 |

## Director notes 模板

高规格 launch film 的 source of truth 应该是 director notes，而不是 HTML。

```markdown
# Director Notes

## 1. Director's Statement
- 这支片不是什么：
- 核心 thesis：
- 视觉参照：
- 三类观众承诺：
- 节奏哲学 / climax 时间：
- Anti-slop checklist：

## 2. Visual System
- 色板 / 功能 / 占比上限：
- 字体层级：
- Grid / 安全区：
- Motion language：easing、duration、stagger、hold
- Chrome 元素：
- Audio system：BGM 走向、SFX 字典、音量和频段：

## 3. Story Arc
- Act I setup：
- Act II escalation：
- Act III payoff：
- 情绪曲线：

## 4. Shot-by-shot Storyboard
### SHOT 01 · [name]
- Timecode：
- Function：
- Visual：
- Type：
- Animation：
- Audio：
- Chrome：
- Anti-slop：
- Why：

## 5. Production Manifest
- 字体 / assets / CSS variables：
- 关键帧验证时间码：
- 录制参数：
- 音频混合与 audio stream 验证：
- 交付物：mp4 / 60fps / gif / poster / source / shot-list
```

## 带解说 / 旁白时的铁律

带解说的动画不是“动画做好后再配音”。正确顺序是：

```text
解说稿 Markdown → TTS / 录音 → 实测 timeline / cue → 按 cue 做画面 → 混音 → 验证音轨
```

必须避免：

- 每个 scene 独立 layout；
- scene 之间整页 opacity fade；
- cue 只是让文字 fade-up；
- 画面只是跟着旁白换页；
- 有 BGM 但没有 SFX，或者有画面但没有 audio stream 验证。

必须要求：

- 1-2 个 hero element 从开头贯穿到结尾；
- 每个 cue 是 hero 的状态变化：位置、大小、形态、颜色、透视、关系；
- scene 边界存在于脚本里，不应该在画面里硬切；
- 任意一帧都有底层运动：呼吸、漂移、parallax、camera pan；
- 字幕 / 数据卡 / 辅助元素服务 hero，不抢主角。

## Motion 质量闸门

| 维度 | 通过标准 | 失败信号 |
|---|---|---|
| 连续性 | 视觉主角跨 scene 持续存在并 morph | 一页页 fade，像 Keynote |
| 节奏 | Slow → Fast → Boom → Stop，有 hold 和 climax | 匀速播完，无峰值 |
| 物理感 | expo / overshoot / spring，有重量和落点 | linear / 默认 ease / 元素飘 |
| 信息礼让 | 关键信息出现前后有 300-500ms 让观众看见 | 信息一直涌入 |
| 音画关系 | SFX 对齐关键视觉 beat，BGM 承载情绪 | 只铺 BGM 或完全无声 |
| 可验证性 | 有关键帧时间码、浏览器检查、最终文件检查 | 只说“应该不错” |

## 验证清单

没有跑完这些检查前，只能说“未验证”：

```markdown
## Keyframe verification
- [ ] 0s 首帧不是空白 / loading
- [ ] thesis 第一次出现时清晰可读
- [ ] climax 帧有视觉记忆点
- [ ] logo / slogan reveal 帧稳定 hold
- [ ] 最后一帧不是半截动画或 fade-out 中间态

## Browser verification
- [ ] 浏览器完整播放一遍
- [ ] console 无错误
- [ ] 字体 / 图片 / emoji / logo 正常
- [ ] 16:9 目标 viewport 无 overflow
- [ ] 调试 chrome / progress bar 不污染录屏

## Audio verification
- [ ] 有 audio stream
- [ ] 旁白 cue 和画面 beat 对齐
- [ ] BGM 不盖过旁白
- [ ] SFX 只打关键 beat，不填满所有动作
- [ ] 结尾 fade / hold 自然

## Export verification
- [ ] MP4 可播放
- [ ] 如需 60fps，目标播放器实测
- [ ] GIF / poster / source 文件齐全
- [ ] 第三方品牌素材和水印 / 非官方声明符合语境
```

## 顾问回答时要留下的 artifact

至少给用户一个：

- director notes 模板；
- shot-by-shot storyboard 表；
- hero element continuity plan；
- cue sheet；
- keyframe verification table；
- source/product pipeline；
- roles：Director / Motion maker / Audio / Verifier。

## 反模式速查

| 反模式 | 替代 |
|---|---|
| 直接让 agent 写 HTML 动画 | 先 director notes 和 storyboard |
| 每个场景一张独立 slide | 1-2 个 hero element 连续 morph |
| 动画完成后再配音 | 先解说稿和实测 cue，再驱动画面 |
| 无声动画当成品 | BGM + SFX 或明确无声策略，并验证 audio stream |
| 导出后才检查 | 先关键帧 / 浏览器验证，再导出 |
| 只说 Apple 感 / 高级感 | 指明具体视觉参照和学到的技术 |
