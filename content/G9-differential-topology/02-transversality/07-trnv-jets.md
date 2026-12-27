---
title: 射流
---

函数的临界点是关于其导数的一个条件。为了让导数处于一般位置，我们把导数收集到一个流形中，并构造一个映入该流形的映射，使它横截。

## 一维情形的一幅图

设$f \colon \mathbb{R} \to \mathbb{R}$是光滑的。它的一阶射流是空间$\mathbb{R}^3$中的曲线$x \mapsto (x, f(x), f'(x))$，坐标为$x$、$y$、$p$。当这条曲线经过平面$p = 0$时，函数在该处有临界点。速度为$(1, f'(x), f''(x))$。因此，曲线在临界点处与平面横截，当且仅当$f''(x) \neq 0$。对于$f(x) = x^3$，曲线$(x, x^3, 3x^2)$与平面相切。对于$x^3 - \varepsilon x$，若$\varepsilon > 0$，则曲线与平面相交两次；若$\varepsilon < 0$，则不相交。

并非每条曲线$(x, y(x), p(x))$都是1-喷流：它必须满足$p = y'$。如果我们把曲线$x^3$用@thm:trnv-homotopy推动，它会变为横截的，但不再一定是某个函数的1-喷流。我们必须推动函数，而不是曲线。

## 喷流流形

::: definition def:trnv-jet (喷流) {lean="none: a definition of this chapter; Mathlib has no manifold of jets"}
设$f$和$g$是$x \in M$的邻域上到$N$的光滑映射。如果$f(x) = g(x)$，并且在$x$和$f(x)$处的图中，$f$和$g$的所有阶数不超过$r$的偏导数在$x$处相等，那么它们在$x$处有相同的$r$-射流。由$f$所得的等价类称为映射$f$在$x$处的$r$阶**映射射流**，或简称为$r$-射流，记作$j^r f(x)$。在$M$的所有点上，所有$r$-射流的集合记作$J^r(M, N)$。
:::

由链式法则，该定义与坐标图的选择无关。在一对$M$和$N$的坐标图上，一个$r$阶喷流由$x$、由$y = f(x)$给出，也由不带常数项的泰勒多项式在$n$个分量中的系数给出。$m$个变量的次数不超过$r$的多项式有$\binom{m + r}{r}$个系数。因此$J^r(M, N)$有坐标
$$ \dim J^r(M, N) = m + n \binom{m + r}{r} $$ {#eq:trnv-jet-dimension}
坐标。对于新的$M$和$N$的图表，泰勒多项式由两个坐标变换的泰勒多项式复合而成，并截断到$r$次。新系数是旧系数的多项式，其系数是$x$和$y$的光滑函数。因此，这种变换是光滑的，$J^r(M, N)$是一个流形。它满足哈乌斯多夫性质：具有不同$(x, y)$的喷子在$M \times N$中被分离，具有相同$(x, y)$的喷子位于同一个图表中。它可数致密，因为可数多个图表对可以覆盖它。

我们有$J^0(M, N) = M \times N$。1 阶喷流是一个三元组$(x, y, L)$，其中包含一个线性映射$L \colon T_xM \to T_yN$，且$\dim J^1(M, N) = m + n + mn$。在坐标图中，$j^r f$由$f$的导数构成，因此是光滑映射$M \to J^r(M, N)$。

## 喷流横截性定理

**喷流横截性定理**指出，对$f$作微小改动可使$j^r f$与给定的子流形相横截。

::: theorem thm:trnv-jet (喷流横截性定理) {lean="none: Mathlib has jets of formal power series, and no manifold of jets"}
设$M$为无边界的紧致流形，设$r \geq 0$。设$Z_1, Z_2, \dots$为$J^r(M, N)$中有限或可数个（不必是闭的）子流形。设$f \colon M \to N$为光滑映射，$q \geq 0$且$\delta > 0$。则存在光滑映射$g$，它与$f$光滑同伦，且$d_q(f, g) < \delta$、对每个$i$有$j^r g \pitchfork Z_i$。

若$Z$是$J^r(M, N)$的子流形并且是闭子集，则满足$j^r g \pitchfork Z$的映射$g$在$C^{r+1}$拓扑中构成开集。
:::

::: proof
*证明计划。* 次数为$r$的多项式可以在一点处以任意方式改变前$r$阶导数。因此我们用多项式推动$f$，所有$r$阶喷流构成的族是一个浸没。

*该族。* 设$N \subseteq \mathbb{R}^K$是闭子集，且存在收缩映射$\rho \colon U \to N$。设$j \colon M \to \mathbb{R}^a$是嵌入。设$\mathcal{P}$为次数不超过$r$的多项式映射$\mathbb{R}^a \to \mathbb{R}^K$构成的向量空间。由于$M$是紧致的，存在以$0$为中心的开球$B$，包含于$\mathcal{P}$中，使得对所有$x \in M$和$p \in B$都有$f(x) + p(j(x)) \in U$。令
$$ f_p = \rho \circ (f + p \circ j) \colon M \to N , \qquad G(x, p) = j^r f_p(x) . $$ {#eq:trnv-jet-family}

*映射$G \colon M \times B \to J^r(M, N)$是浸没。* 设$\sigma \colon J^r(M, N) \to M$将位于$x$的喷流映到$x$。则$\sigma(G(x, p)) = x$。因此只需对固定的$x$，映射$p \mapsto G(x, p)$到纤维$\sigma^{-1}(x)$是浸没。该映射是两步的复合。

- 第一步把$p$映到$f + p \circ j$在$x$处的$r$阶喷流。由于$dj_x$是单射，$j$的$m$个坐标组成$M$在$x$附近的坐标图。这些$m$个坐标中的多项式可以表示$x$处任意次数不超过$r$的泰勒多项式。因此从$p$到$p \circ j$的$r$阶喷流的映射是线性的且为满射，加上$f$只是平移。
- 第二步把映射$u$到$U$在点处的$r$阶喷流映为$\rho \circ u$的$r$阶喷流。在使$\rho$成为线性投影的坐标图中，它略去一些系数。因此它是浸没。

*证明完毕。* 由于$G$是浸没，它与每个$Z_i$相横截。由@thm:trnv-parametric可知，对几乎所有$p \in B$都有$j^r f_p \pitchfork Z_i$对所有$i$成立。对于$p \to 0$，有$d_q(f_p, f) \to 0$，因此可以取$g = f_p$，只需$p$足够小。同伦为$f_{h(t)p}$，其中步长为$h$。

*开集。* 由@thm:msrd-whitney可将$J^r(M, N)$嵌入为欧氏空间的闭子集。在$M$和$N$的坐标图中，到该空间的映射$j^r g$是$x$以及$g$阶数不超过$r$的导数的光滑函数。由@def:trnv-c1-topology可知，在紧集上该函数及其一阶导数一致连续。因此若$d_{r+1}(g, g')$足够小，则$d_1(j^r g, j^r g')$也足够小。现在对映射$M \to J^r(M, N)$应用@thm:trnv-stability。
:::

对于非紧致的$M$，满足$j^r g \pitchfork Z$的映射在强拓扑中仍构成剩余集且稠密[@hirsch1976，第3章]。

::: check chk:trnv-jets
1. 求 $\dim J^2(\mathbb{R}^2, \mathbb{R})$，并写出坐标。
2. 哪个$J^2(\mathbb{R}, \mathbb{R})$的子集描述了具有$f' = f'' = 0$的点？它的余维数是多少？@thm:trnv-jet对圆上函数的这些点说了什么？
3. 为何恒定推力$p$不足以证明$r = 1$？
:::
