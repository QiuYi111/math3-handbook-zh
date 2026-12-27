---
title: 所有维数与所有素点
---

@thm:dsub-three的证明使用了一个体及其对偶体。对于$n \geq 4$，Schmidt 使用了马勒从外积构造出的体。

## 合成体

设$1 \leq p \leq n - 1$和$N = \binom np$。对指标集$I = \{i_1 < \dots < i_p\}$，外积$L_I = L_{i_1}\wedge\dots\wedge L_{i_p}$是$\Lambda^p\mathbb{R}^n = \mathbb{R}^N$上的线性形式。其系数是$M$的$p \times p$阶余子式，且这$N$个形式$L_I$线性无关。$\Pi_c(Q)$的*$p$阶合成体*是体$\lvert L_I(X)\rvert \leq Q^{c_I}$，满足$c_I = \sum_{i\in I}c_i$。所有$c_I$之和为$\binom{n-1}{p-1}\sum c_i = 0$，所以这是格$\Lambda^p\mathbb{Z}^n$的同类体。

马勒关于合成体的定理[@schmidt1980]把它的极小值$\nu_1 \leq \dots \leq \nu_N$与$\Pi_c(Q)$的极小值作比较。将$N$个乘积$\lambda_{i_1}\cdots\lambda_{i_p}$按递增顺序排成$\pi_1 \leq \dots \leq \pi_N$。则对所有$j$有$c\,\pi_j \leq \nu_j \leq C\pi_j$，其中$c, C > 0$只依赖于$n$。若$v_1, \dots, v_n$达到$\Pi_c(Q)$的极小值，则$v_I = v_{i_1}\wedge\dots\wedge v_{i_p}$的范数至多为$p!\,\lambda_{i_1}\cdots\lambda_{i_p}$。

## 新的一步

设$x \neq 0$为整点，满足$\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$，并设$q_0 \geq 1$为不超过$Q^{-\delta}$的极小值的个数。由@eq:dsub-product，$\lambda_n/\lambda_{q_0}$至少是常数倍的$Q^{n\delta/(n-1)}$。它是至多$n - 1$个比值$\lambda_{j+1}/\lambda_j$（其中$j \geq q_0$）的乘积。因此对某个$q \geq q_0$有$\lambda_{q+1}/\lambda_q \geq c'Q^{\delta/(n-1)}$。由于$\lambda_{q+1} > Q^{-\delta}$，点$x$位于$v_1, \dots, v_q$的张成$S_q$中。

取 $p = n - q$。最大的乘积 $\pi_N$是 $\lambda_{q+1}\cdots\lambda_n$，下一个乘积是 $\pi_{N-1} = \lambda_q\lambda_{q+2}\cdots\lambda_n$。因此 $\nu_{N-1}/\nu_N$至多是常数倍的 $Q^{-\delta/(n-1)}$。现在的差距在于最后两个极小值之间，如 @thm:dsub-penultimate所示。当 $Q$足够大时，$N - 1$个乘积 $v_I$中具有 $I \neq \{q+1, \dots, n\}$的那些乘积的范数小于 $\nu_N$。因此它们张成前 $N - 1$个极小值所确定的超平面，即超平面 $X\wedge v_1\wedge\dots\wedge v_q = 0$，它决定了 $S_q$。

还剩两点，它们属于证明的工作[@schmidt1980，第VI章；@bombierigubler2006，第7章]。第一，@thm:dsub-penultimate需要$\nu_{N-1} \leq Q^{-\delta'}$，而不只是一个小比值。在@thm:dsub-three的证明中情况2那样，用Davenport引理改变指数，就得到这一点。第二，我们对@thm:dsub-penultimate的证明只假设了线性无关，所以它也适用于形式$L_I$，且子空间$S_q$只有有限多个。有了这两点，这些文献便对所有$n$证明了@thm:dsub-parametric，从而证明了@thm:dsub-subspace。

## 有限个素点

设$K$为数域，其@sec:drot-places的绝对值为$\lvert\cdot\rvert_v$，并归一化使乘积公式成立。设$S$为$K$的有限素点集，包含所有无穷素点；设$\mathcal{O}_S$为满足对所有$v \notin S$都有$\lvert x\rvert_v \leq 1$的$x \in K$所成的环。点$x \in K^n$（$x \neq 0$）的高为$H(x) = \prod_v\max_i\lvert x_i\rvert_v$，即对所有素点取乘积。对$\mathbb{Z}^n$的本原点，它等于$\lvert x\rvert$。

::: theorem thm:dsub-p-adic (多素点子空间定理) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
设 $n \geq 2$，对每个 $v \in S$，令 $L_{1v}, \dots, L_{nv}$为定义在 $n$个变量上的线性形式，其系数属于 $K_v$且在 $K$上代数。设 $\delta > 0$。则点 $x \in \mathcal{O}_S^n$、$x \neq 0$，
$$ \prod_{v\in S}\prod_{i=1}^n\lvert L_{iv}(x)\rvert_v < H(x)^{-\delta} $$ {#eq:dsub-p-adic}
1）位于$K^n$的有限多个真子空间的并中，
:::

这就是**p进子空间定理**，由Schlickewei于1977年证明[@schlickewei1977]。我们不证明它[@bombierigubler2006，第7章；@evertsegyory2015，第3章]。当$K = \mathbb{Q}$且$S = \{\infty\}$时，有$\mathcal{O}_S = \mathbb{Z}$；又因为$H(x) \leq \lvert x\rvert$，该定理包含@thm:dsub-subspace。@sec:dsub-uses用到$K = \mathbb{Q}$的情形，第10章则用一般情形处理单位方程。

当$n = 2$时，这些子空间是罗思不等式解所在直线的相应平面。截至2026年12月25日，据我们所知的同行评审文献，对任何次数至少为$3$的代数数，都没有已知的可计算上界能对每个$\varepsilon > 0$（@rem:drot-ineffective）成立。因此一般而言，没有已知方法能计算出一个包含所有解的有限子空间集。2026年12月11日的一篇未经同行评审的预印本[@openai2026al]声称，给出了维塔截断高度猜想在数域上的有效形式。在射影空间中，对超平面的维塔猜想具有子空间定理的形式；这句话是我们的评论，并非摘要中的陈述。本书没有任何结果依赖它。

::: check chk:dsub-general
1. 取$n = 4$和$p = 2$，列出六个集合$I$及指数$c_I$，并验证它们之和为$0$。
2. 为什么超平面$X\wedge v_1\wedge\dots\wedge v_q = 0$对每个$I \neq \{q+1, \dots, n\}$都包含$v_I$？
3. 取$K = \mathbb{Q}$和$S = \{\infty, 2\}$，计算$x = (4, 6) \in \mathbb{Z}[\frac12]^2$的$H(x)$。
:::
