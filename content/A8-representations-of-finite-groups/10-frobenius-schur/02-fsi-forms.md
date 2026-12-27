---
title: 不变双线性型
---

## 群所保存的形式

表示$V$（A2，@def:form-bilinear）上的双线性型$B$称为*不变的*，如果对所有$g \in G$和$u, v \in V$都有$B(gu, gv) = B(u, v)$。如果在某个基下$B(u, v) = u^{\mathsf T} M v$，这就意味着对所有$g$都有$\rho(g)^{\mathsf T} M \rho(g) = M$。

以下是两个例子，@fig:fsi-forms绘制了它们。让$D_3$通过整数矩阵作用于$\mathbb{C}^2$。
$$ \rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
于是$q(x, y) = x^2 - xy + y^2$满足$q(-y, x - y) = q(x, y) = q(y, x)$。因此，满足$B(u, u) = q(u)$的对称型$B$是不变的，群保持椭圆$q = 1$。对于$Q_8$，其矩阵$\sigma$如@sec:fsi-opening中所给，取行列式型$\delta(u, v) = u_1 v_2 - u_2 v_1$。由于$\delta(Au, Av) = \det(A)\,\delta(u, v)$，且每个$\sigma(g)$的行列式都是$1$，所以$\delta$是不变的，而且是交错的。

::: figure fig:fsi-forms {fig=a8-fsi-forms width=0.95}
左：$D_3$ 的矩阵保持椭圆 $x^2 - xy + y^2 = 1$，并置换六个点 $\pm(1, 0)$、$\pm(0, 1)$、$\pm(1, 1)$。右：$\sigma(j)$ 保持平行四边形 $u$ 与 $v$ 所构成的有向面积 $u_1 v_2 - u_2 v_1$。
:::

## 自对偶表示

一个非零的不变形式将$V$与其对偶$V^*$（@def:rgal-dual）联系起来。

::: proposition prop:fsi-self-dual (实特征与自对偶) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
设$V$是$G$在$\mathbb{C}$上的不可约表示，其特征标为$\chi$。下列条件等价：

1. $\chi$是实值的；
2. $V \cong V^*$;
3. $V$有一个非零的不变双线性型。
:::

::: proof
由@prop:chor-constructions可知，$V^*$具有特征$\overline{\chi}$。若$\chi$为实数，则$V$与$V^*$具有相同的特征，因此由@cor:chor-determines可得$V \cong V^*$。若$V \cong V^*$成立，则$\chi = \overline{\chi}$成立。所以 1 与 2 等价。

一个形式$B$等同于一个满足$\beta(v)(w) = B(v, w)$的线性映射$\beta : V \to V^*$。由@def:rgal-dual可知，$(g\beta(v))(w) = B(v, g^{-1}w)$。因此，$\beta(gv) = g\beta(v)$对所有$g$成立，当且仅当$B(gv, w) = B(v, g^{-1}w)$成立；它与$w = gw'$合起来，正是$B$的不变性。所以不变形式对应于交错映射$V \to V^*$。形式$V^*$的特征$\overline{\chi}$的范数为$1$，因此$V^*$是不可约的（@thm:chor-irreducibility）。由舒尔引理（A6，@thm:ssm-schur）可知，一个非零的交错映射$V \to V^*$是等价的。所以 2 与 3 等价。
:::

证明给出了更多内容：$V$上的不变形式构成一个与$\operatorname{Hom}_G(V, V^*)$同构的空间。

::: proposition prop:fsi-form-type (不变形式是对称的，或是交错的。) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
设$V$是$G$在$\mathbb{C}$上的不可约表示。$V$上的不变双线性型构成一个维数为$0$或$1$的空间。非零的不变型是非退化的，并且要么是对称的，要么是交错的。
:::

::: proof
这个空间同构于$\operatorname{Hom}_G(V, V^*)$。由@prop:chor-hom-dim可知其维数为$\langle \chi, \overline{\chi} \rangle$。特征$\overline{\chi}$的范数为$1$，因此它是不可约的（@thm:chor-irreducibility）；由@thm:chor-orthogonality可知，若$\overline{\chi} = \chi$成立，则维数为$1$，否则为$0$。对于非零的$B \ne 0$，满足$B(v, \cdot) = 0$的$v$构成$V$以外的子表示，因此$B$是非退化的。

令$B^{\mathsf t}(u, v) = B(v, u)$。则$B^{\mathsf t}$也是不变的，因此对某个标量$c$，有$B^{\mathsf t} = cB$成立。将此式应用两次，可得$B = c^2 B$，所以$c = \pm 1$。若$c = 1$成立，则$B$是对称的。若$c = -1$成立，则$B(v, v) = -B(v, v)$，因此$B(v, v) = 0$，且$B$是交错的（A2，@def:form-alternating）。
:::

下一个定理表明，形式的符号决定类型。

## 对称型给出实矩阵

由@thm:msk-invariant-inner-product可知，$V$有一个不变埃尔米特内积$\langle \cdot , \cdot \rangle$，它在第二个变量上是线性的。若映射$J : V \to V$满足$J(u + v) = Ju + Jv$和$J(cv) = \overline{c}\,Jv$，则称它为*反线性*的。

::: theorem thm:fsi-real-realizable (实形式与四元数结构) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
设$V$是$G$在$\mathbb{C}$上的不可约表示，且其特征为实值，设$B$是$V$上的一个非零不变双线性形式。

1. $V$具有实型，当且仅当$B$是对称的。
2. 若$B$是交错的，则存在一个反线性映射$J : V \to V$，它与所有$\rho(g)$都可交换，并满足$J^2 = -1$。当$i$、$j$和$k$分别按$i$、$J$和$iJ$作用时，$V$是$\mathbb{H}$上的左模，而且每个$\rho(g)$都是$\mathbb{H}$-线性的。
:::

::: proof
对于$v \in V$，映射$w \mapsto B(v, w)$是线性的。因此存在唯一向量$Jv$，满足$\langle Jv, w \rangle = B(v, w)$对所有$w$成立。由于内积在第一个变量上是共轭线性的，$J$是反线性的。由于这两个形式都是不变的，
$$ \langle J(gv), w \rangle = B(v, g^{-1}w) = \langle Jv, g^{-1}w \rangle = \langle gJv, w \rangle , $$
所以$J$与$G$可交换。由于$B$是非退化的，$J$是单射。映射$J^2$是线性的，且与$G$可交换，所以由 A6（@prop:ssm-schur-closed）可知，$J^2 = \lambda$是一个标量。

设$B$是对称的。则$\langle Jv, Jv \rangle = B(v, Jv) = B(Jv, v) = \langle J^2 v, v \rangle = \overline{\lambda}\langle v, v \rangle$，所以$\lambda > 0$。用$\lambda^{-1/2}B$替换$B$，得到$J^2 = 1$。实子空间$W = \{v : Jv = v\}$被$G$保持。每个$v$都可写成$u + iu'$，其中包含$u = \frac{1}{2}(v + Jv)$和$u' = \frac{1}{2i}(v - Jv)$，且后两者都在$W$中。若$v \in W \cap iW$成立，则$Jv = v$且$Jv = -v$，所以$v = 0$。因此，$W$的一个实基就是$V$的一个复基，并且在这个基下，每个$\rho(g)$都是实矩阵。所以$V$具有实型。

反之，设$V$具有实型，其矩阵$\rho(g)$是实的。则$M = \frac{1}{|G|}\sum_g \rho(g)^{\mathsf T}\rho(g)$是实、对称且正定的，并且$u^{\mathsf T} M v$是一个非零的不变对称形式。由@prop:fsi-form-type可知它是$B$的倍数，所以$B$是对称的。这就证明了第 1 部分。

设$B$是交错的。由$\langle Jv, Jv \rangle = B(v, Jv) = -B(Jv, v) = -\overline{\lambda}\langle v, v \rangle$可得$\lambda < 0$。经过尺度变换后，可得$J^2 = -1$。由反线性性可得$Ji = -iJ$，所以$(iJ)^2 = i(Ji)J = -i^2 J^2 = -1$。这些是$\mathbb{H}$的$i^2 = j^2 = k^2 = ijk = -1$关系。每个$\rho(g)$都与$i$和$J$可交换，因此是$\mathbb{H}$-线性的。
:::

所以，具有四元数类型的$Q_8$的$\psi$有一个交错的不变形式。它就是上面的形式$\delta$。对于矩阵$\sigma$，映射$J(z_1, z_2) = (-\overline{z_2}, \overline{z_1})$满足$J^2 = -1$，并且与$\sigma(i)$、$\sigma(j)$和$\sigma(k)$可交换。

::: check chk:fsi-forms
1. 证明：单位矩阵是表示$\rho$（群为$D_4$）的不变形式的矩阵（参见@sec:fsi-opening）。
2. 证明：次数为$1$且具有实特征的表示具有不变形式$B(u, v) = uv$。
3. 为什么复型不可约表示没有非零的不变双线性形式？
:::
