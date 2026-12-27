---
title: 坦嫩鲍姆定理
---

可数的$\mathsf{PA}$非标准模型存在（@thm:pa-nonstandard-exists），而且每个模型都有一个宇宙为$\mathbb{N}$的副本。F2指出，这些模型都不可计算（@thm:pa-tennenbaum）。这就是**坦嫩鲍姆定理**，本节对加法证明它。证明把一个不可分离对编码进一个非标准元素。

设$p_x$是第$x$个素数，其中$p_0 = 2$。它的图可定义，且$\mathsf{PA}$证明下面用到的关于素数的事实：带余除法（@prop:pa-division），以及欧几里得引理：若素数整除一个乘积，则它整除其中一个因子。设$\varphi(x)$是一个公式，可能带参数。对$N$归纳，$\mathsf{PA}$证明存在某个$a$，使得对所有$x$都有$p_x \mid a \leftrightarrow (x < N \wedge \varphi(x))$。情形$N = 0$，取$a = 1$。归纳步骤中，当$\varphi(N)$不成立时保留$a$，当它成立时取$a \cdot p_N$：由欧几里得引理，$p_x \mid a \cdot p_N$当且仅当$p_x \mid a$或$x = N$。

::: theorem thm:ginc-tennenbaum (坦嫩鲍姆定理) {lean="none: the proof needs the coding of finite sets inside a nonstandard model, and it is long"}
设$\mathfrak{M}$是$\mathsf{PA}$的一个非标准模型，其宇宙为$\mathbb{N}$。则加法$+^{\mathfrak{M}}$是不可计算的。
:::

::: proof
设$A$和$B$是@thm:cenum-inseparable的递归不可分离集，分别由$\exists w \, \theta_A(x, w)$和$\exists w \, \theta_B(x, w)$定义，其中$\theta_A$和$\theta_B$有界。设$\delta(y)$是不带量词的有界公式
$$ \forall x < y \; \neg \bigl( \exists w < y \; \theta_A(x, w) \wedge \exists w < y \; \theta_B(x, w) \bigr) . $$
对每个$n$，句子$\delta(\bar{n})$成立，因为$A \cap B = \emptyset$，所以由@prop:pa-delta-zero-absolute得$\mathfrak{M} \models \delta(\bar{n})$。由溢出原理（@thm:pa-overspill），存在某个非标准$N$使$\mathfrak{M} \models \delta(N)$成立。取$a \in \mathfrak{M}$，使它对所有$x$都有$p_x \mid a \leftrightarrow (x < N \wedge \exists w < N \, \theta_A(x, w))$，并令$C = \{ n : \mathfrak{M} \models p_{\bar{n}} \mid a \}$。

$C$将$A$与$B$分开。设$n \in A$带有见证$w$。则$\mathfrak{M} \models \theta_A(\bar{n}, \bar{w})$，且$\bar{n}, \bar{w} < N$，因为$N$是非标准的，所以$n \in C$。设$n \in B$。同样地，$\mathfrak{M} \models \exists w < N \, \theta_B(\bar{n}, w)$，因此$\delta(N)$禁止了$\exists w < N \, \theta_A(\bar{n}, w)$，且$n \notin C$。所以$C$是不可判定的。

现在假设$+^{\mathfrak{M}}$可计算。数词可计算：$\bar{n}^{\mathfrak{M}}$是$n$个固定数$\bar{1}^{\mathfrak{M}}$的和。在$\mathfrak{M}$中做除法，得$a = q \cdot \bar{p}_n + r$，其中$r < \bar{p}_n$，且由@prop:pa-numerals，$r$是$\bar{0}, \dots, \overline{p_n - 1}$中的一个。这里$q \cdot \bar{p}_n$是$p_n$个$q$的和。因此，用$+^{\mathfrak{M}}$计算，寻找满足$a = q + \dots + q + \bar{j}$的$q \in \mathbb{N}$和$j < p_n$的过程会终止，而且$n \in C$恰好当$j = 0$成立。这判定了$C$，矛盾。
:::

@fig:ginc-tennenbaum画出证明。Tennenbaum 证明了 $\cdot^{\mathfrak{M}}$同样不可计算（@thm:pa-tennenbaum）[@tennenbaum1959]。第二个元素 $b$编码了 $x < N$与 $p_x \nmid a$。对于每一个 $n$，$a$和 $b$中恰好一个是乘积 $\bar{p}_n \cdot c$，并通过使用 $\cdot^{\mathfrak{M}}$可以判断是哪一个。额外的工作是到达数词 $\bar{p}_n$而无需 $+$[@kaye1991]。

::: figure fig:ginc-tennenbaum {fig=f5-ginc-tennenbaum width=1.0}
非标准模型：先是标准数，然后是成块的非标准数。溢出原理给出一个非标准$N$，在它之下$A$和$B$保持不相交，并且有一个元素$a$通过整除它的素数，编码了$N$以下的$A$。满足$p_n \mid a$的标准数$n$构成一个集合$C$，它包含$A$而不包含$B$。
:::

非标准模型的序是另一回事。它的序型是$\mathbb{N}$后接$\mathbb{Q}$个$\mathbb{Z}$（@thm:pa-order-type），而程序可以计算这种序型的一个序。所以一个模型可以有可计算的序，但绝不会有可计算的加法。在同构意义下，标准模型是程序能计算的唯一的$\mathsf{PA}$模型。

::: check chk:ginc-tennenbaum
1. 证明中何时使用了$N$是非标准的这一性质？
2. 为何当$+^{\mathfrak{M}}$可计算时，$\bar{n}^{\mathfrak{M}}$能从$n$计算得出？
3. 当$+^{\mathfrak{M}}$可计算时，后继函数$S^{\mathfrak{M}}$可计算吗？
:::
