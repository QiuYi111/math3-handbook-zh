---
title: 黄金-汤普森不等式
---

::: theorem thm:mci-golden-thompson (黄金-汤普森不等式) {lean="none: not in Mathlib"}
设$A$和$B$为对称$n \times n$矩阵。则
$$ \operatorname{tr} e^{A+B} \le \operatorname{tr}(e^A e^B) . $$ {#eq:mci-golden-thompson}
:::

这是**黄金-汤普森不等式**。对于可交换的$A$和$B$，它成立为等式（@exr:mci-commuting）。证明将两个指数分解为$q$等份。当$q$较大时，这些部分几乎可交换，且$(e^{A/q} e^{B/q})^q$接近$e^{A+B}$。因此，只需证明当我们对$2q$个因子进行排序时，迹不会下降。

::: lemma lem:mci-sorting (排列因数) {lean="none: not in Mathlib"}
设$U$和$V$为正半定$n \times n$矩阵且$q = 2^k$具有$k \ge 0$。则$\operatorname{tr}\big( (UV)^q \big) \le \operatorname{tr}(U^q V^q)$。此外，对任意实$n \times n$矩阵$Z$，有$\lvert \operatorname{tr} Z^{2q} \rvert \le \operatorname{tr}\big( (ZZ^{\mathsf T})^q \big)$。
:::

::: proof
我们使用$\operatorname{tr}(XY) = \operatorname{tr}(YX)$，并对各项应用柯西-施瓦茨不等式，得到$\lvert \operatorname{tr}(XY) \rvert \le \lVert X \rVert_F \lVert Y \rVert_F$。将第一个命题称为$a_k$，第二个命题称为$b_k$。对于$q = 1$，命题$a_0$成立且为等式，而$b_0$是$\lvert \operatorname{tr}(ZZ) \rvert \le \lVert Z \rVert_F^2$。设$k \ge 1$，并设$a_j$和$b_j$对$j < k$成立。

对于$b_k$，代入$W = Z^2$和$r = q/2$。则$b_{k-1}$得出$\lvert \operatorname{tr} Z^{2q} \rvert = \lvert \operatorname{tr} W^{2r} \rvert \le \operatorname{tr}\big( (WW^{\mathsf T})^r \big)$。在$(WW^{\mathsf T})^r = (Z Z Z^{\mathsf T} Z^{\mathsf T})^r$中，将第一个因子$Z$移到末尾。利用$U = ZZ^{\mathsf T}$和$V = Z^{\mathsf T} Z$，可得陈述$a_{k-1}$以及柯西-施瓦茨不等式。
$$ \operatorname{tr}\big( (UV)^r \big) \le \operatorname{tr}(U^r V^r) \le \lVert U^r \rVert_F \lVert V^r \rVert_F = \big( \operatorname{tr} U^{q} \big)^{1/2} \big( \operatorname{tr} V^{q} \big)^{1/2} = \operatorname{tr}\big( (ZZ^{\mathsf T})^q \big) , $$
因为 $\operatorname{tr} V^q = \operatorname{tr} U^q$，再次通过一个循环移动。

对于$a_k$设$Z = UV$。由$b_{k-1}$、$\operatorname{tr}\big( (UV)^q \big) \le \operatorname{tr}\big( (UV^2U)^{q/2} \big) = \operatorname{tr}\big( (U^2 V^2)^{q/2} \big)$及$a_{k-1}$，对$U^2$和$V^2$的界限，得$\operatorname{tr}(U^q V^q)$。
:::

::: proof (@thm:mci-golden-thompson的证明)
设 $q = 2^k$、$U = e^{A/q}$ 和 $V = e^{B/q}$。则 $U^q = e^A$ 和 $V^q = e^B$，且 @lem:mci-sorting 给出
$$ \operatorname{tr}\big( (e^{A/q} e^{B/q})^q \big) \le \operatorname{tr}(e^A e^B) . $$
还需证明 $(UV)^q \to e^{A+B}$ 等于 $q \to \infty$。设 $E = e^{(A+B)/q}$ 和 $a = \lVert A \rVert + \lVert B \rVert$。两个指数级数在 $I + (A + B)/q$ 中直到 $q^{-2}$ 阶项都一致，因此 $\lVert E - UV \rVert \le K/q^2$，其中 $K$ 与 $q$ 无关。$E$ 和 $UV$ 的范数至多为 $e^{a/q}$。现在依次替换各个因子：
$$ \lVert E^q - (UV)^q \rVert = \Big\lVert \sum_{j=0}^{q-1} E^j (E - UV) (UV)^{q-1-j} \Big\rVert \le q \, e^a \, \frac{K}{q^2} \to 0 . $$
迹是矩阵的连续函数。
:::

@fig:mci-golden展示了矩阵@ex:mci-two-traces的两边。这里分别是$\operatorname{tr}(e^{sA} e^{sB}) = 2 \cosh^2 s$和$\operatorname{tr} e^{s(A+B)} = 2 \cosh(\sqrt2 s)$。两个级数在$s^3$处一致，差异从$\frac13 s^4$开始。

::: figure fig:mci-golden {fig=p8-mci-golden width=0.85}
$e^{sA} e^{sB}$的虚线迹、$e^{s(A+B)}$的实线迹，与$s$相比，针对@ex:mci-two-traces的矩阵。
:::

::: example ex:mci-three (三个矩阵)
不等式$\operatorname{tr} e^{A+B+C} \le \lvert \operatorname{tr}(e^A e^B e^C) \rvert$是错误的。三个矩阵
$$ A = s \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} , \qquad B, C = \frac s2 \begin{bmatrix} -1 & \pm\sqrt3 \\ \pm\sqrt3 & 1 \end{bmatrix} $$
具有和 $0$，所以 $\operatorname{tr} e^{A+B+C} = 2$ 对每一个 $s$ 成立。对于 $\sinh s = \sqrt2$，即 $s = 1.146$，$e^A e^B e^C$ 的迹是 $0$（@exr:mci-three）。
:::

所以不能在一步中将@eq:mci-golden-thompson应用于$N$个项。它一次分离一个项。

::: check chk:mci-golden-thompson
1. $\operatorname{tr}(e^A e^B)$对于对称的$A$和$B$是否总是为正？
2. 证明对于对称的$\operatorname{tr}\big( (UV)^2 \big) \le \operatorname{tr}(U^2 V^2)$、$U$和$V$，通过计算$\lVert UV - VU \rVert_F^2$。
3. 在证明@lem:mci-sorting的过程中，哪一步使用了$q$是$2$的幂这一事实？
:::
