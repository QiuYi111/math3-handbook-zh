---
title: 应用
---

Stone-Weierstrass 定理把一个关于稠密性的问题转化为两个关于点的问题。本节给出四类这样的结论。

## 多个变量

::: corollary cor:sw-several-variables (多元多项式)
设$K$是$\mathbb{R}^n$的紧子集。每个$f \in C(K)$都是$x_1, \dots, x_n$中的多项式在$K$上的一致极限。
:::

::: proof
$n$元多项式构成一个代数，其中包含$1$。如果$x \ne y$在$K$中，那么对某个$j$有$x_j \ne y_j$，且坐标函数$x_j$把$x$与$y$区分开。应用@thm:sw-stone-weierstrass。
:::

同样的论证适用于两个紧度量空间$K$和$L$的乘积；根据@prop:cpt-product-two，该乘积是紧的。形如
$$ \sum_{j=1}^{m} f_j(x) g_j(y) \qquad (f_j \in C(K), \ g_j \in C(L)) $$
的和构成$C(K \times L)$中的一个代数，其中包含$1$。对于$(x, y) \ne (x', y')$，要么$x \ne x'$且乘积$(s, t) \mapsto d(s, x) \cdot 1$能区分这两点，要么$y \ne y'$且$(s, t) \mapsto 1 \cdot d(t, y)$能区分这两点。因此，每个二元连续函数都是这类和的一致极限。@exr:sw-products用这一点来交换积分次序。

## 空间 C(K) 是可分的

::: corollary cor:sw-separable (空间$C(K)$可分)
对于每个紧致度量空间$K$，空间$C(K)$是可分的。
:::

::: proof
由@prop:cpt-separable，空间$K$有可数稠密子集$\{a_1, a_2, \dots\}$。令$\varphi_k(x) = d(x, a_k)$。设$A$是由有限个$\varphi_k$构成且含常数项的多项式组成的代数。它包含$1$。对$x \ne y$，令$r = d(x, y)$，并选取$a_k$使$d(x, a_k) < r/2$。那么$d(y, a_k) \ge r - d(x, a_k) > r/2$，所以$\varphi_k(x) < \varphi_k(y)$。由@thm:sw-stone-weierstrass，$A$在$C(K)$中稠密。

设$A_{\mathbb{Q}}$是$\varphi_k$上系数为有理数的多项式组成的集合。它是可数个可数集的并，因此可数。$A$中每个元素都是$A_{\mathbb{Q}}$中元素的一致极限，因为可以一次把一个系数改动一点，而每个$\varphi_k$在$K$上有界。所以$A_{\mathbb{Q}}$在$C(K)$中稠密。
:::

::: lean cor:sw-separable
:::

有界序列空间$\ell^\infty$是$\mathbb{N}$上有界连续函数的空间$C_b(\mathbb{N})$，它不可分（@thm:mtop-linf-not-separable）。集合$\mathbb{N}$不是紧的，这与@cor:sw-separable一致。对$C[a, b]$，有更短的证明：系数为有理数的多项式稠密（@ex:mtop-separable-spaces）。

## 矩

数$\int_a^b g(x) x^k \, dx$（其中$k = 0, 1, 2, \dots$）称为$g$的矩。

::: proposition prop:sw-moments (连续函数由它的矩唯一确定)
设$g \in C[a, b]$对所有$k \ge 0$满足$\int_a^b g(x) x^k \, dx = 0$。那么$g = 0$。
:::

::: proof
由线性性，对每个多项式$p$都有$\int_a^b g p = 0$。选取多项式$p_n$使$\lVert g - p_n \rVert_\infty \to 0$。那么
$$ \int_a^b g^2 = \int_a^b g (g - p_n) \le (b - a) \lVert g \rVert_\infty \lVert g - p_n \rVert_\infty \to 0 . $$
所以$\int_a^b g^2 = 0$。如果对某个$x_0$有$g(x_0) \ne 0$，则连续函数$g^2$在$x_0$处为正，根据@prop:ri-positive-integral，它的积分为正。所以$g = 0$。
:::

## 指数和

设$C[0, \infty]$是$[0, \infty)$上连续函数$f$构成的空间，这些函数在$\infty$处有有限极限$f(\infty)$，其范数为$\lVert f \rVert_\infty = \sup_{x \ge 0} |f(x)|$。代换$t = e^{-x}$把$[0, \infty)$映到$(0, 1]$上。对$f \in C[0, \infty]$，当$0 < t \le 1$时取$g(t) = f(-\ln t)$，并取$g(0) = f(\infty)$。则$g \in C[0, 1]$，且$\lVert g \rVert_\infty = \lVert f \rVert_\infty$。关于$t$的多项式对应指数和
$$ \sum_{k=0}^{n} c_k e^{-kx} . $$
由关于$g$的 Weierstrass 定理，每个$f \in C[0, \infty]$都是指数和在$[0, \infty)$上的一致极限。@exr:sw-exponentials把这一点用于积分$\int_0^\infty f(x) e^{-sx} \, dx$。

::: check chk:sw-applications
1. 证明$\{ (x, y) : x^2 + y^2 \le 1 \}$是紧的，并给出一个在其连续函数空间中稠密的代数。
2. 设$g \in C[0, 1]$对所有$k \ge 0$满足$\int_0^1 g(x) x^{2k} \, dx = 0$。证明$g = 0$。
3. 在代换$t = e^{-x}$下，$C[0, \infty]$中哪个函数对应$g(t) = t^2$？
:::
