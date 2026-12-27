---
title: 单位分解的用途
---

单位分解把局部构造变成全局构造。本节介绍本书其余部分用到的四种用途：闭集上的隆起函数、光滑函数的延拓、穷竭函数，以及把闭集表示为零点集。最后我们考察哪些对象可以粘合，哪些不能。

## 闭集的隆起函数

::: proposition prop:pou-cutoff (隆起函数的存在性)
设$M$是光滑流形，$A \subseteq M$是闭集，$U \supseteq A$是开集。则存在$A$的隆起函数，其支集在$U$内。特别地，若$A$和$B$是不相交的闭集，则存在光滑函数$\psi \colon M \to [0, 1]$，使得在$A$上$\psi = 1$，在$B$上$\psi = 0$。
:::

::: proof
开集$U$和$M \setminus A$覆盖$M$。取从属于该覆盖的光滑单位分解$(\psi_U, \psi_0)$，由@thm:pou-partition-exists给出，并令$\psi = \psi_U$。则$\operatorname{supp} \psi \subseteq U$。在$A$上有$\psi_0 = 0$，因为$\operatorname{supp} \psi_0 \subseteq M \setminus A$，所以$\psi = 1 - \psi_0 = 1$。对于第二个结论，取$U = M \setminus B$。
:::

::: lean prop:pou-cutoff
:::

这是G1中Urysohn引理的光滑版本。在Mathlib中，它就是`exists_contMDiffMap_zero_one_of_isClosed`（@exr:pou-lean）。

## 延拓光滑函数

在闭集上的函数$A \subseteq M$在$A$上光滑，当且仅当每个点$p \in A$都有一个开邻域$W_p$位于$M$内，并存在一个在$W_p$上定义的光滑函数，它在$A \cap W_p$上与$f$一致。对于闭子流形而言，这等价于$f$作为流形映射的光滑性，由第三章的切片坐标可得。

::: proposition prop:pou-extension (光滑函数的延拓) {lean="none: this library has smooth partitions of unity, but not this result"}
设$A \subseteq M$为闭集，$f \colon A \to \mathbb{R}^k$在$A$上光滑，$U \supseteq A$为开集。则存在光滑函数$F \colon M \to \mathbb{R}^k$，使得在$A$上$F = f$，且$\operatorname{supp} F \subseteq U$。
:::

::: proof
对每个$p \in A$，选择$W_p$以及$W_p$上的光滑函数$\tilde{f}_p$，它在$A \cap W_p$上与$f$一致。我们可以把$W_p$换成$W_p \cap U$。集合$W_p$、$p \in A$和$M \setminus A$构成$M$的开覆盖。取从属于它的光滑单位分解$(\psi_p)_{p \in A}$、$\psi_0$，并令
$$ F = \sum_{p \in A} \psi_p \tilde{f}_p , $$
其中每一项在$W_p$外都为$0$。根据支集的粘合规则，每一项在$M$上光滑；又因和是局部有限的，所以$F$光滑。当$\psi_p(x) \ne 0$时，有$x \in A$、$\psi_0(x) = 0$和$\tilde{f}_p(x) = f(x)$，故$F(x) = \sum_p \psi_p(x) f(x) = f(x)$。函数$F$的支集包含在各$\psi_p$的支集之并中；由局部有限性，该并集是闭集，并且包含在$U$中。
:::

集合$A$必须是闭集。在非闭的$A = (0, \infty) \subseteq \mathbb{R}$上，光滑函数$f(x) = 1/x$没有到$\mathbb{R}$的连续延拓。

## 穷竭函数

::: definition def:pou-exhaustion (穷竭函数)
若连续函数$f \colon M \to \mathbb{R}$的每个下水平集$f^{-1}\big( (-\infty, c] \big)$$c \in \mathbb{R}$都是紧集，则称它为**穷竭函数**。
:::

::: lean def:pou-exhaustion
:::

在紧流形上，每个连续函数都是穷竭函数。在$\mathbb{R}^n$上，$f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$是穷竭函数，其下水平集是闭球。在开区间$(0, 1)$上，$f(x) = 1/x + 1/(1 - x)$是穷竭函数：它在两端都趋于$\infty$。穷竭函数在$M$的远处取值很大。它衡量一个点到某个固定紧集有多远，尽管$M$上没有距离。

穷竭函数就是G1意义下的真映射（@def:tcpt-proper）。紧集$K \subseteq \mathbb{R}$包含在某个$(-\infty, c]$中，因此$f^{-1}(K)$是紧集$f^{-1}\big( (-\infty, c] \big)$的闭子集，所以是紧的。反过来需要下界条件：有下界的真映射是穷竭函数。函数$x \mapsto x$在$\mathbb{R}$上是真映射，但不是穷竭函数，因为$(-\infty, 0]$不是紧集。函数$x \mapsto e^x$不是真映射，因为$[0, 1]$的原像是$(-\infty, 0]$。

::: proposition prop:pou-exhaustion (穷竭函数的存在性) {lean="none: this library has smooth partitions of unity, but not this result"}
每个光滑流形$M$都有一个光滑的穷竭函数$f \colon M \to [1, \infty)$。
:::

::: proof
如同证明@lem:pou-compact-exhaustion时一样，存在可数多个开集$V_1, V_2, \dots$，它们有紧闭包并覆盖$M$。取从属于$(V_j)$的光滑单位分解$(\psi_j)$，并令
$$ f = \sum_{j \ge 1} j \, \psi_j . $$
这个和是局部有限的，所以$f$光滑，且$f \ge \sum_j \psi_j = 1$。令$c \in \mathbb{R}$，取整数$N \ge c$。若$p \notin \bar{V}_1 \cup \dots \cup \bar{V}_N$，则对$j \le N$有$\psi_j(p) = 0$，所以$f(p) = \sum_{j > N} j \psi_j(p) \ge (N + 1) \sum_{j > N} \psi_j(p) = N + 1 > c$。于是下水平集$f^{-1}\big( (-\infty, c] \big)$包含在紧集$\bar{V}_1 \cup \dots \cup \bar{V}_N$中。由于$f$连续，它还是闭集，所以是紧的。
:::

光滑穷竭函数的下水平集$f^{-1}\big( (-\infty, j] \big)$构成一个紧穷竭，而@sec:pou-sard中的Sard定理将使几乎所有水平值的边界光滑。@sec:pou-whitney利用穷竭函数，把非紧流形嵌入为$\mathbb{R}^N$的闭子集。

## 闭集作为零点集

在$\mathbb{R}$上，闭集可以是不规则的，比如Cantor集。不过，每个闭集都是某个光滑函数的零点集。

::: proposition prop:pou-zero-set (闭集是零点集)
设$A$是光滑流形$M$的闭子集。则存在光滑函数$f \colon M \to [0, 1]$，满足$f^{-1}(0) = A$。
:::

::: proof
先设$M = \mathbb{R}^n$，并令$W = \mathbb{R}^n \setminus A$。开集$W$是可数多个开球$B_j = B_{r_j}(\mathbf{a}_j)$的并，例如中心和半径均为有理数且包含在$W$中的球。令$b_j(\mathbf{x}) = g\big( r_j^2 - \lVert \mathbf{x} - \mathbf{a}_j \rVert^2 \big)$，其中$g$是@eq:pou-flat中的平坦函数。它是光滑的，在$B_j$上为正，在$B_j$外为$0$。令$c_j$为$b_j$的阶数不超过$j$的所有偏导数的绝对值的最大值；它是有限的，因为这些导数都连续，且在紧球$\bar{B}_j$外为零。令
$$ f = \sum_{j \ge 1} \frac{b_j}{2^j (1 + c_j)} . $$
对每个多重指标$\alpha$，各项偏导数$\partial^\alpha$的级数从$j = \lvert \alpha \rvert$起受$\sum 2^{-j}$控制，所以一致收敛。逐变量应用@thm:uniform-limit-derivative，可知$f$光滑，且其导数是各项导数之和。函数$f$恰好在各$B_j$的并集上为正，该并集就是$W$。此外$f \le \sum 2^{-j} \le 1$。

现在设$M$是一个流形。取$M$的一个开覆盖，由坐标卡的定义域$(U_i, \varphi_i)$组成，并取一个从属于它的光滑单位分解$(\psi_i)$。集合$\varphi_i(U_i \setminus A)$是$\mathbb{R}^n$中的开集，所以第一步给出一个光滑的$f_i \colon \mathbb{R}^n \to [0, 1]$，它恰好在这个集合上为正。令$f = \sum_i \psi_i \, (f_i \circ \varphi_i)$，其中每一项在$U_i$外都设为$0$。它是光滑的，取值在$[0, 1]$中。若$p \in A$，则每一项在$p$处都为零。若$p \notin A$，则某个$\psi_i(p) > 0$，于是$p \in U_i \setminus A$且$f_i(\varphi_i(p)) > 0$。因此$f(p) > 0$。
:::

::: lean prop:pou-zero-set
:::

在流形上，闭集恰好是光滑函数的零点集。解析函数的零点集要特殊得多：在$\mathbb{R}$上，它们要么是离散的，要么是整个$\mathbb{R}$。

## 粘合

一个划分单位将局部对象粘合在一起，当这些对象可以按照$[0, 1]$中的权重相加时，我们希望的性质在这种求和下保持不变。第七章利用这一性质来构建一个黎曼度量，即在每个切空间上定义一个内积，并且该内积随点的变化是光滑的。在一个坐标图$(U_\alpha, \varphi_\alpha)$中，我们有内积$\mathbb{R}^n$，它通过$d(\varphi_\alpha)_p$被带到$T_pM$。称之为$\langle \cdot, \cdot \rangle_\alpha$。然后
$$ \langle v, w \rangle_p = \sum_\alpha \psi_\alpha(p) \, \langle v, w \rangle_{\alpha, p} $$
这又是$T_pM$上的一个内积：它对称且双线性，并且对$v \ne 0$有$\langle v, v \rangle_p > 0$，因为每一项都至少为$0$，且某一项中$\psi_\alpha(p) > 0$的系数为正。内积的凸组合仍是内积。

并非每个性质都能保持。在每个$S^2$图中，都存在一个没有零点的向量场，即常向量场。非零向量按正权重相加，结果可以是$0$，因此把这类向量场粘合起来就可能产生零点。G3 证明了$S^2$上的每个向量场都有零点，所以这种失效无法弥补。非零性不是凸条件，而单位分解只能粘合凸条件。

::: check chk:pou-uses
1. 在$\mathbb{R}$上找一个对$[-1, 1]$的隆起函数，其支集在$(-2, 2)$内，步长为$h$。
2. $f(x, y) = x^2 + y^4$是$\mathbb{R}^2$上的耗尽函数吗？$f(x, y) = x^2$是吗？
3. 证明：非紧流形上的光滑穷竭函数没有上界。
:::
