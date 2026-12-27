---
title: 练习
---

::: exercise exr:grp-fill-tables {level=1}
写出每个群的凯莱表，并求出每个元素的逆。

1. $\mathbb{Z}/3$在加法下。
2. $U(10) = \{1, 3, 7, 9\}$在模 10 的乘法下。
3. $\{1, -1, i, -i\}$在复数乘法下。
:::

::: exercise exr:grp-test-axioms {level=1}
下列哪些是群？对每个不是群的，指出哪一个公理不成立。

1. $\mathbb{Z}$在减法下。
2. 乘法下的正有理数。
3. 加法下的奇整数。
4. $\{0, 1, 2, 3\}$在模 4 的乘法下。
5. 除$-1$以外的实数，运算为$a * b = a + b + ab$。
:::

::: exercise exr:grp-orders-small {level=1}
1. 求$\mathbb{Z}/8$中每个元素的阶。
2. 求$U(10)$中每个元素的阶。是否存在一个元素，它的幂给出整个$U(10)$？
:::

::: exercise exr:grp-permutation-products {level=1}
在$S_4$中设$\sigma = (1\ 2\ 3)$，$\tau = (2\ 4)$。用循环记号计算$\sigma\tau$、$\tau\sigma$、$\sigma^{-1}$和$(\sigma\tau)^{-1}$。验证$(\sigma\tau)^{-1} = \tau^{-1}\sigma^{-1}$。
:::

::: exercise exr:grp-roots-of-unity {level=1}
设 $\zeta = \cos(2\pi/6) + i \sin(2\pi/6)$。

1. 对$k = 0, 1, \dots, 5$，把$\zeta^k$写成$a + bi$的形式。
2. 求每个$\zeta^k$在$\mathbb{C}^\times$中的阶。
3. 证明$\{1, \zeta^2, \zeta^4\}$在乘法下构成一个群。
:::

::: exercise exr:grp-table-d4 {level=2}
写出$D_4$的凯莱表，元素按$e, r, r^2, r^3, s, rs, r^2 s, r^3 s$的顺序排列。用@eq:grp-dihedral-products的规则计算，不要画方块。然后求出每个元素的阶。
:::

::: exercise exr:grp-order-of-power {level=2}
1. 设$g$的阶是 18。求$g^4$、$g^6$、$g^9$和$g^{10}$的阶。
2. 证明：对群中的任意元素$g$，$g^{-1}$和$g$的阶相同。
3. 证明：对群中的任意元素$g$和$h$，$g$和$hgh^{-1}$的阶相同。
:::

::: exercise exr:grp-exponent-two {level=2}
设$G$是一个群，其中对每个$g$都有$g^2 = e$。证明$G$是阿贝尔群。给出一个含四个元素的这种群的例子。
:::

::: exercise exr:grp-square-of-product {level=2}
证明：群$G$是阿贝尔群，当且仅当对$G$中所有$a$和$b$，$(ab)^2 = a^2 b^2$都成立。
:::

::: exercise exr:grp-units-isomorphic {level=2}
1. 证明$U(10)$与$\mathbb{Z}/4$同构。给出这个同构映射。
2. 证明$U(8)$与$U(12)$同构。给出这个同构映射。
3. 证明$U(16)$不与$\mathbb{Z}/8$同构。
:::

::: exercise exr:grp-dihedral-reflections {level=2}
设 $n \geq 3$。

1. 证明每一个元素$r^k s$的阶为 2。
2. 两个反射的乘积是一个旋转：$(r^a s)(r^b s) = r^{a-b}$。
3. 证明$D_n$中的每一个元素都是两个反射$s$和$rs$的乘积。
:::

::: exercise exr:grp-closure-compute {level=2 compute=true}
使用`perm`和`cayley`的@alg:grp-closure。

1. 求 $(1\ 2\ 3\ 4)$ 与 $(1\ 2)$ 在 $S_4$ 中的所有乘积。共有多少个？统计每个阶的元素个数。
2. 对$(1\ 2\ 3\ 4)$和$(1\ 3)$做同样的处理。你将会发现哪个群？
3. 求$(1\ 2\ 3)$与$(1\ 2)(3\ 4)$的乘积。一共有多少个？
:::

::: exercise exr:grp-cancellation-group {level=3}
设$G$为一个有限集，其运算满足结合律，并具有消去律：$ab = ac$蕴含$b = c$，且$ba = ca$蕴含$b = c$。

1. 证明$G$是一个群，如果它不为空。
2. 以一个例子说明这对无限集不成立。
:::

::: exercise exr:grp-cube-rotations {level=3}
立方体的旋转是指一种绕通过其中心的轴转动的对称操作。

1. 证明立方体有 24 种旋转方式。先数一个面的位置，再数其轴上的转动。
2. 按旋转轴分类：通过两个相对面的中心，通过两个相对顶点，以及通过两条相对棱的中点。找出每种旋转的阶数。
3. 将每个阶的元素个数与你对@exr:grp-closure-compute的答案进行比较。
:::

::: exercise exr:grp-bracketings {level=3}
四个因子的乘积$abcd$有五种加括号的方式，例如$((ab)c)d$和$a(b(cd))$。设$b_n$为给$n$个因子的乘积累加括号的方式数，其中$b_1 = b_2 = 1$。

1. 证明当$n \geq 2$时，$b_n = b_1 b_{n-1} + b_2 b_{n-2} + \dots + b_{n-1} b_1$成立。用加括号乘积的最后一项，如同证明@prop:grp-general-associativity时一样。
2. 求 $b_5$ 和 $b_6$。
:::

::: exercise exr:grp-gl2-f2 {level=3}
设$\mathbb{F}_2 = \{0, 1\}$是含有两个元素的域。

1. 证明$\mathrm{GL}_2(\mathbb{F}_2)$有六个元素，并列出它们。
2. 每个矩阵$A$在$\mathrm{GL}_2(\mathbb{F}_2)$中将$\mathbb{F}_2^2$的三个非零向量$(1, 0)$、$(0, 1)$和$(1, 1)$进行置换。这给出了从$\mathrm{GL}_2(\mathbb{F}_2)$到$S_3$的同构。
:::

::: exercise exr:grp-cayley-1854 {level=4 source=cayley1854}
兰兰关于群的第一篇论文指出，阶为4的群的乘法表只有两种可能，阶为6的群也是如此。证明这两个结论，不使用拉格朗日定理。

1. 设$G$的阶为4。证明没有元素的阶为3。然后证明$G \cong \mathbb{Z}/4$或$G \cong V_4$。
2. 设$G$的阶为6。证明没有元素的阶为4或5，然后证明$G$中存在阶为3或阶为6的元素。利用@exr:grp-exponent-two排除$g^2 = e$对所有$g$成立的情况。
3. 设$a$的阶为3且$b \notin \{e, a, a^2\}$。证明$G = \{e, a, a^2, b, ab, a^2 b\}$、$b^2 = e$或$G$是循环群，且$ba = ab$或$ba = a^2 b$。推得$G \cong \mathbb{Z}/6$或$G \cong S_3$。
:::
