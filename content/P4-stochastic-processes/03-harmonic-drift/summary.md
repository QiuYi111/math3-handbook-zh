---
title: 本章小结
---

- 单服务台队列的变化规律是$X_{n+1} = \max(X_n - 1, 0) + A_{n+1}$。强大数定律只能确定负载$\rho > 1$（@eq:drift-queue，@eq:drift-queue-below）。
- 命中概率和平均命中时间是线性方程组的最小非负解；只满足不等式的函数给出上界（@thm:drift-minimal-solution）。截断的方程组给出下界和上界（@eq:drift-truncation）。
- 非负超调和函数沿路径给出超鞅，因此收敛。所以不可约链常返，当且仅当它的非负超调和函数都是常数（@lem:drift-supermartingale，@thm:drift-recurrence-superharmonic）。此时它的有界调和函数也都是常数（@prop:drift-liouville）。
- 若一个函数有界，在有限集$F$之外是超调和的，且在$F$的某处取值更小，则链是暂留的。函数$|x|^{-\alpha}$（$0 < \alpha < d - 2$）对$d \ge 3$维的简单随机游走说明了这一点（@prop:drift-transience-criterion，@prop:drift-zd）。
- 若函数趋于无穷，且在有限集之外漂移至多为$0$，则链是常返的。远处向上概率为$\frac12 + \frac{c}{x}$的游走常返，当且仅当$c \le \frac14$（@prop:drift-recurrence-criterion，@prop:drift-birth-death）。
- 在有限集$F$之外漂移至多为$-\varepsilon$，则得到$\mathbb{E}_x[\tau_F] \le V(x)/\varepsilon$；对不可约链，这说明它是正常返的。每个正常返链都有这样的函数（@thm:drift-foster，@prop:drift-foster-converse）。
- 当$\rho < 1$时队列是正常返的，当$\rho = 1$时是零常返的，当$\rho > 1$时是暂留的。当$\rho < 1$时，从$x$出发平均经过$x/(1 - \rho)$步排空（@cor:drift-queue）。
- 不等式$PV \le V - g + s$用$s$的平稳均值来界定$g$的平稳均值；几何漂移给出指数尾和几何收敛速度（@thm:drift-comparison，@eq:drift-exponential-moment，@prop:drift-geometric）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A_n$ | 步骤$n$中的到达数量 | @sec:drift-opening |
| $\rho$ | 队列的负载，每步到达的平均数量 | @sec:drift-opening |
| $Pf$ | 链后一步的$f$的平均值 | @sec:drift-harmonic |
| $c$ | 一步的费用，以及在第3.5节中向外推的大小 | @sec:drift-harmonic |
| $\varphi$ | 到达集合的费用 | @sec:drift-harmonic |
| $u$ | 总成本的平均值，最小非负解 | @sec:drift-harmonic |
| $h$ | a hitting probability 作为起始点的函数 | @sec:drift-harmonic |
| $r$ | 步行的比值 $(1 - p)/p$ | @sec:drift-harmonic |
| $h_N$ | 在状态空间被截断于 $N$ 处的击中概率 | @sec:drift-harmonic |
| $V$ | 状态上的非负函数，是超调和函数或在其离开某集合时漂移有界 $F$ | @sec:drift-superharmonic |
| $F$ | 一组状态，根据标准为有限集合，其外满足漂移条件 | @sec:drift-superharmonic |
| $\alpha$ | 测试函数的指数 | @sec:drift-transience |
| $e_i$ | 格点的第$i$个单位向量 | @sec:drift-transience |
| $\varepsilon$ | 负漂移的最小规模 | @sec:drift-foster |
| $g$ | 平均值有界的函数 | @sec:drift-comparison |
| $s$ | 驱动条件的有界项 | @sec:drift-comparison |
| $\lambda$ | 几何漂移的因子 | @sec:drift-comparison |
