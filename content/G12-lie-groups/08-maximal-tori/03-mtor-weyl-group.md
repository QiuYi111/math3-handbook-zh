---
title: 韦伊群
---

兰兰对$g$作用于$G$，将一个环面$T$映射到另一个环面$gTg^{-1}$。对于某些$g$，其结果又是$T$本身。这些$g$构成正规化子$N(T) = \{ g \in G : gTg^{-1} = T \}$。$T$中的元素属于$N(T)$，它们对$T$的共轭作用无影响。其余部分是一个有限群，它包含$T$的对称性，而$G$能够观察到这些对称性。

::: definition def:mtor-weyl-group (韦伊群)
设$T$是紧李群$G$的极大环面。**极大环面的韦伊群**$T$是商群$W = N(T)/T$。
:::

::: lean def:mtor-weyl-group
:::

设 $w = nT \in W$。由于 $T$是阿贝尔群，$ntn^{-1}$仅依赖于 $w$，而与 $n$的选择无关。因此，$W$通过 $wt = ntn^{-1}$作用于 $T$，通过 $wH = \operatorname{Ad}(n)H$作用于 $\mathfrak{t}$和 $i\mathfrak{t}$，并通过 $(w\lambda)(H) = \lambda(w^{-1}H)$作用于权重。这些作用相互一致：
$$ w\exp H = \exp(wH) , \qquad wX_*(T) = X_*(T) , \qquad wX^*(T) = X^*(T) , \qquad e^{w\lambda}(wt) = e^\lambda(t) . $$ {#eq:mtor-weyl-action}

::: proposition prop:mtor-weyl-finite (韦伊群是有限群) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
设$T$是紧李群$G$的极大环面。则$N(T)$的李代数是$\mathfrak{t}$，且$W$是有限群。
:::

::: proof
由@cor:gsub-centralizer可知，群$N(T)$是闭的，其李代数由满足$[X, \mathfrak{t}] \subseteq \mathfrak{t}$的元素$X \in \mathfrak{g}$构成。设$X$是这样的元素。由@thm:lhaa-averaging可知，$\mathfrak{g}$上有$\operatorname{Ad}(G)$保持的标量积，它满足@eq:lhaa-invariant。对于$H, H' \in \mathfrak{t}$
$$ \langle [X, H], H' \rangle = -\langle [H, X], H' \rangle = \langle X, [H, H'] \rangle = 0 . $$
我们可以取$H' = [X, H]$，它在$\mathfrak{t}$中。因此对所有$H \in \mathfrak{t}$有$[X, H] = 0$，且$\mathfrak{t} + \mathbb{R}X$是阿贝尔子代数。由@prop:mtor-maximal可知，$\mathfrak{t}$是极大阿贝尔子代数，所以$X \in \mathfrak{t}$。

因此 $T$是$N(T)$的一个连通子群，且维数相同，所以 $T$在$N(T)$中是开集。它的陪集是开集、互不相交且覆盖紧致群$N(T)$。因此它们是有限个。
:::

还有一个理由。由@eq:mtor-weyl-action可知，每个$w$都保持格$X_*(T)$。在格的一个基下，它是整元素矩阵，而这样的矩阵不能作微小变化。因此连通群不能用自同构把环面的元素移走。

::: example ex:mtor-weyl-unitary (排列)
设$G = U(n)$，设$T$为对角张量。取$t \in T$，其包含$n$个不同的元素。直线$\mathbb{C}\mathbf{e}_j$是$t$的特征子空间。对于$n_0 \in N(T)$，$n_0tn_0^{-1}$的特征子空间是直线$n_0\mathbb{C}\mathbf{e}_j$。该矩阵是对角阵且具有不同的元素，因此其特征子空间是某些顺序下的相同$n$条直线。所以$n_0$对直线$\mathbb{C}\mathbf{e}_j$进行置换。反之，每一个这样的酉矩阵都属于$N(T)$。它每行每列都有一个绝对值为$1$的元素。因此$W$同构于对称群$S_n$。它对$T$中元素的对角元素进行置换。对于$SU(n)$，结果相同：若一个置换矩阵的行列式为$-1$，则可将一列的符号翻转。
:::

::: example ex:mtor-weyl-su2 ($SU(2)$中的圆和$SO(3)$中的圆)
设$T$是$d(t) = \operatorname{diag}(e^{it}, e^{-it})$的群在$SU(2)$中所成的群，且设
$$ J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} , \qquad J\,d(t)\,J^{-1} = d(-t) , \qquad J^2 = -I . $$ {#eq:mtor-j}
由上一例的论证，$N(T) = T \cup TJ$。因此$W$有两个元素，其中非平凡的元素在$T$上以$t \mapsto t^{-1}$作用。

在$SO(3)$中，设$T$是绕$z$轴旋转的群。$N(T)$中的旋转把$T$的轴映到自身。若它保持向量$(0, 0, 1)$，则它属于$T$。若它改变这个向量的符号，则它在平面$z = 0$上的作用行列式为$-1$，所以它在该平面内是一个反射。这时它是绕某条水平轴旋转$180^\circ$的旋转。因此$N(T)$由$T$和另外一个圆（@fig:mtor-normalizer）组成。由在平面$z = 0$上的作用可知，它同构于$O(2)$。
:::

::: figure fig:mtor-normalizer {fig=g12-mtor-normalizer width=0.7}
$z$轴旋转的环面$T$的正规化子，画在$SO(3)$的旋转向量球中。一个圆是$T$，即竖直直径两端粘合在一起。另一个圆是绕水平轴旋转$180^\circ$的集合。它是赤道，赤道上相对的两点表示相同的旋转。这两个圆不相交。圆点表示绕三条坐标轴旋转$180^\circ$的旋转，球的中心是$e$。
:::

::: pitfall pit:mtor-weyl-subgroup (韦伊群是一个商群)
$W$一般不是$G$的子群。在$SU(2)$中，$TJ$的每个元素的平方都是$d(t)Jd(t)J = d(t)d(-t)J^2 = -I$。因此，$N(T)$中不在$T$里的元素没有阶$2$，所以$W$在$N(T)$中没有副本。在$SO(3)$和$U(n)$中，这样的副本存在：旋转$180^\circ$，以及置换矩阵。因此，“$w$是$G$的元素”这一说法是错的。要选一个$n \in N(T)$，满足$w = nT$。
:::

::: check chk:mtor-weyl-group
1. 如果$G$是一个环面，那么$W$是什么？
2. 找出$O(2)$的一个极大环面及其韦伊群。
3. 给出一个矩阵$N(T) \subset SU(3)$，使其将$T$中元素的前两个分量互换。
:::
