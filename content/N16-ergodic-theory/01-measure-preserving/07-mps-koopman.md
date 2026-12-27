---
title: 系统的算子
---

映射$f \mapsto f \circ T$是线性的，无论$T$是什么。本节中$L^2 = L^2(X, \mu)$是复函数空间，内积为$\langle f, g \rangle = \int f \overline{g} \, d\mu$。

::: definition def:mps-koopman (库普曼算子)
系统$(X, \mathcal{B}, \mu, T)$的**库普曼算子**是$U_T : L^2 \to L^2$，$U_T f = f \circ T$。
:::

由@prop:mps-integral可知，它在函数类及$\langle U_T f, U_T g \rangle = \langle f, g \rangle$上是良定义的。因此$U_T$是一个等距映射。对于旋转和环面映射，我们已完全了解其性质，因为其将波映为波：

- 对于旋转角度$\alpha$、$U_T e_n = e^{2 \pi i n \alpha} e_n$的情况，每个波都是本征函数；
- 对于倍增映射，$U_T e_n = e_{2n}$；
- 对于矩阵为$A$的猫映射，$U_T e_k = e_{A^{\mathsf T} k}$。

第一个和第三个算子将波的基置换，只差模为$1$的因子，因此它们是酉算子。第二个算子不是满射，因为$e_1$与它的值域正交。如果区间映射保持$m$，则由@prop:mps-transfer得$\langle U_T f, g \rangle = \langle f, \mathcal{L} g \rangle$，因此$\mathcal{L}$是$U_T$的伴随算子。对于倍增映射，$\mathcal{L} g(y) = \frac12 \left( g(\frac y2) + g(\frac{y+1}{2}) \right)$。

::: proposition prop:mps-koopman (酉算子与可逆性)
1. 如果$T$在零测集意义下可逆，则$U_T$是酉算子。
2. 若$(X, \mathcal{B}, \mu)$是标准的，且$U_T$是酉算子，则$T$在零测集意义下可逆。
:::

第二部分需要一条关于逆映射的引理。

::: lemma lem:mps-inverse (可测的逆映射)
设$X_0$是紧度量空间$K$中的一个博雷尔子集，$\mu$是其博雷尔集上的有限测度。设$\theta : X_0 \to L$是到紧度量空间$L$的博雷尔可测一一映射。则存在博雷尔集$X_1 \subseteq X_0$，满足$\mu(X_0 \setminus X_1) = 0$，使得$\theta(X_1)$是博雷尔集，且$\theta^{-1} : \theta(X_1) \to X_1$是博雷尔可测的。
:::

::: proof
设$y_1, y_2, \dots$在$L$中稠密，$d$是$L$的度量。映射$\theta$在集合$C$上连续，当且仅当所有函数$h_j(x) = d(\theta(x), y_j)$在$C$上连续。事实上，取$x_n \to x$∈$C$，选$j$满足$h_j(x) < \varepsilon$。则对充分大的$n$，有$h_j(x_n) < \varepsilon$，且$d(\theta(x_n), \theta(x)) < 2 \varepsilon$。

固定$n$。由@prop:rmk-lusin，每个$h_j$（在$X_0$外取值为$0$）在$K$上除一个测度小于$2^{-n-j}$的集合外等于一个连续函数。因此所有$h_j$都在一个博雷尔集上连续，该集合在$X_0$中的补集测度小于$2^{-n}$。由@thm:rmk-regular，它包含紧集$C_n$，且$\mu(X_0 \setminus C_n) < 2^{-n}$。令$K_n = C_1 \cup \dots \cup C_n$。映射$\theta$在$K_n$上连续，因为它在该并集所分出的有限个闭集上都连续。集合$X_1 = \bigcup_n K_n$在$X_0$中具有满测度。

设$F \subseteq K$为闭集。则$\theta(F \cap X_1) = \bigcup_n \theta(F \cap K_n)$是可数个紧集的并，因此是博雷尔集。对于$F = K$，这就是第一个结论。集合$\theta(F \cap X_1)$是$F \cap X_1$在$\theta^{-1}$下的原像，而集合$F \cap X_1$生成$X_1$的博雷尔集。所以$\theta^{-1}$是可测的。
:::

根据卢辛与苏思林的一个定理，每个博雷尔集在一对一的博雷尔映射下的像仍是博雷尔集 [@kechris1995]。我们并不需要这个更强的结果。

::: proof (@prop:mps-koopman的)
1. $T$在$X'$上的逆$S$保持$\mu$，因此$U_S$有定义，且$U_T U_S = U_S U_T = 1$。有逆的等距算子称为酉算子。
2. 设$B_1, B_2, \dots$是$\mathcal{B}$中的集合序列，它能分离$X$中的点。算子$U_T$是满射，因此对每个$n$，存在函数$f_n$使$f_n \circ T = 1_{B_n}$几乎处处成立。令$X_0$为所有这些等式成立的集合，其测度为$1$。若$x, x' \in X_0$且$Tx = Tx'$，则$x$和$x'$属于同一个集合$B_n$，所以$x = x'$。因此$T$在$X_0$上是一一的。由@lem:mps-inverse，存在集合$X_1 \subseteq X_0$，其测度为$1$，使得$TX_1$可测，且$T : X_1 \to TX_1$有可测的逆映射$S$。

   对可测集$E \subseteq X_1$，集合$TE = S^{-1}E$可测，且$\mu(TE) = \mu(T^{-1}(TE)) = \mu(E)$，因为$T^{-1}(TE) \cap X_1 = E$。所以$TX_1$的测度为$1$，且$S$保持$\mu$。令$Z_0 = X_1 \cap TX_1$，$Z_{k+1} = Z_k \cap T^{-1}Z_k \cap S^{-1}Z_k$。所有这些集合的测度均为$1$，$X' = \bigcap_k Z_k$也是。若$x \in X'$，则$Tx$和$Sx$同属于每个$Z_k$，因而属于$X'$。在$X'$上有$S(Tx) = x$和$T(Sx) = x$。所以$T$是$X'$上的双射，其逆映射$S$可测。
:::

没有“标准”这个条件，第二部分不成立。令$X = \{0, 1\}$，其中$\mathcal{B} = \{ \emptyset, X \}$且$\mu(X) = 1$，并令$T$为到$0$的常值映射。它是可测的，且保持$\mu$。空间$L^2$中只有常函数，所以$U_T = 1$是酉算子。但测度为$1$的集合只有$X$，而$T$在它上面不是一一的。

::: check chk:mps-koopman
1. 设$T$为二倍映射。计算$\mathcal{L} e_n$在$n$为偶数和奇数时的值。
2. 证明$U_T(fg) = U_T f \cdot U_T g$对有界$f$和$g$成立。算子$-U_T$是Koopman算子吗？
3. $U_T$对单边和双边伯努利移位是否是幺正的？
:::
