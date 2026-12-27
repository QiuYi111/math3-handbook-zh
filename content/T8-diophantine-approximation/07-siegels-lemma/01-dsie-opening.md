---
title: 从欧拉到罗特
---

分数$\frac54$、$\frac{63}{50}$和$\frac{635}{504}$接近$\sqrt[3]{2} = 1.259921\ldots$。我们用分母的幂来比较误差。$p/q$的*指数*是$\tau$，带有$\lvert\sqrt[3]{2} - p/q\rvert = q^{-\tau}$。

| 分数 | 误差 | 指数 |
| --- | --- | --- |
| $5/4$ | $9.921 \cdot 10^{-3}$ | $3.328$ |
| $63/50$ | $7.895 \cdot 10^{-5}$ | $2.415$ |
| $635/504$ | $4.150 \cdot 10^{-7}$ | $2.362$ |

每一个无理数都有无穷多个分母大于 $2$（@prop:cfr-dirichlet）的分数。它能比 $2$ 高多少？

## 一个问题和五个答案

设$\alpha$为一个次数为$n$的实代数数。对于哪些$\tau$成立？
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac1{q^\tau} $$ {#eq:dsie-tau}
仅有有限个解？在本章中，解是指最简形式的分数$p/q$，其中$q \geq 1$。公因数只会使右边的值更小。

我们需要用系数来表示刘维尔常数，因此重述 @thm:aclo-liouville 的证明。对整系数多项式 $P$，记 $H(P)$ 为其系数的最大绝对值。$\alpha$ 的*在 $\mathbb{Z}$ 上的极小多项式*是指满足 $f(\alpha) = 0$ 且首项系数为正的本原不可约 $f \in \mathbb{Z}[x]$。

::: proposition prop:dsie-liouville (利奥维尔界及其常数) {lean="none: Mathlib has Liouville.exists_pos_real_of_irrational_root, with a constant that is not explicit"}
设$\alpha$为一个次数为$n \geq 2$的实代数数，其在$\mathbb{Z}$上的最小多项式为$f$。则对所有整数$p$和$q \geq 1$
$$ \left\lvert\alpha - \frac pq\right\rvert \geq \frac{c(\alpha)}{q^n}, \qquad c(\alpha) = \frac1{n^2H(f)(1 + \lvert\alpha\rvert)^{n-1}} . $$ {#eq:dsie-liouville}
:::

::: proof
如$c(\alpha) \leq 1$，我们可以假设$\lvert\alpha - p/q\rvert < 1$。多项式$f$不可约，次数至少为$2$，因此$f(p/q) \neq 0$。数$q^nf(p/q)$是整数，所以$\lvert f(p/q)\rvert \geq q^{-n}$。由中值定理，$\lvert f(p/q)\rvert = \lvert\alpha - p/q\rvert\,\lvert f'(t)\rvert$对某个介于$\alpha$与$p/q$之间的数$t$成立。这里$\lvert t\rvert \leq 1 + \lvert\alpha\rvert$，且$f'(t)$的每一个$n$项至多为$nH(f)(1 + \lvert\alpha\rvert)^{n-1}$。
:::

若$\tau > n$，则@eq:dsie-tau的一个解具有$q^{\tau - n} < 1/c(\alpha)$。因此解的个数是有限的，我们可以列出它们。每一步后续都降低了指数，且采用了相同的思想。该列表给出了$\tau$在有限解条件下的要求。

- 兰兰 1844 [@liouville1844]: $\tau > n$。
- 兰兰 1909 [@thue1909]: $\tau > \frac n2 + 1$。
- 西格尔 1921 [@siegel1921a]: $\tau > \min_s\bigl(\frac n{s+1} + s\bigr)$，其中 $s$ 遍历所有整数且满足 $0 \leq s \leq n - 1$。
- 兰兰 1947 [@dyson1947]，格尔丰德 [@gelfond1960]：$\tau > \sqrt{2n}$。
- 罗特 1955 [@roth1955]: $\tau > 2$。

对 $n \geq 2$，由狄利克雷定理，罗斯指数是最好的。本章证明图埃定理，第 8 章证明罗斯定理。@fig:dsie-exponents 给出了各次数对应的五个指数。

::: example ex:dsie-five-exponents (三次与七次)
对于$n = 3$，刘维尔和杜瓦的指数分别为$3$和$\frac52$。西格尔的最小值覆盖了$3$、$\frac32 + 1$和$1 + 2$，因此它也是$\frac52$。其余的是$\sqrt6 = 2.449\ldots$和$2$。

兰兰有$n = 7$，本有$7$，小金有$\frac92$。西格尔的最小值是$\frac73 + 2 = \frac{13}3 = 4.333\ldots$，在$s = 2$处取得。接着是$\sqrt{14} = 3.741\ldots$和$2$。
:::

## 一个低于次数的指数可解方程

如果我们让$3$减少到$2.9$，持续$\sqrt[3]{2}$个单位？设$m \neq 0$为一个整数，寻找相应的整数解。
$$ x^3 - 2y^3 = m . $$ {#eq:dsie-cubic}
设 $\alpha = \sqrt[3]{2}$。左边是 $(x - \alpha y)(x^2 + \alpha xy + \alpha^2y^2)$，第二个因子至少为 $\frac34\alpha^2y^2 > y^2$。因此，具有 $y > 0$ 的解有
$$ \left\lvert\alpha - \frac xy\right\rvert < \frac{\lvert m\rvert}{y^3} . $$ {#eq:dsie-near-asymptote}
黎曼界并不排除这种情况。但令$\tau < 3$。一旦$y^{3 - \tau} \geq \lvert m\rvert$成立，分数$x/y$就是@eq:dsie-tau的一个解。因此，所有低于次数的指数都给出了关于方程（@exr:dsie-cubic）的定理。@fig:dsie-curve显示了曲线接近其渐近线时的情形。

::: figure fig:dsie-curve {fig=t8-dsie-curve width=0.85}
曲线$x^3 - 2y^3 = 1$及其渐近线$x = \sqrt[3]{2}\,y$，虚线表示。实心点为$(1, 0)$和$(-1, -1)$，它们在曲线上。空心点$(4, 3)$和$(5, 4)$接近该曲线，且在$x^3 - 2y^3$处有$10$和$-3$。
:::

## 泰尔的方法

兰兰的证明只取一个多项式在某个分数处的值。改用关于单个变量的更好的多项式也无济于事。如果$P \in \mathbb{Z}[x]$在$\alpha$处有$m$阶零点，则$f^m$整除$P$。因此$P(p/q)$大致等于$\lvert\alpha - p/q\rvert^m$，分母为$q^{\deg P}$和$\deg P \geq nm$，我们又回到了指数$n$。

泰尔取一个二元多项式$P(x, y)$和两个合适的分数$p_1/q_1$与$p_2/q_2$。证明分为@sec:dliu-hermite中的四个步骤。

1. 辅助函数。一个具有小整数系数的多项式$P(x, y) = P_0(x) - yP_1(x)$，使得$P(x, \alpha)$在$\alpha$处有高阶零点。
2. 在点$(p_1/q_1, p_2/q_2)$附近很小$(\alpha, \alpha)$。
3. 不是零，或在$x$中低阶导数在那里不为零。
4. *下界。* 非零分数若分母已知，则不会太小。

用于此类证明的多项式称为**辅助多项式**。Siegel引理证明了其存在性并给出了其系数的上界。优势来自第二个变量：在$x$中的次数约为$\frac n2m$而非$nm$，因为$P_0$和$P_1$共有两倍的系数。

@sec:dsie-siegel更细致地考察了西格尔引理。泰尔定理的证明并不需要它，那里有@lem:dgsc-siegel就足够了。

::: check chk:dsie-opening
1. 计算分数$\frac{29}{23}$的指数，结果保留两位小数$\sqrt[3]{2}$。
2. 设 $n = 9$。哪一个 $s$ 给出西格尔最小值？五个指数是什么？
3. $\tau > n$ 的刘维尔定理给出了 @eq:dsie-tau 的全部解。要得到这份解列表，需要哪个数？
:::
