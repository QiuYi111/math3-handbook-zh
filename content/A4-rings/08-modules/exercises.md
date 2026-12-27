---
title: 练习
---

::: exercise exr:modh-modules-or-not {level=1}
哪些是模？为每个答案给出理由。

1. $\mathbb{R}$在$\mathbb{Q}$上，乘法为$\mathbb{R}$的乘法。
2. $\mathbb{Z}$在$\mathbb{Q}$上，乘法为$\mathbb{Q}$的乘法。
3. $\mathbb{Z}/2$在$\mathbb{Z}/4$上，乘法定义为$(a + 4\mathbb{Z})(b + 2\mathbb{Z}) = ab + 2\mathbb{Z}$。
4. $\mathbb{Z}/4$在$\mathbb{Z}/2$上，乘法定义为$(a + 2\mathbb{Z})(b + 4\mathbb{Z}) = ab + 4\mathbb{Z}$。
:::

::: exercise exr:modh-submodules-z12 {level=1}
1. 列出 $\mathbb{Z}/12$作为 $\mathbb{Z}$-模的子模，并按包含关系绘制它们。
2. 列出 $\mathbb{Z}/12$作为 $\mathbb{Z}/12$-模的子模。与第1部分比较。
3. 哪些是循环群？
:::

::: exercise exr:modh-is-hom {level=1}
哪些映射是模同态？

1. $\mathbb{Z}^2 \to \mathbb{Z}$，$(a, b) \mapsto 2a - b$，在$\mathbb{Z}$上。
2. $\mathbb{Z} \to \mathbb{Z}$，$n \mapsto n^2$，在$\mathbb{Z}$上。
3. $\mathbb{Z}/6 \to \mathbb{Z}/3$，$x \mapsto x$模$3$，在$\mathbb{Z}$上。
4. $V_T \to V_T$、$v \mapsto -v$和$V_T \to V_T$、$(a, b) \mapsto (a, 0)$，在$\mathbb{R}[x]$上，其中$T$是@ex:modh-rotation的旋转。
:::

::: exercise exr:modh-presentation-z2-z {level=1}
1. 写出$\mathbb{Z}/2 \oplus \mathbb{Z}$、$\mathbb{Z}/4 \oplus \mathbb{Z}/6$和$\mathbb{Z}^3$的呈现矩阵。
2. $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$在$\mathbb{Z}$上表示哪个模？
:::

::: exercise exr:modh-hom-zm-zn {level=2}
1. 求$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18)$和$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/5, \mathbb{Z}/7)$，并列出$1$处的值。
2. 证明对每一个阿贝尔群$M$，有$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, M) \cong M$；并对$n \geq 1$，有$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$。
3. 证明 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z}) = 0$。
:::

::: exercise exr:modh-ideal-free {level=2}
设$R$为一个区域，$I$是$R$作为$R$-模的一个非零理想。

1. 证明任意两个$I$中的元素线性相关。
2. 证明$I$是自由模当且仅当它是主理想。
3. 证明理想$(2, x)$在$\mathbb{Z}[x]$中不是自由$\mathbb{Z}[x]$-模。
:::

::: exercise exr:modh-q-not-free {level=2}
1. 证明$\mathbb{Q}$作为$\mathbb{Z}$-模不是有限生成的。提示：有限个分数有一个公分母。
2. 证明 $\mathbb{Z}[\tfrac12] = \{a / 2^k : a \in \mathbb{Z}, k \geq 0\}$在 $\mathbb{Z}$上是无挠的，但不是自由的。
:::

::: exercise exr:modh-torsion-quotient {level=2}
设 $M = \mathbb{Z}^2 / \mathbb{Z}(2, 4)$。

1. 证明$(1, 2)$的类是$M$中的非零挠元素。
2. 求 $M_{\mathrm{tors}}$ 和 $M / M_{\mathrm{tors}}$。
3. 证明 $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}$。提示：将 $\mathbb{Z}^2$ 的基变换到 $(1, 2), (0, 1)$。
:::

::: exercise exr:modh-invariant-subspaces {level=2}
1. 证明$V_T$的子模恰好是满足$T(W) \subseteq W$的子空间$W$。
2. 求$V_T$在$\mathbb{R}^2$上关于$T = \operatorname{diag}(1, 2)$的所有子模，以及关于$T(a, b) = (b, 0)$的所有子模。
3. 证明：关于@ex:modh-rotation的旋转的$V_T$是循环模，由任一非零向量生成，并且同构于$\mathbb{R}[x]/(x^2 + 1)$。
:::

::: exercise exr:modh-cokernel {level=2}
求映射$\mathbb{Z}^2 \to \mathbb{Z}^2$的核、像与余像。
$$ A = \begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix} \quad\text{and}\quad B = \begin{pmatrix} 2 & 0 \\ 0 & 4 \end{pmatrix} . $$
:::

::: exercise exr:modh-isomorphism-proof {level=3}
1. 不引用A3，直接从定义出发证明模的第一同构定理：证明$\bar\varphi$是良定义的、是同态、是单射，并且到其像上是满射。
2. 利用第二同构定理证明 $(4\mathbb{Z} + 6\mathbb{Z})/6\mathbb{Z} \cong \mathbb{Z}/3$。
3. 设$N \subseteq L \subseteq M$为子模。证明：若$N$是$M$的直和项，则$N$是$L$的直和项。反过来成立吗？
:::

::: exercise exr:modh-rank-proof {level=3}
设$R$为一个非零的交换环。

1. 若存在一个满同态$R^m \to R^n$，则$m \geq n$。
2. 由此推出：秩为$n$的自由模不能被少于$n$个元素张成。
3. @thm:modh-rank的证明在哪里用到了$R \neq 0$？在零环的情况下会出什么问题？
:::

::: exercise exr:modh-splitting-lemma {level=3}
证明@thm:modh-split的第2部分蕴含第3部分。设$r: M \to N$满足$rf = \mathrm{id}_N$，并证明$m \mapsto (r(m), g(m))$是同构$M \to N \oplus P$，其逆映射$h$具有第3部分的性质。
:::

::: exercise exr:modh-not-finitely-generated {level=3}
设$F$为一个域，$R = F[x_1, x_2, x_3, \dots]$是可数多个变量的多项式环。每个多项式仅使用其中有限多个变量。

1. 证明理想$I = (x_1, x_2, x_3, \dots)$不是有限生成的。
2. 推导出：有限生成模的子模不必是有限生成的。
3. 模$R/I$是循环模。证明它关于生成元$1 + I$的关系模是$I$，因此这个生成元不能给出列数有限的展示矩阵。
:::

::: exercise exr:modh-noether {level=4 source=noether1927}
诺特（Emmy Noether）的文章[@noether1927]从模上的公理出发建立理想理论。找出其中在哪一节陈述了模的同构定理，并把它的假设与@thm:modh-isomorphism-theorems中的假设作比较。然后用这篇文章的语言和符号写出第一同构定理。
:::

::: exercise exr:modh-projective {level=4 source=dummitfoote2004}
一个$R$-模$P$是*投射*的，当且仅当每一个短正合序列$0 \to N \to M \to P \to 0$都分裂。请阅读[@dummitfoote2004, 第10.5节]，并证明以下内容。

1. 每个自由模都是投射模。
2. 一个模是投射模，当且仅当它是某个自由模的直和项。
3. 设$n \geq 2$。则$\mathbb{Z}/n$不是投射$\mathbb{Z}$-模，但它是投射$\mathbb{Z}/n$-模。$\mathbb{Z}/6$的子模$\{0, 2, 4\}$是投射$\mathbb{Z}/6$-模，但不是自由模。
:::

::: exercise exr:modh-zmodule-compute {level=2 compute=true}
使用包 `examples/A4/zmodule`。

1. 求由$\begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$、$\begin{pmatrix} 2 & 4 & 6 \\ 3 & 6 & 9 \end{pmatrix}$和$\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{pmatrix}$所表示的模的阶。
2. 列出 $\mathbb{Z}^2 / A\mathbb{Z}^2$ 中属于 $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ 的元素，并求出 $e_1$ 所属类的阶。
3. 随机取$10^5$个元素取自$-N$到$N$之间的$2 \times 2$矩阵，取法分别为$N = 5$、$20$和$100$。统计该矩阵所表示的模为$0$的次数，也就是$\det A = \pm 1$出现的次数，以及模为无穷的情形出现的次数。
:::

## 谈一谈

- 向量空间有基，它的子空间有补空间。$\mathbb{Z}$上的模可能既没有基，也没有补空间。和朋友讨论：A1 中哪些证明用到了除以非零标量的运算，哪些证明在$\mathbb{Z}$上仍然成立。
- 秩定理从$R$推广到了域$R/\mathfrak{m}$上。向朋友解释：为什么同样的思想无法区分模$2\mathbb{Z}$下的$\mathbb{Z}/4$和$\mathbb{Z}/2$，以及还有什么别的工具可以做到。
- 相似矩阵给出同构的模$V_A \cong V_B$。谈一谈这一事实如何把“$A$与$B$是否相似？”这一疑问转化为关于模的疑问。
- 一个小项目：对每个不超过$30$的$n$，用搜索算出$\mathbb{Z}/n \oplus \mathbb{Z}/n$的子模个数，并把得到的个数与$n$的约数个数作比较。
