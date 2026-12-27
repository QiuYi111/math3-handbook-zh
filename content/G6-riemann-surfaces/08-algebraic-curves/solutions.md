---
title: 答案与解法
---

## 自我检测

::: answer chk:acrv-examples
1. 阶为$0, 2, 3, 4, 5, 6, 6$。只有阶$6$出现了两次。
2. $x^5$和$y^2$均为阶$10$。
3. 把方程$x^3 y + x + y^3 = 0$看作以$x$为变量的多项式，它的次数是$3$，而$y$的一般值在三个点处取到。所以$y$的次数是$3$。
:::

::: answer chk:acrv-function-field
1. 在$t$上方，取值为$t + y$和$t - y$，且满足$y^2 = t^5 - 1$。所以$c_1 = 2t$，$c_2 = t^2 - t^5 + 1$。
2. 次数是$2$，即$z^2$的次数。取$w = z$，得到$P = y^2 - x$。
3. $5$，因为$y$只有一个极点，其阶数为$5$。
:::

::: answer chk:acrv-embedding
1. 对于$\deg D \geq 1$。对于$\deg D = 0$，该映射是常数，而对于$\deg D < 0$我们有$l(D) = 0$。
2. $l(D) = 2$，且$l(D - p - q) = l(0) = 1 \neq 0$。对每个$p$，由@prop:divl-torus-classes都存在这样的$q$。所以@eq:acrv-separate不成立。
3. $\deg D = 7$和$n = 4$。这条曲线在$\mathbb{P}^4$中的次数为$7$。
:::

::: answer chk:acrv-algebraic
1. $f = z^2$，所以 $d = 2$。在$t$处纤维上的$M/L_0 = z$的值为$\pm \sqrt{t}$，且$G = X_1^2 - X_0 X_2$。
2. 两种形式在$\varphi(\infty) = (0 : 0 : 1)$处都为零。
3. $X_0 X_2 - X_1^2$和$X_0 X_3 - X_1 X_2$。在$(1 : 0 : 0 : 0)$处梯度为$(0, 0, 1, 0)$和$(0, 0, 0, 1)$。
:::

::: answer chk:acrv-equivalence
1. $F(z) = z^3 + 1$，次数为$3$。
2. $Y$与$\mathbb{P}^1$双全纯等价，依据@thm:acrv-equivalence。
3. 它把常数$i$映为$-i$，而$F^*$固定这些常数。
:::

::: answer chk:acrv-canonical
1. 亏格是$3$，且$\varphi_K = (1 : x : x^2)$。它在$x$的分支点处不是浸入。这些点是七个点$(e^{2 \pi i k/7}, 0)$和$\infty$。
2. $3 - 3 = 0$，由@prop:acrv-nodes得出。
3. 直线$y = 0$与曲线相交于$z^3 x = 0$处。因此$\operatorname{div} \omega_2 = 3 (1 : 0 : 0) + (0 : 0 : 1)$。
:::

::: answer chk:acrv-cubics
1. 直线上的第三个点是$(2, 3)$，所以总和是$(2, -3)$。
2. $O$和满足$h(e_i) = 0$的三个点$(e_i, 0)$。因为$2P = O$意味着$P = -P$，且$-(x, y) = (x, -y)$。
3. 在$O$处的切线是$x + y = 0$。在该切线上$x^3 + y^3 = 0$，因此方程变为$z^3 = 0$。点$(x : y : z)$、$(y : x : z)$和$O$共线，因为前两个向量之差是$(1, -1, 0)$的倍数。所以当三个点不同时，有$-(x : y : z) = (y : x : z)$，并且由连续性可知始终成立。
:::

## 习题

::: solution exr:acrv-p1-field
1. $f$在$0$和$\infty$处有阶数为$2$的极点，没有其他极点，所以它的次数为$4$。由@thm:acrv-finite-extension可知，扩张的次数为$4$。该方程为$z^4 - f z^2 + 1 = 0$。
2. 由@thm:acrv-equivalence可知，它们来自$\mathbb{P}^1$的自同构。由@thm:rsurf-automorphisms可知，它们由$z \mapsto (az + b)/(cz + d)$给出，其中$ad - bc \neq 0$。
:::

::: solution exr:acrv-degree-two
1. $1/(x - 1)$。函数$x$的次数为$2$，并且在$(1, 0)$处有分歧，所以$x - 1$在那里有一个二重零点，没有其他零点。
2. 由@prop:acrv-hyperelliptic-canonical可知，这样的函数形如$m \circ x$，其中$m$是莫比乌斯映射。它的极点构成$x$的一条纤维。所以它存在的充要条件是$x(p) = x(q)$，即$p = (x_0, y_0)$且$q = (x_0, -y_0)$，其中$y_0 \neq 0$。此时$1/(x - x_0)$就是这样的函数。
3. 不存在次数为$1$的函数，因为亏格不是$0$。函数$(y + i)/x^2$的次数为$3$。在$(0, -i)$附近有$y + i = x^5/(y - i)$，所以那里没有极点。在$(0, i)$处有一个$2$阶极点，在$\infty$处有一个阶数为$5 - 4 = 1$的极点。
:::

::: solution exr:acrv-quintic
1. $g = 4 \cdot 3/2 = 6$。因为由@prop:acrv-plane-genus可知$2H$是典范除子，所以$l(2H) = 6$。
2. 选取坐标使$(0 : 1 : 0) \notin C$，并设$H$为$z = 0$的除子。一个有效典范除子是$\operatorname{div} \omega$，其中$\omega = P \, dx/f_y$且$\deg P \leq 2$。设$Q = z^2 P(x/z, y/z)$。由@prop:acrv-plane-genus的证明可知，$\operatorname{div} \omega = \operatorname{div}(Q/z^2) + 2H$。这是$Q$在$C$上的零点的除子。
:::

::: solution exr:acrv-genus-table
输出为$6 - 4 = 2$、$3 - 2 = 1$、$10$、$1 - 1 = 0$以及一个错误，因为$3 - 4 < 0$。由@eq:acrv-delta-genus可知，不可约四次曲线没有$\delta = 3$和$\delta = 1$的点。
:::

::: solution exr:acrv-two-functions
函数$f^i w^j$属于$L((i + j) D)$，且属于$i + j \leq 4d - 2$。因此所有$4d^2$次单项式都属于$L((4d - 2) D)$。由@thm:divl-dimension-bound可知其维数至多为$(4d - 2) d + 1 = 4d^2 - 2d + 1$。这小于$4d^2$。因此这些单项式线性相关，存在一个非平凡关系式，即多项式$R$。
:::

::: solution exr:acrv-base-points
1. 由@prop:rroc-large-degree、$l(D) = \deg D + 1 - g$和$l(D - p) = \deg D - g$可知，因为$\deg(D - p) \geq 2g - 1$。所以没有$p$是基点（@eq:divl-base-point-free）。
2. 设 $D = K + p$。则 $l(D) = (2g - 1) + 1 - g = g = l(K) = l(D - p)$，所以 $p$是基点。
:::

::: solution exr:acrv-not-plane
1. 对于$g = 0, 1, 3, 6, 10$，取$d = 1$或$2$，以及$3, 4, 5, 6$。曲线$x^d + y^d + z^d = 0$是光滑的，且$(d - 1)(d - 2)/2$在$d \geq 2$上递增。
2. 亏格至少为$3$。由@prop:rroc-plane-differentials可知，在齐次坐标下，$\varphi_K$由所有$e = d - 3 \geq 1$次单项式给出。所以线性形式$M, L_0$的所有商$M L_0^{e - 1}/L_0^e = M/L_0$都是全纯微分的商。这些商能分离$\mathbb{P}^2$上的点，并且在某点附近，其中一些是仿射坐标。所以$\varphi_K$是嵌入，且由@thm:acrv-canonical可知该曲线不是超椭圆的。
:::

::: solution exr:acrv-cusp
1. 取$t = 1/s$时，该点为$(t^3 : 1 : t^5)$，所以映射延拓为$\infty \mapsto (0 : 1 : 0)$，且在这组坐标下$z = 1$。对于$s \neq 0, \infty$，有$s = y/x^2$，且$0 \mapsto (0 : 0 : 1)$。所以映射是单射。设$y^2 = x^5$。若$x \neq 0$，令$s = y/x^2$。则$s^2 = x$且$s^5 = s x^2 = y$。若$z = 0$，则$x = 0$。所以映射是满射。因为$s = y/x^2$，这些坐标生成$\mathbb{C}(s)$，且$\mathbb{P}^1$是正规化。
2. $y^2 z^3 - x^5$的梯度是$(-5 x^4, 2 y z^3, 3 y^2 z^2)$。它只在$(0 : 1 : 0)$和$(0 : 0 : 1)$处为零。在第一个点，坐标是$a = t^3$和$b = t^5$，而@prop:acrv-hyperelliptic-closure的证明给出$\delta = 4$。在第二个点，坐标是$s^2$和$s^5$。阶数至少为$4$的芽是$A_1(s^2) \, s^4 + A_2(s^2) \, s^5$，所以它属于$\mathcal{O}$。在阶数低于$4$的情形，有$1$和$s^2$。所以$\delta = 4 - 2 = 2$。
3. $6 - 4 - 2 = 0$，$\mathbb{P}^1$的亏格。
:::

::: solution exr:acrv-two-branches
1. 函数$a$在两个点处都是坐标图。幂级数$H$给出芽$h_1 = H(a, \beta_1(a))$和$h_2 = H(a, \beta_2(a))$。差$h_2 - h_1$能被$\beta_2 - \beta_1$整除，因此也能被$a^m$整除。反过来，设$h_2 - h_1 = a^m u$。因为$\beta_2 - \beta_1 = a^m e$，其中$e(0) \neq 0$，所以级数$H = h_1(a) + (b - \beta_1(a)) \, u(a)/e(a)$给出数对$(h_1, h_2)$。因此$\mathcal{O}$由$m$个独立条件刻画，即$h_1$和$h_2$的前$m$个系数相等。故$\delta_q = m$。
2. 取$a = x/y$和$b = 1/y$时，曲线为$b^2 = a^4 - b^4$。在两个无穷远点处，$x$有一个单极点，$y$有一个二重极点，所以$a$是坐标图，且$b/a^2 = y/x^2$取值$1$和$-1$。所以$\beta_1 - \beta_2 = 2a^2 + \cdots$，且$\delta = 2$。该曲线没有其他奇点。该公式给出$3 - 2 = 1$，而@prop:brc-hyperelliptic-genus给出$\lceil 4/2 \rceil - 1 = 1$。
:::

::: solution exr:acrv-origin
1. 设$R = P \ast Q$。由@eq:acrv-group-law得$A(R) = s - A(P) - A(Q)$。因为$A(O) = 0$，过$O$和$R$的直线的第三个点的像是$s - A(R) = A(P) + A(Q)$。
2. 设$P \neq Q$都是拐点，所以$3 A(P) = 3 A(Q) = s$。对$R = P \ast Q$，得到$3 A(R) = 3s - s - s = s$，所以$R$是拐点。若$R = P$，则$2 A(P) + A(Q) = s = 3 A(P)$且$Q = P$，矛盾。同理$R \neq Q$。
:::

::: solution exr:acrv-prove-extension
1. 关于$w$在$\mathbb{C}(f)$上、次数为$m < n$的多项式方程，对一般接近$t_1$的$t$，给出一个次数至多为$m$的非零多项式，它以$w$在$f^{-1}(t)$上取的$n$个不同值为根。这是不可能的。所以次数为$n$的方程具有最小次数，它是不可约的，且$1, w, \dots, w^{n - 1}$是$\mathbb{C}(f, w)$的一组基。
2. 对接近$t_1$且在有限集之外的$t$，$w$在$f^{-1}(t)$上取$n$个不同的值，$h$在这些点上取有限值。满足$i < j$的数$w(p_i) - w(p_j) + c (h(p_i) - h(p_j))$不为$0$，每对至多有一个例外$c$。由@lem:acrv-symmetric可知，$w$和$h$满足次数为$n$的方程，所以$[\mathbb{C}(f, w, h) : \mathbb{C}(f)] \leq n^2$。
3. 选取对第2部分和对生成都适用的$c$。则由第1部分可知，$\mathbb{C}(f, w, h) = \mathbb{C}(f, w + ch)$在$\mathbb{C}(f)$上的次数为$n$。它包含$\mathbb{C}(f, w)$，后者的次数也为$n$。所以这两个域相等，且$h \in \mathbb{C}(f, w)$。这对每个$h$都成立，所以$\mathcal{M}(X) = \mathbb{C}(f, w)$。由@lem:acrv-values可知，合适的$w$存在。
:::

::: solution exr:acrv-prove-embedding
1. 一个典范除子的次数为$2g - 2$。除子$K - D$、$K - D + p$和$K - D + p + q$的次数分别至多为$-3$、$-2$和$-1$，所以它们的空间都是$0$。因此$l(D) = \deg D + 1 - g$、$l(D - p) = l(D) - 1$和$l(D - p - q) = l(D) - 2$。
2. 第一个方程说明没有基点。设$p \neq q$。存在$f \in L(D - q)$，它不在$L(D - p - q)$中。由$f$定义的超平面包含$\varphi_D(q)$而不包含$\varphi_D(p)$。对于$p = q$，存在$f \in L(D - p)$，它不在$L(D - 2p)$中。它的超平面拉回为一个除子，在$p$处的系数为$1$。设其线性形式为$L$，并设$L'$满足$L'(\varphi_D(p)) \neq 0$。则$(L/L') \circ \varphi_D$在$p$处有单零点，所以$\varphi_D$在$p$处的导数不为$0$。
:::

::: solution exr:acrv-prove-canonical
设$\Omega(-p)$和$\Omega(-p - q)$为在$\omega \in \Omega(X)$上消失于$p$、以及在$p$和$q$（若$p = q$成立，则在$p$处二重消失）的函数空间，它们同构于$L(K - p)$和$L(K - p - q)$。由@prop:rroc-canonical知，$\Omega(-p)$的维数为$g - 1$。若这两个空间相等，则$l(K - p - q) = g - 1$成立，且@thm:rroc-riemann-roch给出$l(p + q) = 2 + 1 - g + g - 1 = 2$。因此存在一个非常数函数，其极点最多为$p + q$。该函数的度为$2$，因为度$1$对应亏格为$0$。所以$X$是双有理的。若$X$不是双有理的，则对任意$p, q$，存在某个$\omega$在$p$处消失而在$q$处不消失（或对$p = q$而言，在$p$处恰好以阶数$1$消失）。因此$\varphi_K$是单射且为浸入，如同@exr:acrv-prove-embedding的解所示。

反过来，设$f$的次数为$2$，并设$p + q$是它的极点除子。则$l(p + q) \geq 2$且$l(K - p - q) = l(p + q) - 3 + g \geq g - 1$。因此，每个在$p$处为零的$\omega$都在$q$处为零，或在$p$处为二重零点。从而或$\varphi_K(p) = \varphi_K(q)$，或$\varphi_K$在$p$处的导数为$0$。
:::

::: solution exr:acrv-genus-three-quartic
1. $x, y, 1 \in L(K)$，所以其中四个的乘积属于$L(4K)$。其次数为$16 \geq 2g - 1$，所以$l(4K) = 16 + 1 - 3 = 14 < 15$。
2. 由@thm:acrv-canonical$\varphi_K$是一个嵌入。设$L_0, L_1$是定义在标准曲线上的线性形式，且无公共零点。则$L_1/L_0$的次数为$\deg K = 4$，且对所有但有限多个$t$，直线$L_1 = t L_0$与曲线相交于$4$个不同的点。若一个次数小于$4$的形$G$在曲线上恒为零，则它在每条这样的直线上也恒为零。这些直线的并集在$\mathbb{P}^2$中稠密，故$G = 0$。
3. 若$F = AB$可以分解为次数更低的因子的乘积，则$A(x, y, 1) \, B(x, y, 1) = 0$在域$\mathcal{M}(X)$中成立，从而某个因子在$(x, y, 1)$处为零，这与第2部分矛盾。所以$F$不可约。经一次线性坐标变换，$x$不是常数，且$F$包含$Y^4$。一般纤维$x$由$y$各不相同的点组成。由@thm:acrv-primitive，每个在曲线上为零的形式都是$F$的倍数。由@thm:acrv-algebraic的第1部分，曲线是这些形式的公共零点集，即$F = 0$。由@lem:acrv-plane-image知它是光滑的。
:::

::: solution exr:acrv-noether
1. 这六个乘积线性无关，因为由@exr:acrv-genus-three-quartic的第2部分，在标准曲线上为零的二次型必为$0$。又$l(2K) = 8 + 1 - 3 = 6$。
2. 一个平面拉回为典范除子，次数为$2g - 2 = 6$。四个变量的二次单项式有$10$个，而$l(2K) = 12 + 1 - 4 = 9$。某些二次型$Q \neq 0$在$C$上为零。若$Q$是一次形式的乘积，则其中一个在$C$上为零，但$\Omega(X)$的基线性无关。所以$Q$不可约。三次单项式有$20$个，而$l(3K) = 18 + 1 - 4 = 15$。因此，在$C$上为零的三次型至少有维数$5$，而$Q$的倍数有维数$4$。
3. $g$个变量的二次型空间维数为$g(g + 1)/2$。由定理，它们的像空间维数为$l(2K) = 4g - 4 + 1 - g = 3g - 3$。核的维数为$g(g + 1)/2 - 3g + 3 = (g - 2)(g - 3)/2$。当$g = 3, 4, 5$时，它等于$0, 1, 3$。
:::

::: solution exr:acrv-chow
1. 假设$A$是无限集。由于$\mathbb{P}^1$是紧的，$A$有极限点$q$，且$q \in A$。在$q$附近，定义$A$的函数有趋于$q$的零点，所以它们全为$0$，且$A$包含$q$的一个邻域。所以$A$的极限点集是开集。它也是闭的且非空，所以它是$\mathbb{P}^1$。
2. @thm:acrv-algebraic的第一部分。
3. 设$R(z, e^z) = 0$，其中$R = \sum_{j \leq m} r_j(z) w^j$且$r_m \neq 0$。那么$\sum_j r_j(z) e^{(j - m) z} = 0$。对实数的$z \to \infty$，含$j < m$的项趋于$0$，所以$r_m(z) \to 0$，而多项式$r_m$却是$0$，矛盾。该集合不是闭的：对于$z = -n$，点$(-n : e^{-n} : 1)$趋于$(1 : 0 : 0)$，而后者不在该集合中。
:::

::: solution exr:acrv-compute
1. 输出为$\wp'^2 - 4 \wp^3 + 4 \wp = 0$和$y^2 - x^5 + 1 = 0$，每种情形都有一个关系式。
2. 有$7 + 4 + 2 = 13$个单项式，其中包含$j = 0, 1, 2$个，以及$2$个关系。它们是$y^2 - x^5 + 1 = 0$及其与$x$的乘积。所有$13$个单项式都位于$L(12 \infty)$中，维数为$12 - 1 = 11$。这至少留下$2$个关系。由@thm:acrv-primitive可知，每个关系都是$y^2 - x^5 + 1$的倍数，只有因子$\alpha + \beta x$能保持次数最多为$12$。
3. $\wp'' = z^{-4} (6 + 6 G_4 z^4 + \cdots)$。取$a = 2$、$b = 4$和$N = 4$，关系式为$\wp'' - 6 \wp^2 + 30 G_4 = 0$，这里即$\wp'' = 6 \wp^2 - 2$。
:::

::: solution exr:acrv-lean
两部分都是对自然数的计算。

```lean
import Mathlib.Tactic.NormNum

example : (4 - 1) * (4 - 2) / 2 = 3 ∧ (5 - 1) * (5 - 2) / 2 - 4 = 2 := by
  norm_num
```
:::
