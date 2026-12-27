---
title: 相似
---

A2用$xI - A$的Smith标准形来检验相似（@thm:rcf-similarity）。模$V_A$解释了这种检验为何有效：换基不会改变模，而模决定了它的不变因子。

::: theorem thm:canf-similarity (相似就是模同构)
设$A$和$B$为域$F$上的$n \times n$矩阵。下列条件等价：

1. $A$和$B$在$F$上相似；
2. 作为$F[x]$-模，有$V_A \cong V_B$；
3. $xI - A$和$xI - B$在$F[x]$上等价（@def:snf-equivalent）；
4. $xI - A$和$xI - B$具有相同的Smith标准形；
5. $A$和$B$具有相同的不变因子。
:::

::: proof
1 与 2。设$\varphi: V_B \to V_A$是一个映射，它在标准基下的矩阵为$S$，因此$\varphi(v) = Sv$。映射$\varphi$是$F[x]$-模同态，当且仅当它是$F$-线性的，并且对所有$v$都有$\varphi(Bv) = A\varphi(v)$，即$SB = AS$。它是双射当且仅当$S$可逆。所以同构$V_B \to V_A$就等同于可逆的$S$满足$B = S^{-1}AS$。

2 和 5。由@thm:canf-rational，作为模，$V_A$的不变因子就是$A$的不变因子；$B$也是如此。由@thm:snf-uniqueness，两个有限生成挠模同构，当且仅当它们有相同的不变因子。

3、4 与 5。由@prop:snf-minors，等价的矩阵有相同的Smith标准形。Smith标准形相同的矩阵$D$都等价于$D$，因此彼此等价。$xI - A$的Smith标准形是$\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$，其中有$n - s$个1，所以它由不变因子和阶数$n$确定。
:::

我们把$A$的不变因子$d_1, \dots, d_s$称为它的**相似不变量**。定理表明，它们构成相似不变量的一整套清单。两个矩阵相似当且仅当它们的清单相同；并且每个满足$d_1 \mid \dots \mid d_s$、各多项式次数至少为$1$且$\deg d_1 + \dots + \deg d_s = n$的首一多项式清单都会出现，作为某个$C(d_1) \oplus \dots \oplus C(d_s)$的清单。因此，域$F$上的$n \times n$矩阵的相似类与这样的清单一一对应。

特征多项式和最小多项式还不够。它们分别是$d_1 \cdots d_s$和$d_s$（@sec:canf-cayley-hamilton），不同的清单可以同时有相同两项。

::: example ex:canf-similar-pair (多项式相同，但不相似)
设$N_1 = J_2(0) \oplus J_2(0)$和$N_2 = J_2(0) \oplus J_1(0) \oplus J_1(0)$，阶数都是$4$。两者都有$\chi = x^4$和$m = x^2$。分块$xI - J_2(0) = \begin{pmatrix} x & -1 \\ 0 & x \end{pmatrix}$含有单位元$-1$，行列式为$x^2$，因此等价于$\operatorname{diag}(1, x^2)$。所以Smith标准形分别为
$$ xI - N_1 \approx \operatorname{diag}(1, 1, x^2, x^2), \qquad xI - N_2 \approx \operatorname{diag}(1, x, x, x^2) . $$
不变因子$x^2, x^2$和$x, x, x^2$不同，因此$N_1$和$N_2$不相似。从秩也能看出这一点：$N_1$的秩为$2$，$N_2$的秩为$1$。@fig:canf-similar-pair画出了这两个矩阵。
:::

::: figure fig:canf-similar-pair {fig=a4-canf-similar-pair width=0.9}
@ex:canf-similar-pair中的矩阵$N_1$和$N_2$有相同的特征多项式$x^4$和相同的最小多项式$x^2$。左图：$N_1$和$xI - N_1$的Smith标准形。右图：$N_2$和$xI - N_2$的Smith标准形。两者的对角元不同，所以这两个矩阵不相似。
:::

域$F$上的矩阵也是每个更大的域$E$上的矩阵。在$E$上相似允许使用更多的矩阵$S$，因此可能把在$F$上不同的相似类合并起来。但事实并非如此。

::: proposition prop:canf-field-extension (相似与所在域无关)
设$F \subseteq E$，且$F$上的$n \times n$矩阵为$A$和$B$。

1. $xI - A$在$E[x]$上的Smith标准形，与它在$F[x]$上的Smith标准形相同。因此$A$在$F$上和$E$上有相同的不变因子。
2. $A$和$B$在$E$上相似，当且仅当它们在$F$上相似。
:::

::: proof
1. 设$D = P(xI - A)Q$是$F[x]$上的Smith标准形，其中$P$和$Q$在$F[x]$上可逆。$P$和$Q$的逆矩阵的元素都在$F[x] \subseteq E[x]$中，因此$P$和$Q$在$E[x]$上也可逆。$D$的对角元是首一的，且在$F[x]$中每个都整除下一个，因此在$E[x]$中也如此。所以$D$是$xI - A$在$E[x]$上的Smith标准形。由@prop:snf-minors，它是唯一一个对角元首一的标准形。

2. 若$A$和$B$在$F$上相似，则它们在$E$上相似，且具有相同的$S$。反之，若它们在$E$上相似，则由@thm:canf-similarity在$E$上可知，它们在$E$上的不变因子相同。由第1部分可知，这些就是它们在$F$上的不变因子，而@thm:canf-similarity在$F$上使它们在$F$上相似。
:::

这是 A2 的@thm:rcf-field-independent。证明没有给出$F$上的矩阵$S$。它表明这样的矩阵存在，因为两个矩阵在$F$上都相似于同一个有理标准形，而有理标准形来自$F$上的计算。

::: example ex:canf-field-extension (两个实矩阵)
设
$$ A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & -2 \\ 1 & 2 \end{pmatrix} = C(x^2 - 2x + 2) . $$
两者的迹都是$2$，行列式都是$2$，所以$\chi_A = \chi_B = x^2 - 2x + 2$。这个多项式有根$1 \pm i$，因此在$\mathbb{R}$上不可约。一个特征多项式$\chi$不可约的$2 \times 2$矩阵只有一个不变因子$\chi$，因为$d_1 \mid d_2$和$d_1 d_2 = \chi$会迫使$d_1 = 1$。所以$A$和$B$在$\mathbb{R}$上相似，实际上在$\mathbb{Q}$上也相似。在$\mathbb{C}$上，两者都相似于$\operatorname{diag}(1 + i, 1 - i)$。@sec:canf-jordan回到这对矩阵。
:::

::: check chk:canf-similarity
1. $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ 和 $\begin{pmatrix} 2 & 0 \\ 1 & 2 \end{pmatrix}$ 在 $\mathbb{Q}$ 上是否相似？使用不变因子。
2. 求$\operatorname{diag}(1, 2, 2)$的相似不变量。
3. 两个$3 \times 3$矩阵具有相同的特征多项式和相同的最小多项式。它们必定相似吗？
:::
