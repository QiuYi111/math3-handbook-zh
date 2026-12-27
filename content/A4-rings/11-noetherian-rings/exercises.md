---
title: 练习
---

::: exercise exr:noeth-generators-monomial {level=1}
在$F[x, y]$中设$I = (x^3 y, x^2 y^2, x y^4, x^5, x^2 y^3)$。

1. 画出$I$的单项式作为$\mathbb{N}^2$中的点，并求出$I$的极小生成元。
2. $x^4 y + x y^5$在$I$中吗？$x^4 + x y^5$呢？
3. $y$的某个幂是否属于$I$？这对$F[x, y]/I$的维数说明了什么？
:::

::: exercise exr:noeth-is-noetherian {level=1}
判断哪些环是诺特环，并为每一个给出理由。

1. $\mathbb{Z}[x, y]/(x^2 - y^3)$.
2. $\mathbb{Q}[x_1, x_2, \dots]$，有无穷多个变量。
3. $\mathbb{Z}[\tfrac13, i]$.
4. $\mathbb{F}_2[x]/(x^5)$.
5. 分子为$a/b$、分母$b$为奇数的有理数环。
:::

::: exercise exr:noeth-small-varieties {level=1}
在$\mathbb{R}^2$中画出这些仿射代数簇。

1. $V(x^2 - y^2)$ 和 $V(x^2 + y^2)$。
2. $V(xy, x - 1)$ 和 $V(xy, x^2 + y^2 - 4)$。
3. $V(y - x^2, y - 1)$ 和 $V((y - x^2)(y - 1))$。
:::

::: exercise exr:noeth-fractions {level=2}
设$R$为诺特整域，分式域为$K$；设$S \subseteq R$是由非零元素组成的集合，满足$1 \in S$，且对$s, t \in S$有$st \in S$。设$S^{-1}R \subseteq K$为由分数$a/s$组成的环，其中$a \in R$且$s \in S$，如@def:idom-ring-of-fractions所述。

1. 对$S^{-1}R$的理想$J$，证明$J \cap R$是$R$的理想，且$J$是由分数$a/s$组成的集合，其中$a \in J \cap R$且$s \in S$。
2. 可得$S^{-1}R$是诺特环。因此$\mathbb{Z}_{(p)}$和$\mathbb{Z}[\tfrac1n]$也是诺特环。
:::

::: exercise exr:noeth-minimal-generators {level=2}
在$F[x, y]$中设$I = (x^3, x^2 y, y^4, x y^3) + (x^2 y^2)$。

1. 求$I$的极小生成元，并画出阶梯图。
2. 列出标准单项式，并求$F[x, y]/I$的维数。
3. 在$F[x, y]$中找出一个单项式理想，它有四个极小生成元，且其商环的维数为$6$。
:::

::: exercise exr:noeth-surjective-injective {level=2}
设$M$为诺特模，$\varphi : M \to M$为满同态。

1. 证明$\ker \varphi \subseteq \ker \varphi^2 \subseteq \ker \varphi^3 \subseteq \cdots$，且该链在某个$\ker \varphi^n$处停止。
2. 设 $\varphi(m) = 0$。写出 $m = \varphi^n(m')$，并证明 $m = 0$。因此 $\varphi$是单射的。
3. 找出一个从$\mathbb{Z}$-模$\mathbb{Z}[\tfrac12]/\mathbb{Z}$到自身的满同态，且该同态不是单射的。哪一个假设不成立？
:::

::: exercise exr:noeth-z-x-squared {level=2}
设$R = \mathbb{Z}[x]/(x^2)$，记$\varepsilon$为$x$的类。

1. 用两种方法证明$R$是诺特环：由@cor:noeth-polynomials，以及把它看成基为$1, \varepsilon$的$\mathbb{Z}$-模，由@prop:noeth-fg-module。
2. 证明理想$(2, \varepsilon)$不是主理想。
3. $(\varepsilon)$是素理想吗？是准素理想吗？
:::

::: exercise exr:noeth-ideal-of-points {level=2}
设$F$是一个域。

1. 证明对点$a \in F^n$有$I(\{a\}) = (x_1 - a_1, \dots, x_n - a_n)$，且它是极大理想。
2. 证明每个有限集$X \subseteq F^n$都是仿射代数簇，且$V(I(X)) = X$。
3. 求两个多项式$f, g \in \mathbb{R}[x, y]$，使$V(f, g) = \{ (0, 0), (1, 0), (0, 1) \}$。
:::

::: exercise exr:noeth-power-series {level=3}
设$R$是诺特环。证明形式幂级数环$R[[x]]$是诺特环。仿照@thm:noeth-hilbert-basis的证明，用最低次项代替首项。

1. 对$R[[x]]$的理想$I$和$d \geq 0$，令$L_d$为这样的$a \in R$的集合：$I$有一个元素$a x^d + (\text{higher terms})$，再加上$0$。证明$L_0 \subseteq L_1 \subseteq \cdots$是$R$的理想，并按证明中那样选取$N$和元素$f_{d,j}$。
2. 设 $f \in I$。减去$f_{d,j}$的组合，逐项消去$f$中次数为$0, 1, \dots, N - 1$的项。
3. 对次数$e \geq N$，每个次数的组合系数构成幂级数。证明它们在$R[[x]]$中收敛，并且$f$属于由$f_{N,j}$以及满足$d < N$的$f_{d,j}$生成的理想。
:::

::: exercise exr:noeth-hilbert-contradiction {level=3}
给出@thm:noeth-hilbert-basis的另一个证明。假设$I \subseteq R[x]$不是有限生成的。选取度数最小的$f_1 \in I$，然后选取度数最小的$f_{k+1} \in I \setminus (f_1, \dots, f_k)$。

1. 证明 $\deg f_1 \leq \deg f_2 \leq \cdots$。
2. 设$a_k$为$f_k$的首项系数。证明链$(a_1) \subseteq (a_1, a_2) \subseteq \cdots$终止，因此$a_{k+1} = \sum_{j \leq k} r_j a_j$对某些$k$和$r_j \in R$成立。
3. 证明$f_{k+1} - \sum_{j \leq k} r_j x^{\deg f_{k+1} - \deg f_j} f_j$与$f_{k+1}$的选择相矛盾。
:::

::: exercise exr:noeth-dickson-induction {level=3}
不使用环，通过对$n$的归纳证明@thm:noeth-dickson的第2部分。

1. 证明：任何自然数无限序列都有一个不递减的无限子序列。
2. 设$\alpha(1), \alpha(2), \dots$是$\mathbb{N}^n$中的序列。取一个子序列，使其首项不递减，并对其余$n - 1$个分量应用归纳假设。
3. 由第2部分推出@thm:noeth-dickson的第1部分：如果某个单项式理想没有有限生成元集，就可以选取$I$中的单项式$x^{\alpha(1)}, x^{\alpha(2)}, \dots$，使得$x^{\alpha(k+1)} \notin (x^{\alpha(1)}, \dots, x^{\alpha(k)})$。
:::

::: exercise exr:noeth-subring-not-noetherian {level=3}
设$F$为一个域，$S = F[x, xy, xy^2, xy^3, \dots]$是$F[x, y]$中由$F$及单项式$xy^k$生成的子环。

1. 证明单项式$x^a y^b$属于$S$当且仅当$a = b = 0$或$a \geq 1$。
2. 设$I_k = (x, xy, \dots, xy^k)$是$S$中的理想。证明$xy^{k+1} \notin I_k$，因此$I_k$构成的链不终止。
3. 可得出：诺特环的子环不必是诺特环。
:::

::: exercise exr:noeth-two-decompositions {level=3}
设$I = (x^2, xy)$是$F[x, y]$中的理想。

1. 设$M$是环$R$的一个极大理想，且$k \geq 1$。证明$M$中的每个元素模$M^k$都是幂零的，且$R$中不在$M$内的每个元素模$M^k$都是单位。由此得出$M^k$是$M$-准素的。
2. 证明$I = (x) \cap (x^2, y) = (x) \cap (x, y)^2$。两者都是准素分解，其根分别为$(x)$和$(x, y)$。
3. 证明对每个$c \in F$都有$I = (x) \cap (x^2, y + cx)$。所以当$F$无限时，$I$有无穷多个准素分解。
:::

::: exercise exr:noeth-hilbert1890 {level=4 source=hilbert1890}
希尔伯特针对型，即齐次多项式，陈述了基定理。从$x_1, \dots, x_n$中型的任意无限序列$F_1, F_2, \dots$，可以选出$m$，使得该序列中的每个型都是$A_1 F_1 + \dots + A_m F_m$，其中$A_i$是多项式。

1. 从@cor:noeth-polynomials推导出此命题。
2. 反过来，假设希尔伯特命题对任意个变量都成立。先证明：由一组型生成的理想，可由其中有限多个型生成。设$I$是$F[x_1, \dots, x_n]$的理想。对次数为$d$的$f$，令$f^h = x_0^d f(x_1/x_0, \dots, x_n/x_0)$，它是$x_0, \dots, x_n$中的一个型。将第一步用于满足$f \in I$的型$f^h$，令$x_0 = 1$，并证明$I$是有限生成的。
3. 证明希尔伯特命题对无穷多个变量的多项式不成立。
:::

::: exercise exr:noeth-noether1921 {level=4 source=noether1921}
诺特以链条件为基础建立了她的理想理论。她对@thm:noeth-lasker-noether的证明经过不可约理想，与本章相同。

1. 证明每一个素理想都是不可约的。
2. 证明$\mathbb{Z}$的不可约理想是$(0)$和$(p^k)$。所以在$\mathbb{Z}$中，它们就是准素理想。
3. 证明在$F[x, y]$中$(x, y)^2 = (x^2, y) \cap (x, y^2)$。所以准素理想不一定是不可约的。
:::

::: exercise exr:noeth-lasker1905 {level=4 source=lasker1905}
拉斯克在多项式环的情形证明了@thm:noeth-lasker-noether的分解，比诺特对任意满足链条件的环的证明早十六年。

1. 证明在$F[x, y]$中$(x^2 y, x y^2) = (x) \cap (y) \cap (x^2, y^2)$，并证明右边的每个理想都是准素理想。
2. 证明右边的任何一个理想都不能被省略。
3. 求$V(x^2 y, x y^2)$在$\mathbb{R}^2$中的零点集。分解中的哪个理想是代数簇看不到的？
:::

::: exercise exr:noeth-compute {level=2 compute=true}
设$I = (x^4, y^3, z^2, x^2 y^2, xyz, x^3 z, x^2 y^2 z)$是$F[x, y, z]$中的理想。

1. 使用`MinimalGenerators`求$I$的极小生成元。它舍去了哪一个生成元？为什么？
2. 使用`StandardMonomials`求$F[x, y, z]/I$的维数。将标准单项式作为立方体绘制，每一层对应$z$的某次幂。
3. 加上生成元 $y z$。还剩下多少个标准单项式？
:::

## 讨论

- 链条件是有限性条件，与环的大小无关。和朋友讨论：为什么有不可数多个元素的$\mathbb{C}[x, y]$满足它，而$\mathbb{F}_2[x_1, x_2, \dots]$不满足。
- 基定理的证明并未说明如何找出生成元。讨论：当没有人能算出某物时，证明它存在的证明有什么价值。
- 迪克森引理是关于向量序列的命题，不涉及环。在数学或计算机科学中，找出其他用良拟序说明某个过程必然终止的情形。
- 准素分解在$\mathbb{Z}$中唯一，在$F[x, y]$中不唯一。向朋友解释分解中哪一部分仍然保留，以及为什么$(x^2, xy)$的零点集看不到理想$(x^2, y)$。
