---
title: 石-Čech紧化
---

第六章把石-切赫紧化$\beta X$构造为立方体$[0, 1]^J$中$X$的闭包（@prop:adj-stone-cech）。本节用@thm:aft-general证明它存在，不用立方体。所需的输入是蒂科诺夫定理，以及一个关于大小的界：一个具有给定大小稠密子集的豪斯多夫空间有多大。

## 紧豪斯多夫空间是完备的

设$\mathsf{CHaus}$是$\mathsf{Top}$中由紧豪斯多夫空间构成的满子范畴，其包含函子为$I \colon \mathsf{CHaus} \to \mathsf{Top}$。

::: proposition prop:aft-compact-complete (紧豪斯多夫空间的极限)
范畴$\mathsf{CHaus}$是完备的，且$I$保持极限。
:::

::: proof
设$(K_i)_{i \in J}$是一族紧豪斯多夫空间。由蒂科诺夫定理（@thm:tych-tychonoff），乘积空间$\prod_i K_i$是紧的。它是豪斯多夫空间。两点$y \ne z$在某个$i$处不同。若$U$和$V$分别是$y_i$和$z_i$在$K_i$中的不相交开邻域，则$\pi_i^{-1}(U)$和$\pi_i^{-1}(V)$分别是$y$和$z$的不相交开邻域。它是$\mathsf{Top}$中的乘积（@thm:lim-top），因而也是满子范畴$\mathsf{CHaus}$中的乘积。

设$f, g \colon K \to L$是紧豪斯多夫空间之间的连续映射。它们在$\mathsf{Top}$中的等化子是$E = \{ x \in K : f(x) = g(x) \}$，带有子空间拓扑。它是连续映射$x \mapsto (f(x), g(x))$（映入$L \times L$）下对角线$\{ (y, y) : y \in L \}$的原像。由于$L$是豪斯多夫空间，对角线是闭集，所以$E$在$K$中是闭集。于是由@thm:tcpt-closed-subset可知$E$是紧的，而作为$K$的子空间，它也是豪斯多夫空间。因此$E$是$\mathsf{CHaus}$中的等化子。

由@thm:lim-products-equalizers可知，$\mathsf{CHaus}$是完备的，其中每个极限都由乘积和等化子构造，而这些在$\mathsf{Top}$中相同。因此$I$保持极限。
:::

::: lean prop:aft-compact-complete
:::

豪斯多夫条件用了两次：一次用于对角线是闭集，另一次用于大小的界。由蒂科诺夫定理，非豪斯多夫的紧空间也有相同的乘积，但映入非豪斯多夫空间的两个映射的等化子不一定闭。

## 大小的上界

@fig:aft-stone-cech展示了导出解集的两个事实。映入紧豪斯多夫空间的映射经过其像的闭包分解。一个具有稠密集$D$的豪斯多夫空间并不会比$D$大太多。

::: figure fig:aft-stone-cech {fig=f6-aft-stone-cech width=0.95}
映入紧豪斯多夫空间且像稠密的映射，以及它的大小的界。左图：映入紧豪斯多夫空间的连续映射$f \colon X \to K$经过$f(X)$的闭包$K'$分解，该闭包是紧豪斯多夫空间，且$f(X)$在其中稠密。右图：为什么$K'$不会太大。具有稠密集$D$的豪斯多夫空间中的两点$y$和$z$有不相交的开邻域$U$和$V$，而它们的迹$U \cap D$和$V \cap D$把它们区分开。所以$y \mapsto \{U \cap D : U \text{ an open set that contains } y\}$是单射，该空间至多有$2^{2^{|D|}}$个点。程序取至多$4$个点上的每个拓扑，以及每个稠密集$D$。当空间是豪斯多夫空间时，它检验该映射是单射；在不是豪斯多夫空间的情形中，它找到了谢尔宾斯基空间和$2$点的不分明空间。
:::

::: lemma lem:aft-dense-bound (豪斯多夫空间的大小)
设$Y$是豪斯多夫空间，$D$是其中的稠密子集。则$|Y| \le 2^{2^{|D|}}$。
:::

::: proof
对$y \in Y$，令$\tau(y) = \{ U \cap D : U \text{ open}, \ y \in U \}$，即$D$的一些子集构成的集合。于是$\tau$是映射$Y \to \mathcal{P}(\mathcal{P}(D))$，只需证明$\tau$是单射。

设 $y \ne z$，且设 $U \ni y$ 和 $V \ni z$ 为不相交的开集。则 $U \cap D \in \tau(y)$。假设 $U \cap D \in \tau(z)$，所以 $U \cap D = W \cap D$ 对某个开集 $W \ni z$ 成立。开集 $W \cap V$ 包含 $z$，因此与稠密集 $D$ 在某点 $d$ 相交。于是 $d \in W \cap D = U \cap D$，所以 $d \in U \cap V$，这是空集。因此 $U \cap D \notin \tau(z)$，且 $\tau(y) \ne \tau(z)$。
:::

::: lean lem:aft-dense-bound
:::

Hausdorff条件是必需的。任意大小的不可分空间$Y$中，每个$y \in Y$都有稠密子集$\{y\}$，且$\tau$为常数。程序@fig:aft-stone-cech找出最小的此类反例：具有$2$个点的不可分空间，以及具有开集$\varnothing$、$\{1\}$、$\{0, 1\}$和$D = \{1\}$的Sierpiński空间$\{0, 1\}$。

## 紧致化

::: proposition prop:aft-stone-cech (用一般定理构造石-切赫紧化)
包含函子$I \colon \mathsf{CHaus} \to \mathsf{Top}$有左伴随$\beta$。
:::

::: proof
由@prop:aft-compact-complete可知，$\mathsf{CHaus}$是完备的，且$I$保持极限。设$X$是空间，$\kappa = 2^{2^{|X|}}$，并设$M$是一个集合，$|M| = \kappa$。令$\Sigma$是形如$(K, f)$的对的集合，其中$K$是紧豪斯多夫空间，其底层集合是$M$的子集，且$f \colon X \to K$是连续映射。由于$A \subseteq M$上的拓扑是$\mathcal{P}(A)$的子集，$\Sigma$是一个集合。

设$g \colon X \to L$是映入紧豪斯多夫空间的连续映射。设$L'$是$g(X)$在$L$中的闭包。由@thm:tcpt-closed-subset可知它是紧的，作为子空间也是豪斯多夫的，且$g(X)$在$L'$中稠密。由@lem:aft-dense-bound得$|L'| \le 2^{2^{|g(X)|}} \le \kappa$。用双射$\beta'$把$L'$的拓扑搬到$M$的一个子集上，令搬到的子集为$K$，并令$f = \beta' \circ g$。则$(K, f) \in \Sigma$，且$g$是$f$后接同胚$K \to L'$和包含映射$L' \to L$。因此$\Sigma$是$X$处的解集，而@thm:aft-general给出左伴随。
:::

::: lean prop:aft-stone-cech
:::

由@thm:adj-unique可知，这个$\beta X$在同胚意义下就是@prop:adj-stone-cech的空间，且这个同胚是唯一的并保持来自$X$的映射。两个证明使用不同的工具。第六章的证明需要区间$[0, 1]$以及映入它的映射，并给出一个具体模型。这里的证明只需要蒂科诺夫定理和@lem:aft-dense-bound，区间不出现。@sec:aft-special用特殊函子伴随定理给出第三个证明，其中区间再次作为余分离子出现。

三个实例展示了单位$\eta_X \colon X \to \beta X$的作用。

1. 若$X$是紧豪斯多夫空间，则$X$的恒等映射是从$X$到$I$的万有箭头，因为$I$是满的。所以由@thm:adj-unique可知，$\eta_X$是同胚。
2. 若$X$是完全正则的，例如度量空间，则$\eta_X$是嵌入到稠密子空间上的嵌入。这就是 G1 第 9 章的紧化。
3. 如果$X$是 2 点的不分明空间，那么从$X$到豪斯多夫空间的每个连续映射都是常值映射。所以$\beta X$是单点。

::: check chk:aft-stone-cech
1. 给出一个不是 Hausdorff 的紧空间，以及两个映射到该空间的连续函数，其相等子集不是闭集。
2. 兰兰以离散拓扑定义$X = \mathbb{N}$。@lem:aft-dense-bound对$|\beta \mathbb{N}|$给出了什么界限？
3. 设$X$为谢尔宾斯基空间。描述$\beta X$。
:::
