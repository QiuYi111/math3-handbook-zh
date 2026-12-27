---
title: 练习
---

::: exercise exr:rng-z18 {level=1}
在环 $\mathbb{Z}/18$中：

1. 列出各单位及其倒数；
2. 列出零因子，并为每个零因子给出一个非零的$b$，使得$ab = 0$；
3. 列出幂零元素和幂等元素。
:::

::: exercise exr:rng-subring-sets {level=1}
哪些集合是子环？为每个答案给出理由。

1. $\{a + b\sqrt{2} : a, b \in \mathbb{Q}\}$在$\mathbb{R}$中。
2. 有理数$a/b$，其中$b$为奇数，作为$\mathbb{Q}$的子环。
3. 多项式$f$，满足$f(0) = 0$，作为$\mathbb{R}[x]$的子环。
4. 多项式$f$，满足$f'(0) = 0$，作为$\mathbb{R}[x]$的子环。
5. 矩阵$\begin{bmatrix} a & 2b \\ 2c & d \end{bmatrix}$，其中$a, b, c, d \in \mathbb{Z}$，作为$M_2(\mathbb{Z})$的子环。
:::

::: exercise exr:rng-kernel-product {level=1}
让$\varphi : \mathbb{Z} \to \mathbb{Z}/6 \times \mathbb{Z}/4$将$a$映射到$(a \bmod 6, a \bmod 4)$。证明$\varphi$是一个环同态，并求其核。它的像有多少个元素？$\varphi$是满射吗？
:::

::: exercise exr:rng-square-of-sum {level=1}
在$M_2(\mathbb{Z})$中找出两个矩阵$A$和$B$，使得$(A + B)^2 \neq A^2 + 2AB + B^2$。证明在任意环中，$(a + b)^2 = a^2 + 2ab + b^2$当且仅当$ab = ba$。
:::

::: exercise exr:rng-nilpotents-zn {level=2}
设$n \geq 2$，并将$n = p_1^{e_1} \cdots p_r^{e_r}$写成不同素数$p_i$的幂的乘积。

1. 证明$a$在$\mathbb{Z}/n$中是幂零元，当且仅当$p_1 p_2 \cdots p_r$整除$a$。
2. 推导出$\mathbb{Z}/n$含有$n/(p_1 \cdots p_r)$个幂零元素。用@fig:rng-nilpotent验证此结论。
3. 证明一个幂零矩阵$a$满足$a^e = 0$，其中$e$是$e_1, \dots, e_r$中的最大值，并且$e \leq n$。
:::

::: exercise exr:rng-complement-idempotent {level=2}
设$e$是环$R$中的幂等元素。

1. 证明$1 - e$是幂等的，并且证明$e(1 - e) = (1 - e)e = 0$。
2. 把$\mathbb{Z}/12$、$\mathbb{Z}/36$、$\mathbb{Z}/72$中的幂等元按@fig:rng-nilpotent的方式配成$e$和$1 - e$。
3. 设$R$是可交换的。证明$a \mapsto (ae, a(1 - e))$是单射$R \to Re \times R(1 - e)$，且保持加法和乘法。这里$Re = \{ae : a \in R\}$是以$e$为单位元的环。
:::

::: exercise exr:rng-gaussian-units {level=2}
对于$\mathbb{Z}[i]$中的$z = a + bi$，令$N(z) = a^2 + b^2 = z\bar z$。

1. 证明 $N(zw) = N(z)N(w)$。
2. 证明$z$是$\mathbb{Z}[i]$的单位，当且仅当$N(z) = 1$。
3. 推导出$\mathbb{Z}[i]^{\times} = \{1, -1, i, -i\}$，并证明该群是阶为$4$的循环群。
:::

::: exercise exr:rng-finite-domain {level=2}
设$R$是一个有限交换环，满足$1 \neq 0$，且没有零因子。证明$R$是一个域。（提示：对$a \neq 0$，映射$x \mapsto ax$从$R$到$R$是单射。）举一个例子说明“有限”这一条件是必要的。
:::

::: exercise exr:rng-ideals-zn {level=2}
设$n \geq 1$，设$\pi : \mathbb{Z} \to \mathbb{Z}/n$为约化映射。

1. 设$I$是$\mathbb{Z}/n$的理想。证明$J = \{a \in \mathbb{Z} : \pi(a) \in I\}$是$\mathbb{Z}$的理想且包含$n\mathbb{Z}$。
2. 推导出：对$n$的正因数$d$，有$I = (d)$，并且$d$是唯一的。
3. 列出 $\mathbb{Z}/30$ 的理想，并按 @fig:rng-ideal-lattice 的方式画出它们。
:::

::: exercise exr:rng-nilpotent-unit {level=3}
设$a$是环$R$中的幂零元。

1. 证明$1 + a$和$1 - a$都是单位。（提示：考虑等比级数。）
2. 设$R$是可交换的，且$u$是单位。证明$u + a$是单位。
3. 利用第1部分，求$1 + 6$在$\mathbb{Z}/72$中的逆，以及$I_3 + N$在$M_3(\mathbb{R})$中的逆，其中$N$除在$(1, 2)$和$(2, 3)$位置为$1$外，其余位置均为$0$。
4. 以$M_2(\mathbb{R})$中的例子说明第2部分在没有交换性时失效。
:::

::: exercise exr:rng-matrix-ideals {level=3}
证明@prop:rng-matrix-ideals对每一个$n \geq 1$成立。然后说明，对于交换环$R$，环$M_n(R)$的双边理想是形如$M_n(I)$的矩阵集合，其元素属于$R$的一个理想$I$。$M_2(\mathbb{Z})$的双边理想是什么？
:::

::: exercise exr:rng-boolean {level=3}
环$R$称为布尔环，如果对$R$中的每个$a$都有$a^2 = a$，例如一个集合的子集构成的环。

1. 证明在布尔环中对每个$a$都有$a + a = 0$。（提示：展开$(a + a)^2$。）
2. 证明布尔环是可交换的。（提示：展开$(a + b)^2$。）
3. 证明没有零因子的布尔环是$\mathbb{Z}/2$。
:::

::: exercise exr:rng-gaussian-to-z5 {level=3}
设 $m \geq 2$。

1. 证明环同态$\varphi : \mathbb{Z}[i] \to \mathbb{Z}/m$被$x = \varphi(i)$所决定，并证明$x^2 = -1$在$\mathbb{Z}/m$中成立。
2. 反过来，设$x^2 = -1$在$\mathbb{Z}/m$中。证明$a + bi \mapsto a + bx \bmod m$是一个环同态。
3. 求所有环同态 $\mathbb{Z}[i] \to \mathbb{Z}/5$，$\mathbb{Z}[i] \to \mathbb{Z}/3$ 和 $\mathbb{Z}[i] \to \mathbb{Z}/13$。
:::

::: exercise exr:rng-quaternions-division {level=3}
对于四元数$p$和$q$，证明$\overline{pq} = \bar q \bar p$和$q\bar q = \bar q q = N(q)$，其中$N(q) = a^2 + b^2 + c^2 + d^2$对$q = a + bi + cj + dk$。推导出$N(pq) = N(p)N(q)$，并由此说明$\mathbb{H}$是除环。求$1 + i + j + k$的逆。
:::

::: exercise exr:rng-hamilton {level=4 source=hamilton1844}
哈密顿为$i$、$j$和$k$写下的乘法规则是$i^2 = j^2 = k^2 = ijk = -1$。

1. 假设四元数的乘法满足结合律，并且$\pm 1$与$i$、$j$和$k$都可交换。由这四个方程推出$ij = k$、$jk = i$、$ki = j$和$ji = -k$、$kj = -i$、$ik = -j$。
2. 证明 $(bi + cj + dk)^2 = -(b^2 + c^2 + d^2)$。推导出多项式 $x^2 + 1$ 在 $\mathbb{H}$ 中有无穷多个根。为何这在域中不可能发生？
3. 使用$N(pq) = N(p)N(q)$证明两个四个整数平方和的乘积仍是四个整数平方和。
4. 哈密顿最初尝试对三元组$a + bi + cj$进行乘法运算。证明不存在$\mathbb{R}^3$上的乘法，使它成为除环，且以$\mathbb{R}$为中心的子环，并满足$i^2 = -1$。（提示：对于$ij = x + yi + zj$，在左边乘以$i$，并比较系数。）
:::

::: exercise exr:rng-wedderburn {level=4 source=witt1931}
韦德伯恩定理指出，有限除环$D$是交换的。威特的证明使用了A3的类方程（@thm:act-class-equation）。设$Z$为$D$的中心。

1. 证明$Z$是一个域，有$q$个元素，其中$q \geq 2$。证明$D$是$Z$上的向量空间，因此$|D| = q^n$，其中$n \geq 1$。
2. 对于$D$中的$a$，证明$C(a) = \{x \in D : xa = ax\}$是一个除环，包含$Z$，有$q^d$个元素，其中$d$整除$n$。
3. 把群$D^{\times}$的类方程写成$q^n - 1 = (q - 1) + \sum_a (q^n - 1)/(q^{d_a} - 1)$，其中对含有多于一个元素的类的代表元求和，且$d_a < n$。
4. 设$\zeta$是$\mathbb{C}^{\times}$中阶恰好为$n$的复数，并令$\Phi_n(x) = \prod (x - \zeta)$。承认$\Phi_n$的系数是整数，并且$x^n - 1 = \prod_{e \mid n} \Phi_e(x)$。证明整数$\Phi_n(q)$整除$q - 1$。
5. 证明当$n \geq 2$时，$|\Phi_n(q)| > q - 1$，并由此得出$n = 1$和$D = Z$。
:::

::: exercise exr:rng-classify-compute {level=2 compute=true}
使用`zn`包中的@alg:rng-classify。

1. 对于每个$n \leq 100$，计算$\mathbb{Z}/n$中单位、零因子、幂零元和幂等元的个数。将结果与@prop:rng-zn-unit-or-zero-divisor、@exr:rng-nilpotents-zn以及以下规则核对：当$n$有$r$个不同素因子时，$\mathbb{Z}/n$有$2^r$个幂等元。
2. 哪些$n \leq 100$产生最多的幂零元，哪些产生最多的幂等元？
3. 对于哪些$n \leq 100$，零因子的个数多于单位的个数？描述这些$n$，并证明你的描述。
:::

## 谈谈它

- 整数构成一个单位很少且没有零因子的环，而$\mathbb{Z}/12$则具有许多单位和零因子。与朋友讨论为何模$n$的约化会使得零因子出现，以及为何素数$n$不会产生零因子。
- 告诉一位了解群论的朋友，为何环同态必须将$1$映射到$1$，以映射$a \mapsto (a, 0)$为例说明。再问他们，群同态是否也需要类似的规则。
- 理想不是子环，包含$1$的唯一理想是整个环。说明为何核，而不是像，才是理想的恰当模型。
- 一个小项目：画出几个$n$的$\mathbb{Z}/n$的理想，如@fig:rng-ideal-lattice所示。对于哪些$n$，理想构成一条链？对于哪些$n$，它们构成一个集合的子集图？
