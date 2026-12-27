---
title: 完备性
---

## 完备簇

第3章的定义只用到乘积，因此对每个簇都适用。若对每个簇$Y$，投影$X \times Y \to Y$都把闭集映成闭集，就称簇$X$是*完备*的。只需检验仿射簇$Y$：$Y$的子集是闭的，当且仅当它与仿射开覆盖的每个集合的交在该集合中是闭的。因此对于拟射影$X$，这就是原来的定义；而射影簇是完备的（@thm:mrat-complete）。

::: proposition prop:vspc-complete (完备簇的像) {lean="none: Mathlib has no complete varieties as spaces with functions, so their closed subsets and images have no statement there"}
设$X$为完备簇。

1. $X$的每一个闭子集都是完备的。
2. 若$\varphi : X \to Y$是到簇$Y$的态射，则$\varphi(X)$在$Y$中是闭集，且$\varphi(X)$是完备的。
3. 若$X$不可约，则$X$上的每一个正则函数都是常数。
:::

::: proof
1. 如果$Z$在$X$中是闭集，则$Z \times Y$的闭子集在$X \times Y$中也是闭集。
2. 集合$\varphi(X)$是$\varphi$的图像在投影$X \times Y \to Y$下的像。由@prop:vspc-separated可知，图像是闭集，所以它的像是闭集。设$T$为簇，$C \subseteq \varphi(X) \times T$为闭集。$C$在$X \times T$中的原像是闭集，并且其在$T$中的像与$C$的像相同。因此这个像是闭集。
3. 一个正则函数是某个态射$X \to \mathbb{A}^1 \subseteq \mathbb{P}^1$。由第2部分可知，其像在$\mathbb{P}^1$中是闭集。它不可约且不包含$\infty$，因此是一个点。
:::

## 簇与射影簇相差多远？

Heisuke Hironaka 发现了维数为$3$的完备光滑簇，它们不是射影的；@exr:vspc-hironaka通过粘合构造出一个例子。但有两个我们不证明的定理说明，这种差别并不大。

*兰兰引理* [@hartshorne1977, 练习 II.4.10]. 设 $X$ 是一个完备不可约的代数簇。则存在一个不可约的射影代数簇 $X'$ 和一个满射 morphism $X' \to X$，该映射在 $X$ 的一个非空开子集上是同构。

*Nagata 定理* [@nagata1962b]。每个簇都同构于某个完备簇的开子集。

对于光滑曲线，完全没有差别。

::: proposition prop:vspc-curves (完备光滑曲线都是射影的) {lean="none: Mathlib has no complete varieties as spaces with functions and no smooth projective curves as such varieties, so this statement is not there"}
设$C$为维数$1$的完备不可约光滑簇。则$C$同构于一条光滑射影曲线。
:::

::: proof
设$K = k(C)$。它是$k$上的有限生成域，超越次数为$1$。由@thm:cdiv-model，存在光滑射影曲线$C'$，满足$k(C') \cong K$。我们把这个同构视为相等。

*一个态射$\varphi : C \to C'$。* 设$U_1, \dots, U_r$为覆盖$C$的非空仿射开集。每个$U_i$都是不可约、光滑的，维数为$1$，且$k(U_i) = K = k(C')$。由@thm:mrat-function-fields，域的相等给出双有理映射$U_i \dashrightarrow C'$；再由@prop:cdiv-extend，这个映射是态射$\varphi_i : U_i \to C'$。在$U_i \cap U_j$上，态射$\varphi_i$和$\varphi_j$对应同一个域同态，因此它们在一个非空开集上一致。由于$C'$是分离的，它们在$U_i \cap U_j$上也一致。合起来就得到态射$\varphi : C \to C'$。它的像稠密，而且由@prop:vspc-complete它是闭集，所以$\varphi$是满射。

*局部环。* 设$p \in C$和$q = \varphi(p)$。则$\mathcal{O}_{C',q} \subseteq \mathcal{O}_{C,p} \subsetneq K$。环$\mathcal{O}_{C',q}$是$K$的离散赋值环。@prop:cdiv-points证明的最后一步表明，不存在严格介于一个离散赋值环及其分式域之间的环。因此$\mathcal{O}_{C,p} = \mathcal{O}_{C',q}$。

*局部逆。* 设$U$是$p$的仿射开邻域，并设$a_1, \dots, a_n$生成环$k[U]$。这些函数属于$\mathcal{O}_{C,p} = \mathcal{O}_{C',q}$，因此它们在$q$的某个开邻域$W$上是正则的。它们满足$U$的方程，因为这可以在$K$中检验。因此它们定义态射$\beta : W \to U \subseteq C$。$k[U]$中的元素在$\beta(q)$处为零，当且仅当它属于$\mathcal{O}_{C',q} = \mathcal{O}_{C,p}$的极大理想；而这又意味着它在$p$处为零。因此$\beta(q) = p$。态射$\varphi \circ \beta$和$\mathrm{id}_W$对应$K$的恒等映射，因此它们在一个非空开集上一致，从而在$W$上也一致。

*结尾。* 假设$\varphi(p) = \varphi(p') = q$，并设$\beta$和$\beta'$是局部逆，满足$\beta(q) = p$和$\beta'(q) = p'$。在$q$附近，它们都对应$K$的恒等映射，因此在一个非空开集上一致。由于$C$是分离的，它们在$q$附近也一致，从而$p = \beta(q) = \beta'(q) = p'$。所以$\varphi$是双射。它的逆在每个点$q$附近是$\beta$，而$\beta$是态射。
:::

都使用了$C$中的两个条件。对于不完整的直线$\mathbb{A}^1$，$\varphi$是包含于$\mathbb{P}^1$之中。如果在外一点将两个$\mathbb{P}^1$的副本粘合，得到一个光滑的预概形，它映射到$\mathbb{P}^1$，且两个点映射到同一个点。

::: check chk:vspc-complete
1. 设$X$是一个既是完备的又是仿射且不可约的概形。证明$X$是一个点。
2. 设$X$和$Y$为完备簇。证明$X \times Y$是完备的。
3. 设$C$是一条完备的不可约光滑曲线，且$p \in C$。为何存在一个非常数的$f \in k(C)$，它在$C \setminus \{ p \}$上正则？
:::
