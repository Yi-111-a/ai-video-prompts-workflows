# AI 视频提示词与工作流仓库

一个面向创作者与 AI 代理的中文知识库，收录可复用的 AI 视频提示词、通用工作流、模型适配说明和有出处的创作者案例。

本仓库的重点不是堆积“神奇咒语”，而是把一条视频从创意、资产、分镜、关键帧、运动、声音到剪辑的决策过程整理成可以重复执行、检查和改进的 Skill。

## 快速入口

| 你想做什么 | 从这里开始 |
|---|---|
| 保持角色、道具和场景一致 | [`design-consistent-video-assets`](skills/design-consistent-video-assets/SKILL.md) |
| 写单镜头视频提示词 | [`write-ai-video-shot-prompts`](skills/write-ai-video-shot-prompts/SKILL.md) |
| 用首尾帧生成稳定动作 | [`animate-between-keyframes`](skills/animate-between-keyframes/SKILL.md) |
| 拆解参考视频但不照搬 | [`reverse-engineer-reference-videos`](skills/reverse-engineer-reference-videos/SKILL.md) |
| 先做分镜再制作完整短片 | [`produce-storyboard-first-ai-films`](skills/produce-storyboard-first-ai-films/SKILL.md) |
| 设计对白、环境声和音效 | [`direct-video-dialogue-and-sound`](skills/direct-video-dialogue-and-sound/SKILL.md) |
| 制作 AI 视频广告 | [`create-ai-video-ads`](skills/create-ai-video-ads/SKILL.md) |
| 根据转录稿剪辑视频 | [`edit-video-from-transcript`](skills/edit-video-from-transcript/SKILL.md) |
| 把提示词改写给不同模型 | [`adapt-prompts-across-video-models`](skills/adapt-prompts-across-video-models/SKILL.md) |
| 奶龙进入经典名画 | [`create-nailong-masterpiece-prompts`](skills/create-nailong-masterpiece-prompts/SKILL.md) |
| 第一人称亲情催泪短片 | [`create-first-person-tearjerker-videos`](skills/create-first-person-tearjerker-videos/SKILL.md) |

完整 Skill 清单见 [`catalog/skills.md`](catalog/skills.md)，创作者与教程来源见 [`catalog/creators-and-tutorials.md`](catalog/creators-and-tutorials.md)，模型官方指南见 [`models/README.md`](models/README.md)。

## 仓库结构

```text
skills/      可直接交给 AI 代理执行的通用工作流
prompts/     可复制、可填写、带来源状态的提示词模板
models/      各模型的官方提示规律与适配差异
catalog/     创作者、教程、外部 Skill 和来源审计
schemas/     提示词与来源记录格式
```

## 收录原则

1. **来源可追溯**：作者、原始链接、访问日期和证据状态必须存在。
2. **事实与转述分开**：官方文档、作者自述、视频摘要和本仓库推导分别标记。
3. **先通用后适配**：核心 Skill 不绑定具体产品；模型语法放进适配层。
4. **不把参数当真理**：分辨率、帧率、镜头型号、负面词是否生效取决于模型。
5. **不冒充实测**：没有实际生成结果时标记 `未实测`，不能写成“已验证有效”。
6. **尊重许可与人格权**：不批量搬运来源不明的提示词，不克隆未经许可的肖像、声音或品牌素材。

证据状态、授权规则和收录字段详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 如何使用 Skill

把某个 `skills/<名称>/` 文件夹放入支持 Skill 的代理环境，或直接要求代理读取其中的 `SKILL.md`。例如：

```text
Use $write-ai-video-shot-prompts to turn this storyboard into image-to-video prompts.
```

每个 Skill 的主文件只保留执行步骤，详细模板与检查表放在同目录的 `references/` 中。

## 许可

本仓库原创文字默认采用 CC BY 4.0；原创脚本如未来加入则采用 MIT。第三方材料仍受其原许可约束，本仓库不会通过汇编重新授权。详见 [`LICENSE.md`](LICENSE.md) 与 [`ATTRIBUTIONS.md`](ATTRIBUTIONS.md)。

## 免责声明

链接、播放量、模型功能和产品状态会变化。目录中的日期表示核验快照，不等于长期保证。涉及版权、商标、肖像、声音、广告声明或平台规则时，请在发布前自行核验目标地区和平台的最新要求。
