---
title: 推论
---

我们把韦伊定理应用于$\mathfrak{gl}(V)$以及由一个导数构造出的模。

## 矩阵的元素位于$L$

::: proposition prop:ssla-parts-in-l (矩阵的元素位于$L$) {lean="none: needs the abstract Jordan decomposition, which Mathlib does not have"}
设$V$是$\mathbb{C}$上的有限维空间，设$L \subseteq \mathfrak{gl}(V)$是半单子代数。设$x \in L$在$V$上具有乔丹-切瓦利分解$x = s + n$。则$s, n \in L$。因此$x_s = s$且$x_n = n$。
:::

::: proof
设$M$为所有$y \in \mathfrak{gl}(V)$所构成的空间，具有两个性质：

1. $[y, L] \subseteq L$;
2. 对于每一个$L$-子模$W$ of $V$，$yW \subseteq W$和$\operatorname{tr}(y|_W) = 0$。

首先，$L \subseteq M$。对于$y \in L$而言，仅需证明迹。它等于$0$，因为$L = [L, L]$（@cor:kill-ideals），且在$W$上的交换子的迹为$0$。

其次，$s, n \in M$。由@eq:ssla-ad-parts可知，$\operatorname{ad} s$和$\operatorname{ad} n$是$\operatorname{ad} x$在$\mathfrak{gl}(V)$上的部分。因此它们是关于$\operatorname{ad} x$的多项式，并将$L$映射到$L$。此外，$s$和$n$是关于$x$的多项式，因此它们将每一个$W$映射到$W$。算子$n|_W$是幂零的，其迹为$0$。所以$\operatorname{tr}(s|_W) = \operatorname{tr}(x|_W) - \operatorname{tr}(n|_W) = 0$。

第三，$M = L$。性质1给出$[L, M] \subseteq L \subseteq M$，所以$M$在括号运算下是$L$-模，且$L$是子模。由@thm:ssla-weyl知，$M = L \oplus N$带有子模$N$。于是$[L, N] \subseteq L \cap N = 0$。令$y \in N$，并令$W$是$V$的一个不可约子模。算子$y|_W$与$L$可交换。$y|_W$的特征子空间是子模，因此$y|_W$是一个数。其迹为$0$，所以$y|_W = 0$。由@thm:ssla-weyl知，$V$是若干不可约子模的和。因此$y = 0$，$N = 0$和$M = L$。

所以$s$和$n$位于$L$中。根据@eq:ssla-ad-parts后的说明，它们是$x_s$和$x_n$。
:::

该命题在其他代数中可能不成立。在@ex:ssla-line-types中，由$I + E_{12}$张成的直线不包含部分$I$和$E_{12}$。

## 表示保持分解

::: theorem thm:ssla-preserve-jordan (表示保持各部分) {lean="none: needs the abstract Jordan decomposition and Weyl's theorem, which Mathlib does not have"}
设$L$是$\mathbb{C}$上的半单李代数，$\varphi : L \to \mathfrak{gl}(V)$是有限维表示。对每个$x \in L$，算子$\varphi(x)$的可对角化部分是$\varphi(x_s)$，幂零部分是$\varphi(x_n)$。
:::

::: proof
设 $L' = \varphi(L)$。若 $L' = 0$，所有算子都是 $0$。设 $L' \neq 0$。则 $L' \cong L/\ker \varphi$是半单的（@cor:kill-ideals）。

我们首先证明$\varphi(x) = \varphi(x_s) + \varphi(x_n)$是$L'$中的抽象乔丹分解。对于$y, z \in L$，有$\operatorname{ad} \varphi(y)(\varphi(z)) = \varphi([y, z])$。因此，$\varphi$将$\operatorname{ad} x_s$的特征向量映射到$0$，或映射到$\operatorname{ad} \varphi(x_s)$在$L'$上的特征向量。$\operatorname{ad} x_s$的特征向量张成$L$，所以它们的像张成$L'$，故$\operatorname{ad} \varphi(x_s)$在$L'$上可对角化。同样地，$(\operatorname{ad} x_n)^k = 0$给出$(\operatorname{ad} \varphi(x_n))^k = 0$在$L'$上的作用。此外，$[\varphi(x_s), \varphi(x_n)] = \varphi([x_s, x_n]) = 0$成立。@thm:ssla-abstract-jordan中的唯一性证明了该结论。

由关于$L' \subseteq \mathfrak{gl}(V)$的@prop:ssla-parts-in-l可知，作为$V$上的算子，$\varphi(x)$的抽象分部分就是它自身的分部分。
:::

所以本章第一个问题的答案是肯定的。半单元素在每一个有限维模上都是可对角化算子，ad-幂零元素则都是幂零算子。我们可以在任意忠实模上检验$x$的类型，例如$\mathfrak{sl}_n$上的$\mathbb{C}^n$。

::: corollary cor:ssla-integer-eigenvalues (整数特征值) {lean="none: needs Weyl's theorem and the modules of sl2, which Mathlib does not have"}
设$L$是$\mathbb{C}$上的李代数，其中有元素$e, h, f$，满足$[h, e] = 2e$、$[h, f] = -2f$和$[e, f] = h$。在每一个有限维$L$-模$V$上，$h$可对角化，且特征值都是整数。特征值$a$和$-a$对应的特征子空间维数相同。
:::

::: proof
这三个元素确定一个同态$\mathfrak{sl}_2(\mathbb{C}) \to L$，所以$V$是$\mathfrak{sl}_2$-模。由@thm:ssla-weyl可知，它是不可约模的直和；由@thm:sltw-classification可知，其中每个不可约模都是$V(m)$。在$V(m)$上，元素$h$是对角的，特征值为$m, m - 2, \dots, -m$，每个恰好出现一次。
:::

## 怀特海德引理

$L$的导子是一个线性映射$\delta : L \to L$，满足$\delta([x, y]) = [x, \delta(y)] - [y, \delta(x)]$。用这种形式，我们可以把第二个$L$换成任意模。

::: proposition prop:ssla-whitehead (怀特海德第一引理) {lean="none: Mathlib has no Lie algebra cohomology in degree one with the Casimir element"}
设$L$是$\mathbb{C}$上的半单李代数，$V$是有限维$L$-模。设$\delta : L \to V$是如下线性映射：
$$ \delta([x, y]) = x\delta(y) - y\delta(x) \quad \text{for all } x, y \in L . $$ {#eq:ssla-cocycle}
则存在向量$v \in V$，对所有$x \in L$都有$\delta(x) = xv$。
:::

::: proof
在空间$E = V \oplus \mathbb{C}$上，让$x \in L$作用于
$$ x(u, t) = (xu + t\delta(x), 0) . $$
这是一个模：$x(y(u, t)) - y(x(u, t))$等于$([x, y]u + t(x\delta(y) - y\delta(x)), 0)$，而由@eq:ssla-cocycle可知它等于$[x, y](u, t)$。空间$V \oplus 0$是余维数为$1$的子模。由@lem:ssla-codim-one可知，它有一个平凡补空间。这个补空间是由基向量$(u, 1)$张成的直线。对每个$x$都有$0 = x(u, 1) = (xu + \delta(x), 0)$。所以$\delta(x) = -xu$，而$v = -u$就是我们需要的向量。
:::

满足@eq:ssla-cocycle的线性映射称为从$L$到$V$的导子；若$x \mapsto xv$，则称为内导子（@fig:ssla-whitehead）。当$V = L$时，该命题就是@thm:kill-derivations-inner。

::: figure fig:ssla-whitehead {fig=a9-ssla-whitehead width=0.8}
从$\mathfrak{sl}_2$到$V(1)$的导子$\delta$满足$\delta(e) = v_0$、$\delta(h) = -v_1$和$\delta(f) = 0$。一个向量就给出了这三个值：$\delta(x) = xv_1$。该命题说明，每个导子都有这种形式。
:::

::: example ex:ssla-whitehead (非内导子)
设$L = \mathbb{C}x$的维数为$1$，$V = \mathbb{C}$是平凡模，且$\delta(x) = 1$。则@eq:ssla-cocycle成立，因为两边都是$0$。但对每个$v \in V$都有$xv = 0$，所以$\delta$不是内导子。证明中的模$E$是$\mathbb{C}^2$，$x$通过$E_{12}$作用，也就是@ex:ssla-line-types中的第二个模。
:::

## 同型分量

由@thm:ssla-weyl可知，$\mathfrak{sl}_2$在$\mathbb{C}$上的模$V$是模$V(m)$的直和。设$n_m$是其中同构于$V(m)$的直和项的个数。对$a \in \mathbb{Z}$，令$V_a$为$h$对应特征值$a$的特征子空间。当$m \ge 0$时，直和项$V(l)$具有特征值$m$当且仅当$l \ge m$且$l - m$为偶数。因此，具有$m$但不具有$m + 2$的直和项就是$V(m)$，并且
$$ n_m = \dim V_m - \dim V_{m+2} \quad \text{for } m \ge 0 . $$ {#eq:ssla-multiplicity}
所以这些数$n_m$与直和项的选取无关。所有同构于$V(m)$的子模之和，是A6的同型分量（@def:ssm-isotypic）。由@ex:ssla-casimir-sl2可知，它是$ef + \tfrac12h^2 + fe$对应特征值$\tfrac12m(m + 2)$的特征子空间。

::: example ex:ssla-isotypic (代数$\mathfrak{sl}_3$作为$\mathfrak{sl}_2$的模)
将$\mathfrak{sl}_2$置于$\mathfrak{sl}_3$的左上角，伴随$h = E_{11} - E_{22}$。它通过括号作用于$\mathfrak{sl}_3$。$h$在$E_{12}$上的特征值是$2$，在$E_{13}$和$E_{32}$上的特征值是$1$，在对角矩阵上的特征值是$0$，在$E_{23}$和$E_{31}$上的特征值是$-1$，在$E_{21}$上的特征值是$-2$。因此，$V_2$、$V_1$、$V_0$的维数分别是$1$、$2$、$2$。由@eq:ssla-multiplicity、$n_2 = 1$、$n_1 = 2$和$n_0 = 2 - 1 = 1$，以及
$$ \mathfrak{sl}_3 \cong V(2) \oplus V(1) \oplus V(1) \oplus V(0) . $$
直和项$V(2)$就是角本身，而$V(0)$由$\operatorname{diag}(1, 1, -2)$张成。两个模$V(1)$分别是$E_{13}, E_{23}$的张成和$E_{31}, E_{32}$的张成。它们构成一个同型分量，维数为$4$（@fig:ssla-isotypic）。
:::

::: figure fig:ssla-isotypic {fig=a9-ssla-isotypic width=0.9}
角模$\mathfrak{sl}_2$的模$\mathfrak{sl}_3$。各列是$h$的特征值，每个圆点代表一个基向量，其中$z = \operatorname{diag}(1, 1, -2)$。三块阴影分别是$V(2)$、$V(1)$和$V(0)$对应的同型分量，维数分别为$3$、$4$和$1$。
:::

::: example ex:ssla-isotypic-sl3 (两个$\mathfrak{sl}_3$模块)
设$V = \mathbb{C}^3$，且$L = \mathfrak{sl}_3(\mathbb{C})$。由@ex:ssla-casimir-tensor可知，Casimir 元素把$V \otimes V$分成对称张量（维数为$6$）和反对称张量（维数为$3$）。反对称张量是不可约的。事实上，设$W$是子模。对角矩阵在$e_i \otimes e_j - e_j \otimes e_i$上有三组不同的特征值系统，所以$W \neq 0$包含其中一个向量，而$E_{kl}$把它送到其余向量。

对称张量也是不可约的。在$i \le j$下，$e_i \otimes e_j + e_j \otimes e_i$的六组特征值系统互不相同，所以子模$W \neq 0$包含其中一个向量。由$e_i \otimes e_j + e_j \otimes e_i$和$i \neq j$，矩阵$E_{ij}$给出$2e_i \otimes e_i$。由$e_i \otimes e_i$，矩阵$E_{ki}$依次给出其余所有向量。所以$V \otimes V$是两个互不同构的不可约模的直和，每个都是同型分量。同理可得$V \otimes V^* \cong \mathfrak{sl}_3 \oplus \mathbb{C}$。
:::

::: check chk:ssla-consequences
1. 设$x \in \mathfrak{sl}_n(\mathbb{C})$是幂零矩阵。$x \otimes 1 + 1 \otimes x$在$\mathbb{C}^n \otimes \mathbb{C}^n$上是否幂零？给出两个理由。
2. 在$\mathfrak{sl}_2$的模$V$上，元素$h$的特征值为$3, 1, 1, 1, -1, -1, -1, -3$。求各直和项。
3. 设$\delta(x) = xv$，且对所有$x \in L$也有$\delta(x) = xv'$。关于$v - v'$你能得到什么？
:::
