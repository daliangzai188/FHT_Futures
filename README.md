# FuHaiTangFuturesSystem 项目需求文档

## 1. 项目名称

项目名称必须使用：

```text
FuHaiTangFuturesSystem
```

核心策略名称必须使用：

```text
FuHaiTangCoreStrategy
```

核心评分模型名称必须使用：

```text
FuHaiTangCoreScore
```

不要改成普通的“商品期货做多系统”“趋势系统”“技术指标系统”。本项目必须严格围绕**傅海棠期货核心理论**构建。

---

## 2. 项目核心目标

本项目目标是将傅海棠期货交易核心理论转化为一套可量化、可回测、可接入实盘数据、可每日输出交易结论的期货研究系统。

系统最终目标：

```text
根据傅海棠核心理论，
从中国商品期货市场中筛选出真正符合“供需矛盾 + 库存验证 + 成本价值 + 资金推动”的做多机会，
通过因子评分、回测验证、风险压力测试和实盘数据跟踪，
最终得出哪些品种、哪些条件、哪些时间点值得做多。
```

本系统不是普通技术指标量化，不是 MACD、KDJ、RSI、均线金叉系统。

本系统核心是：

```text
供求关系决定方向
库存验证供需矛盾
成本判断价格高低
资金决定上涨幅度
现货验证真实情况
趋势只作为入场确认
风控必须防止连续跌停穿仓
```

---

## 3. 必须严格遵守的交易原则

### 3.1 只做多，不做空

本系统全部市场只考虑做多，不考虑做空。

必须删除或禁止开发以下内容：

```text
做空信号
做空回测
做空仓位
做空风控
做空平仓
short_score
should_open_short
short_position
```

系统只研究：

```text
低估做多
产业亏损做多
库存去化做多
供需改善做多
资金进场做多
趋势确认做多
```

---

### 3.2 不做以下三类期货

以下三类永久不做：

```text
股指期货
国债期货
贵金属期货
```

要求：

```text
不拉数据
不回测
不进入品种池
不生成评分
不输出报告
不参与策略判断
```

对应排除品种包括但不限于：

```text
股指期货：
IF、IH、IC、IM

国债期货：
T、TF、TS、TL

贵金属：
AU、AG
```

---

### 3.3 冷门小品种不是绝对排除

冷门小品种不是按名称永久排除。

正确规则：

```text
冷门小品种默认不做；
但如果它完全符合傅海棠核心理论体系，
并且通过流动性、数据完整性、连续跌停安全垫测试，
可以进入观察池或研究池。
```

冷门小品种进入研究池必须同时满足：

```text
1. 有明确供需矛盾
2. 有可靠库存数据
3. 有成本/利润数据
4. 价格处于低估或产业亏损阶段
5. 现货端开始改善
6. 成交量和持仓量足够
7. 连续跌停安全垫测试通过
8. 只考虑做多
```

如果不满足以上条件，不进入研究池。

---

## 4. 傅海棠核心理论转化为量化逻辑

傅海棠核心理论可以转化为以下四大主轴：

```text
价格涨跌看供需
供需矛盾看库存
衡量高低看成本
涨跌幅度看资金
```

再加三个辅助验证：

```text
现货验证真实情况
生产者亏损压力
趋势确认入场时机
```

---

## 5. 核心评分模型 FuHaiTangCoreScore

系统必须建立一个核心评分模型：

```text
FuHaiTangCoreScore
```

评分范围：

```text
0 ~ 100
```

评分越高，说明越符合傅海棠做多逻辑。

建议权重：

```text
供需因子 SupplyDemandFactor：30%
库存因子 InventoryFactor：25%
成本价值因子 CostValueFactor：20%
生产者亏损因子 ProducerPainFactor：10%
现货验证因子 SpotConfirmFactor：10%
资金推动因子 CapitalFactor：5%
```

最终公式：

```text
FuHaiTangCoreScore =
SupplyDemandFactor * 0.30
+ InventoryFactor * 0.25
+ CostValueFactor * 0.20
+ ProducerPainFactor * 0.10
+ SpotConfirmFactor * 0.10
+ CapitalFactor * 0.05
```

评分解释：

```text
0 - 50：不符合傅海棠做多逻辑，不交易
50 - 65：初步观察，不开仓
65 - 75：进入观察池
75 - 85：较强做多机会，小仓观察或试多
85 - 100：强做多机会，但仍必须通过风控和连续跌停压力测试
```

---

## 6. 核心因子设计

### 6.1 SupplyDemandFactor：供需因子

对应傅海棠核心观点：

```text
价格涨跌看供需
```

作用：

```text
判断商品未来是否具备上涨的根本原因。
```

关注数据：

```text
产量
开工率
进口量
出口量
表观需求
下游开工率
季节性需求
政策限产
天气影响
供需缺口
```

做多加分条件：

```text
供应下降
需求上升
进口下降
出口上升
下游开工改善
供需缺口扩大
```

伪代码：

```python
def calc_supply_demand_factor(data):
    supply_pressure = (
        data.production_yoy_z
        + data.operating_rate_z
        + data.import_yoy_z
    )

    demand_strength = (
        data.apparent_demand_yoy_z
        + data.downstream_operating_rate_z
        + data.export_yoy_z
    )

    raw_score = demand_strength - supply_pressure
    return normalize_to_0_100(raw_score)
```

---

### 6.2 InventoryFactor：库存因子

对应傅海棠核心观点：

```text
供需矛盾看库存
```

作用：

```text
用库存验证供需矛盾是否真实。
```

关注数据：

```text
库存绝对值
库存历史分位
库存环比变化
库存同比变化
库存连续去化周数
库存是否低于季节性均值
库存是否停止累积
```

做多加分条件：

```text
库存低位
库存停止累积
库存开始下降
库存连续去化
库存低于过去3年或5年同期均值
```

伪代码：

```python
def calc_inventory_factor(data):
    inventory_level_score = 100 - percentile_rank(data.current_inventory, data.inventory_history)

    inventory_change_score = normalize_to_0_100(-data.inventory_weekly_change_z)

    seasonal_score = normalize_to_0_100(
        -(data.current_inventory - data.seasonal_avg_inventory)
    )

    score = (
        inventory_level_score * 0.4
        + inventory_change_score * 0.35
        + seasonal_score * 0.25
    )

    return clamp(score, 0, 100)
```

---

### 6.3 CostValueFactor：成本价值因子

对应傅海棠核心观点：

```text
衡量高低看成本
```

作用：

```text
判断价格是否具备安全边际。
```

关注数据：

```text
生产成本
现金成本
完全成本
现货价格
期货价格
盘面利润
行业利润
进口利润
替代品价差
```

做多加分条件：

```text
价格低于成本
行业亏损
盘面利润极低
进口亏损
生产者利润被压缩
```

伪代码：

```python
def calc_cost_value_factor(data):
    cost_deviation = (data.spot_price - data.production_cost) / data.production_cost
    profit_margin = data.industry_profit / data.production_cost

    undervalue_score = normalize_to_0_100(-cost_deviation)
    profit_score = normalize_to_0_100(-profit_margin)

    score = undervalue_score * 0.6 + profit_score * 0.4
    return clamp(score, 0, 100)
```

---

### 6.4 ProducerPainFactor：生产者亏损压力因子

对应傅海棠核心逻辑：

```text
价格长期低于成本，产业亏损严重，生产者受不了，供应最终会收缩。
```

作用：

```text
判断产业是否已经进入生产者亏损、减产、供给收缩阶段。
```

关注数据：

```text
行业利润率
亏损企业比例
亏损持续周数
开工率变化
产量变化
检修情况
减产情况
```

做多加分条件：

```text
行业亏损严重
亏损持续时间长
开工率下降
产量下降
库存不再继续增加
```

伪代码：

```python
def calc_producer_pain_factor(data):
    loss_depth_score = normalize_to_0_100(-data.industry_profit_margin_z)

    loss_duration_score = min(data.loss_weeks / 12, 1) * 100

    production_cut_score = normalize_to_0_100(-data.operating_rate_change_z)

    score = (
        loss_depth_score * 0.4
        + loss_duration_score * 0.3
        + production_cut_score * 0.3
    )

    return clamp(score, 0, 100)
```

---

### 6.5 SpotConfirmFactor：现货验证因子

对应傅海棠逻辑：

```text
做期货实际是做现货。
```

作用：

```text
判断现货市场是否支持期货上涨。
```

关注数据：

```text
现货价格
基差
现货成交
贸易商报价
仓单变化
现货升贴水
期现背离
```

做多加分条件：

```text
现货止跌
现货上涨
期货贴水
基差走强
现货成交改善
仓单压力下降
```

伪代码：

```python
def calc_spot_confirm_factor(data):
    spot_momentum_score = normalize_to_0_100(data.spot_price_momentum_z)

    basis_score = normalize_to_0_100(data.basis_z)

    warehouse_receipt_score = normalize_to_0_100(-data.warehouse_receipt_change_z)

    score = (
        spot_momentum_score * 0.4
        + basis_score * 0.35
        + warehouse_receipt_score * 0.25
    )

    return clamp(score, 0, 100)
```

---

### 6.6 CapitalFactor：资金推动因子

对应傅海棠核心观点：

```text
涨跌幅度看资金
```

作用：

```text
判断资金是否开始推动行情。
```

关注数据：

```text
成交量
成交额
持仓量
主力合约持仓
前20席位净持仓
增仓上涨
资金流入
```

做多加分条件：

```text
价格上涨
成交放大
持仓增加
主力净多增加
增仓上涨
资金开始进入
```

伪代码：

```python
def calc_capital_factor(data):
    volume_score = normalize_to_0_100(data.volume_ratio_z)

    oi_score = normalize_to_0_100(data.open_interest_change_z)

    price_oi_confirm = 100 if data.price_return > 0 and data.open_interest_change > 0 else 50

    main_position_score = normalize_to_0_100(data.main_net_long_change_z)

    score = (
        volume_score * 0.25
        + oi_score * 0.25
        + price_oi_confirm * 0.25
        + main_position_score * 0.25
    )

    return clamp(score, 0, 100)
```

---

### 6.7 TrendConfirmFactor：趋势确认因子

注意：

```text
趋势因子不是核心决策因子。
趋势只能用于入场确认，不能单独开仓。
```

作用：

```text
当傅海棠核心评分已经满足后，用趋势确认入场点。
```

关注数据：

```text
20日均线
60日均线
ATR突破
前高突破
放量上涨
回调不破
```

伪代码：

```python
def calc_trend_confirm_factor(data):
    score = 0

    if data.close > data.ma20:
        score += 25

    if data.ma20 > data.ma60:
        score += 25

    if data.close > data.high_20:
        score += 25

    if data.volume > data.volume_ma20 * 1.5:
        score += 25

    return score
```

---

## 7. 开仓规则

系统只允许做多。

开仓必须同时满足：

```text
1. 当前品种属于傅海棠理论适用品种池
2. 不是股指、国债、贵金属
3. 如果是冷门小品种，必须通过额外准入测试
4. FuHaiTangCoreScore >= 80
5. SupplyDemandFactor >= 65
6. InventoryFactor >= 70
7. CostValueFactor >= 70
8. ProducerPainFactor >= 60
9. SpotConfirmFactor >= 60
10. TrendConfirmFactor >= 50
11. 连续跌停压力测试通过
12. 保证金压力测试通过
13. 流动性测试通过
14. 当前总保证金占用不超过系统上限
```

伪代码：

```python
def should_open_long(symbol, data, account):
    if not is_allowed_symbol(symbol):
        return False

    score = calc_fu_hai_tang_core_score(symbol, data)
    trend_score = calc_trend_confirm_factor(data)

    return (
        score.total >= 80
        and score.supply_demand >= 65
        and score.inventory >= 70
        and score.cost_value >= 70
        and score.producer_pain >= 60
        and score.spot_confirm >= 60
        and trend_score >= 50
        and pass_limit_down_stress_test(symbol, account)
        and pass_margin_stress_test(symbol, account)
        and pass_liquidity_check(symbol)
    )
```

---

## 8. 加仓规则

加仓不是因为价格涨了，而是因为傅海棠核心逻辑继续增强。

允许加仓条件：

```text
1. 当前持仓已经盈利
2. FuHaiTangCoreScore 没有下降
3. 库存继续改善
4. 供需继续改善
5. 现货继续验证
6. 资金继续进入
7. 趋势没有破坏
8. 加仓后仍通过连续跌停压力测试
```

伪代码：

```python
def should_add_position(symbol, position, data, account):
    current_score = calc_fu_hai_tang_core_score(symbol, data)

    return (
        position.pnl_pct > 0
        and current_score.total >= position.entry_score
        and current_score.inventory >= position.entry_inventory_score
        and current_score.supply_demand >= position.entry_supply_score
        and current_score.spot_confirm >= position.entry_spot_score
        and pass_limit_down_stress_test_after_add(symbol, account)
        and pass_margin_stress_test_after_add(symbol, account)
    )
```

---

## 9. 平仓规则

平仓不能只看价格止损。

必须同时支持：

```text
基本面平仓
趋势平仓
风控平仓
时间平仓
```

### 9.1 基本面平仓

满足任意条件就减仓或平仓：

```text
FuHaiTangCoreScore < 60
库存重新累积
供需改善失败
现货明显走弱
成本安全边际消失
行业利润大幅修复
资金开始撤退
```

伪代码：

```python
def should_exit_by_fundamental(symbol, position, data):
    score = calc_fu_hai_tang_core_score(symbol, data)

    return (
        score.total < 60
        or score.inventory < 50
        or score.supply_demand < 50
        or score.spot_confirm < 50
        or inventory_turns_bad(data)
        or spot_market_breaks(data)
    )
```

### 9.2 趋势平仓

趋势只辅助，不作为唯一依据。

```text
跌破20日均线：减仓观察
跌破60日均线：平仓
ATR破位：平仓
放量下跌：减仓
```

### 9.3 风控平仓

```text
单笔亏损达到设定阈值
单日亏损达到设定阈值
单月回撤达到设定阈值
保证金占用过高
临近长假
临近交割月
涨跌停风险升高
```

---

## 10. 风控系统

期货最重要的不是收益，而是防止穿仓。

本系统必须建立：

```text
连续跌停压力测试
保证金提高压力测试
流动性压力测试
最大仓位计算
单日亏损限制
单月回撤限制
节假日前降仓
交割月风险控制
```

---

### 10.1 连续跌停压力测试

核心原则：

```text
任何一个品种开仓前，必须假设：
开仓后立刻出现历史最大连续跌停 + 1 次，
中间完全无法平仓，
账户仍然不能穿仓。
```

计算逻辑：

```text
最坏跌幅 = 1 - (1 - 第1次跌停幅度) × (1 - 第2次跌停幅度) × ...
```

再乘以安全系数：

```text
修正后最坏跌幅 = 历史最大连续跌停复合跌幅 × 1.5
```

伪代码：

```python
def compound_drop(limit_rates):
    value = 1.0
    for r in limit_rates:
        value *= (1 - r)
    return 1 - value


def calc_max_notional_by_limit_down(
    equity,
    limit_down_rates,
    safety_factor=1.5,
    max_extreme_loss_pct=0.30
):
    worst_drop = compound_drop(limit_down_rates)
    adjusted_worst_drop = worst_drop * safety_factor

    max_notional = equity * max_extreme_loss_pct / adjusted_worst_drop
    return max_notional
```

---

### 10.2 保证金压力测试

连续跌停期间，交易所和期货公司可能提高保证金。

必须满足：

```text
账户权益 - 极端亏损 >= 提高后的保证金要求 + 备用现金
```

伪代码：

```python
def calc_max_notional_by_margin_stress(
    equity,
    worst_drop,
    extreme_margin_rate,
    cash_reserve_pct=0.25
):
    cash_reserve = equity * cash_reserve_pct

    max_notional = (equity - cash_reserve) / (worst_drop + extreme_margin_rate)

    return max_notional
```

最终最大名义仓位：

```python
final_max_notional = min(
    max_notional_by_limit_down,
    max_notional_by_margin_stress,
    max_notional_by_liquidity
)
```

---

## 11. 品种池设计

### 11.1 永久排除池

```yaml
excluded_categories:
  stock_index:
    - IF
    - IH
    - IC
    - IM

  treasury_bond:
    - T
    - TF
    - TS
    - TL

  precious_metal:
    - AU
    - AG
```

这些品种：

```text
不拉数据
不回测
不评分
不交易
```

---

### 11.2 核心商品研究池

第一版建议保留：

```yaml
core_symbol_pool:
  black:
    - rb   # 螺纹钢
    - hc   # 热卷
    - i    # 铁矿石
    - jm   # 焦煤
    - j    # 焦炭

  chemical:
    - fg   # 玻璃
    - sa   # 纯碱
    - ma   # 甲醇
    - ta   # PTA
    - v    # PVC
    - ur   # 尿素

  agriculture:
    - m    # 豆粕
    - rm   # 菜粕
    - y    # 豆油
    - p    # 棕榈油
    - sr   # 白糖
    - cf   # 棉花
    - c    # 玉米
    - cs   # 淀粉
```

---

### 11.3 扩展观察池

冷门小品种可以进入扩展观察池，但必须通过准入函数：

```python
def can_enter_observation_pool(symbol):
    return (
        has_clear_supply_demand_data(symbol)
        and has_inventory_data(symbol)
        and has_cost_profit_data(symbol)
        and pass_liquidity_check(symbol)
        and pass_limit_down_risk_check(symbol)
        and is_not_excluded_category(symbol)
    )
```

---

## 12. 数据模块设计

项目必须拆成以下数据模块。

```text
data/
  futures_price.py
  spot_price.py
  inventory.py
  supply.py
  demand.py
  cost.py
  profit.py
  basis.py
  capital.py
  position_rank.py
```

### 12.1 futures_price.py

负责：

```text
拉取商品期货行情
主力合约连续数据
日线数据
分钟数据
成交量
持仓量
涨跌停价
保证金比例
```

不允许拉取：

```text
股指
国债
贵金属
```

### 12.2 spot_price.py

负责：

```text
现货价格
现货涨跌幅
期现价差
现货成交情况
```

### 12.3 inventory.py

负责：

```text
库存绝对值
库存环比
库存同比
库存历史分位
库存季节性均值
连续去库周数
```

### 12.4 supply.py

负责：

```text
产量
开工率
进口
供应变化
检修
减产
政策限产
```

### 12.5 demand.py

负责：

```text
表观需求
下游开工
出口
消费变化
季节性需求
```

### 12.6 cost.py / profit.py

负责：

```text
生产成本
现金成本
完全成本
行业利润
盘面利润
进口利润
替代利润
亏损持续周数
```

### 12.7 capital.py

负责：

```text
成交量
成交额
持仓量
增仓上涨
主力净多
主力持仓变化
```

---

## 13. 回测系统设计

回测只做多。

不允许做空回测。

不允许回测：

```text
股指
国债
贵金属
```

冷门小品种只有通过准入测试后才允许回测。

回测逻辑：

```text
当 FuHaiTangCoreScore >= 80 且趋势确认通过时开多
当 FuHaiTangCoreScore < 60 或基本面破坏时平仓
每次开仓前必须计算最大安全仓位
回测中必须考虑手续费、滑点、换月、涨跌停无法成交
```

回测输出：

```text
总收益
年化收益
最大回撤
胜率
盈亏比
平均持仓天数
每个品种收益
每个因子贡献
开仓后5/10/20/40日收益分布
连续跌停压力测试结果
最佳品种排名
最差品种排名
```

---

## 14. 每日实盘数据报告

系统每天运行后必须输出：

```text
FuHaiTang Daily Report
```

报告字段：

```text
日期
品种
板块
是否允许研究
是否进入观察池
SupplyDemandFactor
InventoryFactor
CostValueFactor
ProducerPainFactor
SpotConfirmFactor
CapitalFactor
TrendConfirmFactor
FuHaiTangCoreScore
当前状态
建议动作
最大安全名义仓位
最大安全手数
风险说明
```

示例：

```text
品种：纯碱
方向：只做多
SupplyDemandFactor：82
InventoryFactor：78
CostValueFactor：85
ProducerPainFactor：76
SpotConfirmFactor：70
CapitalFactor：60
TrendConfirmFactor：55
FuHaiTangCoreScore：79.6
状态：强观察
动作：等待趋势进一步确认
风险：连续3次跌停压力测试通过
```

---

## 15. 项目目录结构

Codex 创建项目时按以下结构搭建：

```text
FuHaiTangFuturesSystem/
│
├── README.md
├── requirements.txt
├── run.py
│
├── config/
│   ├── fu_symbol_pool.yaml
│   ├── excluded_categories.yaml
│   ├── fu_factor_weights.yaml
│   ├── fu_risk_config.yaml
│   └── data_sources.yaml
│
├── data/
│   ├── futures_price.py
│   ├── spot_price.py
│   ├── inventory.py
│   ├── supply.py
│   ├── demand.py
│   ├── cost.py
│   ├── profit.py
│   ├── basis.py
│   ├── capital.py
│   └── position_rank.py
│
├── factors/
│   ├── supply_demand_factor.py
│   ├── inventory_factor.py
│   ├── cost_value_factor.py
│   ├── producer_pain_factor.py
│   ├── spot_confirm_factor.py
│   ├── capital_factor.py
│   ├── trend_confirm_factor.py
│   └── fu_hai_tang_core_score.py
│
├── strategy/
│   ├── fu_hai_tang_core_strategy.py
│   ├── signal_generator.py
│   ├── position_manager.py
│   └── exit_manager.py
│
├── risk/
│   ├── limit_down_stress_test.py
│   ├── margin_stress_test.py
│   ├── liquidity_check.py
│   ├── max_position_size.py
│   └── drawdown_control.py
│
├── backtest/
│   ├── long_only_backtester.py
│   ├── contract_roll.py
│   ├── slippage_model.py
│   └── report_generator.py
│
├── reports/
│   ├── daily_report.py
│   ├── backtest_report.py
│   └── factor_analysis_report.py
│
├── storage/
│   ├── raw/
│   ├── processed/
│   └── reports/
│
└── tests/
    ├── test_symbol_filter.py
    ├── test_factor_score.py
    ├── test_risk.py
    └── test_backtest.py
```

---

## 16. 第一阶段开发目标

第一阶段先不要接实盘交易，只做研究系统。

必须完成：

```text
1. 项目框架
2. 品种池过滤
3. 排除股指、国债、贵金属
4. 核心商品池配置
5. 冷门小品种准入逻辑
6. 因子模块空实现
7. FuHaiTangCoreScore 计算框架
8. 连续跌停压力测试模块
9. 回测框架
10. 每日评分报告模板
```

---

## 17. 第二阶段开发目标

第二阶段开始接入真实数据。

完成：

```text
1. 商品期货行情数据
2. 主力合约连续数据
3. 成交量、持仓量、涨跌停价
4. 现货价格数据
5. 库存数据
6. 成本利润数据
7. 供需数据
8. 资金持仓数据
```

如果暂时没有真实产业数据，先允许使用本地 CSV 接口。

所有数据模块必须支持：

```python
load_from_csv()
load_from_api()
save_raw_data()
save_processed_data()
```

---

## 18. 第三阶段开发目标

第三阶段做回测。

回测必须只测：

```text
FuHaiTangCoreScore >= 80 的做多机会
```

不测：

```text
做空
股指
国债
贵金属
未通过准入测试的冷门小品种
```

---

## 19. 第四阶段开发目标

第四阶段接入每日实盘数据，不直接自动交易。

每天输出：

```text
今日哪些商品符合傅海棠核心理论
哪些商品进入观察池
哪些商品接近开仓条件
哪些商品已经触发开仓条件
每个商品最大安全仓位是多少
哪些商品因为风险测试失败不能做
```

---

## 20. 最终目标

最终系统要回答这些问题：

```text
1. 当前商品期货市场里，哪些品种最符合傅海棠核心做多逻辑？
2. 哪些品种有真实供需矛盾？
3. 哪些品种库存已经验证供需改善？
4. 哪些品种价格低于成本，产业亏损严重？
5. 哪些品种现货已经止跌或改善？
6. 哪些品种资金已经开始进场？
7. 哪些品种趋势已经确认？
8. 哪些品种虽然逻辑好，但连续跌停风险太大，不能做？
9. 哪些品种历史回测有效？
10. 哪些因子组合最容易产生大行情？
```

---

## 21. 最重要的系统原则

整个项目必须严格遵守：

```text
傅海棠理论优先
供需优先
库存验证
成本安全边际
资金确认
只做多
不做股指
不做国债
不做贵金属
冷门小品种必须符合傅海棠理论才研究
不频繁交易
不靠技术指标单独交易
仓位必须通过连续跌停压力测试
```

最终一句话定义：

```text
FuHaiTangFuturesSystem 是一套严格按照傅海棠期货核心理论构建的商品期货做多研究系统，
它通过供需、库存、成本、产业亏损、现货、资金和趋势确认来筛选确定性做多机会，
并通过连续跌停压力测试和保证金压力测试控制极端风险。
```
