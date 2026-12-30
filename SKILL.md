---
name: ad-creative-builder
description: "批量写广告素材：响应式搜索广告（RSA）标题/描述、钩子、卖点角度矩阵，并和落地页信息对齐。用户说「写一批广告素材」时用。"
metadata:
  version: "today.1"
  today:
    category: marketing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# ad-creative-builder（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要写一批广告标题和描述
- **用**：想扩角度、批量出钩子
- **用**：广告和落地页说的不一致
- **不用**：评估广告账户花费效率
- **不用**：写落地页
- **不用**：写自然流量文章

## 怎么做

1. 先读落地页/产品信息，提炼核心卖点。
2. 建角度矩阵：人群 × 痛点 × 利益点，避免全是同一个说法。
3. 产出素材：标题（多条、带关键词）、描述、钩子；按渠道字数限制截断。
4. 标出每条对应哪个角度、投给谁；没验证的效果预测不写。

## 规则

- 字数守渠道上限（如 RSA 标题 30 字符、描述 90 字符），给出时标注。
- 不编效果数据或「保证 ROI」。
- 素材要和落地页承诺一致。
