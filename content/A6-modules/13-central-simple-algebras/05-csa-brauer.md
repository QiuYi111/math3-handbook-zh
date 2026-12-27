---
title: Brauer 群
---

每个中心单代数都是某个中心除代数 $D$ 的 $M_n(D)$。如果我们忽略大小 $n$，张量积在这些除代数上变成一个群运算，即 $k$ 的 Brauer 群。

## Brauer 等价

对于一个代数$A$，矩阵环$M_m(A)$同构于$A \otimes M_m(k)$。由$a \otimes E_{rs} \mapsto aE_{rs}$可知：第$(r, s)$位的元素为$a$的矩阵。分块矩阵给出$M_m(M_r(D)) \cong M_{mr}(D)$。

::: definition def:csa-brauer-equivalence (Brauer 等价)
两个中心单代数$A$和$B$在$k$上**Brauer 等价**，当且仅当存在$m, n \geq 1$，使得$M_m(A) \cong M_n(B)$成立。我们用$[A]$表示$A$的类。
:::

::: lean def:csa-brauer-equivalence
:::

设$A \cong M_r(D)$和$B \cong M_s(D')$，其中除环为$D$和$D'$。若$M_m(A) \cong M_n(B)$，则$M_{mr}(D) \cong M_{ns}(D')$，且由@thm:artw-wedderburn中的唯一性得$D \cong D'$。反之，若$D \cong D'$，则$M_s(A) \cong M_{rs}(D) \cong M_r(B)$。因此，$A$和$B$Brauer 等价，当且仅当它们的除环同构。这表明 Brauer 等价是等价关系，且每一类中恰含一个除环（在同构意义下）。例如，$[M_n(k)] = [k]$和$[M_n(\mathbb{H})] = [\mathbb{H}]$。

::: theorem thm:csa-brauer-group (Brauer 群) {lean="none: Mathlib has the Brauer group only as a set of classes with no group law"}
$k$上的中心单代数的类构成一个阿贝尔群$\operatorname{Br}(k)$，其运算为
$$ [A][B] = [A \otimes B], \qquad 1 = [k], \qquad [A]^{-1} = [A^{\mathrm{op}}] . $$
:::

我们称$\operatorname{Br}(k)$为$k$的**Brauer 群**，名称源自 Brauer 1929 年的论文[@brauer1929]。

::: proof
由@thm:csa-tensor可知，代数$A \otimes B$是中心单的。乘积是良定义的：若$M_m(A) \cong M_{m'}(A')$，则
$$ M_m(A \otimes B) \cong M_m(k) \otimes A \otimes B \cong M_m(A) \otimes B \cong M_{m'}(A') \otimes B \cong M_{m'}(A' \otimes B) , $$
对$B$同理。由@lem:csa-commuting可知，映射$(a \otimes b) \otimes c \mapsto a \otimes (b \otimes c)$、$a \otimes b \mapsto b \otimes a$和$a \otimes 1 \mapsto a$是代数同构；它们作为向量空间的映射是双射，所以它们也是双射。因此乘法结合且交换，且$[k]$是单位元。由@prop:csa-opposite得$[A][A^{\mathrm{op}}] = [M_N(k)] = [k]$。
:::

@fig:csa-brauer展示$\mathbb{R}$上这两类中的代数。

**代数闭域。** 若$k$是代数闭域，则由@cor:artw-closed的证明可知，$k$是$k$上唯一的除环。所以$\operatorname{Br}(k) = 0$。例如$\operatorname{Br}(\mathbb{C}) = 0$。

**四元数代数。** 在$(a, b)_k$中，由@prop:csa-quaternion-norm可知，共轭映射$x \mapsto \bar x$是同构$(a, b)_k \to (a, b)_k^{\mathrm{op}}$。因此$[(a, b)_k]^{-1} = [(a, b)_k]$，且每个四元数代数在$\operatorname{Br}(k)$中的阶为$1$或$2$。其阶为$1$当且仅当$(a, b)_k \cong M_2(k)$。

## 弗罗贝尼乌斯定理

在下一个定理中，$D$不必是$\mathbb{R}$上的中心代数。

::: theorem thm:csa-frobenius (弗罗贝尼乌斯定理) {lean="none: Frobenius' theorem on real division algebras is not in Mathlib"}
每个$\mathbb{R}$上的除环都同构于$\mathbb{R}$、$\mathbb{C}$或$\mathbb{H}$。
:::

第11章在@sec:artw-artin-wedderburn中陈述过它，弗罗贝尼乌斯于1878年证明了它[@frobenius1878]。证明在$D$中找出纯四元数。

::: proof
**每个元素是实数，或次数为$2$。** 设$x \in D$。环$\mathbb{R}[x]$是交换的、无零因子的、有限维的，所以它是域，正如@cor:artw-closed的证明中那样。因此$x$在$\mathbb{R}$上的极小多项式不可约。由代数基本定理，它的次数为$1$或$2$（@sec:irrt-eisenstein）。

**集合$V$。** 设$V = \{ x \in D : x^2 \in \mathbb{R} \text{ and } x^2 \leq 0 \}$。若$x \notin \mathbb{R}$，则它的极小多项式为$t^2 + \beta t + \gamma$，其中$\beta^2 < 4\gamma$。于是$y = x + \beta/2$满足$y^2 = \beta^2/4 - \gamma < 0$，所以$y \in V$。又有$\mathbb{R} \cap V = 0$。因此$D = \mathbb{R} + V$；只要$V$是子空间，这个和就是直和。

**$V$是子空间。** 它对实数倍封闭。设$x, y \in V$线性无关。则$1, x, y$线性无关。事实上，否则$y = \alpha + \beta x$。若$\beta = 0$，则$y \in \mathbb{R} \cap V = 0$。若$\beta \neq 0$，则$y^2 = \alpha^2 + 2\alpha\beta x + \beta^2 x^2$推出$\alpha = 0$。两者都与$x$和$y$的线性无关性矛盾。现在$x + y \notin \mathbb{R}$且$x - y \notin \mathbb{R}$，所以$(x + y)^2 = p(x + y) + q$且$(x - y)^2 = r(x - y) + s$，其中$p, q, r, s \in \mathbb{R}$。两式左边之和为$2x^2 + 2y^2 \in \mathbb{R}$。因此$(p + r)x + (p - r)y \in \mathbb{R}$，从而$p = r = 0$。于是$(x + y)^2 = q$。若$q \geq 0$，则$(x + y - \sqrt q)(x + y + \sqrt q) = 0$，所以$x + y = \pm\sqrt q \in \mathbb{R}$，这是错误的。因此$q < 0$且$x + y \in V$。

**内积。** 对$x, y \in V$，有$xy + yx = (x + y)^2 - x^2 - y^2 \in \mathbb{R}$。因此$\langle x, y \rangle = -\frac{1}{2}(xy + yx)$是$V$上的对称双线性型，且对$x \neq 0$有$\langle x, x \rangle = -x^2 > 0$。$V$中的正交元素反交换。

**三种情形。** 若$V = 0$，则$D = \mathbb{R}$。若$\dim V = 1$，则$V = \mathbb{R}i$，其中$i^2 = -1$，且$D \cong \mathbb{C}$。设$\dim V \geq 2$，取正交归一的$i, j \in V$。则$i^2 = j^2 = -1$且$ji = -ij$，所以@lem:csa-quaternion-maps给出同态$\mathbb{H} = (-1, -1)_{\mathbb{R}} \to D$。它是单射，因为$\mathbb{H}$是单的。它的像以$1, i, j, ij$为基；其中$ij \in V$与$i$和$j$正交，因为$(ij)^2 = -1$，$i(ij) = -j = -(ij)i$，对$j$同理。假设有$e \in V$满足$e \neq 0$，且与$i$、$j$、$ij$都正交。则$e$与$i$和$j$都反交换，所以$e(ij) = -iej = (ij)e$。它也与$ij$反交换，所以$2e(ij) = 0$，从而$e = 0$。因此$V$以$i, j, ij$为基，且$D \cong \mathbb{H}$。
:::

## 实数的 Brauer 群

由@thm:csa-frobenius可知，$\mathbb{R}$上的中心除环是$\mathbb{R}$和$\mathbb{H}$。域$\mathbb{C}$不是$\mathbb{R}$上的中心代数。因此$\operatorname{Br}(\mathbb{R})$有两个元素，$[\mathbb{R}]$和$[\mathbb{H}]$，且
$$ \operatorname{Br}(\mathbb{R}) \cong \mathbb{Z}/2 . $$ {#eq:csa-br-r}
关系$[\mathbb{H}]^2 = 1$说明$\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H} \cong M_4(\mathbb{R})$。由于$x \mapsto \bar x$是同构$\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$，@prop:csa-opposite具体给出这个同构：$p \otimes q$映到$\mathbb{H} = \mathbb{R}^4$上的实线性映射$x \mapsto px\bar q$。

::: figure fig:csa-brauer {fig=a6-csa-brauer width=0.95}
$\mathbb{R}$上的中心单代数（按同构分类），分两行排列。类$[\mathbb{R}]$含$M_n(\mathbb{R})$，维数为$n^2$；类$[\mathbb{H}]$含$M_n(\mathbb{H})$，维数为$4n^2$。张量积对应$\mathbb{Z}/2$中类的相加：$\mathbb{H} \otimes \mathbb{H} \cong M_4(\mathbb{R})$。
:::

一个实中心单代数是$M_n(\mathbb{R})$或$M_n(\mathbb{H})$。实四元数代数$(a, b)_{\mathbb{R}}$在$a < 0$和$b < 0$时为$\mathbb{H}$，否则为$M_2(\mathbb{R})$（@exr:csa-real-quaternions）。

::: check chk:csa-brauer
1. $\operatorname{Br}(\mathbb{R})$中的哪一类包含$\mathbb{H} \otimes \mathbb{H} \otimes \mathbb{H}$，它的维数是多少？
2. 为什么$\mathbb{C}$不在$\operatorname{Br}(\mathbb{R})$中？
3. $M_2(\mathbb{H}) \cong M_4(\mathbb{R})$？
:::
