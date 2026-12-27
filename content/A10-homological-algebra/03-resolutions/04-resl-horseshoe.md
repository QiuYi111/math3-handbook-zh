---
title: 马蹄引理
---

## 从两端到中间

取正合列$0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$，用$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$分别分解它的两端。能否从这两端构造出中间部分的分解？两个复形的直和不对：它分解的是$\mathbb{Z}/2 \oplus \mathbb{Z}/2$。矩阵还需要一个元素，从右边指向左边。

::: theorem thm:resl-horseshoe (马蹄引理) {lean="none: the proof is long and is left to a later pass"}
设在阿贝尔范畴中有正合列$0 \to A' \xrightarrow{i} A \xrightarrow{p} A'' \to 0$。

1. 设$\varepsilon'\colon P' \to A'$和$\varepsilon''\colon P'' \to A''$是投射分解。那么$A$有投射分解$\varepsilon\colon P \to A$，满足$P_n = P'_n \oplus P''_n$，并且
$$ d(a, c) = (d'a + \theta c,\ d''c), \qquad \varepsilon(a, c) = i\varepsilon'a + \lambda c $$ {#eq:resl-horseshoe}
其中$\theta_n\colon P''_n \to P'_{n-1}$和$\lambda\colon P''_0 \to A$是某些态射。包含映射与投影在所给序列上构成复形的正合列$0 \to P' \to P \to P'' \to 0$。
2. 设$\eta'\colon A' \to I'$和$\eta''\colon A'' \to I''$是单射分解。那么$A$有单射分解$\eta\colon A \to I$，满足$I^n = I'^n \oplus I''^n$，使得包含映射与投影在所给序列上构成复形的正合列$0 \to I' \to I \to I'' \to 0$。
:::

这就是**马蹄引理**。这个名称来自@fig:resl-horseshoe中给出的数据：两列加底下一行，顶部敞开。和模的情形一样，我们用字母$a$和$c$表示从直和出发的态射。

::: figure fig:resl-horseshoe {fig=a10-resl-horseshoe width=0.95}
马蹄形。黑色部分是已知的：底部的一行以及它两端的分解。中间彩色的那一列是从下往上构造的。虚线箭头是$\lambda$和$\theta_n$，它们从右列指向左列。
:::

::: proof
第2部分就是第1部分在$\mathcal{A}^{\mathrm{op}}$中的情形。对第1部分来说，@eq:resl-horseshoe给出$\varepsilon d = 0$和$d^2 = 0$，当且仅当
$$ i\varepsilon'\theta_1 + \lambda d''_1 = 0, \qquad d'_{n-1}\theta_n + \theta_{n-1}d''_n = 0 \quad (n \geq 2) . $$ {#eq:resl-theta}

*箭头$\lambda$和$\theta_1$。* 因为$p$是满射，所以存在$\lambda\colon P''_0 \to A$，使得$p\lambda = \varepsilon''$。于是$p\lambda d''_1 = \varepsilon''d''_1 = 0$，所以$\lambda d''_1 = i\mu$，其中$\mu\colon P''_1 \to A'$是某个态射。又因为$\varepsilon'$是满射，所以存在$\theta_1$，使得$\varepsilon'\theta_1 = -\mu$。

*箭头$\theta_2$。* 我们有$i\mu d''_2 = \lambda d''_1d''_2 = 0$，而$i$是单射，所以$\mu d''_2 = 0$。因此$\varepsilon'(-\theta_1d''_2) = 0$，由@lem:resl-lift得到$\theta_2$，并满足$d'_1\theta_2 = -\theta_1d''_2$。

*箭头$\theta_n$（$n \geq 3$）。* 我们有$d'_{n-2}(-\theta_{n-1}d''_n) = \theta_{n-2}d''_{n-1}d''_n = 0$。所以由@lem:resl-lift得到$\theta_n$，并满足$d'_{n-1}\theta_n = -\theta_{n-1}d''_n$。

*中间是一个分解。* 序列$0 \to P' \to P \to P'' \to 0$是复形的正合列。在它的长正合上同调序列（@thm:lexh-long-exact）中，当$i \neq 0$时项$H^i(P')$和$H^i(P'')$都是$0$。所以当$i \neq 0$时$H^i(P) = 0$，从而$0 \to H^0(P') \to H^0(P) \to H^0(P'') \to 0$是正合的。由$\varepsilon'$、$\varepsilon$和$\varepsilon''$诱导的态射把这个序列映射到给定的序列，因为$\varepsilon(a, 0) = i\varepsilon'a$，且$p\varepsilon(a, c) = \varepsilon''c$。最外面的两个态射是同构，所以中间那个也是同构，这是由五项引理（@thm:chcx-five）得出的。
:::

序列$0 \to P' \to P \to P'' \to 0$在每一维上都分裂。因此，每个加性函子$F$都给出复形的正合列$0 \to F(P') \to F(P) \to F(P'') \to 0$，即使$F$不正合。它的长正合列是第4章的主要工具。由@eq:resl-theta，$\theta$是从$P''[-1]$到$P'$的复形态射，而$P$是它的锥（@def:lexh-cone），只是两个直和项的顺序相反。

::: example ex:resl-horseshoe-z4 (开头序列的中间部分)
设$P'$与$P''$都等于$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，且$i(1) = 2$。箭头$\lambda\colon \mathbb{Z} \to \mathbb{Z}/4$必须把$\varepsilon''(1) = 1$提升起来，我们取$\lambda(1) = 1$。于是$\lambda d''(1) = 2 = i(1)$，所以$\mu(1) = 1$作为$\mathbb{Z}/2$中的元素成立。我们需要一个整数$\theta_1$，满足$\varepsilon'\theta_1 = -\mu$，因此任取一个奇数即可，我们取$-1$。结果在
$$ 0 \to \mathbb{Z}^2 \xrightarrow{\ \left(\begin{smallmatrix} 2 & -1 \\ 0 & 2 \end{smallmatrix}\right)\ } \mathbb{Z}^2 \xrightarrow{\ (2 \ \ 1)\ } \mathbb{Z}/4 \to 0 . $$
查验：复合映射把$(a, c)$变为$2(2a - c) + 2c = 4a = 0$。矩阵的行列式为$4$，因此余核有四个元素。第二列给出$e_1 = 2e_2$，所以余核是循环群，生成元为$e_2$。

取$\theta_1 = 0$，或任何偶数时，余核为$\mathbb{Z}/2 \oplus \mathbb{Z}/2$。第五章据此给出扩张的分类。
:::

::: check chk:resl-horseshoe
1. 把$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$画成马蹄形，其中$P' = \mathbb{Z}$位于$0$次。
2. 设$A = A' \oplus A''$。你可以取哪些$\lambda$和$\theta$？
3. 中间一列的是秩$2, 2$，但$\mathbb{Z}/4$有一个秩为$1, 1$的解。哪一项对@sec:resl-comparison的陈述比较了这两个？
:::
