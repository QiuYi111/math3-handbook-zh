---
title: 练习
---

::: exercise exr:exto-table {level=1}
对$(\mathbb{Z}/12, \mathbb{Z}/18)$、$(\mathbb{Z}/12, \mathbb{Z})$和$(\mathbb{Z}, \mathbb{Z}/12)$以及所有$i$，计算$\operatorname{Tor}_i^{\mathbb{Z}}$和$\operatorname{Ext}_{\mathbb{Z}}^i$。
:::

::: exercise exr:exto-sums {level=1}
设$M = \bigoplus_a M_a$是右模的直和。证明$\operatorname{Tor}_i^R(M, N) \cong \bigoplus_a \operatorname{Tor}_i^R(M_a, N)$。对于自由模$M$，$\operatorname{Tor}_i^R(M, N)$是什么？
:::

::: exercise exr:exto-koszul-two {level=1}
写出$(x, y)$在$S = k[x, y]$上的Koszul复形，包含所有符号，并验证$d^2 = 0$。然后对所有$i$计算$H_i(x, y; S/(xy))$，每个类给出一个闭链。
:::

::: exercise exr:exto-free-quotient {level=1}
设$B$是阿贝尔群。证明：由$\mathbb{Z}$对$B$的每个扩张都分裂。当$B$为$\mathbb{Z}$、$\mathbb{Q}$或$\mathbb{Z}/m$时，由$\mathbb{Z}/m$对$B$的扩张有多少个扩张类？
:::

::: exercise exr:exto-filtered {level=2}
证明 $\operatorname{Tor}_i^R(M, -)$ 保持滤过余极限。由此可得，平坦模的滤过余极限仍是平坦模。（提示：使用 @thm:exto-tor-balance 和 @prop:lexh-filtered。）
:::

::: exercise exr:exto-four {level=2}
1. 列出由$\mathbb{Z}/4$对$\mathbb{Z}/2$的扩张类及其群。
2. 对由$\mathbb{Z}/4$对$\mathbb{Z}/4$的扩张做同样的事。哪些类在$\operatorname{Ext}^1$中的阶为$2$？两个和群为$\mathbb{Z}/16$的扩张的Baer和是什么？
:::

::: exercise exr:exto-truncated {level=2}
设 $R = k[x]/(x^3)$。对所有 $n$ 计算 $\operatorname{Ext}_R^n(k, k)$。证明 $k$ 的 Ext代数为 $k[\xi, \eta]/(\xi^2)$，其中 $\xi$ 在度 $1$，$\eta$ 在度 $2$。（提示：将两个类提升到解析的态射上。）
:::

::: exercise exr:exto-order {level=2}
设$R = k[x, y, z]$。证明序列$x,\ y(1 - x),\ z(1 - x)$在$R$上正则，而$y(1 - x),\ z(1 - x),\ x$不正则。两者的Koszul同调分别是什么？
:::

::: exercise exr:exto-product-ring {level=2}
证明 $\operatorname{gl.dim}(R \times R') = \max(\operatorname{gl.dim} R, \operatorname{gl.dim} R')$ 对于环 $R, R' \neq 0$ 成立。
:::

::: exercise exr:exto-two-quadrics {level=2}
设$S$、$q_1$和$q_3$如@ex:exto-cubic所述。

1. 求$S/(q_1, q_3)$的最小分次自由分解及其希尔伯特级数。
2. 比较 $\dim (S/(q_1, q_3))_j$ 与 $\dim (S/I)_j$。在射影空间中，哪条直线解释了它们的差异？
:::

::: exercise exr:exto-yoneda-product {level=3}
证明@prop:exto-yoneda-product。（提示：对第2部分，设$\varphi\colon P \to X$和$\psi\colon Q \to Y$为@lem:exto-yoneda-class中的提升，设$t\colon P \to Q$将次数降低$p$并提升$\varphi_p$。然后把$\varphi$和$\psi t$合成$Y \circ X$的提升。）
:::

::: exercise exr:exto-multiplicity {level=3}
设$R$是交换诺特环，$x \in R$，$M$是有限生成的$R$-模，使得$M/xM$具有有限长度。证明$x$在$M$上的核具有有限长度，且对所有充分大的$n$，
$$ \ell(M/x^{n+1}M) - \ell(M/x^nM) = \ell(H_0(x; M)) - \ell(H_1(x; M)) . $$
（提示：$x^n$在$M$上的核最终变为常数。）
:::

::: exercise exr:exto-flat-sequences {level=3}
1. 设$0 \to N' \to N \to N'' \to 0$正合，其中$N''$平坦。证明：对每个右模$M$，它在$M \otimes_R -$之后仍正合；且$N'$平坦当且仅当$N$平坦。
2. 设$C$是一个平坦模构成的无环复形，且对充分大的$i$有$C^i = 0$。证明：对每个$M$，$M \otimes_R C$都是无环的。
3. 给出$\mathbb{Z}/4$上一个第2部分在没有界的情况下不成立的无环自由模复形。
:::

::: exercise exr:exto-p-inverted {level=3}
设$p$为素数。证明$\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}[1/p], \mathbb{Z}) \cong \mathbb{Z}_p/\mathbb{Z}$，其中$\mathbb{Z}_p$是$p$-进整数群。（提示：对$1, 1/p, 1/p^2, \dots$找一个自由分解，其生成元为$e_0, e_1, \dots$。）
:::

::: exercise exr:exto-whitehead {level=4 source=shelah1974}
怀特海问：每一个满足$\operatorname{Ext}^1(A, \mathbb{Z}) = 0$的阿贝尔群$A$是否都是自由群？证明这样的群是无挠群，且其有限生成子群都是自由群。然后查阅文献，了解对于可数$A$的结论，以及谢拉赫对不可数$A$所证明的结论。
:::

::: exercise exr:exto-monomial {level=4 source=andre2018}
设$R$是一个维数为$d$的交换诺特局部环，且$x_1, \dots, x_d$生成的理想包含极大理想的某个幂。Hochster单项猜想断言：对所有$t \geq 0$有$(x_1 \cdots x_d)^t \notin (x_1^{t+1}, \dots, x_d^{t+1})$。当$x_1, \dots, x_d$是正则序列时，证明这一结论。你可以利用如下事实：$x_i$的幂按任意顺序构成正则序列。然后查阅并说明：大Cohen-Macaulay模如何导出一般情形，以及André证明了什么。
:::

::: exercise exr:exto-cycles {level=2 compute=true}
设$I_n \subseteq \mathbb{F}_p[x_1, \dots, x_n]$由$x_1x_2, x_2x_3, \dots, x_nx_1$生成。计算$S/I_n$对满足@alg:exto-betti的$3 \leq n \leq 8$的分次贝蒂数。哪些$n$使得分解的最后一个模是$S(-n)$？比较$p = 2$与$p = 3$。
:::

::: exercise exr:exto-lean {level=2 lean=true}
由@prop:exto-tor-z可知，群$\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n)$是$m$在$\mathbb{Z}/n$上的核。在Lean中陈述并证明：对$n \geq 1$，该核有$\gcd(m, n)$个元素。
:::

::: lean exr:exto-lean
:::
