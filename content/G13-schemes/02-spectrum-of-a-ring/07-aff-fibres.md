---
title: 谱映射的纤维
---

## 纤维有一个环

设$\varphi : A \to B$是一个环同态，$f : \operatorname{Spec} B \to \operatorname{Spec} A$是它所诱导的态射。哪些点位于$\operatorname{Spec} A$的点$y$之上？这些点处有哪些函数？对于$\mathbb{C}[t] \to \mathbb{C}[x]$、$t \mapsto x^2$，位于$t = c$之上的点是方程$x^2 = c$的解。属于这个方程的环是$\mathbb{C}[x]/(x^2 - c)$。它由$\mathbb{C}[x]$在令$t = c$时得到，也就是$\mathbb{C}[x]$在$\mathbb{C}[t]$上与$t = c$处的剩余域的张量积。

::: proposition prop:aff-fibre (位于某点之上的纤维)
设$\varphi : A \to B$是一个环同态，设$f : \operatorname{Spec} B \to \operatorname{Spec} A$是它的态射，设$y \in \operatorname{Spec} A$是一个带有素理想$\mathfrak{p}$的点。同态$B \to B \otimes_A \kappa(y)$、$b \mapsto b \otimes 1$给出一个态射。
$$ i : \operatorname{Spec}(B \otimes_A \kappa(y)) \to \operatorname{Spec} B , $$ {#eq:aff-fibre}
且$i$是到集合$f^{-1}(y)$上的同胚（该集合采用子空间拓扑）。若$\mathfrak{p}$是极大理想，则$B \otimes_A \kappa(y) = B/\mathfrak{p}B$，且纤维是闭子概形。
:::

::: proof
由@thm:lclz-fibre可知，映射$i$是到$f^{-1}(y)$的双射。我们必须比较拓扑结构。环$F = B \otimes_A \kappa(y)$分两步由$B$得到。域$\kappa(y)$是$A/\mathfrak{p}$在非零元素处的局部化。因此，$F$是$C = B/\mathfrak{p}B$在$A \setminus \mathfrak{p}$像的局部化。由@prop:prsp-functorial知，$\operatorname{Spec} C \to \operatorname{Spec} B$是到一个闭子集的同胚。对于第二步，令$j : \operatorname{Spec} F \to \operatorname{Spec} C$。$\operatorname{Spec} F$的基本开集$D(c/s)$是$D(c/1) = j^{-1}(D(c))$。因此，$\operatorname{Spec} F$的每个开集都是某个开集的原像，且单射连续映射$j$是其像上的同胚。若$\mathfrak{p}$是极大的，则$\kappa(y) = A/\mathfrak{p}$且$F = B/\mathfrak{p}B$。
:::

::: lean prop:aff-fibre
:::

本章中，$f$在$y$之上的纤维是仿射概形$\operatorname{Spec}(B \otimes_A \kappa(y))$。纤维中的点$x$，其在纤维中的剩余域与在$\operatorname{Spec} B$中的剩余域相同。原因是：在$\mathfrak{p}_x$中对理想取商，以及在$\mathfrak{p}_x$之外的元素处作局部化，都不改变$\kappa(x)$。但是，即使$B$没有非零幂零元，纤维的环也可能有非零幂零元。

对于$A = \mathbb{Z}$和$B = \mathbb{Z}[x]$，在$(p)$上的纤维是$\operatorname{Spec}\mathbb{F}_p[x]$，在$(0)$上的纤维是$\operatorname{Spec}\mathbb{Q}[x]$。对于$B = \mathbb{Z}[x]/(F)$，在$(p)$上的纤维是$\operatorname{Spec}\mathbb{F}_p[x]/(\bar F)$。

## 高斯整数

::: example ex:aff-gaussian (三种纤维)
对于$B = \mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$，在$(p)$处的纤维具有环$\mathbb{F}_p[x]/(x^2 + 1)$。

1. 在$2$上，环是$\mathbb{F}_2[x]/(x + 1)^2$。有$\varepsilon = x + 1$时，这便是$\mathbb{F}_2[\varepsilon]$。纤维是一个二重点。在$\mathbb{Z}[i]$中，这表示$2 = -i(1 + i)^2$。
2. 在环$3$上是域$\mathbb{F}_9$。纤维是一个点，其剩余域的度为$2$。数$3$是$\mathbb{Z}[i]$的一个素数。
3. 在$5$上，环是$\mathbb{F}_5[x]/(x - 2) \times \mathbb{F}_5[x]/(x - 3)$，是$\mathbb{F}_5$的两个副本。纤维有两个点。在$\mathbb{Z}[i]$中，我们有$5 = (2 + i)(2 - i)$。
4. 在$(0)$上，这个环是$\mathbb{Q}(i)$，只有一个点，其剩余域在$\mathbb{Q}$上的次数为$2$。
:::

这些环各不相同，但四个都在下方那个点的剩余域上具有维数$2$。@fig:aff-gaussian展示了次数不超过$29$时的纤维。现在我们证明不会有其他情况发生。

::: figure fig:aff-gaussian {fig=g13-aff-gaussian width=0.95}
在小于等于$29$的素数处，$\mathbb{Z}[i]$在其谱映射到$\mathbb{Z}$的谱上时的谱。程序求出$x^2 + 1$模$p$的因式分解。两个实心点：$p$是两个互不相伴的高斯素数的乘积，其中一个是已知的高斯素数。一个空心点：$p$是一个高斯素数，其剩余域有$p^2$个元素。位于$2$上的带圈点是一个二重点。
:::

::: proposition prop:aff-fibre-degree (按度数计点) {lean="none: the proof is long and is left to a later pass"}
设$B$是一个$A$-代数，且作为$A$-模是秩为$n$的自由模，并设$y \in \operatorname{Spec} A$。位于$y$之上的纤维有有限多个点$x_1, \dots, x_r$。其环是它在这些点处的局部环$F_1, \dots, F_r$的乘积，且
$$ \sum_{i = 1}^r e_i \, [\kappa(x_i) : \kappa(y)] = n , $$ {#eq:aff-degree}
其中$e_i \ge 1$是环$F_i$作为其自身的模的长度。
:::

::: proof
环$F = B \otimes_A \kappa(y)$是$\kappa(y)$上的$n$维向量空间，因为$B \cong A^n$。所以它是阿廷环（@prop:nart-finite-algebra），并且是有限多个阿廷局部环$F_1, \dots, F_r$的乘积（@thm:nart-structure）。有限多个环的乘积的谱是它们各自的谱的不交并（@exr:aff-product），且每个$F_i$只有一个素理想。因此这些点是$x_1, \dots, x_r$，而$F_i$是点$x_i$处的局部环。$F_i$的一个合成列有$e_i$步，每个商都同构于剩余域$\kappa(x_i)$。因此，$F_i$在$\kappa(y)$上的维数是$e_i[\kappa(x_i) : \kappa(y)]$。这些维数之和为$n$。
:::

对于$\mathbb{Z}[i]$，我们有$n = 2$。因此纤维分为三种类型：两个点，带$e = 1$、次数为$1$；一个点，带$e = 1$、次数为$2$；或者一个点，带$e = 2$、次数为$1$。由@prop:ufd-gaussian-mod-p和@thm:ufd-gaussian-primes可知，第一类出现在$p \equiv 1$模$4$时，第二类出现在$p \equiv 3$模$4$时，第三类只出现在$p = 2$时。

## 当纤维为空时

该命题要求$B$是自由的。否则，@eq:aff-degree中的数会随纤维而变。第11章研究平坦性，它可以排除这类跳变。

::: example ex:aff-half-fibres (一条避开某点的曲线)
设$B = \mathbb{Z}[x]/(2x - 1)$。由于$x$是$2$的逆，这个环是$\mathbb{Z}[1/2]$（@prop:lclz-away-quotient），而$\operatorname{Spec} B \to \operatorname{Spec}\mathbb{Z}$是开集$D(2)$的包含映射。在奇素数$p$之上，纤维的环为$\mathbb{F}_p$，只有一个点。在$2$之上，环是$\mathbb{F}_2[x]/(-1) = 0$，所以纤维是空概形。因此，$\operatorname{Spec} B$是在$\mathbb{Z}$上的仿射直线的闭子集，而它在$\operatorname{Spec}\mathbb{Z}$中的像不是闭集。
:::

::: check chk:aff-fibres
1. 求$\operatorname{Spec}\mathbb{Z}[\sqrt{2}] \to \operatorname{Spec}\mathbb{Z}$在$2$、$3$和$7$处的纤维及其环。
2. 设$k[t] \to k[x, y]/(xy - t)$为包含映射。对哪些$c \in k$，在$t = c$之上的纤维的环是整环？
3. 求$\operatorname{Spec}\mathbb{Z}/12 \to \operatorname{Spec}\mathbb{Z}$在$2$、$3$、$5$以及$(0)$处的纤维。$\mathbb{Z}/12$在$\mathbb{Z}$上是否自由？
4. 对于哪些环同态$A \to B$，$\operatorname{Spec} B \to \operatorname{Spec} A$的所有纤维都是空集？
:::
