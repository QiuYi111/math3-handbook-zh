---
title: 区间与圆
---

## 区间没有高阶上同调

我们现在计算两个有无穷多个点的空间的上同调。思路很老：把空间切成若干块，使上同调类在每块上消失，再把各块粘起来。

::: theorem thm:drvf-interval (区间的上同调) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设$J \subseteq \mathbb{R}$为非空区间，开、闭或半开均可，有界或无界均可，并设$A$为阿贝尔群。则$H^0(J, A) = A$，且对所有$i > 0$有$H^i(J, A) = 0$。
:::

::: proof
一个区间是连通的，因此其上的局部常数函数是常数函数，且$H^0(J, A) = A$。设$i > 0$。

*紧致区间。* 设$J = [s, t]$。若$s = t$，用@ex:drvf-one-point。设$s < t$和$\alpha \in H^i(J, A)$。由@prop:drvf-locally-zero，$J$有一个开集覆盖，在其上$\alpha$为$0$。设$\varepsilon$为该覆盖的勒贝格数，选取$s = t_0 < t_1 < \cdots < t_n = t$，步长小于$\varepsilon$。因此$\alpha$在每个$K_k = [t_{k-1}, t_k]$上为$0$。设$L_k = [t_0, t_k]$。我们用归纳法证明$\alpha|_{L_k} = 0$。当$k = 1$时成立，因为$L_1 = K_1$。闭集$L_k$和$K_{k+1}$覆盖$L_{k+1}$，并在点$t_k$相交。所以由@prop:drvf-mayer-vietoris-closed
$$ H^{i-1}(L_k, A) \oplus H^{i-1}(K_{k+1}, A) \to H^{i-1}(\{t_k\}, A) \to H^i(L_{k+1}, A) \to H^i(L_k, A) \oplus H^i(K_{k+1}, A) $$
是正合的。第一个映射是满射：对$i = 1$，它是$(x, y) \mapsto x - y$的$A \oplus A \to A$，而对$i > 1$，其目标是$0$。所以最后一个映射是单射。它把$\alpha|_{L_{k+1}}$映到$(\alpha|_{L_k}, \alpha|_{K_{k+1}}) = (0, 0)$。所以$\alpha|_{L_{k+1}} = 0$。@fig:drvf-interval显示了这一步。

*其他区间。* 把$J$写成区间$U_0 \subseteq U_1 \subseteq \cdots$的并，这些区间在$J$中开，且每个都被包含在一个紧区间$K_n \subseteq U_{n+1}$中，其中$U_n$。对$J = [0, 1)$，取$U_n = [0, 1 - \tfrac{1}{n+2})$及其闭包$K_n$。设$\underline{A} \to \mathcal{G}$是$J$上的松弛分解。映射$\mathcal{G}^m(U_{n+1}) \to \mathcal{G}^m(U_n)$是满射，且由层条件有$\mathcal{G}^m(J) = \lim \mathcal{G}^m(U_n)$。所以由@thm:drvf-milnor和@thm:drvf-flasque得到正合序列
$$ 0 \to R^1\lim H^{i-1}(U_n, A) \to H^i(J, A) \to \lim H^i(U_n, A) \to 0 . $$ {#eq:drvf-exhaustion}
对$m \geq 1$，映射$H^m(U_{n+1}, A) \to H^m(U_n, A)$经由$H^m(K_n, A) = 0$分解。所以塔$H^m(U_n, A)$的所有映射都是$0$，其$\lim$和$R^1\lim$都是$0$（@prop:drvf-mittag-leffler）。塔$H^0(U_n, A)$就是$A$，映射为恒等，所以其$R^1\lim$是$0$。因此对每个$i \geq 1$，@eq:drvf-exhaustion的两端都是$0$。
:::

::: figure fig:drvf-interval {fig=a10-drvf-interval width=0.95}
紧致区间上的类。它在每个短闭区间$K_k$上为$0$。已知该类在其上为$0$的区间$L_k$，每次增一块。两块在一个点相交，而该点上的常数可延拓为$L_k$。所以粘合没有阻碍。
:::

一般地，群$H^i(U_n, A)$的极限只是答案的一半，低一度的塔给出另一半。

## 圆

::: proposition prop:drvf-circle (圆的上同调) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设$A$是一个阿贝尔群。则$H^0(S^1, A) \cong A$、$H^1(S^1, A) \cong A$和$H^i(S^1, A) = 0$对$i \geq 2$成立。
:::

::: proof
圆是两条闭弧$Z_1$和$Z_2$的并，它们在两点$p$和$q$相交，如图@fig:drvf-circle所示。每条弧同胚于$[0, 1]$，所以由@thm:drvf-interval，对$i > 0$有$H^i(Z_k, A) = 0$。空间$\{p, q\}$是离散的，所以$H^0(\{p, q\}, A) = A \oplus A$，更高次的群为$0$。由@prop:drvf-mayer-vietoris-closed，序列
$$ 0 \to H^0(S^1, A) \to A \oplus A \xrightarrow{(x, y) \mapsto (x - y,\, x - y)} A \oplus A \xrightarrow{\ \delta\ } H^1(S^1, A) \to 0 $$
是正合的，且对$i \geq 2$有$H^i(S^1, A) = 0$。中间映射的核是对角线，是$A$的一个副本。它的像也是对角线，而$(u, v) \mapsto v - u$诱导从余核到$A$的同构。
:::

::: figure fig:drvf-circle {fig=a10-drvf-circle width=0.95}
两条闭弧有两个公共点。在$Z_1$上的常数$x$和在$Z_2$上的常数$y$在$p$和$q$处有相同的差$x - y$。所以$p$和$q$处的值对$(u, v)$满足$u \neq v$时，不是常数之差，而$v - u$是它在$H^1(S^1, A)$中的类。
:::

这与@ex:drvf-finite-circle中的计算相同：弧上的点是$c$和$d$，公共点是$a$和$b$。它也解释了对数。$\delta(z)$在单位圆上的限制，是$z$在$S^1$上存在连续对数的障碍。限制把去掉$0$的平面的指数序列映到$S^1$的指数序列，且在常数$2\pi i\mathbb{Z}$上是恒等。所以限制后的类是函数$z$在$S^1$上的$\delta$。@sec:drvf-sheaf的论证只用到$S^1$的点，所以这个类不是$0$。在每条弧$Z_k$上，障碍群是$0$，所以$z$在该弧上有连续对数。这两个对数在$p$处和$q$处相差$2\pi i$的两个倍数，而这两个倍数不可能相等。

一个区间是收缩的，而且可以证明更进一步的内容：同伦映射在$H^i(-, A)$上诱导相同的映射。对于良空间，$H^i(X, A)$是代数拓扑中的奇异上同调。我们不使用这些事实。第10章将回到由许多集合构成的覆盖，以及连续映射的层上同调。

::: check chk:drvf-circle
1. 在证明@thm:drvf-interval时，哪里用到了$[s, t]$是紧致的？
2. 将$S^1$表示为两个开弧的并集，并利用@thm:drvf-mayer-vietoris求出$H^1(S^1, A)$。
3. 设$X$是由三条有公共端点的线段组成的并集。求$H^i(X, A)$。
:::
