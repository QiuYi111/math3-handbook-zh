---
title: 子模与商模
---

## 子模

::: definition def:modh-submodule (子模)
$R$-模$M$的**子模**是$(M, +)$的一个子群$N$，并且对所有$r \in R$和$n \in N$都有$rn \in N$。
:::

::: lean def:modh-submodule
:::

一个子模是具有$M$运算的模。关于子空间和理想，有一个检验即可完成全部工作。

::: proposition prop:modh-submodule-test (子模检测)
一个子集$N$是$R$-模$M$的一个子模，当且仅当$N$非空，且对所有$r \in R$和$n, n' \in N$，都有$rn + n' \in N$。
:::

::: proof
子模一定通过检验，因为它包含$rn$，并且对加法封闭。反过来，设$N$通过检验，取$n \in N$。由@prop:modh-signs得$0 = (-1)n + n \in N$，所以$-n' = (-1)n' + 0 \in N$。因此所有$n, n' \in N$和$r \in R$都满足$n + n' = 1n + n' \in N$和$rn = rn + 0 \in N$。
:::

::: lean prop:modh-submodule-test
:::

::: example ex:modh-submodules (三类例子中的子模)
1. 一个向量空间的子模是它的子空间。
2. 作为$\mathbb{Z}$-模，阿贝尔群的子模就是它的子群。子群对倍数封闭，因为$na$是$a$的若干项之和，或是$-a$的若干个之和。
3. $R$作为$R$-模的子模都是它的理想。
4. $V_T$的子模就是满足$T(W) \subseteq W$的$V$的子空间$W$，即A2中的$T$-不变子空间。对$x$封闭的子空间，对$x$中的每个多项式也封闭。
:::

::: proposition prop:modh-kernel-image (核与像)
设$\varphi: M \to N$为模同态。其核$\ker \varphi = \{m \in M : \varphi(m) = 0\}$是$M$的一个子模，其像$\operatorname{im} \varphi = \varphi(M)$是$N$的一个子模。映射$\varphi$当且仅当$\ker \varphi = 0$时是单射。
:::

::: proof
若$\varphi(m) = \varphi(m') = 0$，则$\varphi(rm + m') = r\varphi(m) + \varphi(m') = 0$。所以核通过子模检验，并且包含$0$。像也通过检验，因为$r\varphi(m) + \varphi(m') = \varphi(rm + m')$。最后一条对阿贝尔群的所有同态都成立（A3，@prop:hom-injective-kernel）。
:::

::: lean prop:modh-kernel-image
:::

## 生成子模组

设$m_1, \dots, m_k$是$M$中的元素。由所有形如以下形式的组合组成的集合
$$ Rm_1 + \dots + Rm_k = \{ r_1 m_1 + \dots + r_k m_k : r_1, \dots, r_k \in R \} $$
它通过子模检验。它包含每个$m_i$，而且任何包含所有这些元素的子模都包含它。这就是由$m_1, \dots, m_k$*生成*的子模。如果存在一些元素使$M = Rm_1 + \dots + Rm_k$，则称模$M$是*有限生成*的。两个子模的和$N + N'$是所有$n + n'$组成的集合，交$N \cap N'$也是子模。

::: definition def:modh-cyclic (循环模)
若存在元素$m$使得$M = Rm$，则称$R$-模$M$为**循环模**，并把该元素称为生成元。
:::

::: lean def:modh-cyclic
:::

循环$\mathbb{Z}$-模就是循环群。$R$的循环子模就是它的主理想。对于算子$T$，$V_T$中由$v$生成的循环子模，就是A2第7章中由$v, Tv, T^2 v, \dots$张成的循环子空间。

@fig:modh-z-module画出$\mathbb{Z}^2$的一个子模。它是由两个向量生成的子模$N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$。它是一个点阵，其平移可以铺满平面。

::: figure fig:modh-z-module {fig=a4-modh-z-module width=0.6}
由$(2, 0)$和$(1, 3)$生成的$\mathbb{Z}^2$的子模$N$，在$\mathbb{Z}^2$的点中用大点画出。以$(2, 0)$和$(1, 3)$为边的阴影平行四边形包含$6$个$\mathbb{Z}^2$中的点，它的$N$-平移铺满整个平面。
:::

## 商模

设$N$是$M$的子模。由于$(M, +)$是阿贝尔群，$N$是正规子群，商群$M/N$由陪集$m + N$构成，也是阿贝尔群（A3，@def:hom-quotient-group）。两个陪集相等，即$m + N = m' + N$，当且仅当$m - m' \in N$。

::: definition def:modh-quotient (商模)
设$N$是$R$-模$M$的子模。**商模**$M/N$是由陪集$m + N$构成的商群，其乘法为$r(m + N) = rm + N$。映射$\pi: M \to M/N$，即$\pi(m) = m + N$，是商映射。
:::

::: lean def:modh-quotient
:::

乘法是良定义的：如果$m + N = m' + N$，那么$rm - rm' = r(m - m') \in N$，所以$rm + N = rm' + N$。这里用到$N$对标量封闭，而不只是对加法封闭。模的公理在$M/N$中成立，因为它们在$M$中成立。商映射$\pi$是满同态，核为$N$。

A2中的商空间、A3中阿贝尔群的商群，以及商环$R/I$作为$R$-模的情形，都是这个定义的例子。

::: example ex:modh-quotient (平面格点的一个商)
设在$\mathbb{Z}^2$中$N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$，如@fig:modh-z-module所示。定义$\varphi: \mathbb{Z}^2 \to \mathbb{Z}/6$为$\varphi(a, b) = 3a - b$模$6$。它是一个同态。它是满射，因为$\varphi(0, -1) = 1$。它的核是$N$。首先，$\varphi(2, 0) = 6 = 0$且$\varphi(1, 3) = 0$，所以$N \subseteq \ker \varphi$。其次，设$3a - b = 6t$。则$b = 3(a - 2t)$，且
$$ (a, b) = t(2, 0) + (a - 2t)(1, 3) \in N . $$
所以$\mathbb{Z}^2 / N$有六个元素。$(0, 0), (0, 1), \dots, (0, 5)$的类互不相同，因为$\varphi$把它们分别映射到$0, -1, \dots, -5$。所以商群是循环群，由$(0, 1)$的类生成，下一个定理给出$\mathbb{Z}^2/N \cong \mathbb{Z}/6$。@fig:modh-quotient画出了这六个类。
:::

::: figure fig:modh-quotient {fig=a4-modh-quotient width=0.6}
$\mathbb{Z}^2$模$N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$的六个类。$\mathbb{Z}^2$中每个点都标有它所在类的编号$j$，即$(0, j)$的类。满足$j = 0$的点构成$N$。
:::

## 同构定理

群的同构定理（A3，第3章）、向量空间的同构定理（A2，第2章）以及环的同构定理（第2章），对模而言是同一个形式。

::: theorem thm:modh-isomorphism-theorems (模的同构定理)
设$M$是$R$-模。

1. （第一。）设$\varphi: M \to N$是同态。则$\bar\varphi(m + \ker\varphi) = \varphi(m)$是良定义的$M / \ker \varphi \to \operatorname{im} \varphi$的同构。
2. （第二。）设$A$和$B$是$M$的子模。则$A \cap B$是$A$的子模，且$(A + B)/B \cong A/(A \cap B)$。
3. （第三。）设$N \subseteq L$是$M$的子模。则$L/N$是$M/N$的子模，且$(M/N)/(L/N) \cong M/L$。
4. （对应关系。）设$N$是$M$的子模，$\pi: M \to M/N$是商映射。则$L \mapsto L/N = \pi(L)$是从$M$的包含$N$的子模$L$到$M/N$的子模的一一对应，其逆为$L' \mapsto \pi^{-1}(L')$。它保持包含关系。
:::

::: proof
1. 群的第一同构定理（A3，@thm:hom-first-isomorphism）说明，$\bar\varphi$是到$\operatorname{im}\varphi$上良定义的群同构。它也是$R$-线性的：$\bar\varphi(r(m + \ker\varphi)) = \bar\varphi(rm + \ker\varphi) = \varphi(rm) = r\varphi(m)$。
2. 映射$\psi: A \to (A + B)/B$，$\psi(a) = a + B$，是同态。它是满射，因为$(a + b) + B = a + B$。它的核是$A \cap B$。对$\psi$应用第1部分。
3. 映射$\psi: M/N \to M/L$，$\psi(m + N) = m + L$，是良定义的，因为$N \subseteq L$。它是满同态，其核是满足$m \in L$的陪集$m + N$组成的集合，即$L/N$。对$\psi$应用第1部分。
4. 群的对应定理（A3，@thm:hom-correspondence）给出了子群之间保持包含关系的一一对应。如果$L$是子模，那么$\pi(L)$是子模，因为它是一个像。如果$L'$是$M/N$的子模，那么$\pi^{-1}(L')$是子模：对$m, m' \in \pi^{-1}(L')$，有$\pi(rm + m') = r\pi(m) + \pi(m') \in L'$。所以这个一一对应把子模对应到子模。
:::

::: lean thm:modh-isomorphism-theorems
:::

当$R = \mathbb{Z}$时，该定理就是A3中的阿贝尔情形。对于域，它就是A2中的定理。对于$R$的理想$I$和商环$R/I$，第1部分给出了环的第一同构定理中的加法部分和$R$-线性部分，乘法部分则如@thm:rquo-first-isomorphism所示照搬过来。

::: example ex:modh-correspondence (循环群的子模)
$\mathbb{Z}/12$的子模对应于$\mathbb{Z}$中包含$12\mathbb{Z}$的子群$d\mathbb{Z}$，也就是$12$的正因数$d$。共有六个：对$d = 1, 2, 3, 4, 6, 12$，子模为$d\mathbb{Z}/12\mathbb{Z}$。由第三同构定理，$(\mathbb{Z}/12)/(d\mathbb{Z}/12\mathbb{Z}) \cong \mathbb{Z}/d$。
:::

::: check chk:modh-submodules
1. $\{(a, b) \in \mathbb{Z}^2 : a + b \text{ is even}\}$是$\mathbb{Z}^2$的子模吗？$\{(a, b) : ab = 0\}$呢？
2. 设$T(a, b) = (a, 2b)$作用在$\mathbb{R}^2$上。求$V_T$的所有子模。
3. 在@ex:modh-quotient中，$(5, 7)$属于哪一类$(0, j)$？
:::
