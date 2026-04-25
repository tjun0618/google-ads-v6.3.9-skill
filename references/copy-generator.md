# 广告文案生成器 v3.4

> 版本: v3.4 | 2026-04-25
> v3.4升级: 新增生发/脱发YMYL品类专项禁用词替换表（EPC-30配套）
> v3.3升级: 新增三铁律（标题截断铁律、引号包裹铁律、品牌名铁律）；超28字符必须删减，绝不可附带警告输出
> v3.0升级: 新增情感触发型标题和转化导向描述

---

## 一、三铁律（绝对强制）

```
┌─────────────────────────────────────────────────────────────┐
│  🔴 铁律1: 标题截断铁律                                      │
│  任何生成的标题，必须在内部计算字符数。                        │
│  如果超过28个字符，必须强制删除单词或缩写                      │
│  （例如将Vitamin缩写为Vit，将Hyaluronic Acid缩写为HA）         │
│  直到字数 ≤ 28才能输出。绝不可输出附带"超限警告"的文本。       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  🔴 铁律2: 引号包裹铁律                                      │
│  词组匹配关键词必须是一个完整的语义单元并用双引号包裹           │
│  ✅ 正确: "dark circle eye cream vitamin k"                  │
│  ❌ 禁止: "dark circle" eye cream vitamin k（断裂格式）       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  🔴 铁律3: 品牌名铁律                                        │
│  只能使用官方品牌名（用户提供或官方来源）                       │
│  ✅ 从产品信息中获取的官方品牌名                               │
│  ❌ 禁止自创缩写或变体                                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、字符限制

```
标题: ≤ 28字符（安全余量）
描述: ≤ 85字符（安全余量）

字符计数规则:
- 普通字母/数字/空格: 每个计1字符
- 特殊字符 ★ — | . 等: 每个计1字符
```

---

## 三、标题生成规则（15个）

### 情感触发型模板（至少5个）

```
模板A: 痛点共鸣 — "Tired of Dark Circles?"
模板B: 效果承诺 — "See Results Fast"
模板C: 情感诉求 — "Feel Confident Again"
模板D: 反差对比 — "No More Dark Circles"
模板E: 掌控感 — "Take Control of Your Skin"
模板F: 紧迫+证明 — "4.5★ — Try Risk-Free"
```

---

## 四、描述生成规则（5个）

### 转化闭环三要素（至少2个描述必须包含）

```
转化闭环 = 情感触发 + 效果承诺 + 风险逆转

示例:
"Tired of dark circles? Peptide formula targets it. Easy 30-day returns. $49.99."
```

### 合规风险逆转

```
✅ 合规: "easy 30-day returns" / "free returns" / "try risk-free"
❌ 禁止: "money-back guarantee" / "full refund" / "satisfaction guaranteed"
```

---

## 五、效果承诺可信度

```
A级（有数据支撑）: 直接使用
B级（功能支撑）: 直接使用
C级（需限定语）: "helps reduce" 而非 "eliminates"
D级（禁止）: "100% guaranteed" / "permanently removes"
```

---

## 六、🔴 生发/脱发YMYL品类专项禁用词替换表（EPC-30）

**适用条件**：产品涉及生发/防脱/DHT/毛囊/头发健康相关品类时，文案层（标题+描述+扩展）必须强制执行此替换表。关键词层（搜索词）不受影响。

| 禁用词 | 替换词（文案层） | 备注 |
|--------|--------------|------|
| `Hair Growth` | `Hair Health` / `Hair Wellness` / `Hair Nourishment` | 核心高危词，15+次出现风险 |
| `Thicker Hair` | `Fuller Hair` / `Hair Volume Support` | 效果承诺 |
| `DHT Blocker` | `Saw Palmetto Formula` / `DHT Support` | 药物机制声明 |
| `Block DHT` | `Saw Palmetto Inside` / `Hormonal Balance Support` | 药理声明 |
| `Regrowth` | `Hair Renewal` / `Hair Nourishment` | 医学再生声明 |
| `Regrow` | `Renew` / `Nourish` | 医学再生声明 |
| `Proven` | `Customer-Rated` / `Research-Inspired` / `Trusted` | 绝对化声明 |
| `Clinically Supported` | `Research-Inspired` | 临床声明 |
| `Clinically Proven` | `Customer-Tested` / `Research-Inspired` | 临床声明 |
| `Hair Loss Supplement` | `Hair Wellness Formula` / `Hair Support Formula` | 治疗声明 |
| `Stop Hair Loss` | `Less Hair Shedding` / `Shedding Support` | 疾病疗效声明 |
| `Prevent Hair Loss` | `Protect Hair Follicles` | 预防疾病声明 |
| `Restore Hair` | `Help Revive Hair` / `Support Hair Volume` | 恢复声明 |
| `Restore Volume` | `Support Volume` / `Improve Volume` | 恢复声明 |
| `targets hair loss at the root` | `works from the inside out` | 诊断性疗效声明 |
| `supports regrowth` | `supports hair renewal` | 再生声明 |
| `helps manage DHT-related` | `features Saw Palmetto for shedding support` | 药理机制声明 |
| `X% of hair loss` | `common hair concerns` | 无来源数据声明 |
| `Stimulates Hair Follicles` | `Nourishes Hair Follicles` | 医学刺激声明 |
| `Alopecia` | 删除，改为`shedding` / `thinning hair` | 医学疾病名称 |

**✅ 安全可用词**（无需替换）：
- `Hair Shedding` / `helps reduce shedding`
- `Saw Palmetto` / `Biotin` / `Zinc` / `Keratin`（成分名称）
- `Hair Health Support` / `Hair Wellness Formula`
- `thinning hair` / `fine hair`
- `nourishes from within` / `supports hair health`

**执行时机**：Step 6文案生成完毕，EPC-26扫描后，EPC-30专项扫描前

---

*v3.4 | 2026-04-25 | 新增生发/脱发YMYL品类专项禁用词替换表（EPC-30配套）*
