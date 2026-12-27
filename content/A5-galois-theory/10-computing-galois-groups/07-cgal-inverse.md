---
title: 逆问题
---

前面各节都是从一个多项式出发，找出它的群。**反伽罗瓦问题**则问相反的问题：给定一个有限群 $G$，是否存在一个伽罗瓦扩张 $L/\mathbb{Q}$，使得其伽罗瓦群为 $\operatorname{Gal}(L/\mathbb{Q}) \cong G$？等价地，是否存在某个多项式在 $\mathbb{Q}[x]$中的根上，其伽罗瓦群为 $G$？至今无人知道对所有有限群的答案。本节证明了对阿贝尔群成立，并简要介绍其余情况。

## 阿贝尔群

循环域具有阿贝尔群，它们的子域构成每一个阿贝尔群。

::: theorem thm:cgal-abelian-inverse (每一个有限阿贝尔群都出现在有理数域上。) {lean="none: the proof needs primes in arithmetic progressions, which is left to a later pass"}
设$A$是一个有限阿贝尔群。则存在一个伽罗瓦扩张$E/\mathbb{Q}$，位于环论域内，满足$\operatorname{Gal}(E/\mathbb{Q}) \cong A$。
:::

::: proof
由@thm:fab-structure，$A \cong C_{n_1} \times \dots \times C_{n_r}$对某些$n_j \geq 2$成立。由@prop:cycl-primes-1-mod-n，第2部分可知，对每个$j$，存在无穷多个素数$p \equiv 1 \pmod{n_j}$。因此，我们可以选取互不相同的素数$p_1, \dots, p_r$，满足$p_j \equiv 1 \pmod{n_j}$。设$m = p_1 \cdots p_r$和$G = \operatorname{Gal}(\mathbb{Q}(\zeta_m)/\mathbb{Q})$。

由@thm:cycl-galois-group，$G \cong (\mathbb{Z}/m\mathbb{Z})^\times$。中国剩余定理（@cor:rcrt-f1）给出一个环同构$\mathbb{Z}/m \cong \prod_j \mathbb{Z}/p_j$，且积环的单位是单位的积（@prop:rcrt-units-product）。所以
$$ G \cong (\mathbb{Z}/p_1)^\times \times \dots \times (\mathbb{Z}/p_r)^\times \cong C_{p_1 - 1} \times \dots \times C_{p_r - 1} , $$
因为每个$(\mathbb{Z}/p_j)^\times$是循环群（@prop:fab-field-cyclic）。由于$n_j$整除$p_j - 1$，映射$g \mapsto g^{(p_j - 1)/n_j}$将$C_{p_j - 1}$映射到其阶为$n_j$的子群，该子群是$C_{n_j}$。这些映射共同构成一个满同态$G \to A$。设$N$为其核，$E$为$N$的不动域。群$G$是阿贝尔群，因此$N$是正规子群，且由@thm:ftgt-fundamental第3部分可知，$E/\mathbb{Q}$是伽罗瓦扩张，其伽罗瓦群为$G/N \cong A$。
:::

::: example ex:cgal-abelian-small (两个小盒子)
1. 对于$A = C_3$，取$p = 7$。$(\mathbb{Z}/7)^\times$中阶为2的子群是$\{\pm 1\}$，其不变域是实子域$\mathbb{Q}(\zeta_7 + \zeta_7^{-1})$。$2\cos(2\pi/7)$的最小多项式是$x^3 + x^2 - 2x - 1$，这是一个具有$\Delta = 49$的三次多项式，属于@ex:cgal-cubic-discriminants。
2. 对于$A = C_2 \times C_2$，取$p_1 = 3$和$p_2 = 5$。然后$G \cong C_2 \times C_4$，$E$是平方的不变域。它是$\mathbb{Q}(\sqrt{-3}, \sqrt 5)$，因为$\sqrt{-3} \in \mathbb{Q}(\zeta_3)$和$\sqrt 5 \in \mathbb{Q}(\zeta_5)$由@prop:cycl-quadratic-subfield。
:::

克罗内克-韦伯定理（@thm:cycl-kronecker-weber）给出了逆命题：每一个$\mathbb{Q}$的阿贝尔扩张都包含在一个环论域中。因此，每一个$\mathbb{Q}$的阿贝尔扩张都包含在某个环论域中，尽管并不总是包含在证明中所使用的那些$\mathbb{Q}(\zeta_m)$中，其中$m$为奇数且平方自由；例如，$\mathbb{Q}(i)$就不包含在其中。

## 超越阿贝尔群

对于非阿贝尔群，并不存在这样的统一的域供给。主要工具是希尔伯特的一个定理。多项式$f \in \mathbb{Q}(t)[x]$关于有理函数域$\mathbb{Q}(t)$的伽罗瓦群是存在的。希尔伯特证明了大多数$t$的取值都能保持这一性质。

::: proposition prop:cgal-hilbert-irreducibility (希尔伯特不可约定理) {lean="none: Hilbert's irreducibility theorem is not in Mathlib, and its proof is beyond this volume"}
设$f \in \mathbb{Q}[t_1, \dots, t_k][x]$在域$\mathbb{Q}(t_1, \dots, t_k)$上不可约且分离，其 Galois 群为$G$。则存在无穷多个$c \in \mathbb{Q}^k$，使得$f(c, x)$在$\mathbb{Q}$上不可约，且其 Galois 群为$G$。
:::

我们不证明它，本章的注释中指向了证明。将其应用于一般的多项式
$$ f = x^n - t_1x^{n-1} + t_2x^{n-2} - \dots + (-1)^nt_n , $$
其系数是新的变量。它的根$y_1, \dots, y_n$满足$t_k = e_k(y_1, \dots, y_n)$，且它们是独立变量。因此它的分裂域是$\mathbb{Q}(y_1, \dots, y_n)$。$y_i$的每一个排列都是关于$\mathbb{Q}(t)$的自同构，该群是$S_n$。根据希尔伯特定理，$S_n$是某个在$\mathbb{Q}[x]$中的多项式的群，对每一个$n$成立。希尔伯特在同一篇论文中得到了$A_n$。

其他结果需要更多工具。沙法列维奇证明了每个有限可解群都出现在$\mathbb{Q}$上。诺特曾问：当一个群作用在$\mathbb{Q}(y_1, \dots, y_n)$上时，其不变量域本身是否是有理函数域？答案是时，希尔伯特定理给出该群在$\mathbb{Q}$上的实现，但对某些群，答案是否定的。刚性方法实现了大多数有限单群。除一个马蒂尤群$M_{23}$外，所有零散单群都已知出现在$\mathbb{Q}$上[@malle1999]。

## 阶不超过8的群

本卷中每种阶数不超过8的群都可作为某个多项式的群出现。下表给出每种群对应的一个多项式。

| 阶 | 群 | 多项式 | 所在行 |
| --- | --- | --- | --- |
| 1 | $1$ | $x$ | |
| 2 | $C_2$ | $x^2 + 1$ | |
| 3 | $C_3$ | $x^3 - 3x + 1$ | @ex:cgal-cubic-groups |
| 4 | $C_4$ | $x^4 - 4x^2 + 2$ | @ex:cgal-quartic-groups |
| 4 | $V_4$ | $x^4 + 1$ | @ex:cgal-quartic-groups |
| 5 | $C_5$ | $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ | @ex:cgal-sextic-four |
| 6 | $C_6$ | $\Phi_7$ | @thm:cycl-galois-group |
| 6 | $S_3$ | $x^3 - 2$ | @ex:cgal-cubic-groups |
| 7 | $C_7$ | $x^7 + x^6 - 12x^5 - 7x^4 + 28x^3 + 14x^2 - 9x + 1$ | $\zeta_{29}$的高斯周期 |
| 8 | $C_8$ | $x^8 + x^7 - 7x^6 - 6x^5 + 15x^4 + 10x^3 - 10x^2 - 4x + 1$ | $2\cos(2\pi/17)$ |
| 8 | $C_4 \times C_2$ | $\Phi_{15}$ | @thm:cycl-galois-group |
| 8 | $C_2^3$ | $x^8 - 40x^6 + 352x^4 - 960x^2 + 576$ | $\sqrt 2 + \sqrt 3 + \sqrt 5$ |
| 8 | $D_4$ | $x^4 - 2$ | @prop:ftgt-d4 |
| 8 | $Q_8$ (@def:cos-quaternion) | $x^8 - 24x^6 + 144x^4 - 288x^2 + 144$ | $\sqrt{(2 + \sqrt 2)(3 + \sqrt 3)}$ |

第$C_7$行是 Gauss 周期$\zeta + \zeta^{12} + \zeta^{17} + \zeta^{28}$关于$\zeta = \zeta_{29}$的最小多项式，即$(\mathbb{Z}/29)^\times$（@def:cycl-gauss-period）在阶为4的子群上的和。其域是该子群的不动域，是一个7次循环域。第$C_8$行是$\mathbb{Q}(\zeta_{17})$的实子域。第$Q_8$行是最难的。域$\mathbb{Q}(\sqrt{(2 + \sqrt 2)(3 + \sqrt 3)})$是一个经典例子：它关于$\mathbb{Q}$是伽罗瓦扩张，次数为8，其伽罗瓦群是四元数群（@exr:cgal-q8）。

::: check chk:cgal-inverse
1. 仿照@thm:cgal-abelian-inverse的证明方法证明$A = C_5$。它用了哪个素数和哪个分圆域？
2. 为什么证明不能重复使用同一个素数$p$？这里$A = C_2 \times C_2$。
3. $x^4 + 1$是群为$S_4$的一般四次多项式的一个特化吗？这是否与希尔伯特定理矛盾？
:::
