---
title: 极限的导函子
---

## 塔

环$R$上模的一个*塔*是带有一族同态的模序列
$$ \cdots \to M_2 \xrightarrow{f_1} M_1 \xrightarrow{f_0} M_0 , $$
这些同态称为*转移映射*。塔的态射是一族与转移映射交换的同态$M_n \to N_n$。塔是从自然数偏序集（取反向序）到模范畴的函子。因此它们构成阿贝尔范畴，在每一处$n$都有核、余核和正合性。极限
$$ \lim M_n = \{ (x_n) \in \textstyle\prod_n M_n : f_n(x_{n+1}) = x_n \text{ for all } n \} $$
是同态的核
$$ \Delta\colon \prod_n M_n \to \prod_n M_n, \qquad \Delta(x)_n = x_n - f_n(x_{n+1}) . $$ {#eq:drvf-delta-lim}
所以$\lim$是一个左正合函子。它不正合。群$\mathbb{Z}$满射到每个$\mathbb{Z}/p^n$上。作为从常值塔$\mathbb{Z}$到塔$\mathbb{Z}/p^n$的映射，它是满射，但在极限上它是映射$\mathbb{Z} \to \mathbb{Z}_p$，其中$\mathbb{Z}_p = \lim \mathbb{Z}/p^n$是$p$-进整数环。它不是满射，因为$\mathbb{Z}_p$不可数：把$\mathbb{Z}/p^n$中的一个元素提升到$\mathbb{Z}/p^{n+1}$有$p$种方式。

::: theorem thm:drvf-lim (塔的极限的导函子) {lean="none: Mathlib has no the derived functors of the limit of a tower"}
$R$-模的塔构成的范畴有足够多的内射对象。**极限的第一导函子**是$R^1\lim M_n = \operatorname{coker} \Delta$，且对$i \geq 2$有$R^i\lim = 0$。若所有转移映射$f_n$都是满射，则$R^1\lim M_n = 0$。
:::

::: proof
对模$N$和位置$k$，令$N(k)$为这样的塔：在$n \geq k$处为$N$，其间为恒等映射，在$n < k$处为$0$。态射$M \to N(k)$等同于同态$M_k \to N$，对$n \geq k$来说，把它与$M_n \to M_k$复合。因此$N \mapsto N(k)$是正合函子$M \mapsto M_k$的右伴随。由@prop:resl-adjoint，若$N$是内射的，则塔$N(k)$是内射的。对塔$M$，选取嵌入$M_k \to N_k$到内射模中（@thm:injf-enough-injectives）。它们给出单态射$M \to \prod_k N_k(k)$，而内射对象的积是内射的。因此有足够多的内射对象。在位置$n$处，这个积是$N_0 \times \cdots \times N_n$，其转移映射是投影，因此是满射。

若所有$f_n$都是满射，则$\Delta$是满射：对于给定的$y$，令$x_0 = 0$，并依次选择$x_{n+1}$满足$f_n(x_{n+1}) = x_n - y_n$。

现在令 $T^0 = \lim$、$T^1 = \operatorname{coker} \Delta$ 和 $T^i = 0$ 对 $i \geq 2$ 成立。模的正合序列的乘积是正合的。因此，塔的短正合序列给出两行正合序列，其纵向映射为 $\Delta$，而 @thm:chcx-snake 给出正合序列
$$ 0 \to \lim A_n \to \lim B_n \to \lim C_n \xrightarrow{\ \delta\ } T^1(A) \to T^1(B) \to T^1(C) \to 0 $$ {#eq:drvf-lim-sequence}
具有自然的$\delta$。因此$T$是一个δ函子。我们把每个塔都嵌入到满足$T^1 = 0$的塔中，所以$T$在正次数上是可消去的。由@cor:drvf-universal，得$T^i \cong R^i\lim$。
:::

一个包含无穷多个未知数的方程组$x_n - f_n(x_{n+1}) = y_n$有解，当且仅当$y$在$R^1\lim$中的类是$0$。

::: example ex:drvf-lim-p (每一步都乘以 p)
设$M$为塔$\cdots \to \mathbb{Z} \xrightarrow{p} \mathbb{Z} \xrightarrow{p} \mathbb{Z}$。映射$p^n\colon M_n \to \mathbb{Z}$构成从$M$到常数塔$\mathbb{Z}$的单射，其商塔为$\mathbb{Z}/p^n$。常数塔具有$R^1\lim = 0$。因此@eq:drvf-lim-sequence是
$$ 0 \to \lim M_n \to \mathbb{Z} \to \mathbb{Z}_p \to R^1\lim M_n \to 0 . $$
一个能被所有$p^n$整除的整数是$0$，因此$\lim M_n = 0$且$R^1\lim M_n \cong \mathbb{Z}_p/\mathbb{Z}$。塔的所有群都是$\mathbb{Z}$，极限是$0$，导出极限是不可数的。方程$x_n - p x_{n+1} = y_n$解释了这一点。它们给出$x_0 = y_0 + p y_1 + \cdots + p^{n} y_{n} + p^{n+1} x_{n+1}$。所以$x_0$必为$p$-进数$\sum p^n y_n$，且存在解当且仅当这个数是整数。
:::

## 当没有障碍物时

::: definition def:drvf-mittag-leffler (Mittag-Leffler 条件)
若一个塔 $M$ 对每个 $n$ 都存在 $m \geq n$，使得对所有 $k \geq m$，$M_k \to M_n$ 和 $M_m \to M_n$ 的像相同，则称它满足 **Mittag-Leffler 条件**。
:::

::: lean def:drvf-mittag-leffler
:::

$M_k$在$M_n$中的像构成一个递减链，条件说明这些链从某处开始变为常数。当所有过渡映射都是满射时成立，当所有$M_n$都是有限时成立，当它们是有限维向量空间时也成立。但在@ex:drvf-lim-p中不成立，正如@fig:drvf-tower所示。

::: figure fig:drvf-tower {fig=a10-drvf-tower width=0.95}
$M_k$在$M_0$中的两个塔的像。左图：$\cdots \to \mathbb{Z} \to \mathbb{Z}$的映射是乘以$2$，其像$2^k\mathbb{Z}$永远缩小。右图：$\cdots \to \mathbb{Z}/8 \to \mathbb{Z}/8$的映射是乘以$2$。经过三步后，像变为$0$，且满足Mittag-Leffler条件。
:::

::: proposition prop:drvf-mittag-leffler (梅特勒-莱弗勒) {lean="none: the statement uses the derived functors of the limit of a tower, which Mathlib does not have"}
如果一个塔$M$满足Mittag-Leffler条件，则$R^1\lim M_n = 0$。
:::

证明是 @exr:drvf-mittag-leffler。剩下的像构成一个满射映射的塔，而在商塔中，每一个长复合映射都是 $0$。程序可以利用自由群的Smith标准形免费比较这些像。

::: algorithm alg:drvf-lim1 (自由群的塔中的像)
输入：映射 $\mathbb{Z}^{r_k} \to \mathbb{Z}^{r_{k-1}}$（$1 \leq k \leq N$）的整数矩阵，以及一个位置 $n$。输出：满足 $k > n$ 的位置，在这些位置上，$M_k$ 在 $M_n$ 中的像小于 $M_{k-1}$ 的像。

1. 对每个$k \geq n$，由 Smith 标准形计算$M_k \to M_n$的矩阵$D_k$、它的秩$\rho_k$，以及$\operatorname{coker} D_k$的挠群的阶$t_k$。
2. 返回满足$(\rho_k, t_k) \neq (\rho_{k-1}, t_{k-1})$的$k > n$。
:::

如果 $\mathbb{Z}^r$ 的两个子群 $L' \subseteq L$ 具有相同的秩，那么$\mathbb{Z}^r/L'$的挠群所含元素的个数是$\mathbb{Z}^r/L$的挠群的$[L : L']$倍。因此，第2步中的数值相等，当且仅当它们的像相等。塔的有限部分永远不能证明该条件，但可以提示答案。

## 复形的塔

::: theorem thm:drvf-milnor (Milnor 精确序列) {lean="none: the statement uses the derived functors of the limit of a tower, which Mathlib does not have"}
设$\cdots \to C_2 \to C_1 \to C_0$是 $R$-模复形的塔，且其转移映射在每一度上都是满射。对每个$i$，存在一个正合序列
$$ 0 \to R^1\lim H^{i-1}(C_n) \to H^i(\lim C_n) \to \lim H^i(C_n) \to 0 . $$ {#eq:drvf-milnor}
:::

::: proof
在每一度上，塔都有 $R^1\lim = 0$（由 @thm:drvf-lim）。所以 $0 \to \lim C_n \to \prod C_n \xrightarrow{\Delta} \prod C_n \to 0$ 是复形的正合序列。模的乘积是正合的，所以 $H^i(\prod C_n) = \prod H^i(C_n)$，并且 $\Delta$ 诱导了塔 $H^i(C_n)$ 的映射 @eq:drvf-delta-lim。由 @thm:lexh-long-exact 可知，序列
$$ \prod H^{i-1}(C_n) \xrightarrow{\Delta} \prod H^{i-1}(C_n) \to H^i(\lim C_n) \to \prod H^i(C_n) \xrightarrow{\Delta} \prod H^i(C_n) $$
是精确的。第一个映射的上核是$R^1\lim H^{i-1}(C_n)$，最后一个映射的核是$\lim H^i(C_n)$。
:::

**Milnor 正合序列**说明：上同调与这个极限交换，只差一个来自低一度的修正项。在拓扑学中，$C_n$ 是某个递增子空间序列的上链。这里，它们将是某个递增开集序列上层的截面。

::: check chk:drvf-lim
1. 求塔$\cdots \to \mathbb{Q} \xrightarrow{p} \mathbb{Q} \xrightarrow{p} \mathbb{Q}$的$\lim$和$R^1\lim$。
2. $\cdots \to \mathbb{Z}/8 \xrightarrow{2} \mathbb{Z}/8$ 的极限与 $0$ 不同吗？
3. 在 @ex:drvf-lim-p 与 $p = 2$ 中，求解 $x_n - 2x_{n+1} = 1$ 得到所有 $n$。
:::
