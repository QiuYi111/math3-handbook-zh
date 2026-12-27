---
title: 各图对应的根系
---

第九节第一节的第一个问题已经解决。现在我们证明这九种类型都出现。经典序列已经完成，$G_2$也已经完成。还剩四个根系，它们都来自坐标全为整数或全为半整数的向量。

## 基的判别法

为了在众多向量中找出单根，我们使用一个线性函数。

::: lemma lem:dynk-base-test (基的判别法) {lean="none: needs Weyl chambers and the generation by simple reflections, which Mathlib does not have"}
设$\Phi$是$E$中秩为$n$的根系，并设$\gamma \in E$是这样一个向量：$(\gamma, \beta)$是整数，且对每个$\beta \in \Phi$，它都不等于$0$。如果$\alpha_1, \dots, \alpha_n$是$n$个不同的根，并满足$(\gamma, \alpha_i) = 1$，那么它们构成$\Phi$的一个基。根$\beta$关于这个基的高度是$(\gamma, \beta)$。
:::

::: proof
向量$\gamma$是正则的。正根$\beta \in \Phi^+(\gamma)$满足$(\gamma, \beta) \geq 1$，所以两个正根之和的值至少为$2$。因此$\alpha_i$不是这样的和，并且$\alpha_i \in \Delta(\gamma)$。由@thm:rsys-base-exists可知，$\Delta(\gamma)$是一个基，所以它有$n$个元素，且$\{\alpha_1, \dots, \alpha_n\}$。如果$\beta = \sum k_i\alpha_i$，那么$(\gamma, \beta) = \sum k_i$。
:::

## $F_4$ 和 $E_8$

::: proposition prop:dynk-exceptional-roots (根系 $F_4$、$E_8$、$E_7$ 和 $E_6$) {lean="none: Mathlib does not construct the root systems F4, E6, E7 and E8 from lattices"}
除非另有指定的条件，下面各表中符号的所有选法都会出现。

1. $24$个向量$\pm\varepsilon_i \pm \varepsilon_j$（其中$i < j$）和$24$个向量$\pm\varepsilon_i$以及$\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2 \pm \varepsilon_3 \pm \varepsilon_4)$构成$\mathbb{R}^4$中的一个根系。它的基为
$$ \varepsilon_2 - \varepsilon_3, \quad \varepsilon_3 - \varepsilon_4, \quad \varepsilon_4, \quad \tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \varepsilon_4) $$
其图为$F_4$。
2. $112$个向量$\pm\varepsilon_i \pm \varepsilon_j$（其中$i < j$）和$128$个向量$\tfrac12\sum_{i=1}^8 \pm\varepsilon_i$（负号个数为偶数）构成$\mathbb{R}^8$中的一个根系。它的基为
$$ \alpha_1 = \tfrac12(\varepsilon_1 + \varepsilon_8) - \tfrac12(\varepsilon_2 + \dots + \varepsilon_7), \quad \alpha_2 = \varepsilon_1 + \varepsilon_2, \quad \alpha_i = \varepsilon_{i-1} - \varepsilon_{i-2} \ (3 \leq i \leq 8) $$ {#eq:dynk-e8-base}
其图为$E_8$。
3. 在$E_8$中，与根$\delta = \varepsilon_7 + \varepsilon_8$正交的根构成一个秩为$7$的根系，它有$126$个根，基为$\alpha_1, \dots, \alpha_7$。它的图是$E_7$。
4. 在$E_8$中，同时与$\delta$和$\delta' = \varepsilon_6 - \varepsilon_7$正交的根构成一个秩为$6$的根系，它有$72$个根，基为$\alpha_1, \dots, \alpha_6$。它的图是$E_6$。根$\delta$和$\delta'$生成一个根系$A_2$。
:::

::: proof
*$E_8$的公理。* 设$M$是$\mathbb{R}^8$中坐标全为整数或全在$\tfrac12 + \mathbb{Z}$中的向量组成的集合，且这些向量的坐标之和为偶数。这类向量的和与差仍属于$M$。我们断言，对所有$x, y \in M$都有$(x, y) \in \mathbb{Z}$。若两个向量的坐标都是整数，这显然成立。把一个坐标为半整数的向量写成$h + a$，其中$h = \tfrac12(1, \dots, 1)$，而$a_i$是整数。它的坐标之和是$4 + \sum a_i$，所以$\sum a_i$是偶数。对整数向量$y \in M$，得到$(h + a, y) = \tfrac12\sum y_i + (a, y) \in \mathbb{Z}$。对两个半整数向量，得到$(h + a, h + b) = 2 + \tfrac12\sum a_i + \tfrac12\sum b_i + (a, b) \in \mathbb{Z}$。

设$\Phi = \{v \in M : (v, v) = 2\}$。$\Phi$中坐标为整数的向量有两个坐标是$\pm1$，这样的向量有$\binom82 \cdot 4 = 112$个。对坐标为半整数的向量，每个坐标平方至少为$\tfrac14$，且$8 \cdot \tfrac14 = 2$。所以所有坐标都是$\pm\tfrac12$。若有$m$个负号，和就是$4 - m$，所以$m$是偶数，这样的向量有$2^7 = 128$个。因此$\Phi$就是第二部分的集合。它有限，张成$\mathbb{R}^8$，且不包含$0$。如果$v$和$cv$在$\Phi$中，那么$c^2 = 1$，故（R2）成立。对$\alpha, \beta \in \Phi$，有$\langle\beta, \alpha\rangle = (\beta, \alpha) \in \mathbb{Z}$。所以$s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$在$M$中，并且长度与$\beta$相同。所以它在$\Phi$中。

*$E_8$的基。* 设$\gamma = (0, 1, 2, 3, 4, 5, 6, 23)$。对$i < j$，数$(\gamma, \pm\varepsilon_i \pm \varepsilon_j)$都是整数，且不为$0$，因为$\gamma$的各坐标互不相同，并且$\geq 0$。$\gamma$的坐标之和是$44$。因此，这些坐标带符号相加得到偶数；并且和不等于$0$，因为$23 > 0 + 1 + \dots + 6 = 21$。所以对所有根，$(\gamma, \beta)$都是非零整数。我们有$(\gamma, \alpha_1) = \tfrac12(0 + 23 - 21) = 1$和$(\gamma, \alpha_2) = 0 + 1 = 1$，其余的$\alpha_i$是$0, 1, \dots, 6$中相邻项的差。由@lem:dynk-base-test可知，存在一个基。

所有根的长度都是$\sqrt2$，所以$c_{ij} = (\alpha_i, \alpha_j)$。根$\alpha_3, \dots, \alpha_8$构成一条链。根$\alpha_2$与$\alpha_3 = \varepsilon_2 - \varepsilon_1$的乘积是$1 - 1 = 0$，与$\alpha_4 = \varepsilon_3 - \varepsilon_2$的乘积是$-1$，与后面那些根的乘积是$0$。根$\alpha_1$与$\alpha_2$的乘积是$\tfrac12 - \tfrac12 = 0$，与$\alpha_3$的乘积是$-\tfrac12 - \tfrac12 = -1$，与后面那些根的乘积是$0$。所以该图是链$1, 3, 4, 5, 6, 7, 8$，其中顶点$2$与$4$相连。这就是$E_8$。

*$F_4$。* 设$M'$是$\mathbb{R}^4$中坐标全为整数或全在$\tfrac12 + \mathbb{Z}$中的向量组成的集合。它对和与差封闭。设$\Phi$是$v \in M'$中满足$(v, v) \in \{1, 2\}$的向量组成的集合。$\Phi$中的整数向量是$\pm\varepsilon_i$和$\pm\varepsilon_i \pm \varepsilon_j$。对半整数坐标，$(v, v)$等于$\tfrac14$乘以四个奇数的平方和。每个奇数的平方是$1$，或为$9$或更大。所以这个和是$4$，或至少为$12$；而$(v, v) \in \{1, 2\}$只留下坐标为$\pm\tfrac12$的$16$向量。因此$\Phi$是第一部分的集合。

它满足（R1）。如果$v$和$cv$在$\Phi$中，那么$c^2 \in \{\tfrac12, 1, 2\}$，且$c$是有理数，因为它的坐标是有理数。所以$c = \pm1$。对于（R4），设$\alpha, \beta \in \Phi$。如果$(\alpha, \alpha) = 1$，那么$\langle\beta, \alpha\rangle = 2(\beta, \alpha)$。这是一个整数，因为对所有$x, y \in M'$都有$2(x, y) \in \mathbb{Z}$：对两个半整数向量，$(x, y)$是$\tfrac14 + \tfrac12\mathbb{Z}$中四个数的和。如果$(\alpha, \alpha) = 2$，那么$\alpha = \pm\varepsilon_i \pm \varepsilon_j$和$\langle\beta, \alpha\rangle = (\beta, \alpha) = \pm\beta_i \pm \beta_j \in \mathbb{Z}$。所以$s_\alpha(\beta) \in M'$，且$\beta$的长度相同，故（R3）成立。

取基为$\gamma = (8, 3, 2, 1)$。它与$\Phi$的整数向量的内积是$\pm8, \pm3, \pm2, \pm1$，以及其中两个这样的内积之和与差，所以不为$0$。坐标之和是$14$。所以$\tfrac12(\pm8 \pm 3 \pm 2 \pm 1)$是整数；它不为$0$，因为$8 > 6$。这四个向量的值分别是$3 - 2$、$2 - 1$、$1$和$\tfrac12(8 - 6)$，都等于$1$。由@lem:dynk-base-test可知，它们构成一个基。相邻向量的内积是$-1$、$-1$和$-\tfrac12$，其余内积是$0$，平方长度是$2, 2, 1, 1$。所以$c_{12} = c_{21} = -1$、$c_{23} = -2$、$c_{32} = -1$和$c_{34} = c_{43} = -1$。这就是@ex:dynk-read-f4的矩阵。

*$E_7$和$E_6$。* 设$W$是$\mathbb{R}^8$的一个子空间。$E_8$在$W$中的根在它们张成的空间中构成一个根系：（R2）和（R4）自动继承，并且对$\alpha, \beta \in W$有$s_\alpha(\beta) \in W$。在第三部分中，$W$是$\delta$的正交补。我们验证$(\delta, \alpha_1) = -\tfrac12 + \tfrac12 = 0$，$\delta$与$\alpha_2, \dots, \alpha_7$正交，以及$(\delta, \alpha_8) = 1$。因此对根$\beta = \sum k_i\alpha_i$，有$(\delta, \beta) = k_8$。所以$\beta \in W$当且仅当$k_8 = 0$，且$\alpha_1, \dots, \alpha_7$满足$W$中的（B1）和（B2）。它们的图是$E_8$去掉顶点$8$，即$E_7$。在第四部分中，对$i \leq 6$和$(\delta', \alpha_7) = 1$也有$(\delta', \alpha_i) = 0$。所以与两者都正交的根满足$k_7 = k_8 = 0$，而$\alpha_1, \dots, \alpha_6$是一个基，其图为$E_6$。由于$(\delta, \delta') = -1$，根$\pm\delta$、$\pm\delta'$、$\pm(\delta + \delta')$构成根系$A_2$。

*数。* 一个根与$\delta$正交，当且仅当它的最后几个坐标满足$x_7 = -x_8$。这些是满足$i < j \leq 6$的$4 \cdot \binom62 = 60$个根$\pm\varepsilon_i \pm \varepsilon_j$，两个根$\pm(\varepsilon_7 - \varepsilon_8)$，以及$2 \cdot 2^5 = 64$个坐标为半整数的根。总和为$126$。若该根也与$\delta'$正交，则$x_6 = x_7 = -x_8$。满足这一性质的整数向量有$x_6 = x_7 = x_8 = 0$，共有$4 \cdot \binom52 = 40$个。其余情形下，$x_6$有$2$种选择，前五个符号有$2^4$种选择，因此共有$32$个根。总和为$72$。
:::

$E_8$的证明与第7章中$D_n$的证明类似。我们取一个对加法封闭的集合，其中所有向量的长度都为$\sqrt2$。在$\mathbb{R}^8$中，该集合还可以包含半整数向量，而所有乘积仍为整数。@fig:dynk-f4和@fig:dynk-e8-petrie在平面中展示了$F_4$和$E_8$。

::: figure fig:dynk-f4 {fig=a9-dynk-f4 width=0.62}
平面中$F_4$的$48$个根，其四个简单反射的乘积旋转$30^\circ$。$24$个长根用墨线绘制，$24$个短根用彩色绘制。每类根各形成两个环，每个环有$12$个点。
:::

::: figure fig:dynk-e8-petrie {fig=a9-dynk-e8-petrie width=0.8}
平面中$E_8$的$240$个根。八个简单反射的乘积旋转$12^\circ$。它们位于八个圆上，每个圆有$30$个根。若两根的夹角为$60^\circ$，就用一条线段把它们连起来；这两根要么都在外圈，要么一个在外圈、一个在次外圈。
:::

@fig:dynk-e8-petrie中的数$30$是$E_8$的八个简单反射之积的阶。第8章称它为 Coxeter 数，并列出每种类型的这一数值（@prop:wgrp-coxeter-table）。为作图，程序计算该乘积的幂，第一个等于单位元的幂是第$30$个。

## 所有九种类型

::: theorem thm:dynk-root-systems (不可约根系与图示) {lean="none: needs the classification of Dynkin diagrams, which Mathlib does not have"}
1. 对于@thm:dynk-diagrams的九种类型，每种都有一个不可约根系，其某个基具有这种图示。
2. 不同类型的根系互不同构。不可约根系的所有基都有相同的迪恩图。

因此，迪恩图在九种类型与同构意义下的不可约根系之间建立了双射。
:::

::: proof
1. 对于$A_n$、$B_n$、$C_n$和$D_n$，取@prop:rsys-classical和@ex:dynk-classical-matrices。对于$G_2$，取@ex:rsys-g2-coordinates；如第7.7节所示，其两个根构成一个基。其余四种在@prop:dynk-exceptional-roots中。这些图都是连通的，所以由@prop:dynk-connected可知，这些根系不可约。

2. 同构的根系具有相同的秩和相同的根数。因此，我们比较第9.1节表格中相同秩$n$的根数。只有在$n = 1$时才有$n(n + 1) = 2n^2$，且只有在$n = 3$时才有$n(n + 1) = 2n(n - 1)$，其中$D_n$不在列表中。例外类型的秩为$2$、$4$、$6$、$7$和$8$。在这些秩处，经典类型的根数分别为：秩$2$时为$6, 8$，秩$4$时为$20, 32, 24$。在秩$6$、$7$和$8$时，它们分别为$42, 72, 60$、$56, 98, 84$和$72, 128, 112$。因此，在每个秩$n \geq 3$处根数相同的只有$B_n$和$C_n$，在秩$6$处根数同为$72$的还有$E_6$。

同构保持配对关系。因此，它也保持根的数量 $s$，即对于存在根 $\beta \neq \pm\alpha$ 满足 $|\langle\beta, \alpha\rangle| \geq 2$ 的根 $\alpha$ 的数量。由 @prop:rsys-pairs 可知，这样的 $\alpha$ 比 $\beta$ 短。在 $B_n$ 中，它们是根 $\pm\varepsilon_i$，因此为 $s = 2n$。在 $C_n$ 中，它们是根 $\pm\varepsilon_i \pm \varepsilon_j$，因此为 $s = 2n(n - 1)$。在 $E_6$ 中，所有根长度相同，因此为 $s = 0$。在 $n \geq 3$ 中，这些数值不同。

现在设$\Phi$不可约，且有两个基。由@thm:dynk-diagrams，两个图都在列表中。由@thm:dynk-cartan-determines，$\Phi$与第1部分中两种类型各自的根系同构。所以这两种类型相同。至于最后一句话，@thm:dynk-cartan-determines说明具有相同图的根系同构，第1部分说明每种类型都会出现。
:::

所以不可约根系的类型是良定义的。对于可约根系，其类型是各部分的类型组成的列表，如$A_1 \times A_1$。

## 最高根

在第7章的$G_2$的哈斯图中，顶端有一个根。这一点对每一个不可约根系都成立。

::: definition def:dynk-highest-root (最高根)
设$\Phi$不可约，基为$\Delta$。$\Phi$关于$\Delta$的**最高根**是高度最大的正根$\theta$。
:::

::: lean def:dynk-highest-root
:::

::: proposition prop:dynk-highest (最高根是唯一的) {lean="none: the uniqueness of the highest root needs a long argument on irreducible root systems; Mathlib does not have it"}
设$\Phi$不可约，基为$\alpha_1, \dots, \alpha_n$。恰有一个正根$\theta$，使得没有$\theta + \alpha_i$是根。$\theta$的所有系数都为正。对每个根$\beta$，差$\theta - \beta$是简单根的整系数组合，系数$\geq 0$。
:::

::: proof
设$\theta = \sum k_i\alpha_i$为一个正根，使得没有$\theta + \alpha_i$是根。高度最大的根具有这一性质。由@cor:rsys-difference，$(\theta, \alpha_i) \geq 0$对所有$i$成立，所以对每个正根$\beta$都有$(\theta, \beta) \geq 0$。

*系数为正。* 设$I$为满足$k_i > 0$的$i$组成的集合，并令$j \notin I$。则$(\theta, \alpha_j) = \sum_{i \in I} k_i(\alpha_i, \alpha_j)$是一些数$\leq 0$的和，且$\geq 0$。所以每一项都是$0$，于是$\alpha_j$与所有满足$i \in I$的$\alpha_i$正交。由@prop:rsys-irreducible-base，不存在这样的$j$。

*没有正根$\delta$使$\theta + \delta$成为根。* 假设存在这样的$\delta$，并取其中高度最小的一个。它不是简单根。由@prop:rsys-add-simple，$\delta = \delta_1 + \alpha_i$，其中$\delta_1$是正根。令$\sigma = \theta + \delta$。则$(\sigma, \delta) = (\theta, \delta) + (\delta, \delta) > 0$，所以$(\sigma, \delta_1) > 0$或$(\sigma, \alpha_i) > 0$。第一种情形下，由@cor:rsys-difference，$\sigma - \delta_1 = \theta + \alpha_i$是根，这与事实矛盾。第二种情形下，$\sigma - \alpha_i = \theta + \delta_1$是根，但$\delta_1$的高度小于$\delta$。两种情形都不可能。

*只有一个。* 设$\theta' = \sum k'_i\alpha_i$是另一个具有该性质的根。则$(\theta, \theta') = \sum k'_i(\theta, \alpha_i)$，其中所有$k'_i > 0$，所有项都$\geq 0$。它们不全为$0$，因为$\theta \neq 0$。所以$(\theta, \theta') > 0$，且$\theta - \theta'$是根。若它为正，则$\theta' + (\theta - \theta')$是根，与对$\theta'$的上一步矛盾。若它为负，就交换$\theta$和$\theta'$。

*差。* 设$\beta$为正根。只要结果仍是根，就不断给$\beta$加上简单根。因为根只有有限个，这个过程会停止，并停止在$\theta$。所以$\theta - \beta$是简单根之和。对于负根$\beta$，给$\theta$加上$-\beta$。
:::

最后一步也是一个算法。其中无论怎样选择都不会出错。

::: algorithm alg:dynk-highest-root (最高根)
输入：不可约根系的卡坦矩阵。输出：最高根的系数。

1. 按@thm:dynk-cartan-determines的证明找出所有正根。
2. 从$\beta = \alpha_1$开始。只要某个$\beta + \alpha_i$是根，就把$\beta$替换为$\beta + \alpha_i$。
3. 返回$\beta$。
:::

```go file=examples/A9/dynkin/dynkin.go region=highest
for grown := true; grown; {
    grown = false
    for i := range beta {
        if up := add(beta, i, 1); roots.Has(up) {
            beta, grown = up, true
        }
    }
}
```

表格给出按@fig:dynk-opening编号的系数$k_1, \dots, k_n$。这些坐标所用的基见本章和第7章。

| 类型 | 最高根 | 系数 | 高度 |
| --- | --- | --- | --- |
| $A_n$ | $\varepsilon_1 - \varepsilon_{n+1}$ | $1, 1, \dots, 1$ | $n$ |
| $B_n$ | $\varepsilon_1 + \varepsilon_2$ | $1, 2, \dots, 2$ | $2n - 1$ |
| $C_n$ | $2\varepsilon_1$ | $2, \dots, 2, 1$ | $2n - 1$ |
| $D_n$ | $\varepsilon_1 + \varepsilon_2$ | $1, 2, \dots, 2, 1, 1$ | $2n - 3$ |
| $E_6$ | $\tfrac12(1, 1, 1, 1, 1, -1, -1, 1)$ | $1, 2, 2, 3, 2, 1$ | $11$ |
| $E_7$ | $\varepsilon_8 - \varepsilon_7$ | $2, 2, 3, 4, 3, 2, 1$ | $17$ |
| $E_8$ | $\varepsilon_7 + \varepsilon_8$ | $2, 3, 4, 6, 5, 4, 3, 2$ | $29$ |
| $F_4$ | $\varepsilon_1 + \varepsilon_2$ | $2, 3, 4, 2$ | $11$ |
| $G_2$ | $-\varepsilon_1 - \varepsilon_2 + 2\varepsilon_3$ | $3, 2$ | $5$ |

检查一行只需看三点：该向量是最长的根，它是具有这些系数的和，且它与所有简单根的内积$\geq 0$。于是$\theta + \alpha_i$比$\theta$长，所以它不是根，从而@prop:dynk-highest适用。长度很重要：在$B_n$中，短根$\varepsilon_1$与所有简单根的内积也$\geq 0$。在$E_8$中，最高根就是$\delta$本身。它与除$\alpha_8$外的所有简单根正交，这解释了为什么与它正交的根构成$E_7$。

长根给出了构造$G_2$的第二种方法（@fig:dynk-g2-in-a2）。取六边形$A_2$，再加一个较小的六边形。小六边形的顶点是$0$与两个相邻根组成的六个三角形的中心。同样，$F_4$以$D_4$为其长根，而@exr:dynk-f4由此开始。

::: figure fig:dynk-g2-in-a2 {fig=a9-dynk-g2-in-a2 width=0.58}
$G_2$由两个正六边形构成。墨线画的长根构成根系$A_2$，其简单根为$\alpha_2$和$3\alpha_1 + \alpha_2$。彩色的短根是外层正六边形中两个相邻根之和的三分之一。所以$2\alpha_1 + \alpha_2$是彩色三角形的中心。最高根是$3\alpha_1 + 2\alpha_2$。
:::

::: check chk:dynk-construction
1. $F_4$有多少个正根，以及具有这个根系的半单李代数的维数是多少？
2. 哪些根与$B_3$的最高根正交？这个根系的类型是什么？
3. $F_4$的最高根是长根。借助$\gamma = (8, 3, 2, 1)$找出高度最大的短正根。
:::
