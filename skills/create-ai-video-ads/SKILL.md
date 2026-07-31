---
name: create-ai-video-ads
description: 从产品事实、受众、平台、目标和素材出发设计 AI 视频广告，覆盖创意简报、开场钩子、问题与利益表达、产品证明、分镜、镜头提示、声音、CTA、声明核验和 A/B 测试。Use when producing product ads, UGC-style commercials, social video campaigns, launch videos, direct-response creatives, or multiple testable ad variants without inventing product claims.
---

# 制作 AI 视频广告

广告先建立真实承诺，再设计注意力。未经证据支持的产品效果、用户评价、价格、认证和对比结论都不能补写。

## 读取参考

需要简报、Hook、脚本结构、镜头表和质量检查时，读取 [references/ad-blueprints.md](references/ad-blueprints.md)。

## 交付物

1. `claim-ledger`：允许、受限、禁止和待核验的声明。
2. `creative-brief`：目标、受众、场景、障碍、单一承诺和 CTA。
3. `concepts`：至少三个机制不同的创意方向。
4. `script-and-storyboard`：台词、屏幕信息、动作、镜头和声音。
5. `prompt-pack`：逐镜通用提示及模型适配版。
6. `variant-matrix`：一次只改变 Hook、证明、形式或 CTA 中一项。
7. `qa-report`：品牌、事实、可读性、连续性和平台适配。

## 工作流

### 1. 建立产品事实

只使用用户提供或权威来源可核验的：

- 产品是什么
- 面向谁
- 使用方式
- 可证明利益
- 价格和优惠期限
- 法定或平台要求的说明
- 禁止出现的竞争、健康、金融或性能声明

将未知字段保留为变量。

### 2. 写单一广告承诺

用一句话完成：

```text
帮助{具体受众}在{具体情境}实现{可证明结果}，因为{产品机制或证据}。
```

一条短广告只承担一个主要承诺。

### 3. 设计多个 Hook

Hook 可以是问题、反常动作、视觉证明、结果先行、人物困境或信息缺口。不要只换第一句台词；让视觉机制真正不同。

### 4. 选择脚本结构

根据目标选择：

- `problem-agitate-solve`
- `before-after-bridge`
- `demonstration-proof`
- `founder-story`
- `testimonial-style`，必须明确演员/合成身份且不伪造真实评价
- `ugc-routine`

### 5. 建立分镜

每镜记录功能、主体、单动作、产品位置、屏幕文字、台词、声音和转场。产品外观、包装文字和用法必须跨镜稳定。

生成模型不可靠地生成小字时，将文案留给后期，不要求模型在产品包装或屏幕上生成精确文字。

### 6. 生成镜头提示

调用 `$write-ai-video-shot-prompts`。有参考广告时先调用 `$reverse-engineer-reference-videos`，只学习机制。

### 7. 设计 A/B 测试

基线版锁定其余内容，一次只改变：

- Hook
- 问题框架
- 产品证明
- 主持人形式
- CTA

为每个变体写假设和判断指标。

### 8. 验收

- 前几秒能看懂“给谁、发生什么”。
- 产品在需要时清晰可见。
- 画面证明与口播承诺一致。
- CTA 具体且与落地页匹配。
- 不含虚构评论、效果、认证或倒计时。
- 字幕、品牌名和免责声明可读。

## 来源边界

本 Skill 的结构受 Creatify AI 的 MIT 广告 Skill 和公开营销工作流启发，已移除供应商绑定和易过时模型排名。来源见仓库根目录 `ATTRIBUTIONS.md`。
