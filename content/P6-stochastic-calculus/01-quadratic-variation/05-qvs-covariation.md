---
title: 协变差
---

两个过程可能同向运动，也可能反向运动。它们增量乘积之和衡量了这种关系，正如平方和衡量一个过程的运动一样。由于$xy = \frac14 \big((x + y)^2 - (x - y)^2\big)$，$M + N$和$M - N$的括号给出了相应的极限。

::: definition def:qvs-covariation (协变差)
设$M$和$N$是连续局部鞅。它们的**二次协变差**是这样定义的一个过程：
$$ \langle M, N \rangle = \tfrac14 \big( \langle M + N \rangle - \langle M - N \rangle \big) . $$ {#eq:qvs-polarization}
:::

::: proposition prop:qvs-covariation-properties (协变差的性质)
设$M$和$N$为连续局部鞅。

1. $\langle M, N \rangle$是唯一的连续适应过程，它具有有限变差，在时间$0$处取值为$0$，并且使得$MN - \langle M, N \rangle$是连续局部鞅。若$M$和$N$是有界鞅，则$MN - \langle M, N \rangle$是鞅。
2. 对每个$t$以及$[0, t]$的划分$\pi_n$，当网格趋于$0$时，沿$\pi_n$的和$\sum_k (M_{t_k \wedge s} - M_{t_{k-1} \wedge s})(N_{t_k \wedge s} - N_{t_{k-1} \wedge s})$依概率趋于$\langle M, N \rangle_s$，并且这种收敛对$s \le t$是一致的。
3. 对固定的$N$，$\langle M, M \rangle = \langle M \rangle$、$\langle M, N \rangle = \langle N, M \rangle$和$\langle M, N \rangle$关于$M$是线性的。
:::

::: proof
由极化，$MN - \langle M, N \rangle = \frac14 \big( (M + N)^2 - \langle M + N \rangle \big) - \frac14 \big( (M - N)^2 - \langle M - N \rangle \big)$，它是连续局部鞅的差；在有界的情形下，它是鞅的差（@thm:qvs-bracket）。两个递增过程的差具有有限变差。若$A$是具有第1部分性质的第二个过程，则$A - \langle M, N \rangle$是起始于$0$、具有有限变差的连续局部鞅，因此由@thm:qvs-fv-constant知它是$0$。第2部分由增量的同一恒等式以及@eq:qvs-bracket-limit对$M + N$和$M - N$成立推出。对第3部分，对称性由@eq:qvs-polarization和$\langle M, M \rangle = \frac14 \langle 2M \rangle = \langle M \rangle$经@exr:qvs-scaling得出，线性性由第2部分得出，因为第2部分中的和关于$M$是线性的，且依概率的极限也是线性的（@exr:qvs-polarization）。
:::

所以$\langle M + N \rangle = \langle M \rangle + 2 \langle M, N \rangle + \langle N \rangle$，而括号的行为像平方。协变是有有限变差的过程，因此在每条$[0, t]$路径上，它都如@sec:qvs-finite-variation那样定义一个有符号测度$d\langle M, N \rangle$。我们用$\lvert d\langle M, N \rangle \rvert$表示测度$dV$关于其变差过程$V$的测度。下一个不等式用两个括号给出它的上界，正如柯西-施瓦茨不等式给出内积的上界。

::: theorem thm:qvs-kunita-watanabe (Kunita-Watanabe 不等式)
设$M$和$N$为连续局部鞅，设$H$和$K$为样本路径是博雷尔函数的过程。则几乎必然地，对所有$t \le \infty$，
$$ \int_0^t \lvert H_s K_s \rvert \, \lvert d\langle M, N \rangle_s \rvert \le \Big( \int_0^t H_s^2 \, d\langle M \rangle_s \Big)^{1/2} \Big( \int_0^t K_s^2 \, d\langle N \rangle_s \Big)^{1/2} . $$ {#eq:qvs-kunita-watanabe}
:::

这是**Kunita-Watanabe不等式**。

::: proof
对过程$X$，记$X_{s, t} = X_t - X_s$。*区间。* 对每个有理数$r$，$\langle M + rN \rangle = \langle M \rangle + 2r \langle M, N \rangle + r^2 \langle N \rangle$是递增的。因此，除一个零测集外，对所有有理数$r$和所有有理数$s < t$，
$$ \langle M \rangle_{s, t} + 2r \langle M, N \rangle_{s, t} + r^2 \langle N \rangle_{s, t} \ge 0 . $$
由$r$的连续性，这对所有实数$r$成立，所以这个关于$r$的二次式的判别式不大于零：$\lvert \langle M, N \rangle_{s, t} \rvert \le (\langle M \rangle_{s, t})^{1/2} (\langle N \rangle_{s, t})^{1/2}$。由$s$和$t$的连续性，这对所有实数$s < t$成立。固定零测集之外的$\omega$，并令$\mu = \lvert d\langle M, N \rangle \rvert$、$\alpha = d\langle M \rangle$和$\beta = d\langle N \rangle$。对划分$s = u_0 < \cdots < u_m = t$，关于求和的柯西-施瓦茨不等式给出
$$ \sum_i \lvert \langle M, N \rangle_{u_{i-1}, u_i} \rvert \le \sum_i \alpha((u_{i-1}, u_i])^{1/2} \beta((u_{i-1}, u_i])^{1/2} \le \alpha((s, t])^{1/2} \beta((s, t])^{1/2} . $$
对划分取上确界得到$\mu((s, t])$，因此对每个区间$I = (s, t]$有$\mu(I) \le \alpha(I)^{1/2} \beta(I)^{1/2}$。

*Borel 集。* 对$\lambda > 0$，这给出$\mu(I) \le \rho(I)$，其中$\rho = \frac12 (\lambda \alpha + \lambda^{-1} \beta)$，因为$\sqrt{ab} \le \frac12 (\lambda a + \lambda^{-1} b)$。两边都是可加的，所以对每个有限不相交区间的并集$A$，有$\mu(A) \le \rho(A)$。测度$\rho$是连续递增函数$\frac12 (\lambda \langle M \rangle + \lambda^{-1} \langle N \rangle)$的勒贝格-斯蒂尔杰斯测度，它在有界区间上是有限的。因此，由@thm:omeas-extension的第3部分，$\rho$是它在有限不相交区间并集代数$(a, b]$上的限制的扩充，而$\rho(E)$是由这个限制构造的外测度@eq:omeas-induced-outer。因此，对博雷尔集$E \subseteq (0, \infty)$和$\varepsilon > 0$，存在这样的并集$A_1, A_2, \ldots$覆盖$E$，且$\sum_j \rho(A_j) \le \rho(E) + \varepsilon$。于是$\mu(E) \le \sum_j \mu(A_j) \le \rho(E) + \varepsilon$，所以对每个$\lambda > 0$，有$\mu(E) \le \frac12 (\lambda \alpha(E) + \lambda^{-1} \beta(E))$。对$\lambda$取最小值得到$\mu(E) \le \alpha(E)^{1/2} \beta(E)^{1/2}$；当$\alpha(E) = 0$或$\beta(E) = 0$时，令$\lambda \to \infty$或$\lambda \to 0$。

*函数。* 设$h = \sum_i c_i \mathbf{1}_{E_i}$和$k = \sum_i d_i \mathbf{1}_{E_i}$，其中博雷尔集$E_i \subseteq (0, t]$和$c_i, d_i \ge 0$互不相交。由集合上的界和柯西-施瓦茨不等式，
$$ \int hk \, d\mu = \sum_i c_i d_i \, \mu(E_i) \le \sum_i c_i \alpha(E_i)^{1/2} \, d_i \beta(E_i)^{1/2} \le \Big( \int h^2 \, d\alpha \Big)^{1/2} \Big( \int k^2 \, d\beta \Big)^{1/2} . $$
两个简单函数总可以写成同一族互不相交集合上的形式。在$(0, t]$上取简单函数$0 \le h_n \uparrow \lvert H(\omega) \rvert$和$0 \le k_n \uparrow \lvert K(\omega) \rvert$。由单调收敛定理，三个积分收敛，这证明了当$t$有限时@eq:qvs-kunita-watanabe成立；点$0$对这三个测度的测度都是$0$。令$t \to \infty$当$t = \infty$。
:::

取$H = K = 1$时，不等式说明$\langle M, N \rangle$在$[0, t]$上的变差至多是$(\langle M \rangle_t \langle N \rangle_t)^{1/2}$。

::: example ex:qvs-correlated (相关布朗运动)
设$B^1$和$B^2$为滤子下的独立布朗运动：$(B^1, B^2)$是$\mathbb{R}^2$中的布朗运动，且$(B^1_t - B^1_s, B^2_t - B^2_s)$与$\mathcal{F}_s$在$s < t$上相互独立。则$\langle B^1, B^2 \rangle = 0$（@exr:qvs-independent）。对于$-1 \le \rho \le 1$，过程$W = \rho B^1 + \sqrt{1 - \rho^2} \, B^2$具有独立的高斯增量，其方差为$(\rho^2 + 1 - \rho^2)(t - s) = t - s$，因此它是布朗运动，且由线性性质可得
$$ \langle W, B^1 \rangle_t = \rho \langle B^1 \rangle_t + \sqrt{1 - \rho^2} \, \langle B^2, B^1 \rangle_t = \rho t . $$
所以两个布朗运动的协变可以是任何$\rho t$而$\lvert \rho \rvert \le 1$，取$H = K = 1$的 Kunita-Watanabe 不等式说明$\lvert \rho \rvert t \le t$。@exr:qvs-correlated要求给出细节。
:::

@fig:qvs-covariation展示了情况$\rho = 0.6$。

::: figure fig:qvs-covariation {fig=p6-qvs-covariation width=0.95 panels=2}
(a) $[0, 1]$上的两条布朗路径$B^1$和$W = 0.6 B^1 + 0.8 B^2$，它们倾向于一起变化。(b) 沿分成$1000$等份的划分，它们增量的乘积之和，作为$s$的函数，以及协变$0.6 s$（虚线）。
:::

::: check chk:qvs-covariation
1. 求布朗运动$B$的$\langle B, 3B + 2 \rangle_t$。
2. 如果$\langle M \rangle_1 = 4$和$\langle N \rangle_1 = 9$成立，$\lvert \langle M, N \rangle_1 \rvert$最大可以是多少？
:::
