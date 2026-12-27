---
title: 秩发生跃变
---

## 点的理想

设$k$为一个域，$A = k[x, y]$和$\mathfrak{a} = (x, y)$。我们考察模$\mathfrak{a}$在点$P \in \operatorname{Spec} A$附近的性质。“在点$P$附近”意味着：我们在逆函数$f$（满足$f(P) \ne 0$）之后进行分析。在极限情况下，得到模$\mathfrak{a}_{\mathfrak{p}}$，它是局部环$A_{\mathfrak{p}}$上的模，其中$\mathfrak{p}$是$P$的理想素因子。

由中山引理（@prop:lclz-generators），$\mathfrak{a}_{\mathfrak{p}}$的最少生成元个数等于一个向量空间的维数：
$$ \dim_{\kappa(P)} \mathfrak{a} \otimes_A \kappa(P) = \dim_{\kappa(P)} \mathfrak{a}_{\mathfrak{p}} / \mathfrak{p}\mathfrak{a}_{\mathfrak{p}} . $$ {#eq:qcoh-opening-fibre}
我们来计算它。两个生成元给出满射$A^2 \to \mathfrak{a}$，其中$(a, b) \mapsto ax + by$。若$ax + by = 0$，则因为$x$与$y$互素，$y$整除$a$。于是存在某个$c \in A$，使得$(a, b) = c\,(y, -x)$。我们得到正合列
$$ A \xrightarrow{\ \binom{y}{-x}\ } A^2 \longrightarrow \mathfrak{a} \longrightarrow 0 . $$ {#eq:qcoh-opening-presentation}
与$\kappa(P)$的张量积是右正合的（@thm:tnsm-right-exact）。因此$\mathfrak{a} \otimes \kappa(P)$是矩阵$\binom{y(P)}{-x(P)}$的余核。只要有一个元素不为$0$，该矩阵的秩就是$1$。它在原点处的秩恰好为$0$。因此，@eq:qcoh-opening-fibre中的维数在原点之外为$1$，在原点处为$2$，如@fig:qcoh-opening所示。

原点附近会怎样？在原点之外，$\mathfrak{a}$看起来像如下环：在$D(x)$上我们有$\mathfrak{a}_x = A_x$，其生成元是$x$；在$D(y)$上，元素$y$是生成元。但原点的任何邻域都不能只用一个生成元。对$f$满足$f(0, 0) \ne 0$的某个$\mathfrak{a}_f$，若它只有一个生成元，则会在原点处给出维数至多为$1$的纤维。

::: pitfall pit:qcoh-restriction
向量空间$\mathfrak{a} \otimes \kappa(P)$不是$\mathfrak{a}$在$\kappa(P)$中的像。$\mathfrak{a}$中所有元素在原点处都为0，所以这个像为$0$。但$\mathfrak{a} \otimes \kappa(0) = \mathfrak{a}/\mathfrak{a}^2$以$x, y$为基。该纤维属于模$\mathfrak{a}$，它看不出包含$\mathfrak{a} \subset A$。
:::

同样地，环$M$上的每个模在每个素理想$\mathfrak{p}$处都有纤维$M \otimes \kappa(\mathfrak{p})$。如果维数不跃变，我们期望得到一族向量空间，它在每个点附近看起来像一个乘积。在约化概形上，这一点对有限生成模成立（@thm:qcoh-constant-rank）。要在非仿射概形上陈述这一点，我们需要先引入层。

::: check chk:qcoh-opening
1. 求$k[x, y]$的理想$(x, y^2)$在平面内所有点处纤维的维数。
2. 求理想$(x, xy)$在$k[x, y]$中纤维的维数。
3. 给出一个有限生成$\mathbb{Z}$-模，使得它的纤维在$(2)$处维数为$3$，在$(5)$处维数为$1$，在所有其他点处维数为$1$。
4. 设$\mathfrak{a} \ne 0$是整环的一个非零理想。它在一般点处的纤维维数是多少？
:::
