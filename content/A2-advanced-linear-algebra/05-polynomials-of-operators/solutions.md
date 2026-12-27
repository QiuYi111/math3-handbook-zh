---
title: 答案与解法
---

## 自测

::: answer chk:minp-polynomials
$x^4 - 1 = (x - 1)(x^3 + x^2 + x + 1) + 0$，因此算法在一次除法后停止，最大公约数是$x^3 + x^2 + x + 1$。在$\mathbb{F}_2$上，$x^3 + x + 1$在$0$和$1$处取值为$1$。它的次数为$3$且没有根，因此不可约。
:::

::: answer chk:minp-evaluation
$A^2 = \begin{bmatrix} 1 & 3 \\ 0 & 4 \end{bmatrix}$，所以$A^2 - 3A = \begin{bmatrix} -2 & 0 \\ 0 & -2 \end{bmatrix}$。又有$A(A - 3I) = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} -2 & 1 \\ 0 & -1 \end{bmatrix} = \begin{bmatrix} -2 & 0 \\ 0 & -2 \end{bmatrix}$。$A$的特征值$1$和$2$变为$p(1) = p(2) = -2$。
:::

::: answer chk:minp-minimal-polynomial
$P^2 = P$，而$P$不是数量矩阵，所以$m_P = x^2 - x$矩阵$\operatorname{diag}(1, -1, 1)$被$(x - 1)(x + 1)$消去，且不是数量矩阵，因此它的最小多项式是$x^2 - 1$。
:::

::: answer chk:minp-cayley-hamilton
$\chi_A = x^2 - 3x + 1$，所以 $A^2 - 3A + I = 0$ 和 $A(3I - A) = I$。因此 $A^{-1} = 3I - A = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$，且 $AA^{-1} = I$ 得到验证。
:::

::: answer chk:minp-primary
贝祖等式：$(x - 1) - (x - 2) = 1$。对于因子$x - 1$，取$q = x - 2$和$s = -1$：$E_1 = 2I - A = \begin{bmatrix} 1 & -1 \\ 0 & 0 \end{bmatrix}$，其像是$e_1$张成的直线。对于$x - 2$：$E_2 = A - I = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$，其像是$(1, 1)$张成的直线。这些分别是特征值$1$和$2$的特征直线。
:::

::: answer chk:minp-diagonalizable
$\operatorname{diag}(2, 3)$：是的，$m = (x - 2)(x - 3)$。第二个矩阵：否，$m = (x - 2)^2$，因为它不是$2I$。交换：是，$m = x^2 - 1 = (x - 1)(x + 1)$。一个具有$A^3 = A$的矩阵：是，$m$整除$x(x - 1)(x + 1)$，它有互异的实根。
:::

::: answer chk:minp-jordan-chevalley
$S = 3I$和$N = A - 3I = \begin{bmatrix} 2 & 4 \\ -1 & -2 \end{bmatrix}$，结合$N^2 = 0$。矩阵不是$3I$，所以$m_A = (x - 3)^2$和$N \neq 0$。
:::

## 练习题

::: solution exr:minp-divide
1. $x^5 - 3x^3 + x + 2 = (x^3 - 2x)(x^2 - 1) + (2 - x)$.
2. $a = (x + 1) b + (2x^2 + 2x + 2)$，以及$b = \tfrac{1}{2}(x - 1)(2x^2 + 2x + 2)$。所以$\gcd(a, b) = x^2 + x + 1$，以及$x^2 + x + 1 = \tfrac{1}{2} a - \tfrac{1}{2}(x + 1) b$。事实上$a = (x^2 + 1)(x^2 + x + 1)$和$b = (x - 1)(x^2 + x + 1)$。
3. 在$\mathbb{F}_2$上，$x^3 + x + 1 = (x^2 + x)(x + 1) + 1$。余数是$1 + 1 + 1 = 1$在$x = 1$处的值。
:::

::: solution exr:minp-small-matrices
1. $m = x - 3$，和 $\chi = (x - 3)^2$。
2. $m = \chi = (x - 3)^2$.
3. $m = (x - 1)(x - 2)$，和 $\chi = (x - 1)^2 (x - 2)$。
4. $m = x^2$，和 $\chi = x^3$。
5. 全一矩阵$J$具有$J^2 = 3J$，它不是数量矩阵，因此$m = x^2 - 3x = x(x - 3)$，且$\chi = x^2 (x - 3)$。
:::

::: solution exr:minp-inverse
$\chi_A = x^3 - 3x^2 + 3x - 3$。所以$A(A^2 - 3A + 3I) = 3I$，并且
$$ A^{-1} = \tfrac{1}{3}(A^2 - 3A + 3I) = \tfrac{1}{3} \begin{bmatrix} 1 & -2 & 2 \\ 1 & 1 & -1 \\ -1 & 2 & 1 \end{bmatrix}. $$
:::

::: solution exr:minp-irreducible
1. 在$\mathbb{F}_2$上：$x^2 + 1 = (x + 1)^2$不是不可约的。$x^2 + x + 1$和$x^3 + x + 1$没有根，且次数不超过$3$，因此它们是不可约的。$x^4 + 1 = (x + 1)^4$，因为在特征$2$下平方运算是可加的。
2. 次数为$2$的实多项式如果能分解因式，就有一个次数为$1$的因式，从而有一个实根。次数为$m \geq 3$的实多项式$p$有一个复根$z$。如果$z$是实数，$x - z$就是$p$的一个实因式。如果不是，$\bar{z}$也是一个根，于是$(x - z)(x - \bar{z}) = x^2 - 2 \operatorname{Re}(z) x + |z|^2$是次数为$2 < m$的实因式。
:::

::: solution exr:minp-special
1. $P^2 - P = 0$，所以 $m_P \mid x(x - 1)$。如果 $m_P = x$，则 $P = 0$，并且如果 $m_P = x - 1$，则 $P = I$。所以 $m_P = x^2 - x$。
2. 由凯莱-哈密顿定理，$m_N = x^j$，其中$j \leq n$。因为$N^{n-1} \neq 0$，所以$j = n$。
3. 前$n - 1$列$C$给出$Ce_k = e_{k+1}$，用于$k < n$，因此$C^k e_1 = e_{k+1}$。向量$e_1, Ce_1, \dots, C^{n-1} e_1$线性无关，因此$\deg m_{C, e_1} = n$。并且$C^n e_1 = Ce_n = -a_0 e_1 - \dots - a_{n-1} e_n$，因此$p(C) e_1 = 0$且$m_{C, e_1} = p$。现在$p = m_{C, e_1}$整除$m_C$，而后者整除$\chi_C$，其次数为$n$。三者的次数均为$n$，且首项系数均为1，因此它们相等。
:::

::: solution exr:minp-power
$m_A = (x - 2)^2$。多项式$x^{100}$除以它的余数是$r = \alpha + \beta x$，其中$r(2) = 2^{100}$，$r'(2) = 100 \cdot 2^{99}$。所以$r = 100 \cdot 2^{99} x - 99 \cdot 2^{100}$，且$A^{100} = \begin{bmatrix} 2^{100} & 100 \cdot 2^{99} \\ 0 & 2^{100} \end{bmatrix}$。

$m_B = \chi_B = x^2 - 3x + 2 = (x - 1)(x - 2)$。余式满足$r(1) = 1$和$r(2) = 2^{100}$，所以$r = (2^{100} - 1) x - (2^{100} - 2)$，并且$B^{100} = (2^{100} - 1) B - (2^{100} - 2) I = \begin{bmatrix} 2 - 2^{100} & 2^{100} - 1 \\ 2 - 2^{101} & 2^{101} - 1 \end{bmatrix}$。
:::

::: solution exr:minp-invertible
将$m_T = x g(x) + c$写成$c = m_T(0)$的形式。若$c \neq 0$，则$T g(T) = -cI$，所以$T^{-1} = -\tfrac{1}{c} g(T)$，这是一个次数为$\deg m_T - 1$的多项式。若$c = 0$，则$m_T = xg$，其中$g(T) \neq 0$；取$v$，其中$g(T) v \neq 0$。于是$T(g(T) v) = 0$，所以$T$的核非零。与$T$可交换的算子与$T$中的每个多项式都可交换，因而与$T^{-1}$可交换。
:::

::: solution exr:minp-same-factors
1. $p(S^{-1} A S) = S^{-1} p(A) S$等于$0$当且仅当$p(A) = 0$。
2. 设$N_1$的唯一非零元素为$(N_1)_{12} = (N_1)_{34} = 1$，设$N_2$的唯一非零元素为$(N_2)_{12} = 1$。两者平方得$0$，且均不是$0$，因此两者均有$m = x^2$和$\chi = x^4$。它们的秩分别为$2$和$1$，所以二者不相似。
3. 设$W$由某个$v \neq 0$的 Krylov 序列张成。由@exr:minp-special的第 3 部分，在基$v, Tv, \dots$下，限制$T|_W$具有伴随矩阵，因此$\chi_{T|_W} = m_{T, v}$。由第 4 章，$\chi_T = \chi_{T|_W} \chi_{T/W}$。$p$的不可约因子$\chi_T$整除$m_{T,v}$，后者整除$m_T$，或者它整除$\chi_{T/W}$。于是对维数归纳，$p$整除$m_{T/W}$，后者整除$m_T$，因为$m_T$消去$T/W$.
:::

::: solution exr:minp-krylov-compute
1. $m_A = (x - 2)^3 = x^3 - 6x^2 + 12x - 8$，和 $\chi_A = (x - 2)^4$。
2. $m_{A, e_1} = (x - 2)^3$、$m_{A, e_3} = x - 2$和$m_{A, e_4} = x - 2$，因为$e_3$和$e_4$是特征向量。最小公倍数是$(x - 2)^3$。
3. 否：$\gcd(m_A, m_A') = (x - 2)^2 \neq 1$，所以$m_A$有重根。
:::

::: solution exr:minp-lean
Mathlib 将$\chi_M$写作`M.charpoly`，而`Matrix.charpoly_fin_two`将其改写为$x^2 - (\operatorname{tr} M) x + \det M$。用它改写凯利-哈密顿定理，并在$A$处求多项式的值。

```lean
open Matrix Polynomial

example (A : Matrix (Fin 2) (Fin 2) ℚ) :
    A ^ 2 - A.trace • A + A.det • (1 : Matrix (Fin 2) (Fin 2) ℚ) = 0 := by
  have h := aeval_self_charpoly A
  rw [charpoly_fin_two] at h
  simpa [Algebra.smul_def, trace_fin_two, sub_eq_add_neg, add_assoc] using h
```

对于开篇的矩阵，`aeval_self_charpoly !![(1 : ℚ), 2; 3, 4]`是类型为`aeval A A.charpoly = 0`的项。
:::

::: solution exr:minp-derivative
1. $D$把次数降低一，所以$D^{n+1} = 0$，$D^n x^n = n! \neq 0$：$m_D = x^{n+1}$。平移$S p(x) = p(x + 1)$满足$(S - I) p = p(x + 1) - p(x)$，它也把次数降低一。所以$m_S = (x - 1)^{n+1}$。
2. $D^p x^k = k(k - 1) \cdots (k - p + 1) x^{k - p}$，且$p$个连续整数的乘积能被$p$整除。所以在$\mathbb{F}_p$上$D^p = 0$。并且$D^{p-1} x^{p-1} = (p - 1)! \neq 0$在$\mathbb{F}_p$中。所以$m_D = x^p$。
:::

::: hint exr:minp-primary-proof
像@lem:minp-coprime-kernels中那样使用$sf + tg = 1$。对于$\ker f(T) = \operatorname{im} g(T)$：若$v = g(T) w$，则$f(T) v = m_T(T) w = 0$；若$f(T) v = 0$，则$v = g(T) t(T) v$。对于最小多项式，按@thm:minp-primary-decomposition证明中第2部分的思路论证。
:::

::: hint exr:minp-block-lcm
$p(A)$是块对角矩阵，其块为$p(B)$和$p(C)$，因此$p(A) = 0$当且仅当$m_B$和$m_C$整除$p$。在三角情形下，$m_B(A) m_C(A)$是一个上左块为零的矩阵与一个下右块为零的矩阵的乘积，这两个矩阵均为块三角矩阵。以例子来看，取$B = C = [0]$和$X = [1]$：$m_B = m_C = x$，但$m_A = x^2$。
:::

::: hint exr:minp-roots-of-unity
1. $m_A$除$x^k - 1$，以及$\gcd(x^k - 1, k x^{k-1}) = 1$除以$\mathbb{C}$。2. 旋转角度为$120^\circ$。3. 在$\mathbb{F}_3$上，$x^3 - 1 = (x - 1)^3$；取$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，带有$A^3 = \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix} = I$。
:::

::: hint exr:minp-field-extension
兰兰在$I, A, A^2, \dots$上使用克雷洛夫算法进行行化简，第一个依赖关系及其系数无论将条目视为有理数还是复数均不变。当域扩大时，秩不会改变。
:::

::: hint exr:minp-semisimple-real
1. 次数为$2$的实不可约因子有两个不同的共轭根，不同的实不可约因子没有公共的复根。2. 若$m_T$不可约，则每个非零的$v$与$Tv, T^2 v, \dots$张成一个子空间，在这个子空间上$m_{T, v} = m_T$。用这样的子空间构造补空间。对于一般情形，在每个主分量上应用这一结论。
:::

::: hint exr:minp-ch-ring
$B(x) = \operatorname{adj}(xI - A)$的系数属于$R$，且$M \operatorname{adj} M = \det(M) I$在每一个交换环上成立，因为两边都是矩阵元素的相同多项式。级数求和则完全对应。兰兰指出该定理适用于任何交换环上的矩阵[@lang2002]。
:::

::: hint exr:minp-nilpotent-count
1. 一个$2 \times 2$矩阵是幂零的，当且仅当$\operatorname{tr} A = \det A = 0$，根据凯利-哈密顿定理。由$A = \begin{bmatrix} a & b \\ c & -a \end{bmatrix}$可知，该条件为$bc = -a^2$。对于$a = 0$，共有$2q - 1$组$(b, c)$；对每一个$q - 1$个值$a \neq 0$，$b$可以是$q - 1$个值中的任意一个，而$c$是固定的。总数为$2q - 1 + (q - 1)^2 = q^2$。在$\mathbb{F}_2$上，这些是$0$、$E_{12}$、$E_{21}$和$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$。2. 所有矩阵的总数为$q^{n^2}$。
:::
