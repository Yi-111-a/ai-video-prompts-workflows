# 模型适配索引

核验日期：2026-07-31

同一条“万能提示词”不会在所有视频模型上保持同样效果。先写通用镜头意图，再按目标模型和输入模式做删改。

| 模型或模型族 | 官方提示重点 | 本仓库适配结论 |
|---|---|---|
| Google Veo 3.1 | 摄影 + 主体 + 动作 + 环境 + 风格；支持同步声音、参考素材、首尾帧和时间戳工作流 | 可保留较完整场景描述，并按功能加入对白、音效、参考素材或时间段 |
| Runway Gen-4/4.5 图生视频 | 输入图负责构图与风格；文字主要描述主体、环境和摄影机运动；建议正向、简单、逐项迭代 | 删除重复外观和长负面词，优先写一个清晰运动 |
| Adobe Firefly Video | Shot Type + Character + Action + Location + Aesthetic；主体不宜过多 | 适合五段式场景描述，并主动降低同镜头主体数量 |
| Seedance 2.0 | 以当前官方产品文档的实际输入能力为准 | 参考图标签、多素材、首尾帧、音频等都必须按所在平台重新核验 |
| LTX-Video | 按时间顺序、字面、具体地写动作、外观、摄影和环境；官方仓库建议控制在 200 词内 | 改写成连续段落，从主动作开始，不堆无关风格词 |

## 官方来源

- [Google Cloud：Veo 3.1 提示指南](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)  
  `official`。页面给出五段公式，并说明声音、首尾帧、参考素材与时间戳工作流。
- [Runway：Gen-4 Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide)  
  `official`。建议提示词保持简单、聚焦运动、使用正向表述。
- [Runway：Image to Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/48324313115155-Image-to-Video-Prompting-Guide)  
  `official`。明确指出输入图已经提供构图、主体、光线与风格。
- [Adobe：Writing effective text prompts for video generation](https://helpx.adobe.com/firefly/web/work-with-audio-and-video/work-with-video/writing-effective-text-prompts-for-video-generation.html)  
  `official`。提供五段结构，并提醒过多主体可能造成混乱。
- [火山引擎：视频生成官方文档](https://www.volcengine.com/docs/82379/2222480?lang=zh)  
  `official`。动态页面可能随产品版本变化，使用前重新核验参数。
- [Lightricks：LTX-Video 官方仓库](https://github.com/Lightricks/LTX-Video)  
  `official`。仓库包含提示工程与参数说明；模型和许可证应按具体 checkpoint 核对。

## 适配纪律

1. 先确认 `model_version` 和 `generation_mode`。
2. 官方没有声明支持的语法，不写成确定能力。
3. 平台包装层可能与底层模型不同，不能只看模型名。
4. 把分辨率、时长、帧率放在设置字段；只有平台要求时才塞进正文。
5. 将“不出现 X”改成可观察的正向状态，除非目标模型有明确负面提示入口。
6. 每次只改变一个变量并记录结果，避免无法判断是哪一项生效。
