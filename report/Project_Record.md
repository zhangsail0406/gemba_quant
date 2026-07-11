# GEMBA_Quant 项目记录

> **课程**: 量化交易
> **时间**: 2026-07-04
> **环境**: Python 3.13 + Tushare + Pandas + Matplotlib + ECharts

---

## 一、项目概述

本项目为量化交易课程作业，以中际旭创（300308.SZ）为标的，完成从数据获取、技术指标计算到可视化交互的完整工作流。项目采用模块化结构，便于复用和扩展。

```
GEMBA_Quant/
├── data/           # CSV 数据（前复权日线 + 带指标）
├── html/           # 可视化页面（Matplotlib PNG + ECharts 交互工具）
├── notebook/       # Jupyter Notebook（计算过程 + 公式推导）
├── report/         # 设计文档 + 项目记录
└── .workbuddy/
    └── memory/     # 工作日志与项目记忆
```

**核心约定**:
- 数据复权：前复权 `adj='qfq'`（Tushare Pro API）
- 图表配色：红涨绿跌（A 股惯例）
- CSV 编码：UTF-8-BOM（兼容 Excel）
- 路径：相对路径 `../data/`、`../html/`，兼容 GitHub 项目结构

---

## 二、Week 1 — 数据获取与可视化

### 2.1 任务内容
使用 Tushare 获取中际旭创（300308.SZ）近一年前复权日线数据，绘制收盘价折线图，并保存为 CSV 和 HTML 可视化页面。

### 2.2 关键步骤

| 步骤 | 说明 |
|------|------|
| 数据获取 | `ts.pro_bar(ts_code='300308.SZ', adj='qfq', freq='D')` |
| 日期范围 | 2025-06-30 ~ 2026-06-30（自动计算） |
| 数据清洗 | 按日期升序排序、转换 datetime 类型 |
| 可视化 | Matplotlib 绘制收盘价折线图，标注最高/最低点 |
| 输出文件 | CSV + PNG + HTML 三份 |

### 2.3 输出文件

| 文件 | 路径 | 说明 |
|------|------|------|
| CSV 数据 | `data/300308.SZ_qfq_daily_20250630_20260630.csv` | 前复权日线，243 条记录 |
| 收盘价图 | `html/300308.SZ_close_price.png` | Matplotlib 折线图，红涨绿跌 |
| HTML 页面 | `html/300308.SZ_visualization.html` | 含统计卡片 + 图片嵌入 |
| Notebook | `notebook/Week1_Task1_Quant_Trading.ipynb` | 完整计算过程 |

---

## 三、Week 2 — 技术指标计算与可视化

### 3.1 任务内容
基于 Week 1 数据，计算三大经典技术指标（RSI、MACD、布林带），用 Matplotlib 绘制静态图表，并开发纯前端交互式 HTML 工具。

### 3.2 数据诊断与预处理

在计算指标前，对原始数据进行完整性检查：

```
============================================================
  数据诊断分析
============================================================

--- 1. 缺失值检查 ---
  ✓ 无缺失值

--- 2. 重复日期检查 ---
  ✓ 无重复日期

--- 3. 价格异常检查 ---
  close <= 0 : 0 行
  high < low : 0 行
  vol  <= 0  : 0 行
  ✓ 无价格异常

--- 4. 日期连续性检查（间隔 >7 天）---
  发现 2 个异常间隔（节假日/停牌）：
    2025-09-30 -> 2025-10-09  间隔 9 天（国庆假期）
    2026-02-13 -> 2026-02-24  间隔 11 天（春节假期）

--- 5. 描述性统计量 ---
          open     high      low    close        vol
mean    581.04   600.79   566.52   585.17  372907.33
std     297.24   306.37   290.13   299.60  133764.39
min     134.46   139.46   129.92   134.85  177310.14
max    1395.00  1416.88  1343.38  1382.33  939056.71
```

**缺失值处理原则**：`dropna` 删除缺失行，**不填 0、不前向填充**。填 0 会导致 RSI/MACD/布林带等指标计算出错误信号（例如 close=0 会产生虚假的巨幅跌幅）。

### 3.3 技术指标计算

#### RSI — 相对强弱指数（Wilder 平滑法）

```python
def calc_rsi(close: pd.Series, n: int = 14) -> pd.Series:
    delta = close.diff()
    gain = delta.clip(lower=0)
    loss = (-delta).clip(lower=0)
    avg_gain = gain.ewm(alpha=1/n, adjust=False).mean()
    avg_loss = loss.ewm(alpha=1/n, adjust=False).mean()
    rs = avg_gain / avg_loss
    rsi = 100 - 100 / (1 + rs)
    rsi[avg_loss == 0] = 100   # 除零保护
    return rsi
```

**关键点**：`ewm(alpha=1/N, adjust=False)` 与 Wilder 原始定义完全一致。`ewm(span=N)` 的 `alpha = 2/(N+1)`，不是 `1/N`。

#### MACD — 指数平滑异同移动平均线

```python
def calc_macd(close, fast=12, slow=26, signal=9):
    ema_fast = close.ewm(span=fast, adjust=False).mean()
    ema_slow = close.ewm(span=slow, adjust=False).mean()
    dif = ema_fast - ema_slow
    dea = dif.ewm(span=signal, adjust=False).mean()
    macd_hist = dif - dea   # ★ 不×2
    return dif, dea, macd_hist
```

**关键点**：MACD 柱 = `DIF - DEA`，不乘 2。通达信等软件使用 `2 × (DIF - DEA)` 使柱体更高，但课程 SPEC 要求不乘 2。

#### 布林带 — Bollinger Bands

```python
def calc_boll(close, n=20, k=2.0):
    mid = close.rolling(n).mean()
    std = close.rolling(n).std(ddof=0)   # ★ 总体标准差
    upper = mid + k * std
    lower = mid - k * std
    return mid, upper, lower
```

**关键点**：`ddof=0`（总体标准差，除以 N），非样本标准差 `ddof=1`（除以 N-1）。布林带创始人 John Bollinger 使用的是总体标准差。

### 3.4 课程 SPEC 对齐验证

| 要点 | 本工具实现 | 对比项 | 验证结果 |
|------|-----------|--------|---------|
| MACD 柱不×2 | `DIF - DEA` | 通达信 `2×(DIF-DEA)` | -12.54 vs -25.08 ✓ |
| Wilder 平滑 | `ewm(alpha=1/14)` | `ewm(span=14)` | 差异 < 0.001 ✓ |
| 布林带 ddof | `std(ddof=0)` | `std(ddof=1)` | 比值 = √(19/20) = 0.9747 ✓ |
| 预热期 NaN | 保留 NaN | 填 0 或 ffill | 前 N 个空白 ✓ |

### 3.5 可视化输出

| 文件 | 路径 | 内容 |
|------|------|------|
| RSI 图 | `html/week2_rsi_chart.png` | 收盘价 + RSI(14)，含超买/超卖线 |
| MACD 图 | `html/week2_macd_chart.png` | 收盘价 + MACD，柱正值红/负值绿 |
| 布林带图 | `html/week2_boll_chart.png` | 收盘价 + 通道填充，突破点标注 |
| RSI 对比 | `html/week2_rsi_comparison.png` | RSI(7/14/28) 三周期对比，预热期灰色标注 |
| 交互工具 | `html/Week2_Technical_Indicators.html` | 纯前端 ECharts，参数可调，数据内嵌 |
| Notebook | `notebook/Week2_Task2_Technical_Indicators.ipynb` | 完整计算 + 公式 + 可视化 |

### 3.6 交互式 HTML 工具

- **数据内置**：243 条日线数据直接内嵌到 HTML 中，双击打开即用，无需加载 CSV
- **三大指标**：RSI / MACD / 布林带，Tab 切换
- **参数调节**：左侧滑块调参（RSI 周期 7~28、MACD 快线/慢线/信号线、布林带周期/倍数），点"重新计算"即时重绘
- **dataZoom 联动**：主图和副图缩放同步，tooltip 显示预热期"—"
- **配色**：红涨绿跌（A 股惯例），MACD 柱正值红/负值绿

---

## 四、Week 3 — 双均线策略回测

### 4.1 任务内容

基于 Spec 要求，使用 Python（pandas / matplotlib）完成完整的双均线量化策略回测。以中际旭创（300308.SZ）后复权日线数据为标的，计算 MA5/MA15 均线，生成金叉买入/死叉卖出信号，执行含交易成本的回测，输出绩效指标和资金曲线。

### 4.2 数据说明

| 项目 | 说明 |
|------|------|
| 数据源 | `data/week3_stock_data.csv` |
| 标的 | 300308.SZ 中际旭创 |
| 复权方式 | 后复权（hfq）— 字段 `close_adj` |
| 日期范围 | 2025-06-30 ~ 2026-06-30 |
| 记录数 | 243 条 |
| 字段 | date, open, high, low, close_adj, volume |

**数据诊断结果**：无重复日期、无 close_adj ≤ 0、无跳空 > 20%、无 NaN。

### 4.3 策略逻辑

**均线计算**：
```python
df['MA5']  = df['close_adj'].rolling(5).mean()
df['MA15'] = df['close_adj'].rolling(15).mean()
```

**信号生成（无未来函数）**：
```python
# 金叉：T-2 日 MA5 <= MA15，且 T-1 日 MA5 > MA15 → T 日开盘买入
golden_cross = (df['MA5'].shift(2) <= df['MA15'].shift(2)) & (df['MA5'].shift(1) > df['MA15'].shift(1))
df.loc[golden_cross, 'signal'] = 1

# 死叉：T-2 日 MA5 >= MA15，且 T-1 日 MA5 < MA15 → T 日开盘卖出
death_cross = (df['MA5'].shift(2) >= df['MA15'].shift(2)) & (df['MA5'].shift(1) < df['MA15'].shift(1))
df.loc[death_cross, 'signal'] = -1
```

**关键点**：`shift(1)` 和 `shift(2)` 确保信号仅基于 T-1 及以前数据，T 日开盘价执行，无未来函数。

### 4.4 回测设定

| 参数 | 值 |
|------|------|
| 初始资金 | 1,000,000 元 |
| 仓位 | 全仓进出，无杠杆 |
| 佣金费率 | 0.03%（买卖双向） |
| 印花税率 | 0.1%（仅卖出） |
| 滑点费率 | 0.1% |
| 无风险利率 | 2%（年化，用于夏普比率） |
| 成交价格 | T 日开盘价 open |
| 买入滑点 | `fill_price = open * (1 + 0.001)` |
| 卖出滑点 | `fill_price = open * (1 - 0.001)` |

### 4.5 绩效指标

| 指标 | 数值 |
|------|------|
| 初始资金 | 1,000,000 元 |
| 最终权益 | 1,727,284.46 元 |
| 累计收益率 | 72.73% |
| 年化收益率 | 76.26% |
| 最大回撤 | -27.42% |
| 夏普比率 | 1.4956 |
| 交易天数 | 243 天 |
| 交易次数 | 13 次（7 买 + 6 卖） |

**交易成本汇总**：佣金 4,329.93 + 印花税 6,726.04 + 滑点 14,432.10 = **25,488.07 元**

### 4.6 合规验证

| 检查项 | 状态 | 说明 |
|--------|------|------|
| 无未来函数 | ✓ | 信号基于 shift(1)/shift(2)，仅用 T-1 及以前数据 |
| 后复权价格 | ✓ | 均线计算使用 close_adj 列 |
| 交易成本 | ✓ | 佣金 0.03% + 印花税 0.1% + 滑点 0.1% |
| 成交价格 | ✓ | 买入/卖出均使用 T 日开盘价 open |
| 无杠杆 | ✓ | 全仓进出，最大持仓权益 1,879,358 元 |

### 4.7 输出文件

| 文件 | 路径 | 说明 |
|------|------|------|
| Notebook | `notebook/Week3_DualMA_Strategy.ipynb` | 16 cell 完整回测代码 + 输出 |
| 策略图表 | `html/week3_dualma_chart.png` | close_adj + MA5 + MA15 + 买卖信号 |
| 资金曲线 | `html/week3_dualma_equity.png` | 权益曲线 + 回撤图 |
| 交易明细 | `data/trade_log.csv` | 13 笔交易完整记录 |
| 可视化页面 | `html/Week3_DualMA_Strategy.html` | 绩效卡片 + 图表 + 交易明细表 |

---

## 五、遇到的问题与解决方案

### 4.1 问题：画图 cell 出现警告

**现象**：
```
UserWarning: This figure includes Axes that are not compatible with tight_layout
findfont: Failed to find font weight bold, now using 400.
```

**原因分析**：
1. `subplots(sharex=True, gridspec_kw={'hspace': 0.15})` 与 `plt.tight_layout()` 不兼容
2. `SimHei` 字体没有 Bold 变体，`fontweight='bold'` 触发查找失败

**解决方案**：
1. 去掉 `gridspec_kw` 参数，改用 `plt.subplots_adjust(hspace=0.15)` 手动调间距
2. 去掉 `plt.tight_layout()`（`subplots_adjust` 已控制布局）
3. 去掉 `set_title(..., fontweight='bold')` 中的 `fontweight='bold'`
4. 在导入库 cell 中增加 `plt.rcParams['axes.titleweight'] = 'normal'`（全局避免标题 bold 字体查找）

### 4.2 问题：HTML 工具跨域加载 CSV 失败

**现象**：通过 `file://` 协议打开 HTML 时，`fetch('../data/...csv')` 因跨域限制失败。

**解决方案**：将 CSV 数据压缩为 JSON（7.3KB）直接内嵌到 HTML 中，双击打开即用。

### 4.3 问题：缺失值处理

**现象**：用户要求缺失值必须删除，不能填 0。

**解决方案**：在 notebook 中新增"数据诊断与预处理"section，使用 `dropna(subset=[...])` 删除缺失行，并在文档中说明"填 0 会导致 RSI/MACD/布林带计算出错误信号"。

---

## 六、文件清单

### 数据文件
| 文件 | 大小 | 说明 |
|------|------|------|
| `data/300308.SZ_qfq_daily_20250630_20260630.csv` | ~15 KB | Week1 原始数据（前复权，243 条） |
| `data/300308.SZ_with_indicators.csv` | ~25 KB | Week2 带指标数据（RSI/MACD/BOLL 列） |
| `data/week3_stock_data.csv` | ~13 KB | Week3 双均线策略数据（后复权，243 条） |
| `data/trade_log.csv` | ~1 KB | Week3 双均线策略交易明细（13 笔） |

### Notebook
| 文件 | 说明 |
|------|------|
| `notebook/Week1_Task1_Quant_Trading.ipynb` | Week1 数据获取与可视化 |
| `notebook/Week2_Task2_Technical_Indicators.ipynb` | Week2 技术指标计算与可视化（25 个 cell） |
| `notebook/Week3_DualMA_Strategy.ipynb` | Week3 双均线策略回测（16 个 cell，含输出） |

### HTML 可视化
| 文件 | 说明 |
|------|------|
| `html/300308.SZ_visualization.html` | Week1 收盘价可视化（含统计卡片） |
| `html/Week2_Technical_Indicators.html` | Week2 交互式技术指标工具（数据内置） |
| `html/Week3_DualMA_Strategy.html` | Week3 双均线策略回测结果展示 |
| `html/Week2_UI_Mockup.html` | Week2 设计阶段原型（保留参考） |

### 图表 PNG
| 文件 | 说明 |
|------|------|
| `html/300308.SZ_close_price.png` | Week1 收盘价折线图 |
| `html/week2_rsi_chart.png` | RSI(14) 图表 |
| `html/week2_macd_chart.png` | MACD(12,26,9) 图表 |
| `html/week2_boll_chart.png` | 布林带(20,2) 图表 |
| `html/week2_rsi_comparison.png` | RSI 三周期对比图 |
| `html/week3_dualma_chart.png` | 双均线策略图表（close_adj + MA5/MA15 + 买卖信号） |
| `html/week3_dualma_equity.png` | 双均线策略资金曲线 + 回撤图 |

### 报告与设计
| 文件 | 说明 |
|------|------|
| `report/Week2_Design_Doc.md` | Week2 产品设计文档（SPEC、UI、架构） |
| `report/Project_Record.md` | 本文件 — 项目完整记录 |

---

## 七、技术要点总结

| 主题 | 要点 |
|------|------|
| 数据获取 | Tushare `pro_bar(adj='qfq', freq='D')` 前复权日线 |
| 数据获取（后复权） | Tushare `pro_bar(adj='hfq', freq='D')` 后复权日线，用于双均线策略 |
| 缺失值 | `dropna()` 删除，**不填 0、不 ffill** |
| RSI | `ewm(alpha=1/N, adjust=False)` Wilder 平滑，除零保护 RSI=100 |
| MACD | `DIF - DEA`（不×2），EMA `adjust=False` 递归式 |
| 布林带 | `rolling(N).std(ddof=0)` 总体标准差，除以 N |
| 预热期 | 保留 NaN，图表中体现为空白段 |
| 双均线信号 | `shift(1)`/`shift(2)` 确保无未来函数，T 日开盘价执行 |
| 回测成本 | 佣金 0.03% + 印花税 0.1%（仅卖出）+ 滑点 0.1% |
| 夏普比率 | `(daily_mean - rf_daily) / daily_std * sqrt(252)`，无风险利率 2% |
| 可视化 | Matplotlib + ECharts，红涨绿跌，相对路径兼容 GitHub |
| 跨域 | HTML 内嵌 JSON 数据，避免 `file://` fetch 跨域限制 |
| 字体 | SimHei 无 Bold 变体，用 `axes.titleweight='normal'` 避免警告 |
| 布局 | `subplots_adjust()` 替代 `tight_layout()` + `gridspec_kw` 组合 |
| Notebook 生成 | `nbformat.v4` 库生成规范 JSON，`exec()` 共享命名空间执行注入输出 |
