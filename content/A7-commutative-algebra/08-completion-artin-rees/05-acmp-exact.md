---
title: 完备化的正合性
---

一个$A$-线性映射$f : M \to L$把$I^nM$映入$I^nL$。因此它诱导出映射$M/I^nM \to L/I^nL$，以及完备化之间的映射$\hat f : \hat{M} \to \hat{L}$。完备化会保持正合序列吗？满射映射的逆极限未必是满射，所以我们先看逆极限。

::: lemma lem:acmp-limit (塔的正合序列)
对每个$n \ge 0$，设$0 \to P_n \to Q_n \to R_n \to 0$是阿贝尔群的正合序列。设这三个族都是逆系，且其映射与序列中的映射相容。如果每个映射$P_{n+1} \to P_n$都是满射，则
$$ 0 \to \varprojlim P_n \to \varprojlim Q_n \to \varprojlim R_n \to 0 $$
是精确的。
:::

::: proof
可以设$P_n \subseteq Q_n$。$\varprojlim Q_n \to \varprojlim R_n$的核由满足对所有$n$都有$q_n \in P_n$的序列$(q_n)$组成，所以它就是$\varprojlim P_n$。为证满射性，设$(r_n) \in \varprojlim R_n$。我们逐级构造$q_n \in Q_n$，使其映到$r_n$。任取$q_0$，使其映到$r_0$。已知$q_n$，任取$q' \in Q_{n+1}$使其映到$r_{n+1}$。它在$Q_n$中的像映到$r_n$，因此它与$q_n$相差一个元素$p \in P_n$。把$p$提升为$p' \in P_{n+1}$，并用$p'$修正$q'$。新元素$q_{n+1}$映到$r_{n+1}$，并映到$q_n$。
:::

::: lean lem:acmp-limit
:::

::: theorem thm:acmp-exact (完备化是正合的)
设$I$是环$A$的理想，$0 \to N \to M \to L \to 0$是$A$-模的正合序列。

1. 映射$\hat{M} \to \hat{L}$是满射的。
2. 如果$A$是诺特环且$M$是有限生成的，则$0 \to \hat{N} \to \hat{M} \to \hat{L} \to 0$是精确的。
:::

::: proof
我们可以取 $N \subseteq M$ 和 $L = M/N$。然后得到 $I^nL = (I^nM + N)/N$，且满射 $M/I^nM \to L/I^nL$ 的核是 $(I^nM + N)/I^nM \cong N/(N \cap I^nM)$。因此，对每一个 $n$，该序列
$$ 0 \to N/(N \cap I^nM) \to M/I^nM \to L/I^nL \to 0 $$ {#eq:acmp-level-n}
是正合的。映射$N/(N \cap I^{n+1}M) \to N/(N \cap I^nM)$是满射，因此@lem:acmp-limit适用。它的最后一个映射是$\hat{M} \to \hat{L}$，这就证明了第1部分。该映射的核是$\varprojlim N/(N \cap I^nM)$。

对于第2部分，由@thm:acmp-artin-rees，$N$的滤过$(N \cap I^nM)$是稳定的。由@prop:acmp-same-topology和@lem:acmp-compare，它与$(I^nN)$只差一个有限移位，所以自然映射$\hat{N} \to \varprojlim N/(N \cap I^nM)$是同构。
:::

::: lean thm:acmp-exact
:::

诺特环上有限生成模的正合序列$N \to M \to L$在完备化后仍然正合。把它在$N$在$M$中的像处，以及在$M$在$L$中的像处，切成短正合序列。

第2部分需要有限生成。取$\mathbb{Z} \subset \mathbb{Q}$，$I = (p)$，$\mathbb{Z}$的完备化是$\mathbb{Z}_p$，但$p^n\mathbb{Q} = \mathbb{Q}$给出$\mathbb{Q}$的完备化$0$。因此完备化之间的映射$\mathbb{Z}_p \to 0$不是单射。

## 作为张量积的完备化

模$\hat{M}$是$\hat{A}$上的模。双线性映射$(a, m) \mapsto a \cdot \iota(m)$给出一个自然的$\hat{A}$-线性映射，其中$\iota : M \to \hat{M}$是自然映射。
$$ \alpha_M : \hat{A} \otimes_A M \to \hat{M} . $$ {#eq:acmp-tensor-map}

::: proposition prop:acmp-tensor (作为张量积的完备化)
设$I$是环$A$的理想，$M$是有限生成的$A$-模。则$\alpha_M$是满射。若$A$是诺特环，则$\alpha_M$是同构，因此$\hat{M} \cong \hat{A} \otimes_A M$。
:::

::: proof
@eq:acmp-tensor-map的两边都与有限直和相容，而$\alpha_A$就是同构$\hat{A} \otimes_A A \cong \hat{A}$。所以对$F = A^r$，$\alpha_F$是同构。选取一个满射$F \to M$，其核为$K$，并考虑下图：
$$ \begin{array}{ccccccc} \hat{A} \otimes K & \to & \hat{A} \otimes F & \to & \hat{A} \otimes M & \to & 0 \\ \downarrow & & \downarrow & & \downarrow & & \\ \hat{K} & \to & \hat{F} & \to & \hat{M} & \to & 0 \end{array} $$
它的竖直映射分别是$\alpha_K$、$\alpha_F$、$\alpha_M$。因为$\alpha$是自然的，所以它能交换。由@thm:acmp-exact的第1部分，映射$\hat{F} \to \hat{M}$是满射；$\alpha_F$也是满射。所以$\alpha_M$是满射。

设$A$是诺特环。则$K$是有限生成的，所以$\alpha_K$由第一部分可知是满射。上行序列由A6、@thm:tnsm-right-exact及下行序列由@thm:acmp-exact保证是精确的。设$z \in \hat{A} \otimes M$与$\alpha_M(z) = 0$，并将$z$提升到$w \in \hat{A} \otimes F$。则$\alpha_F(w)$映射到$0$在$\hat{M}$中，因此它是$\hat{K}$中某元素的像。该元素是$\alpha_K(u)$对于某个$u \in \hat{A} \otimes K$。$u$在$\hat{A} \otimes F$中的像$w'$满足$\alpha_F(w') = \alpha_F(w)$，所以$w' = w$。于是$z$是$u$在精确序列下的两次映射的像，且$z = 0$。
:::

::: lean prop:acmp-tensor
:::

::: example ex:acmp-quotient (完备化商环)
设$A$是诺特环，$J$是$A$的理想。取$M = A/J$，命题给出$\widehat{A/J} \cong \hat{A} \otimes_A A/J \cong \hat{A}/J\hat{A}$，再由A6得@thm:tnsm-quotient。取$A = k[x, y]$、$I = (x, y)$和$J = (y^2 - x^2(1 + x))$，即该节点。由@prop:acmp-power-series知，它在原点处的完备化为$k[[x, y]]/(y^2 - x^2(1 + x))$。设$2 \neq 0$属于$k$。由@sec:acmp-hensel知，环$k[[x]]$包含幂级数$w$，满足$w^2 = 1 + x$，常数项为$1$。因此
$$ y^2 - x^2(1 + x) = (y - xw)(y + xw) $$
在$k[[x, y]]$中。两个因子都不在该理想中，因为它们的阶都是$1$，而该理想的非零元的阶至少为$2$。该节点是一条曲线，且$k[x, y]/J$是整环。它的完备化不是整环，因为从完备化中可以看到原点处的两个分支。
:::

设$A$是诺特环，$N \to M$是有限生成模之间的单射。由@thm:acmp-exact和@prop:acmp-tensor可知，映射$\hat{A} \otimes_A N \to \hat{A} \otimes_A M$是单射。第12章将此推广到所有模：$\hat{A}$是A6意义下的平坦$A$-模，即@def:injf-flat。

::: check chk:acmp-exact
1. 求$\mathbb{Z}/12$关于$I = (2)$的完备化，并用$\mathbb{Z}_2 \otimes \mathbb{Z}/12$验证。
2. 分别关于$0 \to \mathbb{Z} \xrightarrow{\ 5\ } \mathbb{Z} \to \mathbb{Z}/5 \to 0$的$(5)$和$(3)$作完备化。
3. @thm:acmp-exact第2部分的证明在何处用到了$A$是诺特环这一条件？
:::
