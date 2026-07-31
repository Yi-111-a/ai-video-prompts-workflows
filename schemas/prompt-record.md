# 提示词记录格式

每条可公开复用的提示词使用以下字段。字段未知时写 `unknown`，不要猜测。

```yaml
id: stable-kebab-case-id
title: 中文标题
task: 这条提示词解决的具体任务
generation_mode: text-to-video | image-to-video | first-last-frame | reference-to-video | multi-shot | audio-video
model_family: generic | model-name
model_version: unknown
language: zh-CN
variables:
  - name
  - duration
prompt_template: |
  带 {变量} 的模板
negative_or_constraints: |
  只有目标模型明确支持时才写负面提示；否则写自然语言约束。
source:
  author: 作者或机构
  url: https://...
  evidence_status: official | creator-published | community-collected | derived | unverified
  license: SPDX 标识、许可名称或 unknown
  accessed: YYYY-MM-DD
validation:
  status: untested | structure-checked | generation-tested
  model: unknown
  notes: 限制、失败模式或结果位置
rights_notes: 肖像、声音、角色、品牌和素材使用边界
```

## 规则

- `prompt_template` 应保留变量，不要把一个案例伪装成万能模板。
- 来源于视频总结时，原链接指向视频，并标记 `creator-published` 或 `user-supplied-summary`。
- 本仓库自行归纳的模板标记 `derived`，同时列出启发来源。
- “4K”“60fps”“85mm”“负面提示词”等只有在模型确实解释这些字段时才作为参数；否则视为审美意图或删除。
- 只有实际生成过并保留模型、日期和输出证据，才能标记 `generation-tested`。
