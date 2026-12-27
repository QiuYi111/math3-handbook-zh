---
title: 主开集
---

不含原点的直线在$\mathbb{A}^1$中不闭合。然而，双曲线$xy = 1$通过双射投影到该直线上。因此，若将其置于平面上，这个开集是一个仿射簇。对由一个条件给出的每一个开集$f \neq 0$，情况也相同。

::: definition def:avar-principal (主开集)
设$X$为一个仿射簇，$f \in k[X]$。集合$D(f) = \{ p \in X : f(p) \neq 0 \} = X \setminus V(f)$是$f$的**主开集**。
:::

::: lean def:avar-principal
:::

A7 使用相同的字母表示相应的素理想集合，我们$D(f)$的闭点就是它的点。我们有$D(f) \cap D(g) = D(fg)$。每一个开集$X \setminus V(f_1, \dots, f_r)$都是集合$D(f_1), \dots, D(f_r)$的并。因此，主开集构成拓扑的一个基，且每个开集只需有限多个这样的开集即可覆盖。

局部化$k[X]_f$中的每一个元素都是一个分数$g/f^n$（A7，@def:lclz-away），它在$D(f)$上给出函数$p \mapsto g(p)/f(p)^n$。我们寻找具有这些函数的代数簇。新的函数$1/f$成为一个新的坐标$s$（@fig:avar-hyperbola）。对于$X \subseteq \mathbb{A}^n$设定
$$ X_f = \{ (p, s) \in X \times \mathbb{A}^1 : s\,f(p) = 1 \} \subseteq \mathbb{A}^{n + 1} . $$ {#eq:avar-xf}

::: figure fig:avar-hyperbola {fig=g7-avar-hyperbola width=0.6}
双曲线$xs = 1$在直线上方的实点。直线上的每个点$x \neq 0$恰好在曲线上方或下方对应曲线上的一点，高度为$s = 1/x$。曲线上没有点位于$0$的上方。
:::

::: proposition prop:avar-principal (一个主开集是一个仿射簇）{lean="none: Mathlib 中没有仿射簇 X_f 在 k^(n+1) 中) for a principal open set, nor the isomorphism of its coordinate ring with the localization"}
设$X$为一个仿射簇，$f \in k[X]$。集合$X_f$也是一个仿射簇，投影$\pi : X_f \to X$$(p, s) \mapsto p$是从$X_f$到$D(f)$的同胚。坐标环$k[X_f]$与局部化$k[X]_f$同构。
:::

::: proof
*集合。* $X_f$是$sf - 1$在变种$X \times \mathbb{A}^1$中的零点集，因此它是闭集。映射$\pi$是映射到$D(f)$的双射，其逆映射为$p \mapsto (p, 1/f(p))$。

*拓扑结构。* 映射$\pi$是多项式映射，因此是连续的。我们证明它将闭集映为$D(f)$中的闭子集。$X_f$的每一个闭子集都是形如$V(h)$与$h \in k[X_f]$的交集，而$\pi$是单射，因此只需考虑一个$V(h)$。将$h = \sum_{i=0}^{N} g_i s^i$表示为$g_i \in k[X]$。由于$sf = 1$在$X_f$上成立，得到$f^N h = \sum_i g_i f^{N - i}$，这是一个定义在$k[X]$上的函数$g$。因子$f^N$在$X_f$上无零点。所以$\pi(V(h)) = V(g) \cap D(f)$，它是$D(f)$的一个闭子集。

*环。* 抽象逆$\pi^* : k[X] \to k[X_f]$将$f$映射为一个单位，其逆为$s$。由A7，@thm:lclz-universal，存在一个同态$\alpha : k[X]_f \to k[X_f]$，满足$\alpha(g/f^n) = \pi^*(g)\,s^n$。它是满射，因为$k[X_f]$由$\pi^*(k[X])$和$s = \alpha(1/f)$生成。对于核，设$\alpha(g/f^n) = 0$。则对所有$p \in D(f)$有$g(p)/f(p)^n = 0$，所以$g$在$D(f)$上消失，且$fg$在$X$上消失。因此$fg = 0$在$k[X]$中成立，且$g/f^n = fg/f^{n+1} = 0$在$k[X]_f$中成立。
:::

从现在开始，我们将$D(f)$视为一个仿射簇，通过双射$\pi$，其坐标环为$k[X]_f$。

::: example ex:avar-principal-plane (平面的片段)
在$\mathbb{A}^2$中，集合$D(x)$是去掉直线$x = 0$的平面，其坐标环是$k[x, x^{-1}, y]$。集合$D(xy) = D(x) \cap D(y)$是去掉坐标轴的平面，其环是$k[x, x^{-1}, y, y^{-1}]$。

并集$U = D(x) \cup D(y) = \mathbb{A}^2 \setminus \{(0, 0)\}$是开集，且不是形式$D(f)$。若$U = D(f)$，则$V(f)$为原点，因此$f$不是常数。由@prop:avar-hypersurface可知，原点处的理想$(x, y)$有一个生成元。但$x$与$y$除了常数外没有公因式。第三章进一步说明：在赋予其函数的自然定义下，$U$不是一个仿射簇。
:::

## 矩阵群

entries 在 $k$ 中的 $n \times n$ 矩阵是 $\mathbb{A}^{n^2}$ 的点，其坐标为 $x_{ij}$。行列式是关于 $x_{ij}$ 的多项式。因此，特殊线性群和一般线性群是
$$ \mathrm{SL}_n(k) = V(\det - 1) , \qquad \mathrm{GL}_n(k) = D(\det) . $$ {#eq:avar-groups}
第一个是$\mathbb{A}^{n^2}$中的一个超曲面。第二个是一个主开集，因此是一个仿射簇，其坐标环为$k[x_{ij}]$，其中$\det$被取倒数。对于$n = 1$，它是双曲线。作为不可约空间的一个非空开子集，$\mathrm{GL}_n(k)$是不可约的。这同样适用于$\mathrm{SL}_n(k)$，由@exr:avar-sl2可知。

群结构由多项式映射构成。乘积$AB$的各个分量是$A$和$B$分量的多项式。$A^{-1}$的各个分量是伴随矩阵的分量除以$\det A$。它们是$x_{ij}$和$1/\det$的多项式，因此属于$\mathrm{GL}_n(k)$的坐标环。在$\mathrm{SL}_n(k)$上，逆元是伴随矩阵。

::: check chk:avar-principal
1. 设 $X = V(xy) \subseteq \mathbb{A}^2$。求集合 $D(x)$，它在 $X$ 中的闭包以及环 $k[X]_x$。
2. 证明$D(f) = X$当且仅当$f$是$k[X]$的单位。
3. $\mathrm{SL}_2(k)$上的映射$A \mapsto A^{-1}$，其坐标是元素的$1$次多项式。把它们写出来。
:::
