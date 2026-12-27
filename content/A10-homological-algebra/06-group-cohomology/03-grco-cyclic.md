---
title: 循环群和自由群
---

## 两个交替的映射

设$G = C_n$是阶为$n$的循环群，生成元为$s$。在$\mathbb{Z}[G]$中取元素
$$ s - 1 \qquad \text{and} \qquad N = 1 + s + s^2 + \cdots + s^{n-1} , $$
所以 $(s - 1)N = s^n - 1 = 0$。元素 $N$是*范数元素*。它作用于每一个 $G$-模。@fig:grco-cyclic展示了 $n = 6$的两个映射。

::: figure fig:grco-cyclic {fig=a10-grco-cyclic width=0.95}
$\mathbb{Z}[C_6]$上的两个映射，其中的$s$的幂作用在六边形上。左图：$s - 1$把一个顶点送到下一个顶点减去自身，所以像的和是$0$。右图：$N$把每个顶点送到所有顶点之和。一个映射把某元素送到$0$，当且仅当它是另一个映射的像。
:::

::: theorem thm:grco-cyclic (循环群的上同调)
设$G = C_n = \langle s \rangle$。复形
$$ \cdots \xrightarrow{\ N\ } \mathbb{Z}[G] \xrightarrow{\ s-1\ } \mathbb{Z}[G] \xrightarrow{\ N\ } \mathbb{Z}[G] \xrightarrow{\ s-1\ } \mathbb{Z}[G] \xrightarrow{\ \varepsilon\ } \mathbb{Z} \to 0 $$ {#eq:grco-periodic}
是精确的。对每个$G$-模$A$，令${}_NA = \{a \in A : Na = 0\}$。对$i \geq 1$
$$ H^{2i-1}(G, A) \cong {}_NA/(s-1)A , \qquad H^{2i}(G, A) \cong A^G/NA , $$
$$ H_{2i-1}(G, A) \cong A^G/NA , \qquad H_{2i}(G, A) \cong {}_NA/(s-1)A . $$
:::

::: proof
设 $x = \sum x_i s^i \in \mathbb{Z}[G]$。则 $sx = x$ 当且仅当所有 $x_i$ 相等，即当 $x = x_0N$ 成立时。因此，$s - 1$ 的核是 $N$ 的像。接下来，$Nx = \varepsilon(x)N$。所以 $N$ 的核是 $I_G$，即 $\varepsilon$ 的核。它由元素 $s^i - 1$ 张成，而每个元素都是 $s - 1$ 的倍数。因此，$I_G$ 是 $s - 1$ 的像，复形是精确的。

应用$\operatorname{Hom}_G(-, A)$。由于$\operatorname{Hom}_G(\mathbb{Z}[G], A) = A$，我们得到一个始于第$0$度的复形$A \xrightarrow{s-1} A \xrightarrow{N} A \xrightarrow{s-1} \cdots$。$s - 1$在$A$上的核是$A^G$。这给出了上同调。对于同调，应用$- \otimes_G A$。该复形是$\cdots \xrightarrow{N} A \xrightarrow{s^{-1}-1} A$，因为$s$从右边作用为$s^{-1}$。元素$s^{-1} - 1 = -s^{-1}(s - 1)$的核与像同于$s - 1$。
:::

::: lean thm:grco-cyclic
:::

当$n = 2$和$A$用$s$表示时，这就是复形@eq:drvf-c2-complex。因此，第四章的群$T^1(A)$是$H^1(C_2, A)$，@sec:grco-opening的群$T^2(A)$是$H^2(C_2, A)$。

::: example ex:grco-cyclic (循环群的三个模)
1. *平凡模 $\mathbb{Z}$.* 这里 $s - 1 = 0$ 和 $N = n$。所以 $H^0 = \mathbb{Z}$、$H^{2i-1}(C_n, \mathbb{Z}) = 0$ 和 $H^{2i}(C_n, \mathbb{Z}) = \mathbb{Z}/n$。在上同调中 $H_{2i-1} = \mathbb{Z}/n$ 和 $H_{2i} = 0$ 对于 $i \geq 1$。
2. *符号模。* 设$C_2$按$s = -1$作用于$\mathbb{Z}^-$。则$s - 1 = -2$和$N = 0$。所以$H^0 = 0$，$H^{2i-1}(C_2, \mathbb{Z}^-) = \mathbb{Z}/2$和$H^{2i}(C_2, \mathbb{Z}^-) = 0$。
3. *平凡模$\mathbb{F}_p$，当$p$整除$n$时。* 两个映射都是$0$，所以对所有$i \geq 0$有$H^i(C_n, \mathbb{F}_p) \cong \mathbb{F}_p$。
:::

$C_n$的上同调不会终止。因此，当$n \geq 2$时，$\mathbb{Z}$在$\mathbb{Z}[C_n]$上没有有限长的投射分解。接下来的群则相反。

## 自由群

::: theorem thm:grco-free (自由群的上同调) {lean="none: the proof is long and is left to a later pass"}
设$F$是集合$S$上的自由群。则$I_F$是自由$F$-模，其基为所有满足$s \in S$的$s - 1$。所以
$$ 0 \to \bigoplus_{s \in S} \mathbb{Z}[F] \, e_s \xrightarrow{\ d\ } \mathbb{Z}[F] \xrightarrow{\ \varepsilon\ } \mathbb{Z} \to 0 , \qquad d(e_s) = s - 1 , $$ {#eq:grco-free}
是一个自由分解，对所有$n \geq 2$和所有$A$都有$H^n(F, A) = 0$和$H_n(F, A) = 0$，且$H^1(F, A)$是$A \to \prod_{s \in S} A$的余核，$a \mapsto (sa - a)_s$。
:::

::: proof
*交叉同态在$S$上可以自由取值的。* 设$A$是$F$-模，并为每个$s \in S$选取$a_s \in A$。在半直积$A \rtimes F$中，乘法为$(a, g)(b, h) = (a + gb, gh)$。映射$g \mapsto (f(g), g)$是同态当且仅当$f$是交叉同态。由$F$（@thm:pres-universal）的普遍性质，存在唯一的同态$F \to A \rtimes F$满足$s \mapsto (a_s, s)$。它的第二个坐标是固定$S$的同态，所以就是$g \mapsto g$。因此，存在唯一的交叉同态$f$，使得对所有$s \in S$都有$f(s) = a_s$。

*基。* 由@lem:grco-crossed知，对每个$A$及每种$a_s$的选法，存在唯一的$F$-模同态$\varphi\colon I_F \to A$，满足$\varphi(s - 1) = a_s$。取$A = \bigoplus \mathbb{Z}[F]e_s$和$a_s = e_s$。得到$\varphi$，且满足$\varphi(s - 1) = e_s$。$\varphi$与$d$的复合固定所有$e_s$和所有$s - 1$。因此$\varphi d = 1$，且由$A = I_F$的唯一性得$d\varphi = 1$。所以$d$是映到$I_F$上的同构，且@eq:grco-free是正合的。现在@eq:grco-resolution给出这些群。
:::

这个分解是$F$（@fig:grco-tree）的凯莱图。$F$的元素是顶点，它们是$\mathbb{Z}[F]$的基。元素$ge_s$是从$g$到$gs$的边，而$d(ge_s) = gs - g$是该边的终点减去起点。一条没有重复边的闭路会给出$d$的核中的一个元素。因此，正合列说明该图是一棵树。

::: figure fig:grco-tree {fig=a10-grco-tree width=0.95}
自由群在$a$和$b$上的凯莱图，截到长度$3$的词。顶点是$\mathbb{Z}[F]$的一个基，边是$\mathbb{Z}[F]e_a \oplus \mathbb{Z}[F]e_b$的一个基。该图没有闭路，因此$d$是单射。彩色路径把$aba^{-1} - 1$表示为边的组合。
:::

对于生成元为$s$的$F = \mathbb{Z}$，该定理给出$H^0(\mathbb{Z}, A) = A^{\mathbb{Z}}$和$H^1(\mathbb{Z}, A) = A/(s-1)A$。映射$s - 1$的核与余核就是全部上同调。

@fig:grco-tree中的彩色路径用到交叉同态$\varphi$。元素$aba^{-1} - 1$是$(a - 1) + a(b - 1) - aba^{-1}(a - 1)$，每个字母对应一项。这类和式中$s - 1$的系数称为该词的福克斯导数。

::: check chk:grco-cyclic
1. 求对所有$n$的$H_n(C_2, \mathbb{Z}^-)$。
2. 设$C_3$按乘以$\zeta_3$作用于$A = \mathbb{Z}[\zeta_3]$。求对所有$n$的$H^n(C_3, A)$。
3. 使用@thm:grco-free证明自由群中除了$1$外，不存在有限阶元素。
:::
