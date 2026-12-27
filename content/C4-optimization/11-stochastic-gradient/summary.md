---
title: 本章小结
---

- 有限和$f = \frac1n \sum_i f_i$的梯度计算代价是$n$个项的梯度。单个均匀随机项的梯度是无偏的，其方差$\sigma^2(x)$在一般情况下于$x^*$处为正。最小二乘法和逻辑回归都是有限和（@def:sgd-finite-sum，@def:sgd-stochastic-gradient，@prop:sgd-unbiased，@def:sgd-logistic-loss，@prop:sgd-logistic-gradient，@prop:sgd-logistic-convex）。
- SGD 沿一个随机项的梯度走一步。在$n$个数的均值问题上，步长$1/(k + 1)$给出的误差为$\sigma^2/k$，而常数步长$\alpha$线性地下降到下限$\alpha\sigma^2/(2 - \alpha)$。满足 Robbins-Monro 条件的步长会忘掉起点和噪声（@def:sgd-method，@alg:sgd-basic，@prop:sgd-mean-example，@def:sgd-robbins-monro）。
- 在均值问题上，一步满足次梯度法的不等式。由此对凸函数$f$给出$RG/\sqrt{K}$，对强凸函数$f$给出速率$1/k$，并对常数步长给出线性下降到下限$\alpha G^2/(2\mu)$的速率（@prop:sgd-one-step，@thm:sgd-convex-rate，@thm:sgd-strong-rate，@thm:sgd-constant-step）。
- 大小为$b$的小批量把方差除以$b$，无放回时略多一些。对常数步长的迭代取平均，可以达到均值问题上的误差$\sigma^2/k$（@def:sgd-minibatch，@prop:sgd-minibatch-variance，@def:sgd-average）。
- SVRG 用快照及其全梯度来校正随机梯度。它的噪声在$x^*$处消失，所以常数步长线性收敛，代价为$O((n + \kappa) \log(1/\varepsilon))$，而梯度下降为$O(n\kappa \log(1/\varepsilon))$（@def:sgd-svrg，@alg:sgd-svrg，@prop:sgd-svrg-variance，@thm:sgd-svrg-rate，@cor:sgd-total-cost）。
- AdaGrad 把每个坐标的步长除以该坐标梯度平方和的平方根。Adam 用梯度及其平方的指数加权平均，并且可能在凸问题上失败（@def:sgd-adagrad，@thm:sgd-adagrad-rate，@def:sgd-adam，@alg:sgd-adam）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f_i$ | 有限和$f = \frac1n \sum_i f_i$中的项$f_i$ | @sec:sgd-finite-sums |
| $\sigma^2(x)$ | 随机梯度在$x$处的方差，以及均值例子中数值的方差$\sigma^2$ | @sec:sgd-finite-sums |
| $\bar a$ | 均值例子中数$a_1, \dots, a_n$的平均 | @sec:sgd-finite-sums |
| $\ell(m)$ | 间隔$m$的逻辑损失$\log(1 + e^{-m})$ | @sec:sgd-finite-sums |
| $L_{\max}$ | 有限和中所有项的光滑常数 $f_i$ | @sec:sgd-finite-sums |
| $i_k$ | SGD在第$k$步的随机索引 | @sec:sgd-method |
| $\alpha_k$ | SGD 在第$k$步的步长 | @sec:sgd-method |
| $e_0$ | SGD在均值例题上的起始误差 $(x_0 - \bar a)^2$ | @sec:sgd-method |
| $F$ | 均值例子上常数步长的下限$\alpha\sigma^2/(2 - \alpha)$ | @sec:sgd-method |
| $G$ | 随机梯度均方根的上界 | @sec:sgd-rates |
| $b$ | 小批量的大小 | @sec:sgd-minibatch |
| $\bar x_k$ | 迭代值的平均值 $x_1, \dots, x_k$ | @sec:sgd-minibatch |
| $\tilde x$ | SVRG 的快照 | @sec:sgd-variance-reduction |
| $\eta$ | SVRG 与 AdaGrad 的步骤 | @sec:sgd-variance-reduction |
| $\rho$ | 一个周期内SVRG的因子 | @sec:sgd-variance-reduction |
| $\kappa$ | 项之间的比值 $L/\mu$ 与常数 $L$ | @sec:sgd-variance-reduction |
| $G_{k,j}$ | AdaGrad 中前$k + 1$个随机梯度各坐标$j$的平方和 | @sec:sgd-adaptive |
| $m_k$, $v_k$ | Adam 中梯度及其平方的指数加权平均 | @sec:sgd-adaptive |
| $\beta_1$, $\beta_2$ | Adam 中平均值的权重 | @sec:sgd-adaptive |
