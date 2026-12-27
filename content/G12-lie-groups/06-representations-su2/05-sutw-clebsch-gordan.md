---
title: 张量积
---

$V_m \otimes V_n$如何分解？我们用显式映射来回答。张量$p \otimes q$是四个变量$z_1, z_2, w_1, w_2$的多项式$p(z)q(w)$。所以$V_m \otimes V_n$是多项式$P(z, w)$的空间，这些多项式在$z$中是$m$次齐次的，在$w$中是$n$次齐次的，且$(gP)(z, w) = P(g^{-1}z, g^{-1}w)$。令
$$ \Omega = \frac{\partial}{\partial z_1}\frac{\partial}{\partial w_2} - \frac{\partial}{\partial z_2}\frac{\partial}{\partial w_1} . $$ {#eq:sutw-omega}

::: lemma lem:sutw-omega (该算子与群交换) {lean="none: the statement uses the operator Omega on polynomials in z and w, which this library has not defined yet"}
对所有$g \in SL(2, \mathbb{C})$和所有多项式$P(z, w)$，有$\Omega(gP) = g(\Omega P)$。
:::

::: proof
设 $h = g^{-1}$。链式法则给出 $\frac{\partial}{\partial z_i}P(hz, hw) = \sum_k h_{ki}\frac{\partial P}{\partial z_k}(hz, hw)$，同样地，对于 $w$。所以
$$ \Omega(gP)(z, w) = \sum_{k,l} (h_{k1}h_{l2} - h_{k2}h_{l1}) \frac{\partial^2 P}{\partial z_k\,\partial w_l}(hz, hw) . $$
方括号在$k = l$时为$0$，在$(k, l) = (1, 2)$时为$\det h$，在$(2, 1)$时为$-\det h$。由于$\det h = 1$，该和为$(\Omega P)(hz, hw)$。
:::

对于$0 \le r \le \min(m, n)$，我们对$P$恰好应用$\Omega$共$r$次，然后代入$w = z$：
$$ T_r \colon V_m \otimes V_n \to V_{m+n-2r} , \qquad (T_rP)(z) = (\Omega^rP)(z, z) . $$ {#eq:sutw-transvectant}
由引理可知，$T_r$是$SU(2)$的表示的映射。$T_0(p \otimes q) = pq$是乘积，$T_1(p \otimes q)$是$p$与$q$的雅可比行列式。

::: theorem thm:sutw-clebsch-gordan (张量积）{lean="none：命题使用了 SU(2) 的表示 V_m), which this library has not defined yet"}
映射$P \mapsto (T_0P, T_1P, \dots, T_kP)$（其中$k = \min(m, n)$）是$SU(2)$的表示的映射同构。
$$ V_m \otimes V_n \cong V_{m+n} \oplus V_{m+n-2} \oplus \dots \oplus V_{|m-n|} . $$ {#eq:sutw-clebsch-gordan}
:::

::: proof
*没有$T_r$是$0$。* 对于$P = z_1^mw_2^n$而言，只有@eq:sutw-omega中的第一个乘积起作用。所以$T_rP = \frac{m!}{(m-r)!}\frac{n!}{(n-r)!}z_1^{m-r}z_2^{n-r} \ne 0$。

*映射是满射。* 设$U$为@eq:sutw-clebsch-gordan的右边，$J \subseteq U$为映射的像。假设$J \ne U$。对$U$上的不变标量积，正交补$J^\perp$不是$0$，所以它包含一个不可约子空间$W$。$U$的直和项维数各不相同，所以由@prop:sutw-schur可知，$W$是其中一项，设为$V_{m+n-2r}$。由@lem:sutw-orthogonal知，其他直和项都与$W$正交。所以$J$在其他项的和中，于是$T_r = 0$，矛盾。

*维数相等。* $m + n - 2r + 1$对$r = 0, \dots, k$求和得$(k + 1)(m + n + 1 - k) = (m + 1)(n + 1)$。所以这个映射是双射。
:::

A9 给出了$\mathfrak{sl}_2$的模的分解（@thm:sltw-clebsch-gordan），这是通过计数权得到的。对特征标，该定理说明$\chi_m\chi_n = \chi_{m+n} + \chi_{m+n-2} + \dots + \chi_{|m-n|}$。

::: example ex:sutw-three-two ($V_3 \otimes V_2$)
$V_3 \otimes V_2 \cong V_5 \oplus V_3 \oplus V_1$，并且$4 \cdot 3 = 12 = 6 + 4 + 2$。乘积$p_i \otimes p_j$的权为$(3 - 2i) + (2 - 2j)$。$12$个点@fig:sutw-product排成三条链，每条对应一个直和项。
:::

::: figure fig:sutw-product {fig=g12-sutw-product width=0.75}
$V_3 \otimes V_2$的权。列$3 - 2i$与行$2 - 2j$处的点代表$p_i \otimes p_j$，其数字是该权出现的次数。三条链的权分别属于$V_5$、$V_3$和$V_1$。它们只表示计数：$V_3$的一个权向量是若干乘积的组合。
:::

::: example ex:sutw-one-one ($V_1 \otimes V_1$)
用$p_0 = z_2$和$p_1 = -z_1$表示，$V_1 \otimes V_1$的各个直和项有标准正交基
$$ V_2 : \; p_0 \otimes p_0 , \;\; \tfrac{1}{\sqrt2}(p_0 \otimes p_1 + p_1 \otimes p_0) , \;\; p_1 \otimes p_1 ; \qquad V_0 : \; \tfrac{1}{\sqrt2}(p_0 \otimes p_1 - p_1 \otimes p_0) . $$
所以$V_2 = \operatorname{Sym}^2 V_1$和$V_0 = \Lambda^2 V_1$。一般地，交换$z$与$w$会改变$\Omega$的符号。所以在$V_m \otimes V_m$上，当$r$为偶数时，直和项$V_{2m-2r}$是对称的；当$r$为奇数时，它是反对称的（@exr:sutw-squares）。
:::

当$n = m$时，最后一项是$V_0$。所以群在$V_m$上保持一个非零双线性型，它除一个常数因子外就是$\Omega^m(p(z)q(w))$。第 6.8 节使用了它。

::: pitfall pit:sutw-tensor (不是群的张量积)
若$m, n \ge 1$，则$V_m \otimes V_n$在$SU(2)$下可约。群$SU(2) \times SU(2)$也通过$(g, h)(v \otimes w) = gv \otimes hw$作用在它上面。这个表示是不可约的（@exr:sutw-so4）。该定理讲的是对$(g, g)$。
:::

::: check chk:sutw-clebsch-gordan
1. 分解 $V_4 \otimes V_2$，并检验维度。
2. 计算$T_1$和$T_2$在$V_2 \otimes V_2$中的$P = z_1^2w_2^2$上的值。
3. 对于哪些$m$和$n$，$V_m \otimes V_n$包含$V_0$？
:::
