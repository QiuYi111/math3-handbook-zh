---
title: 练习
---

::: exercise exr:act-orbits-examples {level=1}
求每个作用的轨道，以及给定点的稳定子。如果群是有限群，验证轨道-稳定子定理。

1. 由$S_6$中的$g = (1\ 2\ 3)(4\ 5)$生成的循环群，作用于$\{1, \dots, 6\}$；给定点为1。
2. 平面关于原点的旋转群，作用于$\mathbb{R}^2$；点$(1, 0)$。
3. $\mathrm{GL}_2(\mathbb{R})$通过$A \cdot v = Av$作用于$\mathbb{R}^2$；给定点为$(1, 0)$。
4. $D_4$作用于正方形的四条边；给定点为上边。
:::

::: exercise exr:act-classes-d4 {level=1}
在$D_4$中，求中心化子$C_{D_4}(r)$、$C_{D_4}(r^2)$和$C_{D_4}(s)$。验证每个中心化子的指数等于@ex:act-classes中对应共轭类的大小。
:::

::: exercise exr:act-tetrahedron {level=1}
用三种方法求正四面体旋转群的阶：根据它对4个顶点、4个面和6条边的作用。每次都要描述稳定子。
:::

::: exercise exr:act-check-action {level=1}
判断下列哪些规则定义了群在集合上的作用。

1. $G$作用于其子集构成的集合，$g \cdot A = gA = \{ga : a \in A\}$。
2. $G$作用于自身，$g \cdot x = x g^{-1}$。
3. $(\mathbb{R}, +)$作用于$\mathbb{R}^2$，$t \cdot (x, y) = (x + t, y)$。
4. $(\mathbb{R}, +)$作用于$\mathbb{R}^2$，$t \cdot (x, y) = (x + ty, y)$。
5. $\mathbb{R}^{\times}$作用于$\mathbb{R}$，$a \cdot x = a^2 x$。这个作用忠实的吗？
:::

::: exercise exr:act-necklaces-count {level=2}
用@eq:act-necklaces计算由5颗珠子和3种颜色组成的项链，以及由6颗珠子和3种颜色组成的项链的数量。对于前者，用@ex:act-necklaces之后关于素数的论证来检验答案。
:::

::: exercise exr:act-cube-faces {level=2}
用伯恩赛德引理和@ex:act-cube-colourings中的类。

1. 用六种不同颜色给立方体的六个面染色，每面一种颜色，在旋转下相同视为同一种，有多少种染法？
2. 把三个面染红、三个面染蓝，在旋转下相同视为同一种，有多少种染法？描述这些图案。
:::

::: exercise exr:act-normalizers-s4 {level=2}
在$S_4$中，求$\langle (1\ 2\ 3) \rangle$和$\langle (1\ 2\ 3\ 4) \rangle$的正规化子，以及$(1\ 2)$的中心化子。用@prop:act-class-size计算三个子群$\langle (1\ 2\ 3) \rangle$、$\langle (1\ 2\ 3\ 4) \rangle$和$\langle (1\ 2) \rangle$各自的共轭子群个数，并与@fig:act-classes-s4核对。
:::

::: exercise exr:act-order-p-cubed {level=2}
设$G$是一个阶为$p^3$的群，其中$p$为质数，且该群不是交换群。

1. 证明$|Z(G)| = p$。
2. 证明$G/Z(G)$是交换群且不是循环群。由此推出$G/Z(G) \cong \mathbb{Z}/p \times \mathbb{Z}/p$。
3. 对$D_4$和$Q_8$检验这两个结论。
:::

::: exercise exr:act-heisenberg {level=2}
设$p$为素数，设$H$为矩阵群
$$ \begin{pmatrix} 1 & a & c \\ 0 & 1 & b \\ 0 & 0 & 1 \end{pmatrix} , \qquad a, b, c \in \mathbb{Z}/p , $$
在乘法下。

1. 证明$|H| = p^3$，并说明$H$不是阿贝尔群。
2. 证明中心由满足$a = b = 0$的矩阵组成。
3. 证明每个中心外的类有$p$个元素，并写出类方程。
4. 对$p = 2$，与$D_4$的类方程比较。
:::

::: exercise exr:act-cube-axes-s3 {level=2}
立方体的旋转置换它的三条面轴，即穿过相对两面中心的直线。这给出从旋转群到$S_3$的一个同态。

1. 证明这个同态是满射的。
2. 证明其核有四个元素，并列出它们。
3. 在$S_4$中看这个结果，结合@ex:act-cube-s4：$S_4$的哪个正规子群是核？哪个商群同构于$S_3$？
:::

::: exercise exr:act-necklaces-compute {level=2 compute=true}
使用@alg:act-burnside这个包。

1. 计算由$n$颗珠子和2种颜色组成的项链的数量，其中$n \leq 12$，使用`CountOrbits`和`Induced`，并与@eq:act-necklaces比较。
2. 一个手链是可以在背面翻转的项链，因此其群是$D_n$。用两种颜色计算6个珠子的手链数量。哪两个@fig:act-necklaces的项链翻转后变成同一个手链？
:::

::: exercise exr:act-smallest-prime-proof {level=3}
证明 @cor:act-smallest-prime-index。设 $H$ 的指数为 $p$，且 $K$ 是 $G$ 作用于 $p$ 个 $H$ 的陪集的核，如 @prop:act-coset-action 所述。

1. 证明$[G : K] = p \, [H : K]$，且$[G : K]$整除$p!$。
2. 证明$[H : K]$整除$(p - 1)!$，且$[H : K]$的每个素因子都整除$|G|$。
3. 推出$[H : K] = 1$，所以$H = K$是正规的。
:::

::: exercise exr:act-index-two-odd {level=3}
设 $|G| = 2m$，其中 $m$为奇数。

1. 由柯西定理，$G$中有阶为$t$的元素。证明在$G$通过左乘作用于自身的作用下，$t$表现为$m$个互不相交的对换的乘积。
2. 用符号（@def:permutation-sign）证明$G$有指数为2的正规子群。
3. 推出：阶为$2m$且$m > 1$为奇数的群不是单群，并对$D_5$检验这一结论。
:::

::: exercise exr:act-cauchy-count {level=3}
设$p$是整除$|G|$的素数。用@thm:act-cauchy的证明说明，$G$中阶为$p$的元素个数模$p$同余于$-1$。再证明阶为$p$的子群个数模$p$同余于$1$。对$S_4$和$p = 2, 3$分别检验这两个计数。
:::

::: exercise exr:act-union-conjugates {level=3}
设$H$是有限群$G$的一个子群，且$H \neq G$。证明所有共轭子群$gHg^{-1}$的并集不是整个$G$。用@prop:act-class-size来计算并集中的元素个数。
:::

::: exercise exr:act-stabilizer-conjugate {level=3}
设$G$作用于$X$，设$x \in X$和$g \in G$。

1. 证明$G_{g \cdot x} = g G_x g^{-1}$。这是@prop:act-stabilizer-subgroup的第2部分。
2. 证明$X^{hgh^{-1}} = h \cdot X^g$，因此共轭元素有相同的不动点个数。
3. 设作用是传递的，令$N$为核。证明$N$是$G_x$的所有共轭的交集。
:::

::: exercise exr:act-polya {level=4 source=polya1937}
设$G$作用于一个由$n$个格组成的有限集合$C$。对$g \in G$，令$c_i(g)$为$g$在$C$上长度为$i$的循环个数。$G$的循环指数是多项式
$$ Z_G(x_1, \dots, x_n) = \frac{1}{|G|} \sum_{g \in G} x_1^{c_1(g)} x_2^{c_2(g)} \cdots x_n^{c_n(g)} . $$

1. 证明：用$k$种颜色给$C$着色，在$G$下的不同着色数为$Z_G(k, k, \dots, k)$。
2. 求立方体旋转作用于其各面的循环指数。
3. 代入$x_i = r^i + b^i$，求$r^3 b^3$的系数。与@exr:act-cube-faces比较。
4. 证明第3部分给出的代换能统计出恰有给定数量红色面的染色方案，并把旋转后相同的方案视为同一种。对恰有$j$个红色面的染色方案集合应用Burnside引理。
:::

::: exercise exr:act-commuting-probability {level=4 source=gustafson1973}
从有限群$G$中独立且均匀地随机选取两个元素$x$和$y$。设$k$为$G$的共轭类数目。

1. 证明满足$xy = yx$的数对个数为$\sum_x |C_G(x)| = k \, |G|$。对$G$在自身上的共轭作用应用Burnside引理。
2. 假设$G$不是阿贝尔群。利用@exr:hom-center-cyclic-quotient证明$|Z(G)| \leq |G|/4$。
3. 证明 $k \leq |Z(G)| + (|G| - |Z(G)|)/2$，并得出 $x$ 与 $y$ 可交换的概率至多为 $5/8$。
4. 证明$D_4$和$Q_8$达到界限$5/8$，并求出$S_3$和$S_4$的概率。
:::
