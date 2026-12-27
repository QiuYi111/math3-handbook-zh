---
title: 练习
---

::: exercise exr:rcf-companion {level=1}
写出每个多项式的伴随矩阵，并验证其特征多项式是：$x^2 - 3x + 2$，$x^3 + 1$和$(x - 1)^3$。
:::

::: exercise exr:rcf-three-by-three {level=1}
求每个矩阵在$\mathbb{Q}$上的不变因子及其有理标准形。
$$ \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \quad \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}. $$
:::

::: exercise exr:rcf-cyclic-vector {level=1}
设$A$是@exr:rcf-three-by-three的第三个矩阵。证明$e_1$不是$A$的循环向量，而$v = (0, 1, 1)$是。求$S$与$S^{-1} A S = C(\chi_A)$。
:::

::: exercise exr:rcf-smith-forms {level=2}
求每个矩阵在$\mathbb{Q}[x]$上的史密斯形式，方法为@alg:rcf-smith，以及通过各阶子式之最大公因数。
$$ \begin{bmatrix} x & x^2 \\ x^3 & x^5 \end{bmatrix}, \qquad \begin{bmatrix} x & 1 & 0 \\ 0 & x & 1 \\ 1 & 0 & x \end{bmatrix}. $$
:::

::: exercise exr:rcf-similar-pairs {level=2}
哪些矩阵在$\mathbb{Q}$上是相似的？
$$ A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \quad B = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad C = \begin{bmatrix} 2 & 1 \\ -1 & 0 \end{bmatrix}, \quad D = \begin{bmatrix} 0 & -1 \\ 1 & 2 \end{bmatrix}. $$
:::

::: exercise exr:rcf-dictionary {level=2}
说每个关于作用在$V$上的算子$T$的陈述，用模块$V_T$的语言表达。

1. $T$有一个属于特征值$\lambda$的特征向量。
2. $V = W_1 \oplus W_2$，在$W_1$和$W_2$对$T$不变的情况下。
3. $T$是幂零的。
4. 算子$S$在$V$上与$T$对易。
:::

::: exercise exr:rcf-min-char {level=2}
$\mathbb{Q}$上的一个矩阵$A$的不变因子为$x + 1$、$(x + 1)(x - 2)$和$(x + 1)(x - 2)^2$。求它的大小、$\chi_A$、$m_A$、初等因子和若尔当标准形。
:::

::: exercise exr:rcf-count-classes {level=2}
1. 在$\mathbb{Q}$上，有多少个$4 \times 4$矩阵（按相似分类）具有特征多项式$\chi = (x^2 + 1)^2$？给出每一类的有理标准形。
2. 对$\chi = x^2 (x - 1)^2$做同样的事。
:::

::: exercise exr:rcf-compute-similar {level=2 compute=true}
设
$$ A = \begin{bmatrix} 0 & -1 & 1 & 1 \\ 0 & 1 & 0 & 0 \\ 0 & -1 & 1 & -1 \\ 1 & 1 & -1 & 0 \end{bmatrix}, \quad B = \begin{bmatrix} -4 & -7 & -5 & 3 \\ 0 & 1 & 0 & 0 \\ 2 & 3 & 3 & -1 \\ -1 & -1 & -1 & 2 \end{bmatrix}, \quad C = \begin{bmatrix} 3 & -2 & -1 & 0 \\ 7 & -4 & 6 & -8 \\ -4 & 2 & -9 & 10 \\ -6 & 3 & -10 & 12 \end{bmatrix}. $$

1. 求每个矩阵的$\chi$，其中`CharPoly`由`examples/A2/minpoly`给出。
2. 用`examples/A2/smith`中的`InvariantFactors`求每个矩阵的不变因子，并判断哪些矩阵对在$\mathbb{Q}$上以`Similar`为基底相似。
3. 为何三者在$\mathbb{Q}$上均无若尔当标准型？哪些在$\mathbb{R}$上相似？
:::

::: exercise exr:rcf-lean {level=2 lean=true}
在 Lean 中用 Mathlib 证明：对于`a₀ a₁ : ℚ`，矩阵`!![0, -a₀; 1, -a₁]`具有特征多项式`charpoly = X ^ 2 + C a₁ * X + C a₀`，即$x^2 + a_1 x + a_0$的伴随矩阵的特征多项式。使用$2 \times 2$矩阵的特征多项式的公式。
:::

::: lean exr:rcf-lean
:::

::: exercise exr:rcf-transpose {level=3}
证明每一个方阵$A$在域上与其转置$A^{\mathsf T}$相似。
:::

::: exercise exr:rcf-f2-classes {level=3}
证明在$\mathbb{F}_2$上恰好有$14$个相似类的$3 \times 3$矩阵。
:::

::: exercise exr:rcf-commutant {level=3}
设$T$是循环算子。证明：任何满足$ST = TS$的算子$S$都是$T$的多项式。找出一个不是循环的算子$T$，使这一结论不成立。
:::

::: exercise exr:rcf-max-vector {level=3}
不用 Smith 标准形，证明每个$T$都有向量$v$满足$m_{T,v} = m_T$。由此直接推出@cor:rcf-cyclic-test：若$m_T = \chi_T$，则$T$是循环的。
:::

::: exercise exr:rcf-cancellation {level=3}
设$A$、$B$和$C$为方阵，其中$A$与$B$尺寸相同。若$A \oplus C \sim B \oplus C$，则$A \sim B$。
:::

::: exercise exr:rcf-frobenius {level=4 source=frobenius1879}
弗罗贝尼乌斯证明了：由$xI - A \approx xI - B$可得出$A \sim B$，只用矩阵代数，不用模。假设$P(x)(xI - A) = (xI - B)Q(x)$，其中$P$和$Q$在$F[x]$上可逆。分别从左边和右边用次数为$1$的首一矩阵$P(x) = (xI - B)P_1(x) + S$和$Q(x) = Q_1(x)(xI - A) + R$去除，使余式$S$和$R$为常数。证明$S = R$和$BS = SA$。然后证明$S$可逆，因此$B = SAS^{-1}$。
:::

::: exercise exr:rcf-smith-integers {level=4 source=smith1861}
@thm:rcf-smith-form的算法在$\mathbb{Z}$上也适用，只需把多项式除法换成整数带余除法。

1. 求 $M = \begin{bmatrix} 2 & 4 \\ 6 & 8 \end{bmatrix}$在 $\mathbb{Z}$上的史密斯形式，并通过子式的最大公因数验证之。
2. 证明群$\mathbb{Z}^2 / M\mathbb{Z}^2$与群$\mathbb{Z}/2 \oplus \mathbb{Z}/4$同构，并且它有$|\det M|$个元素。
:::
