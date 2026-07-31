# 模型适配矩阵

核验日期：2026-07-31

## Google Veo 3.1 适配

- 官方五部分：摄影、主体、动作、环境、风格与氛围。
- 官方页面说明同步声音、参考素材、首尾帧和时间戳工作流。
- 对白、SFX、Ambient 按官方示例组织。
- 把功能是否可用与具体 Vertex AI/产品入口分开核验。

## Runway Gen-4 / 4.5 图生视频适配

- 输入图已经提供主体、构图、光线和风格。
- 文字几乎只聚焦主体动作、环境运动、摄影机、速度和方向。
- 官方建议简单、直接、正向表述；不要把长负面提示带入。
- 从基础动作开始，每次只添加一个元素。

## Adobe Firefly 视频适配

- 使用 Shot Type + Character + Action + Location + Aesthetic。
- 官方提醒主体数量过多可能导致混乱；复杂群像优先拆镜。
- 动作用具体动词和速度词。

## Seedance 2.0 适配

- 功能和输入形式依赖具体官方/第三方入口。
- 使用参考图、首尾帧、视频参考、音频或 `@` 标签前核验当前页面。
- 不把社区“万能公式”当官方保证。

## LTX-Video 适配

- 官方仓库建议按时间顺序、字面、具体地描述动作与场景。
- 从主动作开始，以连贯段落加入动作细节、外观、环境、摄影、光线和突发变化。
- 官方仓库建议保持在 200 词以内；具体 checkpoint 参数和许可证另行核验。

## 来源

- https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
- https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide
- https://help.runwayml.com/hc/en-us/articles/48324313115155-Image-to-Video-Prompting-Guide
- https://helpx.adobe.com/firefly/web/work-with-audio-and-video/work-with-video/writing-effective-text-prompts-for-video-generation.html
- https://www.volcengine.com/docs/82379/2222480?lang=zh
- https://github.com/Lightricks/LTX-Video
