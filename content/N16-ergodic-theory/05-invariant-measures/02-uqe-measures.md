---
title: 不变测度的集合
---

设$M(X, T)$为作用在$X$上的Borel概率测度$\mu$的集合，这些测度满足$T$，因此有$T_*\mu = \mu$。它们是N10的不变积分。

::: proposition prop:uqe-integrals (测度与积分)
设$X$为紧度量空间，$T : X \to X$为连续函数。对$\mu \in M(X, T)$，定义$J_\mu(f) = \int f \, d\mu$，其中$f \in C(X)$。映射$\mu \mapsto J_\mu$是从$M(X, T)$到$T$的不变积分集合的双射。因此，$T$是唯一遍历的，当且仅当$M(X, T)$只有一个元素。
:::

::: proof
每一个$J_\mu$都是一个不变积分。反之，设$J$是一个不变积分。由@thm:rmk-riesz可知，存在唯一的Radon测度$\mu$，满足$J = J_\mu$，且$\mu(X) = J(1) = 1$。每个$X$上的Borel概率测度都是Radon测度（@thm:rmk-regular）。由@prop:mps-integral可知，只需检验连续函数，因此$T$保持$\mu$。
:::

一个概率测度序列若每个$f \in C(X)$的积分收敛到$\int f \, d\mu$，则称其弱收敛于$\mu$。这是作用在函数$J_\mu$上的弱星拓扑，其中由度量@prop:wtop-sequential给出。

::: proposition prop:uqe-set (集合的形状)
设$X$为紧致度量空间，$T : X \to X$为连续函数。集合$M(X, T)$非空且凸，并且在弱收敛意义下是紧致的。
:::

::: proof
它非空，由@prop:wtop-invariant-measure可知；它为凸集，因为$T_*$是线性的。设$\mu_n \in M(X, T)$。函数泛函$J_{\mu_n}$的范数为$1$，因此存在一个子列在弱*意义下收敛到一个泛函$J$（@prop:wtop-sequential）。该泛函为正，且满足$J(1) = 1$，极限下$J(f \circ T) = J(f)$成立。所以$J$是一个不变积分，其测度属于$M(X, T)$，由@prop:uqe-integrals可知。
:::

::: example ex:uqe-square (一个区间的映射图)
设 $Tx = x^2$ 在 $[0, 1]$ 上。我们断言 $M(X, T) = \{ (1 - s) \delta_0 + s \delta_1 : 0 \le s \le 1 \}$。$T$ 保持这些测度，因为 $0$ 和 $1$ 是固定的。设 $\mu \in M(X, T)$ 和 $f \in C[0, 1]$。对于 $x < 1$，有 $T^n x = x^{2^n} \to 0$。由控制收敛定理，$\int f \, d\mu = \int f \circ T^n \, d\mu$ 趋于 $f(0) \, \mu([0, 1)) + f(1) \, \mu(\{1\})$。因此 $\mu = (1 - s)\delta_0 + s\delta_1$ 且 $s = \mu(\{1\})$。只有这段区间的两个端点是遍历的。
:::

@fig:uqe-simplex展示了一个三角形，而不是一条线段。

::: figure fig:uqe-simplex {fig=n16-uqe-simplex width=0.95}
一张具有两个不动点$a, b$和一个周期轨道$\{c, d\}$的图。左图：该映射。右图：其不变测度构成一个三角形，顶点为$\delta_a$、$\delta_b$和$\frac12(\delta_c + \delta_d)$。点上的条形表示该点在$a$、$b$以及周期轨道上的权重。
:::

一个凸集的顶点是极点：它不能被$s\nu_1 + (1 - s)\nu_2$与$0 < s < 1$以及集合中两个不同的点$\nu_1, \nu_2$表示。而$\nu \ll \mu$意味着$\mu$的每一个零测集都是$\nu$之一。

::: lemma lem:uqe-continuous (任何测度之下均无更小的遍历测度)
设$\mu, \nu$是可测空间上的概率测度，且均由可测映射$T$保持。若$\mu$是遍历的且$\nu \ll \mu$，则$\nu = \mu$。
:::

::: proof
设$B$可测。由@thm:bkh-birkhoff知，$A_N 1_B \to \mu(B)$几乎处处成立于$\mu$，故也成立于$\nu$。$A_N 1_B$在$\nu$上的积分是$\nu(B)$，因为$T$保持了$\nu$。由控制收敛定理得$\nu(B) = \mu(B)$。
:::

::: theorem thm:uqe-extreme (极值点就是遍历测度。)
设$X$为紧致度量空间，$T : X \to X$连续，可逆与否不作要求。

1. 一个测度$\mu \in M(X, T)$是遍历的，当且仅当它是$M(X, T)$的一个极点。
2. 两个不同的遍历测度$\mu, \nu \in M(X, T)$互为奇异。
:::

::: proof
1. 假设$\mu$不是遍历的。那么存在一个贝氏集$A$，满足$T^{-1}A = A$和$0 < \mu(A) < 1$。令$s = \mu(A)$。令$\nu_1(B) = \frac1s \mu(A \cap B)$和$\nu_2(B) = \frac{1}{1 - s} \mu(B \setminus A)$。由于$A \cap T^{-1}B = T^{-1}(A \cap B)$，映射$T$保持$\nu_1$，同样也保持$\nu_2$。它们在$A$上不同，且$\mu = s\nu_1 + (1 - s)\nu_2$，所以$\mu$不是极值的。
现在设$\mu$是遍历的，设$\mu = s\nu_1 + (1 - s)\nu_2$满足$0 < s < 1$和$\nu_1, \nu_2 \in M(X, T)$。则有$\nu_1 \ll \mu$和$\nu_2 \ll \mu$，且由@lem:uqe-continuous得$\nu_1 = \mu = \nu_2$。因此$\mu$是极值的。
2. 存在一个博雷尔集 $B$，具有 $\mu(B) \ne \nu(B)$。设 $E$ 为满足 $x$ 的博雷尔集，且具有 $A_N 1_B(x) \to \mu(B)$。由 @thm:bkh-birkhoff 得 $\mu(E) = 1$。对于几乎每一个 $x$，关于 $\nu$，极限为 $\nu(B)$，因此 $\nu(E) = 0$。
:::

::: corollary cor:uqe-one-ergodic (一个遍历测度就够了)
设$X$为紧度量空间，$T : X \to X$为连续函数。则$T$在$M(X, T)$中存在一个遍历测度。若仅有一个，则$M(X, T)$仅含一个元素。
:::

::: proof
由@prop:uqe-set可知，具有$\mu \in M(X, T)$的函数泛函$J_\mu$在$C(X)^*$中构成一个非空凸集，且在弱*拓扑下是紧致的。根据克雷因与米林的定理（@thm:wtop-krein-milman），该集合是其极值点凸包的闭包。由@thm:uqe-extreme可知，这些极值点就是遍历测度。若仅存在一个这样的测度，则其凸包为一个点。
:::

所以，一个单调遍历映射对其唯一的测度是遍历的，这解释了它的名称。

::: check chk:uqe-measures
1. 求 $M(X, T)$ 在 $Tx = \frac x2$ 上关于 $[0, 1]$，以及三点集合的恒等式。
2. 设$\mu, \nu$是$T$的两个不同的遍历测度。$\frac12(\mu + \nu)$是否是遍历的？指出一个不变集来判断这一点。
3. 二倍映射保持$m$和$\delta_0$。给出一个集合$E$，具有$m(E) = 1$和$\delta_0(E) = 0$，如@thm:uqe-extreme的第2部分所述。
:::
