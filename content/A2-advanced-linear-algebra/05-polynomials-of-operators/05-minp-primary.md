---
title: 主分解
---

当$m_T$分解为两两互素的因式时，空间分解为对应的不变子空间，每个因式对应一个。所用的工具是贝祖恒等式，其中代入$T$。

::: lemma lem:minp-coprime-kernels (互素因式)
设多项式$p$和$q$互素，且$sp + tq = 1$。则
$$ \ker (pq)(T) = \ker p(T) \oplus \ker q(T), $$
并且在$\ker (pq)(T)$上，算子$(tq)(T)$是沿$\ker q(T)$到$\ker p(T)$的投影。
:::

::: proof
把$T$代入恒等式得$s(T) p(T) + t(T) q(T) = I$。令$E = (tq)(T)$，$E' = (sp)(T)$，则$E + E' = I$。令$W = \ker (pq)(T)$。由@cor:minp-kernel-invariant，$E$和$E'$都把$W$映入$W$。对$w$属于$W$，有$p(T) E w = t(T) (pq)(T) w = 0$，所以$Ew$属于$\ker p(T)$。同理，$E'w$属于$\ker q(T)$。因此$w = Ew + E'w$是一个$\ker p(T)$中向量与一个$\ker q(T)$中向量之和。两个核都包含在$W$中。若$w$同时属于两者，则$w = t(T) q(T) w + s(T) p(T) w = 0$。所以这是直和。最后，在$\ker p(T)$上$E$等于$I$，因为$E' = s(T)p(T)$在那里为$0$；在$\ker q(T)$上$E$等于$0$。所以$E$是沿$\ker q(T)$到$\ker p(T)$的投影。
:::

::: lean lem:minp-coprime-kernels
:::

::: theorem thm:minp-primary-decomposition (主分解) {lean="none: Mathlib has the direct sum of the generalized eigenspaces, but not the primary decomposition for irreducible factors of the minimal polynomial with its projections as polynomials in T"}
设$m_T = p_1^{e_1} \cdots p_k^{e_k}$，其中$p_i$是互异的首一不可约多项式，并设$V_i = \ker p_i(T)^{e_i}$。则：

1. $V = V_1 \oplus \dots \oplus V_k$，且每个$V_i$在$T$下不变；
2. 限制$T|_{V_i}$的最小多项式是$p_i^{e_i}$；
3. 沿其他$V_j$之和到$V_i$的投影$E_i$是$T$的多项式。
:::

::: proof
设$f_i = p_i^{e_i}$和$q_i = m_T / f_i$。没有不可约多项式能整除所有$q_1, \dots, q_k$：只有$p_1, \dots, p_k$能整除$m_T$，且$p_i$不能整除$q_i$。因此，形如$s_1 q_1 + \dots + s_k q_k$的首一多项式中次数最小的是$1$。其证明与@prop:minp-bezout相同，只是把两个多项式换成$k$个。选取$s_i$使$s_1 q_1 + \dots + s_k q_k = 1$成立，并令$E_i = (s_i q_i)(T)$。则：

- $E_1 + \dots + E_k = I$;
- 对$i \neq j$有$E_i E_j = 0$，因为$m_T$整除$q_i q_j$；
- $E_i = E_i (E_1 + \dots + E_k) = E_i^2$，所以每个$E_i$都是投影；
- $f_i(T) E_i = s_i(T)\, m_T(T) = 0$，所以$\operatorname{im} E_i \subseteq V_i$；
- 若$v$属于$V_j$且$i \neq j$，则$E_i v = 0$，因为$f_j$整除$q_i$。

设$v$属于$V_i$。由前两个事实，$v = E_1 v + \dots + E_k v = E_i v$，所以$V_i = \operatorname{im} E_i$。每个$v$都是$E_1 v + \dots + E_k v$，所以这些$V_i$张成$V$。若$v_1 + \dots + v_k = 0$，其中$v_i$都属于$V_i$，则作用$E_j$：除$E_j v_j = v_j$外各项为零，所以$v_j = 0$。由第四章可知这是直和（@thm:inv-direct-sum-many）。由@cor:minp-kernel-invariant，每个$V_i$都不变。这证明了第 1 和第 3 部分。

第二部分中，$f_i$消灭了$T|_{V_i}$，因此$T|_{V_i}$的最小多项式$g$整除$f_i$。然后$g q_i$消灭了$T$：在$V_i$上因为$g$可以做到，而在$V_j$上因为$f_j$整除$q_i$，所以$j \neq i$成立。因此$m_T = f_i q_i$整除$g q_i$，且$f_i$整除$g$。两者都是首一多项式，故$g = f_i$。
:::

空间$V_i$是$T$的主分量。在以$V_1, \dots, V_k$的基构成的基下，$T$的矩阵是分块对角的，每个$V_i$对应一块（第四章，@thm:inv-block-triangular）。对应$V_i$的块的最小多项式是$p_i^{e_i}$。每个特征子空间都包含在一个主分量中：当$p_i = x - \lambda$时，$E_\lambda = \ker(T - \lambda I)$包含在$V_i$中。

::: example ex:minp-primary-2x2 (两条直线)
设$A = \begin{bmatrix} 4 & -2 \\ 1 & 1 \end{bmatrix}$。则$\chi_A = x^2 - 5x + 6 = (x - 2)(x - 3)$，且$m_A = \chi_A$，因为$A$不是标量矩阵。$p_1 = x - 2$与$p_2 = x - 3$的贝祖等式是$(x - 2) - (x - 3) = 1$，所以$q_1 = x - 3$，其中$s_1 = -1$；且$q_2 = x - 2$，其中$s_2 = 1$。投影为
$$ E_1 = 3I - A = \begin{bmatrix} -1 & 2 \\ -1 & 2 \end{bmatrix}, \qquad E_2 = A - 2I = \begin{bmatrix} 2 & -2 \\ 1 & -1 \end{bmatrix}. $$
它们的像是特征直线：$E_1$沿$(1, 1)$方向投影到$A(1, 1) = (2, 2)$，而$E_2$沿$(2, 1)$方向投影到$A(2, 1) = (6, 3)$。这里$E_1 + E_2 = I$且$E_1 E_2 = 0$，我们无需特征向量就求出了它们。
:::

::: example ex:minp-primary-r4 (四维空间中的两个平面)
设$A$作用在$\mathbb{R}^4$上，$m_A = (x^2 + 1)(x - 2)^2$。两个因式的次数都是$2$，该定理把$\mathbb{R}^4$分解为平面$V_1 = \ker(A^2 + I)$和$V_2 = \ker(A - 2I)^2$。在$V_1$上，选取适当基后，$A$的作用是旋转 90 度。在$V_2$上，$2I$按 2 倍加剪切作用。平面$V_1$不含不变直线；平面$V_2$有一条不变直线，但它在$V_2$中没有不变补空间。所以$A$不能再分解（@fig:minp-primary）。程序`examples/A2/minpoly`会为这样的矩阵求出$E_1$和$E_2$，它们写在一个隐藏分块的基中，并检验$E_1 + E_2 = I$、$E_1 E_2 = 0$和$AE_1 = E_1 A$。
:::

::: figure fig:minp-primary {fig=a2-minp-primary width=0.9}
设$\mathbb{R}^4$上的矩阵的主分量有两个，$m_A = (x^2 + 1)(x - 2)^2$，各自在自己的基中画出。左：在$V_1$上，向量$v$、$Av$、$A^2 v = -v$和$A^3 v = -Av$。右：在$V_2$上，向量$w$及其像$Aw = 2w + u$，其中$u$位于$V_2$的唯一特征直线上。
:::

该算法遵循证明过程。它需要$m_A$的因式，但不需要特征向量；在$\mathbb{Q}$上是精确的。

::: algorithm alg:minp-primary-projections (主分解的投影)
1. 输入：$A$以及互素的$f_1, \dots, f_k$，满足$(f_1 \cdots f_k)(A) = 0$
2. 对$i = 1, \dots, k$
3. | 让$q_i$等于$f_j$与$j \neq i$的乘积
4. | 求 $s_i$ 和 $t_i$ 用 $s_i q_i + t_i f_i = 1$，由 @alg:minp-gcd
5. | 集合 $E_i = (s_i q_i)(A)$
6. 返回$E_1, \dots, E_k$
:::

```go file=examples/A2/minpoly/minpoly.go region=projections
es := make([]Matrix, len(fs))
for i, f := range fs {
    q := poly.New(1)
    for j, g := range fs {
        if j != i {
            q = poly.Mul(q, g)
        }
    }
    g, s, _ := poly.ExtGCD(q, f) // s q + t f = 1
    if g.Degree() != 0 {
        return nil, ErrNotCoprime
    }
    es[i] = Eval(poly.Mul(s, q), a) // u_i = s q is 1 mod f_i and 0 mod f_j
}
return es, nil
```

该算法用了$k$对，而不是一个有$k$项的恒等式。每个$u_i = s_i q_i$模$f_i$等于$1$，模每个$f_j$（$j \neq i$）等于$0$。因此$u_1 + \dots + u_k - 1$能被每个$f_j$整除，从而能被它们的乘积整除，而后者消去$A$。故$E_1 + \dots + E_k = I$，与证明中一致。

由于每个$E_i$都是$T$的多项式，每个与$T$可交换的算子都与每个$E_i$可交换，并保持每个主分量不变。这是第六章逐个分量构造若尔当标准型所需要的步骤。

::: check chk:minp-primary
设$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$。求$x - 1$和$x - 2$由贝祖等式给出的主分解中的投影$E_1$和$E_2$，以及它们的像。
:::
