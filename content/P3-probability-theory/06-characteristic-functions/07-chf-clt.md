---
title: 中心极限定理
---

设步骤 $X_k$相互独立且在 $[-\sqrt{3}, \sqrt{3}]$上均匀分布，其均值为 $0$，方差为 $1$。由 @prop:chf-table和 @prop:chf-basic可知，一个步骤的特征函数为 $\varphi(t) = \sin(\sqrt{3} t) / (\sqrt{3} t)$。标准化和 $Z_n = (X_1 + \cdots + X_n)/\sqrt{n}$的特征函数为 $\varphi_n(t) = \varphi(t/\sqrt{n})^n$。Go 程序对其进行计算：

| $n$ | $\varphi_n(1)$ | $\varphi_n(2)$ | 到$e^{-t^2/2}$的最大间隔在$[0, 4]$ |
| --- | --- | --- | --- |
| $1$ | $0.56986$ | $-0.09149$ | $0.26053$ |
| $2$ | $0.58997$ | $0.06787$ | $0.06747$ |
| $5$ | $0.60026$ | $0.11193$ | $0.02340$ |
| $20$ | $0.60500$ | $0.12982$ | $0.00551$ |
| $100$ | $0.60623$ | $0.13425$ | $0.00109$ |
| 极限 | $0.60653$ | $0.13534$ | |

极限行是$e^{-1/2}$和$e^{-2}$，标准正态特征函数的值。差距呈$1/n$趋势：乘以$n$，在$n = 20$处为$0.110$，在$n = 100$处为$0.109$。原因在于$\varphi$的泰勒级数。此定律关于$\mathbb{E} X^4 = 9/5$对称，因此$\varphi(s) = 1 - s^2/2 + 3s^4/40 + O(s^6)$和$\log \varphi(s) = -s^2/2 - s^4/20 + O(s^6)$。然后$n \log \varphi(t/\sqrt{n}) = -t^2/2 - t^4/(20n) + O(1/n^2)$，差距接近$e^{-t^2/2} t^4 / (20n)$。这在$t = 2$处最大，值为$16 e^{-2} / (20n) = 0.108/n$。@fig:chf-clt绘制了四个$n$值对应的函数$\varphi(t/\sqrt{n})^n$及其极限。

::: figure fig:chf-clt {fig=p3-chf-clt width=0.8}
标准化均匀步长和的特征函数$\varphi(t/\sqrt{n})^n$，对于$n$$n = 1$$2$$5$$20$，与标准正态特征函数$e^{-t^2/2}$（虚线）对比。即使在$n = 5$时，曲线已非常接近。
:::

## 中央极限定理的证明

分卷 P1 陈述了中心极限定理（@thm:clt），并用特征函数给出了证明概要，其中特征函数记作$\psi$。各部分现已全部证明：二阶展开（@cor:chf-second-order）、乘积（@lem:chf-power-gap）、正态特征函数（@prop:chf-table）以及连续性定理（@thm:chf-levy-continuity）。

::: theorem thm:chf-clt (中心极限定理)
设$X_1, X_2, \ldots$相互独立且同分布，具有均值$m$和方差$\sigma^2$，其中$0 < \sigma^2 < \infty$。设$S_n = X_1 + \cdots + X_n$。则$(S_n - nm)/(\sigma \sqrt{n}) \Rightarrow Z$服从$Z$标准正态分布，且分布函数在$\mathbb{R}$上一致收敛。这证明了@thm:clt。
:::

::: proof
设 $Y_k = (X_k - m)/\sigma$。这些变量相互独立且同分布，$\mathbb{E} Y_k = 0$和$\mathbb{E} Y_k^2 = 1$。设 $\varphi$为其特征函数。变量 $Z_n = (S_n - nm)/(\sigma \sqrt{n}) = (Y_1 + \cdots + Y_n)/\sqrt{n}$的特征函数为 $\varphi(t/\sqrt{n})^n$，由 @prop:chf-sum和@prop:chf-basic可知。

固定$t$。由@cor:chf-second-order可知，$\varphi(t/\sqrt{n}) = 1 - t^2/(2n) + r_n$，其中$n r_n \to 0$。当$n \ge t^2/2$时，数$1 - t^2/(2n)$落在$[0, 1]$内，且$\lvert \varphi(t/\sqrt{n}) \rvert \le 1$。由@lem:chf-power-gap可知，
$$ \Big\lvert \varphi(t/\sqrt{n})^n - \Big(1 - \frac{t^2}{2n}\Big)^n \Big\rvert \le n \lvert r_n \rvert \to 0 . $$
由@lem:clt-exp-limit与$c_n = -t^2/2$，得$(1 - t^2/(2n))^n \to e^{-t^2/2}$。因此，对每个$t$有$\varphi_{Z_n}(t) \to e^{-t^2/2}$。该极限是连续的，且由@prop:chf-table知，它是$Z$的特征函数。由@thm:chf-levy-continuity得$Z_n \Rightarrow Z$。

正态分布函数$\Phi$是连续的，因此由@prop:wconv-cdf可知，对每一个$x$都有$\mathbb{P}(Z_n \le x) \to \Phi(x)$。由波利亚定理（@prop:clt-polya）可知，收敛是均匀的。
:::

证明只需要二阶矩。P1 中用矩母函数的证明要求$M$在$0$附近有限，而这一点并不总成立：例如密度为$c/(1 + \lvert x \rvert^5)$的分布方差有限，却不满足该条件。各步也不必同分布：下一章用同样的工具、借助@cor:chf-second-order的完整界证明林德伯格定理。

## 泊松极限

特征函数也能处理非正态的极限情况。P1 通过直接计算质量证明了泊松极限定理（@thm:poisson-limit）。下面是一个使用特征函数的简短证明。

::: proposition prop:chf-poisson-limit (泊松极限)
设$X_n$服从参数为$n$,$p_n$的二项分布，且$n p_n \to \lambda > 0$成立。则$X_n \Rightarrow X$成立，其中$X$服从均值为$\lambda$的泊松分布。
:::

::: proof
固定$t$，并令$w_n = p_n (e^{it} - 1)$，于是$\lvert w_n \rvert \le 2 p_n$。由@prop:chf-table，$X_n$的特征函数为$(1 + w_n)^n$。这里$1 + w_n = 1 - p_n + p_n e^{it}$的模不超过$1$，$e^{w_n}$也是如此，因为$\lvert e^{w_n} \rvert = e^{p_n(\cos t - 1)}$。由@lem:chf-power-gap，
$$ \big\lvert (1 + w_n)^n - e^{n w_n} \big\rvert \le n \lvert e^{w_n} - 1 - w_n \rvert \le n \lvert w_n \rvert^2 \le 4 n p_n^2 \to 0 . $$
中间一步对$\lvert w \rvert \le 1$使用$\lvert e^w - 1 - w \rvert \le \lvert w \rvert^2 \sum_{k \ge 2} 1/k! \le \lvert w \rvert^2$；当$n$足够大时该式成立，因为$p_n \to 0$。又$e^{n w_n} = e^{n p_n (e^{it} - 1)} \to e^{\lambda(e^{it} - 1)}$。所以特征函数收敛到泊松分布的特征函数，再由@thm:chf-levy-continuity完成证明。
:::

::: example ex:chf-poisson-numbers (二项分布与泊松分布)
取$p_n = 2/n$，则$\lambda = 2$。该 Go 程序计算两个特征函数在$[-\pi, \pi]$上的最大差，以及二项分布的概率$b_k$与泊松分布的概率$q_k$的差的和$\sum_k \lvert b_k - q_k \rvert$：

| $n$ | 特征函数的最大间隙 | $\sum_k \lvert b_k - q_k \rvert$ |
| --- | --- | --- |
| $10$ | $0.08352$ | $0.10440$ |
| $100$ | $0.00744$ | $0.00914$ |
| $1000$ | $0.00074$ | $0.00090$ |

两个空隙都按$1/n$的方式趋于 0。证明中的界$4 n p_n^2 = 16/n$正确，但大约大了 20 倍。第一列总是不大于第二列：$\lvert \sum_k (b_k - q_k) e^{itk} \rvert \le \sum_k \lvert b_k - q_k \rvert$。在$[-\pi, \pi]$上取网格就够了，因为两个特征函数的周期都是$2\pi$。
:::

::: check chk:chf-clt
1. 在@thm:chf-clt的证明中，$\sigma^2 > 0$在哪里被使用了？
2. 设每一步都是取值为$\pm 1$的公平符号。写出$\varphi_n(t)$，其中$Z_n = S_n / \sqrt{n}$，并利用$\cos s = 1 - s^2/2 + O(s^4)$直接求其极限。
3. 使用开篇例子的展开式$\log \varphi_n(t) \approx -t^2/2 - t^4/(20n)$来预测$e^{-1/2} - \varphi_{100}(1)$，并与表格进行比较。
:::
