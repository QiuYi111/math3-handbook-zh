---
title: 本章小结
---

- 浮点系统$F(\beta, p, e_{\min}, e_{\max})$包含规格化数和次正规数（@def:flp-system）。IEEE 双精度有$\beta = 2$和$p = 53$（@ex:flp-ieee）。相邻浮点数的间距$\operatorname{ulp}(x)$约为$\varepsilon_{\mathrm{mach}} \lvert x \rvert$，且$u = \frac{1}{2} \beta^{1 - p}$（@def:flp-ulp，@def:flp-unit-roundoff）。
- 在规格化范围内，$\operatorname{fl}(x) = x(1 + \delta)$，其中$\lvert \delta \rvert \le u$（@thm:flp-rounding）；标准模型要求每个运算也满足同样的关系（@def:flp-standard-model）。相差不超过 2 倍的两个数，其减法运算是精确的（@lem:flp-sterbenz）。
- 递归求和、成对求和和补偿求和的误差分别为$\gamma_{n - 1}$、$\gamma_{\lceil \log_2 n \rceil}$和$2u + O(nu^2)$倍的$\sum \lvert x_i \rvert$（@thm:flp-recursive-sum、@prop:flp-pairwise、@thm:flp-kahan）。
- 减法会通过$(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$（@eq:flp-cancel）放大先前的相对误差；改写公式通常可以避免这种情况（@prop:flp-quadratic-stable）。
- 相对条件数$\kappa_f(x) = \lvert x f'(x)/f(x) \rvert$衡量问题本身（@prop:flp-kappa-derivative），后向误差衡量所用的方法（@def:flp-forward-backward），前向误差约等于两者之积（@thm:flp-forward-backward）。
- 霍纳法是后向稳定的，其误差界为$\gamma_{2n}$（@thm:flp-horner-backward）；计算数值时会顺便给出一个运行误差界（@alg:flp-horner-running）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{fl}(x)$ | 最接近实数$x$的浮点数 | @sec:flp-rounding |
| $u$ | 单位舍入误差，为$\frac{1}{2} \beta^{1 - p}$；双精度下为$2^{-53}$ | @sec:flp-numbers |
| $\operatorname{ulp}(x)$ | $x$的最后一个单位，即$x$旁边相邻两数之间的间距 | @sec:flp-numbers |
| $\gamma_{n}$ | 常数$nu/(1 - nu)$，用来界定$n$个舍入因子乘积的界 | @sec:flp-rounding |
| $\kappa_{f}(x)$ | $f$在$x$处的相对条件数 | @sec:flp-conditioning |
