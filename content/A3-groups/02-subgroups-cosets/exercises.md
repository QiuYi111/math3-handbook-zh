---
title: 练习
---

::: exercise exr:cos-subgroups-z8 {level=1}
列出$\mathbb{Z}/8$和$\mathbb{Z}/10$的所有子群，并为每个子群写出一个生成元，画出它们的子群格图。
:::

::: exercise exr:cos-cosets-4z {level=1}
1. 写出 $4\mathbb{Z}$ 在 $\mathbb{Z}$ 中的陪集。$[\mathbb{Z} : 4\mathbb{Z}]$ 是什么？
2. 写出 $\langle 4 \rangle$ 在 $\mathbb{Z}/12$ 中的陪集，并验证每个陪集的元素个数等于 $\langle 4 \rangle$。
:::

::: exercise exr:cos-orders-u12 {level=1}
求$U(12) = \{1, 5, 7, 11\}$中每个元素的阶。证明$U(12)$不是循环群，并且它同构于$V_4$。
:::

::: exercise exr:cos-which-subgroups {level=1}
哪些集合是子群？为每个答案给出理由。

1. $\{0, 4, 8\}$在$\mathbb{Z}/12$中。
2. $\{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$在$S_4$中。
3. $\{e, (1\ 2), (1\ 3)\}$在$S_3$中。
4. 对角线上具有正对角元素的对角矩阵$\mathrm{GL}_2(\mathbb{R})$。
5. 模为2的复数，在乘法下的集合为$\mathbb{C}^\times$。
:::

::: exercise exr:cos-cyclic-order {level=2}
求每个循环子群的阶。

1. $\langle 8 \rangle$在$\mathbb{Z}/12$中。
2. $\langle (1\ 2\ 3)(4\ 5) \rangle$在$S_5$中。
3. $\langle 3 \rangle$在$U(7)$中。是$U(7)$循环的吗？
4. $\langle r^2 \rangle$在$D_6$中。
:::

::: exercise exr:cos-subgroups-z24 {level=2}
列出 $\mathbb{Z}/24$的子群，每个子群给出一个生成元及其阶。哪些子群包含 $\langle 8 \rangle$？哪些子群包含在 $\langle 4 \rangle$中？
:::

::: exercise exr:cos-union {level=2}
设$H$和$K$是群$G$的子群。证明：$H \cup K$是子群，当且仅当$H \subseteq K$或$K \subseteq H$。*提示。*若两者都不成立，取$h \in H \setminus K$和$k \in K \setminus H$，并考虑$hk$落在哪里。
:::

::: exercise exr:cos-cayley-z2-z4 {level=2}
设$G$是由满足$a$∈$\mathbb{Z}/2$且$b$∈$\mathbb{Z}/4$的数对$(a, b)$组成的集合，按坐标相加。则$G$是一个8阶阿贝尔群。

1. 画出$G$关于生成元$(1, 0)$和$(0, 1)$的凯莱图。
2. 求每个元素的阶。$G$是否是循环群？$G$是否与$D_4$同构？
:::

::: exercise exr:cos-product-formula-s3 {level=2}
1. 在$S_3$中设$H = \langle (1\ 2) \rangle$和$K = \langle (1\ 2\ 3) \rangle$。用乘积公式求$|HK|$，然后列出$HK$。
2. 在$D_4$中令$H = \langle s \rangle$和$K = \langle rs \rangle$。列出$HK$和$KH$。它们相等吗？其中任何一个是子群吗？
:::

::: exercise exr:cos-cosets-d4-right {level=2}
在$D_4$中令$H = \langle s \rangle = \{e, s\}$。列出右陪集$Hg$，使用$sr = r^{-1}s$。哪些右陪集也是左陪集？与@fig:cos-cosets-d4比较。
:::

::: exercise exr:cos-subgroups-s4 {level=2 compute=true}
用@alg:cos-all-subgroups中的程序包研究$S_4$，其生成元为$(1\ 2\ 3\ 4)$和$(1\ 2)$。

1. $S_4$有多少个子群？每个阶分别有多少个？
2. 验证每一个阶是否整除 24。哪些 24 的因数会作为子群的阶出现？
3. 一个阶为4的子群包含$e$以及三个不相交对换的乘积。有多少个阶为4的循环子群？
:::

::: exercise exr:cos-finite-order-test {level=3}
设$H$是群$G$的一个非空子集，且对乘法封闭。

1. 假设$H$中的每一个元素都有有限阶。证明$H$是一个子群。
2. 在$\mathbb{Z}$中找出一个这样的集合$H$：它不是子群；并说明$H$中哪个元素具有无限阶。
:::

::: exercise exr:cos-finitely-many-subgroups {level=3}
证明：只有有限多个子群的群必为有限群。*提示。*先取一个无限阶元素。再假设所有元素都有有限阶，然后考察循环子群$\langle g \rangle$。
:::

::: exercise exr:cos-a4-second-proof {level=3}
本题给出另一个证明：$A_4$没有阶为6的子群。

1. 列出$A_4$中12个元素的阶。证明没有元素的阶为6。
2. 假设$H \le A_4$的阶为6。利用@exr:grp-cayley-1854可得$H \cong S_3$，因此$H$中有三个阶为2的元素。
3. 证明这三个元素与$e$在$H$中组成一个4阶子群，从而得到矛盾。
:::

::: exercise exr:cos-even-order {level=3}
设$G$是偶数阶有限群。证明$G$中有2阶元素。*提示。*把每个元素与它的逆元配对。
:::

::: exercise exr:cos-wilson {level=3}
设$p$为一个质数。

1. 证明$U(p)$中只有$1$和$p - 1$与自身互逆。*提示。*若$x^2 \equiv 1$，则$p$整除$(x - 1)(x + 1)$。
2. 将$U(p)$中每个元素与其逆元配对，并证明$(p - 1)! \equiv -1 \pmod p$。这就是威尔逊定理。
:::

::: exercise exr:cos-q8-cosets {level=3}
1. 证明$Q_8$的每个子群$H$对$Q_8$中的每个$g$都满足$gH = Hg$。*提示。*利用@fig:cos-q8-lattice和各子群的指数。
2. 证明$D_4$存在一个子群，对于该子群此性质不成立。
:::

::: exercise exr:cos-finite-field-cyclic {level=4 source=dummitfoote2004}
设$F$是域，$G$是乘法群$F^\times$的$n$阶有限子群。证明$G$是循环群。可以用这个事实：$F$上次数为$d$的多项式在$F$中至多有$d$个根。

1. 对$d \mid n$，设$\psi(d)$为$G$中阶为$d$的元素个数。若$\psi(d) > 0$，取阶为$d$的元素$g$。证明$d$阶的每个元素都是$x^d - 1$的根，因而属于$\langle g \rangle$。由此得出$\psi(d) \le \varphi(d)$。
2. 使用@prop:cos-phi-sum证明对每个$d \mid n$都有$\psi(d) = \varphi(d)$，特别地，有$\psi(n) \geq 1$。
3. 找出$U(11)$和$U(13)$的一个生成元。
:::

::: exercise exr:cos-lagrange-original {level=4 source=roth2001}
拉格朗日还没有群的概念。他研究$n$个变量$x_1, \dots, x_n$的函数$f$，以及变量作置换后所得的函数；他的结论是，所得不同函数的个数整除$n!$。

1. 证明$S_n$中满足$f(x_{\sigma(1)}, \dots, x_{\sigma(n)}) = f(x_1, \dots, x_n)$的置换$\sigma$构成$S_n$的一个子群$H$。
2. 证明：两个置换给出相同的函数，当且仅当它们属于$H$的同一个左陪集。由此得出函数的个数是$n!/|H|$。
3. 求出由$f = x_1 x_2 + x_3 x_4$得到的三个函数，以及阶为8的子群$H$。
:::
