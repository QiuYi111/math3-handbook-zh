---
title: 正则环
标签：sec:rlr-regular-rings
---

## 所有点同时出现

::: definition def:rlr-regular-ring (正则环)
一个诺特环$A$称为**正则环**，如果对$A$的每个素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$都是正则局部环。
:::

::: lean def:rlr-regular-ring
:::

定义要求对一切素理想成立，而不只是极大理想。对维数为$1$的环来说，差别很小。设$A$是维数为$1$的诺特整环。它在$0$处的局部化是一个域，因而是正则的。由@prop:rlr-dimension-one可知，在各极大理想处的局部化是正则的，当且仅当它们是离散赋值环。因此$A$是正则的，当且仅当这些局部化都是离散赋值环。第10.4节称这样的环为戴德金环（@prop:dede-local），本章没有任何证明用到这一点。环$\mathbb{Z}[\sqrt{-5}]$是正则的，尽管它没有唯一分解性。环$\mathbb{Z}[\sqrt{-3}]$不是正则的。

::: proposition prop:rlr-polynomial (正则环上的多项式环)
若$A$是正则环，则$A[x]$也是正则环。特别地，对每个域$k$，$k[x_1, \dots, x_n]$和$\mathbb{Z}[x_1, \dots, x_n]$都是正则环。
:::

::: proof
环$A[x]$是诺特环。设$\mathfrak{q}$是$A[x]$的素理想，且$\mathfrak{p} = \mathfrak{q} \cap A$。$A \setminus \mathfrak{p}$中的元素都不在$\mathfrak{q}$中，所以$A[x]_{\mathfrak{q}}$是$A_{\mathfrak{p}}[x]$在由$\mathfrak{q}$生成的素理想处的局部化。环$A_{\mathfrak{p}}$按假设是正则的。因此可设$A$是正则局部环，极大理想为$\mathfrak{p}$，剩余域为$\kappa$，维数为$d$。我们把$\mathfrak{q}$的生成元与它下方的一条素理想链相比较。

环$A[x]/\mathfrak{p}A[x] = \kappa[x]$是主理想整环，且$\mathfrak{q}$在其中的像是素理想。

*像为$0$。* 于是$\mathfrak{q} = \mathfrak{p}A[x]$有$d$个生成元。设$\mathfrak{p}_0 \subset \dots \subset \mathfrak{p}_d = \mathfrak{p}$是$A$中的一条素理想链。各理想$\mathfrak{p}_iA[x]$是素理想，因为$A[x]/\mathfrak{p}_iA[x] = (A/\mathfrak{p}_i)[x]$是整环。它们互不相同，因为$\mathfrak{p}_iA[x] \cap A = \mathfrak{p}_i$。因此$\dim A[x]_{\mathfrak{q}} \ge d$。

*像为$(\bar h)$，且$\bar h \ne 0$。* 那么对$\bar h$在$\mathfrak{q}$中的任一提升$h$，有$\mathfrak{q} = \mathfrak{p}A[x] + (h)$，且$\mathfrak{q}$有$d + 1$个生成元。上面的链与步骤$\mathfrak{p}A[x] \subset \mathfrak{q}$给出$\dim A[x]_{\mathfrak{q}} \ge d + 1$。

两种情形下，$A[x]_{\mathfrak{q}}$的极大理想的生成元个数都不超过维数。所以这个局部环是正则的。域和$\mathbb{Z}$都是正则环，对$n$归纳可得最后结论。
:::

::: lean prop:rlr-polynomial
:::

对$k[x_1, \dots, x_n]$，这再次说明@prop:rlr-polynomial-local中的局部环是正则的，也涵盖了非极大素理想的情形。证明用到：对每个素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$都是正则的，这正是定义。

## 同调代数的两个定理

正则局部环本身是正则环吗？问题在于它在较小素理想处的局部化是否正则。$A$的素理想$\mathfrak{p}$可能比它的高度需要多得多的生成元，而且$\mathfrak{p}A_{\mathfrak{p}}$是否需要更少的生成元并不清楚。

- 塞尔定理：若$A$是正则局部环，$\mathfrak{p}$是$A$的素理想，则$A_{\mathfrak{p}}$是正则局部环。
- Auslander与Buchsbaum的定理：每一个正则局部环都是唯一分解整环 [@auslanderbuchsbaum1959]。

这两个定理都不加证明地陈述。A16 证明它们。在 A16 中，塞尔用每个有限生成模都有有限自由分解来刻画正则局部环，而这一性质在局部化下保持。由塞尔定理，诺特环只要在极大理想处的局部化都是正则的，它本身就是正则环。所以，若一个代数簇在所有点处都正则，它的坐标环就是正则环。对扭三次曲线，因为$k[X] \cong k[t]$，这一点可直接看出。本章没有任何证明用到这两个定理。

在维数$1$时，第二定理说明离散赋值环是唯一分解整环，这由@lem:dede-powers给出。在维数$2$时，@exr:rlr-ufd用本书的方法给出了证明。由@prop:kpit-ufd，该定理说明正则局部环中高度为$1$的素理想都是主理想。在正则代数簇上，每个超曲面在每一点的附近都由一个方程给出。

@fig:rlr-map汇总了本章的结果。

::: figure fig:rlr-map {fig=a7-rlr-map width=0.95}
本章的结果。正则局部环是满足$\dim A = \operatorname{edim} A$的环。双向箭头连接等价条件，单向箭头表示推论。秩条件适用于代数簇上的点，如@thm:rlr-jacobian所述。两个虚线框中的定理只陈述，不证明。
:::

::: check chk:rlr-regular-rings
1. $\mathbb{Z}/6$是正则环吗？$\mathbb{Z}/4$呢？
2. 在@prop:rlr-polynomial的证明中，当$x^2 + 1$模$p$不可约时，$A = \mathbb{Z}_{(p)}$和$\mathfrak{q} = (p, x^2 + 1)$属于哪种情形？
3. @exr:rlr-ufd在哪里用到了维数为$2$？
:::
