---
title: 由 xI - A 给出的表示
---

第八章指出，$xI - A$是$V_A$的一个呈现矩阵，其证明借鉴自A2（@prop:modh-operator-presentation）。本节再次用精确序列的语言证明这一点，适用于每一个域$F$，并补充说明第一个映射是单射的。

记$F[x]^n$为由$n$个多项式的列构成的自由$F[x]$-模，以$e_1, \dots, e_n$为标准基。它包含$F^n$，即常数列。大小为$n \times n$的$F[x]$上矩阵$M$通过$g \mapsto Mg$作用于它。

::: theorem thm:canf-presentation (算子的表示)
设$A$是域$F$上的$n \times n$矩阵，设$\varepsilon: F[x]^n \to V_A$是满足$\varepsilon(e_i) = e_i$的同态，即
$$ \varepsilon(f_1, \dots, f_n) = f_1(A) e_1 + \dots + f_n(A) e_n . $$
于是$F[x]$-模序列
$$ 0 \longrightarrow F[x]^n \xrightarrow{\ xI - A\ } F[x]^n \xrightarrow{\ \varepsilon\ } V_A \longrightarrow 0 $$
是精确的。所以 $V_A \cong F[x]^n / (xI - A) F[x]^n$。
:::

::: proof
映射$\varepsilon$存在，且由@thm:modh-free-universal可知它是同态，因为$F[x]^n$是以$e_1, \dots, e_n$为基的自由模。它在常数列上恒等，因此是满射。记$K = (xI - A) F[x]^n$为第一个映射的像。

$K \subseteq \ker \varepsilon$。$xI - A$的第$j$列是$x e_j - \sum_i a_{ij} e_i$。它的像是$A e_j - \sum_i a_{ij} e_i = 0$，因为$\sum_i a_{ij} e_i$是$A$的第$j$列。所以$\varepsilon$消去$xI - A$的各列，从而也消去它们张成的子模$K$。

$\ker \varepsilon \subseteq K$。先证明每个$f \in F[x]^n$在模$K$下与某个常数列同余。对常数列$c$，列$(xI - A)c = xc - Ac$属于$K$，所以$xc \equiv Ac$也是常数列。对$k$归纳可知，$x^k c$与常数列$A^k c$同余。每个$f$都是若干项$x^k c$的和，所以对某个常数列$c'$有$f \equiv c'$。现在设$\varepsilon(f) = 0$。由于$K \subseteq \ker \varepsilon$，有$\varepsilon(c') = \varepsilon(f) = 0$。但$\varepsilon(c') = c'$，所以$c' = 0$，从而$f \in K$。

第一个映射是单射。设$M = xI - A$，且$\chi_A = \det M$是次数为$n$的首一多项式，因此$\chi_A \neq 0$。伴随矩阵满足$\operatorname{adj}(M)\, M = \chi_A I$，它在每个交换环上都成立，因为这是矩阵元素（@prop:adjugate）的多项式恒等式。若$Mg = 0$，则$\chi_A g = 0$，所以$g$的每个元素都是$0$，因为$F[x]$是整环。

模的第一同构定理（@thm:modh-isomorphism-theorems）给出$V_A \cong F[x]^n / K$。
:::

该定理指出，向量$e_1, \dots, e_n$生成$V_A$，它们之间的关系由列$x e_j = A e_j$及其推论给出。我们给这个序列命名，因为本章的其余部分都以此为基础。

::: definition def:canf-operator-presentation (算子的表示)
设$n \times n$矩阵$A$定义在$F$上，@thm:canf-presentation的精确序列就是**算子$A$的表示**，或称算子$T(v) = Av$的表示。对于带一组基的空间$V$上的算子$T$，它就是$T$在这组基下矩阵的表示。
:::

基变换$B = S^{-1} A S$将表示矩阵变为$xI - B = S^{-1}(xI - A)S$，即$F[x]$上的一个等价矩阵。所以该模以及我们从它读出的所有信息都不依赖于基。由@prop:modh-change-presentation，任何与$xI - A$等价的矩阵也表示$V_A$。这包括它的 Smith 标准形。

::: example ex:canf-presentation (开头矩阵的表示)
对于矩阵$A$的@ex:canf-module，
$$ xI - A = \begin{pmatrix} x & 0 & -1 \\ 2 & x - 3 & 0 \\ 2 & -2 & x - 1 \end{pmatrix} . $$
我们将其化为$\mathbb{Q}[x]$。交换第一列和最后一列，将单位$-1$置于角落。将第一行乘以$x - 1$后加到最后一行，并将第一列乘以$x$后加到最后一列。这样便清除了第一行和第一列：
$$ \begin{pmatrix} -1 & 0 & x \\ 0 & x - 3 & 2 \\ x - 1 & -2 & 2 \end{pmatrix} \approx \begin{pmatrix} -1 & 0 & 0 \\ 0 & x - 3 & 2 \\ 0 & -2 & x^2 - x + 2 \end{pmatrix} . $$
剩下的$2 \times 2$块中有单位元$-2$，因此其元素的最大公约数为$1$。它的行列式是$(x - 3)(x^2 - x + 2) + 4 = x^3 - 4x^2 + 5x - 2$。由@prop:snf-minors可知，其 Smith 标准形为
$$ \operatorname{diag}\big(1,\ 1,\ (x - 1)^2 (x - 2)\big) . $$
所以 $V_A \cong \mathbb{Q}[x]/(1) \oplus \mathbb{Q}[x]/(1) \oplus \mathbb{Q}[x]/((x - 1)^2(x - 2)) \cong \mathbb{Q}[x]/((x - 1)^2(x - 2))$。这与 @ex:canf-module一致，其中 $e_3$生成了 $V_A$。@fig:canf-presentation列出了这些步骤。
:::

::: figure fig:canf-presentation {fig=a4-canf-presentation width=0.95}
从@ex:canf-presentation的矩阵$xI - A$到其 Smith 标准形，再到它所表示的模。左图：$xI - A$，其中单位元$-1$被加阴影。中图：Smith 标准形，含两个单位元和不变因子$(x - 1)^2(x - 2)$。右图：模$V_A$，它是$\mathbb{Q}[x]$上的循环模，以$v, Av, A^2 v$为$\mathbb{Q}$上的基。
:::

$xI - A$的行列式是$\chi_A$，而 Smith 标准形对角元之积与之相差一个单位。所以没有对角元是$0$，且 Smith 标准形为$\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$，其中$d_i$是首一的，次数至少为$1$。这些$d_i$就是 A2 中的不变因子（@def:rcf-invariant-factors）。

::: check chk:canf-presentation
1. 写出$V_A$关于$A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$的呈现矩阵，并求其Smith标准形。
2. 对于$A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$，哪一个常数列在模$(xI - A) F[x]^2$下同余于$x^2 e_1 + x e_2$？
3. 为何一个呈现矩阵$xI - A$的Smith标准形绝不可能在对角线上出现零？
:::
