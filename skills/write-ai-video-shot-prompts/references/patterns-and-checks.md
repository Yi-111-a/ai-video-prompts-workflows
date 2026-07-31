# 模板与检查

## 通用镜头规格

```yaml
shot_id:
generation_mode:
duration:
aspect_ratio:
subject:
start_state:
end_state:
primary_action:
camera:
environment_motion:
lighting_color:
audio:
continuity:
assumptions:
```

## 通用提示骨架

```text
{景别与摄影机}。{主体}从{起始状态}开始，{以速度和方向完成单一动作}，
最终停在{结束状态}。{环境对动作的自然反馈}。{光线、色彩与材质}。
{支持时加入对白、音效和环境声}。保持{连续性约束}。
```

## 图生视频精简骨架

```text
摄影机{运动或锁定方式}。主体{单一动作、方向、速度和结束姿态}。
{必要的环境反馈}。{必要时声明连续镜头或焦点变化}。
```

## 常见问题

| 症状 | 优先检查 |
|---|---|
| 主体几乎不动 | 是否重复了大量静态外观；动作是否具体 |
| 肢体融化 | 动作是否过多；起止姿态是否冲突；手是否被遮挡 |
| 镜头乱切 | 提示中是否包含多个场景、时间跃迁或多个景别 |
| 角色变样 | 输入参考是否稳定；是否在运动提示中重新描述身份 |
| 运镜与动作相反 | 图片是否带有矛盾的运动暗示；方向是否明确 |
| 结果不可诊断 | 是否一次改了多个变量 |

## 方法依据

- Runway 官方图生视频指南强调输入图负责构图、主体、光线与风格，文字主要聚焦运动。
- Google Cloud 的 Veo 3.1 指南给出摄影、主体、动作、环境、风格氛围五部分结构。
- Adobe Firefly 官方指南提供 Shot Type、Character、Action、Location、Aesthetic 结构。

链接统一维护在仓库根目录 `models/README.md`。
