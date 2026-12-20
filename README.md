# Gewei Cheng · 程戈微

**Mathematics and Statistics · University of Southampton**<br>
南安普顿大学 · 数学与统计学

`Python`　`SQL`　`R`

I use statistical models to study questions in sport, health and insurance. I’m particularly interested in how modelling choices affect the conclusions we draw from data.

我用统计模型研究体育、健康和保险领域的问题，尤其关注模型假设和方法选择如何影响数据分析的结论。

## Selected projects<br>代表项目

### [Premier League match modelling](https://github.com/GeweiC/epl-poisson-dixon-coles)<br>英超比赛比分建模

`Python` · `SciPy` · `Poisson` · `Dixon–Coles`

For my undergraduate dissertation, I analysed **2,280 matches across six seasons**. I tested whether a low-score correction improved model fit and examined how giving recent matches more weight changed estimates of team strength. The likelihood-ratio test found little evidence for the correction (p ≈ 0.712).

在本科毕业论文中，我分析了**六个赛季的 2,280 场英超比赛**，检验低比分修正能否改善模型拟合，并考察提高近期比赛权重后各队攻防实力估计的变化。似然比检验显示，这组数据对引入低比分修正的支持有限（p ≈ 0.712）。

<details>
<summary>View chart · 时间加权前后的球队进攻实力对比</summary>

![Attack strength before and after time weighting · 时间加权前后的进攻实力](https://raw.githubusercontent.com/GeweiC/epl-poisson-dixon-coles/main/figures/attack_dc_vs_weighted_dc.png)

</details>

### [Survival analysis and mortality modelling](https://github.com/GeweiC/survival-mortality-analysis-r)<br>生存分析与死亡率建模

`R` · `Kaplan–Meier` · `Cox PH` · `Weibull AFT`

I analysed patient time-to-event data and checked the proportional hazards assumption using Schoenfeld residuals. I also built life tables for a pension scheme. Starting with **100,000 survivors at age 60**, two different mortality assumptions produced nearly overlapping curves.

我分析了患者从随访开始到指定事件发生的时间，并用 Schoenfeld 残差检验比例风险假设。在养老金计划的生命表分析中，我假设 **60 岁时有 10 万人存活**，分别按恒定死亡力和死亡均匀分布两种假设推算后续各年龄的生存人数，得到的曲线几乎重合。

<details>
<summary>View chart · 两种死亡率假设下的生命表对比</summary>

![Pension life tables under two mortality assumptions · 养老金计划生命表](https://raw.githubusercontent.com/GeweiC/survival-mortality-analysis-r/main/figures/pension_life_tables.png)

</details>

### [Biomarker-based disease classification](https://github.com/GeweiC/logistic-regression-biomarker-r)<br>基于生物标志物的疾病分类

`R` · `Logistic regression` · `Likelihood-ratio tests`

I compared logistic regression models using grouped counts for **418 people at 12 biomarker levels**. The model using a log-transformed biomarker achieved **77.03% in-sample accuracy**, compared with 63.64% for the majority-class baseline. No independent test set was used.

我用 **418 人、12 个生物标志物水平组**的汇总数据比较了多种逻辑回归模型。对生物标志物水平取对数后，模型的**样本内分类准确率为 77.03%**，多数类基准为 63.64%。该结果尚未经过独立测试集验证。

<details>
<summary>View chart · 两种逻辑回归模型的拟合曲线</summary>

![Fitted probability curves · 两种模型的拟合概率曲线](https://raw.githubusercontent.com/GeweiC/logistic-regression-biomarker-r/main/figures/model_curves_comparison.png)

</details>

## Technical skills<br>专业技能

| Area · 方向 | Tools and methods · 工具与方法 |
| --- | --- |
| Programming and querying<br>编程与数据查询 | Python, SQL, R |
| Data analysis and visualisation<br>数据分析与可视化 | pandas, NumPy, SciPy, Matplotlib, R graphics |
| Statistical modelling<br>统计建模 | Generalised linear models, maximum likelihood estimation, survival analysis<br>广义线性模型、最大似然估计、生存分析 |
| Machine learning<br>机器学习 | Random Forest, XGBoost, SHAP |
