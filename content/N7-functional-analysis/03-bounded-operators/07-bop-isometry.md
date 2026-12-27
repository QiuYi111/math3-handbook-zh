---
title: 等距变换与同构
---

第3.4节求出了对偶空间，求法是在一个保持范数的线性双射意义下。这样的映射使两个赋范空间在所有范数问题上是相同的。

::: definition def:bop-isometric-iso (等距同构)
设$X$和$Y$为赋范空间。一个**等距同构**是线性双射$U \colon X \to Y$，满足$\lVert U x \rVert = \lVert x \rVert$对所有$x \in X$成立。若存在这样的映射，则$X$与$Y$等距同构，记作$X \cong Y$。
:::

::: lean def:bop-isometric-iso
:::

等距同构是常数为$a = b = 1$（@def:bsp-isomorphism）的赋范空间同构。它也是度量空间之间的等距映射（@def:ms-isometry），因为$\lVert U x - U x' \rVert = \lVert x - x' \rVert$。当$X \ne \{0\}$时，$U$和$U^{-1}$的范数都是$1$。到目前为止，我们已有
$$ c_0^* \cong \ell^1 , \qquad (\ell^1)^* \cong \ell^\infty , \qquad (\ell^p)^* \cong \ell^q \ \ (1 < p < \infty) , $$
且$C(K)^*$与$K$上的有符号Radon测度空间等距同构。

## $\ell^2$ 和 $L^2[0, 1]$

一个序列空间和一个函数空间可以是同一个希尔伯特空间。这些函数
$$ u_1 = 1 , \qquad u_{2k} = \sqrt2 \cos(2\pi k x) , \qquad u_{2k+1} = \sqrt2 \sin(2\pi k x) \qquad (k \ge 1) $$
在$L^2[0, 1]$中构成一个正交归一系。它完备，因为三角函数系（@thm:hilb-trig-complete）在变量变换$t = 2\pi x - \pi$后是完备的，由于$\cos nt$和$\sin nt$是$e^{int}$与$e^{-int}$的线性组合。

::: example ex:bop-ell2-l2 (一个等距同构将$\ell^2$映射到$L^2[0, 1]$)
对于$a \in \ell^2$，令$U a = \sum_{n \ge 1} a_n u_n$。由帕塞瓦尔恒等式（@thm:hilb-parseval），级数在$L^2[0, 1]$和$\lVert U a \rVert = \lVert a \rVert_2$中收敛。每个$f \in L^2[0, 1]$都是$f = \sum_n \langle f, u_n \rangle u_n$，因此$f = U a$与$a_n = \langle f, u_n \rangle$，且$U$是满射。所以$U$是等距同构，且$\ell^2 \cong L^2[0, 1]$。对于$f(x) = x$，$\langle f, u_1 \rangle = \frac12$，$\langle f, u_{2k} \rangle = 0$和$\langle f, u_{2k+1} \rangle = -\sqrt2/(2\pi k)$。则$\lVert a \rVert_2^2 = \frac14 + \sum_k 1/(2\pi^2 k^2) = \frac14 + \frac1{12} = \frac13 = \lVert f \rVert^2$。
:::

同样的证明适用于每一个无限维可分希尔伯特空间，对于任意完备正交序列（@thm:hilb-separable）。通过$U$，每个算子$T$在$L^2[0, 1]$上的作用变为算子$U^{-1} T U$在$\ell^2$上的作用，即一个无穷矩阵，其元素为$\langle T u_j, u_i \rangle$。另一个基会得到另一个矩阵。第10章表明，函数$\sqrt2 \sin(n\pi x)$也构成一个完备正交系，以该基表示时，$K$是具有元素$1/(n^2 \pi^2)$的对角矩阵。

空间$L^2[0, 1]$不与$L^1[0, 1]$或$C[0, 1]$等距同构。等距同构保持严格凸性，而$L^2$具有这一性质，其余两个没有（@prop:bsp-not-strictly-convex）。

## 保持范数但不是满射的映射

保持范数的线性映射是一一对应的，但不一定满射。N3将这样的映射称为等距嵌入（@def:ms-isometry）。

::: proposition prop:bop-shift-isometry (这个变换不是满射。)
1. 设$X$为有限维的赋范空间。每一个保持范数的线性映射$T \colon X \to X$都是等距同构。
2. 右移算子$S$在$\ell^2$上保持范数，且不是满射。此外$S^* S = I$，且$S S^*$是投影到闭子空间$\{ x : x_1 = 0 \}$的正交投影。
:::

::: proof
1. 若$T x = 0$，则$\lVert x \rVert = 0$，所以$T$是一对一的。由秩-零度定理，$T$是满射的。
2. 第3.1节表明$S$保持范数，且$e_1$不在其值域中。另外$S^* S x = x$。映射$P = S S^*$将$x_1$替换为$0$，因此$P^2 = P$，其值域是$\{ x : x_1 = 0 \}$，且$x - P x = x_1 e_1$与此值域正交。
:::

::: lean prop:bop-shift-isometry
:::

从有限维到无限维的过渡打破了“一一对应意味着满射”这一规则，即使映射保持范数也是如此。在$L^2[0, 1]$中也出现了同样的情况。映射$(W f)(x) = \sqrt2 f(2x)$作用于$x \le \frac12$，映射$(W f)(x) = 0$作用于$x > \frac12$，由于$\int_0^{1/2} 2 f(2x)^2 \, dx = \int_0^1 f(t)^2 \, dt$，它们都保持范数。其像空间是那些在$(\frac12, 1]$上$0$的函数构成的子空间。

## 酉算子

设$U$是有限维复内积空间上的算子。若它保持内积（@def:cip-unitary），则称它为酉算子（A2）。在希尔伯特空间$H$上，同样的词指满射且保持内积的算子$U \in B(H)$，如第2章所述。标量为实数时，这样的$U$也称为正交算子。由极化恒等式（@prop:cip-polarization）及其实数形式$\langle x, y \rangle = \frac14 (\lVert x + y \rVert^2 - \lVert x - y \rVert^2)$，线性映射保持内积当且仅当它保持范数。所以酉算子是从$H$到其自身的等距同构。

::: example ex:bop-unitary (作用于$L^2[0, 1]$的幺正算子)
反射$(R f)(x) = f(1 - x)$是酉算子，且$R^2 = I$。算子$M_g$在$|g| = 1$几乎处处成立时是酉算子；例如$g = 1$在$[0, \frac12)$上，$g = -1$在$[\frac12, 1]$上。右移算子$S$在$\ell^2$上以及上面的映射$W$都不是酉算子，因为它们不是满射。
:::

## 从矩阵到算子

本章介绍了三个关于矩阵成立、但对算子不成立的事实。一对一的算子未必是满射的。算子的像集未必是闭集。一个泛函未必是有界的，且一个空间的对偶空间可能比该空间更大，例如$C[0, 1]$。其他一些事实则在新的证明下依然成立。$V$的范数仍会在某个测试函数处取得，$I - \lambda V$的逆仍是一个几何级数。

第8至第10章继续这一比较。第8章定义了伴随算子和谱，并证明$V$没有特征值。第9章研究紧算子，例如$V$和$K$，对于这些算子，矩阵理论的大部分内容仍然成立。第10章证明了紧自伴算子的谱定理，该定理对角化了$K$。

::: check chk:bop-isometry
1. 证明$(x_1, x_2, \ldots) \mapsto (x_2, x_1, x_4, x_3, \ldots)$是$\ell^2$上的酉算子。
2. 左移算子$S^*$是$\ell^2$的等距嵌入吗？
3. 求$f = \mathbb{1}_{[0, 1/2]}$和$n = 1, 2, 3$的$\langle f, u_n \rangle$，利用@ex:bop-ell2-l2的系统$u_n$。
:::
