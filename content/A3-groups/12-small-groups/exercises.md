---
title: 练习
---

::: exercise exr:cls-name-units {level=1}
求出每个群的阶分布，并用@sec:cls-table的表格说出这个群的名称。

1. $U(7)$ 和 $U(9)$。
2. $U(15)$ 和 $U(16)$。
:::

::: exercise exr:cls-name-shapes {level=1}
命名每一组。

1. 一个三边长度各不相同的长方体的旋转。
2. $S_4$的子群$\langle (1\ 2\ 3\ 4), (1\ 3) \rangle$。
3. $\mathbb{F}_2$上的可逆$2 \times 2$矩阵构成的群$\mathrm{GL}_2(\mathbb{F}_2)$。
:::

::: exercise exr:cls-profiles-ten {level=1}
求出$D_5$、$\mathbb{Z}/10$和$\mathbb{Z}/2 \times \mathbb{Z}/5$的阶分布。这三个群中哪两个是同构的？
:::

::: exercise exr:cls-count-orders {level=1}
阶为22、25、26、33、35和39的群各有多少个？请说出你用到的本章结论。
:::

::: exercise exr:cls-order-nine {level=2}
设$G$是一个阶为9且没有阶为9的元素的群。不用类方程证明$G$是阿贝尔群。取$a \neq e$和$H = \langle a \rangle$，并用@cor:act-smallest-prime-index证明$H$是正规子群。然后证明：对任意$b \in G$，用它对$H$作共轭，得到的是一个阶整除3的自同构，且$\operatorname{Aut}(H)$的阶为2。
:::

::: exercise exr:cls-order-21 {level=2}
设 $G = \mathbb{Z}/7 \rtimes_\varphi \mathbb{Z}/3$ 与 $\varphi_1(x) = 2x$。

1. 证明$2$在$U(7)$中的阶为3，因此$\varphi$是同态，并说明$G$不是阿贝尔群。
2. 证明每个满足$j \neq 0$的元素$(a, j)$的阶都为3，并求出$G$的阶分布。
3. 设$G'$是把$\varphi_1(x) = 4x$换成$2x$后得到的群。证明$(a, j) \mapsto (a, 2j)$是从$G'$到$G$的同构。
:::

::: exercise exr:cls-tell-twelve {level=2}
计算$D_6$、$A_4$和$\mathrm{Dic}_3$中阶为2和阶为3的元素个数，并找出每个群的中心。哪些不变量能将这三个群区分开？
:::

::: exercise exr:cls-two-p {level=2}
设$p$为奇素数，$G$是一个阶为$2p$的群。不假定@prop:cls-2p，证明$G$要么恰好有一个阶为2的元素，要么恰好有$p$个阶为2的元素。证明在第一种情形下，阶为2的元素在中心里，且$G$是循环群。
:::

::: exercise exr:cls-matrices {level=2}
说出每部分中两个矩阵生成的群的名字，并给出它的阶分布。

1. 具有实数元素的$A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$和$B = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$。
2. 具有复数元素的$I = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$和$J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。
:::

::: exercise exr:cls-compute {level=2 compute=true}
使用`smallgroups`包中的@alg:cls-isomorphic。

1. 对`All`中28个群组成的集合，打印`Profile`、`Center`和`Subgroups`，并把输出结果与@sec:cls-table的表格作比较。
2. 对每一对同阶的群运行`Isomorphism`，并检查它是否没有找出同构。
3. 建立$U(21)$的乘法表，并用`Isomorphism`找出与这张表匹配的群。
:::

::: exercise exr:cls-pq-choice {level=3}
设$p < q$是素数，且$p \mid q - 1$，设$b$和$c$是$U(q)$中两个阶为$p$的元素。证明$\mathbb{Z}/q \rtimes \mathbb{Z}/p$分别配上$\varphi_1(x) = bx$和$\varphi_1(x) = cx$后得到的两个群同构。用@prop:fab-field-cyclic把$c = b^j$写成$p \nmid j$的形式，并推广@exr:cls-order-21的第3部分。
:::

::: exercise exr:cls-abelian-p-cubed {level=3}
设$p$为素数。在$\mathbb{Z}/p^3$、$\mathbb{Z}/p^2 \times \mathbb{Z}/p$和$(\mathbb{Z}/p)^3$中分别计算满足$p x = 0$的$x$的个数。由此得出这三个群两两不同构，并用@thm:fab-structure证明每个阶为$p^3$的阿贝尔群都与它们中的一个同构。
:::

::: exercise exr:cls-dic3-order {level=3}
设$G = \langle a, x \mid a^6, \ x^2 = a^3, \ x a x^{-1} = a^{-1} \rangle$。证明$G$的每个元素都可写成$a^m x^n$，其中$0 \leq m < 6$且$0 \leq n \leq 1$。利用从@sec:cls-order-twelve到$\mathrm{Dic}_3$的同态，得出$|G| = 12$和$G \cong \mathrm{Dic}_3$。
:::

::: exercise exr:cls-twelve-no-six {level=3}
设$G$是一个阶为12的群，且有四个Sylow 3-子群。在不使用@thm:cls-order-twelve的情况下，证明如下。

1. $G$恰好有8个阶为3的元素。
2. 其余四个元素构成一个正规子群。
3. $G$没有阶为6的元素。使用@thm:syl-third中的$n_3 = [G : N_G(P)]$。
:::

::: exercise exr:cls-abelianization {level=3}
对阶为12的五个群$G$中的每一个，求它的换位子群$G'$和商群$G / G'$（@prop:hom-abelianization）。证明这五个商群能区分$A_4$、$D_6$和$\mathrm{Dic}_3$。
:::

::: exercise exr:cls-sixteen-compute {level=3 compute=true}
使用包 `smallgroups`。构造十二个阶为16的群：五个阿贝尔群分别为 @sec:cls-beyond、$D_4 \times \mathbb{Z}/2$、$Q_8 \times \mathbb{Z}/2$、`Twist(8, 2, a)`，用于 $a = 3, 5, 7$ 和 `Twist(4, 4, 3)`。

1. 求出每个群的阶分布，并找出阶分布相同的群。
2. 用`Center`和`Subgroups`证明这11个群中任意两个都不同构。
:::

::: exercise exr:cls-p-cubed {level=4 source=holder1893}
设$p$为奇素数，$G$是阶为$p^3$且非交换的群。证明@prop:cls-p-cubed，分$G$步进行。

1. 证明$|Z(G)| = p$和$G / Z(G) \cong \mathbb{Z}/p \times \mathbb{Z}/p$。使用@prop:act-p-group-center和@exr:hom-center-cyclic-quotient。
2. 设$[x, y] = x y x^{-1} y^{-1}$。证明每个$[x, y]$都在$Z(G)$中，证明当$n \geq 1$时$(x y)^n = x^n y^n [y, x]^{n(n-1)/2}$成立，并证明$x \mapsto x^p$是从$G$到$Z(G)$的同态。
3. 若对每个$x$都有$x^p = e$，选取$x, y$使其像生成$G / Z(G)$，并利用冯·迪克定理证明$G \cong U_3(\mathbb{F}_p)$。
4. 否则，设$a$的阶为$p^2$，并且$K$是$x \mapsto x^p$的核。求出满足$b \notin \langle a \rangle$的$b \in K$，并证明$G \cong \mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$满足$\varphi_1(x) = (1 + p) x$。
5. 证明第3部分和第4部分中的两个群不同构。
:::

::: exercise exr:cls-abelian-counts {level=4 source=besche2002 compute=true}
Besche、Eick和O'Brien的小群库列出了阶不超过2000的除1024以外的所有群。

1. 使用@prop:fab-count-p-power来计算阶为1024、1728和2000的阿贝尔群的个数。
2. 编写一个程序，对每个$n \leq 2000$，计算阶为$n$的阿贝尔群的个数。哪个阶的个数最多？有多少个$n$使这个个数为1？
3. 大约有$4.9 \cdot 10^{10}$个阶为1024的群。估计其中是阿贝尔群的比例。
:::
