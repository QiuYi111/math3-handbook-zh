---
title: 切空间
---

## 线性部分

设 $p = (p_1, \dots, p_n) \in \mathbb{A}^n$ 和 $f \in k[x_1, \dots, x_n]$。$f$ 在 $p$ 处的形式导数给出 $k^n$ 上的一个线性形式，即 $f$ 在 $p$ 处的线性部分：
$$ d_pf(v) = \sum_{i = 1}^n \frac{\partial f}{\partial x_i}(p) \, v_i , \qquad f(p + tv) = f(p) + t \, d_pf(v) + t^2(\dots) . $$ {#eq:tspc-linear-part}
第二个公式在任意特征下都成立。只需验证单项式情形，此时它就是乘法法则（A5，@prop:sepn-derivative-rules）。它也给出$d_p(fg) = f(p) \, d_pg + g(p) \, d_pf$。

::: definition def:tspc-tangent (切空间)
设$X \subseteq \mathbb{A}^n$为仿射簇，且$p \in X$。$X$在$p$处的**Zariski 切空间**是向量空间
$$ T_pX = \{ v \in k^n : d_pf(v) = 0 \text{ for all } f \in I(X) \} . $$
:::

::: lean def:tspc-tangent
:::

因此$v \in T_pX$说明，$X$的每个方程在直线$p + tv$上于$t = 0$处至少有一个二重零点。我们把$T_pX$画成仿射子空间$p + T_pX$，但它是一个以$p$为原点的向量空间。简称*切空间*。

设$f_1, \dots, f_m$生成$I(X)$。对于$f = \sum_j g_jf_j$，乘积法则给出$d_pf = \sum_j g_j(p) \, d_pf_j$，因为$f_j(p) = 0$。所以生成元的方程$d_pf_j(v) = 0$就够了，并且
$$ T_pX = \ker J(p) , \quad \dim T_pX = n - \operatorname{rank} J(p) , \quad J = \left( \frac{\partial f_j}{\partial x_i} \right) . $$ {#eq:tspc-kernel}

::: pitfall pit:tspc-generators (只割出该集合的方程)
直线$y = 0$与抛物线$y = x^2$只在原点相交。因此$X = V(y, \, y - x^2) = \{ 0 \}$。两个多项式在$0$处的线性部分都是$y$，它们确定的集合是直线$k \times \{ 0 \}$。但一个点的理想是$(x, y)$，且$T_0X = 0$。这两个多项式生成$(y, x^2)$，它比$I(X)$小。使用@eq:tspc-kernel之前，请检查你的多项式是否生成$I(X)$。
:::

对于一个超曲面 $X = V(f)$ 且其不可约 $f$，我们有 $I(X) = (f)$（@prop:avar-hypersurface）。因此 $T_pX$ 是超平面 $d_pf = 0$，或者当 $f$ 在 $p$ 处的所有偏导数为零时，是整个 $k^n$。

::: example ex:tspc-sl (迹为零)
设$X = \mathrm{SL}_n(k) \subseteq \mathbb{A}^{n^2}$为$\det - 1$的零点集，并设$p$为单位矩阵$E$。在$\det(E + tA)$的展开式中，只有对角线元素的乘积含有关于$t$的次数为$1$的项。其他每个乘积都至少包含两个非对角线因子。因此
$$ \det(E + tA) = 1 + t \, \operatorname{tr} A + t^2(\dots) , \qquad d_E(\det - 1) = \operatorname{tr} . $$
因此$T_EX \subseteq \{ A : \operatorname{tr} A = 0 \}$，这是一个维数为$n^2 - 1$的空间。我们不需要知道$\det - 1$是否生成$I(X)$。$X$的每个分支的维数都是$n^2 - 1$（@exr:vdim-sl），并且根据下文的@eq:tspc-dim-bound，切空间的维数总不小于簇的维数。所以在任何特征下，$T_E \mathrm{SL}_n(k)$都是迹为$0$的矩阵构成的空间。
:::

## 无坐标

定义中使用了$\mathbb{A}^n$里的嵌入。A7 有一个不依赖坐标的空间：局部环$\mathcal{O}_{X,p}$的余切空间$\mathfrak{m}_p/\mathfrak{m}_p^2$，它由在$p$处取值为 0 的函数构成，模掉两个这样的函数的乘积（@fig:tspc-cotangent）。它的元素应当是$T_pX$上的线性形式。

::: figure fig:tspc-cotangent {fig=g7-tspc-cotangent width=0.95}
设曲线$X$⊂平面上的点$p$附近的等值线。左：属于$\mathfrak{m}_p$的函数，其线性部分在$T_pX$上不为零，它沿$X$一阶变化。右：$p$处没有线性部分的多项式，因而它的类落在$\mathfrak{m}_p^2$中，它沿$X$只到二阶才变化。
:::

在$p$处的导数是一个$k$-线性映射$D : \mathcal{O}_{X,p} \to k$，满足$D(fg) = f(p)D(g) + g(p)D(f)$。在$p$处的导数构成一个向量空间。一个例子是方向为$v$的导数。

::: theorem thm:tspc-cotangent (没有坐标的切向量) {lean="none: Mathlib has the cotangent space of a local ring, but no local ring of a variety at a point to compare with the tangent space of the Lean files"}
设$X \subseteq \mathbb{A}^n$为一个仿射簇，$p \in X$，且设$\mathfrak{m}_p$为$\mathcal{O}_{X,p}$的最大理想。

1. 线性部分定义了一个同构 $\mathfrak{m}_p/\mathfrak{m}_p^2 \to (T_pX)^*$，$g/h \mapsto d_pg/h(p)$。特别地 $\dim T_pX = \dim \mathfrak{m}_p/\mathfrak{m}_p^2$，A7 的嵌入维数为 $\operatorname{edim} \mathcal{O}_{X,p}$。@def:rlr-edim
2. 对于$v \in T_pX$，映射$D_v(g/h) = d_p g(v)/h(p) - g(p) \, d_ph(v)/h(p)^2$在$p$处是导数。映射$v \mapsto D_v$是$T_pX$到在$p$处的所有导数空间的同构。
:::

::: proof
这里$g$和$h$是关于$h(p) \ne 0$的多项式，$\mathcal{O}_{X,p}$是$k[X]$在$p$的最大理想处的局部化（@prop:mrat-local-ring）。令$W = \{ d_pf : f \in I(X) \} \subseteq (k^n)^*$。它是一个线性子空间，$T_pX$是$W$的公共零点集合。

*第一部分，映射。* 让 $g/h = g'/h'$ 在 $\mathcal{O}_{X,p}$ 中满足 $g(p) = g'(p) = 0$。那么存在一个多项式 $e$，其系数在 $e(p) \ne 0$ 和 $e(gh' - g'h) \in I(X)$ 中。该多项式在 $p$ 处的线性部分是 $e(p)(h'(p) \, d_pg - h(p) \, d_pg')$，且在 $T_pX$ 上恒为零。因此 $d_pg/h(p)$ 与 $d_pg'/h'(p)$ 在 $T_pX$ 上一致，映射 $\mathfrak{m}_p \to (T_pX)^*$ 是良定义的。它是线性的。由乘积法则可知，它在 $\mathfrak{m}_p$ 中两个元素的乘积上是 $0$，所以它在 $\mathfrak{m}_p^2$ 上是 $0$。

*第一部分，满射。* 函数 $x_i - p_i$映射到 $i$-个坐标上的 $k^n$，且限制在 $T_pX$上。子空间 $T_pX$上的每一个线性形式都是这些形式的线性组合。

*第一部分，单射性。* 设$g/h$趋于$0$。则$d_pg$在$T_pX$上恒为零。一个在$W$公共零点上恒为零的线性形式属于$W$（A2，@prop:dual-annihilator-match）。因此$d_pg = d_pf$等于某个$f \in I(X)$。多项式$g - f$在$p$处既无常数项也无一次项。所以它可表示为两个在$p$处消失的多项式的乘积之和。由于$f = 0$属于$\mathcal{O}_{X,p}$，我们得到$g/h \in \mathfrak{m}_p^2$。

*第二部分.* $D_v$的公式是商法则。另一种写法是$D_v(\varphi) = \ell_v(\varphi - \varphi(p))$对于$\varphi \in \mathcal{O}_{X,p}$，其中$\ell_v$是第一部分线性形式在$v$处的值。因此$D_v$是良定义且线性的。用$\alpha, \beta \in \mathfrak{m}_p$写出$\varphi = \varphi(p) + \alpha$和$\psi = \psi(p) + \beta$。然后得到$\varphi\psi - \varphi(p)\psi(p) = \varphi(p)\beta + \psi(p)\alpha + \alpha\beta$，以及$\ell_v(\alpha\beta) = 0$。这是导数的法则。

反过来，设$D$是$p$处的一个导数。由$1 = 1 \cdot 1$得$D(1) = 2D(1)$，所以$D$在常数上是$0$的。乘积法则给出$D = 0$在$\mathfrak{m}_p^2$上的结果。因此$D(\varphi) = \ell(\varphi - \varphi(p))$对$\mathfrak{m}_p/\mathfrak{m}_p^2$上的恰好一个线性形式$\ell$成立。由第1部分可知，$\mathfrak{m}_p/\mathfrak{m}_p^2$是$T_pX$的对偶空间。有限维空间与其双对偶空间相同，因此$\ell = \ell_v$对$v \in T_pX$存在且唯一。
:::

对于圆锥的顶点，$I(X)$由$xz - y^2$生成，因此得到$T_oX = k^3$，而$x, y, z$的类构成$\mathfrak{m}_o/\mathfrak{m}_o^2$的一组基。A7在@ex:rlr-cone中发现了相同的结果。

空间$\mathfrak{m}_p/\mathfrak{m}_p^2$仅依赖于局部环。因此，我们现在可以将准射影变种$X$在$p$处的切空间定义为$\mathfrak{m}_p/\mathfrak{m}_p^2$的对偶空间，或定义为$p$处的导数空间。一点在$X$中有一个仿射开邻域$U$（@prop:mrat-affine-basis），且$\mathcal{O}_{U,p} = \mathcal{O}_{X,p}$。对于$U$嵌入到仿射空间中的每一种嵌入，$T_pX$是@def:tspc-tangent的空间。一个同构$X \to Y$到$p \mapsto q$给出$T_pX \cong T_qY$。若$Y \subseteq X$是闭集且$p \in Y$，则在$Y$上成立更多的方程，因而$T_pY \subseteq T_pX$。

$\mathcal{O}_{X,p}$的克鲁尔维数是$X$通过$p$的各个成分中最大的维度。事实上，$\mathcal{O}_{X,p}$中的素理想链就是包含$p$的不可约闭集链。由@thm:vdim-trdeg可知，每个成分$Z$通过$p$都有一个长度为$\dim Z$的理想链，以$p$结束。我们记这个数为$\dim_p X$，即$X$在$p$处的维数。对于诺特局部环$\dim \le \operatorname{edim}$（A7，@prop:rlr-dim-edim），所以
$$ \dim T_pX \ge \dim_p X \qquad \text{for every } p \in X . $$ {#eq:tspc-dim-bound}

::: check chk:tspc-tangent
1. 求$V(xy)$在$(0, 0)$及在$(1, 0)$处的切空间。
2. 设$X = \mathbb{A}^n$。在点$p$处，哪一个推导对应$e_i$？在$\mathfrak{m}_p/\mathfrak{m}_p^2$中，哪一个类与之对偶？
3. $\mathbb{A}^3$中的三条坐标轴和$\mathbb{A}^2$中过$0$的三条直线，看起来都像过一个点的三条直线。请用切空间说明这两个簇不同构。
:::
