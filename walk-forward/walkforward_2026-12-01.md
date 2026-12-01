# Walk-forward 回看 · 2026-12-01

- 评估日：2026-12-01。评估窗：2026-11-11 .. 2026-11-30（完整 UTC 日，不含评估日当天）。
- 读法：先看一页结论和运营结论，再下翻到每个 SKU 的预测情况、数据爬坡、公开实际对照。
- 相对增长 = 评估窗日均帖量 / 冻结前 7 个完整日的日均帖量 − 1。指数 1.00 表示等于该基线。
- 生成时间（Asia/Shanghai）：2026-12-01T09:36:41+08:00

## 一页结论

| freeze_id | 冻结日 | n | pending | Spearman | rank MAE |
| --- | --- | --- | --- | --- | --- |
| T0_2026-11-02_top9 | 2026-11-02 | 0 | 9 | — | — |
| T1_2026-11-08_top9 | 2026-11-08 | 9 | 0 | -0.3689 | 3.222 |

共用曲线：珠宝礼赠（`jewelry_gift_posts`）由 镀金中粗圈耳环、叠戴细链套装、友谊串珠手链、现货欧泊/字母吊坠 共用；美甲美妆（`nail_makeup_gift_posts`）由 节日甲片、唇膏小礼盒 共用；时尚礼赠（`fashion_gift_posts`）由 法兰绒家庭 PJs、燕麦色宽松粗针毛衣 共用。这些 SKU 的爬坡不是各自的订单。

| 中文名 | 冻结 | 预测秩 | 动作 | 冻结分 | 形态 | 相对增长 | 实际秩 | rank_error | 状态 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 镀金中粗圈耳环 | T0_2026-11-02_top9 | 1 | 测款 | 18.0/20 | 日桶未齐 | — | — | — | pending |
| 叠戴细链套装 | T0_2026-11-02_top9 | 2 | 测款+预热 | 18.0/20 | 日桶未齐 | — | — | — | pending |
| 友谊串珠手链 | T0_2026-11-02_top9 | 3 | 轻测 | 18.0/20 | 日桶未齐 | — | — | — | pending |
| 现货欧泊/字母吊坠 | T0_2026-11-02_top9 | 4 | 测款 | 18.0/20 | 日桶未齐 | — | — | — | pending |
| 节日甲片 | T0_2026-11-02_top9 | 5 | 测款 | 18.0/20 | 日桶未齐 | — | — | — | pending |
| 唇膏小礼盒 | T0_2026-11-02_top9 | 6 | 测款+预热 | 18.0/20 | 日桶未齐 | — | — | — | pending |
| squishy 多件装 | T0_2026-11-02_top9 | 7 | 轻测 | 16.0/20 | 日桶未齐 | — | — | — | pending |
| 法兰绒家庭 PJs | T0_2026-11-02_top9 | 8 | 轻测+内容 | 15.0/20 | 日桶未齐 | — | — | — | pending |
| 燕麦色宽松粗针毛衣 | T0_2026-11-02_top9 | 9 | 内容预热 | 15.0/20 | 日桶未齐 | — | — | — | pending |
| 节日甲片 | T1_2026-11-08_top9 | 1 | 测款 | 17.2/25 | 爬坡 | +29.0% | 7.50 | 6.50 | observed |
| 现货欧泊/字母吊坠 | T1_2026-11-08_top9 | 2 | 测款 | 16.2/25 | 爬坡 | +38.7% | 4.50 | 2.50 | observed |
| 叠戴细链套装 | T1_2026-11-08_top9 | 3 | 测款+预热 | 16.0/25 | 爬坡 | +38.7% | 4.50 | 1.50 | observed |
| 友谊串珠手链 | T1_2026-11-08_top9 | 4 | 轻测 | 16.0/25 | 爬坡 | +38.7% | 4.50 | 0.50 | observed |
| 镀金中粗圈耳环 | T1_2026-11-08_top9 | 5 | 测款 | 15.7/25 | 爬坡 | +38.7% | 4.50 | 0.50 | observed |
| 唇膏小礼盒 | T1_2026-11-08_top9 | 6 | 测款+预热 | 15.4/25 | 爬坡 | +29.0% | 7.50 | 1.50 | observed |
| squishy 多件装 | T1_2026-11-08_top9 | 7 | 轻测 | 13.4/25 | 走平 | +1.5% | 9.00 | 2.00 | observed |
| 法兰绒家庭 PJs | T1_2026-11-08_top9 | 8 | 轻测+内容 | 12.6/25 | 爬坡 | +40.3% | 1.50 | 6.50 | observed |
| 燕麦色宽松粗针毛衣 | T1_2026-11-08_top9 | 9 | 内容预热 | 11.5/25 | 爬坡 | +40.3% | 1.50 | 7.50 | observed |

## 运营结论

### 爬坡兑现

- 节日甲片 预测秩 1，动作「测款」。评估窗 20 日，相对增长 +29.0%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 唇膏小礼盒 共用，这个判断不是该 SKU 的独立订单证据。
- 现货欧泊/字母吊坠 预测秩 2，动作「测款」。评估窗 20 日，相对增长 +38.7%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 叠戴细链套装、友谊串珠手链、镀金中粗圈耳环 共用，这个判断不是该 SKU 的独立订单证据。
- 叠戴细链套装 预测秩 3，动作「测款+预热」。评估窗 20 日，相对增长 +38.7%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 现货欧泊/字母吊坠、友谊串珠手链、镀金中粗圈耳环 共用，这个判断不是该 SKU 的独立订单证据。
- 友谊串珠手链 预测秩 4，动作「轻测」。评估窗 20 日，相对增长 +38.7%，形态爬坡。轻测与公开声量同向，回看上维持轻测就够了。 主指标与 现货欧泊/字母吊坠、叠戴细链套装、镀金中粗圈耳环 共用，这个判断不是该 SKU 的独立订单证据。
- 镀金中粗圈耳环 预测秩 5，动作「测款」。评估窗 20 日，相对增长 +38.7%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 现货欧泊/字母吊坠、叠戴细链套装、友谊串珠手链 共用，这个判断不是该 SKU 的独立订单证据。
- 唇膏小礼盒 预测秩 6，动作「测款+预热」。评估窗 20 日，相对增长 +29.0%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 节日甲片 共用，这个判断不是该 SKU 的独立订单证据。
- 法兰绒家庭 PJs 预测秩 8，动作「轻测+内容」。评估窗 20 日，相对增长 +40.3%，形态爬坡。轻测与公开声量同向，回看上维持轻测就够了。 主指标与 燕麦色宽松粗针毛衣 共用，这个判断不是该 SKU 的独立订单证据。
- 燕麦色宽松粗针毛衣 预测秩 9，动作「内容预热」。评估窗 20 日，相对增长 +40.3%，形态爬坡。内容预热要的是讨论起来。公开声量同向，回看上这条预热站得住。 主指标与 法兰绒家庭 PJs 共用，这个判断不是该 SKU 的独立订单证据。

### 声量走平

- squishy 多件装 动作「轻测」（预测秩 7）。评估窗相对增长 +1.5%，落在走平区间。公开声量没有爬坡，也没有明显走弱。维持原轻测强度，不追加。

### 未能对照（pending）

- 镀金中粗圈耳环 的冻结动作是「测款」（预测秩 1）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 叠戴细链套装 的冻结动作是「测款+预热」（预测秩 2）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 友谊串珠手链 的冻结动作是「轻测」（预测秩 3）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 现货欧泊/字母吊坠 的冻结动作是「测款」（预测秩 4）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 节日甲片 的冻结动作是「测款」（预测秩 5）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 唇膏小礼盒 的冻结动作是「测款+预热」（预测秩 6）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- squishy 多件装 的冻结动作是「轻测」（预测秩 7）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 法兰绒家庭 PJs 的冻结动作是「轻测+内容」（预测秩 8）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。
- 燕麦色宽松粗针毛衣 的冻结动作是「内容预热」（预测秩 9）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

### 履约拖累假说

- squishy 多件装：lead_days=12，冻结时按长链路情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是日桶未齐。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。
- 法兰绒家庭 PJs：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是日桶未齐。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。
- 燕麦色宽松粗针毛衣：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是日桶未齐。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。
- squishy 多件装：lead_days=12，冻结时按长链路情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是走平。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。
- 法兰绒家庭 PJs：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是爬坡。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。
- 燕麦色宽松粗针毛衣：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是爬坡。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。

### 边界

- 对照的是 X 完整 UTC 帖量，以及评估窗里真实写进 platform_signals 的其他公开行。
- 本次数源没有 GMV、订单、退货或美仓实测。
- 同一主指标上的多个 SKU 共用一条曲线，排名会并列，不能当成各自的订单。
- Spearman 与 rank MAE 只在增长率可算的 SKU 子集上计算；有效样本少于 3 时 Spearman 为空。
- 形态阈值 ±10% 只用来描述帖量路径。评估窗少于 5 日时只记方向。
- action_hit、timing_hit、checkpoint_actuals 本导出不写入；到点的检查点保持 pending。
- 配置中的 Black_Friday = 2026-11-27。本导出不改这个锚点，也不改 T0/T1 冻结原文。

## T0_2026-11-02_top9

- 冻结日：2026-11-02；状态：soft
- 标签：今日优先 Top9 软冻结基线（可回测）
- 冻结备注：用户要求立即保留今日 Top9 预测作可回测基线；正式硬冻结仍可在 11/8–11/9 另开 hard；公开代理、不编 GMV
- 基线窗：2026-10-26 .. 2026-11-01（冻结日当天不计入）
- 有效样本 n=0，pending=9，Spearman=—，rank MAE=—
- 汇总说明：Public proxy only; rank MAE recomputed on common valid subset; category duplicates not independent. No model calibration until multiple independent windows.

### 镀金中粗圈耳环

English SKU：`gold medium/chunky hoop earrings`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 1 |
| 冻结动作 predicted_action | 测款 |
| 对照用动作 | 测款 |
| urgency | 4.0 |
| demand | 5.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 18.0/20 |
| price_band | $12-28 |

- 发酵窗：2026-11-08 .. 2026-11-15
- 高峰窗：2026-11-11 .. 2026-11-30
- verify_by：2026-12-01
- 冻结时的窗假设：开窗前后种草抬升；TTS 珠宝代理随 BFCM 进入成交峰（预测，非事实）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-09 | 预热/报名启动核 | 已到 | 内容预热或报名讨论相对 11/02 基线启动（非爆发亦可） | pending，本导出不写 hit |
| 2026-11-15 | TTS 窗内珠宝代理 | 已到 | TTS 开窗后珠宝∩gift 公开代理抬升 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | BFCM 窗后公开代理回看是否完成「测款→可见抬升」路径 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 250, 304, 282, 305, 260, 237 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 叠戴细链套装、友谊串珠手链、现货欧泊/字母吊坠 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 250 | — | — | observed |
| 2026-10-28 | 基线 | 304 | — | +21.6 | observed |
| 2026-10-29 | 基线 | 282 | — | -7.2 | observed |
| 2026-10-30 | 基线 | 305 | — | +8.2 | observed |
| 2026-10-31 | 基线 | 260 | — | -14.8 | observed |
| 2026-11-01 | 基线 | 237 | — | -8.8 | observed |
| 2026-11-11 | 评估窗 | 255 | — | — | observed |
| 2026-11-12 | 评估窗 | 333 | — | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | — | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | — | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | — | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | — | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | — | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | — | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | — | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | — | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | — | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | — | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | — | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | — | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | — | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | — | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | — | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | — | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | — | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | — | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 28308 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20665 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20701 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 8416 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 30328 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20332 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20859 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20887 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 16581 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21203 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21823 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21956 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 29513 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 224586 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 9 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：151。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate、YouTube/sampled_video_count_snapshot、YouTube/sampled_video_views_snapshot。

#### 对照解读

镀金中粗圈耳环 的冻结动作是「测款」（预测秩 1）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 叠戴细链套装

English SKU：`layering/paperclip necklace set`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 2 |
| 冻结动作 predicted_action | 测款+预热 |
| 对照用动作 | 测款+预热 |
| urgency | 4.0 |
| demand | 5.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 18.0/20 |
| price_band | $15-35 |

- 发酵窗：2026-11-05 .. 2026-11-12
- 高峰窗：2026-11-11 .. 2026-11-30
- verify_by：2026-12-01
- 冻结时的窗假设：叠戴细链发酵略早于圈耳环，预热窗更长；峰对齐 BFCM（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-08 | 早发酵核 | 已到 | 叠戴细链预热讨论相对基线启动 | pending，本导出不写 hit |
| 2026-11-15 | TTS 窗中核 | 已到 | 开窗后项链/layering∩gift 代理抬升 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | BFCM 后公开代理是否支撑测款+预热动作 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 250, 304, 282, 305, 260, 237 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 镀金中粗圈耳环、友谊串珠手链、现货欧泊/字母吊坠 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 250 | — | — | observed |
| 2026-10-28 | 基线 | 304 | — | +21.6 | observed |
| 2026-10-29 | 基线 | 282 | — | -7.2 | observed |
| 2026-10-30 | 基线 | 305 | — | +8.2 | observed |
| 2026-10-31 | 基线 | 260 | — | -14.8 | observed |
| 2026-11-01 | 基线 | 237 | — | -8.8 | observed |
| 2026-11-11 | 评估窗 | 255 | — | — | observed |
| 2026-11-12 | 评估窗 | 333 | — | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | — | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | — | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | — | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | — | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | — | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | — | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | — | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | — | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | — | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | — | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | — | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | — | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | — | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | — | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | — | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | — | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | — | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | — | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 896482 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 19650 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 7698 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 778971 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 907446 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 26281 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 24028 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 35569 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1501148 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 255983 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 279235 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1554084 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 53642 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 4407 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

叠戴细链套装 的冻结动作是「测款+预热」（预测秩 2）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 友谊串珠手链

English SKU：`friendship/beaded charm bracelet`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 3 |
| 冻结动作 predicted_action | 轻测 |
| 对照用动作 | 轻测 |
| urgency | 4.0 |
| demand | 5.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 18.0/20 |
| price_band | $8-22 |

- 发酵窗：2026-11-10 .. 2026-11-20
- 高峰窗：2026-11-20 .. 2026-11-30
- verify_by：2026-12-01
- 冻结时的窗假设：轻测礼品向串珠，发酵偏 TTS 开窗后；峰在送礼段（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-15 | 轻测中段核 | 已到 | 串珠/友谊手链礼品向公开讨论是否出现 | pending，本导出不写 hit |
| 2026-11-20 | 发酵末端核 | 已到 | 发酵窗末端是否仍维持或抬升 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | 轻测路径事后公开代理回看 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 250, 304, 282, 305, 260, 237 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 镀金中粗圈耳环、叠戴细链套装、现货欧泊/字母吊坠 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 250 | — | — | observed |
| 2026-10-28 | 基线 | 304 | — | +21.6 | observed |
| 2026-10-29 | 基线 | 282 | — | -7.2 | observed |
| 2026-10-30 | 基线 | 305 | — | +8.2 | observed |
| 2026-10-31 | 基线 | 260 | — | -14.8 | observed |
| 2026-11-01 | 基线 | 237 | — | -8.8 | observed |
| 2026-11-11 | 评估窗 | 255 | — | — | observed |
| 2026-11-12 | 评估窗 | 333 | — | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | — | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | — | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | — | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | — | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | — | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | — | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | — | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | — | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | — | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | — | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | — | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | — | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | — | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | — | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | — | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | — | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | — | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | — | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 3101708 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21477027 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 12051946 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 148318495 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 18695068 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 15586161 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 9981035 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 7212388 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11364114 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 107804258 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 107917584 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 108063967 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 112519367 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 119014979 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

友谊串珠手链 的冻结动作是「轻测」（预测秩 3）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 现货欧泊/字母吊坠

English SKU：`opal/birthstone/initial pendant (ready-stock)`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 4 |
| 冻结动作 predicted_action | 测款 |
| 对照用动作 | 测款 |
| urgency | 4.0 |
| demand | 5.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 18.0/20 |
| price_band | $18-45 |

- 发酵窗：2026-11-08 .. 2026-11-18
- 高峰窗：2026-11-11 .. 2026-11-30
- verify_by：2026-12-01
- 冻结时的窗假设：现货吊坠非全定制；开窗种草→BFCM 送礼峰（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-15 | 现货吊坠开窗核 | 已到 | 现货欧泊/字母吊坠公开种草代理抬升（强调非全定制） | pending，本导出不写 hit |
| 2026-11-22 | 送礼段中核 | 已到 | 感恩节前吊坠∩gift 代理是否延续 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | 现货路径是否跑完可验证抬升 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 250, 304, 282, 305, 260, 237 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 镀金中粗圈耳环、叠戴细链套装、友谊串珠手链 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 250 | — | — | observed |
| 2026-10-28 | 基线 | 304 | — | +21.6 | observed |
| 2026-10-29 | 基线 | 282 | — | -7.2 | observed |
| 2026-10-30 | 基线 | 305 | — | +8.2 | observed |
| 2026-10-31 | 基线 | 260 | — | -14.8 | observed |
| 2026-11-01 | 基线 | 237 | — | -8.8 | observed |
| 2026-11-11 | 评估窗 | 255 | — | — | observed |
| 2026-11-12 | 评估窗 | 333 | — | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | — | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | — | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | — | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | — | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | — | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | — | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | — | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | — | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | — | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | — | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | — | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | — | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | — | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | — | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | — | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | — | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | — | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | — | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 139231 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 100660 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 99723 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 100939 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 105926 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 660116 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 111027 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 662403 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 661362 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 898826 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 894885 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 894796 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 334706 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 173131 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

现货欧泊/字母吊坠 的冻结动作是「测款」（预测秩 4）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 节日甲片

English SKU：`holiday press-on nails`。主指标：美甲美妆（`nail_makeup_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 5 |
| 冻结动作 predicted_action | 测款 |
| 对照用动作 | 测款 |
| urgency | 5.0 |
| demand | 4.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 18.0/20 |
| price_band | $8-18 |

- 发酵窗：2026-11-03 .. 2026-11-09
- 高峰窗：2026-11-11 .. 2026-11-20
- verify_by：2026-12-01
- 冻结时的窗假设：赶 Sephora 窗（至 11/9）发酵最早；峰可延到 TTS 前半（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-09 | Sephora 窗截止核 | 已到 | Sephora 结束日节日甲片公开代理是否已热/可测 | pending，本导出不写 hit |
| 2026-11-15 | TTS 延续核 | 已到 | 开窗后甲片代理是否延续到 TTS | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | 早发酵品类窗后公开代理总结 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 181.35（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 122, 117, 106, 105, 109, 121 → 164, 160, 142, 125, 106, 144, 158, 222, 274, 167, 135, 239, 192, 196, 216, 201, 200, 193, 178, 215

主指标与 唇膏小礼盒 共用（`nail_makeup_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 122 | — | — | observed |
| 2026-10-28 | 基线 | 117 | — | -4.1 | observed |
| 2026-10-29 | 基线 | 106 | — | -9.4 | observed |
| 2026-10-30 | 基线 | 105 | — | -0.9 | observed |
| 2026-10-31 | 基线 | 109 | — | +3.8 | observed |
| 2026-11-01 | 基线 | 121 | — | +11.0 | observed |
| 2026-11-11 | 评估窗 | 164 | — | — | observed |
| 2026-11-12 | 评估窗 | 160 | — | -2.4 | observed |
| 2026-11-13 | 评估窗 | 142 | — | -11.2 | observed |
| 2026-11-14 | 评估窗 | 125 | — | -12.0 | observed |
| 2026-11-15 | 评估窗 | 106 | — | -15.2 | observed |
| 2026-11-16 | 评估窗 | 144 | — | +35.8 | observed |
| 2026-11-17 | 评估窗 | 158 | — | +9.7 | observed |
| 2026-11-18 | 评估窗 | 222 | — | +40.5 | observed |
| 2026-11-19 | 评估窗 | 274 | — | +23.4 | observed |
| 2026-11-20 | 评估窗 | 167 | — | -39.1 | observed |
| 2026-11-21 | 评估窗 | 135 | — | -19.2 | observed |
| 2026-11-22 | 评估窗 | 239 | — | +77.0 | observed |
| 2026-11-23 | 评估窗 | 192 | — | -19.7 | observed |
| 2026-11-24 | 评估窗 | 196 | — | +2.1 | observed |
| 2026-11-25 | 评估窗 | 216 | — | +10.2 | observed |
| 2026-11-26 | 评估窗 | 201 | — | -6.9 | observed |
| 2026-11-27 | 评估窗 | 200 | — | -0.5 | observed |
| 2026-11-28 | 评估窗 | 193 | — | -3.5 | observed |
| 2026-11-29 | 评估窗 | 178 | — | -7.8 | observed |
| 2026-11-30 | 评估窗 | 215 | — | +20.8 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 820518 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 447612 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 451676 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 37373497 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 800 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11153907 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10787338 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10757941 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 459074 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 458511 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 700 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 540279 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 800 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 495663 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 800 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 578076 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 696108 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 112672077 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

节日甲片 的冻结动作是「测款」（预测秩 5）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 唇膏小礼盒

English SKU：`lip butter gift set`。主指标：美甲美妆（`nail_makeup_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 6 |
| 冻结动作 predicted_action | 测款+预热 |
| 对照用动作 | 测款+预热 |
| urgency | 5.0 |
| demand | 4.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 18.0/20 |
| price_band | $12-28 |

- 发酵窗：2026-11-03 .. 2026-11-12
- 高峰窗：2026-11-11 .. 2026-11-28
- verify_by：2026-12-01
- 冻结时的窗假设：美妆小礼借 Sephora+TTS 双窗；预热早、成交峰 BFCM 前（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-09 | Sephora 窗美妆核 | 已到 | 唇膏小礼在 Sephora 窗内公开代理热 | pending，本导出不写 hit |
| 2026-11-20 | BFCM 前峰核 | 已到 | 开窗后唇膏礼盒代理进入抬升或维持 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | 测款+预热动作是否被公开代理验证 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 181.35（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 122, 117, 106, 105, 109, 121 → 164, 160, 142, 125, 106, 144, 158, 222, 274, 167, 135, 239, 192, 196, 216, 201, 200, 193, 178, 215

主指标与 节日甲片 共用（`nail_makeup_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 122 | — | — | observed |
| 2026-10-28 | 基线 | 117 | — | -4.1 | observed |
| 2026-10-29 | 基线 | 106 | — | -9.4 | observed |
| 2026-10-30 | 基线 | 105 | — | -0.9 | observed |
| 2026-10-31 | 基线 | 109 | — | +3.8 | observed |
| 2026-11-01 | 基线 | 121 | — | +11.0 | observed |
| 2026-11-11 | 评估窗 | 164 | — | — | observed |
| 2026-11-12 | 评估窗 | 160 | — | -2.4 | observed |
| 2026-11-13 | 评估窗 | 142 | — | -11.2 | observed |
| 2026-11-14 | 评估窗 | 125 | — | -12.0 | observed |
| 2026-11-15 | 评估窗 | 106 | — | -15.2 | observed |
| 2026-11-16 | 评估窗 | 144 | — | +35.8 | observed |
| 2026-11-17 | 评估窗 | 158 | — | +9.7 | observed |
| 2026-11-18 | 评估窗 | 222 | — | +40.5 | observed |
| 2026-11-19 | 评估窗 | 274 | — | +23.4 | observed |
| 2026-11-20 | 评估窗 | 167 | — | -39.1 | observed |
| 2026-11-21 | 评估窗 | 135 | — | -19.2 | observed |
| 2026-11-22 | 评估窗 | 239 | — | +77.0 | observed |
| 2026-11-23 | 评估窗 | 192 | — | -19.7 | observed |
| 2026-11-24 | 评估窗 | 196 | — | +2.1 | observed |
| 2026-11-25 | 评估窗 | 216 | — | +10.2 | observed |
| 2026-11-26 | 评估窗 | 201 | — | -6.9 | observed |
| 2026-11-27 | 评估窗 | 200 | — | -0.5 | observed |
| 2026-11-28 | 评估窗 | 193 | — | -3.5 | observed |
| 2026-11-29 | 评估窗 | 178 | — | -7.8 | observed |
| 2026-11-30 | 评估窗 | 215 | — | +20.8 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 381904 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 377950 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 280442 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 200 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 271143 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 397401 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 415955 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 554892 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 449383 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 284447 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 454990 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 700297 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 665969 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 734646 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 731811 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

唇膏小礼盒 的冻结动作是「测款+预热」（预测秩 6）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### squishy 多件装

English SKU：`soft squishy multipack`。主指标：squishy/毛绒（`squishy_plush_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 7 |
| 冻结动作 predicted_action | 轻测 |
| 对照用动作 | 轻测 |
| urgency | 3.0 |
| demand | 4.0 |
| content | 5.0 |
| fulfill | 4.0 |
| 总分 | 16.0/20 |
| price_band | $8-20 |

- 发酵窗：2026-11-10 .. 2026-11-25
- 高峰窗：2026-11-26 .. 2026-11-30
- verify_by：2026-12-01
- 冻结时的窗假设：解压/小礼发酵在开窗后；峰对齐感恩节周末（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-15 | 开窗后轻测核 | 已到 | 潮玩/squishy 礼品向公开讨论启动 | pending，本导出不写 hit |
| 2026-11-27 | 感恩节周峰核 | 已到 | 感恩节周末解压小礼公开代理是否抬 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | 轻测路径事后公开代理 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 124.55（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 89, 111, 101, 112, 86, 104 → 122, 146, 134, 91, 106, 132, 158, 134, 127, 143, 95, 102, 99, 95, 114, 122, 171, 101, 90, 209

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 89 | — | — | observed |
| 2026-10-28 | 基线 | 111 | — | +24.7 | observed |
| 2026-10-29 | 基线 | 101 | — | -9.0 | observed |
| 2026-10-30 | 基线 | 112 | — | +10.9 | observed |
| 2026-10-31 | 基线 | 86 | — | -23.2 | observed |
| 2026-11-01 | 基线 | 104 | — | +20.9 | observed |
| 2026-11-11 | 评估窗 | 122 | — | — | observed |
| 2026-11-12 | 评估窗 | 146 | — | +19.7 | observed |
| 2026-11-13 | 评估窗 | 134 | — | -8.2 | observed |
| 2026-11-14 | 评估窗 | 91 | — | -32.1 | observed |
| 2026-11-15 | 评估窗 | 106 | — | +16.5 | observed |
| 2026-11-16 | 评估窗 | 132 | — | +24.5 | observed |
| 2026-11-17 | 评估窗 | 158 | — | +19.7 | observed |
| 2026-11-18 | 评估窗 | 134 | — | -15.2 | observed |
| 2026-11-19 | 评估窗 | 127 | — | -5.2 | observed |
| 2026-11-20 | 评估窗 | 143 | — | +12.6 | observed |
| 2026-11-21 | 评估窗 | 95 | — | -33.6 | observed |
| 2026-11-22 | 评估窗 | 102 | — | +7.4 | observed |
| 2026-11-23 | 评估窗 | 99 | — | -2.9 | observed |
| 2026-11-24 | 评估窗 | 95 | — | -4.0 | observed |
| 2026-11-25 | 评估窗 | 114 | — | +20.0 | observed |
| 2026-11-26 | 评估窗 | 122 | — | +7.0 | observed |
| 2026-11-27 | 评估窗 | 171 | — | +40.2 | observed |
| 2026-11-28 | 评估窗 | 101 | — | -40.9 | observed |
| 2026-11-29 | 评估窗 | 90 | — | -10.9 | observed |
| 2026-11-30 | 评估窗 | 209 | — | +132.2 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 69378834 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 8300 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 69603860 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 69724945 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 8500 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 72062847 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 8800 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 70142336 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 6700 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 73431390 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 7400 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 73766405 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 7700 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 85755893 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 7000 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 74924176 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 7900 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 78081987 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 9300 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 78424883 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 8600 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 89262662 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 7700 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 85454667 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 8200 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 131111385 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

squishy 多件装 的冻结动作是「轻测」（预测秩 7）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

squishy 多件装：lead_days=12，冻结时按长链路情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是日桶未齐。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 法兰绒家庭 PJs

English SKU：`matching family Christmas PJs flannel`。主指标：时尚礼赠（`fashion_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 8 |
| 冻结动作 predicted_action | 轻测+内容 |
| 对照用动作 | 轻测+内容 |
| urgency | 3.0 |
| demand | 4.0 |
| content | 5.0 |
| fulfill | 3.0 |
| 总分 | 15.0/20 |
| price_band | 成人$18-35 / 家庭$45-80 |

- 发酵窗：2026-11-15 .. 2026-12-10
- 高峰窗：2026-11-26 .. 2026-12-15
- verify_by：2026-12-20
- 冻结时的窗假设：圣诞家庭套装发酵偏晚、长尾到 12 月中；verify 延至 12/20（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-20 | 内容启动核 | 已到 | 家庭圣诞 PJs 内容/穿搭代理是否启动 | pending，本导出不写 hit |
| 2026-12-01 | BFCM 后中核 | 已到 | 感恩节/BFCM 后 PJs 公开代理是否进入送礼抬升 | pending，本导出不写 hit |
| 2026-12-20 | 圣诞长尾核 | 未到期 | 长尾送礼段公开代理是否兑现发酵窗 | 未到期，不提前填 actual |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 334.80（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 193, 217, 199, 277, 211, 236 → 244, 292, 240, 228, 149, 203, 220, 241, 1827, 519, 190, 200, 232, 318, 242, 311, 288, 256, 238, 258

主指标与 燕麦色宽松粗针毛衣 共用（`fashion_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 193 | — | — | observed |
| 2026-10-28 | 基线 | 217 | — | +12.4 | observed |
| 2026-10-29 | 基线 | 199 | — | -8.3 | observed |
| 2026-10-30 | 基线 | 277 | — | +39.2 | observed |
| 2026-10-31 | 基线 | 211 | — | -23.8 | observed |
| 2026-11-01 | 基线 | 236 | — | +11.8 | observed |
| 2026-11-11 | 评估窗 | 244 | — | — | observed |
| 2026-11-12 | 评估窗 | 292 | — | +19.7 | observed |
| 2026-11-13 | 评估窗 | 240 | — | -17.8 | observed |
| 2026-11-14 | 评估窗 | 228 | — | -5.0 | observed |
| 2026-11-15 | 评估窗 | 149 | — | -34.6 | observed |
| 2026-11-16 | 评估窗 | 203 | — | +36.2 | observed |
| 2026-11-17 | 评估窗 | 220 | — | +8.4 | observed |
| 2026-11-18 | 评估窗 | 241 | — | +9.5 | observed |
| 2026-11-19 | 评估窗 | 1827 | — | +658.1 | observed |
| 2026-11-20 | 评估窗 | 519 | — | -71.6 | observed |
| 2026-11-21 | 评估窗 | 190 | — | -63.4 | observed |
| 2026-11-22 | 评估窗 | 200 | — | +5.3 | observed |
| 2026-11-23 | 评估窗 | 232 | — | +16.0 | observed |
| 2026-11-24 | 评估窗 | 318 | — | +37.1 | observed |
| 2026-11-25 | 评估窗 | 242 | — | -23.9 | observed |
| 2026-11-26 | 评估窗 | 311 | — | +28.5 | observed |
| 2026-11-27 | 评估窗 | 288 | — | -7.4 | observed |
| 2026-11-28 | 评估窗 | 256 | — | -11.1 | observed |
| 2026-11-29 | 评估窗 | 238 | — | -7.0 | observed |
| 2026-11-30 | 评估窗 | 258 | — | +8.4 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 9885681 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10425498 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10477118 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11722876 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 10 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11850738 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 1 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 2785 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 13321010 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 3688 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 5208 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 5322 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 5449 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 3 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 6778 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 3 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 7024 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 3654 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

法兰绒家庭 PJs 的冻结动作是「轻测+内容」（预测秩 8）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

法兰绒家庭 PJs：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是日桶未齐。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

### 燕麦色宽松粗针毛衣

English SKU：`cream/oatmeal oversized chunky knit`。主指标：时尚礼赠（`fashion_gift_posts`）。

#### 预测情况

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 9 |
| 冻结动作 predicted_action | 内容预热 |
| 对照用动作 | 内容预热 |
| urgency | 3.0 |
| demand | 4.0 |
| content | 5.0 |
| fulfill | 3.0 |
| 总分 | 15.0/20 |
| price_band | 内容向 |

- 发酵窗：2026-11-05 .. 2026-11-25
- 高峰窗：2026-11-26 .. 2026-11-30
- verify_by：2026-12-01
- 冻结时的窗假设：动作是内容预热：发酵看穿搭/讨论代理，成交峰 BFCM；hit 偏内容非强转化（预测）

| 日期 | 标签 | 是否已到 | 预期公开信号 | 本导出的对照 |
| --- | --- | --- | --- | --- |
| 2026-11-12 | 内容起量核 | 已到 | oversized/oatmeal knit 穿搭内容代理是否起量 | pending，本导出不写 hit |
| 2026-11-28 | BFCM 内容峰核 | 已到 | BFCM 期间针织穿搭公开讨论是否维持/抬升 | pending，本导出不写 hit |
| 2026-12-01 | 窗后回看 | 已到 | 内容预热路径事后公开代理回看 | pending，本导出不写 hit |

#### 数据爬坡

基线 2026-10-26 .. 2026-11-01 日均 —（6/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 334.80（20/20 日有数）。窗口帖量合计 —。形态：日桶未齐。基线或评估窗有缺失日。缺失保持 pending，不写成 0。

帖量曲线（基线 → 评估窗）：—, 193, 217, 199, 277, 211, 236 → 244, 292, 240, 228, 149, 203, 220, 241, 1827, 519, 190, 200, 232, 318, 242, 311, 288, 256, 238, 258

主指标与 法兰绒家庭 PJs 共用（`fashion_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 基线 | — | — | — | pending |
| 2026-10-27 | 基线 | 193 | — | — | observed |
| 2026-10-28 | 基线 | 217 | — | +12.4 | observed |
| 2026-10-29 | 基线 | 199 | — | -8.3 | observed |
| 2026-10-30 | 基线 | 277 | — | +39.2 | observed |
| 2026-10-31 | 基线 | 211 | — | -23.8 | observed |
| 2026-11-01 | 基线 | 236 | — | +11.8 | observed |
| 2026-11-11 | 评估窗 | 244 | — | — | observed |
| 2026-11-12 | 评估窗 | 292 | — | +19.7 | observed |
| 2026-11-13 | 评估窗 | 240 | — | -17.8 | observed |
| 2026-11-14 | 评估窗 | 228 | — | -5.0 | observed |
| 2026-11-15 | 评估窗 | 149 | — | -34.6 | observed |
| 2026-11-16 | 评估窗 | 203 | — | +36.2 | observed |
| 2026-11-17 | 评估窗 | 220 | — | +8.4 | observed |
| 2026-11-18 | 评估窗 | 241 | — | +9.5 | observed |
| 2026-11-19 | 评估窗 | 1827 | — | +658.1 | observed |
| 2026-11-20 | 评估窗 | 519 | — | -71.6 | observed |
| 2026-11-21 | 评估窗 | 190 | — | -63.4 | observed |
| 2026-11-22 | 评估窗 | 200 | — | +5.3 | observed |
| 2026-11-23 | 评估窗 | 232 | — | +16.0 | observed |
| 2026-11-24 | 评估窗 | 318 | — | +37.1 | observed |
| 2026-11-25 | 评估窗 | 242 | — | -23.9 | observed |
| 2026-11-26 | 评估窗 | 311 | — | +28.5 | observed |
| 2026-11-27 | 评估窗 | 288 | — | -7.4 | observed |
| 2026-11-28 | 评估窗 | 256 | — | -11.1 | observed |
| 2026-11-29 | 评估窗 | 238 | — | -7.0 | observed |
| 2026-11-30 | 评估窗 | 258 | — | +8.4 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 837603 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1241516 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 988848 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 2302635 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 857921 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 881514 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 943936 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1254370 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 56.06 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 868162 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 689394 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 352243 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 563143 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 727168 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 492106 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

燕麦色宽松粗针毛衣 的冻结动作是「内容预热」（预测秩 9）。基线或评估窗的完整日桶不齐，或基线不能做比。这次不复核这条建议，也不把缺口写成没有需求。

燕麦色宽松粗针毛衣：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是日桶未齐。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。

pending 备注：Pending: missing full evaluation/baseline days or zero baseline; never impute actual.

## T1_2026-11-08_top9

- 冻结日：2026-11-08；状态：hard
- 标签：director_v1 hard
- 冻结备注：New Live five-dimension baseline; T0 unchanged
- 基线窗：2026-11-01 .. 2026-11-07（冻结日当天不计入）
- 有效样本 n=9，pending=0，Spearman=-0.3689，rank MAE=3.222
- 汇总说明：Public proxy only; rank MAE recomputed on common valid subset; category duplicates not independent. No model calibration until multiple independent windows.

### 节日甲片

English SKU：`holiday press-on nails`。主指标：美甲美妆（`nail_makeup_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「测款」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 1 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 测款 |
| urgency | — |
| demand | 2.3 |
| content | 2.7 |
| fulfill | 4.2 |
| 总分 | 17.2/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 2.3 | 2.7 | 4.2 | 3.9 | 3.5 | 17.2 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 5，动作「测款」，总分 18.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 140.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 181.35（20/20 日有数）。窗口帖量合计 3627。形态：爬坡。相对增长 +29.0%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：120, 164, 141, 123, 151, 145, 140 → 164, 160, 142, 125, 106, 144, 158, 222, 274, 167, 135, 239, 192, 196, 216, 201, 200, 193, 178, 215

主指标与 唇膏小礼盒 共用（`nail_makeup_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 120 | 0.854 | — | observed |
| 2026-11-02 | 基线 | 164 | 1.167 | +36.7 | observed |
| 2026-11-03 | 基线 | 141 | 1.003 | -14.0 | observed |
| 2026-11-04 | 基线 | 123 | 0.875 | -12.8 | observed |
| 2026-11-05 | 基线 | 151 | 1.074 | +22.8 | observed |
| 2026-11-06 | 基线 | 145 | 1.032 | -4.0 | observed |
| 2026-11-07 | 基线 | 140 | 0.996 | -3.4 | observed |
| 2026-11-11 | 评估窗 | 164 | 1.167 | — | observed |
| 2026-11-12 | 评估窗 | 160 | 1.138 | -2.4 | observed |
| 2026-11-13 | 评估窗 | 142 | 1.010 | -11.2 | observed |
| 2026-11-14 | 评估窗 | 125 | 0.889 | -12.0 | observed |
| 2026-11-15 | 评估窗 | 106 | 0.754 | -15.2 | observed |
| 2026-11-16 | 评估窗 | 144 | 1.024 | +35.8 | observed |
| 2026-11-17 | 评估窗 | 158 | 1.124 | +9.7 | observed |
| 2026-11-18 | 评估窗 | 222 | 1.579 | +40.5 | observed |
| 2026-11-19 | 评估窗 | 274 | 1.949 | +23.4 | observed |
| 2026-11-20 | 评估窗 | 167 | 1.188 | -39.1 | observed |
| 2026-11-21 | 评估窗 | 135 | 0.960 | -19.2 | observed |
| 2026-11-22 | 评估窗 | 239 | 1.700 | +77.0 | observed |
| 2026-11-23 | 评估窗 | 192 | 1.366 | -19.7 | observed |
| 2026-11-24 | 评估窗 | 196 | 1.394 | +2.1 | observed |
| 2026-11-25 | 评估窗 | 216 | 1.537 | +10.2 | observed |
| 2026-11-26 | 评估窗 | 201 | 1.430 | -6.9 | observed |
| 2026-11-27 | 评估窗 | 200 | 1.423 | -0.5 | observed |
| 2026-11-28 | 评估窗 | 193 | 1.373 | -3.5 | observed |
| 2026-11-29 | 评估窗 | 178 | 1.266 | -7.8 | observed |
| 2026-11-30 | 评估窗 | 215 | 1.530 | +20.8 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 820518 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 447612 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 451676 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 37373497 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 800 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11153907 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10787338 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10757941 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 459074 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 458511 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 700 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 540279 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 800 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 495663 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 800 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 578076 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 696108 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 600 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 112672077 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

节日甲片 预测秩 1，动作「测款」。评估窗 20 日，相对增长 +29.0%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 唇膏小礼盒 共用，这个判断不是该 SKU 的独立订单证据。

### 现货欧泊/字母吊坠

English SKU：`opal/birthstone/initial pendant (ready-stock)`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「测款」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 2 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 测款 |
| urgency | — |
| demand | 1.9 |
| content | 2.6 |
| fulfill | 4.2 |
| 总分 | 16.2/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 1.9 | 2.6 | 4.2 | 3.1 | 4.0 | 16.2 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 4，动作「测款」，总分 18.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 266.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 7393。形态：爬坡。相对增长 +38.7%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：235, 281, 292, 305, 253, 256, 244 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 叠戴细链套装、友谊串珠手链、镀金中粗圈耳环 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 235 | 0.882 | — | observed |
| 2026-11-02 | 基线 | 281 | 1.054 | +19.6 | observed |
| 2026-11-03 | 基线 | 292 | 1.095 | +3.9 | observed |
| 2026-11-04 | 基线 | 305 | 1.144 | +4.5 | observed |
| 2026-11-05 | 基线 | 253 | 0.949 | -17.0 | observed |
| 2026-11-06 | 基线 | 256 | 0.960 | +1.2 | observed |
| 2026-11-07 | 基线 | 244 | 0.915 | -4.7 | observed |
| 2026-11-11 | 评估窗 | 255 | 0.957 | — | observed |
| 2026-11-12 | 评估窗 | 333 | 1.249 | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | 0.960 | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | 1.058 | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | 1.152 | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | 1.088 | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | 1.122 | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | 1.077 | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | 4.382 | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | 1.868 | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | 1.047 | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | 0.975 | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | 1.283 | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | 1.553 | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | 1.204 | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | 1.335 | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | 1.861 | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | 1.208 | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | 1.054 | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | 1.302 | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 139231 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 100660 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 99723 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 100939 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 105926 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 660116 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 111027 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 662403 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 661362 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 898826 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 894885 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 894796 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 334706 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 173131 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

现货欧泊/字母吊坠 预测秩 2，动作「测款」。评估窗 20 日，相对增长 +38.7%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 叠戴细链套装、友谊串珠手链、镀金中粗圈耳环 共用，这个判断不是该 SKU 的独立订单证据。

### 叠戴细链套装

English SKU：`layering/paperclip necklace set`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「测款+预热」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 3 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 测款+预热 |
| urgency | — |
| demand | 1.9 |
| content | 2.6 |
| fulfill | 4.2 |
| 总分 | 16.0/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 1.9 | 2.6 | 4.2 | 3.4 | 3.5 | 16.0 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 2，动作「测款+预热」，总分 18.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 266.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 7393。形态：爬坡。相对增长 +38.7%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：235, 281, 292, 305, 253, 256, 244 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 现货欧泊/字母吊坠、友谊串珠手链、镀金中粗圈耳环 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 235 | 0.882 | — | observed |
| 2026-11-02 | 基线 | 281 | 1.054 | +19.6 | observed |
| 2026-11-03 | 基线 | 292 | 1.095 | +3.9 | observed |
| 2026-11-04 | 基线 | 305 | 1.144 | +4.5 | observed |
| 2026-11-05 | 基线 | 253 | 0.949 | -17.0 | observed |
| 2026-11-06 | 基线 | 256 | 0.960 | +1.2 | observed |
| 2026-11-07 | 基线 | 244 | 0.915 | -4.7 | observed |
| 2026-11-11 | 评估窗 | 255 | 0.957 | — | observed |
| 2026-11-12 | 评估窗 | 333 | 1.249 | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | 0.960 | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | 1.058 | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | 1.152 | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | 1.088 | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | 1.122 | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | 1.077 | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | 4.382 | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | 1.868 | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | 1.047 | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | 0.975 | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | 1.283 | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | 1.553 | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | 1.204 | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | 1.335 | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | 1.861 | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | 1.208 | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | 1.054 | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | 1.302 | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 896482 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 19650 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 7698 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 778971 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 907446 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 26281 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 24028 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 35569 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1501148 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 255983 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 279235 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1554084 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 53642 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 4407 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

叠戴细链套装 预测秩 3，动作「测款+预热」。评估窗 20 日，相对增长 +38.7%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 现货欧泊/字母吊坠、友谊串珠手链、镀金中粗圈耳环 共用，这个判断不是该 SKU 的独立订单证据。

### 友谊串珠手链

English SKU：`friendship/beaded charm bracelet`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「轻测」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 4 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 轻测 |
| urgency | — |
| demand | 1.9 |
| content | 2.6 |
| fulfill | 4.2 |
| 总分 | 16.0/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 1.9 | 2.6 | 4.2 | 3.1 | 3.8 | 16.0 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 3，动作「轻测」，总分 18.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 266.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 7393。形态：爬坡。相对增长 +38.7%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：235, 281, 292, 305, 253, 256, 244 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 现货欧泊/字母吊坠、叠戴细链套装、镀金中粗圈耳环 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 235 | 0.882 | — | observed |
| 2026-11-02 | 基线 | 281 | 1.054 | +19.6 | observed |
| 2026-11-03 | 基线 | 292 | 1.095 | +3.9 | observed |
| 2026-11-04 | 基线 | 305 | 1.144 | +4.5 | observed |
| 2026-11-05 | 基线 | 253 | 0.949 | -17.0 | observed |
| 2026-11-06 | 基线 | 256 | 0.960 | +1.2 | observed |
| 2026-11-07 | 基线 | 244 | 0.915 | -4.7 | observed |
| 2026-11-11 | 评估窗 | 255 | 0.957 | — | observed |
| 2026-11-12 | 评估窗 | 333 | 1.249 | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | 0.960 | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | 1.058 | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | 1.152 | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | 1.088 | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | 1.122 | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | 1.077 | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | 4.382 | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | 1.868 | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | 1.047 | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | 0.975 | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | 1.283 | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | 1.553 | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | 1.204 | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | 1.335 | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | 1.861 | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | 1.208 | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | 1.054 | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | 1.302 | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 3101708 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21477027 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 12051946 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 148318495 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 18695068 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 15586161 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 9981035 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 7212388 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11364114 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 107804258 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 107917584 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 108063967 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 112519367 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 119014979 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

友谊串珠手链 预测秩 4，动作「轻测」。评估窗 20 日，相对增长 +38.7%，形态爬坡。轻测与公开声量同向，回看上维持轻测就够了。 主指标与 现货欧泊/字母吊坠、叠戴细链套装、镀金中粗圈耳环 共用，这个判断不是该 SKU 的独立订单证据。

### 镀金中粗圈耳环

English SKU：`gold medium/chunky hoop earrings`。主指标：珠宝礼赠（`jewelry_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「测款」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 5 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 测款 |
| urgency | — |
| demand | 1.9 |
| content | 2.6 |
| fulfill | 4.2 |
| 总分 | 15.7/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 1.9 | 2.6 | 4.2 | 3.1 | 3.5 | 15.7 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 1，动作「测款」，总分 18.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 266.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 369.65（20/20 日有数）。窗口帖量合计 7393。形态：爬坡。相对增长 +38.7%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：235, 281, 292, 305, 253, 256, 244 → 255, 333, 256, 282, 307, 290, 299, 287, 1168, 498, 279, 260, 342, 414, 321, 356, 496, 322, 281, 347

主指标与 现货欧泊/字母吊坠、叠戴细链套装、友谊串珠手链 共用（`jewelry_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 235 | 0.882 | — | observed |
| 2026-11-02 | 基线 | 281 | 1.054 | +19.6 | observed |
| 2026-11-03 | 基线 | 292 | 1.095 | +3.9 | observed |
| 2026-11-04 | 基线 | 305 | 1.144 | +4.5 | observed |
| 2026-11-05 | 基线 | 253 | 0.949 | -17.0 | observed |
| 2026-11-06 | 基线 | 256 | 0.960 | +1.2 | observed |
| 2026-11-07 | 基线 | 244 | 0.915 | -4.7 | observed |
| 2026-11-11 | 评估窗 | 255 | 0.957 | — | observed |
| 2026-11-12 | 评估窗 | 333 | 1.249 | +30.6 | observed |
| 2026-11-13 | 评估窗 | 256 | 0.960 | -23.1 | observed |
| 2026-11-14 | 评估窗 | 282 | 1.058 | +10.2 | observed |
| 2026-11-15 | 评估窗 | 307 | 1.152 | +8.9 | observed |
| 2026-11-16 | 评估窗 | 290 | 1.088 | -5.5 | observed |
| 2026-11-17 | 评估窗 | 299 | 1.122 | +3.1 | observed |
| 2026-11-18 | 评估窗 | 287 | 1.077 | -4.0 | observed |
| 2026-11-19 | 评估窗 | 1168 | 4.382 | +307.0 | observed |
| 2026-11-20 | 评估窗 | 498 | 1.868 | -57.4 | observed |
| 2026-11-21 | 评估窗 | 279 | 1.047 | -44.0 | observed |
| 2026-11-22 | 评估窗 | 260 | 0.975 | -6.8 | observed |
| 2026-11-23 | 评估窗 | 342 | 1.283 | +31.5 | observed |
| 2026-11-24 | 评估窗 | 414 | 1.553 | +21.1 | observed |
| 2026-11-25 | 评估窗 | 321 | 1.204 | -22.5 | observed |
| 2026-11-26 | 评估窗 | 356 | 1.335 | +10.9 | observed |
| 2026-11-27 | 评估窗 | 496 | 1.861 | +39.3 | observed |
| 2026-11-28 | 评估窗 | 322 | 1.208 | -35.1 | observed |
| 2026-11-29 | 评估窗 | 281 | 1.054 | -12.7 | observed |
| 2026-11-30 | 评估窗 | 347 | 1.302 | +23.5 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 28308 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20665 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20701 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 8416 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 30328 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 12 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20332 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20859 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 20887 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 16581 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21203 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21823 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 21956 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 14 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 29513 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 13 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 224586 | snapshot |
| 2026-11-25 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |

另有 9 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：151。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate、YouTube/sampled_video_count_snapshot、YouTube/sampled_video_views_snapshot。

#### 对照解读

镀金中粗圈耳环 预测秩 5，动作「测款」。评估窗 20 日，相对增长 +38.7%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 现货欧泊/字母吊坠、叠戴细链套装、友谊串珠手链 共用，这个判断不是该 SKU 的独立订单证据。

### 唇膏小礼盒

English SKU：`lip butter gift set`。主指标：美甲美妆（`nail_makeup_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「测款+预热」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 6 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 测款+预热 |
| urgency | — |
| demand | 2.3 |
| content | 2.6 |
| fulfill | 4.2 |
| 总分 | 15.4/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 2.3 | 2.6 | 4.2 | 3.9 | 2.5 | 15.4 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 6，动作「测款+预热」，总分 18.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 140.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 181.35（20/20 日有数）。窗口帖量合计 3627。形态：爬坡。相对增长 +29.0%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：120, 164, 141, 123, 151, 145, 140 → 164, 160, 142, 125, 106, 144, 158, 222, 274, 167, 135, 239, 192, 196, 216, 201, 200, 193, 178, 215

主指标与 节日甲片 共用（`nail_makeup_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 120 | 0.854 | — | observed |
| 2026-11-02 | 基线 | 164 | 1.167 | +36.7 | observed |
| 2026-11-03 | 基线 | 141 | 1.003 | -14.0 | observed |
| 2026-11-04 | 基线 | 123 | 0.875 | -12.8 | observed |
| 2026-11-05 | 基线 | 151 | 1.074 | +22.8 | observed |
| 2026-11-06 | 基线 | 145 | 1.032 | -4.0 | observed |
| 2026-11-07 | 基线 | 140 | 0.996 | -3.4 | observed |
| 2026-11-11 | 评估窗 | 164 | 1.167 | — | observed |
| 2026-11-12 | 评估窗 | 160 | 1.138 | -2.4 | observed |
| 2026-11-13 | 评估窗 | 142 | 1.010 | -11.2 | observed |
| 2026-11-14 | 评估窗 | 125 | 0.889 | -12.0 | observed |
| 2026-11-15 | 评估窗 | 106 | 0.754 | -15.2 | observed |
| 2026-11-16 | 评估窗 | 144 | 1.024 | +35.8 | observed |
| 2026-11-17 | 评估窗 | 158 | 1.124 | +9.7 | observed |
| 2026-11-18 | 评估窗 | 222 | 1.579 | +40.5 | observed |
| 2026-11-19 | 评估窗 | 274 | 1.949 | +23.4 | observed |
| 2026-11-20 | 评估窗 | 167 | 1.188 | -39.1 | observed |
| 2026-11-21 | 评估窗 | 135 | 0.960 | -19.2 | observed |
| 2026-11-22 | 评估窗 | 239 | 1.700 | +77.0 | observed |
| 2026-11-23 | 评估窗 | 192 | 1.366 | -19.7 | observed |
| 2026-11-24 | 评估窗 | 196 | 1.394 | +2.1 | observed |
| 2026-11-25 | 评估窗 | 216 | 1.537 | +10.2 | observed |
| 2026-11-26 | 评估窗 | 201 | 1.430 | -6.9 | observed |
| 2026-11-27 | 评估窗 | 200 | 1.423 | -0.5 | observed |
| 2026-11-28 | 评估窗 | 193 | 1.373 | -3.5 | observed |
| 2026-11-29 | 评估窗 | 178 | 1.266 | -7.8 | observed |
| 2026-11-30 | 评估窗 | 215 | 1.530 | +20.8 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 381904 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 377950 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 280442 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 200 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 271143 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 397401 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 415955 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 554892 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 300 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 449383 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 284447 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 454990 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 700297 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 665969 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 400 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 15 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 734646 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 500 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 731811 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

唇膏小礼盒 预测秩 6，动作「测款+预热」。评估窗 20 日，相对增长 +29.0%，形态爬坡。测款/预热与公开声量同向，回看上站得住。范围仍是轻测，帖量抬升本身不是加仓依据。 主指标与 节日甲片 共用，这个判断不是该 SKU 的独立订单证据。

### squishy 多件装

English SKU：`soft squishy multipack`。主指标：squishy/毛绒（`squishy_plush_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「轻测」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 7 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 轻测 |
| urgency | — |
| demand | 2.4 |
| content | 2.7 |
| fulfill | 2.1 |
| 总分 | 13.4/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 2.4 | 2.7 | 2.1 | 3.0 | 2.9 | 13.4 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 7，动作「轻测」，总分 16.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 122.71（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 124.55（20/20 日有数）。窗口帖量合计 2491。形态：走平。相对增长 +1.5%。变化落在 ±10% 以内。

帖量曲线（基线 → 评估窗）：104, 112, 106, 95, 177, 158, 107 → 122, 146, 134, 91, 106, 132, 158, 134, 127, 143, 95, 102, 99, 95, 114, 122, 171, 101, 90, 209

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 104 | 0.848 | — | observed |
| 2026-11-02 | 基线 | 112 | 0.913 | +7.7 | observed |
| 2026-11-03 | 基线 | 106 | 0.864 | -5.4 | observed |
| 2026-11-04 | 基线 | 95 | 0.774 | -10.4 | observed |
| 2026-11-05 | 基线 | 177 | 1.442 | +86.3 | observed |
| 2026-11-06 | 基线 | 158 | 1.288 | -10.7 | observed |
| 2026-11-07 | 基线 | 107 | 0.872 | -32.3 | observed |
| 2026-11-11 | 评估窗 | 122 | 0.994 | — | observed |
| 2026-11-12 | 评估窗 | 146 | 1.190 | +19.7 | observed |
| 2026-11-13 | 评估窗 | 134 | 1.092 | -8.2 | observed |
| 2026-11-14 | 评估窗 | 91 | 0.742 | -32.1 | observed |
| 2026-11-15 | 评估窗 | 106 | 0.864 | +16.5 | observed |
| 2026-11-16 | 评估窗 | 132 | 1.076 | +24.5 | observed |
| 2026-11-17 | 评估窗 | 158 | 1.288 | +19.7 | observed |
| 2026-11-18 | 评估窗 | 134 | 1.092 | -15.2 | observed |
| 2026-11-19 | 评估窗 | 127 | 1.035 | -5.2 | observed |
| 2026-11-20 | 评估窗 | 143 | 1.165 | +12.6 | observed |
| 2026-11-21 | 评估窗 | 95 | 0.774 | -33.6 | observed |
| 2026-11-22 | 评估窗 | 102 | 0.831 | +7.4 | observed |
| 2026-11-23 | 评估窗 | 99 | 0.807 | -2.9 | observed |
| 2026-11-24 | 评估窗 | 95 | 0.774 | -4.0 | observed |
| 2026-11-25 | 评估窗 | 114 | 0.929 | +20.0 | observed |
| 2026-11-26 | 评估窗 | 122 | 0.994 | +7.0 | observed |
| 2026-11-27 | 评估窗 | 171 | 1.393 | +40.2 | observed |
| 2026-11-28 | 评估窗 | 101 | 0.823 | -40.9 | observed |
| 2026-11-29 | 评估窗 | 90 | 0.733 | -10.9 | observed |
| 2026-11-30 | 评估窗 | 209 | 1.703 | +132.2 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 69378834 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 8300 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 69603860 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 69724945 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 8500 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 72062847 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 8800 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 70142336 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 6700 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 73431390 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 7400 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 73766405 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 7700 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 85755893 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 7000 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 74924176 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 7900 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 78081987 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 9300 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 18 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 78424883 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 8600 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 89262662 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 7700 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 16 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 85454667 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 8200 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 17 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 131111385 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

squishy 多件装 动作「轻测」（预测秩 7）。评估窗相对增长 +1.5%，落在走平区间。公开声量没有爬坡，也没有明显走弱。维持原轻测强度，不追加。

squishy 多件装：lead_days=12，冻结时按长链路情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是走平。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。

### 法兰绒家庭 PJs

English SKU：`matching family Christmas PJs flannel`。主指标：时尚礼赠（`fashion_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「轻测+内容」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 8 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 轻测+内容 |
| urgency | — |
| demand | 2.0 |
| content | 2.6 |
| fulfill | 1.6 |
| 总分 | 12.6/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2.6 | 1.6 | 1.8 | 4.0 | 12.6 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 8，动作「轻测+内容」，总分 15.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 238.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 334.80（20/20 日有数）。窗口帖量合计 6696。形态：爬坡。相对增长 +40.3%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：235, 246, 227, 278, 209, 256, 219 → 244, 292, 240, 228, 149, 203, 220, 241, 1827, 519, 190, 200, 232, 318, 242, 311, 288, 256, 238, 258

主指标与 燕麦色宽松粗针毛衣 共用（`fashion_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 235 | 0.985 | — | observed |
| 2026-11-02 | 基线 | 246 | 1.031 | +4.7 | observed |
| 2026-11-03 | 基线 | 227 | 0.952 | -7.7 | observed |
| 2026-11-04 | 基线 | 278 | 1.165 | +22.5 | observed |
| 2026-11-05 | 基线 | 209 | 0.876 | -24.8 | observed |
| 2026-11-06 | 基线 | 256 | 1.073 | +22.5 | observed |
| 2026-11-07 | 基线 | 219 | 0.918 | -14.5 | observed |
| 2026-11-11 | 评估窗 | 244 | 1.023 | — | observed |
| 2026-11-12 | 评估窗 | 292 | 1.224 | +19.7 | observed |
| 2026-11-13 | 评估窗 | 240 | 1.006 | -17.8 | observed |
| 2026-11-14 | 评估窗 | 228 | 0.956 | -5.0 | observed |
| 2026-11-15 | 评估窗 | 149 | 0.625 | -34.6 | observed |
| 2026-11-16 | 评估窗 | 203 | 0.851 | +36.2 | observed |
| 2026-11-17 | 评估窗 | 220 | 0.922 | +8.4 | observed |
| 2026-11-18 | 评估窗 | 241 | 1.010 | +9.5 | observed |
| 2026-11-19 | 评估窗 | 1827 | 7.658 | +658.1 | observed |
| 2026-11-20 | 评估窗 | 519 | 2.175 | -71.6 | observed |
| 2026-11-21 | 评估窗 | 190 | 0.796 | -63.4 | observed |
| 2026-11-22 | 评估窗 | 200 | 0.838 | +5.3 | observed |
| 2026-11-23 | 评估窗 | 232 | 0.973 | +16.0 | observed |
| 2026-11-24 | 评估窗 | 318 | 1.333 | +37.1 | observed |
| 2026-11-25 | 评估窗 | 242 | 1.014 | -23.9 | observed |
| 2026-11-26 | 评估窗 | 311 | 1.304 | +28.5 | observed |
| 2026-11-27 | 评估窗 | 288 | 1.207 | -7.4 | observed |
| 2026-11-28 | 评估窗 | 256 | 1.073 | -11.1 | observed |
| 2026-11-29 | 评估窗 | 238 | 0.998 | -7.0 | observed |
| 2026-11-30 | 评估窗 | 258 | 1.081 | +8.4 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 9885681 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10425498 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 10477118 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11722876 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 10 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 11850738 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 1 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 2785 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 11 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 13321010 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 3688 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 5208 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 5322 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 5449 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 3 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 6778 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 3 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 7024 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 2 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 3654 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

法兰绒家庭 PJs 预测秩 8，动作「轻测+内容」。评估窗 20 日，相对增长 +40.3%，形态爬坡。轻测与公开声量同向，回看上维持轻测就够了。 主指标与 燕麦色宽松粗针毛衣 共用，这个判断不是该 SKU 的独立订单证据。

法兰绒家庭 PJs：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是爬坡。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。

### 燕麦色宽松粗针毛衣

English SKU：`cream/oatmeal oversized chunky knit`。主指标：时尚礼赠（`fashion_gift_posts`）。

#### 预测情况

本行 predicted_action 是 Live hard freeze。回看对照采用 T0 原动作「内容预热」。两列都留在预测情况里。

| 字段 | 冻结时写下的值 |
| --- | --- |
| 预测秩 predicted_rank | 9 |
| 冻结动作 predicted_action | Live hard freeze |
| 对照用动作 | 内容预热 |
| urgency | — |
| demand | 2.0 |
| content | 2.6 |
| fulfill | 1.6 |
| 总分 | 11.5/25 |
| price_band | — |

这一行的总分按 Live 五维 /25 读。它和 T0 四维 /20 不是同一个尺子，两边的分不能相减。

| D | C | F | M | W | Live |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2.6 | 1.6 | 1.8 | 3.5 | 11.5 |

参照另一条冻结 T0_2026-11-02_top9：预测秩 9，动作「内容预热」，总分 15.0。这不是本条 freeze 行上的字段。

无 prediction_timing 记录。

无 prediction_checkpoints。

#### 数据爬坡

基线 2026-11-01 .. 2026-11-07 日均 238.57（7/7 日有数）。评估窗 2026-11-11 .. 2026-11-30 日均 334.80（20/20 日有数）。窗口帖量合计 6696。形态：爬坡。相对增长 +40.3%。评估窗日均高于冻结前 7 日日均，路径不是冲高回落。

帖量曲线（基线 → 评估窗）：235, 246, 227, 278, 209, 256, 219 → 244, 292, 240, 228, 149, 203, 220, 241, 1827, 519, 190, 200, 232, 318, 242, 311, 288, 256, 238, 258

主指标与 法兰绒家庭 PJs 共用（`fashion_gift_posts`）。曲线相同，不是各自的订单。

| 日期 | 阶段 | 帖量 | 相对基线指数 | 日环比% | 状态 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-01 | 基线 | 235 | 0.985 | — | observed |
| 2026-11-02 | 基线 | 246 | 1.031 | +4.7 | observed |
| 2026-11-03 | 基线 | 227 | 0.952 | -7.7 | observed |
| 2026-11-04 | 基线 | 278 | 1.165 | +22.5 | observed |
| 2026-11-05 | 基线 | 209 | 0.876 | -24.8 | observed |
| 2026-11-06 | 基线 | 256 | 1.073 | +22.5 | observed |
| 2026-11-07 | 基线 | 219 | 0.918 | -14.5 | observed |
| 2026-11-11 | 评估窗 | 244 | 1.023 | — | observed |
| 2026-11-12 | 评估窗 | 292 | 1.224 | +19.7 | observed |
| 2026-11-13 | 评估窗 | 240 | 1.006 | -17.8 | observed |
| 2026-11-14 | 评估窗 | 228 | 0.956 | -5.0 | observed |
| 2026-11-15 | 评估窗 | 149 | 0.625 | -34.6 | observed |
| 2026-11-16 | 评估窗 | 203 | 0.851 | +36.2 | observed |
| 2026-11-17 | 评估窗 | 220 | 0.922 | +8.4 | observed |
| 2026-11-18 | 评估窗 | 241 | 1.010 | +9.5 | observed |
| 2026-11-19 | 评估窗 | 1827 | 7.658 | +658.1 | observed |
| 2026-11-20 | 评估窗 | 519 | 2.175 | -71.6 | observed |
| 2026-11-21 | 评估窗 | 190 | 0.796 | -63.4 | observed |
| 2026-11-22 | 评估窗 | 200 | 0.838 | +5.3 | observed |
| 2026-11-23 | 评估窗 | 232 | 0.973 | +16.0 | observed |
| 2026-11-24 | 评估窗 | 318 | 1.333 | +37.1 | observed |
| 2026-11-25 | 评估窗 | 242 | 1.014 | -23.9 | observed |
| 2026-11-26 | 评估窗 | 311 | 1.304 | +28.5 | observed |
| 2026-11-27 | 评估窗 | 288 | 1.207 | -7.4 | observed |
| 2026-11-28 | 评估窗 | 256 | 1.073 | -11.1 | observed |
| 2026-11-29 | 评估窗 | 238 | 0.998 | -7.0 | observed |
| 2026-11-30 | 评估窗 | 258 | 1.081 | +8.4 | observed |

指数只在基线日均 > 0 且当日有数时计算。日环比只连相邻自然日；缺日或基线与评估窗之间隔开的日期不连着算。

#### 公开实际对照

下表是评估窗内、评估日之前已经入库的其他公开行。partial 不进爬坡合计；月度 context 只作背景。

| 日期 | 平台 | 渠道 | 指标 | 归属 | 数值 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-11 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-11 | YouTube | public_search | sampled_video_views_snapshot | SKU | 837603 | snapshot |
| 2026-11-12 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-12 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-12 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1241516 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-13 | YouTube | public_search | sampled_video_views_snapshot | SKU | 988848 | snapshot |
| 2026-11-14 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-14 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-14 | YouTube | public_search | sampled_video_views_snapshot | SKU | 2302635 | snapshot |
| 2026-11-15 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-15 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-15 | YouTube | public_search | sampled_video_views_snapshot | SKU | 857921 | snapshot |
| 2026-11-16 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-16 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-16 | YouTube | public_search | sampled_video_views_snapshot | SKU | 881514 | snapshot |
| 2026-11-17 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-17 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-17 | YouTube | public_search | sampled_video_views_snapshot | SKU | 943936 | snapshot |
| 2026-11-18 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-18 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-18 | YouTube | public_search | sampled_video_views_snapshot | SKU | 1254370 | snapshot |
| 2026-11-19 | GoogleTrends | explore | search_velocity | SKU | 56.06 | observed |
| 2026-11-19 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-19 | YouTube | public_search | sampled_video_views_snapshot | SKU | 868162 | snapshot |
| 2026-11-20 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-20 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-20 | YouTube | public_search | sampled_video_views_snapshot | SKU | 689394 | snapshot |
| 2026-11-21 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-21 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-21 | YouTube | public_search | sampled_video_views_snapshot | SKU | 352243 | snapshot |
| 2026-11-22 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-22 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-22 | YouTube | public_search | sampled_video_views_snapshot | SKU | 563143 | snapshot |
| 2026-11-23 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-23 | YouTube | public_search | sampled_video_count_snapshot | SKU | 20 | snapshot |
| 2026-11-23 | YouTube | public_search | sampled_video_views_snapshot | SKU | 727168 | snapshot |
| 2026-11-24 | GoogleTrends | explore | search_velocity | SKU | 0 | observed |
| 2026-11-24 | YouTube | public_search | sampled_video_count_snapshot | SKU | 19 | snapshot |
| 2026-11-24 | YouTube | public_search | sampled_video_views_snapshot | SKU | 492106 | snapshot |

另有 17 行有数值或背景记录，写在同日 JSON 里。

数值为空的行：143。这些行不是 0 帖。涉及 GoogleTrends/search_velocity、Meta/reels_keyword_velocity、Reddit/complaint_share、Reddit/post_heat_7d、TikTok/content_velocity、TikTok/engagement_rate。

#### 对照解读

燕麦色宽松粗针毛衣 预测秩 9，动作「内容预热」。评估窗 20 日，相对增长 +40.3%，形态爬坡。内容预热要的是讨论起来。公开声量同向，回看上这条预热站得住。 主指标与 法兰绒家庭 PJs 共用，这个判断不是该 SKU 的独立订单证据。

燕麦色宽松粗针毛衣：lead_days=16，冻结时按长链路情景；size_risk=0.9，冻结时按尺码敏感情景。us_ready_stock=false，没有美仓核验。这些是分析师先验，不是履约、退货或在途的实测。本窗公开声量形态是爬坡。声量不能证实履约拖累，也不能证实履约已经没问题。假说保持未验证。
