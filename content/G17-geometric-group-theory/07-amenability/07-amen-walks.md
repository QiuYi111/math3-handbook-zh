---
title: 随机游走
---

一个行走者站在凯莱图的顶点$1$处。每一步，他以相同的概率选取$|S|$个生成元之一，并从$x$移动到$xs$。在平面格点上，他会一再返回。在树中，远离$1$的路有三条，回来的路只有一条。

::: definition def:amen-walk (在群上的简单随机游走)
**在群上的简单随机游走** $G$对于 $S$从 $X_0 = 1$出发，具有 $X_n = s_1s_2 \cdots s_n$，其中字母 $s_i$独立且均匀地从 $S$中选取。所以
$$ p_n(x) = P(X_n = x) = \frac{1}{|S|^n} \, \big| \{ (s_1, \dots, s_n) \in S^n : s_1 \cdots s_n = x \} \big| . $$ {#eq:amen-walk}
$p_n(1)$是经过$n$步后的返回概率。
:::

设$\delta_x$是这样一个函数：在$x$处取$1$，在所有其他点处取$0$。特别地，$\delta_1$属于群元素$1$。由@eq:amen-average，$(A^n\delta_1)(x)$就是$xs_1 \cdots s_n = 1$的概率，因此它等于$p_n(x^{-1})$。把词$s_1 \cdots s_n$倒着读，并取逆字母。由于$S$是对称的，这说明$p_n(x^{-1}) = p_n(x)$。因此
$$ p_n(x) = (A^n\delta_1)(x) , \qquad p_n(1) = \langle A^n\delta_1, \delta_1 \rangle . $$ {#eq:amen-return}
在二部凯莱图（例如$\mathbb{Z}^2$或$F_2$的凯莱图）中，经过奇数步不会返回。所以我们只看偶数。

::: example ex:amen-return-free (自由群中的返回)
在$F_2$中，长度为$2$且取值为$1$的词有$4$个。对于长度$4$，有$28$个：在$sts'$之后，若$|sts'| = 1$，则最后一个字母就被确定了。若$t = s^{-1}$，则$s'$可以任取，得到$16$个词。若$t \neq s^{-1}$，则有$4 \cdot 3$种选择，且$s' = t^{-1}$。对于长度$6$，有$232$个。返回概率为
$$ p_2(1) = \tfrac{4}{16} = \tfrac14 , \qquad p_4(1) = \tfrac{28}{256} = \tfrac{7}{64} , \qquad p_6(1) = \tfrac{232}{4096} . $$
在$\mathbb{Z}^2$中，计数为$4$、$36$和$400$。
:::

::: theorem thm:amen-return (返回概率给出范数)
序列 $p_{2n}(1)^{1/2n}$收敛，且
$$ \lim_{n \to \infty} p_{2n}(1)^{1/2n} = \|A\| . $$ {#eq:amen-return-limit}
所以$G$可服从，当且仅当返回概率$p_{2n}(1)$不按指数速度下降。
:::

数$\langle A^{2n}\delta_1, \delta_1 \rangle$不超过$\|A\|^{2n}$。另一方向是该定理的关键：一个向量$\delta_1$必须能观测到整个范数。这成立是因为所有向量$\delta_x$看起来都一样。

::: proof
对于$f \in \ell^2(G)$代入$r_n(f) = \|A^nf\|$。由于$A$是自伴的，$\|A^nf\|^2 = \langle A^{n-1}f, A^{n+1}f \rangle$，所以
$$ r_n(f)^2 \leq r_{n-1}(f) \, r_{n+1}(f) \qquad \text{for } n \geq 1 . $$ {#eq:amen-convex}
若$Af \neq 0$，则没有任何$r_n(f)$等于$0$：由$r_{n+1}(f) = 0$和@eq:amen-convex得$r_n(f) = 0$，如此一直推到$r_1(f) = 0$。在这种情形下，@eq:amen-convex说明商$r_{n+1}(f) / r_n(f)$递增。

*极限。* 我们有$A\delta_1 \neq 0$和$r_n(\delta_1)^2 = \langle A^{2n}\delta_1, \delta_1 \rangle = p_{2n}(1)$。商$r_{n+1}(\delta_1) / r_n(\delta_1)$递增，且不超过$\|A\|$。设$r \leq \|A\|$是它们的极限。数$r_n(\delta_1)$是前$n$个商的乘积，因为$r_0(\delta_1) = 1$。所以$r_n(\delta_1) \leq r^n$，且$r_n(\delta_1)^{1/n} \to r$。这就是$p_{2n}(1)^{1/2n} \to r$。

*极限不会太小。* 我们证明：对每个有限支撑的$f$，有$\|Af\| \leq r\|f\|$。这就得到$\|A\| \leq r$。算子$A$与平移$(g \cdot f)(x) = f(g^{-1}x)$可交换，因为平移从另一侧作用。平移不改变范数，并且$x \cdot \delta_1 = \delta_x$。所以对每个$x$，有$r_n(\delta_x) = r_n(\delta_1) \leq r^n$。对$f = \sum f(x)\delta_x$，三角不等式给出
$$ r_n(f) \leq \sum_x |f(x)| \, r_n(\delta_x) \leq C r^n , \qquad C = \sum_x |f(x)| . $$
假设 $\|Af\| = q\|f\|$ 与 $q > r$。则第一个商 $r_1(f) / r_0(f)$ 为 $q$，后面的商至少为 $q$。因此 $r_n(f) \geq q^n\|f\|$，当 $n$ 足够大时，它大于 $Cr^n$。这是矛盾。

*可均群。* 由@thm:amen-kesten可知，$G$是可均群当且仅当极限为$1$。若极限小于$1$，则$p_{2n}(1) \leq \|A\|^{2n}$指数递减。
:::

所以对于$F_2$，在$2n$步之后回到起点的概率至多为$(\frac34)^n$，且底数$\frac34$是精确的。对于$\mathbb{Z}$，该概率约为$1/\sqrt{\pi n}$（@exr:amen-return-integers）。在$L_2$中，球内的顶点数指数增长，但返回概率仍不指数小，因为$L_2$是可均群。@fig:amen-return展示了这些根区分类群的过程有多么缓慢。

::: figure fig:amen-return {fig=g17-amen-return width=1.0}
这些根$p_{2n}(1)^{1/2n}$来自精确计数：对于$\mathbb{Z}^2$的生成元$\pm e_1, \pm e_2$，对于海森堡群中的$x^{\pm 1}, y^{\pm 1}$，对于$L_2$中的$a, t^{\pm 1}$，以及对于$F_2$的基。三个序列趋于$1$。$F_2$对应的序列趋于$\frac{\sqrt3}{2}$，即水平虚线。
:::

::: check chk:amen-walks
1. 计算每组及每个对称$S$的$p_2(1)$。
2. 设$G$为有限群，且$S = G$。对所有$n \geq 1$计算$p_n(1)$，并验证@eq:amen-return-limit。
3. $F_2$的前几个根是$0.5$、$0.5751$和$0.6197$。它们关于$\|A\|$证明了什么？有限多个根能否证明一个群不是可均群？
:::
