# Week2 产品设计文档 — 技术指标可视化分析工具

> **课程**: 量化交易  
> **任务**: Week2 TaskQ2 — 基于本地 CSV 数据的技术指标计算与交互式可视化  
> **日期**: 2026-07-04  
> **状态**: 设计阶段（待评审）

---

## 1. 产品概述

### 1.1 目标

构建一个**纯前端 HTML 交互工具**，用户加载本地 CSV 股票数据后，可实时计算并可视化三大经典技术指标（RSI、MACD、布林带），每个指标支持参数调节与即时重绘。

### 1.2 核心价值

- **教学导向**：参数可调，学生能直观感受"改一个参数，指标形态如何变化"
- **零部署**：纯 HTML + JS + ECharts，双击打开即用，无需后端服务器
- **与 TaskQ2 SPEC 对齐**：MACD 柱不乘 2、Wilder 平滑用 `ewm(alpha=1/N)`、布林带 `ddof=0`

### 1.3 用户角色

| 角色 | 描述 |
|------|------|
| 学生（主用户） | 调整参数、观察图表、理解指标原理 |
| 教师/助教 | 检查指标计算逻辑是否与课程 SPEC 一致 |

---

## 2. 数据源

### 2.1 CSV 文件

```
路径: ../data/300308.SZ_qfq_daily_20250630_20260630.csv
编码: UTF-8-BOM
行数: ~243 个交易日
```

### 2.2 字段说明

| 字段 | 类型 | 说明 | 本工具是否使用 |
|------|------|------|:---:|
| `ts_code` | str | 股票代码 | ✓（标题展示） |
| `trade_date` | str | 交易日期 YYYY-MM-DD | ✓（X 轴） |
| `open` | float | 开盘价（前复权） | — |
| `high` | float | 最高价（前复权） | — |
| `low` | float | 最低价（前复权） | — |
| `close` | float | 收盘价（前复权） | ✓（核心计算字段） |
| `pre_close` | float | 昨收价 | — |
| `change` | float | 涨跌额 | — |
| `pct_chg` | float | 涨跌幅(%) | — |
| `vol` | float | 成交量(手) | — |
| `amount` | float | 成交额(千元) | — |

### 2.3 数据加载方式

用户通过文件选择器（`<input type="file">`）选取 CSV 文件，前端使用 `FileReader` + 轻量 CSV 解析读取，无需后端。

> **默认行为**：打开页面时自动尝试加载 `../data/300308.SZ_qfq_daily_20250630_20260630.csv`（同源场景）；若跨域则提示用户手动选择文件。

---

## 3. 技术指标规格

### 3.1 RSI（相对强弱指数）

#### 计算公式

```
Δprice = close.diff()

gain = max(Δprice, 0)      # 上涨幅度
loss = max(-Δprice, 0)     # 下跌幅度

# ★ Wilder 平滑 —— 用 ewm(alpha=1/N)，而非 ewm(span=N)
avg_gain = gain.ewm(alpha=1/N, adjust=False).mean()
avg_loss = loss.ewm(alpha=1/N, adjust=False).mean()

RS  = avg_gain / avg_loss
RSI = 100 - 100 / (1 + RS)
```

#### 关键实现要点

| 要点 | 说明 |
|------|------|
| **Wilder 平滑** | 使用 `ewm(alpha=1/N, adjust=False)` 而非 `ewm(span=N)`。两者数学等价（`alpha = 2/(span+1)` 当 `adjust=False` 时 `span` 版的 alpha 恰好等于 `1/N` 仅在 Wilder 定义下成立），但 `alpha=1/N` 形式直接体现 Wilder 的"1/N 权重给新值"语义，教学意义更清晰 |
| **预热期** | 前 N-1 个 RSI 值为 NaN（数据不足），**保留 NaN 不填 0、不前向填充** |
| **除零保护** | 当 avg_loss=0 时（连续上涨），RSI=100 |

#### 可调参数

| 参数 | 符号 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| RSI 周期 | N | 14 | 2~50 | Wilder 平滑窗口 |
| 超买线 | — | 70 | 50~95 | 上方参考线 |
| 超卖线 | — | 30 | 5~50 | 下方参考线 |

#### 可视化设计

- 主线：RSI 曲线（蓝色 `#1976D2`，linewidth=2）
- 超买线：水平虚线（红色 `#E83E3E`）
- 超卖线：水平虚线（绿色 `#2EA837`）
- 填充带：超买线上方淡红背景（`rgba(232,62,62,0.08)`），超卖线下方淡绿背景
- Y 轴范围：0~100

---

### 3.2 MACD（指数平滑异同移动平均线）

#### 计算公式

```
EMA_fast = close.ewm(span=fast, adjust=False).mean()
EMA_slow = close.ewm(span=slow, adjust=False).mean()

DIF = EMA_fast - EMA_slow            # 快慢线差值
DEA = DIF.ewm(span=signal, adjust=False).mean()  # 信号线

# ★ MACD 柱不乘 2（与 TaskQ2 产品 SPEC 对齐）
MACD_hist = DIF - DEA
```

#### 关键实现要点

| 要点 | 说明 |
|------|------|
| **柱状图不 ×2** | 部分软件（如通达信）将 MACD 柱定义为 `2 × (DIF - DEA)`，本工具严格按 TaskQ2 SPEC 使用 `DIF - DEA`，不乘 2 |
| **EMA adjust** | 使用 `adjust=False`（递归式 EMA），与常用金融库行为一致 |
| **预热期** | 前 slow-1 个 DIF 为 NaN，前 slow+signal-2 个 DEA/MACD_hist 为 NaN，**保留 NaN** |

#### 可调参数

| 参数 | 符号 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| 快线周期 | fast | 12 | 2~30 | EMA 短周期 |
| 慢线周期 | slow | 26 | 10~60 | EMA 长周期 |
| 信号线周期 | signal | 9 | 2~20 | DEA 的 EMA 周期 |

#### 可视化设计

- DIF 线：白色/浅色（`#FFB300`，amber）
- DEA 线：紫色（`#8E24AA`）
- MACD 柱：正值红色（`#E83E3E`），负值绿色（`#2EA837`）
- 零轴：灰色虚线
- 双图布局：上方收盘价 K 线/折线 + 下方 MACD 副图

---

### 3.3 布林带（Bollinger Bands）

#### 计算公式

```
MID   = close.rolling(N).mean()

# ★ ddof=0 —— 总体标准差（而非样本标准差 ddof=1）
STD   = close.rolling(N).std(ddof=0)

UPPER = MID + k × STD
LOWER = MID - k × STD
%B    = (close - LOWER) / (UPPER - LOWER)    # 辅助指标（可选显示）
```

#### 关键实现要点

| 要点 | 说明 |
|------|------|
| **ddof=0** | 使用总体标准差（除以 N），而非样本标准差（除以 N-1）。布林带原始定义使用总体标准差 |
| **预热期** | 前 N-1 个值为 NaN，**保留 NaN 不填 0、不前向填充** |
| **带宽** | `(UPPER - LOWER) / MID`，可选显示为副图 |

#### 可调参数

| 参数 | 符号 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| 窗口周期 | N | 20 | 5~60 | 移动平均窗口 |
| 标准差倍数 | k | 2.0 | 0.5~4.0 | 上下轨偏移倍数 |

#### 可视化设计

- 收盘价线：红色（`#E83E3E`）
- 上轨：橙色（`#FF9800`，虚线）
- 中轨：蓝色（`#1976D2`，实线）
- 下轨：绿色（`#2EA837`，虚线）
- 通道填充：上下轨之间淡蓝半透明背景（`rgba(25,118,210,0.08)`）
- 触轨标记：收盘价突破上轨/下轨时标注圆点

---

## 4. 界面布局设计

### 4.1 整体布局

```
┌──────────────────────────────────────────────────────────────┐
│  📊 技术指标分析工具 — 中际旭创(300308.SZ)                      │
│  [📂 选择CSV文件]  数据: 300308.SZ_qfq_daily_...  | 243条记录  │
├──────────────────────────────────────────────────────────────┤
│  [RSI 相对强弱]  [MACD 异同移动平均]  [BOLL 布林带]             │
├────────────────┬─────────────────────────────────────────────┤
│                │                                             │
│  参数面板       │            图表区域 (ECharts)                │
│                │                                             │
│  RSI周期: 14   │   ┌─────────────────────────────────────┐   │
│  [====●====]   │   │                                     │   │
│                │   │          主图表 (60% 高度)            │   │
│  超买线: 70    │   │     收盘价 + 指标叠加                  │   │
│  [======●=]   │   │                                     │   │
│                │   └─────────────────────────────────────┘   │
│  超卖线: 30    │   ┌─────────────────────────────────────┐   │
│  [●======]    │   │                                     │   │
│                │   │          副图表 (40% 高度)            │   │
│  [重新计算]    │   │     指标独立展示 (RSI/MACD柱)         │   │
│  [恢复默认]    │   │                                     │   │
│                │   └─────────────────────────────────────┘   │
├────────────────┴─────────────────────────────────────────────┤
│  💡 指标说明 | 📐 计算公式 | ⚠️ 预热期说明                      │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 布局规则

| 区域 | 宽度 | 说明 |
|------|------|------|
| 顶部导航栏 | 100% | 标题 + 文件选择 + 数据摘要 |
| Tab 栏 | 100% | 三个指标 Tab，当前选中高亮 |
| 左侧参数面板 | 280px | 滑块 + 数值输入 + 操作按钮 |
| 右侧图表区域 | 自适应填充 | 主图(收盘价+指标叠加) + 副图(指标独立) |
| 底部说明栏 | 100% | 指标说明、公式、预热期提示 |

### 4.3 交互流程

```
用户打开页面
    │
    ├─ 自动加载默认CSV → 显示收盘价走势
    │
    ├─ 选择 Tab (RSI / MACD / BOLL)
    │     │
    │     ├─ 加载该指标默认参数
    │     ├─ 计算指标值
    │     └─ 渲染图表
    │
    ├─ 调节参数（滑块/输入框）
    │     │
    │     ├─ 实时更新参数值显示
    │     ├─ 点击"重新计算" → 重算 + 重绘
    │     └─ （可选）参数变化自动重算
    │
    ├─ "恢复默认" → 参数重置为默认值
    │
    └─ 切换 Tab → 保留文件数据，切换指标视图
```

### 4.4 配色规范

| 元素 | 颜色 | 色值 |
|------|------|------|
| 涨/正值 | 红色 | `#E83E3E` |
| 跌/负值 | 绿色 | `#2EA837` |
| 主强调色 | 蓝色 | `#1976D2` |
| 背景 | 浅灰白 | `#F5F7FA` |
| 卡片背景 | 白色 | `#FFFFFF` |
| 文字主色 | 深灰 | `#333333` |
| 文字辅色 | 中灰 | `#888888` |
| 分割线 | 浅灰 | `#E0E0E0` |

> 遵循中国股市惯例：**红涨绿跌**，与 Week1 保持一致。

---

## 5. 技术架构

### 5.1 技术选型

| 层 | 技术 | 理由 |
|----|------|------|
| 前端框架 | 原生 HTML + CSS + JS | 零依赖，双击打开即用 |
| 图表库 | ECharts 5.x (CDN) | 与 Week1 项目约定一致，功能强大 |
| CSV 解析 | 轻量自实现 / PapaParse | 前端直接解析，无需后端 |
| 指标计算 | 原生 JS 实现 | 教学透明，学生可查看源码 |

### 5.2 模块划分

```
Week2_Technical_Indicators.html
│
├── [HTML] 页面结构
│   ├── 顶部导航（文件选择 + 数据摘要）
│   ├── Tab 栏（RSI / MACD / BOLL）
│   ├── 左侧参数面板（动态切换）
│   └── 右侧图表区域（主图 + 副图）
│
├── [CSS] 样式
│   ├── 布局（Flexbox / Grid）
│   ├── 配色（CSS 变量，红涨绿跌）
│   └── 响应式（最小宽度 1024px）
│
└── [JS] 逻辑
    ├── dataLoader.js    — CSV 读取与解析
    ├── indicators.js    — 三大指标计算引擎
    │   ├── calcRSI(close, N)
    │   ├── calcMACD(close, fast, slow, signal)
    │   └── calcBOLL(close, N, k)
    ├── chartRenderer.js — ECharts 图表渲染
    ├── paramPanel.js    — 参数面板交互
    └── main.js          — 主控逻辑（Tab切换、事件绑定）
```

### 5.3 指标计算引擎伪代码

```javascript
// ============================================================
// RSI — Wilder 平滑: ewm(alpha=1/N)
// ============================================================
function calcRSI(close, N) {
    const deltas = diff(close);              // Δprice
    const gains  = deltas.map(d => Math.max(d, 0));
    const losses = deltas.map(d => Math.max(-d, 0));

    // ★ Wilder: alpha = 1/N（不是 2/(N+1)）
    const avgGain = ewm(gains, 1/N, adjust=false);
    const avgLoss = ewm(losses, 1/N, adjust=false);

    const rsi = avgLoss.map((al, i) => {
        if (isNaN(al) || al === 0) return al === 0 ? 100 : NaN;
        const rs = avgGain[i] / al;
        return 100 - 100 / (1 + rs);
    });
    return rsi;  // 前 N-1 个为 NaN，保留
}

// ============================================================
// MACD — 柱不 ×2
// ============================================================
function calcMACD(close, fast=12, slow=26, signal=9) {
    const emaFast = ewm(close, 2/(fast+1), adjust=false);  // span → alpha
    const emaSlow = ewm(close, 2/(slow+1), adjust=false);
    const dif = sub(emaFast, emaSlow);
    const dea = ewm(dif, 2/(signal+1), adjust=false);

    // ★ 不乘 2，与 TaskQ2 SPEC 对齐
    const macdHist = sub(dif, dea);
    return { dif, dea, macdHist };
}

// ============================================================
// Bollinger Bands — ddof=0 (总体标准差)
// ============================================================
function calcBOLL(close, N=20, k=2) {
    const mid   = rollingMean(close, N);
    // ★ ddof=0: 除以 N，不是 N-1
    const std   = rollingStd(close, N, ddof=0);
    const upper = add(mid, scale(std, k));
    const lower = sub(mid, scale(std, k));
    return { mid, upper, lower };
}
```

---

## 6. 实现要点清单

### 6.1 课程 SPEC 对齐（必须遵守）

| # | 要点 | 实现方式 | 验证方法 |
|---|------|----------|----------|
| 1 | MACD 柱不乘 2 | `MACD_hist = DIF - DEA` | 对比通达信（×2）数值应为一半 |
| 2 | Wilder 平滑用 `ewm(alpha=1/N)` | RSI 中 `alpha = 1/N`，不用 `span=N` | 检查代码中 alpha 参数 |
| 3 | 布林带 `ddof=0` | `rolling(N).std(ddof=0)` | 对比 Excel `STDEVP` 函数 |
| 4 | 预热期保留 NaN | 不 `.fillna(0)`、不 `.ffill()` | 图表前 N-1 个点应为空白 |

### 6.2 ECharts 配置要点

- **NaN 处理**：ECharts 中用 `null` 表示缺失值，连线自动断开
- **dataZoom**：底部添加滑动条，支持缩放查看细节
- **tooltip**：悬停显示日期 + 收盘价 + 指标值
- **axisPointer**：主图与副图 X 轴联动

### 6.3 文件输出

| 文件 | 路径 | 说明 |
|------|------|------|
| HTML 工具 | `html/Week2_Technical_Indicators.html` | 最终交付的交互工具 |
| Jupyter Notebook | `notebook/Week2_Task2_Technical_Indicators.ipynb` | 指标计算过程与原理解说 |
| 设计文档 | `report/Week2_Design_Doc.md` | 本文档 |

---

## 7. 开发计划

| 阶段 | 内容 | 产出 |
|------|------|------|
| **Phase 1** | 搭建 HTML 骨架 + CSV 加载 + 收盘价基础图表 | 可加载数据、显示走势 |
| **Phase 2** | 实现三个指标计算引擎（JS） | 可在控制台验证计算结果 |
| **Phase 3** | 接入 ECharts，渲染三个指标的完整图表 | 可切换 Tab 查看各指标 |
| **Phase 4** | 参数面板交互（滑块 + 重算 + 恢复默认） | 可调参实时重绘 |
| **Phase 5** | 细节打磨（tooltip、dataZoom、NaN 断线、配色校验） | 最终交付 |

---

## 8. 风险与注意事项

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| CSV 编码 BOM 导致解析异常 | 首列名带 `\ufeff` | 解析时 strip BOM |
| ECharts CDN 不可用 | 图表无法渲染 | 提供 CDN 备选 + 本地 echarts.min.js |
| 参数极端值（如 N=2） | 指标失真 | 滑块设置合理范围限制 |
| 数据量过小（<30 条） | 布林带/MACD 预热期占比过高 | 提示"数据量不足，建议 >60 条" |
