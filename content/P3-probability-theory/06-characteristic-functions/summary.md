---
title: 本章小结
---

- 特征函数$\varphi_X(t) = \mathbb{E}[e^{itX}]$对每个分布律都存在（@def:chf-characteristic）。它满足$\varphi(0) = 1$，并且$\lvert \varphi \rvert \le 1$≤ 1，它是一致连续的，还满足$\varphi_{aX + b}(t) = e^{itb} \varphi_X(at)$（@prop:chf-basic）。独立随机变量之和的特征函数是各自特征函数的乘积（@prop:chf-sum）。
- @prop:chf-table中的表格给出了伯努利、二项、泊松、均匀、指数、正态和柯西分布。样本的经验特征函数与表中的结果相符，误差约为$1/\sqrt{n}$（@alg:chf-empirical）。
- 反演公式（@thm:chf-inversion）由$\varphi$恢复出$\mu((a, b)) + \frac12 \mu(\{a\}) + \frac12 \mu(\{b\})$，因此特征函数决定了分布律（@thm:chf-uniqueness）。一个可积的$\varphi$给出连续密度（@prop:chf-density），原子是$e^{-ita} \varphi(t)$的均值（@prop:chf-atoms）。
- 泰勒界估计$\lvert e^{ix} - \sum_{k \le n} (ix)^k/k! \rvert \le \min(\lvert x \rvert^{n+1}/(n + 1)!, 2 \lvert x \rvert^n/n!)$（@prop:chf-taylor-bound）在$\varphi^{(k)}(0) = i^k \mathbb{E} X^k$成立时给出一个误差可控的展开式，当$\mathbb{E} \lvert X \rvert^n < \infty$（@thm:chf-moments）时适用。设均值为$0$，方差为$\sigma^2$，则有$\varphi(t) = 1 - \sigma^2 t^2/2 + o(t^2)$（@cor:chf-second-order）。
- 尾部界$\mathbb{P}(\lvert X \rvert > 2/u) \le \frac1u \int_{-u}^{u} (1 - \varphi)$（@prop:chf-tail-bound）把在$0$处的连续性转化为紧性。莱维连续性定理（@thm:chf-levy-continuity）：若$\varphi_n \to g$在每一点成立，且$g$在$0$处连续，则$g$是特征函数，并且分布律弱收敛。分布律$N(0, n)$表明，在$0$处的连续性是必要的。
- 若矩母函数在$0$附近有限，则$\varphi$在每一点附近都等于其泰勒级数之和，因此矩母函数确定了分布律（@prop:chf-mgf-uniqueness）；并且矩母函数的收敛可推出依分布收敛（@prop:chf-mgf-continuity）。对数正态分布和它的孪生分布有相同的各阶矩，但分布律不同。
- 对每个方差有限且为正的分布，中心极限定理都成立（@thm:chf-clt），这可由@lem:chf-power-gap和二阶展开得到。当$np_n \to \lambda$时，二项分布趋近于泊松分布（@prop:chf-poisson-limit）。
- 对于随机向量，$\varphi_X(t) = \mathbb{E} e^{i \langle t, X \rangle}$确定了分布律，并能判断独立性（@prop:chf-vector-uniqueness）。Cramér–Wold 方法（@thm:chf-cramer-wold）：向量依分布收敛，当且仅当它的所有投影都依分布收敛。特征函数正好是满足$\varphi(0) = 1$的连续正定函数（@prop:chf-bochner），三角分布的混合也是特征函数（@prop:chf-polya），其中包括$e^{-\lvert t \rvert}$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varphi_X$、$\varphi_\mu$ | 随机变量$X$或分布律$\mu$的特征函数 | @sec:chf-definition |
| $\overline{z}$ | $z$的复共轭 | @sec:chf-why |
| $\operatorname{sgn}(\theta)$ | $\theta$的符号：取$1$、$0$或$-1$ | @sec:chf-inversion |
| $S(T)$ | 正弦积分$\int_0^T \frac{\sin x}{x} \, dx$ | @sec:chf-inversion |
| $R_n(x)$ | 误差$e^{ix} - \sum_{k \le n} (ix)^k / k!$ | @sec:chf-moments |
| $(x)_+$ | $\max(x, 0)$ | @sec:chf-vectors |
| $\langle t, X \rangle$ | 投影$t_1 X_1 + \cdots + t_d X_d$ | @sec:chf-vectors |
