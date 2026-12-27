---
title: 戴德金整环上的模
---

在主理想整环上，有限生成的无挠模是自由模（A4，@cor:snf-torsion-free）。在$\mathbb{Z}[\sqrt{-5}]$上，理想$P$无挠但不自由。本节求出戴德金整环上的所有有限生成无挠模。类群是唯一的新不变量。A6对整数环陈述了这个结果，但没有证明（A6，@thm:proj-steinitz）。

和A6一样，用$R$表示该环。它是戴德金整环，分式域为$K$。当$am = 0$、$a \in R$和$m \in M$推出$a = 0$或$m = 0$时，模$M$称为*无挠*的。它的*秩*是$\dim_K(K \otimes_R M)$。

::: proposition prop:dede-torsion-free (无挠模是理想的和)
设$M$是秩为$n$的有限生成$R$-模。那么对$R$的非零理想$I_i$，有$M \cong I_1 \oplus \dots \oplus I_n$，且$M$是投射的。反之，每个投射$R$-模都无挠。
:::

::: proof
由于$M$无挠，到局部化的映射$M \to K \otimes_R M \cong K^n$是单射，其像张成$K^n$。对$n$归纳。当$n = 0$时，$M = 0$。当$n \ge 1$时，令$I \subseteq K$是$M$在最后一个坐标映射$K^n \to K$下的像。它有限生成且非零，所以是分式理想。由@thm:dede-invertible和@lem:dede-invertible，它投射，所以$0 \to M' \to M \to I \to 0$分裂，且$M \cong M' \oplus I$。核$M'$无挠且有限生成，因为$R$是诺特环；由局部化正合，它的秩是$n - 1$。由归纳假设，$M$是$n$个非零分式理想的和。每个都投射，且同构于$R$的一个理想。所以$M$投射（A6，@prop:proj-direct-sum）。

投射模是自由模的子模，而$R$是整环，所以它无挠。
:::

::: lean prop:dede-torsion-free
:::

::: proposition prop:dede-sum (两个理想的和)
对$R$的非零分式理想$I$和$J$，有$I \oplus J \cong R \oplus IJ$。
:::

::: proof
把$J$乘以$R$中的非零元素，只让两边相差同构，所以可设$J \subseteq R$。由@prop:dede-crt，存在非零的$\lambda \in I^{-1}$，使对每个整除$J$的素理想$\mathfrak{p}$都有$v_{\mathfrak{p}}(\lambda) = v_{\mathfrak{p}}(I^{-1})$。于是$I' = \lambda I$是$R$的理想，且没有素理想同时整除$I'$和$J$。所以$I' + J = R$。映射
$$ I' \oplus J \to R, \qquad (a, b) \mapsto a + b $$
是满射，核为$\{(c, -c) : c \in I' \cap J\} \cong I' \cap J$。它等于$I'J$，因为这些理想互素。由于$R$自由，该正合列分裂，于是$I \oplus J \cong I' \oplus J \cong R \oplus I'J \cong R \oplus IJ$。
:::

::: lean prop:dede-sum
:::

@fig:dede-steinitz展示情形$P \oplus Q$。当$I = J = P$时得到$P \oplus P \cong R \oplus P^2 = R \oplus 2R \cong R^2$，A6曾手算出这一结果（A6，@thm:proj-ideal-not-free）。

::: figure fig:dede-steinitz {fig=a7-dede-steinitz width=0.95}
两对格，其和同构，取$R = \mathbb{Z}[\sqrt{-5}]$：$P \oplus Q \cong R \oplus PQ$，其中$PQ = (1 + \sqrt{-5})$。实心点属于该理想，空心点是$R$的其余部分。第一对中的指数是$2$和$3$，第二对中是$1$和$6$，乘积相同。
:::

::: theorem thm:dede-steinitz (施泰尼茨)
设$R$是戴德金整环，分式域为$K$。

1. 对非零理想$J$和$J'$，有$J \oplus J' \cong R \oplus JJ'$。
2. 有限生成$R$-模$M \ne 0$投射当且仅当它无挠。此时对某个$n \ge 1$和某个非零理想$J$，有$M \cong R^{n-1} \oplus J$。
3. $R^{n-1} \oplus J \cong R^{m-1} \oplus J'$当且仅当$n = m$，且对某个非零的$\lambda \in K$有$J' = \lambda J$。
:::

::: proof
第1部分是@prop:dede-sum的情形，它对秩归纳，由@prop:dede-torsion-free给出第2部分。

第3部分中，乘以$\lambda$是同构$J \cong \lambda J$，这给出了一个方向。反过来，设$f \colon M \to M'$是同构，且具有$M = R^{n-1} \oplus J \subset K^n$和$M' = R^{m-1} \oplus J' \subset K^m$。秩为$n$和$m$，所以$n = m$。映射$f$可扩展为一个$K$-线性同构$K^n \to K^n$，其矩阵为$U$和$\det U \ne 0$。对于$K^n$的子模$M$，令$D(M)$为$K$中由所有列均为$m_i \in M$的$\det(m_1, \dots, m_n)$生成的$R$-子模。对于$M = R^{n-1} \oplus J$，有$D(M) = J$。确实，行列式的每一项都恰好包含最后一行的一个因子，该因子属于$J$，其余因子属于$R$。同样，$\det(e_1, \dots, e_{n-1}, ce_n) = c$对$c \in J$成立。同样地，$D(M') = J'$也成立。由于$\det(Um_1, \dots, Um_n) = \det U \cdot \det(m_1, \dots, m_n)$和$f(M) = M'$，我们得到$J' = \det U \cdot J$。
:::

::: lean thm:dede-steinitz
:::

所以有限生成无挠模$M \ne 0$由它的秩和$\operatorname{Cl}(R)$中的一个类决定，这个类叫*斯坦因茨类*。该模自由当且仅当这个类是平凡的。每个秩$n \ge 1$与类的组合都能出现。该定理兑现了A6的承诺：由@prop:dede-closure，数域的整数环是戴德金整环，所以$R = \mathcal{O}_L$的情形由@thm:proj-steinitz覆盖。

一个有限生成的挠模 $M$ 也分解。其挠元素构成一个子模 $T(M)$，且 $M/T(M)$ 是无挠的，所以它是投射模，并且 $M \cong T(M) \oplus M/T(M)$。模 $T(M)$ 是若干形如 $R/\mathfrak{p}^n$ 的模的直和。事实上，它是有限生成的，所以它被某个非零的 $a \in R$ 零化。因此，它是 $R$ 在包含 $a$ 的有限多个素理想处局部化后得到的环上的模，而根据 @exr:dede-semilocal，这个环是主理想整环。在那里可以应用 A4 和 @thm:snf-elementary。@fig:dede-map 展示了本章各结果之间的依赖关系。

::: figure fig:dede-map {fig=a7-dede-map width=0.95}
主要结果。第一行，从左到右：赋值环、离散赋值环和戴德金整环，以及每一步的条件。下方是对戴德金整环推出的结论：它的理想都是可逆的，可分解为素理想的乘积，类群刻画这些理想，并且它给出无挠模的分类。
:::

::: check chk:dede-modules
1. 在$R = \mathbb{Z}[\sqrt{-5}]$上，$P \oplus Q \oplus Q'$是自由的吗？
2. 有多少个秩为$5$的$\mathbb{Z}[\sqrt{-5}]$-模的同构类？
3. 由 @thm:dede-steinitz 证明 $R \oplus J \cong R \oplus J'$ 蕴含 $J \cong J'$。
:::
