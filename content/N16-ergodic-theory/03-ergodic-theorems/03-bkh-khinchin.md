---
title: 大的回归
---

第二章表明，正测度集合$A$对许多$n$都与$T^{-n}A$以正测度相交（@thm:prc-difference）。$\mu(A \cap T^{-n}A)$能有多大？若$A$与$T^{-n}A$独立，其测度为$\mu(A)^2$。辛钦定理指出，这个值可达到，误差至多$\varepsilon$，且间隔有界。

::: theorem thm:bkh-khinchin (辛钦的回归定理)
设$(X, \mathcal{B}, \mu, T)$为一个系统，$A \in \mathcal{B}$，$\varepsilon > 0$。满足下式的$n \ge 1$之集：
$$ \mu(A \cap T^{-n}A) > \mu(A)^2 - \varepsilon $$ {#eq:bkh-khinchin}
是拟稠密的。
:::

::: proof
设$f = 1_A$，$U = U_T$。则$\langle U^n f, f \rangle = \int 1_A(T^n x) \, 1_A(x) \, d\mu = \mu(A \cap T^{-n}A)$。对$M, N \ge 1$，令$B_{M,N} = \frac1N \sum_{n=M}^{M+N-1} U^n f$。由@eq:bkh-uniform及柯西–施瓦茨不等式，
$$ \Big\lvert \frac1N \sum_{n=M}^{M+N-1} \mu(A \cap T^{-n}A) - \langle Pf, f \rangle \Big\rvert = \lvert \langle B_{M,N} - Pf, f \rangle \rvert \le \lVert A_N f - Pf \rVert_2 . $$
由@thm:bkh-von-neumann可知，可固定$N$，使得右边小于$\varepsilon$。相同的$N$适用于所有$M$。

数$\langle Pf, f \rangle$等于$\lVert Pf \rVert_2^2$。常数函数$1$不变，所以$\langle Pf, 1 \rangle = \langle f, P1 \rangle = \langle f, 1 \rangle = \mu(A)$。由柯西–施瓦茨不等式得$\mu(A)^2 = \langle Pf, 1 \rangle^2 \le \lVert Pf \rVert_2^2$。

对于每一个$M \ge 1$，具有$M \le n < M + N$的数$\mu(A \cap T^{-n}A)$的平均值大于$\mu(A)^2 - \varepsilon$。其中至少有一个成立，因此每连续$N$个正整数中包含一个$n$，其具有@eq:bkh-khinchin。
:::

不能去掉$\varepsilon$而保留严格不等式。在$(\frac12, \frac12)$的伯努利移位中令$A = [1]$。则$A$与$\sigma^{-n}A$独立，且对每个$n \ge 1$有$\mu(A \cap \sigma^{-n}A) = \mu(A)^2$。

::: example ex:bkh-golden (黄金旋转)
设$\alpha = \frac{\sqrt5 - 1}{2}$，圆上$A = [0, 0.3)$。记$\lVert t \rVert_{\mathbb{Z}}$为$t$到最近整数的距离。弧$R_\alpha^{-n}A$是$A$被$\lVert n\alpha \rVert_{\mathbb{Z}}$向一侧移动所得，所以
$$ m(A \cap R_\alpha^{-n}A) = \max \big( 0, \ 0.3 - \lVert n\alpha \rVert_{\mathbb{Z}} \big) . $$
对$\varepsilon = 0.01$，条件@eq:bkh-khinchin即$\lVert n\alpha \rVert_{\mathbb{Z}} < 0.22$，它在$n = 3, 5, 8, 10, 11, 13, 16, 18, 21, 23, 24, \dots$时成立。$\alpha$的倍数均匀布满圆，因此这些$n$所占比例为$0.44$。到$n = 10^6$为止，最大间隔为$3$。@fig:bkh-khinchin表明许多其他回归为空，且平均值为$\mu(A)^2 = 0.09$。
:::

::: figure fig:bkh-khinchin {fig=n16-bkh-khinchin width=0.95}
黄金旋转下$A \cap R_\alpha^{-n}A$的测度，$A = [0, 0.3)$，$1 \le n \le 60$。$0.08$上方的条形已着色。直线位于$\mu(A)^2 = 0.09$处。
:::

证明显示了更多内容：$\mu(A \cap T^{-n}A)$的平均值趋近于$\lVert \mathbb{E}[1_A \mid \mathcal{I}] \rVert_2^2$。在遍历系统中，这个数值是$\mu(A)^2$。如果$T$是恒等映射，则其值为$\mu(A)$。第11章提出了相同问题，针对三个或更多集合$A, T^{-n}A, T^{-2n}A, \dots$，此时平均遍历定理仅是第一步。

::: check chk:bkh-khinchin
1. 设$T$把$[0, 1)$的两半按$x \mapsto x + \frac12 \bmod 1$互换，并设$A = [0, \frac12)$。当$\varepsilon = \frac18$时，哪些$n$使@eq:bkh-khinchin成立？$\mu(A \cap T^{-n}A)$的平均值是多少？
2. 为什么仅凭$A_N f \to Pf$不足以构成证明？
:::
