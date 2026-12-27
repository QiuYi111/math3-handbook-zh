---
title: 紧群上的傅里叶级数
---

在圆上$f = \sum_m c_me^{imt}$，其中$c_m = \int f(t)\,e^{-imt} \, \frac{dt}{2\pi}$。项$c_me^{imt}$是$f$与特征$e^{imt}$的卷积；按这种形式，公式对每个紧群都成立。

对$f \in L^2(G)$和$V \in \widehat G$，傅里叶系数不是数，而是一个线性映射，
$$ \hat f(V) = \int_G f(g)\,g^{-1}|_V \, dg \colon V \to V . $$ {#eq:pewe-fourier-coefficient}
由于$\operatorname{tr}\big( x^{-1}g|_V \big) = \chi_V(x^{-1}g)$，它与特征的卷积为：
$$ (f * \chi_V)(g) = \int_G f(x)\,\chi_V(x^{-1}g) \, dx = \operatorname{tr}\big( \hat f(V)\,g|_V \big) . $$ {#eq:pewe-part}

::: theorem thm:pewe-plancherel (傅里叶级数与范数) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
设$G$是紧群。

1. 函数$\sqrt{d_V}\,\langle e_i, ge_j \rangle$（对一切$V \in \widehat G$，以及每个$V$的标准正交基$(e_i)$）构成$L^2(G)$的一个完备标准正交系。集合$\widehat G$是有限或可数的。
2. 对每个$V \in \widehat G$，映射$f \mapsto d_V \, f * \chi_V$是$L^2(G)$到$\mathcal{M}(V)$上的正交投影。对每个$f \in L^2(G)$，
$$ f = \sum_{V \in \widehat G} d_V \, f * \chi_V , $$ {#eq:pewe-series}
其中级数在$L^2(G)$处收敛，无论以何种顺序排列。
3. 对$f, h \in L^2(G)$，
$$ \lVert f \rVert^2 = \sum_{V \in \widehat G} d_V \operatorname{tr}\big( \hat f(V)^*\hat f(V) \big) , \qquad \widehat{f * h}(V) = \hat h(V)\,\hat f(V) . $$ {#eq:pewe-plancherel}
:::

::: proof
1\. 根据 @thm:pewe-orthogonality，这些函数构成标准正交系。一个函数若与它们全都正交，就也与 $\mathcal{R}(G)$ 正交。由 @thm:pewe-peter-weyl 可知，后者稠密，所以这个函数只能是 $0$。空间 $C(G)$ 在最大值范数下可分（@cor:sw-separable），因此 $L^2(G)$ 也可分，其中的标准正交系至多可数。

2\. 由@eq:pewe-character-convolution，该映射在$\mathcal{M}(V)$上是恒等映射，而对$\widehat G$中的$V' \ne V$，在$\mathcal{M}(V')$上是$0$。它是连续的，因为$\lVert f * \chi_V \rVert \le \lVert f \rVert\,\lVert \chi_V \rVert$。到$\mathcal{M}(V)$的正交投影在稠密和$\mathcal{R}(G)$上取相同的值，所以这两个映射相等。该级数是第1部分完全系中$f$的展开（@thm:hilb-parseval），其中每一块的有限多项合并在一起。

3\. 设$a_{ij}$为$A = \hat f(V)$在标准正交基下的矩阵元。则$\operatorname{tr}(Ag|_V) = \sum_{i,j} a_{ij}\,\langle e_j, ge_i \rangle$。由正交性，其范数的平方为$\sum_{i,j} |a_{ij}|^2/d_V = \operatorname{tr}(A^*A)/d_V$。所以$\lVert d_V \, f * \chi_V \rVert^2 = d_V\operatorname{tr}(A^*A)$，对$V$求和得$\lVert f \rVert^2$。对于第二个公式，令$g = xy$
$$ \int_G\int_G f(x)\,h(x^{-1}g)\,g^{-1}|_V \, dx \, dg = \int_G\int_G f(x)\,h(y)\,y^{-1}x^{-1}|_V \, dx \, dy = \hat h(V)\,\hat f(V) . $$
:::

@eq:pewe-plancherel的第一个公式是紧群的[普朗歇尔公式]{.idx}。在第二个公式中，因数的顺序相反。对于元素个数为$N$的有限群，$L^2(G)$的维数为$N$，因此第1部分给出$\sum_V d_V^2 = N$。

## 类函数

::: corollary cor:pewe-class-functions (特征标是类函数的一个基) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
设$f \in L^2(G)$是类函数：对每个$x \in G$，对所有$g$都有$f(xgx^{-1}) = f(g)$（除零测集外）。则在$L^2(G)$中
$$ f = \sum_{V \in \widehat G} \langle \chi_V, f \rangle\,\chi_V , \qquad \lVert f \rVert^2 = \sum_{V \in \widehat G} |\langle \chi_V, f \rangle|^2 . $$ {#eq:pewe-class-series}
所以特征标$\chi_V$（其中$V \in \widehat G$）是$L^2(G)$中类函数空间的完备标准正交系。
:::

::: proof
作替换$g \to x^{-1}gx$得$x\hat f(V)x^{-1} = \int f(g)\,(xgx^{-1})^{-1}|_V \, dg = \hat f(V)$。由舒尔引理，$\hat f(V)$是标量。它的迹为$\int f\,\overline{\chi_V} \, dg = \langle \chi_V, f \rangle$。因此$d_V \, f * \chi_V = d_V\operatorname{tr}(\hat f(V)\,g|_V) = \langle \chi_V, f \rangle\,\chi_V$。现在用定理的第1和第2部分。
:::

::: example ex:pewe-angle (旋转的角度)
设$f$是旋转角$\theta \in [0, \pi]$。它是$SO(3)$上的类函数。在密度$(1 - \cos\theta)/\pi$和$\chi_{2l} = 1 + 2\cos\theta + \dots + 2\cos l\theta$下，其系数$c_l = \langle \chi_{2l}, f \rangle$是$\theta$乘以余弦的积分。在$(1 - \cos\theta)\chi_{2l} = \cos l\theta - \cos(l + 1)\theta$中，其余各项相消。对$l \ge 1$，有$\int_0^\pi \theta\cos l\theta \, d\theta = ((-1)^l - 1)/l^2$。所以
$$ c_0 = \frac\pi2 + \frac2\pi , \qquad c_l = -\frac{2}{\pi l^2} \; (l \text{ odd}) , \qquad c_l = \frac{2}{\pi(l + 1)^2} \; (l \ge 2 \text{ even}) . $$ {#eq:pewe-angle}
系数$c_0$是平均角，$2.2074$弧度或$126.48^\circ$。范数公式用于验证：$\sum_l c_l^2$必须等于$\theta^2$的平均值，即$\frac{\pi^2}3 + 2 = 5.2899$。含有$l \le 2$的项已给出$5.2830$。
:::

## 光滑函数

$L^2(G)$中的收敛性并不涉及单个点。对于李群上的光滑函数，我们可以得到更多结论。

::: proposition prop:pewe-smooth-series (一致收敛) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
设$G$是紧李群，$f \in C^\infty(G)$。则级数@eq:pewe-series一致收敛到$f$：对每个$\varepsilon > 0$，存在有限集$F_0 \subseteq \widehat G$，使得$\lVert f - S_Ff \rVert_\infty \le \varepsilon$对每个包含它的有限集$F \supseteq F_0$都成立，其中$S_Ff = \sum_{V \in F} d_V \, f * \chi_V$。对使用左不变向量场$X_1, \dots, X_m$的所有导数$X_1 \cdots X_mf$同样成立。
:::

::: proof
*第一步：导数。* 一个左不变场的作用是 $(Xf)(g) = \frac{d}{dt}f(g\exp tX)\big|_{t=0}$。$\mathcal{M}(V)$中的函数是光滑的，由 @thm:gexp-continuous-smooth可知。由于 $\chi_V$是类函数，因此 $(f * \chi_V)(g) = (\chi_V * f)(g) = \int \chi_V(x)\,f(x^{-1}g) \, dx$。在积分 $X$中，$f$受到作用，所以 $X(f * \chi_V) = (Xf) * \chi_V$。因此 $XS_Ff = S_FXf$，对于若干个场的乘积也成立。

*第二步：最大值的上界。* 设$Y_1, \dots, Y_d$是左不变向量场的一组基，$d = \dim G$。我们断言存在常数$C$，使得
$$ \lVert u \rVert_\infty \le C\sum_{m=0}^d \sum_{i_1, \dots, i_m} \lVert Y_{i_1} \cdots Y_{i_m}u \rVert \qquad \text{for all } u \in C^\infty(G) . $$ {#eq:pewe-sobolev}
用有限多个坐标图覆盖$G$，并取光滑单位分解$\psi_1, \dots, \psi_r$，其函数在各坐标图内具有紧支集（@thm:pou-partition-exists）。在坐标下，$w = \psi_au$是$\mathbb{R}^d$上具有紧支集的光滑函数。所以$w(x)$是$\partial_1 \cdots \partial_dw$对所有$y$（其中对每个$i$有$y_i \le x_i$）的积分，且$|w(x)| \le \int_{\mathbb{R}^d} |\partial_1 \cdots \partial_dw| \, dy$。

在坐标图中，每个$\partial_i$是$Y_1, \dots, Y_d$与光滑系数的组合。因此$\partial_1 \cdots \partial_d(\psi_au)$是形如$c\,Y_{i_1} \cdots Y_{i_m}u$的项之和，其中$m \le d$，系数$c$是图内具有紧支集的光滑函数。在其中，$dy$是光滑函数乘以$dg$。所以该积分至多等于常数乘以积分$\int |Y_{i_1} \cdots Y_{i_m}u| \, dg \le \lVert Y_{i_1} \cdots Y_{i_m}u \rVert$之和。再加上对$\psi_1u, \dots, \psi_ru$的界。

*第三步。* 取$u = f - S_Ff$。由第一步，@eq:pewe-sobolev中的每一项都是$\lVert h - S_Fh \rVert$，其中$h = Y_{i_1} \cdots Y_{i_m}f$取遍有限多个光滑函数。由@thm:pewe-plancherel，只要$F$包含一个合适的有限集，这些范数可以任意小。对导数，用$X_1 \cdots X_mf$代替$f$。
:::

::: check chk:pewe-plancherel
1. 对$f = \chi_U$（其中$U \in \widehat G$），写出$\hat f(V)$。
2. 对$G = U(1)$，$\lVert f \rVert^2 = \sum_V d_V\operatorname{tr}(\hat f(V)^*\hat f(V))$说明了什么？
3. 设$f \in C(G)$，且对所有$\varphi$和所有满足$V$非平凡的$\mathcal{M}(V)$都有$\int_G f\,\varphi \, dg = 0$。$f$是什么？
:::
