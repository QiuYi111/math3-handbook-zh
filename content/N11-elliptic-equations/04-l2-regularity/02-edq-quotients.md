---
title: 差商
---

## 移位副本

设$e_k$为轴$k$的单位向量，设$h \ne 0$为一个实数。函数$u$在方向$k$上以步长$h$的差商是
$$ D_k^h u(x) = \frac{u(x + h e_k) - u(x)}{h} . $$ {#eq:edq-quotient}
它在两个点都位于$u$的定义域内时有定义。函数$u$不需要导数。我们用$u^h(x) = u(x + h e_k)$表示平移后的函数。

::: lemma lem:edq-rules (差商的规则)
1. $D_k^h (uv) = u^h \, D_k^h v + v \, D_k^h u$.
2. 如果$u$具有弱导数$\partial_i u$，则$\partial_i (D_k^h u) = D_k^h (\partial_i u)$，其中商式有定义。
3. 设$1 \le p \le \infty$、$u \in L^p(U)$和$v \in L^{p'}(U)$，并设$v = 0$在紧集$K \subset U$之外，且$0 < |h| < \operatorname{dist}(K, \partial U)$。将$v$按$0$延拓。则
$$ \int_U u \, D_k^h v \, dx = -\int_U v \, D_k^{-h} u \, dx . $$ {#eq:edq-parts}
:::

::: proof
第一部分：我们有$u^h v^h - uv = u^h (v^h - v) + v (u^h - u)$。除以$h$。

*第二部分.* 函数的平移会使它的弱导数发生平移。

*第三部分.* 将$x \to x - h e_k$代入$u(x) \, v(x + h e_k)$的积分中。然后
$$ \int \frac{u(x) \, v(x + h e_k) - u(x) \, v(x)}{h} \, dx = \int v(x) \, \frac{u(x - h e_k) - u(x)}{h} \, dx = -\int v \, D_k^{-h} u \, dx . $$
在第一个积分中，只要$x$和$x + h e_k$都不在$K$中，就有$v$和$v^h$为$0$，此时两个点都在$U$中。
:::

规则3是差商的分部积分法则。规则1与乘积法则仅相差一个平移。

## 弱导数的检验

::: proposition prop:edq-quotients (差商与弱导数)
1. 设$1 \le p < \infty$和$u \in W^{1,p}(U)$。设$V \subset U$是开集，且$h \ne 0$，使得对每个$x \in V$，从$x$到$x + h e_k$的线段在$U$中。则
$$ \lVert D_k^h u \rVert_{L^p(V)} \le \lVert \partial_k u \rVert_{L^p(U)} . $$ {#eq:edq-easy}
2. 设$1 < p < \infty$和$u \in L^p(U)$。假设存在常数$K$，使得对每个开集$V \Subset U$及所有足够小的$|h| > 0$，都有$\lVert D_k^h u \rVert_{L^p(V)} \le K$。则$u$具有弱导数$\partial_k u \in L^p(U)$，且$\lVert \partial_k u \rVert_{L^p(U)} \le K$。
:::

::: proof
*第一部分.* 对固定的$h$，两边在$u \in W^{1,p}(U)$上都是连续的。因此，根据梅耶-塞林定理（@thm:esb-meyers-serrin），我们可以假设$u \in C^\infty(U)$。对于$x \in V$
$$ D_k^h u(x) = \int_0^1 \partial_k u(x + t h e_k) \, dt , \qquad |D_k^h u(x)|^p \le \int_0^1 |\partial_k u(x + t h e_k)|^p \, dt $$
由霍尔德不等式。对$V$积分，并交换积分次序。对每个$t$，在$V$上的积分至多为$\lVert \partial_k u \rVert_{L^p(U)}^p$。

*第二部分。* 设$\varphi \in C_c^\infty(U)$，且设$V \Subset U$为包含$\varphi$的支集的开集。当$h \to 0$时，函数$D_k^{-h} \varphi$一致收敛到$\partial_k \varphi$，并且在$U$的一个紧子集外为零。因此由@eq:edq-parts
$$ \Big| \int_U u \, \partial_k \varphi \, dx \Big| = \lim_{h \to 0} \Big| \int_U u \, D_k^{-h} \varphi \, dx \Big| = \lim_{h \to 0} \Big| \int_V \varphi \, D_k^h u \, dx \Big| \le K \lVert \varphi \rVert_{L^{p'}(U)} . $$
由于$p' < \infty$，函数$\varphi$在$L^{p'}(U)$中是稠密的。因此，$\varphi \mapsto -\int_U u \, \partial_k \varphi \, dx$可扩展为在$L^{p'}(U)$上的有界线性泛函，其范数至多为$K$。由@thm:refl-lp-dual可知，它在$\varphi \mapsto \int_U g \varphi \, dx$上等于$g \in L^p(U)$与$\lVert g \rVert_{L^p(U)} \le K$。这说明$g = \partial_k u$。
:::

这个命题的正则性证明采用**差商法**：用解的差商去检验方程，得到不含$h$的界，然后利用第2部分。

::: example ex:edq-step (一个角落和一个台阶)
在$U = (-1, 1)$上，设$u(x) = |x|$，且当$x > 0$时$s(x) = 1$，当$x < 0$时$s(x) = 0$。当$h > 0$很小时，商$D^h u$在区间$(-h, 0)$上从$-1$变到$1$，因此以$1$为界。它在每个$L^p$中收敛到弱导数$\operatorname{sign} x$，其中$p < \infty$。商$D^h s$在$(-h, 0)$上为$\frac1h$，在别处为$0$（@fig:edq-quotient）。所以
$$ \lVert D^h s \rVert_{L^p} = h^{1/p - 1} . $$
对$p > 1$，它无界，事实上$s \notin W^{1,p}$。对$p = 1$，它等于$1$，对所有$h$成立。但$s$在$L^1$中没有弱导数。所以第2部分对$p = 1$不成立。在证明中，$L^\infty$上的有界泛函不一定是$L^1$中的函数。
:::

::: figure fig:edq-quotient {fig=n11-edq-quotient width=0.95}
步长为$h = 0.4$、$0.2$、$0.1$时的差商。（a）对$|x|$，它们一直介于$-1$和$1$之间，并收敛到符号函数。（b）对阶跃函数，它们是高为$\frac1h$、宽为$h$的矩形。面积始终为$1$。
:::

对$p = \infty$，第2部分成立：若一个函数在所有方向上的差商都有界，则它在$U$中的每个球上几乎处处等于一个利普希茨函数，此时@prop:esb-lipschitz适用。

::: pitfall pit:edq-one-sequence (依赖于集合的界)
在第二部分中，常数$K$不得依赖于$V$。如果界依赖于$V$，则对每个$V \Subset U$都有$\partial_k u \in L^p(V)$，而无法得知关于$\partial U$附近的行为。函数$\log x$在$(0, 1)$上的例子具有$p = 2$：其差商在每个区间$(\delta, 1 - \delta)$上是有界的。
:::

::: check chk:edq-quotients
1. 计算 $D^h u$ 在 $u(x) = x^2$ 上关于 $\mathbb{R}$ 的值，及其极限。
2. 在第一部分中，设$U$为半空间$\{ x_n > 0 \}$和$k < n$。哪些集合$V$是被允许的？
3. 部分2的证明在哪里用到了$p > 1$？
4. 兰兰和本仅对$h = 1, \frac12, \frac14, \dots$使用$u \in L^2(\mathbb{R}^n)$和$\lVert D_k^{h} u \rVert \le 5$。$\partial_k u \in L^2$吗？
:::
