---
title: 格罗莫夫定理
---

现在我们将各部分结合起来。该定理有一个我们已知的方向，还有一个结合前四个部分的方向。

::: theorem thm:grow-gromov (格罗莫夫定理)
一个有限生成群具有多项式增长，当且仅当它是虚幂零群。
:::

这是**格罗莫夫多项式增长定理**[@gromov1981b]。下面的证明遵循Kleiner[@kleiner2010]，第3.7节中关于矩阵的初等论证遵循Shalom和Tao[@shalomtao2010]。证明分三步，@fig:grow-steps展示了它们。

1. 该群在有限维空间$V$上通过正交映射作用，该空间不是$0$。该群的元素是调和利普希茨函数，只差一个常数。
2. 一个有限指数的子群满射到$\mathbb{Z}$。
3. 这个映射的核的增长次数更低。因此由归纳法，它是虚幂零群，再由Milnor-Wolf定理完成证明。

::: figure fig:grow-steps {fig=g17-grow-steps width=1.0}
@thm:grow-gromov的证明。上行是所用的结果，下行是每一步之后我们对$G$已知的内容。返回的箭头是关于次数$d$的归纳。
:::

我们需要两个引理。第一个引理说，核的次数减少一次。

::: lemma lem:grow-kernel (核的生长)
设对所有$n \geq 1$都有$b_G(n) \leq Cn^d$，且设$\pi \colon G \to \mathbb{Z}$是满射。则核$K$有限生成，$d \geq 1$，并且存在$C'$，使得对所有$n \geq 1$都有$b_K(n) \leq C' n^{d-1}$。
:::

::: proof
由@lem:grow-milnor，$K$有一个有限对称生成集$T$。选取$t$满足$\pi(t) = 1$，并对$G$取$S = T \cup \{ t, t^{-1} \}$。这只改变$C$。满足$k \in B_K(n)$且$0 \leq i \leq n$的元素$kt^i$互不相同，它们的长度至多为$2n$。所以$(n + 1) \, b_K(n) \leq b_G(2n) \leq 2^d C n^d$。由于$b_K(n) \geq 1$，这需要$d \geq 1$，并得到以$C' = 2^d C$为界的结论。
:::

::: lemma lem:grow-invariant-product (不变的标量积)
设群$G$通过线性映射作用于一个有限维实向量空间$V$，并设$\|\cdot\|$是$V$上的范数，满足对所有$g \in G$都有$\|gv\| = \|v\|$。则$V$有一个被$G$保持的标量积。
:::

::: proof
设$\mathcal{Q}$是$V$上的半正定对称双线性形式$q$的集合，且对所有$v$都满足$q(v, v) \leq \|v\|^2$。它是紧的、凸的，并且包含一个正定形式，因为$V$上的所有范数都等价。$G$通过$(gq)(v, w) = q(g^{-1}v, g^{-1}w)$作用于$\mathcal{Q}$。固定$V$的一组基，令$\det q$是$q$在该基下的矩阵的行列式。映射$g$保持范数的单位球，因此保持它的体积，从而$\det g = \pm 1$。因此$\det(gq) = \det q$。

设$q$是$\mathcal{Q}$中行列式最大的形式。则$\det q > 0$，所以$q$是正定的。这样的形式只有一个。设$q' \neq q$是另一个。在一组对$q$标准正交、对$q'$正交的基下，设$q'$的对角元为$\lambda_i$。$\lambda_i$的乘积是$1$，且它们不全为$1$。所以
$$ \det \frac{q + q'}{2} = \det q \cdot \prod_i \frac{1 + \lambda_i}{2} > \det q \cdot \prod_i \sqrt{\lambda_i} = \det q , $$
尽管$\frac12(q + q') \in \mathcal{Q}$。这是矛盾。形式$gq$与$q$的行列式相同，因此对所有$g \in G$都有$gq = q$。
:::

用文字表述：在所有包含单位范数球的椭球体中，存在一个体积最小的椭球体，而且它是唯一的。

::: proof {of=thm:grow-gromov}
由@thm:grow-nilpotent和@prop:grow-invariant可知，有限生成的虚幂零群具有多项式增长。另一方面，设$b_G(n) \leq Cn^d$对所有$n \geq 1$成立。我们可以把$d$取得更大，因此设$d \geq 0$为整数。我们对$d$作归纳，并断言：若有限生成群的增长函数不超过$n^d$的常数倍，那么它是虚幂零群。

当$d = 0$时，函数$b_G$有界，所以$G$是有限群，此时平凡子群具有有限指数。设$d \geq 1$，并假设命题对$d - 1$成立。我们可以假设$G$是无限群。

*第一步：群作用。* 设$\mathcal{H}$是$G$上调和利普希茨函数的空间。由@thm:grow-kleiner知，它是有限维的。多项式增长的群具有亚指数增长，所以由@thm:grow-harmonic-exists知存在$F \in \mathcal{H}$不是常函数。设$V$为$\mathcal{H}$模常数函数所得的商空间。则$V \neq 0$。若$\operatorname{Lip}(f) = 0$，则$f$为常数，因此$\operatorname{Lip}$是$V$上的范数。作用$(g \cdot f)(x) = f(g^{-1}x)$是$G$的线性作用，并保持该范数。由@lem:grow-invariant-product知，$G$在$V$上保持一个标量积。取一组标准正交基，得到从$G$到$\dim V$阶正交矩阵群（这个群是酉群）的同态$\Phi$。

*第二步：到$\mathbb{Z}$的映射。* 我们来找$G$的一个有限指数子群$G'$，使得存在从它到$\mathbb{Z}$的同态。

先设$\Phi(G)$是无限群。它是$G$的商群，所以具有多项式增长。由@thm:grow-unitary知，它有一个有限指数的阿贝尔子群$Q$。$Q$是有限生成的无限群，所以由@thm:fab-structure知存在满同态映到$\mathbb{Z}$。设$G' = \Phi^{-1}(Q)$。

现在设$\Phi(G)$是有限群。则$\Phi$的核$G'$具有有限指数。对任意$g \in G'$，函数$F$与$g^{-1} \cdot F$相差一个常数。因此存在实数$c(g)$，使得
$$ F(gx) - F(x) = c(g) \qquad \text{for all } x \in G . $$ {#eq:grow-cocycle}
由$F(ghx) - F(x) = (F(ghx) - F(hx)) + (F(hx) - F(x))$可知，$c \colon G' \to \mathbb{R}$是同态。假设$c = 0$。则$F$在每个陪集$G'x$上是常数。这样的陪集只有有限个，所以$F$只取有限多个值；由@lem:grow-maximum知$F$是常数。但这并不成立。所以$c(G')$是$\mathbb{R}$的有限生成子群，且不是$0$。它除$0$外没有有限阶元素，所以同构于$\mathbb{Z}^r$，其中$r \geq 1$（@cor:fab-torsion-free），并且它满射到$\mathbb{Z}$。

*第三步：核。* 由@prop:grow-invariant知，$G'$具有多项式增长，次数仍为$d$，常数则可能不同。设$K$是$G' \to \mathbb{Z}$的核，设$t \in G'$在该映射下的像为$1$。由@lem:grow-kernel知，$K$是有限生成的，且满足$b_K(n) \leq C'n^{d-1}$。对$d - 1$应用上述断言，群$K$有一个具有有限指数$m$的幂零子群。仿照@thm:grow-milnor-wolf的证明第二步，设$N$为$K$中所有指数为$m$的子群的交。它是幂零的，满足$tNt^{-1} = N$，并且$N\langle t \rangle$在$G'$中具有有限指数，因此在$G$中也具有有限指数。

群$N \langle t \rangle$是有限生成的，且是可解群，因为$N$是可解群，且对$N$的商是循环群（@thm:solv-closure）。它具有多项式增长，因此由@thm:grow-milnor-wolf可知它是虚nilpotent群。它的一个有限指数的nilpotent子群在$G$中也具有有限指数。这证明了关于$d$的结论。
:::

每个假设都有其用处。$G$是无限群，才能得到函数$F$。亚指数增长足以保证$F$以及米尔诺引理成立。幂$n^d$则是有限维性、【6?】以及归纳法所必需的。

这个证明不是构造性的：它既没有找出幂零子群，也没有给出其指数的上界。但它给出的信息比表面上更多。由@eq:grow-bass知，虚幂零群的次数是整数。因此，满足$b(n) \leq Cn^{2.5}$的群也满足$b(n) \leq C'n^2$。

## 刚性定理

::: corollary cor:grow-rigidity (像幂零群这样的群)
设$G$和$H$是有限生成群，且它们互为准等距。若$H$是虚幂零群，则$G$也是虚幂零群。
:::

::: proof
$H$具有多项式增长。由@prop:grow-invariant知$b_G \lesssim b_H$，所以$G$具有多项式增长。应用@thm:grow-gromov即可。
:::

一个代数性质可以从远处看出来。推论并没有说$G$和$H$是可公度的。

::: example ex:grow-rigid-plane (对较小的$k$，形如$\mathbb{Z}^k$的群)
设$G$与$\mathbb{Z}^k$准等距，且$k \leq 3$。则由@eq:grow-bass知，$G$有一个有限指数幂零子群$N$，满足$\sum i r_i = k$。由@eq:grow-commutators知，$N/\gamma_2$的生成元的交换子生成$\gamma_2/\gamma_3$。若$r_1 \leq 1$，则至多有一个生成元具有无限阶，且$\gamma_2/\gamma_3$是有限群。因此$r_2 \geq 1$需要$r_1 \geq 2$和$k \geq 4$。于是$r_2 = 0$，又由@eq:grow-commutators知后面的所有商群都是有限群。所以$\gamma_2$是有限群，且$r_1 = k$。

群$N$通过共轭作用在有限群$\gamma_2$上，这一作用的核$M$具有有限指数。$M$中的交换子属于$\gamma_2$，并且与$M$中的元素交换，所以对$m = |\gamma_2|$和$u, v \in M$有$[u^m, v] = [u, v]^m = 1$。于是$M$的中心包含所有$u^m$。它还包含$M$的交换子。因此$M$模其中心的商群是有限生成的阿贝尔群，并且对每个$u$都有$u^m = 1$。所以它是有限群，从而$G$是虚$\mathbb{Z}^k$群。
:::

::: check chk:grow-gromov
1. 证明对$G = \mathbb{Z}^2$给出了怎样的$V$、【4?】？$\Phi$和$c$？
2. 哪一步对自由群$F_2$不成立？
3. 设$b_G(n) \leq Cn^d$且$d < 1$。@lem:grow-kernel对$G$说明了什么？
:::
