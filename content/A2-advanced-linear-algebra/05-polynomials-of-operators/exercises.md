---
title: 练习
---

::: exercise exr:minp-divide {level=1}
1. 在$\mathbb{Q}$上将$x^5 - 3x^3 + x + 2$除以$x^2 - 1$。
2. 在$\mathbb{Q}$上用欧几里得算法求$\gcd(x^4 + x^3 + 2x^2 + x + 1, \; x^3 - 1)$，并求多项式$s$和$t$，使$s a + t b = \gcd(a, b)$。
3. 在$\mathbb{F}_2$上将$x^3 + x + 1$除以$x + 1$。
:::

::: exercise exr:minp-small-matrices {level=1}
求每个矩阵的最小多项式，并与特征多项式进行比较。
$$ \begin{bmatrix} 3 & 0 \\ 0 & 3 \end{bmatrix}, \quad \begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}, \quad \begin{bmatrix} 1 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}. $$
:::

::: exercise exr:minp-inverse {level=1}
设 $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$。求 $\chi_A$，并利用凯利-哈密顿定理将 $A^{-1}$表示为 $A$的多项式。以此方法计算 $A^{-1}$，并验证结果。
:::

::: exercise exr:minp-irreducible {level=1}
1. $x^2 + 1$、$x^2 + x + 1$、$x^3 + x + 1$和$x^4 + 1$中哪些在$\mathbb{F}_2$上不可约？
2. 证明：每个次数为$2$且无实根的实系数多项式在$\mathbb{R}$上不可约，而每个次数至少为$3$的实系数多项式都不可约（原文"is not"，应为“都可约”）。利用复数根成共轭对出现的性质。
:::

::: exercise exr:minp-special {level=2}
1. 设$P$是一个投影，满足$P \neq 0$和$P \neq I$。证明$m_P = x^2 - x$。
2. 设$N$在维数为$n$的空间上是幂零的，且满足$N^{n-1} \neq 0$。证明$m_N = x^n$。
3. 设$C$是首一多项式$p = x^n + a_{n-1} x^{n-1} + \dots + a_0$的伴随矩阵：一个$n \times n$矩阵，主对角线正下方的元素为1，最后一列为$(-a_0, -a_1, \dots, -a_{n-1})$，其余元素为0。证明$C^k e_1 = e_{k+1}$对$k < n$成立，且$m_{C, e_1} = p$。由此得出$m_C = \chi_C = p$。
:::

::: exercise exr:minp-power {level=2}
设$A = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$和$B = \begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$。用$x^{100}$除以最小多项式，求出$A^{100}$和$B^{100}$。
:::

::: exercise exr:minp-invertible {level=2}
证明$T$可逆当且仅当$m_T$的常数项不是$0$，且此时$T^{-1}$是$T$的次数小于$\deg m_T$的多项式。证明与$T$可交换的算子也与$T^{-1}$可交换。
:::

::: exercise exr:minp-same-factors {level=2}
1. 证明相似矩阵有相同的最小多项式。
2. 求两个$4 \times 4$幂零矩阵，它们的最小多项式都是$x^2$，特征多项式都是$x^4$，但不相似。
3. 证明$\chi_T$的每个不可约因式都整除$m_T$。当$F = \mathbb{C}$时，这可由根得出。一般情况下，对$\dim V$作归纳：取由一个Krylov序列张成的不变子空间$W$，并对第四章的块三角形式使用@exr:minp-special的第3部分。
:::

::: exercise exr:minp-krylov-compute {level=2 compute=true}
设 $A = \begin{bmatrix} 1 & 1 & 0 & 0 \\ -1 & 3 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 1 & 0 & 0 & 2 \end{bmatrix}$。

1. 使用@alg:minp-krylov，或使用`MinPoly`对`examples/A2/minpoly`的作用，求$m_A$。将其与`CharPoly`比较。
2. 求$m_{A, v}$对$v = e_1$、$e_3$和$e_4$的值，并验证它们的最小公倍数为$m_A$。
3. $A$是否可对角化？使用@prop:minp-squarefree。
:::

::: exercise exr:minp-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，交换环上的方阵$M$的凯莱-哈密顿定理是`Matrix.aeval_self_charpoly M`，它表示`aeval M M.charpoly = 0`。用它证明：每个在$\mathbb{Q}$上的$2 \times 2$矩阵$A$都满足$A^2 - (\operatorname{tr} A) A + (\det A) I = 0$。引理`Matrix.charpoly_fin_two`给出$2 \times 2$矩阵的特征多项式。
:::

::: lean exr:minp-lean
:::

::: exercise exr:minp-derivative {level=2}
1. 求$D$在$\mathcal{P}_n$上关于$\mathbb{R}$的最小多项式，以及映射$p(x) \mapsto p(x + 1)$在$\mathcal{P}_n$上的最小多项式。
2. 在$\mathbb{F}_p$上，当$n \geq p$时，求$D$在$\mathcal{P}_n$上的最小多项式。注意$D x^p = 0$。
:::

::: exercise exr:minp-primary-proof {level=3}
设$T$作用在$V$上，$m_T = fg$，其中$f$和$g$互素且为首一多项式。不用@thm:minp-primary-decomposition，证明以下结论：$V = \ker f(T) \oplus \ker g(T)$、$\ker f(T) = \operatorname{im} g(T)$，以及$T$在$\ker f(T)$上的最小多项式是$f$。
:::

::: exercise exr:minp-block-lcm {level=3}
设$A = \begin{bmatrix} B & 0 \\ 0 & C \end{bmatrix}$，其中方块$B$和$C$都是方阵。证明$m_A$是$m_B$和$m_C$的最小公倍数。对块三角矩阵$A = \begin{bmatrix} B & X \\ 0 & C \end{bmatrix}$，证明$m_A$整除$m_B m_C$，并举一个它不是最小公倍数的例子。
:::

::: exercise exr:minp-roots-of-unity {level=3}
1. 设$A$是一个复矩阵，且对某个$k \geq 1$有$A^k = I$。证明$A$可对角化，其特征值为$k$次单位根。
2. 求一个实$2 \times 2$矩阵，满足$A^3 = I$，但在$\mathbb{R}$上不可对角化。
3. 求$\mathbb{F}_3$上的一个矩阵，满足$A^3 = I$，但在任何包含$\mathbb{F}_3$的域上都不可对角化。
:::

::: exercise exr:minp-field-extension {level=3}
设$A$是有理元素矩阵。证明它在$\mathbb{Q}$上的最小多项式与其在$\mathbb{C}$上的最小多项式相同。利用Krylov序列，或利用$m_A$的系数所满足的线性方程组。
:::

::: exercise exr:minp-semisimple-real {level=3}
1. 证明：实方阵是半单的，当且仅当它在$\mathbb{C}$上可对角化。
2. 证明：$\mathbb{R}$上的半单算子对每个不变子空间都有不变补空间。先考虑$m_T$不可约的情形。
:::

::: exercise exr:minp-ch-ring {level=4 source=lang2002}
设$R$是交换环，$A$是$R$上的$n \times n$矩阵。证明$\chi_A(A) = 0$，其中$\chi_A = \det(xI - A)$在$R[x]$中计算。验证@thm:minp-cayley-hamilton的证明只用到交换环的法则，并将其用于整数矩阵和多项式矩阵。
:::

::: exercise exr:minp-nilpotent-count {level=4 source=fine1958}
设$q$为素数，$\mathbb{F}_q$是含$q$个元素的域。Fine和Herstein证明了$\mathbb{F}_q$上的$n \times n$幂零矩阵共有$q^{n^2 - n}$个。

1. 通过列出$\mathbb{F}_2$上的$2 \times 2$幂零矩阵，验证$n = 2$时的公式；并通过计数迹和行列式均为$0$的矩阵，验证$n = 2$时对任意$q$的公式。
2. 解释为什么在$\mathbb{F}_q$上随机取一个$n \times n$矩阵，它是幂零矩阵的概率为$q^{-n}$。一个程序在不到一秒内检查了$\mathbb{F}_2$上$n = 3$的情形，找到了$64$个这样的矩阵。
:::
