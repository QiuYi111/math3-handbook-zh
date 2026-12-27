---
title: 复数形式与三角多项式
---

设$C(K, \mathbb{C})$是从$K$到$\mathbb{C}$的连续函数空间，其范数为$\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$。$C(K, \mathbb{C})$的复子代数是指对乘法封闭的复线性子空间。分离点和处处不取零的含义与@def:sw-separates-points中相同。对于复代数，这两个条件还不够。

## 一个不稠密的复代数

设$K = \{ z \in \mathbb{C} : |z| = 1 \}$为单位圆，$A$为多项式$p(z) = \sum_{k=0}^{n} c_k z^k$（复系数，视为$K$上的函数）构成的代数。它包含$1$，且$z$分离点。在$K$上有$\bar z = 1/z$。我们断言：$\bar z$不是$z$中多项式的一致极限。

$z = e^{i\theta}$。对于$k \ge 0$，函数$z^k \cdot z = e^{i(k + 1)\theta} = \cos (k + 1)\theta + i \sin (k + 1)\theta$的实部与虚部在$0$上的积分是$[0, 2\pi]$。因此，$p(z) z$的实部在每个多项式$p$上的积分是$0$。但$\bar z z = 1$在$2\pi$上的积分是。如果$\lVert \bar z - p \rVert_\infty < \varepsilon$，那么$(\bar z - p(z)) z$的实部在每个点上至多为$\varepsilon$，且
$$ 2\pi = \int_0^{2\pi} \operatorname{Re}\big( (\bar z - p(z)) z \big) \, d\theta \le 2\pi \varepsilon . $$
所以对每个多项式$p$都有$\lVert \bar z - p \rVert_\infty \ge 1$。@thm:sw-stone-weierstrass的实数证明在这里失效，是因为对复值$f$，$|f|$等于$\sqrt{f \bar f}$，而$\bar f$不一定属于$A$。

## 复数定理

::: theorem thm:sw-complex (复 Stone-Weierstrass 定理)
设$K$是紧度量空间，$A$是$C(K, \mathbb{C})$的复子代数，且分离点、处处不取零。若对每个$f \in A$都有$\bar f \in A$，则$A$在$C(K, \mathbb{C})$中稠密。
:::

::: proof
设$A_{\mathbb{R}}$为$A$中实值函数构成的集合。它是$C(K)$的实子代数。对$f \in A$，实部和虚部
$$ \operatorname{Re} f = \frac{f + \bar f}{2} , \qquad \operatorname{Im} f = \frac{f - \bar f}{2i} $$
都属于$A_{\mathbb{R}}$，因为$A$对共轭封闭。若$f(x) \ne f(y)$，则$\operatorname{Re} f$或$\operatorname{Im} f$在$x$和$y$处取值不同，所以$A_{\mathbb{R}}$分离点。同理，它也处处不取零。由@thm:sw-stone-weierstrass知，$A_{\mathbb{R}}$在$C(K)$中稠密。

设$h = u + iv \in C(K, \mathbb{C})$，其中$u$和$v$为实值，并设$\varepsilon > 0$。选取$a, b \in A_{\mathbb{R}}$，使$\lVert u - a \rVert_\infty < \varepsilon/2$和$\lVert v - b \rVert_\infty < \varepsilon/2$成立。则$a + ib \in A$，且$\lVert h - (a + ib) \rVert_\infty \le \lVert u - a \rVert_\infty + \lVert v - b \rVert_\infty < \varepsilon$。
:::

::: lean thm:sw-complex
:::

## 三角多项式

::: definition def:sw-trigonometric-polynomial (三角多项式)
次数不超过$n$的**三角多项式**是一个函数
$$ P(\theta) = \sum_{k=-n}^{n} c_k e^{ik\theta} \qquad (\theta \in \mathbb{R}) $$
其中系数$c_k$为复数。用$e^{ik\theta} = \cos k\theta + i \sin k\theta$，它也可写成$a_0 + \sum_{k=1}^{n} (a_k \cos k\theta + b_k \sin k\theta)$；而$P$是实值函数，当且仅当$a_k$和$b_k$都是实数。
:::

::: lean def:sw-trigonometric-polynomial
:::

每个三角多项式都有周期$2\pi$。周期为$2\pi$的函数$f \colon \mathbb{R} \to \mathbb{C}$通过$F(e^{i\theta}) = f(\theta)$在圆上定义一个函数$F$。如果$f$连续，那么$F$也连续。为此，设$C$是$\mathbb{C}$的闭集。集合$F^{-1}(C)$是紧集$\{ \theta \in [0, 2\pi] : f(\theta) \in C \}$在连续映射$\theta \mapsto e^{i\theta}$下的像。因此根据@thm:mcont-compact-image，它是紧集，从而是闭集，故$F$连续。

::: corollary cor:sw-trigonometric (三角多项式的稠密性)
设$f \colon \mathbb{R} \to \mathbb{C}$是周期为$2\pi$的连续函数。对每个$\varepsilon > 0$，存在三角多项式$P$，使对一切$\theta \in \mathbb{R}$都有$|f(\theta) - P(\theta)| < \varepsilon$。如果$f$是实值函数，那么$P$可以取实值。
:::

::: proof
在单位圆$K$上，设$A$是形如$\sum_{k=-n}^{n} c_k z^k$的函数组成的集合。它是复代数，因为$z^j z^k = z^{j + k}$。它包含$1$，函数$z$能区分点，且在$K$上$\overline{z^k} = z^{-k}$，因此$A$对共轭封闭。由@thm:sw-complex，存在$Q \in A$使$\lVert F - Q \rVert_\infty < \varepsilon$。于是$P(\theta) = Q(e^{i\theta})$是三角多项式，满足$|f(\theta) - P(\theta)| < \varepsilon$。如果$f$是实值函数，那么$\operatorname{Re} P$是实三角多项式，且$|f - \operatorname{Re} P| = |\operatorname{Re}(f - P)| < \varepsilon$。
:::

@fig:sw-trigonometric显示了接近三角波的三角多项式；三角波是周期为$2\pi$、在$[-\pi, \pi]$上等于$|\theta|$的函数。

::: figure fig:sw-trigonometric {fig=n3-sw-trigonometric width=0.85}
三角波在$[-\pi, \pi]$上等于$|\theta|$（灰色），图中还有三角多项式$S_1(\theta) = \frac\pi2 - \frac4\pi \cos \theta$和$S_5(\theta) = \frac\pi2 - \frac4\pi \big( \cos \theta + \frac19 \cos 3\theta + \frac1{25} \cos 5\theta \big)$。最大误差为$0.2976$和$0.1052$，出现在拐角$\theta = 0$和$\theta = \pm\pi$处。
:::

@fig:sw-trigonometric中的多项式来自三角波的傅里叶级数，该级数一致收敛。对于一般连续函数$f$，其傅里叶级数可能在某些点发散（@cor:baire-fourier-divergence），因此它的部分和不是@cor:sw-trigonometric中的多项式。部分和的平均确实一致收敛，这是 Lipót Fejér 的一个定理，N8 给出了证明。

::: check chk:sw-complex
1. 把$\cos^3 \theta$写成次数为$3$的三角多项式。
2. 由实系数$a_k$构成的三角多项式集合$\sum_{k=0}^{n} a_k \cos k\theta$是代数吗？它在哪个区间上能区分点？
3. 证明：三角多项式的一致极限具有周期$2\pi$。
:::
