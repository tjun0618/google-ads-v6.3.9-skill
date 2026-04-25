---
name: google-ads-v6.3
description: Google Ads广告创建技能v6.3 - 专为亚马逊联盟营销设计，基于用户旅程的专业级Google Ads广告创建。触发词：谷歌广告、Google Ads、广告投放、广告组、关键词、广告标题、广告文案
---

# Google Ads Creation Skill v6.3

> 版本: v6.3.12 | 2026-04-25
> Darwin优化：检查点(0.5/3.5)、边界条件、步骤I/O、否定词审核(4.5)、语义审核(5.5)、重复关键词审核(5.75)、标题差异化(Step 6)、品类词情感触发(Step 6)、痛点词品牌绑定(Step 6)、CTA多样化(Step 6)、价格透明度(Step 6)、QA-14/15/16/17新增、QA虚假通过修复(v6.3.5)、QA执行流程线性化(v6.3.6)、内容重复修复(v6.3.6)
> v6.3.7: EPC-18关键词Editor兼容 + EPC-19竞品对比合规 + EPC-20最高级禁令 + EPC-21模糊时间承诺
> v6.3.8: 28字符预算分配速查表 + keyword-engine v2.3一致性修复
> v6.3.9: EPC-22 YMYL品类合规 + EPC-23低评分策略 + EPC-24调研流量否定词 + EPC-25敏感品类出价策略
> v6.3.10: EPC-26 YMYL效果词强制软化铁律（stops/curbs/End Binge禁令）+ EPC-27 Sitelinks两段式格式铁律 + EPC-28 三阶段出价策略强制输出
> v6.3.11: EPC-29 跨Campaign语义重叠检测（AG封存/融合机制）
> v6.3.12: EPC-30 生发/脱发YMYL品类文案层高危词全量替换铁律

## 核心升级（v6.3 vs v6.0）

| 升级项 | v6.0 | v6.3 |
|--------|------|------|
| 标题截断 | 无强制 | 🔴 **截断铁律**：超28字符必须删减 |
| 引号包裹 | 无强制 | 🔴 **包裹铁律**：词组匹配必须完整语义单元 |
| 品牌名 | 可自创 | 🔴 **品牌名铁律**：仅限官方品牌名 |
| 超限处理 | 可附警告 | 🔴 **绝对禁止输出超限文本** |

---

## 完整工作流程

```
Step 0: 接收产品信息
  输入: 用户提供的商品信息（名称/价格/品牌/ASIN/评分等）
  输出: 结构化的产品信息摘要

Step 0.5: 【用户确认】需求澄清（见下方检查点说明）
  输入: 产品信息摘要
  输出: 用户确认的完整需求

Step 1: 产品品类智能分析（references/product-category-analyzer.md）
  输入: 产品信息摘要
  输出: 品类类型判断（痛点驱动/礼品驱动/效果驱动）

Step 2: 盈利可行性评估
  输入: 价格×佣金率
  输出: 盈亏平衡CPA、安全目标CPA、可行性评级

Step 3: 确定账户结构
  输入: 品类分析结果
  输出: Campaign列表（品牌/品类/痛点等主题）

Step 3.5: 【用户确认】账户结构确认（见下方检查点说明）
  输入: Campaign结构概览
  输出: 用户确认的账户结构

Step 4: 生成否定关键词（references/negative-keywords.md）
  输入: 品类类型、账户结构
  输出: 三层否定关键词（账户级/系列级/广告组级）

Step 4.5: 【自动检查】否定关键词完整性审核
  输入: Step 4生成的否定关键词 + 产品核心卖点列表
  检查: 必须包含以下常见否定词族:
    - -homemade / -diy / -"do it yourself" (自制/手工)
    - -used / -"second hand" (二手)
    - -free / -free shipping (免费赠品/蹭流量)
    - -rental / -lease / -for rent (租赁)
    - -wholesale / -bulk (批发)
  🔴 致命冲突检测（必须执行）:
    - 如果产品卖点包含 App/APP 功能，禁止添加 -app 或 -"app" 到否定关键词
    - 如果产品卖点包含"self-cleaning"，禁止添加 -self-cleaning 到否定关键词
    - 如果产品卖点包含"automatic"，禁止添加 -automatic 到否定关键词
    原理：否定词与卖点冲突 = 广告主推功能被后台精准封杀
  输出: 缺失清单 → 自动补全；冲突清单 → 立即修复

Step 5: 逐广告组生成关键词（references/keyword-engine.md）
  输入: 否定关键词、品类词库
  输出: 每个广告组的关键词列表（含匹配类型标注）

Step 5.5: 【自动检查】关键词语义审核
  输入: Step 5生成的关键词列表 + 产品品类
  检查: 每个关键词必须与目标产品品类匹配
    - 宠物烘干机 → 禁止出现: litter box / cat food / dog food / grooming tools等
    - 护肤产品 → 禁止出现: pet / food / supplement等跨品类词
  输出: 不匹配关键词清单 → 标记为需删除

Step 5.75: 【自动检查】跨Campaign关键词重复审核
  输入: 所有Campaign的关键词列表
  检查A — 精确重复检测: 同一关键词不得同时出现在2个以上Campaign中
    - 品牌词Campaign：保留精确品牌+品类词（如"scoopfree litter box"）
    - 品类词Campaign：替换为长尾变体（如"scoopfree litter box" → "automatic scoopfree litter box"）
    - 痛点词Campaign：使用痛点+品类组合（如"no scoop litter box"）
  检查B — 语义重叠检测（EPC-29）:
    不同Campaign中语义高度相似的广告组（如品类Campaign的"多猫"AG + 痛点Campaign的"多猫"AG），
    即使关键词不完全相同，也会因共享核心搜索意图（如"multi cat litter box"）导致Google判定
    为内部竞价重叠 → CPC被强行推高（可达2倍）。
    判定标准：两个不同Campaign的广告组，如果≥3个关键词共享同一核心语义（如"multi cat"），
    则触发语义重叠警报。
    处理方案（二选一）:
      方案1: 封存其中一个AG，将精华文案融入另一个Campaign的相关AG
      方案2: 将重叠AG合并到同一Campaign下
    优先方案1（预算集中度更高）
  输出: 重复/重叠关键词清单 → 修复

Step 6: 逐广告组生成文案（references/copy-generator.md）
  输入: 关键词列表、产品卖点
  输出: 15个标题 + 5个描述（每个广告组）
  
  🔴 标题差异化铁律（必须执行）:
  同一广告组的15个标题，必须覆盖至少5种不同"卖点角度"，禁止仅替换个别词汇：
    角度1: 核心差异化技术/功能（如 YardMax tech / <40dB / 360° auto）
    角度2: 情感痛点/恐惧触发（如 Stop Dog Escaping / Finally Quiet Drying）
    角度3: 竞争优势/对比（如 Best In-Ground Fence / No Battery Changes）
    角度4: 社会证明/价格锚点（如 4.1★ Fence Kit / $374 Full Bundle）
    角度5: 行动号召/紧迫感（如 Shop Now / Try Risk-Free）
  检查: 生成后统计各角度覆盖数量，如某角度标题数>4，触发差异化警告，必须调整
  
  🔴 品类词Campaign情感触发下限（必须执行）:
  品类核心词Campaign（Campaign 2）的用户意图背后是焦虑（如"狗跑出去怎么办"），
  纯功能标题无法在扫描结果页时触发情绪共鸣，导致CTR低于竞品。
  规则：品类词Campaign的15个标题中，情感触发类标题（痛点/恐惧/结果型情感）≥5个。
  情感触发标题类型举例：
    - 结果型: "Dog Stays Safe Inside Always"（我的狗终于安全了）
    - 恐惧消除型: "Stop Escape Fears. Shop Now"（解除我最大的担心）
    - 归属情感型: "Your Dog Deserves Safe Yard"（我的狗值得更好的）
    - 痛点直击型: "No More Escaping — Safe Fence"（问题直接解决）
  检查: 生成后统计情感触发标题数量，不足5个时自动补充
  
  🔴 痛点词Campaign品牌绑定铁律（必须执行）:
  痛点词Campaign（Campaign 3）的标题和描述，必须遵循以下品牌植入规则：
    - 15个标题中，至少5个必须包含品牌名（如 PetSafe / CATLINK）
    - 5个描述中，至少3个必须包含品牌名
    - 品牌名位置建议：标题末尾（如 "Stop Dog Escapes — PetSafe"）或描述首位（如 "PetSafe solves..."）
    - 目的：让用户在痛点触发时就与品牌建立关联，降低认知摩擦，提升转化率
  检查: 生成后统计品牌名出现次数，不足时自动补充
  
  🔴 CTA多样化铁律（必须执行）:
  15个标题中的行动号召（CTA），不得全部使用同一词汇，必须覆盖至少3种CTA变体:
    - 结果导向: Shop Now / Buy Now / Get Yours Now
    - 决策加速: Order Today / Start Now / Act Fast
    - 信息型: Learn More / See More / Find Out How
  禁止: 同一Campaign 15个标题中同一CTA词出现超过4次
  检查: 生成后统计CTA词汇分布，不符合时替换超限CTA
  
  🔴 品类/痛点词Campaign价格透明度规则（必须执行）:
  价格是重要的决策因子，纯品类/痛点Campaign如果不提价格，用户需要额外一步去查看原价，降低转化效率。
  规则:
    - 品牌词Campaign（用户已有品牌认知）：至少2个标题含价格
    - 品类词Campaign（比较购物阶段）：至少3个描述含价格
    - 痛点词Campaign（决策阶段）：至少2个描述含价格
  价格格式: "$XXX" 或 "from $XXX"
  检查: 生成后统计价格出现次数，不足时自动补充

Step 7: 生成广告扩展
  输入: 产品信息
  输出: Sitelinks（4-6个）、Callouts（3-4个）、Structured Snippets（可选）
  
  🔴 Sitelinks两段式铁律（EPC-27 — 禁止三段式和中文标签）:
  Sitelinks必须使用"标题 | 描述"两段式，禁止任何其他格式：
  ✅ 正确格式（可直接导入Google Ads Editor）：
    Shop Fat Burner Pills | Green tea + thermogenic formula
    Women's Weight Loss | Designed for women & men
  ❌ 禁止格式（含中文标签/三段式）：
    标题: Shop Fat Burner Pills
    描述1: Green tea + thermogenic formula
    描述2: 120 caps per bottle
  原理：带中文标签"标题:"/"描述1:"的格式直接扔进Google Ads Editor（英文后台）会报错，根本识别不了
  规则：每条Sitelink只保留一个描述（≤35字符），标题与描述之间用" | "分隔
  
  Sitelinks标准格式:
  - 标题（≤25字符）| 描述（≤35字符）
  - 优先展示：产品特点/服务保障/促销信息
  
  Callouts标准格式:
  - 每条≤25字符
  - 优先展示：免运费/退货政策/安全认证/用户评价

---

### 🔴 QA执行流程强制线性化（v6.3.5核心）

**问题背景**：v6.3.4存在"QA虚假通过"——文案生成者同时做检查，没有独立验证。

**解决方案**：强制将执行流程拆分为三个独立阶段，每个阶段有明确的开始和结束：

```
┌──────────────────────────────────────────────────────────────────────┐
│  【阶段一】文案生成阶段（Step 0 → Step 7）                              │
│  目的：产出所有广告内容                                                 │
│  规则：禁止在文案生成过程中同时执行QA检查                                │
│  结束标志：已生成全部标题、描述、关键词、广告扩展                         │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  【阶段二】QA验证阶段（Step 8 → Step 9.5）                             │
│  目的：独立验证文案质量，产生执行证据                                    │
│  规则：QA人员必须暂停文案生成视角，切换为"挑剔审核员"视角                │
│  结束标志：每个检查项都有[执行证据]、[判定]、[修复建议]                   │
└──────────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────────┐
│  【阶段三】输出阶段（Step 10）                                          │
│  目的：整合文案+QA报告，输出最终方案                                    │
│  规则：Step 9.5的QA证据记录必须作为QA报告的主体内容                     │
│  输出：完整方案文件 + 清洁版文件                                        │
└──────────────────────────────────────────────────────────────────────┘
```

**阶段转换检查点**：
- 文案生成完成后 → **必须暂停** → 进入QA验证阶段
- QA验证完成后 → **必须输出证据记录** → 才能进入输出阶段
- 禁止跳过任何阶段，或在同一阶段内同时执行多个任务

---

Step 8: 后置QA检查（references/qa-checker.md）
  输入: 全部生成的广告内容
  输出: QA报告（通过项/问题项）
  
  🔴 QA执行独立性铁律（v6.3.5核心修复）:
  QA检查必须独立于文案生成执行。具体要求：
    1. 文案生成完成后，暂停。单独进行QA验证。
    2. 每个检查项必须产生独立的"执行证据"（见下方检查证据标准）。
    3. 禁止在文案生成阶段同时完成QA检查。
    4. QA结果必须包含"执行证据摘要"，让用户能看到每个检查是如何执行的。
    5. 如检查项无法提供执行证据，标记为"未执行"而非"通过"。
  
  🔴 检查证据标准（必须满足）:
    QA-17（否定词卖点冲突检查）：
      执行证据 = 提取否定词列表中的每个词 → 与产品卖点列表交叉对比 → 列出每个冲突词（如有）
    
    QA-15（痛点词品牌绑定检查）：
      执行证据 = 统计Campaign 3标题中含品牌名的数量 → 列出每个含品牌名的标题
    
    QA-14（标题差异化检查）：
      执行证据 = 将15个标题按5种角度分类 → 列出每种角度的标题数量 → 如某角度>4个，标记失败
    
    QA-6（字符限制检查）：
      执行证据 = 使用字符计数工具逐条验证 → 列出超限项（如有）
    
    QA-12（否定词完整性检查）：
      执行证据 = 检查是否包含5大词族 → 列出缺失词族（如有）
    
    QA-18（关键词格式Editor兼容检查 v6.3.7）：
      执行证据 = 搜索所有 `[E]`、`[P]`、`[B]` 前缀 → 列出所有不兼容项 → 确认全部使用Editor原生格式
      格式要求：精确=[keyword]、词组="keyword"、广泛=+keyword
    
    QA-19（竞品对比措辞合规检查 v6.3.7）：
      执行证据 = 搜索所有标题和描述中的 "Better Than" / "Better than" / "Lighter Than" / "Quieter Than" → 列出所有命中项
      判定：任何主观断言式竞品对比 = 失败，需改为客观自我描述
    
    QA-20（最高级用词禁令检查 v6.3.7）：
      执行证据 = 搜索所有标题和描述中 "The best" / "The fastest" / "The only" / "The perfect" → 列出所有命中项
      判定：任何无数据支撑的最高级 = 失败，需改为 "A top-rated" / "A premium" / "A fast" 等
    
    QA-21（模糊时间承诺检查 v6.3.7）：
      执行证据 = 搜索所有描述中 "in half" / "in just minutes" / "in seconds" 等模糊时间 → 列出所有命中项
      判定：无具体参照物或数据的时间承诺 = 失败，需改为具体效果描述
    
    QA-22（YMYL成人身体改变声明检查 v6.3.9）：
      执行证据 = 判断产品是否属于YMYL品类 → 若是，搜索所有成人组(AG8等)中"Grow Taller"/"Increase Height"/"Adult Height"类声明 → 列出命中项
      判定：任何"成人能增高"的直接声明 = 失败，必须改为骨骼健康/营养补充定位
    
    QA-23（低评分展示策略检查 v6.3.9）：
      执行证据 = 提取产品评分 → 若<4.0★，搜索所有标题和描述中"★"/"star"字样 → 列出命中项
      判定：评分<4.0★ 且文案中有评分展示 = 失败，删除评分改为成分/可信度背书
    
    QA-24（调研流量否定词检查 v6.3.9）：
      执行证据 = 检查账户级否定词是否包含 -reddit / -quora / -forum / -blog
      判定：保健品/YMYL品类缺少调研否定词 = 需补充
    
    QA-25（敏感品类出价策略检查 v6.3.9）：
      执行证据 = 判断是否YMYL+低评分 → 检查方案中是否有Manual CPC初始阶段说明
      判定：YMYL新品无Manual CPC说明 = 需补充出价策略
  
  🔴 QA报告强制证据格式:
  每个QA检查项的输出必须包含：
    [执行证据] {具体的验证数据和过程}
    [判定] {通过/失败}
    [如失败] {具体问题位置和建议修复方案}
  
  示例：
  QA-17: 否定词卖点冲突检查
  [执行证据] 否定词列表：-app, -automatic, -self-cleaning | 产品卖点：App控制, SmartSpin技术, 自动清洗
  [判定] 🔴 失败：-app 与卖点"App控制"冲突，-automatic 与卖点"自动清洗"冲突
  [修复] 从否定词中删除 -app 和 -automatic

Step 9: 修复QA问题
  输入: QA报告中的问题项
  输出: 修复后的广告内容
  
  修复优先级:
  🔴 致命问题: 必须立即修复（价格错误、模板残留、字符超限、风险逆转违规）
  🟡 高优先级: 应修复（重复广告组、情感触发覆盖不足、转化闭环缺失）
  🟢 中优先级: 建议修复（否定关键词不完整、时间承诺不当）

Step 9.5: 【强制执行】QA执行证据记录
  输入: Step 8的QA报告
  输出: 包含执行证据的完整QA报告
  
  🔴 重要性：这是防止"虚假通过"的最后一道防线
  要求：
    - 每个检查项必须记录具体的执行证据
    - 证据必须包含验证过程的中间数据（如统计数字、关键词列表片段）
    - 禁止输出无证据的"✅ 通过"
    - 格式：每个检查项按 [执行证据] → [判定] → [修复建议] 输出
  
  QA报告最终格式（必须包含）:
  ```markdown
  ## QA-17: 否定词卖点冲突检查
  [执行证据] 否定词：-app, -automatic, -self-cleaning | 卖点：App控制, 自动清洗, SmartSpin
  [判定] 🔴 失败
  [修复] 删除 -app 和 -automatic
  
  ## QA-18: 关键词格式Editor兼容检查
  [执行证据] 搜索[E]/[P]/[B]前缀 → 命中0处 → 所有精确匹配使用[keyword]，词组使用"keyword"
  [判定] ✅ 通过
  
  ## QA-19: 竞品对比措辞合规检查
  [执行证据] 搜索"Better Than"/"Lighter Than" → 命中0处
  [判定] ✅ 通过
  
  ## QA-20: 最高级用词禁令检查
  [执行证据] 搜索"The best"/"The fastest"/"The only" → 命中0处
  [判定] ✅ 通过
  
  ## QA-21: 模糊时间承诺检查
  [执行证据] 搜索"in half"/"in just minutes"/"in seconds" → 命中0处
  [判定] ✅ 通过
  ```
  
  ⚠️ 如果无法提供执行证据，检查项标记为"❌ 未执行"，不能标记为"✅ 通过"

Step 10: 输出最终方案
  输入: 全部广告内容
  输出: 完整广告方案文件 + 清洁版文件
  
  完整方案文件格式:
  - 产品信息头（品牌/ASIN/价格/佣金/评分）
  - 账户结构概览
  - 否定关键词（分三层展示）
  - 每个Campaign/广告组：
    * 关键词列表（含匹配类型标注：精确=[keyword]、词组="keyword"、广泛=+keyword）
    * 15个标题（含字符数标注）
    * 5个描述（含字符数标注）
  - 广告扩展（Sitelinks/Callouts）— 必须使用两段式格式
  - 🔴 三阶段出价策略（EPC-28 — 强制输出）
  - 追踪链接
  - QA检查通过报告
  
  🔴 三阶段出价策略强制输出规则（EPC-28）:
  每份方案必须包含完整的三阶段出价策略，禁止省略或用单行描述代替：
  Phase 1 冷启动（第1–5天）：Manual CPC + 具体出价区间 + 日预算 + 启动广告组顺序
  Phase 2 优化（第6–14天）：Enhanced CPC + 调整标准（如暂停CTR<1%标题）
  Phase 3 放量（第15天+）：Maximize Conversions + Target CPA + 切换前提条件（≥15次转化）
  YMYL品类附加警告：减肥/保健品类CPC可达$4–$8，禁止冷启动直接使用Maximize Conversions
  AG开启顺序建议：品类核心组先开（竞争可控）→ 痛点组次之 → 女性专属/竞争激烈组最后开
  
  清洁版文件格式（可直接复制粘贴）:
  - 关键词表（无说明）
  - 标题列表（无说明）
  - 描述列表（无说明）
  - 广告扩展（无说明，使用两段式Sitelinks格式）
  - 三阶段出价策略
  - 文件命名: [产品名]-Ready-To-Use-v[版本号].md
```

### 🔴 检查点说明（必须执行）

```
┌─────────────────────────────────────────────────────────────┐
│  检查点A: Step 0.5 需求澄清                                  │
│  在继续之前，必须确认以下信息:                                 │
│  - 投放地区和国家                                             │
│  - 投放语言（美式英语/英式英语等）                             │
│  - 产品名称、价格、佣金率                                      │
│  - 品牌官方名称（如有）                                        │
│  - 任何特殊要求或限制                                          │
│  如果缺少必要信息，暂停并询问用户                               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  检查点B: Step 3.5 账户结构确认                              │
│  在继续之前，必须展示并确认:                                   │
│  - 账户结构概览（Campaign数量和主题）                          │
│  - 每个Campaign的关键词数量预估                                │
│  - 出价策略建议                                              │
│  用户确认后才能进入Step 4                                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 边界条件处理

```
┌─────────────────────────────────────────────────────────────┐
│  异常情况处理                                                │
├─────────────────────────────────────────────────────────────┤
│  情况1: 缺少产品价格                                         │
│  → 暂停，询问用户"请提供产品售价"                             │
│                                                              │
│  情况2: 缺少品牌名                                           │
│  → 使用"[品牌]"占位，标注需要用户提供                         │
│                                                              │
│  情况3: 缺少佣金率                                           │
│  → 可选：如未提供，跳过盈利可行性评估(Step 2)                 │
│                                                              │
│  情况4: 评论数极少(<20条)                                     │
│  → 使用"4.X★ rated"格式，禁止使用"Best Seller"等高社会证明   │
│                                                              │
│  情况5: 字符超限无法删减到要求范围                            │
  │  → 优先保留情感触发词，其次保留产品核心卖点                    │
  │                                                              │
  │  情况6: 标题差异化不足（单一角度超过4个）                     │
  │  → 识别最冗余的角度，强制替换为覆盖不足的角度                  │
  │  → 替换优先级: 技术功能 > 情感痛点 > 竞争优势 > 社会证明       │
  │                                                              │
  │  情况7: 痛点词Campaign品牌名不足                              │
  │  → 将无品牌标题改为"[痛点描述] — [品牌名]"格式                │
  │  → 例: "Stop Dog Escaping" → "Stop Dog Escaping — PetSafe"  │
  │                                                              │
  │  情况8: 否定关键词与产品卖点冲突                              │
  │  → 如产品含App功能，禁止否定 -app                           │
  │  → 如产品含自动清洗，禁止否定 -automatic / -self-cleaning    │
  │  → 冲突 = 广告主动封杀自己的核心卖点 = 致命Bug，必须立即修复  │
  │                                                              │
  │  情况9: 同一关键词出现在多个Campaign中                        │
  │  → 保留在品牌词Campaign，从品类/痛点Campaign替换为长尾变体    │
  │  → 例: "scoopfree litter box" 在C1+C2 → C2改为"automatic scoopfree litter box" │
└─────────────────────────────────────────────────────────────┘
```

---

## 关键规范

### 字符限制（绝对死命令）
- **标题 ≤ 28字符**（安全余量）
- **描述 ≤ 85字符**（安全余量）
- 超限必须删减，**禁止附带警告输出**

### 🔴 标题28字符预算分配速查表（v6.3.7）
28字符限制与品牌绑定+差异化+价格透明度等多重约束同时存在时，必须按以下优先级分配字符预算：

```
标题字符预算分配（总计28字符）：

模式A：含品牌名的标题（痛点Campaign等）
  "[痛点描述] — [品牌名]" 格式
  分配：痛点描述(10-18字符) + " — "(3字符) + 品牌名(7-15字符) = 28字符上限
  ⚠️ 含品牌名的标题中，禁止同时放入价格（空间不够）
  价格信息放在描述中（描述上限85字符，空间充裕）

模式B：含价格的标题（品牌Campaign）
  "[卖点描述] $XXX" 格式
  分配：卖点描述(15-22字符) + 空格(1字符) + "$XXX"(4-7字符) = 28字符上限
  ⚠️ 含价格的标题中，品牌名可省略（用户已在品牌Campaign中）

模式C：纯情感/功能标题（品类Campaign等）
  "[情感描述]" 或 "[功能描述]" 格式
  分配：全部28字符用于核心信息
  可包含：评分(如"4.3★")占4字符 + 剩余24字符

省略缩写规则（字符超限时）：
  - "Automatic" → "Auto"（省6字符）
  - "Stainless" → "Steel"（省4字符）
  - "Professional" → "Pro"（省8字符）
  - "Fountain" → 保持（品牌差异词不缩写）
  - 价格 "$49.99" 可缩为 "$49"（省2字符）
```

示例对照（PetFlow宠物饮水机，品牌名7字符）：
```
✅ 正确：Cat Won't Drink? — PetFlow（25字符）— 痛点+品牌
✅ 正确：4.1★ Steel Pet Fountain（24字符）— 评分+材质+品类
✅ 正确：Auto Sensor Fountain $49（24字符）— 功能+价格
❌ 超限：Stop Stagnant Water — PetFlow $49.99（37字符）— 品牌+价格冲突
```

### 标题生成要求（15个）
- 至少5个使用情感触发型模板（A-F）
- 至少包含具体产品信息

### 描述生成要求（5个）
- 至少2个包含完整转化闭环
- 转化闭环 = 情感触发 + 效果承诺 + 风险逆转

### 合规风险逆转
- ✅ "easy 30-day returns"
- ✅ "free returns"
- ❌ "money-back guarantee"（越权）

### 🔴 关键词格式Editor兼容铁律（v6.3.7）
Google Ads Editor不支持 `[E]`、`[P]`、`[B]` 前缀标注，必须使用Editor原生格式：
- 精确匹配：`[keyword]`（方括号包裹）
- 词组匹配：`"keyword"`（双引号包裹）
- 广泛修饰符：`+keyword +keyword`（加号前缀）
- 禁止在输出中使用 `[E] keyword`、`[P] "keyword"` 等前缀标注格式
- 适用范围：完整方案文件和清洁版文件中的所有关键词列表

### 🔴 竞品对比措辞合规铁律（v6.3.7）
- ❌ 禁止主观断言式对比："Better Than Dyson"、"Better Than [竞品]"
- ❌ 禁止无数据支撑的优越声明："Lighter Than Dyson"（无对比数据）
- ✅ 允许客观自我描述："Lighter & Quieter"、"Premium Value"
- ✅ 允许间接暗示质量："A Premium Alternative"、"High End Quality"
- 原理：主观对比断言可能被竞品投诉，触发Google审查甚至账号受限
- 关键词中的竞品词（如"dyson hair dryer alternative"）是用户搜索意图，保留

### 🔴 最高级/绝对化用词禁令（v6.3.7）
在标题和描述中，禁止使用缺乏第三方数据支撑的最高级用词：
- ❌ "The best [product]" → ✅ "A top-rated [product]" / "A premium [product]"
- ❌ "The fastest [product]" → ✅ "A fast [product]" / "High-speed [product]"
- ❌ "The only [feature]" → ✅ "One of the few [feature]" / "Advanced [feature]"
- 原理：Google Ads政策明确禁止"不实的最高级声明"，广告主需能证明声明
- 例外：有明确数据支撑时可用（如"4.6★ rated"），但需标注来源

### 🔴 模糊时间承诺修复铁律（v6.3.7）
效果承诺中的时间描述必须具体或有参照物，禁止模糊比较：
- ❌ "in half the time" → ✅ "faster"（无参照物的比较）
- ❌ "in just minutes" → ✅ "quickly"（模糊时间）
- ✅ "fast drying"（具体效果描述，可接受）
- ✅ "dry hair in under 10 minutes"（有具体时间数据，可接受）
- 原理：模糊时间承诺若无法兑现，属于虚假广告，违反Google Ads政策

### 🔴 YMYL效果词强制软化铁律（v6.3.10 — EPC-26）
**适用品类**：减肥补充剂、增肌、疾病治疗、心理健康等所有YMYL品类

**强制禁用动词**（暗示对生理/行为的完全控制，属于不可验证的医疗效果承诺）：

| 禁用词 | 违规原因 | 必须替换为 |
|--------|---------|----------|
| `stops` | "stops overeating"等= 明确的行为改变承诺，需处方药级临床数据 | `helps reduce` |
| `curbs` | "curbs cravings"= 暗示对生理欲望的完全控制 | `helps manage` |
| `Stop Cravings` | 标题中的命令式疗效承诺 | `Manage Cravings` |
| `End Binge Eating` | "Binge Eating"是DSM-5定义的心理进食障碍，非处方品禁止声称可"终结"它 | `Manage Binge Urges` / `Help Control Cravings` |
| `eliminates hunger` | 绝对化效果声明 | `helps reduce hunger` |

**全局替换规则**（生成完成后强制执行）：
- 查找 `stops` → 替换为 `helps reduce`
- 查找 `curbs` → 替换为 `helps manage`
- 查找 `Stop Cravings` → 替换为 `Manage Cravings`
- 查找 `End Binge` → 替换为 `Manage Binge`

**执行时机**：在Step 6文案生成完毕后、进入QA阶段前，必须执行一次全局效果词扫描

**违规后果**：YMYL品类的疗效承诺违规 = 广告拒登 + 账户暂停风险

---

### 🔴 生发/脱发YMYL品类文案层高危词全量替换铁律（v6.3.12 — EPC-30）

**适用品类**：生发/防脱/DHT阻断/毛囊修复/头皮护理等所有与"脱发/生发"相关的保健品、补充剂、头发护理产品

> ⚠️ 背景说明：Google Ads将脱发定性为"疾病"，任何声称能"治疗/促进/逆转"脱发的文案均属于医疗声明，违反健康类广告政策，后果为广告拒登 + 账号政策警告 + 多次违规账号暂停。

---

**🔴 文案层（标题+描述+扩展）——强制全量替换表**

| 违规词 | 违规原因 | 必须替换为 |
|--------|---------|----------|
| `Hair Growth` | 承诺治疗效果（让头发生长） | `Hair Health` / `Hair Wellness` / `Hair Nourishment` |
| `Thicker Hair` | 效果承诺（变厚） | `Fuller Hair` / `Hair Volume Support` / `More Hair Density` |
| `DHT Blocker` / `Block DHT` | 药物机制声明（DHT为医学术语） | `Saw Palmetto Formula` / `Hormonal Balance Support` / `DHT Support` |
| `Regrowth` / `Regrow` | 医学再生声明 | `Hair Renewal` / `Hair Nourishment` / `Support Inside` |
| `Proven` | 绝对化/临床声明 | `Customer-Rated` / `Research-Inspired` / `Trusted` |
| `Clinically Supported` | 临床声明（无处方品不可用） | `Research-Inspired` |
| `Hair Loss Supplement` | 声称治疗脱发 | `Hair Wellness Formula` / `Hair Support Formula` |
| `Restore Hair` / `Restore Volume` | 恢复声明（暗示疗效） | `Support Volume` / `Help Revive Hair` |
| `targets hair loss at the root` | 诊断性疗效声明 | `works from the inside out` |
| `supports regrowth` | 再生声明 | `supports hair renewal` |
| `helps manage DHT-related` | 药理机制声明 | `features Saw Palmetto for shedding support` |
| `DHT causes X% of hair loss` | 医学统计诊断声明 | `Saw Palmetto is linked to common hair concerns` |
| `X% of hair loss` / `95% of` | 无来源数据声明 | `common hair concerns` |
| `Stop Hair Loss` | 疗效承诺（停止疾病） | `Less Hair Shedding` / `Shedding Support` |
| `Prevent Hair Loss` | 预防疾病声明 | `Protect Hair Follicles` / `Hair Follicle Support` |
| `Stimulates Hair Follicles` | 医学刺激声明 | `Nourishes Hair Follicles` |
| `Alopecia` | 医学疾病名称 | 删除（改为痛点描述：shedding / thinning hair） |

---

**✅ 可保留的安全词汇（只要语境正确）**

| 安全词 | 原因 |
|--------|------|
| `Hair Shedding` | 描述症状，不是承诺疗效 |
| `helps reduce shedding` | 含"helps"软化词，可接受 |
| `Saw Palmetto` | 成分名称，非疗效声明 |
| `Biotin` / `Zinc` / `Keratin` | 成分名称，可使用 |
| `Hair Health Support` | "Support"是支持性语言 |
| `hair wellness formula` | 健康/保健定位 |
| `thinning hair` / `fine hair` | 描述现状，非疗效声明 |
| `supports hair health` | 支持性描述，可接受 |
| `nourishes from within` | 营养补充定位 |

---

**🔴 关键词层（搜索词）——刻意保留原词，不得修改**

搜索词如 `[hair growth supplement]`、`[dht blocker supplement]`、`"dht blocker for hair loss"` **不受此规则约束**：
- Google审核的是广告文案（标题+描述），不审核关键词本身
- 修改搜索词会导致无法匹配目标用户的查询流量
- 保留原词是流量策略，替换文案是合规策略，两者同时执行不矛盾

---

**🔴 执行时机**：Step 6文案生成完毕后，EPC-26全局扫描完成后，立即执行EPC-30生发品类专项扫描

**违规后果**：生发品类是Google Ads健康广告审核最严格品类之一，文案层一旦出现上述词汇，广告提交即拒登，多次违规可能触发账户级政策警告。

---

### 🔴 YMYL品类合规铁律（v6.3.9 — EPC-22）
**适用品类**：增高/减肥/丰胸/增肌/疾病治疗/医疗设备/心理健康等所有YMYL（Your Money or Your Life）品类

**成人身体改变声明禁令**：
- ❌ 禁止任何"成人能增高"的声明（骨骺线闭合后不可能增高，属虚假医疗声明）
- ❌ "Grow Taller as an Adult" / "Can Adults Grow Taller?" / "Adult Height Growth" 类文案
- ✅ 成人组改为骨骼健康/营养补充定位："Bone Strength Support" / "Calcium & Zinc for Adults"

**儿童/青少年组可保留的成长表述**（有科学可辩护依据）：
- ✅ "Help Kids Grow Taller"（骨骺线未闭合，有科学依据）
- ✅ "Support Height Growth in Teens"（成长期，合理）
- ⚠️ 需添加隐含限定：用"support"/"help"等弱化词，而非"guarantee"/"will"

**账户结构调整规则**：
- 如有"成人增高"广告组，必须全面重塑为"成人骨骼健康"定位
- 关键词也需同步调整：[height supplement for adults] → [bone health supplement adults]
- 描述禁止出现"Adults can still grow taller"类声明

**违规后果**：YMYL类虚假声明 = 广告拒登 + 账户暂停风险（Google政策最严格品类）

---

### 🔴 低评分（<4.0★）展示策略（v6.3.9 — EPC-23）
**评分门槛判定**：
- ★★★★☆ 4.0+ 以上：可在标题/描述中展示评分（如"4.3★ Rated"）
- ★★★☆☆ 3.5–3.9：**绝对禁止在标题中展示评分**，描述中也应隐藏
- ★★☆☆☆ 3.4以下：全面屏蔽评分，绝不提及

**替代信任背书策略（低评分产品）**：
- ❌ 删除："3.8★ Height Supplement"
- ✅ 替换为："Trusted by Parents" / "Natural L-Arginine Formula" / "Natural Ingredients"
- ✅ 强调成分/配方/适用人群等客观属性，避免暴露竞争弱点

**原理**：3.8★在亚马逊属中下水平，主动展示会直接劝退80%的点击者，CTR和CVR双重下降。

---

### 🔴 调研流量否定词铁律（v6.3.9 — EPC-24）
**必须在账户级添加的调研类否定词**（尤其适用于保健品/评价有争议的品类）：
```
-reddit
-quora
-forum
-blog
-"amazon reviews"
```
**原理**：增高/减肥/保健品是Reddit等社区热门讨论话题，搜索"Heightener Gummies Reddit"的用户是在寻找真实评价，而非购买。这类流量转化率极低，必须提前否定。

---

### 🔴 敏感品类出价策略（v6.3.9 — EPC-25）
**适用情形**：YMYL品类 + 评分低于4.0★ + 新账户/新广告组

**出价梯队建议**：
- 第1-3天：Manual CPC，出价 $0.50–$0.80/click
- 无违规警告后第4-7天：逐步提升至 $1.50–$3.00/click
- 稳定期（7天+无问题）：切换 Maximize Conversions，设置 Target CPA

**禁止**：YMYL新品直接使用 Maximize Conversions 策略
**原理**：敏感品类Google会主动降权测试，手动CPC可以控制风险敞口

---

### 效果承诺可信度
- A/B级：可直接使用
- C级：必须加限定语（helps, reduces）
- D级：**绝对禁止**

---

## 参考文件

- `references/product-category-analyzer.md` - 产品品类分析
- `references/keyword-engine.md` - 关键词引擎 v2.3
- `references/negative-keywords.md` - 否定关键词 v2.0
- `references/copy-generator.md` - 文案生成器 v3.3
- `references/qa-checker.md` - QA检查器 v2.0

---

*v6.3.12 | 2026-04-25 | EPC-30 生发/脱发YMYL品类文案层高危词全量替换铁律（生发品类专项合规）*
