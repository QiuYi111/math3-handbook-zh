---
title: 练习
---

::: exercise exr:fab-order-36 {level=1}
列出所有36阶的阿贝尔群（同构意义下）。用初等因子和不变因子分别表示每个群。
:::

::: exercise exr:fab-which-iso {level=1}
下列哪些72阶群彼此同构？
$$ \mathbb{Z}/6 \times \mathbb{Z}/12, \qquad \mathbb{Z}/2 \times \mathbb{Z}/36, \qquad \mathbb{Z}/4 \times \mathbb{Z}/18, \qquad \mathbb{Z}/3 \times \mathbb{Z}/24 . $$
:::

::: exercise exr:fab-convert {level=1}
1. 求具有不变因子$2, 6, 60$的群的初等因子。
2. 求初等因子为$2, 4, 3, 9, 5$的群的不变因子。
:::

::: exercise exr:fab-smith-two {level=1}
用行变换和列变换求$A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$的史密斯标准形，并用子式验证。商群$\mathbb{Z}^2 / R(A)$是哪一类群？
:::

::: exercise exr:fab-torsion-examples {level=1}
求每个群的扭子群。

1. $\mathbb{Z} \times \mathbb{Z}/4 \times \mathbb{Z}/6$.
2. $\mathbb{R}^\times$，即非零实数在乘法下构成的群。
3. $\mathbb{C}^\times$，以及其中阶整除4的元素。
:::

::: exercise exr:fab-primitive-root {level=1}
证明$2$是模 11 和模 13 的一个原根，且不是模 7 的原根。求模 17 的一个原根。
:::

::: exercise exr:fab-count {level=1}
1000阶的阿贝尔群有多少个？360阶的呢？对互不相同的素数$p$和$q$，$p^2 q^3$阶的呢？
:::

::: exercise exr:fab-smith-three {level=2}
求下列矩阵的史密斯标准形
$$ A = \begin{pmatrix} 6 & 4 & 2 \\ 4 & 8 & 6 \\ 2 & 6 & 10 \end{pmatrix} , $$
以及群$\mathbb{Z}^3 / R(A)$。验证它的阶是$\det A$。
:::

::: exercise exr:fab-z3-quotient {level=2}
设$L \leq \mathbb{Z}^3$由$(2, 2, 2)$、$(0, 4, 4)$和$(0, 0, 6)$张成。求$\mathbb{Z}^3 / L$的不变因子和初等因子，并找出$\mathbb{Z}^3$中一个向量，使其陪集具有最大的可能阶。
:::

::: exercise exr:fab-units-small {level=2}
写出 $U(15)$、$U(16)$、$U(20)$ 和 $U(24)$ 作为循环群的乘积。其中哪些是同构的？
:::

::: exercise exr:fab-index-triangular {level=2}
设$a, c \geq 1$和$b$为整数，设$L \leq \mathbb{Z}^2$由$(a, 0)$和$(b, c)$张成。不用Smith标准形，直接证明：每个$(x, y) \in \mathbb{Z}^2$都模$L$恰好同余于一个点$(x', y')$，且满足$0 \leq x' < a$和$0 \leq y' < c$。据此推出$[\mathbb{Z}^2 : L] = ac = \det$，正如@prop:fab-index-det所述。
:::

::: exercise exr:fab-q-not-fg {level=2}
证明加法群$\mathbb{Q}$不是有限生成的。提示：有限个分数可以通分到同一分母。
:::

::: exercise exr:fab-q-not-free {level=2}
1. 证明$\mathbb{Q}$中任意两个非零元素都满足一个关系$ma + nb = 0$，其中整数$m, n$不全为$0$。
2. 推出$\mathbb{Q}$是无挠的，但不是自由模。为什么这不与@cor:fab-torsion-free矛盾？
:::

::: exercise exr:fab-exponent-small {level=2}
求$\mathbb{Z}/4 \times \mathbb{Z}/6$、$U(21)$和$S_4$的指数。这三个群中，哪一个存在阶等于指数的元素？
:::

::: exercise exr:fab-smith-compute {level=2 compute=true}
使用软件包`smith`处理矩阵
$$ A = \begin{pmatrix} 4 & 6 & 8 & 2 \\ 2 & 6 & 4 & 8 \\ 6 & 12 & 12 & 10 \end{pmatrix} . $$

1. 求$P$、$D$和$Q$，使$PAQ = D$成立，并手工验证$\det P$和$\det Q$都是$\pm 1$。
2. 用`Structure`读出群$\mathbb{Z}^4 / R(A)$。
3. 利用$A$的行之间的关系，说明$D$对角线上的零。
:::

::: exercise exr:fab-rank-matrices {level=3}
给出@thm:fab-rank-invariant的第二种证明。设$\varphi \colon \mathbb{Z}^m \to \mathbb{Z}^n$是同构。

1. 证明存在整数矩阵$B$（大小为$m \times n$）和$C$（大小为$n \times m$），满足$\varphi(x) = xB$和$\varphi^{-1}(y) = yC$。
2. 证明$BC = I_m$和$CB = I_n$。
3. 把$B$和$C$看作$\mathbb{Q}$上的矩阵，利用A1中矩阵的秩，推出$m = n$。
:::

::: exercise exr:fab-full-rank {level=3}
设$H$是$\mathbb{Z}^n$的一个子群。

1. 证明存在$\mathbb{Z}^n$的一个基$f_1, \dots, f_n$和整数$d_1 \mid \dots \mid d_k$，满足$k \leq n$和$d_i \geq 1$，使得$d_1 f_1, \dots, d_k f_k$是$H$的一个基。
2. 推出$\mathbb{Z}^n / H$有限当且仅当$H$的秩为$n$。
:::

::: exercise exr:fab-subgroups-all-orders {level=3}
设$G$是有限阿贝尔群，且$m$整除$|G|$。证明$G$有一个阶为$m$的子群。用初等因子证明。举例说明，对非阿贝尔群这一点不成立。
:::

::: exercise exr:fab-exponent-element {level=3}
不用结构定理，证明有限阿贝尔群$G$有一个元素的阶等于$G$的指数。

1. 设$g$和$h$的阶分别为$m$和$n$，且$\gcd(m, n) = 1$。证明$g + h$的阶为$mn$。
2. 设$e = p_1^{a_1} \cdots p_k^{a_k}$为指数。证明：对每个$i$，都有某个元素的阶能被$p_i^{a_i}$整除，并找出一个阶恰好为$p_i^{a_i}$的元素。
3. 把这些元素相加。
:::

::: exercise exr:fab-units-two {level=3}
设$k \geq 3$。

1. 证明对每个$j \geq 0$，都有$5^{2^j} \equiv 1 + 2^{j+2} \pmod{2^{j+3}}$。
2. 推出$5$模$2^k$的阶为$2^{k-2}$。
3. 证明$U(2^k)$中恰好有三个阶为 2 的元素，并找出它们。
:::

::: exercise exr:fab-uniqueness-direct {level=3}
设$G$是有限阿贝尔群，$p$是素数。证明$G$的初等因子中，形如$p$的幂的个数为$\log_p |G[p]|$。据此证明$\mathbb{Z}/2 \times \mathbb{Z}/8 \not\cong \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/4$。证明$\mathbb{Z}/2 \times \mathbb{Z}/8$和$\mathbb{Z}/4 \times \mathbb{Z}/4$中被$2$零化的元素个数相同，再找出一个能区分二者的计数。
:::

::: exercise exr:fab-smith-1861 {level=4 source=smith1861}
史密斯研究了整数方程$Ax = b$。设$A$是整数$n \times n$矩阵，且$\det A \neq 0$，又设$b \in \mathbb{Z}^n$是列向量。

1. 用Smith标准形$PAQ = D$证明：$Ax = b$有解$x \in \mathbb{Z}^n$当且仅当对每个$i$，$d_i$整除$Pb$的第$i$个分量。
2. 证明满足$b$且对所有$i$，系统有整数解的$0 \leq b_i < |\det A|$的个数为$|\det A|^{n-1}$。
3. 求$2x + 4y = 6$、$6x + 8y = 10$的整数解，并证明$2x + 4y = 1$、$6x + 8y = 0$没有整数解。
:::

::: exercise exr:fab-basis-theorem {level=4 source=frobeniusstickelberger1879}
不用矩阵，对$|G|$进行归纳，证明有限阿贝尔$p$-群$G$情形下的@cor:fab-elementary的存在性部分。

1. 设$g \in G$的阶最大，为$p^a$。证明只需找到一个子群$K$，满足$\langle g \rangle \cap K = \{0\}$和$\langle g \rangle + K = G$。
2. 假设$G \neq \langle g \rangle$。证明存在$h \notin \langle g \rangle$，满足$ph \in \langle g \rangle$。写出$ph = cg$，利用$p^a$的最大性证明$p \mid c$。
3. 用$h' = h - (c/p) g$替换$h$，使$h'$的阶为$p$，且$h' \notin \langle g \rangle$。对$G / \langle h' \rangle$使用归纳法，其中$g + \langle h' \rangle$的阶仍为$p^a$，再把补子群提升回$G$。
:::
