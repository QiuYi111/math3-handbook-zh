---
title: 次数整除群阶
---

$S_4$的次数是$1, 1, 2, 3, 3$，且都整除$24$。$A_5$的次数是$1, 3, 3, 4, 5$，且都整除$60$。本节证明这总是成立的。证明中将正交关系除以$\chi(1)$，还需要另一类代数整数：中心特征标的值。

## 中心特征标

设$\chi \in \operatorname{Irr}(G)$，设$C$是一个类，类和为$z_C$（@prop:chor-class-sums）。由@def:chor-central-character，$z_C$在$\chi$的表示上作用为标量$\omega_\chi(z_C)$。我们把这个标量记为$\omega_\chi(C)$。对$g \in C$，
$$ \omega_\chi(C) = \frac{|C|\,\chi(g)}{\chi(1)} . $$

::: proposition prop:bpq-central-integral (中心特征标是代数整数) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
设$\chi \in \operatorname{Irr}(G)$。对$G$的每个类$C$，$\omega_\chi(C)$是代数整数。
:::

::: proof
设$M$是由对所有类$E$的有限个数$\omega_\chi(E)$在$\mathbb{Z}$上张成的。包含$1$的类，其类和为$1$，作用为单位元，因此$1 = \omega_\chi(\{1\}) \in M$。由@prop:chor-class-sums，有$z_Cz_E = \sum_F a_{CEF}z_F$，其中$a_{CEF}$是整数。映射$\omega_\chi$是代数同态，因此
$$ \omega_\chi(C)\,\omega_\chi(E) = \sum_F a_{CEF}\,\omega_\chi(F) \in M . $$
所以 $\omega_\chi(C)M \subseteq M$，且 @prop:bpq-module-criterion的第3部分适用。
:::

对于$S_4$，所有值$\omega_\chi(C)$都是整数（@fig:bpq-central）。例如，$\chi_2 = 2, 0, 2, -1, 0$在包含$(1\ 2\ 3)$的类上给出$\omega_{\chi_2} = 8 \cdot (-1)/2 = -4$。它们不必是有理数。对于$A_5$，$3$次特征标$\chi_3$在第4章的类$K$上给出$\omega_{\chi_3} = 12\varphi/3 = 2 + 2\sqrt 5$，这是$x^2 - 4x - 16$的根。

::: figure fig:bpq-central {fig=a8-bpq-central width=0.95}
左：$S_4$的特征标表，列上方标注类的大小$1, 6, 3, 8, 6$。右：中心特征标$\omega_\chi(C) = |C|\chi(g)/\chi(1)$。右侧每个值都是整数，且每行都以$1$开头。
:::

## 定理

::: theorem thm:bpq-degree-divides (次数整除群阶) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
对于每一个$\chi \in \operatorname{Irr}(G)$，次数$\chi(1)$整除$|G|$。
:::

::: proof
设$C_1, \dots, C_r$为所有类，且$g_k \in C_k$。由于$\langle \chi, \chi \rangle = 1$（@thm:chor-orthogonality），
$$ |G| = \sum_{g \in G}\chi(g)\overline{\chi(g)} = \sum_{k=1}^r |C_k|\,\chi(g_k)\overline{\chi(g_k)} . $$
除以$\chi(1)$：
$$ \frac{|G|}{\chi(1)} = \sum_{k=1}^r \omega_\chi(C_k)\,\overline{\chi(g_k)} . $$
由@prop:bpq-central-integral，每个$\omega_\chi(C_k)$都是代数整数。由@prop:bpq-character-values，每个$\overline{\chi(g_k)} = \chi(g_k^{-1})$也是代数整数。因此由@thm:bpq-ring，其和是代数整数。它是有理数，所以由@prop:bpq-rational它是整数。
:::

第4章的检验@alg:ctab-check会对它构造的每张表检验这一整除性。一个更精确的界将$|G|$换为中心在群中的指数。

::: corollary cor:bpq-center-degree (次数整除中心的指数) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
对于每一个$\chi \in \operatorname{Irr}(G)$，次数$\chi(1)$整除$[G : Z(G)]$。
:::

这里不加证明地叙述。其证明将@thm:bpq-degree-divides应用于$\chi$作为群$G \times \dots \times G$的特征标的张量幂，@exr:bpq-tate在[@serre1977，第6.5节]中给出了证明。对$D_4$和$Q_8$，指数为$8/2 = 4$，次数$2$整除它。对$\mathrm{GL}_2(\mathbb{F}_3)$，中心是$\{\pm I\}$，指数为$24$，次数$1, 2, 3, 4$都整除$24$。

## 阶为$p^2$和$p^3$的群

::: corollary cor:bpq-order-p2 (阶为 p 的平方和 p 的立方的群)
设$p$为一个质数。

1. 阶为$p^2$的群是阿贝尔群。
2. 一个阶为$p^3$的非交换群有$p^2$个线性特征标和$p - 1$个次数为$p$的不可约特征标。
:::

::: proof
设$|G| = p^n$，其中$n \le 3$。由@thm:bpq-degree-divides，每个次数都整除$p^n$，而由@cor:chor-sum-squares，$\chi(1)^2 \le |G|$成立。由@prop:rgal-linear-abelianization和@thm:rgal-abelian-degree-one，线性特征标的个数$\ell$等于$[G : G']$，它是$p$的幂。

1. 对于$n = 2$，每个次数都是$1$或$p$。一个$p$次特征标与平凡特征标相乘，会在@cor:chor-sum-squares中给出$1 + p^2 > |G|$。所以所有次数是$1$，且$\ell = |G|$，$G' = 1$。
2. 对于$n = 3$，每个次数是$1$或$p$，因为$p^4 > p^3$。设$k$个特征标的次数为$p$，于是$p^3 = \ell + kp^2$。因为$G$不是阿贝尔群，所以$G' \ne 1$且$\ell < p^3$。故$k \ge 1$，而$\ell = p^3 - kp^2$是小于$p^3$的$p^2$的倍数。所以$\ell = p^2$且$k = p - 1$。
:::

::: lean cor:bpq-order-p2
:::

A3 用中心证明了第1部分（A3，@cor:act-order-p-squared）。对于$p = 2$，第2部分给出$D_4$和$Q_8$的次数$1, 1, 1, 1, 2$。

对于$p = 3$，第2部分给出$9$个线性特征标和$2$个次数为$3$的特征标，且$9 + 2 \cdot 9 = 27$。一个例子是$\mathbb{F}_3$上的上三角$3 \times 3$矩阵群，对角元为$1$。它的中心由与$I$只在右上角元素上不同的矩阵组成，所以中心阶为$3$，指数为$9$。次数$3$整除$9$，这是@cor:bpq-center-degree的要求。设$\chi$的次数为$3$。由@cor:rgal-center-scalar，中心里的每个$z$都作用为标量，所以$|\chi(z)|^2 = 9$。中心的三个元素在$|G|\langle \chi, \chi \rangle = \sum_g |\chi(g)|^2$中给出$3 \cdot 9 = 27 = |G|$。所以$\chi$在中心之外取$0$。

次数检验排除了一些平方和允许的次数列表。$20$阶群中，列表$1, 1, 3, 3$的平方和为$20$，但$3 \nmid 20$。所以没有$20$阶群具有这些次数。列表$1, 1, 1, 1, 4$通过两个检验，第7.6节的群$F_{20}$具有这些次数。

::: check chk:bpq-degrees
1. 对$A_5$的$\chi_4 = 4, 0, 1, -1, -1$计算$\omega_\chi(C)$，在它的五个类上的类大小分别为$1, 15, 20, 12, 12$。
2. $12$阶群能有$3$次的不可约特征标吗？能有$4$次的吗？
3. 设$|G| = 4|Z(G)|$。它的不可约特征标可能有哪些次数？
:::
