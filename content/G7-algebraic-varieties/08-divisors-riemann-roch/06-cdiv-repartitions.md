---
title: 分部分
---

## 指定极点

我们想找出黎曼定理中缺失的项。我们提出一个关于函数极点的问题。在$C$的有限个点$p$处，我们指定函数的极部。是否存在$k(C)$中的函数，其极部恰好是这些，且没有其他极点？

在直线上，答案总是肯定的。在有限个点$a$处选定极部$\sum_{j \ge 1} c_{a,j}(t - a)^{-j}$，并在$\infty$处选一个没有常数项的多项式作为极部。所有这些表达式的和就是该函数（@fig:cdiv-repartition）。这就是部分分式分解。

::: figure fig:cdiv-repartition {fig=g7-cdiv-repartition width=0.95}
极点分别位于直线上的四个点$0$、$1$、$3$和$4$，且存在一个具有这些极点的函数。它是和$\frac{1}{t} - \frac{1}{t - 1} + \frac{1}{(t - 3)^2} - \frac{1}{t - 4}$。在正亏格的曲线上，这样的函数未必存在。
:::

在三次曲线上，答案可能是“否”。不存在在$O$处具有极部$1/w$且无其他极点的函数，其中$w = x/y$是局部参数。

::: definition def:cdiv-repartition (极部分解)
$C$上的一个**极部分解**是函数族$r = (r_p)_{p \in C}$（其中$r_p \in k(C)$），使得$r_p \in \mathcal{O}_{C,p}$对所有但有限多个$p$成立。所有极部分解的集合记为$\mathcal{R}$。对于一个除子$D$，令
$$ \mathcal{R}(D) = \{ r \in \mathcal{R} : \operatorname{ord}_p r_p \ge -n_p(D) \ \text{for all } p \in C \} . $$ {#eq:cdiv-repartition-space}
:::

::: lean def:cdiv-repartition
:::

我们逐点相加并相乘极部分解。函数$f \in k(C)$只有有限多个极点，所以常数族$r_p = f$是一个极部分解。由此$k(C) \subseteq \mathcal{R}$，且$\mathcal{R}$是$k(C)$上的向量空间。我们有$\mathcal{R}(D) \cap k(C) = L(D)$。

取$D = 0$。两个极部分解有相同的极部，当且仅当它们相差$\mathcal{R}(0)$中的元素。因此$r$的极部来自某个函数，当且仅当$r \in \mathcal{R}(0) + k(C)$。商空间$\mathcal{R}/(\mathcal{R}(0) + k(C))$衡量我们问题的答案离“是”有多远。

::: definition def:cdiv-index (特殊指数)
设$C$的亏格为$g$。除子$D$的**特殊指数**是$i(D) = l(D) - \deg D - 1 + g$。
:::

::: lean def:cdiv-index
:::

由黎曼定理$i(D) \ge 0$对所有$D$成立，且当$\deg D$很大时$i(D) = 0$。满足$i(D) > 0$的除子称为*特殊的*。

::: lemma lem:cdiv-index-step (两个除子) {lean="none: Mathlib has no finiteness of the quotients of repartitions, so the dimension formula for two divisors has no statement there"}
如果$D \le E$，那么
$$ \dim_k \frac{\mathcal{R}(E) + k(C)}{\mathcal{R}(D) + k(C)} = i(D) - i(E) . $$ {#eq:cdiv-index-step}
:::

::: proof
首先，$\dim_k \mathcal{R}(E)/\mathcal{R}(D) = \deg E - \deg D$。只有满足$n_p(D) < n_p(E)$的有限多个点有影响。在这样的点上，函数$t^{-j}$（其中$n_p(D) < j \le n_p(E)$）和一个局部参数$t$给出一组基。

从$\mathcal{R}(E)/\mathcal{R}(D)$到@eq:cdiv-index-step中商空间的映射是满射。它的核由形如$r = r' + f$的$r \in \mathcal{R}(E)$的类组成，其中$r' \in \mathcal{R}(D)$且$f \in k(C)$。于是$f = r - r'$属于$\mathcal{R}(E) \cap k(C) = L(E)$。所以核是$(\mathcal{R}(D) + L(E))/\mathcal{R}(D) \cong L(E)/L(D)$。所问的维数是
$$ (\deg E - \deg D) - (l(E) - l(D)) = i(D) - i(E) . $$
:::

::: proposition prop:cdiv-index (索引是一个维度）{lean="none: Mathlib 中没有 l(D 的有限性) and of the quotients of repartitions, so the index as a dimension has no statement there"}
对$C$上的每一个除子$D$
$$ \dim_k \mathcal{R}/(\mathcal{R}(D) + k(C)) = i(D) . $$ {#eq:cdiv-index}
:::

::: proof
选取$E \ge D$为足够高的次数，使得$i(E') = 0$对所有$E' \ge E$（@thm:cdiv-riemann）成立。由引理$\mathcal{R}(E') + k(C) = \mathcal{R}(E) + k(C)$可知，对所有$E' \ge E$成立。每一个划分都位于$\mathcal{R}(E')$中，对应某个$E' \ge E$。因此$\mathcal{R} = \mathcal{R}(E) + k(C)$。现在引理$D \le E$给出维度$i(D) - i(E) = i(D)$。
:::

对于$D = 0$我们有$i(0) = 1 - 0 - 1 + g = g$。*亏格是函数极部所受独立条件约束的数目。*在直线上没有这种条件。

::: example ex:cdiv-cubic-condition (三次曲线上的条件)
在$y^2 = x^3 - x$上有一个条件。不存在在$O$处具有极部$1/w$且无其他极点的函数。所以，在$O$处取值为$1/w$、其他地方取值为$0$的极部分解$r^O$张成空间$\mathcal{R}/(\mathcal{R}(0) + k(C))$。取点$p = (0, 0)$，其局部参数为$y$。函数$y/x = 1/w$在$O$处有$1$阶极点，在$p$处有$1$阶极点。在$p$附近它等于$(x^2 - 1)/y$，所以它的极部是$-1/y$。因此，在$O$处取极部$a/w$和在$p$处取极部$b/y$来自同一个函数，当且仅当$a + b = 0$。第8.8节解释了这个规则：$a$和$b$相差一个公因子，是某个微分的留数。
:::

## 极部分解上的线性形式

极部上的一个条件是在$\mathcal{R}$上的线性形式，它在$\mathcal{R}(D) + k(C)$上为$0$。设$\Omega(D)$是$k$-线性映射$\omega : \mathcal{R} \to k$组成的空间，这些映射在$\mathcal{R}(D) + k(C)$上为$\omega = 0$。由@prop:cdiv-index
$$ \dim_k \Omega(D) = i(D) . $$ {#eq:cdiv-omega-dimension}
如果$D \le E$，那么$\Omega(E) \subseteq \Omega(D)$。设$\Omega$为所有$\Omega(D)$的并集。属于$\Omega(D)$的形式与属于$\Omega(E)$的形式之和属于$\Omega(\min(D, E))$，其中在每一点取最小值。所以$\Omega$是$k$上的向量空间。对于$f \in k(C)$和$\omega \in \Omega$，我们令
$$ (f\omega)(r) = \omega(fr) . $$ {#eq:cdiv-omega-product}
如果$\omega \in \Omega(D)$且$f \ne 0$，那么$f\omega \in \Omega(D + \operatorname{div} f)$。因为取$r \in \mathcal{R}(D + \operatorname{div} f)$。于是$\operatorname{ord}_p(fr_p) \ge -n_p(D)$，所以$fr \in \mathcal{R}(D)$且$\omega(fr) = 0$。又$f \cdot k(C) = k(C)$。所以$\Omega$是$k(C)$上的向量空间。

::: example ex:cdiv-line-form (直线上的形式)
设$C = \mathbb{P}^1$且$u = 1/t$。对于极部分解$r$，存在$f \in k(t)$使得$r_a - f$在每个$a \ne \infty$处都是正则的。它在相差一个多项式时唯一。将$r_\infty - f = \sum_j c_ju^j$按$u$的幂展开并忽略高阶项，令$\omega(r) = c_1$。乘以$t = u^{-1}$中的多项式不改变$c_1$，所以$\omega$是良定义的。它在$k(t)$和$\mathcal{R}(-2[\infty])$上为$0$。但它不是$0$，因为在$\infty$处取值为$u$、其他地方为$0$的极部分解使$\omega(r) = 1$。所以$\omega \in \Omega(-2[\infty])$。
:::

::: proposition prop:cdiv-dual (一维情形）Lean中没有关于在某些R(D) + k(C)上消失的线性形式的空间，因此其在k(C)上的维数为零。) has no statement there"}
向量空间$\Omega$在$k(C)$上的维数是$1$。
:::

::: proof
*这个空间不是$0$。*对于次数为$-2$的除子$D$，我们有$l(D) = 0$和$i(D) = 0 + 2 - 1 + g = g + 1 \ge 1$。所以$\Omega(D) \ne 0$。

*维数不会更大。*假设$\omega_1, \omega_2 \in \Omega$在$k(C)$上线性无关。存在除子$D$使得$\omega_1, \omega_2 \in \Omega(D)$。令$q \in C$且$n \ge 1$。对于非零的$f \in L(nq)$，我们有$D + \operatorname{div} f \ge D - nq$，所以$f\omega_j \in \Omega(D - nq)$。映射
$$ L(nq) \times L(nq) \to \Omega(D - nq) , \qquad (f_1, f_2) \mapsto f_1\omega_1 + f_2\omega_2 $$ {#eq:cdiv-dual-map}
是单射。因此$2 \, l(nq) \le i(D - nq)$。左边使用黎曼定理。右边当$n > \deg D$时$l(D - nq) = 0$。所以对所有足够大的$n$
$$ 2(n + 1 - g) \le n - \deg D - 1 + g . $$ {#eq:cdiv-dual-count}
若$n$很大，这是错误的。
:::

## 典范类

::: lemma lem:cdiv-form-divisor (形式的最大除子) {lean="none: Mathlib has no divisors of the linear forms on repartitions, so the largest divisor of a form has no statement there"}
设$\omega \in \Omega$且$\omega \ne 0$。在满足$\omega \in \Omega(D)$的除子$D$中，存在一个最大的。我们称它为$\operatorname{div} \omega$。对于满足$f \ne 0$的$f \in k(C)$，我们有$\operatorname{div}(f\omega) = \operatorname{div} f + \operatorname{div} \omega$。
:::

::: proof
如果$\omega \in \Omega(D)$，那么$i(D) \ge 1$，所以$\deg D$有上界@thm:cdiv-riemann。选择使$\omega \in \Omega(D)$成立的$D$中度数最大的一个。设$\omega \in \Omega(E)$也成立，并令$M = \max(D, E)$为每一点的最大值。那么$\mathcal{R}(M) = \mathcal{R}(D) + \mathcal{R}(E)$，因为在每一点两个条件中有一个更弱。所以$\omega \in \Omega(M)$。由$D$的选取，$\deg M \le \deg D$。由于$M \ge D$，我们有$M = D$和$E \le D$。

我们上面看到$f\omega \in \Omega(\operatorname{div}\omega + \operatorname{div} f)$。所以$\operatorname{div}(f\omega) \ge \operatorname{div} f + \operatorname{div}\omega$。对$1/f$和形式$f\omega$应用同一不等式，得到另一个方向。
:::

::: definition def:cdiv-canonical (典范除子) {lean="none: Mathlib has no divisors of the linear forms on repartitions, so canonical divisors have no statement there"}
若除子$K = \operatorname{div}\omega$来自非零的$\omega \in \Omega$，则它是$C$的一个*典范除子*。由@prop:cdiv-dual和@lem:cdiv-form-divisor，典范除子恰好在$\operatorname{Cl}(C)$中构成一个类。这就是**曲线的典范类**。
:::

对于@ex:cdiv-line-form中的形式，我们有$\operatorname{div}\omega = -2[\infty]$。它至少是这个除子。它不能更大，因为在直线上若$\deg D \ge -1$，则$i(D) = l(D) - \deg D - 1 = 0$。所以在$\mathbb{P}^1$上，典范除子就是次数为$-2$的除子。

::: check chk:cdiv-repartitions
1. 在$\mathbb{P}^1$上找一个函数，它在$\infty$处有极部$t^2$，在$0$处有极部$3/t$，且没有其他极点。这样的函数有多少个？
2. 在@ex:cdiv-cubic-condition的三次曲线上，函数能否在$O$处具有极部$1/w^2$（相差$1/w$的倍数），并且没有其他极点？
3. 设$\omega \in \Omega(D)$和$\omega \in \Omega(E)$满足$\omega \ne 0$。为什么$i(\max(D, E)) \ge 1$？
:::
