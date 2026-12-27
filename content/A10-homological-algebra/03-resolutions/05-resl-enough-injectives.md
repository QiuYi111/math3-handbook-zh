---
title: 足够多的单射对象
---

## 层

设$X$是一个拓扑空间，设$\mathsf{Sh}(X, \mathsf{Ab})$是$X$上阿贝尔群层的范畴。层在每个点处有一个群，称为茎，并且我们可以把每个茎嵌入一个可除群中。

设$x \in X$，设$E$是一个阿贝尔群。天塔层$x_\ast E$（@def:shv-skyscraper）在包含$x$的开集上的截面为$E$，在其他开集上的截面为$0$。对任一层$\mathcal{F}$，存在自然同构
$$ \operatorname{Hom}(\mathcal{F}, x_\ast E) \cong \operatorname{Hom}(\mathcal{F}_x, E) . $$ {#eq:resl-skyscraper-adjoint}
确实，一个态射$\mathcal{F} \to x_\ast E$是一族同态$\mathcal{F}(U) \to E$，每个开集$U \ni x$对应一个，且这些同态与限制相容。由茎的普遍性质（@def:shv-stalk），这样的族对应于从茎$\mathcal{F}_x$出发的一个同态。所以$x_\ast$是茎函子的右伴随，并且茎函子是正合的（@thm:shv-abelian）。

::: theorem thm:resl-sheaves (层具有足够单射对象) {lean="none: the statement uses the category of sheaves of abelian groups on a space as an abelian category with its derived functors, which Mathlib does not have"}
设$X$是一个拓扑空间。$X$上的每一个阿贝尔群层都有一个单态射到形如$\prod_{x \in X} x_\ast E_x$的单射层，其中$E_x$是可除群。
:::

::: proof
设$\mathcal{F}$是一个层。对每个$x$，选取一个单态射$j_x\colon \mathcal{F}_x \to E_x$到可除群（@thm:injf-enough-injectives，由$R = \mathbb{Z}$，以及@thm:injf-pid-divisible）。由@prop:resl-adjoint，层$x_\ast E_x$是单射的。层的极限按截面计算，所以乘积$\mathcal{I} = \prod_x x_\ast E_x$是满足$\mathcal{I}(U) = \prod_{x \in U} E_x$的层，并且它作为\{单射对象的乘积\}是单射的（@exr:resl-product）。由@eq:resl-skyscraper-adjoint，各$j_x$给出一个态射$\mathcal{F} \to \mathcal{I}$。它把截面$s \in \mathcal{F}(U)$变成一族$j_x(s_x)$，其中$x \in U$。如果所有$j_x(s_x)$都是$0$，那么$s$的所有芽都是$0$，且$s = 0$（@prop:shv-germs-equal）。所以该态射在截面上是一一的，因而是单态射。
:::

$\mathcal{I}$的一个截面是针对每个点选取一个元素，如@fig:resl-skyscrapers所示。在本章中，我们用$\mathbb{Z}$表示常层$\underline{\mathbb{Z}}$（@def:shv-constant）。

::: figure fig:resl-skyscrapers {fig=a10-resl-skyscrapers width=0.95}
直线上的常层$\mathbb{Z}$，位于天塔层$x_\ast\mathbb{Q}$的乘积之中。左：开区间上$\mathbb{Z}$的一个截面在所有点处取值相同。右：乘积的一个截面可以在每个点处取任意有理数值。
:::

::: example ex:resl-sierpinski (谢尔宾斯基空间)
设$S = \{0, 1\}$，其中开集为$\varnothing$、$\{1\}$和$S$。$S$上的一个阿贝尔群层就是一个同态$\mathcal{F}(S) \to \mathcal{F}(\{1\})$（@prop:shv-sierpinski）。在$0$处的茎是$\mathcal{F}(S)$，在$1$处的茎是$\mathcal{F}(\{1\})$。天塔层为$0_\ast E = (E \to 0)$和$1_\ast E = (E \xrightarrow{1} E)$，常层为$\mathbb{Z} = (\mathbb{Z} \xrightarrow{1} \mathbb{Z})$。因此$0 \to \mathbb{Z} \to 1_\ast\mathbb{Q} \to 1_\ast(\mathbb{Q}/\mathbb{Z}) \to 0$是一个单射分解：在每个茎上，它就是@ex:resl-z-injective的序列。

@thm:resl-sheaves在$E_0 = E_1 = \mathbb{Q}$下的证明给出更大的层$\mathcal{I} = 0_\ast\mathbb{Q} \times 1_\ast\mathbb{Q}$，即$(\mathbb{Q}^2 \to \mathbb{Q})$配上$(a, b) \mapsto b$。整数$n$在$S$上变为$(n, n)$，在$\{1\}$上变为$n$。映射$(a, b) \mapsto (a - b,\ b + \mathbb{Z})$表明商$\mathcal{I}/\mathbb{Z}$为$0_\ast\mathbb{Q} \times 1_\ast(\mathbb{Q}/\mathbb{Z})$。它是单射的，所以得到长度为$1$的第二个分解。由@cor:resl-unique，两者同伦等价。第二个分解的两项中都多一个分量$0_\ast\mathbb{Q}$。
:::

## 射影对象太少

::: proposition prop:resl-no-projectives (射影层太少) {lean="none: the statement uses the category of sheaves of abelian groups on a space as an abelian category with its derived functors, which Mathlib does not have"}
空间$\mathbb{R}$上的常层$\mathbb{Z}$不是某个射影层的商。所以$\mathsf{Sh}(\mathbb{R}, \mathsf{Ab})$没有足够多的射影对象。
:::

对开集$U \subseteq \mathbb{R}$，设$\mathbb{Z}_U$是$\mathbb{Z}$的子层，它在$W$上的截面是满足$s \in \mathbb{Z}(W)$且对所有$x \in W \setminus U$都有$s_x = 0$的截面。这是关于芽的条件，所以$\mathbb{Z}_U$是一个层。它在$U$的点处的茎为$\mathbb{Z}$。在点$x \notin U$处，$\mathbb{Z}_U$的每个芽都是$0$，所以茎为$0$。@fig:resl-no-projective展示了我们所需要的开集。

::: figure fig:resl-no-projective {fig=a10-resl-no-projective width=0.95}
集合$V$和$\mathbb{R} \setminus \{0\}$覆盖整条直线。区间$W$包含不属于第二个集合的点$0$，以及不属于$V$的点$w$。
:::

::: proof
设$\pi\colon \mathcal{P} \to \mathbb{Z}$是从一个射影层出发的态射。我们证明它在点$0$处的茎$\pi_0$为$0$。那么$\pi$不是满射，因为$\mathbb{Z}$在$0$处的茎为$\mathbb{Z}$。

设$W$是一个含$0 \in W$的开区间。选取$w \in W$满足$w \neq 0$，并选一个开区间$V$满足$0 \in V$和$w \notin V$。$\mathbb{R}$的每个点都在$V$或$U = \mathbb{R} \setminus \{0\}$中。因此，态射$\mathbb{Z}_V \oplus \mathbb{Z}_U \to \mathbb{Z}$满足$(s, t) \mapsto s + t$，它在每个茎上都是满射，因而是满射。由$\mathcal{P}$是射影的，得$\pi = \alpha + \beta$，其中$\alpha\colon \mathcal{P} \to \mathbb{Z}_V$和$\beta\colon \mathcal{P} \to \mathbb{Z}_U$。

设$q \in \mathcal{P}(W)$。在连通集$W$上，$\mathbb{Z}$的截面是常值函数。截面$\alpha(q)$在$w$处取$0$，所以$\alpha(q) = 0$。截面$\beta(q)$在点$0$处取$0$，所以$\beta(q) = 0$。因此，对每个$q \in \mathcal{P}(W)$都有$\pi(q) = 0$。围绕$0$的开区间构成$0$的邻域基，所以$\pi_0 = 0$。
:::

在有限空间中，每个点都有一个最小邻域，并且存在足够多的射影（@exr:resl-finite-space）。

## 一个定理适用于所有情况

模与层有足够多的单射对象，原因相同。范畴$\mathcal{A}$的一个*生成对象*是一个能分离态射的对象$G$：对从$A$到$B$的$f \neq g$，存在$h\colon G \to A$使$fh \neq gh$。

::: definition def:resl-grothendieck-category (格罗滕迪克范畴)
**格罗滕迪克范畴**是一个有所有余积的阿贝尔范畴，其中的滤过余极限是正合的，并且它有一个生成对象。
:::

::: lean def:resl-grothendieck-category
:::

对环$R$上的模，模$R$是一个生成元。对$X$上的层，所有开集$U$对应的层$\mathbb{Z}_U$的直和是一个生成元，因为$\operatorname{Hom}(\mathbb{Z}_U, \mathcal{F}) \cong \mathcal{F}(U)$。这对任一空间的任一开集$U$都成立：态射由$U$上的截面$1$的像给出，如@exr:resl-finite-space的解答中那样。层的滤过余极限是正合的，因为它们与取茎可交换，而对阿贝尔群取滤过余极限是正合的。

::: theorem thm:resl-grothendieck (格罗滕迪克指出)
每个格罗滕迪克范畴都有足够多的单射对象 [@grothendieck1957]。
:::

::: lean thm:resl-grothendieck
:::

::: check chk:resl-enough-injectives
1. 设$X$有一个点。@thm:resl-sheaves及其证明说了什么？
2. 证明@prop:resl-no-projectives中的哪一步在离散空间上不成立？
3. 在谢尔宾斯基空间上，求层$(0 \to \mathbb{Z})$的一个单射分解。
:::
