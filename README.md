# today-ad-creative-builder

```yaml
skill: ad-creative-builder
repo: https://github.com/AlibabaDamo888/today-ad-creative-builder
for: Today (todayai.cn) local skill
category: marketing
what: "批量写广告素材：响应式搜索广告（RSA）标题/描述、钩子、卖点角度矩阵，并和落地页信息对齐。"
use_when:
  - "要写一批广告标题和描述"
  - "想扩角度、批量出钩子"
  - "广告和落地页说的不一致"
not_for:
  - "评估广告账户花费效率"
  - "写落地页"
  - "写自然流量文章"
triggers:
  - "写一批广告素材"
  - "出 RSA 标题"
  - "想几个广告钩子"
  - "广告文案没思路"
skill_path: ~/.today/skills/user/ad-creative-builder/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-ad-creative-builder.git ~/.today/skills/user/ad-creative-builder
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "产品/落地页信息、投放渠道与人群"
output: "RSA 素材 + 角度矩阵 + 钩子"
runtime: "纯提示词"
upstream: https://github.com/aaron-he-zhu/aaron-marketing-skills
upstream_stars: "3330"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)（2026-12-28：3330 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-ad-creative-builder.git ~/.today/skills/user/ad-creative-builder
```

「按这个落地页写 15 条 RSA 标题和 4 条描述」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/ad-format-specs.md
references/angle-matrix.md
references/humanizer-slop.md
references/roas-benchmark.md
references/skill-contract.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
