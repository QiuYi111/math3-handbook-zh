---
title: 表示与特征
---

本章中$dg$是紧群$G$的哈尔测度，总质量为$1$（@thm:lhaa-haar）。若未另作说明，向量空间都是复向量空间，且标量积对第二个变量线性。

::: definition def:sutw-representation (连续表示)
设$G$为李群，$V$为有限维的实或复向量空间。$G$在$V$上的**连续表示**是从$G$到$GL(V)$的连续同态。我们用$gv$表示$v \in V$在$g \in G$下的像。

若$V$是无限维的希尔伯特空间，则每个$g$必须以有界线性算子作用，具有$(gh)v = g(hv)$和$ev = v$。从$G$到$V$的映射$g \mapsto gv$对每个$v \in V$必须是连续的。
:::

::: lean def:sutw-representation
:::

在有限维情况下，每个$v$的条件与第一个条件相同：把它应用到一组基向量上即可。本章中每个表示都是有限维的，第6.6节和第6.7节中的函数空间除外。

两个表示之间的线性映射$A \colon V \to W$是一个[$G$-映射]{.idx}，如果对所有$g$和$v$都有$A(gv) = g(Av)$。如果存在双射的$G$-映射，则两个表示同构。不变子空间和不可约表示的定义见@sec:lhaa-averaging。如果$G$是紧的，那么$V$有不变标量积（@thm:lhaa-averaging），且$V$是不可约表示的直和（@cor:lhaa-complete-reducibility）。

由$V$和$W$我们可以构造新的表示。在$V \oplus W$上，群在两部分的每一部分上作用。在张量积和对偶空间上，它分别通过$g(v \otimes w) = gv \otimes gw$和$(g\varphi)(v) = \varphi(g^{-1}v)$作用，在线性映射$A \colon V \to W$上通过$gAg^{-1}$作用。取逆使第二条规则成为同态。对称幂$\operatorname{Sym}^2 V$和外幂$\Lambda^2 V$是$V \otimes V$的两个投影$\frac12(1 \pm s)$的像，其中$s(v \otimes w) = w \otimes v$。同样地，$\operatorname{Sym}^n V$是$V^{\otimes n}$中被所有置换固定的部分。由于$s$是$G$-映射，$V \otimes V = \operatorname{Sym}^2 V \oplus \Lambda^2 V$也是一个表示。

::: proposition prop:sutw-schur (舒尔引理)
设$V$和$W$是$G$的有限维不可约复表示。

1. 一个$G$-映射$A \colon V \to W$是$0$或双射。
2. 一个$G$-映射$A \colon V \to V$是$c \cdot 1$，其中$c \in \mathbb{C}$是一个数。
:::

::: proof
映射$A$的核与像都是不变的。若$A \ne 0$，则核是$0$，像是$W$。在第2部分中，设$c$是$A$的一个特征值。那么$A - c \cdot 1$是一个不是双射的$G$-映射，所以由第1部分可知它是$0$。
:::

::: lean prop:sutw-schur
:::

这是群的舒尔引理。若$V = V_1 \oplus \dots \oplus V_r$，其中$V_i$不可约，且$W$不可约，则$G$-映射$W \to V$构成一个空间，其维数等于与$W$同构的$V_i$的个数。因此这个数只依赖于$V$。我们称它为$W$在$V$中的重数。

::: lemma lem:sutw-orthogonal (正交分解) {lean="none: this library has not stated it yet"}
设$U$和$W$都是带不变标量积的表示$V$的不可约子空间，其中$V$可以是希尔伯特空间，而$U$和$W$维数有限。若$U$和$W$不同构，则$U \perp W$。
:::

::: proof
到$W$上的正交投影是一个$G$-映射，因为$W$和$W^\perp$都是不变的。由@prop:sutw-schur可知，它在$U \to W$上的限制是$0$。
:::

::: definition def:sutw-character (特征)
设$V$是$G$的一个有限维的复连续表示。连续表示$V$的**特征**是函数$\chi_V \colon G \to \mathbb{C}$，其中$\chi_V(g)$是$g$在$V$上的迹。
:::

::: lean def:sutw-character
:::

特征函数是连续的，$\chi_V(e) = \dim V$，且$\chi_V(hgh^{-1}) = \chi_V(g)$。具有最后这一性质的函数称为[类函数]{.idx}。同构的表示有相同的特征。由分块矩阵的迹得到
$$ \chi_{V \oplus W} = \chi_V + \chi_W , \qquad \chi_{V \otimes W} = \chi_V\chi_W , \qquad \chi_{V^*}(g) = \chi_V(g^{-1}) . $$ {#eq:sutw-character-rules}

设$G$为紧致的。在关于不变标量积的正交基中，每个$g$是酉矩阵，因此可对角化，其特征值为$\lambda_1, \dots, \lambda_n$，模长为$1$。所以$\chi_{V^*} = \overline{\chi_V}$。$g$的特征值为$\lambda_i\lambda_j$，在$\operatorname{Sym}^2 V$上具有$i \le j$，在$\Lambda^2 V$上具有$i < j$。因此
$$ \chi_{\operatorname{Sym}^2 V}(g) = \tfrac12\big( \chi_V(g)^2 + \chi_V(g^2) \big) , \qquad \chi_{\Lambda^2 V}(g) = \tfrac12\big( \chi_V(g)^2 - \chi_V(g^2) \big) . $$ {#eq:sutw-squares}

::: example ex:sutw-circle (圆周群)
设$G = U(1)$为圆群。若$V$不可约，则每个$g$本身就是$G$-映射，因为$G$是交换的。因此$g$按标量作用，且$\dim V = 1$。连续同态$U(1) \to \mathbb{C}^\times$是形如$e^{it} \mapsto e^{ikt}$的映射，其中$k \in \mathbb{Z}$：一参数群$t \mapsto e^{ct}$的周期恰好是$2\pi$，当且仅当$c \in i\mathbb{Z}$。
:::

::: pitfall pit:sutw-real (实空间)
@prop:sutw-schur的第二部分对实向量空间而言是错误的。平面的旋转作用于$\mathbb{R}^2$，且该表示不可约。但每一个旋转都与其他旋转可交换。在复化空间$\mathbb{C}^2$中，它们有共同的特征向量$(1, \pm i)$，因此$\mathbb{C}^2$分解。
:::

::: check chk:sutw-representations
1. 设$SO(3)$作用于$V = \mathbb{C}^3$。转角为$\theta$的旋转下，$\chi_V$是多少？$\chi_{V \otimes V}$又是多少？
2. 证明线性映射$V \to W$上的$A \mapsto gAg^{-1}$与$V^* \otimes W$同构。
3. 设$V$不可约。有多少个$G$-映射$V \oplus V \to V \oplus V$？这个空间的维数是多少？
:::
