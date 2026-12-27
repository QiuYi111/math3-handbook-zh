---
title: 练习
---

::: exercise exr:pidm-smith-three {level=1}
用初等变换求$\begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix}$的Smith标准形，并用子式检验。以这个矩阵为关系矩阵的阿贝尔群是什么？
:::

::: exercise exr:pidm-order-72 {level=1}
1. 列出阶为$72$的六个阿贝尔群的不变因子。
2. 其中哪一个同构于$\mathbb{Z}/4 \oplus \mathbb{Z}/18$，哪一个同构于$\mathbb{Z}/6 \oplus \mathbb{Z}/12$？
3. 统计每个群中阶为$2$和阶为$3$的元素个数。
:::

::: exercise exr:pidm-relations-two {level=1}
求具有生成元$e_1, e_2$及关系$2e_1 + 4e_2 = 0$和$6e_1 + 2e_2 = 0$的阿贝尔群。
:::

::: exercise exr:pidm-hermite-two {level=1}
求 $\begin{pmatrix} 3 & 6 & 9 \\ 4 & 5 & 6 \end{pmatrix}$ 的赫尔米特标准形。$(1, 2, 3)$ 是否在由 $\mathbb{Z}^3$ 的行张成的子群中？
:::

::: exercise exr:pidm-cycle-four {level=1}
取循环图$C_4$，其顶点依次为$1, 2, 3, 4$，汇点为$4$。

1. 列出顶点$1, 2, 3$上的八个稳定构型。
2. 在$(0, 1, 1)$、$(1, 0, 0)$和$(0, 1, 0)$上运行@def:pidm-recurrent的检验。
3. 找出四个循环配置。
:::

::: exercise exr:pidm-integer-solutions {level=2}
求$6x + 10y + 15z = 7$的所有整数解。给出$6x + 10y + 15z = 0$的解空间的一组基，并验证它确为基。
:::

::: exercise exr:pidm-square-diagonal {level=2}
设$G$为正方形$1, 2, 3, 4$，画出对角线$13$。

1. 写出拉普拉斯算子 $L$ 和约化拉普拉斯算子 $L_4$。
2. 通过初等变换求出$L_4$的 Smith 标准形，并由此得出$K(G) \cong \mathbb{Z}/8$。
3. 找出稳定的构型，并验证其中$8$个是周期性的。
:::

::: exercise exr:pidm-jordan-four {level=2}
设$A$是一个$4 \times 4$复矩阵，则$xI - A$的 Smith 标准形为$\operatorname{diag}(1, 1, x - 2, (x - 2)(x - 3)^2)$。

1. 求$A$的特征多项式和极小多项式。
2. 求$A$的有理标准形和若尔当标准形。
3. 求$A - 2I$和$A - 3I$的秩。
:::

::: exercise exr:pidm-repeated-root {level=2}
求$a_{n+3} = -a_{n+2} + a_{n+1} + a_n$的通解，以及满足$a_0 = 1$、$a_1 = 0$、$a_2 = 3$的特解。
:::

::: exercise exr:pidm-system-ode {level=2}
设 $A = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$。

1. 求$A$的若尔当标准形。
2. 利用@prop:pidm-exp-jordan说明$x' = Ax$的解中出现哪些函数。
3. 求满足$x(0) = (1, 0)$的解，并加以检验。
:::

::: exercise exr:pidm-compute {level=2 compute=true}
轮图$W_n$是在循环图$C_n$的基础上增加一个顶点，并将该顶点与循环图的全部$n$个顶点相连。

1. 用`examples/A6/pidwork`，或自己编写程序，计算当$n = 3, \dots, 12$时$K(W_n)$的不变因子。
2. 将这些数与斐波那契数$F_n$和卢卡斯数$L_n$（$F_1 = F_2 = 1$，$L_1 = 1$，$L_2 = 3$）比较，并猜测$K(W_n)$在$n$为奇数和偶数时的情况。
:::

::: exercise exr:pidm-lean {level=2 lean=true}
在 Mathlib 中，`ZMod.chineseRemainder`接受一个证明：若$m$与$n$互素，则给出一个环同构`ZMod (m * n) ≃+* ZMod m × ZMod n`。证明$\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$是环同构。

```lean
example : ZMod 6 ≃+* ZMod 2 × ZMod 3 :=
  sorry
```
:::

::: exercise exr:pidm-hermite-count {level=3}
1. 利用@thm:pidm-hermite证明：$\mathbb{Z}^3$的指数为$N$的子群，与满足$\det = N$的$3 \times 3$赫尔米特标准形矩阵一一对应。
2. 证明$\mathbb{Z}^3$有$p^2 + p + 1$个指数为$p$的子群，其中$p$为素数。
3. 列出指数为$2$的七个子群。
:::

::: exercise exr:pidm-local-global {level=3}
设$A$是$m \times n$整数矩阵，$b \in \mathbb{Z}^m$。证明：$Ax = b$在$\mathbb{Z}^n$中有解，当且仅当对每个$N \geq 2$，$Ax \equiv b \pmod N$都有解。给出一个$Ax = b$有有理数解但没有整数解的例子。
:::

::: exercise exr:pidm-critical-tree {level=3}
设$T$是一棵至少有两个顶点的树，$q$是其中一个顶点。设$u \neq q$是叶顶点，其邻点为$w$。

1. 证明一次列变换和一次行变换把$L_q(T)$化为$(1) \oplus L_q(T - u)$。
2. 由此推出$K(T) = 0$，从而$T$恰好有一个循环构型。证明它在每个$v \neq q$上放置$\deg v - 1$个芯片。
:::

::: exercise exr:pidm-recurrence-module {level=3}
设$f = x^d + c_{d-1}x^{d-1} + \dots + c_0$为域$k$上的多项式。

1. 设$u \in S_f$是满足$u_0 = \dots = u_{d-2} = 0$和$u_{d-1} = 1$的解。证明$u, x \cdot u, \dots, x^{d-1} \cdot u$是$S_f$在$k$上的一组基。
2. 由此推出$g \mapsto g \cdot u$给出$k[x]$-模的同构$k[x]/(f) \cong S_f$。
3. 由此推出$S_f$的零化子为$(f)$。
:::

::: exercise exr:pidm-hermite1851 {level=4 source=hermite1851}
埃尔米特于1851年在一篇关于二次型约化的论文中，用幺模行变换把整数矩阵化为三角形式；@def:pidm-hermite-form的形式因他得名。

1. 证明$\mathbb{Z}^n$的指数为$N$的子群个数，等于对所有满足$N = d_1 d_2 \cdots d_n$的正整数$d_i$求和$d_2 d_3^2 \cdots d_n^{n-1}$。
2. 验证当$n = 2$时，这就是$N$的因数之和，如@prop:snf-sublattice-count所示。
3. 证明$\mathbb{Z}^3$有$1 + p + 2p^2 + p^3 + p^4$个指数为$p^2$的子群；当$p = 2$时，这个数为$35$。
:::

::: exercise exr:pidm-sandpile {level=4 source=dhar1990}
设$G$连通，汇点为$q$。设$\beta_v$是从$v$到$q$的边数。

1. 证明每个顶点$v \neq q$各发射一次，会把$c$变为$c - \beta$。由此推出：$c$是循环构型，当且仅当它是$c + \beta$的稳定化。
2. 证明顶点发射不会改变$c$在$\mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$中的陪集。
3. 在$C_4$上取汇点$4$，证明$(1, 0, 1)$是$0$所在陪集中的循环配置，并且$c \mapsto c_1 + 2c_2 + 3c_3 \bmod 4$把四个循环配置映射到$\mathbb{Z}/4$。
4. 阅读@biggs1999中@thm:pidm-recurrent-group的证明，并在$K_3$上使用汇点$3$进行验证。
:::
