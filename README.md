# Facebook IPO 估值项目

## 项目简介

本项目以 Facebook 2012 年首次公开募股（IPO）为案例，分析公司在上市前的基本面、商业模式、行业竞争、IPO 发行结构及市场环境，并使用多种估值方法估算 Facebook 的内在价值，进一步判断其 IPO 定价是否合理。

本项目的核心问题是：

> 在 2012 年 IPO 前已知信息的基础上，Facebook 的真实价值是多少？投资者最多愿意以什么价格购买其股票？

## 项目内容

项目主要包括以下六个部分：

1. Facebook 的 SWOT 分析；
2. Facebook 上市原因及募资用途分析；
3. IPO 时点和市场环境分析；
4. DCF 现金流折现估值；
5. 可比公司估值分析；
6. IPO 合理报价和投资建议。

## 公司基本情况

截至 2011 年，Facebook 已经具备较强的业务规模和盈利能力：

- 月活跃用户（MAUs）：约 845 million；
- 日活跃用户（DAUs）：约 483 million；
- 2011 年收入：约 3.711 billion 美元；
- 2011 年净利润：约 1.0 billion 美元；
- 2012 年第一季度移动端 MAUs：约 488 million。

Facebook 的主要优势包括全球用户规模、网络效应、较高的用户参与度、广告定向能力和平台生态系统。主要风险包括广告收入集中度较高、移动端商业化尚未成熟、双层股权结构导致控制权集中，以及 IPO 后大量限售股解禁所带来的股票供给压力。

## 估值方法

### 1. DCF 估值法

项目通过预测未来自由现金流并折现至当前，估算 Facebook 的企业价值和每股价值。

收入预测主要基于以下关系：

```text
Revenue = MAU(Monthly Active User) × ARPU(Average Revenue per User)
```

其中：

- MAU 代表月活跃用户数量；
- ARPU 代表每位用户带来的平均收入。

预测期被划分为三个阶段：

- 高增长阶段：用户规模快速增长，但利润率和再投资需求承受压力；
- 过渡阶段：用户增速逐渐下降，移动端商业化和资本效率改善；
- 稳定阶段：用户规模和盈利能力逐步趋于稳定。

自由现金流的基本计算逻辑为：

```text
FCFF = EBIT × (1 − Tax Rate) − Reinvestment
```

项目使用销售资本比率估算再投资需求，并将 Facebook 的研发投入和基础设施建设纳入资本投入分析。

### 2. 可比公司估值法

项目选取 Amazon、Apple、Cisco、Google、Groupon、LinkedIn、Microsoft、Yahoo! 和 Zynga 等公司作为可比公司，并主要使用以下估值倍数：

- EV/Sales；
- Price/Sales；
- Price/Earnings。

由于 Facebook 当时仍处于高速增长阶段，且同行之间盈利能力差异较大，因此项目主要依赖 EV/Sales 和 Price/Sales 进行判断，并将 P/E 作为辅助指标。

估值公式为：

```text
Implied Share Price = [(Sales × Valuation Multiple) − Net Debt] / Shares Outstanding
```

## 主要估值假设

- Terminal growth rate：2%；
- Terminal EBIT margin：30%；
- Marginal tax rate：35%；
- Sales-to-capital ratio：从高增长阶段的约 1.5 逐步提高至稳定阶段的约 2.5；
- Terminal WACC：8%；
- 收入增长率随着用户规模扩大和公司成熟逐步下降；
- ARPU 随广告定价、广告加载量和移动端商业化能力提升而增长，但增速逐渐放缓。

## 主要结果

### DCF 估值结果

- DCF 估计每股价值：约 **18.86 美元**；
- 敏感性分析区间：约 **14.56–18.86 美元**；
- 当时 Facebook IPO 价格区间：**34–38 美元**。

### 可比公司估值结果

基于完整可比公司样本：

- EV/Sales mean implied price：约 15.28–16.35 美元；
- EV/Sales median implied price：约 10.71–13.84 美元。

基于筛选后的互联网平台公司样本：

- EV/Sales median implied price：约 17.74–19.11 美元；
- EV/Sales mean implied price：约 21.27–22.37 美元。

总体而言，DCF 和可比公司估值结果均低于 34–38 美元的 IPO 定价区间。

## 最终投资建议

Facebook 拥有强大的网络效应、全球用户基础和长期商业化潜力，但当时的 IPO 价格已经反映了较为乐观的收入增长、移动端变现和长期盈利假设。

因此，本项目建议：

- 不建议以 34–38 美元的 IPO 价格买入；
- 合理目标价格约为 18.86 美元/股；
- 更稳妥的买入价格应控制在 19 美元或以下；
- 投资者应充分考虑公司治理风险、移动端商业化风险、限售股解禁压力和市场情绪风险。

## 项目文件

- `Case 4 FaceBook IPO Valuation.xlsx`：Facebook 估值模型；
- `原始Case - Facebook Worksheet.xls`：案例原始 Excel 数据及 Exhibit 11、Exhibit 12；
- `Facebook_IPO_Report.docx`：最终估值报告；
- `演示文稿 - Facebook IPO Case – Case 1 Analysis.pptx`：项目演示文稿；
- `case 4 演讲稿.docx`：项目演讲稿；
- `FacebookIncTheInitialPublicOffering.pdf`：Facebook IPO 原始案例材料；
- `原始case.docx`：项目研究问题和分析要求。

## 项目局限性

本项目的估值结果高度依赖 MAU 增长率、ARPU 增长率、EBIT margin、WACC 和 terminal growth rate 等假设。由于 Facebook 当时仍处于高速发展阶段，未来用户增长和移动端商业化具有较大的不确定性，因此估值结果应被视为基于特定假设的情景分析，而不是精确的市场价格预测。

此外，DCF 模型难以完全量化双层股权结构、限售股解禁、市场情绪和 IPO 需求等定性因素，因此项目在最终报价建议中加入了 margin of safety。

## 免责声明

本项目仅用于学术研究和教育用途，不构成投资建议，也不代表任何实际投资表现或收益保证。
