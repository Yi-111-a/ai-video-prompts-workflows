# 自动化流水线蓝图

## 原则

自动化负责搬运结构化数据和减少重复操作，人工负责主题伦理、事实、角色锁定、敏感画面和最终成片。任何模型或平台都只是可替换节点。

## 节点顺序

```text
主题输入
→ 项目卡与风险分类
→ 文案候选
→ 人工选题/事实审核
→ 旁白单元
→ 分镜与提示词
→ 角色/风格资产锁
→ 分批图片生成
→ 人工图片审核
→ 旁白生成与时间码
→ 时间线清单
→ 字幕/声音/轻运镜
→ 成片审核与导出
```

## 核心数据对象

### project

```json
{
  "project_id": "life-001",
  "topic": "",
  "aspect_ratio": "16:9",
  "target_duration_sec": 180,
  "perspective": "second-person",
  "story_status": "fictional",
  "sensitive_topics": [],
  "state": "draft"
}
```

### narration_unit

```json
{
  "unit_id": "u001",
  "stage_id": "stage-01",
  "text": "",
  "story_function": "setup",
  "fact_status": "fictional-setting",
  "pause_after_sec": 0.3,
  "actual_duration_sec": null
}
```

### shot

```json
{
  "shot_id": "s001",
  "unit_ids": ["u001"],
  "character_version": "char-main-stage01-v1",
  "environment_version": "env-home-night-v1",
  "visual_prompt": "",
  "continuity": [],
  "image_status": "planned",
  "selected_asset": null
}
```

## 状态机

```text
draft → review → locked → generating → selected → timeline-ready → exported
```

审核未通过时返回上一步并创建新版本，不覆盖 `locked` 资产。

## 手动版映射

- 表格或文档保存 `project`、`narration_unit` 和 `shot`。
- 按批次复制提示词并下载图片。
- 用旁白实际波形手动填写时长。
- 按时间线表导入任意剪辑软件。

## API/工作流版映射

- 文本节点输出严格 JSON，不直接输出长篇自由文本给下游。
- 图片节点按 `batch_id` 运行，并等待人工审核信号。
- 旁白节点返回音频文件和逐句时间码；没有时间码时先做语音转录对齐。
- 时间线节点只生成编辑决策数据，不假定特定剪辑软件格式。
- 导出前必须经过内容、事实、图片和音频四项人工审核。

## 错误处理

| 错误 | 处理 |
|---|---|
| 文案重复或因果断裂 | 退回文案节点，只重写失败阶段 |
| 主角变脸 | 退回资产锁或单镜图片节点 |
| 图片与旁白不匹配 | 重写可见画面，不改旁白事实 |
| 敏感画面越界 | 删除候选并收紧画面白名单 |
| 旁白时长超目标 | 精简重复信息，不能只强行加速 |
| 时间线漂移 | 以真实音频时间码重建对齐 |

## 批处理约束

- 每批图片完成后暂停等待审核。
- 不合格项只重试对应 `shot_id`。
- 保存提示版本、模型版本、日期和选择理由。
- 达到预算上限时停止并报告，不静默降低质量。
- 没有人工确认时不自动发布到平台。
