---
title: sl₂-三元组
---

## 李代数中与 sl₂ 同构的副本

::: definition def:sltw-triple (sl₂-三元组)
设$L$是$\mathbb{C}$上的李代数。$L$中的**sl₂三元组**是$L$中的三个元素$(x, t, y)$，且不全为$0$，满足
$$ [t, x] = 2x, \qquad [t, y] = -2y, \qquad [x, y] = t . $$ {#eq:sltw-triple}
:::

::: lean def:sltw-triple
:::

这些是@eq:lalg-sl2-table，其中$e, h, f$的位置分别换成$x, t, y$。所以 sl₂三元组和一个非零同态$\varphi : \mathfrak{sl}_2 \to L$是同一回事，其中$\varphi(e) = x$、$\varphi(h) = t$和$\varphi(f) = y$。$\varphi$的核是$\mathfrak{sl}_2$的理想，且不等于$\mathfrak{sl}_2$；而$\mathfrak{sl}_2$是单的（@thm:lalg-sl2-simple），所以$\varphi$是单射。于是$x$、$t$、$y$线性无关，它们张成的子代数同构于$\mathfrak{sl}_2$。

如果$V$是$L$上的模，那么$\mathfrak{sl}_2$通过$zv = \varphi(z)v$作用在$V$上。因此由@prop:sltw-symmetric可知，$t$在$L$的每个有限维模上都有整数特征值。若$\dim L$有限维，这包括$\operatorname{ad} t$作用在$L$上。

## sl_3 中的两个三元组

::: example ex:sltw-triples-sl3 (索引对处的三元组，以及主三元组)
对$i \ne j$，矩阵单位给出$\mathfrak{sl}_n$中的三元组$(E_{ij}, E_{ii} - E_{jj}, E_{ji})$。对$\mathfrak{sl}_3$中的$i = 1$和$j = 2$，这是
$$ x = E_{12}, \qquad t = \operatorname{diag}(1, -1, 0), \qquad y = E_{21} . $$ {#eq:sltw-root-triple}

矩阵$x' = E_{12} + E_{23}$是幂零的，满足$x'^2 = E_{13} \ne 0$和$x'^3 = 0$。它属于三元组
$$ x' = E_{12} + E_{23}, \qquad t' = \operatorname{diag}(2, 0, -2), \qquad y' = 2E_{21} + 2E_{32} . $$ {#eq:sltw-principal-triple}
确实 $[t', E_{12}] = (2 - 0)E_{12}$ 和 $[t', E_{23}] = (0 + 2)E_{23}$，所以 $[t', x'] = 2x'$，而 $[t', y'] = -2y'$ 也是如此。另外 $[x', y'] = 2(E_{11} - E_{22}) + 2(E_{22} - E_{33}) = t'$，因为 $[E_{12}, E_{32}] = 0$ 和 $[E_{23}, E_{21}] = 0$。
:::

这两个三元组以不同方式作用在自然模$\mathbb{C}^3$上。在@eq:sltw-root-triple下，$t$的特征值是$1, -1, 0$，且$\mathbb{C}^3 = V(1) \oplus V(0)$，其直和项是$\langle \mathbf{e}_1, \mathbf{e}_2 \rangle$和$\langle \mathbf{e}_3 \rangle$。在@eq:sltw-principal-triple下，$t'$的特征值是$2, 0, -2$。向量$\mathbf{e}_1$是权重$2$的本原向量，所以它生成$V(2)$的一个副本，而这就构成了整个$\mathbb{C}^3$。

::: proposition prop:sltw-sl3-restrictions (模$\mathfrak{sl}_3$在两个三元组下的伴随模) {lean="none: a computation with explicit matrices of sl3 and two triples; Mathlib has no such example"}
作为$\mathfrak{sl}_2$上的模，$\mathfrak{sl}_3(\mathbb{C})$的伴随模同构于

1. $V(2) \oplus V(1) \oplus V(1) \oplus V(0)$ 位于三重 @eq:sltw-root-triple 之下；
2. $V(4) \oplus V(2)$ 在三重 @eq:sltw-principal-triple 之下。
:::

::: proof
对对角矩阵$t = \operatorname{diag}(t_1, t_2, t_3)$，有$[t, E_{ij}] = (t_i - t_j)E_{ij}$；对对角矩阵$d$，有$[t, d] = 0$。所以$\operatorname{ad} t$关于由六个矩阵单位$E_{ij}$（$i \ne j$）和两个迹为$0$的对角矩阵构成的基是对角的。其特征值为六个差值$t_i - t_j$，以及$0$各出现两次。

对$t = \operatorname{diag}(1, -1, 0)$，矩阵单位$E_{12}, E_{13}, E_{32}$的权重为$2, 1, 1$，而$E_{21}, E_{31}, E_{23}$的权重为$-2, -1, -1$。所以$n_2 = 1$、$n_1 = 2$和$n_0 = 2$。由@prop:sltw-complete-reducibility可知，该模是不可约模的直和；这一步在第 2.7 节中证明，不需要本节内容。由@eq:sltw-multiplicity得到$a_2 = 1$、$a_1 = 2$和$a_0 = 2 - 1 = 1$。

对$t' = \operatorname{diag}(2, 0, -2)$，矩阵单位$E_{12}, E_{23}, E_{13}$的权重为$2, 2, 4$，它们的转置权重相反。所以$n_4 = 1$、$n_2 = 2$和$n_0 = 2$，并且所有奇数重数都为$0$。这给出$a_4 = 1$、$a_2 = 2 - 1 = 1$和$a_0 = 2 - 2 = 0$。
:::

我们可以在矩阵中看出这些直和项（@fig:sltw-sl3-triples）。在第一部分里，$V(2)$是由这个三元组本身张成的空间。两个$V(1)$的副本分别是$\langle E_{13}, E_{23} \rangle$和$\langle E_{32}, E_{31} \rangle$，即最后一列和最后一行。直和项$V(0)$由$\operatorname{diag}(1, 1, -2)$张成，它和左上角对易。在第二部分里，$V(4)$由本原向量$E_{13}$生成，而$V(2)$是这个三元组张成的空间。@exr:sltw-sl3用这些向量证明了该命题，不需要第 2.7 节。

::: figure fig:sltw-sl3-triples {fig=a9-sltw-sl3-triples width=0.95}
$\mathfrak{sl}_3$的伴随模在这两个三元组下被分成若干条弦。每个点表示一个权重向量。在 (a) 下，各行是$V(2)$、$V(1)$、$V(1)$和$V(0)$。在 (b) 下，各行是$V(4)$和$V(2)$。向量$z$是$\operatorname{diag}(1, 1, -2)$。两种情况下维数都是$8$。
:::

## 每一个幂零元素都位于一个三元组中。

矩阵$e$在$V(m)$上，对角线正上方的元素为$m, m - 1, \dots, 1$，其余位置为$0$。所以它是幂零的，只有一个若尔当块。我们可以反过来看。设$x \ne 0$是$\mathfrak{sl}_n(\mathbb{C})$中的非零幂零矩阵。由若尔当标准形（@thm:jor-existence），$\mathbb{C}^n$是若干子空间的直和，在每个子空间上，$x$有一个块，大小为$d_1, \dots, d_r$。大小为$d$的块与$e$上的$V(d - 1)$相似，因为二者都是只有一个块的幂零矩阵。所以在每个子空间上，我们可以选$t$和$y$，作为矩阵$h$和$f$作用在$V(d_i - 1)$上。它们的迹为$0$，而$(x, t, y)$是$\mathfrak{sl}_n(\mathbb{C})$中的 sl₂三元组。三元组@eq:sltw-principal-triple就是只有一个大小为$3$的块的情形。

雅各布森-莫罗佐夫定理指出，这在每一个半单李代数中都成立。我们不加证明地陈述该定理。

设$L$是$\mathbb{C}$上的半单李代数（见第 3 章的@def:nsol-semisimple；每个有限维单李代数都是半单的），设$x \ne 0$是$L$中使$\operatorname{ad} x$幂零的元素。那么存在$t, y \in L$，使得$(x, t, y)$是 sl₂三元组（[@jacobson1962，第 III 章]）。

::: check chk:sltw-triples
1. 验证 $(E_{13}, E_{11} - E_{33}, E_{31})$ 是 $\mathfrak{sl}_3$ 中的一个 sl₂-三元组。
2. $(2E_{12}, E_{11} - E_{22}, 2E_{21})$是一个 sl₂-三元组吗？哪个倍数的$E_{21}$可以修复它？
3. 设$(x, t, y)$是$L$中的一个 sl₂-三元组，且设$L$是阿贝尔的。这种情况可能吗？
:::
