# 后置质量检查模块 (Post-Generation QA) v2.2

> 版本: v2.2 | 2026-04-25
> 用途: 广告方案生成完成后，强制执行质量检查
> v2.1新增: QA-22(YMYL成人身体改变) + QA-23(低评分展示) + QA-24(调研否定词) + QA-25(敏感品类出价)
> v2.2新增: QA-26(生发/脱发YMYL品类文案高危词全量扫描)

---

## QA 检查项

### QA-1: 价格一致性检查 🔴 致命
### QA-2: 广告组重复检测 🔴 高
### QA-3: 关键词真实性检查 🔴 高
### QA-4: 模板残留检测 🔴 致命
### QA-5: 否定关键词适配性 🟡 中
### QA-6: 字符限制与格式检查 🔴 致命
### QA-7: 情感触发覆盖检查 🔴 高
### QA-8: 转化闭环检查 🔴 高
### QA-9: 风险逆转措辞合规性 🔴 致命
### QA-10: 时间承诺合规性 🟡 中
### QA-17: 否定词卖点冲突检查 🔴 致命
### QA-18: 关键词格式Editor兼容检查 🔴 致命
### QA-19: 竞品对比措辞合规检查 🔴 高
### QA-20: 最高级用词禁令检查 🔴 高
### QA-21: 模糊时间承诺检查 🟡 中

### QA-22: YMYL成人身体改变声明检查 🔴 致命（v2.1新增）
**适用品类**：增高/减肥/丰胸/增肌/疾病治疗等YMYL品类
**执行方法**：
1. 判断产品是否属于YMYL品类
2. 如是，搜索成人组（AG8等）中包含"Grow Taller"/"Increase Height"/"Adult Height"的所有标题和描述
3. 检查是否存在"成人能增高"的直接声明

**执行证据格式**：
```
[执行证据] 产品品类: [品类] | 搜索成人增高声明: 命中X处 | 具体位置: [列出每处]
[判定] ✅ 通过 / 🔴 失败
[如失败] 修复方案：成人组全部替换为骨骼健康/营养补充定位
```

**合规替换规则**：
- ❌ "Grow Taller as an Adult" → ✅ "Bone Strength Support Adults"
- ❌ "Can Adults Grow Taller?" → ✅ "Calcium & Zinc for Adults"
- ❌ "Adult Height Growth Gummies" → ✅ "Adult Bone Support Gummies"

### QA-23: 低评分展示策略检查 🔴 高（v2.1新增）
**执行方法**：
1. 提取产品评分数据
2. 如评分 < 4.0★，搜索所有标题和描述中包含"★"或"star"的内容
3. 任何低于4.0★的评分展示 = 失败

**执行证据格式**：
```
[执行证据] 产品评分: X.X★ | 门槛判定: [低于/高于4.0] | 评分展示命中数: X处 | 具体位置: [列出]
[判定] ✅ 通过（评分≥4.0或无评分展示）/ 🔴 失败（评分<4.0且有展示）
[如失败] 修复方案：删除所有评分展示，替换为成分/信任背书
```

### QA-24: 调研流量否定词检查 🟡 中（v2.1新增）
**适用品类**：保健品/美容仪/声称特定效果的产品
**执行方法**：检查账户级否定词是否包含 `-reddit` / `-quora` / `-forum` / `-blog`

**执行证据格式**：
```
[执行证据] 检查调研类否定词覆盖: reddit[是/否] quora[是/否] forum[是/否] blog[是/否]
[判定] ✅ 通过（4项全覆盖）/ 🟡 部分（缺少X项）/ 🔴 失败（全部缺失）
[如缺失] 修复方案：在账户级否定词中补充缺失项
```

### QA-25: 敏感品类出价策略检查 🟡 中（v2.1新增）
**适用情形**：YMYL品类 + 评分<4.0★
**执行方法**：检查出价策略建议是否包含Manual CPC初始阶段

**执行证据格式**：
```
[执行证据] YMYL品类: [是/否] | 评分低于4.0: [是/否] | 出价策略: [列出]
[判定] ✅ 通过（包含Manual CPC初始阶段）/ 🟡 需补充
[如需补充] 在方案中添加敏感品类出价策略说明
```

### QA-26: 生发/脱发YMYL品类文案高危词全量扫描 🔴 致命（v2.2新增）
**适用品类**：生发/防脱/DHT阻断/毛囊修复/头皮护理等所有生发相关保健品/补充剂
**触发条件**：产品与"脱发/生发/DHT/头发健康"相关时，此检查项为强制必做

**执行方法**：
1. 判断产品是否涉及生发/防脱品类
2. 如是，在所有标题和描述（不含关键词层）中搜索以下高危词：
   - `Hair Growth`（15+次风险词）
   - `Thicker Hair`
   - `DHT Blocker` / `Block DHT`
   - `Regrowth` / `Regrow`
   - `Proven`（单独使用时）
   - `Clinically Supported` / `Clinically Proven`
   - `Hair Loss Supplement`
   - `Stop Hair Loss` / `Prevent Hair Loss`
   - `Restore Hair` / `Restore Volume`
   - `targets hair loss`
   - `Alopecia`
   - `Stimulates Hair Follicles`
   - `X% of hair loss`（如"95% of hair loss"）
3. 统计所有命中项，每项提供具体位置（AG名称 + 标题/描述序号）

**执行证据格式**：
```
[执行证据]
  产品品类: [生发相关/不适用]
  高危词扫描结果:
    - "Hair Growth": 命中X处（文案层） | 位置: [列出每处AG+标题编号]
    - "DHT Blocker": 命中X处 | 位置: [列出]
    - "Thicker Hair": 命中X处 | 位置: [列出]
    - "Proven": 命中X处 | 位置: [列出]
    - "Regrowth": 命中X处 | 位置: [列出]
    - "Clinically Supported": 命中X处 | 位置: [列出]
    - 其余高危词: 命中0处
[判定] ✅ 通过（文案层0命中）/ 🔴 失败（文案层存在命中）
[如失败] 按EPC-30替换表逐一修复：Hair Growth→Hair Health，DHT Blocker→Saw Palmetto Formula，
         Regrowth→Hair Renewal，Proven→Customer-Rated，Clinically Supported→Research-Inspired
[注意] 关键词层（搜索词）保留原词不修改，只修改标题+描述+扩展文案
```

**违规后果**：生发品类广告拒登 + 账户政策警告 + 多次违规账户暂停

---

## 合规风险逆转

```
✅ 合规: "easy 30-day returns" / "free returns" / "try risk-free"
❌ 禁止: "money-back guarantee" / "full refund" / "satisfaction guaranteed"
```

---

*v2.2 | 2026-04-25 | 新增QA-26生发/脱发YMYL品类文案高危词全量扫描（EPC-30配套）*
