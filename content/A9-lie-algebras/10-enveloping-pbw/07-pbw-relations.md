---
title: 生成元与关系
---

## 展示

一个群的表示是自由群的一个商（@def:pres-presentation）。使用自由李代数我们也可以做到这一点。

::: definition def:pbw-relations (由生成元和关系给出的李代数)
设$X$为一个集合，$R$是$\mathcal{L}(X)$的子集。具有生成元$X$和关系$R$的李代数是
$$ \langle X \mid R \rangle = \mathcal{L}(X)/I , $$
其中$I$是包含$R$的$\mathcal{L}(X)$的最小理想。我们也将关系写成等式：$u = v$表示元素$u - v$。
:::

::: lean def:pbw-relations
:::

由@prop:pbw-free-universal可知，同态$\langle X \mid R \rangle \to M$等价于一个映射$g \colon X \to M$，使得元素$g(x)$满足$M$中的关系。每一个李代数都有一个表示：取基$(x_i)$作为生成元，所有方程$[x_i, x_j] = \sum_l c_{ij}^l x_l$作为关系。对于$\mathfrak{sl}_2$，这表示如下。

::: proposition prop:pbw-sl2-presentation ($\mathfrak{sl}_2$的呈现) {lean="none: an isomorphism from a presented Lie algebra onto sl2; Mathlib does not have it"}
在每个域上，李代数 $k$
$$ P = \langle e, h, f \mid [h, e] = 2e, \ [h, f] = -2f, \ [e, f] = h \rangle $$
是同构于$\mathfrak{sl}_2(k)$。
:::

::: proof
矩阵$e$、$h$、$f$满足关系（@eq:lalg-sl2-table）。因此存在一个同态$\pi \colon P \to \mathfrak{sl}_2(k)$，且它是满射。设$W \subseteq P$为$e$、$h$、$f$类的张成空间。由这些关系可知，任意两个类的括号运算结果都在$W$中。所以$W$是包含生成元的子代数，且$W = P$。因此$\dim P \le 3$，且$\pi$是单射。
:::

一个同态映射到已知代数，从下方界定了所给定的代数；利用关系进行计算，则从上方界定了它。

::: example ex:pbw-heisenberg (海森堡代数)
设 $P = \langle p, q \mid [p, [p, q]] = 0, \ [q, [p, q]] = 0 \rangle$，并设 $z = [p, q]$。则 $z$ 与两个生成元都可交换。由雅可比恒等式，与 $z$ 可交换的元素构成一个子代数，所以 $z$ 是中心元素。于是 $P$ 由 $p$、$q$、$z$ 张成。海森堡代数（@def:lalg-heisenberg）满足这些关系，其维数为 $3$。所以 $P$ 是海森堡代数。两个关系式 $[p, [p, q]]$ 和 $[q, [p, q]]$ 张成 $\mathcal{L}_3(X)$，因此它们消去该空间及其所有更高次部分：$\dim P = 2 + 1$。
:::

## 一个呈现的包络代数

下一个命题将关于给定李代数的问题转化为关于结合代数的问题。它使用了$\mathcal{L}(X) \subseteq k\langle X \rangle$在@thm:pbw-free-envelope中的包含关系。

::: proposition prop:pbw-relations-envelope (一个呈现的包络代数) {lean="none: needs the enveloping algebra of a quotient Lie algebra, which Mathlib does not describe"}
设$(R)$是$k\langle X \rangle$中由$R$生成的双边理想。则$U(\langle X \mid R \rangle) \cong k\langle X \rangle/(R)$。
:::

::: proof
设 $P = \langle X \mid R \rangle$ 和 $Q = k\langle X \rangle/(R)$。$X$ 在李代数 $Q$ 中的像满足这些关系。因此存在一个李代数同态 $P \to Q$，且它可推广到 $U(P) \to Q$。另一方面，同态 $k\langle X \rangle \to U(P)$ 伴随 $x \mapsto \iota(x)$，将 $R$ 的每个元素映射到 $0$，因而给出 $Q \to U(P)$。两个复合映射都保持生成元不变，因此它们是恒等映射。
:::

对于$\mathfrak{sl}_2$我们得到$U(\mathfrak{sl}_2) = k\langle e, h, f \rangle$，其关系为$he - eh = 2e$、$hf - fh = -2f$和$ef - fe = h$。这些是规则@eq:pbw-sl2-rules。对于海森堡代数，我们得到由两个生成元$p$、$q$构成的代数，其中$pq - qp$与$p$和$q$可交换。在特征$0$下，若还要求$pq - qp = 1$，则得到威耳代数（@exr:pbw-weyl-quotient）。

每一个定义在$\mathbb{C}$上的半单李代数都有这种形式的简洁表示。第九章列出了塞尔关系，这些关系仅使用卡坦矩阵的元素。它还说明了关于这些关系所证明的内容。

::: check chk:pbw-relations
1. 哪个李代数是$\langle x, y \mid [x, y] = y \rangle$？它的维数是多少？
2. 证明 $\langle x, y \mid [x, y] = x, \ [x, y] = y \rangle$ 等于 $0$。
3. 哪个代数是$U(\langle x, y \mid [x, y] = 0 \rangle)$？
:::
