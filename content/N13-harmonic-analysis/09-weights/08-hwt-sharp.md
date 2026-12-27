---
title: 常数如何增长
---

@thm:hwt-muckenhoupt的常数必须多大？我们求出$[w]_{A_p}$对于$M$的确切幂次，然后求稀疏算子的幂次，这些算子模拟奇异积分。

## 最大函数

::: theorem thm:hwt-buckley (巴克利定理) {lean="none: new; Mathlib has no weighted bound of a maximal function"}
设$1 < p < \infty$且$w \in A_p$。则对一切$f \in L^p(w)$，$\lVert Mf \rVert_{L^p(w)} \le C \, [w]_{A_p}^{1/(p-1)} \, \lVert f \rVert_{L^p(w)}$成立，其中$C$只依赖于$n$和$p$。
:::

这个证明归功于勒纳（Lerner）[@lerner2008]。测度$w \, dx$和$v \, dx$的二进极大函数，其界不依赖于$w$。在每一点做一次估计，就可把$M$归结为这两个。

::: proof
设$f \ge 0$。由@eq:hmx-balls-cubes和@lem:hmx-shifted-grids得$Mf \le \frac{2^n}{\omega_n} \, 6^n \max_\tau M^\tau f$。这里$M^\tau f(x)$是$f_Q$关于$\mathcal{D}^\tau$的立方体$Q \ni x$的上确界，其中$\tau \in \{0, \frac13\}^n$。所以只需估计一个$M^\tau$。对 Radon 测度$\mu$，令$M_\mu^\tau$是$\mu$在$\mathcal{D}^\tau$的立方体上的极大函数。由@thm:hmx-dyadic对这个网格成立，它在$L^q(\mu)$上的范数至多为$q'$。

*一个立方体。* 设$v = w^{1 - p'}$，设$Q \in \mathcal{D}^\tau$且$x \in Q$。令$G = M_v^\tau(f v^{-1})$。对测度$v \, dx$，$f v^{-1}$在$Q$上的平均值至多为$G(y)$，对每个$y \in Q$成立。所以
$$ (f_Q)^{p-1} = (v_Q)^{p-1} \Big( \frac{1}{v(Q)} \int_Q f v^{-1} \, v \, dy \Big)^{p-1} \le \frac{[w]_{A_p}}{w_Q} \cdot \frac{1}{|Q|} \int_Q G^{p-1} \, dy . $$
右边是$[w]_{A_p}$乘以$G^{p-1} w^{-1}$在$Q$上的平均值，对应测度$w \, dx$。对$Q$取上确界得到
$$ (M^\tau f)^{p-1} \le [w]_{A_p} \, M_w^\tau \big( G^{p-1} w^{-1} \big) . $$ {#eq:hwt-lerner}

*范数。* 把@eq:hwt-lerner取$\frac{p}{p-1} = p'$次幂，再关于$w \, dx$积分。$M_w^\tau$在$L^{p'}(w)$上的范数至多为$p$，且$(G^{p-1} w^{-1})^{p'} w = G^p w^{1-p'} = G^p v$。$M_v^\tau$在$L^p(v)$上的范数至多为$p'$，且$(f v^{-1})^p v = f^p v^{1-p} = f^p w$。因此
$$ \int (M^\tau f)^p \, w \, dx \le [w]_{A_p}^{p'} \, p^{p'} \int G^p \, v \, dx \le [w]_{A_p}^{p'} \, p^{p'} \, (p')^p \int f^p \, w \, dx . $$
对$p$开方得$\lVert M^\tau f \rVert_{L^p(w)} \le p' \, p^{1/(p-1)} \, [w]_{A_p}^{1/(p-1)} \lVert f \rVert_{L^p(w)}$。$\tau$上的最大值取$p$次幂后，至多为$2^n$个这样的幂之和。
:::

对于$L^2(w)$上的二进极大函数，常数为$4 [w]_{A_2}$。这第二种证明$M$在$L^p(w)$上有界的方法不使用第9.4节。指数$\frac{1}{p-1}$不能更小（@exr:hwt-sharp-exponent）。@fig:hwt-growth给出了幂权的增长情况。

::: figure fig:hwt-growth {fig=n13-hwt-growth width=0.8}
$M_d$在$L^2(w)$上的范数，对于在直线上具有权重$w = |x|^a$且在区间$[2^{-j-1}, 2^{-j})$上为常数的函数，相对于二进制特征进行限制。两个坐标轴均采用对数刻度。全部实点属于$a > 0$，对于大的特征，它们位于斜率为$1$的直线上。空心点属于$a < 0$。虚线表示界$4 [w]$。
:::

## 稀疏算子

对于奇异积分，目前的证明是把$T$与形式简单的正算子作比较。二进网格是第1章中的网格$\mathcal{D}^\tau$之一，或者是它经过平移和缩放后的像。@thm:hmx-dyadic对这样的网格也成立，证明相同。

::: definition def:hwt-sparse (稀疏族) {lean="none: new; the Carleson project works with other families of cubes"}
设 $0 < \eta \le 1$。二进网格中的立方体族 $\mathcal{S}$称为具有常数 $\eta$的**稀疏族**，如果满足以下条件：每个 $Q \in \mathcal{S}$都有一个可测子集 $E_Q$，使 $|E_Q| \ge \eta |Q|$，且这些集合 $E_Q$互不相交。族 $\mathcal{S}$的稀疏算子是
$$ \mathcal{A}_{\mathcal{S}} f = \sum_{Q \in \mathcal{S}} f_Q \, 1_Q . $$ {#eq:hwt-sparse-operator}
:::

这些立方体可以互相嵌套，但每个立方体都为自己保留一份固定的份额（@fig:hwt-sparse）。在@thm:hwt-reverse-holder的证明中，所有$U_k$的立方体构成一个稀疏族，其常数为$\frac12$，并满足$E_{Q_j} = Q_j \setminus U_{k+1}$。

::: figure fig:hwt-sparse {fig=n13-hwt-sparse width=0.95}
兰兰画出了一个由 $[0, 1)$中八个二进区间组成的稀疏族，共分四代。每个区间的粗线部分就是它的集合 $E_Q$。这些集合 $E_Q$互不相交，且每个集合的长度至少是其所在区间长度的一半。
:::

::: theorem thm:hwt-sparse ($L^2(w)$上的稀疏算子) {lean="none: new; Mathlib has no classes of weights"}
设$\mathcal{S}$是二进网格中常数为$\eta$的稀疏族，并设$w \in A_2$。那么对$f \in L^2(w)$，和式@eq:hwt-sparse-operator几乎处处绝对收敛，且
$$ \lVert \mathcal{A}_{\mathcal{S}} f \rVert_{L^2(w)} \le \frac4\eta \, [w]_{A_2} \, \lVert f \rVert_{L^2(w)} . $$ {#eq:hwt-sparse}
:::

::: proof
我们可以假设 $f \ge 0$。设 $h \ge 0$ 在 $L^2(w)$ 中，且设 $v = \frac1w$。设 $M_d^v$ 和 $M_d^w$ 分别为测度 $v \, dx$ 和 $w \, dx$ 在网格立方体上的最大函数。对于 $Q \in \mathcal{S}$
$$ f_Q \int_Q h \, w \, dx = \Big( \frac{1}{v(Q)} \int_Q \frac fv \, v \, dx \Big) \Big( \frac{1}{w(Q)} \int_Q h \, w \, dx \Big) \, \frac{v(Q) \, w(Q)}{|Q|} . $$
最后一个因子是 $v_Q w_Q |Q| \le [w]_{A_2} |Q| \le \frac1\eta [w]_{A_2} |E_Q|$。对每个 $x \in E_Q$，这两个平均值至多分别为 $M_d^v(\frac fv)(x)$ 和 $M_d^w h(x)$。由于集合 $E_Q$ 互不相交，对 $Q$ 求和可得
$$ \int \mathcal{A}_{\mathcal{S}} f \cdot h \, w \, dx \le \frac{[w]_{A_2}}{\eta} \sum_{Q \in \mathcal{S}} \int_{E_Q} M_d^v \Big( \frac fv \Big) M_d^w h \, dx \le \frac{[w]_{A_2}}{\eta} \int M_d^v \Big( \frac fv \Big) v^{1/2} \cdot M_d^w h \, w^{1/2} \, dx , $$
因为 $v w = 1$。由 Cauchy-Schwarz 不等式，并由 @thm:hmx-dyadic 取 $p = 2$，最后一个积分至多为 $2 \, \lVert \frac fv \rVert_{L^2(v)} \cdot 2 \, \lVert h \rVert_{L^2(w)} = 4 \, \lVert f \rVert_{L^2(w)} \lVert h \rVert_{L^2(w)}$。取 $h = 1_E$，这说明 $\mathcal{A}_{\mathcal{S}} f$ 在每个满足 $w(E) < \infty$ 的集合 $E$ 上关于 $w \, dx$ 可积。因此它几乎处处有限，由 @lem:hip-converse 可得 @eq:hwt-sparse。
:::

## $A_2$定理 {#sec:hwt-n37-link}

设$T$为一个 Calderón-Zygmund 算子。Lerner 于 2013 年[@lerner2013]证明：
$$ \lVert Tf \rVert_{L^2(w)} \le C \, \sup_{\mathcal{S}} \, \lVert \mathcal{A}_{\mathcal{S}} |f| \, \rVert_{L^2(w)} $$ {#eq:hwt-domination}
对每个权重 $w$ 和每个具有紧支集的有界函数 $f$，都有下面的不等式。这里 $\mathcal{S}$ 遍历所有二进网格中常数为固定值 $\eta$ 的稀疏族，而 $C$ 只依赖于 $T$ 和 $n$。结合 @thm:hwt-sparse，就得到 $A_2$ 定理：
$$ \lVert Tf \rVert_{L^2(w)} \le C \, [w]_{A_2} \, \lVert f \rVert_{L^2(w)} \qquad (w \in A_2) . $$ {#eq:hwt-a2-theorem}
Hytönen 于 2012 年用另一种方法首先证明了它 [@hytonen2012]。我们不加证明地陈述这两个结果。N37 证明了它们，还证明了由稀疏算子给出的单点界。

一种具有精确常数的形式的@thm:hwt-extrapolation给出了$[w]_{A_p}$在$L^p(w)$上的幂$\max(1, \frac{1}{p-1})$，且这是希尔伯特变换[@hytonen2012]的最佳幂。

::: check chk:hwt-sharp
1. 对 $p = 3$ 和 $p = \frac32$，@thm:hwt-buckley 给出 $[w]_{A_p}$ 的多少次幂？
2. $[0, 1)$中所有二进区间构成的族是稀疏的吗？
3. @thm:hwt-buckley的证明在哪里用到了二进立方体？
:::
