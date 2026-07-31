---
name: edit-video-from-transcript
description: 从带时间码的转录稿和原始视频素材建立纸面剪辑、精选段落、时间线、字幕、补画面、音频处理与技术 QA，适用于访谈、播客、口播、教程和长视频拆短。Use when editing footage based on what was said, removing repetition and filler, finding hooks and clips, generating captions, planning B-roll, or handing an edit decision list to any video editor without depending on a specific tool.
---

# 根据转录稿剪辑视频

转录稿决定内容，原始音视频决定真实切点。不要只凭文字时间码裁切而不回看声音和画面。

## 读取参考

需要精选表、纸面剪辑、字幕和 QA 字段时，读取 [references/transcript-edit-map.md](references/transcript-edit-map.md)。

## 交付物

1. `source-inventory`：素材、时长、轨道、转录质量和权利。
2. `selects`：保留句、时间码、功能、置信度和上下文。
3. `paper-edit`：按叙事顺序排列的完整口语稿。
4. `edit-decision-list`：源入点/出点、时间线位置、转场和音频处理。
5. `broll-plan`：需要补画面的语义、时长和权利来源。
6. `caption-file-plan`：字幕文本、断句、说话人和安全区。
7. `qa-report`：内容、同步、音频、画面和导出检查。

## 工作流

### 1. 审计输入

确认转录是否包含可靠时间码、说话人和非语言事件。抽查开头、中段、结尾，估算时间漂移。机器转录的姓名、数字和专有词必须核对。

### 2. 提取精选

为候选段落标记：

- 观点或故事功能
- 是否能脱离上下文
- 前后需要保留的呼吸
- 事实核验状态
- 情绪或视觉价值

不要因为句子“像金句”就切掉必要条件。

### 3. 做纸面剪辑

先排列完整思想，再压缩重复、口头禅、支线和沉默。保留自然呼吸，避免把每个空隙都剪掉。

重排原话时不得改变说话者含义。跨句拼接可能造成误导时保留原顺序或加清晰说明。

### 4. 设计画面覆盖

只有跳切影响观看或需要证据时加入 B-roll、屏幕录制、图示、字幕强调或反应镜头。补画面应支持正在说的具体名词或动作，不做无关装饰。

### 5. 处理字幕

字幕按语义断句，时间跟随真实发声。核对专名、数字、否定词和多说话人。重要文字保持在平台安全区内。

### 6. 处理音频

- 切点前后保留短交叉淡化。
- 统一对白响度与底噪观感。
- 补房间底避免静音洞。
- 音乐不覆盖关键信息。
- 明显修复失败时保留自然声音，不制造金属伪影。

### 7. 回看与导出 QA

至少检查：

- 每个切点前后
- 字幕同步
- 姓名、数字和引语
- 黑帧、重复帧、冻结帧
- 音频爆点、突降和声画不同步
- 画幅、分辨率、帧率、声道与目标平台

## 来源边界

结构受到 Browser Use 的 MIT 项目 `video-use` 和 Corey Haines 的 MIT `marketingskills` 启发，已抽象为编辑器无关流程。来源见仓库根目录 `ATTRIBUTIONS.md`。
