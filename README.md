# Google Ads Skill v6.3

**版本**: v6.3.10 | **日期**: 2026-04-23

亚马逊联盟营销专用 Google Ads 广告创建技能。基于用户旅程的专业级广告创建方案。

## 主要功能

- 3 Campaign / 9 Ad Group 结构（品牌 + 品类 + 痛点）
- 关键词匹配类型：精确 [keyword]、词组 "keyword"、广泛 +keyword
- 清洁版 Ready-To-Use 输出格式
- 完整合规检查（风险逆转措辞、时间承诺、社会证明等）

## 核心规则亮点

| 规则 | 内容 |
|------|------|
| EPC-26 | YMYL效果词强制软化（stops/curbs/End Binge 等词禁用） |
| EPC-27 | Sitelinks 两段式格式 |
| EPC-28 | 三阶段出价策略 |

## 文件结构

```
google-ads-v6.3/
├── SKILL.md                    # 核心技能文件
└── references/
    ├── copy-generator.md        # 文案生成器
    ├── keyword-engine.md        # 关键词引擎
    ├── negative-keywords.md     # 否定关键词
    ├── product-category-analyzer.md  # 品类分析
    └── qa-checker.md           # 质量检查
```

## 触发词

"google-ads-v6.3" / "谷歌广告6.3" / "v6.3广告技能"

## 使用方式

在 WorkBuddy 中输入触发词即可激活技能。

## 更新日志

- **v6.3.10** (2026-04-23): 新增EPC-26/27/28规则
- **v6.3.9** (2026-04-22): 初始备份版本

---
Author: tjun0618 | https://github.com/tjun0618
