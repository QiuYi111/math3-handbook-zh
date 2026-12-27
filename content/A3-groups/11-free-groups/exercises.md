---
title: 练习
---

::: exercise exr:pres-reduce-words {level=1}
求每个词在$F_2$中的约化形式，并说明其中哪些等于$1$。

1. $a b b^{-1} a^{-1} b$.
2. $a^{-1} b a b^{-1} b a^{-1} b^{-1} a$.
3. $a b a^{-1} b^{-1} b a b^{-1} a^{-1}$.
4. $(a b)^3 (b^{-1} a^{-1})^3$.
:::

::: exercise exr:pres-small-orders {level=1}
求每个群的阶，并命名该群。

1. $\langle a \mid a^6 \rangle$.
2. $\langle a, b \mid a^2, b^2, a b a^{-1} b^{-1} \rangle$.
3. $\langle a, b \mid a, b^3 \rangle$.
4. $\langle a, b \mid a^2, b, (ab)^2 \rangle$.
:::

::: exercise exr:pres-dihedral-check {level=1}
在$D_5$中，令$r$为旋转$2\pi/5$的旋转，令$s$为一个反射。验证$r^5 = e$、$s^2 = e$和$(sr)^2 = e$，并把元素$r s r^2 s r$写成$r^m s^n$的形式，其中$0 \leq m < 5$，$0 \leq n < 2$。
:::

::: exercise exr:pres-rank-count {level=1}
使用@eq:pres-schreier-rank。在$F_2$中，指数为4的子群的秩是多少？在$F_5$中，指数为2的子群的秩是多少？证明$F_3$没有秩为4的有限指数自由子群。
:::

::: exercise exr:pres-torsion-free {level=2}
证明自由群$F(S)$的每个元素$w \neq 1$的阶都是无限的。把约化词$w$写成$u v u^{-1}$，其中$u$尽可能长，并证明对每个$m \geq 1$，$v^m$都是约化的。
:::

::: exercise exr:pres-two-reflections {level=2}
设 $n \geq 2$。证明 $\langle a, b \mid a^2, b^2, (ab)^n \rangle \cong D_n$，其中 $D_2$是来自 @exr:pres-small-orders的阶为 4 的群。使用 $D_n$的反射 $s$ 和 $s r$作为下界，元素 $ab$作为上界。
:::

::: exercise exr:pres-quaternion {level=2}
证明$Q_8 \cong \langle i, j \mid i^4, \ i^2 = j^2, \ j i j^{-1} = i^{-1} \rangle$。利用关系，把每个元素写成$i^m j^n$的形式，其中$0 \leq m < 4$，$0 \leq n < 2$，并用冯·迪克定理得到下界。
:::

::: exercise exr:pres-abelianize-free {level=2}
证明$F_n$的阿贝尔化$F_n / F_n'$同构于$\mathbb{Z}^n$。用普遍性质得到同态$F_n \to \mathbb{Z}^n$，再用商群的普遍性质得到反方向的同态。
:::

::: exercise exr:pres-tc-small {level=2}
设$G = \langle a, b \mid a^3, b^2, abab \rangle$。在$H = \langle a \rangle$上手动运行托德-科克塞特方法。求出$[G : H]$和$|G|$，并说出$G$的名称。
:::

::: exercise exr:pres-braid-center {level=2}
在$B_3$中，取$\Delta = \sigma_1 \sigma_2 \sigma_1$。证明$\Delta \sigma_1 = \sigma_2 \Delta$和$\Delta \sigma_2 = \sigma_1 \Delta$。由此推出$\Delta^2 = (\sigma_1 \sigma_2)^3$与$B_3$中的每个元素都可交换，并且证明$\Delta^2 \neq e$。
:::

::: exercise exr:pres-compute {level=2 compute=true}
使用`toddcoxeter`包中的函数`Order`和`Enumerate`。

1. 求 $\langle a, b \mid a^n, b^2, (ab)^2 \rangle$ 对 $n = 2, \dots, 8$ 的阶，并与 @exr:pres-two-reflections 比较。
2. 求$\langle a, b \mid a^2, b^3, (ab)^7, (a b a^{-1} b^{-1})^4 \rangle$的阶，以及它在$\langle b \rangle$中的指数。
3. 运行 `Order` 在 $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$ 上。会发生什么？
:::

::: exercise exr:pres-universal-unique {level=3}
设$S$为一个集合，$G$为一个群，$\iota : S \to G$为一个映射，且具有性质@thm:pres-universal：对每一个群$K$和每一个映射$f : S \to K$，存在唯一的同态映射$\varphi : G \to K$满足$\varphi \circ \iota = f$。证明存在一个同构映射$F(S) \to G$，将每个$x \in S$映射到$\iota(x)$。
:::

::: exercise exr:pres-rank-abelianize {level=3}
完整给出@prop:pres-rank的第二种证明：如果$F(S) \cong F(T)$，其中$S$和$T$都是有限的，那么$|S| = |T|$。使用@exr:pres-abelianize-free和@thm:fab-rank-invariant。
:::

::: exercise exr:pres-index-two {level=3}
证明$F_2$恰好有三个指数为2的子群。对每一个子群，画出施雷尔图（Schreier graph），选一棵生成树，并求出一组基。验证每个子群（的基）的秩都是3。
:::

::: exercise exr:pres-commutator-infinite {level=3}
设$N = F_2'$为$F_2$的换位子群。

1. 证明$N$是同态$F_2 \to \mathbb{Z}^2$的核，其中$a \mapsto (1, 0)$和$b \mapsto (0, 1)$。
2. 证明$N$的施雷尔图是@fig:pres-z2-cells的方形网格：其顶点是$\mathbb{Z}^2$的点。
3. 利用@prop:pres-schreier-index的证明，说明$N$是自由的，且有一组无限的基，并由此推出$N$不是有限生成的。
:::

::: exercise exr:pres-von-dyck {level=4 source=dyck1882}
设$G_n = \langle a, b \mid a^2, b^3, (ab)^n \rangle$。

1. 证明$G_2 \cong S_3$、$G_3 \cong A_4$、$G_4 \cong S_4$和$G_5 \cong A_5$的阶分别为6、12、24和60。使用$\langle b \rangle$上的Todd-Coxeter方法得到上界。
2. 在复平面上，设$\omega = e^{2\pi i/3}$、$\alpha(z) = 1 - z$和$\beta(z) = \omega z$。证明$a \mapsto \alpha$、$b \mapsto \beta$是从$G_6$到$\mathbb{C}$上的双射群的同态，并且$G_6$是无限的。
:::

::: exercise exr:pres-schreier-transversal {level=4 source=schreier1927}
设$H$是$F_k$的有限指数子群。施雷尔横截是一个由约化词组成的集合$T$，$H$的每个右陪集各有一个词，并且$T$中每个词的任一初始部分也都在$T$中。

1. 证明生成树的词$t_v$（如@prop:pres-schreier-index中那样）构成一个施雷尔横截。
2. 证明每个施雷尔横截都以这种方式来自一棵生成树。
3. 对于$t \in T$和$x \in S$，设$\overline{tx}$是$T$中属于陪集$H t x$的元素。证明非平凡元素$t x (\overline{tx})^{-1}$构成$H$的一个基。
:::

::: exercise exr:pres-tc-octahedral {level=4 source=toddcoxeter1936}
设 $G = \langle a, b \mid a^2, b^3, (ab)^4 \rangle$。对 $H = \langle b \rangle$ 运行 Todd-Coxeter 方法，并证明 $[G : H] = 8$。推得 $|G| = 24$。证明 $G$ 与立方体的旋转群同构，且 $H$ 的 8 个陪集对应立方体的 8 个顶点。
:::
