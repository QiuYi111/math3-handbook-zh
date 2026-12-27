---
title: 扭转后截面足够多
---

## 全局生成的层

::: definition def:qcoh-globally-generated (全局生成层) {lean="none: the definition is left to a later pass, with the results that use it"}
一个$\mathcal{O}_X$-模$\mathcal{F}$称为**全局生成的层**，如果存在截面$s_i \in \Gamma(X, \mathcal{F})$、$i \in I$，使得在每个$x \in X$处，它们的芽生成茎$\mathcal{F}_x$。等价地，存在一个满射态射$\mathcal{O}_X^{(I)} \to \mathcal{F}$。
:::

在仿射概形上，每个拟相干层都是全局生成的，因为$\Gamma(X, \mathcal{F})$生成它。在$\mathbb{P}^n_A$上，带有$d \ge 0$的层$\mathcal{O}(d)$由$x_0^d, \dots, x_n^d$全局生成，因为$x_i^d$是$U_i$的一组基。对于$n \ge 1$、$d < 0$和$A \ne 0$，则不是，因为$0$是唯一的截面。

全局生成层的拉回也是全局生成的，由截面$f^\ast s_i$生成。商层也是如此。

## 塞尔定理

设$A$为诺特环，$i : X \to \mathbb{P}^n_A$为闭子概形。我们定义$\mathcal{O}_X(1) = i^\ast\mathcal{O}(1)$。对于$\mathcal{O}_X$-模$\mathcal{F}$和$m \in \mathbb{Z}$，令$\mathcal{F}(m) = \mathcal{F} \otimes i^\ast\mathcal{O}(m)$。坐标$x_j$给出$\mathcal{O}_X(1)$的一个截面，我们也称它为$x_j$。

::: theorem thm:qcoh-serre (扭转后截面足够多) {lean="none: the statement uses the twisting sheaves on Proj, which this library has not stated yet"}
设$A$为诺特环，$X$是$\mathbb{P}^n_A$的闭子概形，且$n \ge 0$，$\mathcal{F}$是$X$上的相干层。

1. 存在一个$m_0$，使得对每个$m \ge m_0$，层$\mathcal{F}(m)$由有限多个全局截面生成。
2. 对每个$m \ge m_0$，存在一个满射$\mathcal{O}_X(-m)^r \to \mathcal{F}$，其中$r$有限。
3. 存在一个$S = A[x_0, \dots, x_n]$上的有限生成分次模$M$，使得$i_\ast\mathcal{F} \cong \widetilde{M}$。
:::

::: proof
1. 概形$\mathbb{P}^n_A$由$n + 1$个诺特环$A_j$的谱覆盖。所以它是诺特概形，$X$也是。使$x_j$生成$\mathcal{O}_X(1)$的集合$X_{x_j}$是$V_j = X \cap U_j$。它是$U_j$的闭子概形，所以是仿射的。由@prop:qcoh-finite-type，模$\Gamma(V_j, \mathcal{F})$有有限多个生成元$t_{j1}, \dots, t_{jq}$，对所有$j$取同一个$q$。

   由@lem:qcoh-extend对$\mathcal{L} = \mathcal{O}_X(1)$和$f = x_j$，存在一个数$m$，使得$t_{jl} \otimes x_j^m$是某个截面$s_{jl} \in \Gamma(X, \mathcal{F}(m))$的限制。如果这对$m$成立，那么对每个更大的数也成立：将$s_{jl}$乘以$x_j$的幂。所以存在一个$m_0$，使得每个$m \ge m_0$对有限多个配对$(j, l)$都成立。在$V_j$上，截面$x_j^m$是$\mathcal{O}_X(m)$的一组基。所以$t_{jl} \otimes x_j^m$（$l = 1, \dots, q$）在$V_j$上生成$\mathcal{F}(m)$。集合$V_j$覆盖$X$，所以$(n + 1)q$个截面$s_{jl}$生成$\mathcal{F}(m)$。
2. 将满射$\mathcal{O}_X^r \to \mathcal{F}(m)$与$\mathcal{O}_X(-m)$作张量积。
3. 设$\mathcal{G} = i_\ast\mathcal{F}$。在$U_j$上，它是$\Gamma(V_j, \mathcal{F})$作为$A_j$上模的层，且$A_j \to \mathcal{O}_X(V_j)$是满射。因此$\mathcal{G}$是相干的。由@thm:qcoh-gamma-star，它是$N = \Gamma_\ast(\mathcal{G})$的层，所以$\Gamma(U_j, \mathcal{G}) = N_{(x_j)}$。有限多个元素$s/x_j^d$生成这些模，对所有$j$统一成立。设$M \subseteq N$为由有限多个分子$s$生成的分次子模。那么$\widetilde{M} \subseteq \widetilde{N} = \mathcal{G}$，且两者在每个$U_j$上的截面相同。
:::

@fig:qcoh-serre展示了$x_0$的幂如何消去极点，如第1部分所示。

::: figure fig:qcoh-serre {fig=g13-qcoh-serre width=0.95}
截面$t = (x_1/x_0)^3$（在$U_0 \subset \mathbb{P}^1$上）及其与$x_0$的幂的乘积，在圆$x_0 = \cos\theta$上，$x_1 = \sin\theta$。满足$x_0 = 0$的点位于$\theta = \pi/2$。与$x_0^0$、$x_0$和$x_0^2$的乘积在此处有极点。与$x_0^3$的乘积无极点，它是$\mathcal{O}(3)$的截面$x_1^3$。
:::

没有有限型部分，第1部分不成立：在$\mathbb{P}^1_k$上，$\bigoplus_{d \ge 1} \mathcal{O}(-d)$的任何一次扭转都不是全局生成的。

::: corollary cor:qcoh-graded-presentation (用矩阵表示相干层) {lean="none: the statement uses coherent sheaves, which this library has not stated yet"}
设$A$为诺特环，$\mathcal{G}$是$\mathbb{P}^n_A$上的相干层。存在正合序列
$$ \bigoplus_{j = 1}^{q} \mathcal{O}(-b_j) \xrightarrow{\ \Phi\ } \bigoplus_{i = 1}^{p} \mathcal{O}(-a_i) \longrightarrow \mathcal{G} \longrightarrow 0 , $$ {#eq:qcoh-graded-presentation}
其中$\Phi$是一个矩阵，在位置$(i, j)$处有元素$S_{b_j - a_i}$。
:::

::: proof
由第3部分，$\mathcal{G}$是有限生成分次模$M$对应的层。$M$次数为$a_i$的齐次生成元给出保次数的满射$\bigoplus_i S(-a_i) \to M$。环$S$是诺特环，所以它的核有有限多个齐次生成元，次数为$b_j$。其中每个都是次数为$b_j - a_i$的形式的向量。函子$M \mapsto \widetilde{M}$是正合的。
:::

所以射影空间上的相干层是形式的有限矩阵。

::: example ex:qcoh-ideal-point (再谈一个点的理想)
设点$Z$为$\mathbb{P}^2_k$中的点$(1 : 0 : 0)$。函数$x_1/x_0$和$x_2/x_0$在$U_0$上生成它的理想，这就是开篇问题中的理想$(x, y)$。层$\mathcal{I}_Z$除了$0$外没有截面，因为$\mathcal{O}$只有常数截面，而在该点取值为零的常数是$0$。第一次扭转$\mathcal{I}_Z(1)$由$x_1$和$x_2$生成。所以$m_0 = 1$就够了。其表示为
$$ \mathcal{O}(-2) \xrightarrow{\ \binom{x_2}{-x_1}\ } \mathcal{O}(-1)^2 \longrightarrow \mathcal{I}_Z \longrightarrow 0 . $$ {#eq:qcoh-koszul}
在$U_0$上是@eq:qcoh-opening-presentation。
:::

数$m_0$依赖于$\mathcal{F}$。对于$n \ge 1$、$A \ne 0$和$\mathbb{P}^n_A$上的$\mathcal{F} = \mathcal{O}(-e)$，最小的$m_0$是$e$。

::: check chk:qcoh-serre
1. 对于哪些$m$，$\mathbb{P}^2_k$中二次曲线$V(x_0x_2 - x_1^2)$的理想层在经$m$扭转后是全局生成的？
2. 设$\mathcal{F}$是$\mathbb{P}^n_k$中一个闭点的摩天楼层$\kappa(x)$。它的哪些扭转是全局生成的？
3. 证明两个全局生成层的张量积是全局生成的。
4. 证明$\mathbb{P}^1_k$上的$\bigoplus_{d \ge 1}\mathcal{O}(-d)$没有全局生成的扭转。它是否是若干具有全局生成扭转的相干层的并？
:::
