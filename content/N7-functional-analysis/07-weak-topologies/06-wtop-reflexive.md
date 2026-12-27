---
title: 自反性与弱紧性
---

巴拿赫-阿劳戈卢定理给出了对偶空间中的紧性。对于$X$的闭单位球，标准嵌入$J \colon X \to X^{**}$将问题转移到二重对偶空间，即$X^*$的对偶。本节说明$\overline{B}_X$在弱意义下紧当且仅当$X$是自反的（@def:refl-reflexive）。

## 戈尔德斯坦定理

$X^{**}$的弱*拓扑是映射$\xi \mapsto \xi(f)$的初始拓扑，针对$f \in X^*$。在$J(X)$上，这些映射是$J x \mapsto f(x)$。因此，$J$是$X$在弱拓扑下的同胚，映射到$J(X)$在$X^{**}$的弱*拓扑上。从这个意义上说，$X$的弱拓扑就是$X^{**}$的弱*拓扑在$X$上的限制。**Goldstine定理**指出，$X$在这个拓扑下在$X^{**}$中是稠密的，甚至在球内也是稠密的。

::: theorem thm:wtop-goldstine (戈尔德斯坦定理)
设$X$为赋范空间。集合$J(\overline{B}_X)$在$X^{**}$的弱*拓扑下稠密于$\overline{B}_{X^{**}}$。
:::

::: proof
设$D$为$J(\overline{B}_X)$在$X^{**}$中的弱*闭包。它是一个凸集，因为$J(\overline{B}_X)$是凸集，且加法与数量乘法在弱*拓扑下是连续的。由于$\overline{B}_{X^{**}}$是弱*闭集，故$D \subseteq \overline{B}_{X^{**}}$。假设某个$\xi \in \overline{B}_{X^{**}}$不在$D$中。将@eq:wtop-separation应用于范数空间$X^*$的对偶空间$X^{**}$、集合$D$以及点$\xi$。得到一个$f \in X^*$，使得
$$ \xi(f) > \sup_{\eta \in D} \eta(f) \ge \sup_{x \in \overline{B}_X} f(x) = \lVert f \rVert . $$
但 $\xi(f) \le \lVert \xi \rVert \lVert f \rVert \le \lVert f \rVert$。所以 $D = \overline{B}_{X^{**}}$。
:::

::: lean thm:wtop-goldstine
:::

第6章的Helly引理（@lem:refl-helly）是该定理的有限形式。它通过在有限多个函数泛函上用$X$中的一个点来近似$\xi$，仅在范数上产生小的损失，而这些有限个函数泛函给出了$X^{**}$的基本邻域@eq:wtop-basic-star。

$s_n$ 和 @eq:wtop-sums-c0 说明了该定理。$c_0$ 的双对偶是 $\ell^\infty$（@prop:refl-c0-bidual），$b \in \ell^\infty$ 与 $a \in \ell^1 = c_0^*$ 的配对是 $\sum_k a_k b_k$。因此，@eq:wtop-sums-c0 表明 $J s_n \to \mathbf{1} = (1, 1, \ldots)$ 在 $\ell^\infty$ 中弱*收敛。点 $\mathbf{1}$ 位于 $\overline{B}_{\ell^\infty}$ 中，而不位于 $c_0$ 中。@fig:wtop-goldstine 展示了逼近。

::: figure fig:wtop-goldstine {fig=n7-wtop-goldstine width=0.95}
左：单位球$c_0$中点$s_1$、$s_4$和$s_{12}$，以高度为$1$的条形表示于前$n$个位置上，常数序列$\mathbf{1}$以虚线形式呈现，长度为$\ell^\infty$。右：$s_n$与$a_k = 2^{-k}$的配对，趋向于$\sum_k a_k = 1$，即$\mathbf{1}$与$a$的配对。
:::

## 球的弱紧性

::: theorem thm:wtop-reflexive-ball (自反性与球体)
设$X$是巴拿赫空间。

1. $X$是自反的，当且仅当$\overline{B}_X$是弱紧的。
2. 若$X$是自反的，则$X$中的每个有界序列都有弱收敛子列。
:::

::: proof
设$X$是反射的，因此$J(X) = X^{**}$成立。则$J$是$X$在弱拓扑下的同胚，映射到$X^{**}$在弱*拓扑下。它将$\overline{B}_X$映射到$\overline{B}_{X^{**}}$，通过@prop:hahn-bidual-isometry。集合$\overline{B}_{X^{**}}$由@thm:wtop-alaoglu应用于$X^*$可知是弱*紧致的。所以$\overline{B}_X$是弱紧致的。

反过来，设$\overline{B}_X$是弱紧的。则$J(\overline{B}_X)$是弱*紧的，因此是弱*闭的，因为弱*拓扑是Hausdorff的。由@thm:wtop-goldstine可知，它在$\overline{B}_{X^{**}}$中也是弱*稠密的。所以$J(\overline{B}_X) = \overline{B}_{X^{**}}$，且$J$是满射的，因为每个$\xi \in X^{**}$的倍数都位于$\overline{B}_{X^{**}}$中。

对于第2部分，设$(x_n)$有界，并设$Y$为$x_n$张成空间的闭包。$x_n$的有理线性组合在$Y$中稠密，因此$Y$是可分的。由@thm:refl-subspace知它是自反的。所以$Y^{**} = J_Y(Y)$是可分的，由@prop:hahn-dual-separable知$Y^*$也是可分的。将@prop:wtop-sequential应用于可分空间$Y^*$，可得$Y^{**} = (Y^*)^*$中的有界序列$(J_Y x_n)$有一个子列弱*收敛于某个$J_Y y$，且$y \in Y$。因此，对每个$g \in Y^*$，$g(x_{n_k}) \to g(y)$。每个$f \in X^*$限制到某个$g \in Y^*$上，所以$x_{n_k} \rightharpoonup y$在$X$中。
:::

::: lean thm:wtop-reflexive-ball
:::

因此，当$1 < p < \infty$时，在$\ell^p$和$L^p[0, 1]$中，以及在每个希尔伯特空间中，每个有界序列都有弱收敛子列。在$c_0$、$\ell^1$和$C[0, 1]$中，单位球不是弱紧的，因为这些空间不是自反的（@thm:refl-not-reflexive）。在$c_0$中，序列$(s_n)$没有弱收敛子列：若有弱极限$s$，则对每个$k$都应有$s_k = \lim_n e_k(s_n) = 1$。

第2部分的逆命题也成立。**Eberlein-Šmulian定理**指出：Banach空间的子集$A$是弱紧的，当且仅当$A$中的每个序列都有子列弱收敛到$A$中的某点 [@brezis2011，第3章]。它的证明更难，因为有界集上的弱拓扑未必可度量化。

## 直接法

在$\mathbb{R}^m$的闭有界集上，连续函数有最小值。在自反空间中，弱紧性与@cor:wtop-lower-semicontinuous对凸函数给出相同结论。这就是变分法中的直接方法。

::: proposition prop:wtop-direct-method (直接法)
设$X$是自反Banach空间，$A \subseteq X$非空、闭且凸，$\varphi \colon A \to \mathbb{R}$凸且连续。若$A$无界，设当$\lVert x \rVert \to \infty$时（$A$中），$\varphi(x) \to \infty$。则$\varphi$在$A$上有最小值。
:::

::: proof
设$m = \inf_A \varphi$，允许$m = -\infty$，并取$x_n \in A$使$\varphi(x_n) \to m$。序列$(x_n)$有界：若$A$无界，则满足$\lVert x_n \rVert \to \infty$的子列会有$\varphi(x_n) \to \infty$。由@thm:wtop-reflexive-ball，有子列弱收敛到某个$x$。由@cor:wtop-lower-semicontinuous，$x \in A$且$\varphi(x) \le \liminf_k \varphi(x_{n_k}) = m$。所以$m$是有限的，且$\varphi(x) = m$。
:::

::: lean prop:wtop-direct-method
:::

增长条件是N2中的强制条件。对$a \in X$，函数$\varphi(x) = \lVert x - a \rVert$凸且连续，并在无穷远处增长。所以在自反空间中，每个非空闭凸集$A$都有到$a$的最近点。在$C[0, 1]$中，该空间不是自反的，@prop:refl-no-nearest给出了一个闭子空间，它到某个函数没有最近点。

::: check chk:wtop-reflexive
1. 在@thm:wtop-goldstine中，设$X$为有限维的。定理说明了什么？
2. $\ell^1$中的序列$(e_n)$有弱收敛子列吗？$\overline{B}_{\ell^1}$是弱紧的吗？
3. 设$\varphi(x) = \lVert x \rVert^2 - 2 x_1$定义在$\ell^2$上。求它的最小值以及取得最小值的点。
:::
