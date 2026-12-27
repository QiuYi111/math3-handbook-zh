---
title: 保持与生成
---

函子把锥映为锥。有时它还把极限映为极限，有时下方的极限恰好来自上方唯一的极限。本节为这些性质命名，并在同态函子、遗忘函子和函子范畴中找出它们。

## 三个性质

设$F \colon \mathcal{C} \to \mathcal{E}$是函子，$D \colon J \to \mathcal{C}$是图。以$D$为底的锥$(T, t)$给出以$F \circ D$为底的锥$(F(T), F t)$，其边为$F(t_i)$，因为$F(D(u)) \circ F(t_i) = F(D(u) \circ t_i) = F(t_j)$。

::: definition def:lim-preserves (保持、反射与生成极限)
设$F \colon \mathcal{C} \to \mathcal{E}$是函子，设$D \colon J \to \mathcal{C}$是图，且$J$是小范畴。

1. $F$保持$D$的极限，当且仅当对于每个$D$的极限$(L, p)$，锥$(F(L), F p)$是$F \circ D$的极限。我们说$F$**保持极限**，当它保持每个此类图的极限。
2. 当锥$(T, t)$是$D$的极限，只要$(F(T), F t)$是$F \circ D$的极限时，我们说$F$反射$D$的极限。
3. $F$在反射这些极限时生成了$D$的极限，对于$F \circ D$的每一个极限$(M, q)$，都存在一个以$D$为顶点的锥$(T, t)$，以及从$(F(T), F t)$到$(M, q)$的锥的同构。我们说$F$**创造极限**，当它生成每个此类图的极限时。

保持、反映和创造余极限是互为对偶的性质。
:::

::: lean def:lim-preserves
:::

有两条事实使这些性质易于使用。第一，若一个锥$(T, t)$通过锥的同构$m \colon T \to L$同构于极限$(L, p)$，则它本身也是极限。锥$(S, s)$恰好通过唯一的$h$分解到$L$，因此它通过$m^{-1} \circ h$分解到$T$，且不存在其他态射。第二，由@thm:lim-unique，只要函子把$D$的某个极限送到极限，它就保持$D$的极限。

生成是三种性质中最强的。

::: lemma lem:lim-creates-preserves (生成推出极限)
设$F$生成$D$的极限，且$F \circ D$有极限。那么$D$有极限，并且$F$保持它。
:::

::: proof
设$(M, q)$是$F \circ D$的极限。按定义，存在以$D$为底的锥$(T, t)$，使$(F(T), F t)$同构于$(M, q)$。由上面的第一条事实，$(F(T), F t)$是$F \circ D$的极限。由于$F$反射$D$的极限，$(T, t)$是$D$的极限。由于$F$把这个极限映为极限，它保持$D$的极限。
:::

::: lean lem:lim-creates-preserves
:::

## Hom-函子

同态函子保持所有极限。这正是把极限的定义放在$\mathsf{Set}$中解读。

::: theorem thm:lim-hom-preserves (Hom-函子保持极限)
设$\mathcal{C}$是局部小范畴，$X$是$\mathcal{C}$的对象。同态函子$\operatorname{Hom}(X, -) \colon \mathcal{C} \to \mathsf{Set}$保持极限。特别地，
$$ \operatorname{Hom}(X, \lim D) \cong \lim_i \operatorname{Hom}(X, D(i)) $$
对每个有极限的图$D$，由映射$h \mapsto (p_i \circ h)_i$给出。
:::

::: proof
设$(L, p)$是$D \colon J \to \mathcal{C}$的极限。由@prop:lim-set，图$i \mapsto \operatorname{Hom}(X, D(i))$的极限是相容族组成的集合$K$：族$(h_i)$满足$h_i \colon X \to D(i)$，且对每个$u \colon i \to j$有$D(u) \circ h_i = h_j$。这样的族是以$X$为底的$D$上的锥。由@def:lim-limit，它恰好是唯一一个$h \colon X \to L$下的$(p_i \circ h)_i$。所以映射$h \mapsto (p_i \circ h)_i$是从$\operatorname{Hom}(X, L)$到$K$的双射。

这个双射是锥的同构：锥$\operatorname{Hom}(X, p)$的像是边为$h \mapsto p_i \circ h$的锥，而这些边经过双射后就是$K$的投影。因此，由本节的第一个事实，具有这些边的$\operatorname{Hom}(X, L)$是极限。
:::

::: lean thm:lim-hom-preserves
:::

该定理说明，到极限的态射就是到各个分量的相容态射族。有三种熟悉的情形。

1. 到积的映射是一对映射：$\operatorname{Hom}(X, Y \times Z) \cong \operatorname{Hom}(X, Y) \times \operatorname{Hom}(X, Z)$。
2. 遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$同构于$\operatorname{Hom}(\mathbb{Z}, -)$，因为一个$\mathbb{Z} \to G$的同态由$1$的像决定，且每个像都能取到。所以$U$保持极限；从$\mathsf{Ring}$出发的遗忘函子（同构于$\operatorname{Hom}(\mathbb{Z}[x], -)$）和从$\mathsf{Top}$出发的遗忘函子（同构于$\operatorname{Hom}(\{\ast\}, -)$）也保持极限。与保持极限的函子同构的函子也保持极限，因为自然同构给出锥的同构。
3. 在$\mathsf{Mod}_R$中，从$R$出发的同态由$1$的像决定。因此，模的核、积或拉回的元素，就是$\mathsf{Set}$中同样构造的元素。

反变同态函子将余极限转化为极限：$\operatorname{Hom}(\operatorname{colim} D, X) \cong \lim_i \operatorname{Hom}(D(i), X)$（@exr:lim-hom-colimits）。从一个余积$Y \sqcup Z$出发的映射是一对从$Y$和$Z$出发的映射，而从一个余等化子出发的映射是在两个像上一致的映射。

## 遗忘函子

群的遗忘函子不只是保持极限。集合的极限上存在群结构，而且当我们要求各边都是同态时，这个群结构是唯一的。

::: proposition prop:lim-grp-creates (群的遗忘函子生成极限)
遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$生成极限。
:::

::: proof
设$D \colon J \to \mathsf{Grp}$是图，$J$是小范畴，$(M, q)$是$U \circ D$的极限。设$K$是@prop:lim-set的相容族组成的集合。它是直积$\prod_i D(i)$的子群：若$(x_i)$与$(y_i)$相容，则$D(u)(x_i y_i) = D(u)(x_i) D(u)(y_i) = x_j y_j$，单位元与逆元也同样成立。由@thm:lim-unique，在$\mathsf{Set}$中存在锥的同构$m \colon M \to K$。给$M$赋予群运算$x \cdot y = m^{-1}(m(x) m(y))$。那么$m$是群的同构，且每个$q_i$是经$m$后的投影$K \to D(i)$，因此是同态。这给出$\mathsf{Grp}$中的一个锥，它在$U$下的像正是$(M, q)$本身。

为证明反射，设$(T, t)$是$\mathsf{Grp}$中的锥，其像是$\mathsf{Set}$中的极限。若$a, b \in T$满足对所有$i$都有$t_i(a) = t_i(b)$，则二者相等。事实上，从单点集到$a$和到$b$的映射以同一个$U \circ D$上的锥为起点，而一个锥只以一种方式通过极限分解。设$(S, s)$是群的锥。恰有一个映射$h \colon S \to T$满足$t_i \circ h = s_i$。对$x, y \in S$，
$$ t_i(h(xy)) = s_i(xy) = s_i(x) s_i(y) = t_i(h(x)) \, t_i(h(y)) = t_i(h(x) h(y)) $$
对所有$i$成立，所以$h(xy) = h(x) h(y)$。因此$h$是同态，并且它是唯一能使该锥分解的映射，因为它是唯一的集合映射。
:::

::: lean prop:lim-grp-creates
:::

同样的证明表明，从$\mathsf{Ab}$、$\mathsf{Ring}$、$\mathsf{CRing}$和$\mathsf{Mod}_R$到$\mathsf{Set}$的遗忘函子都生成极限。这些范畴都有所有极限，因为由@lem:lim-creates-preserves，$\mathsf{Set}$有所有极限。遗忘函子不保持余极限。

1. $\mathsf{Grp}$的初始对象是平凡群，其底层集合只有一个元素；$\mathsf{Set}$的初始对象是空集。
2. 余积$\mathbb{Z}/2 \ast \mathbb{Z}/2$是无限的，由@sec:lim-products可知。两个大小为$2$的集合的不相交并有$4$个元素。所以$U$不保持二元余积。
3. 包含 $\mathsf{Ab} \to \mathsf{Grp}$ 保持极限，因为阿贝尔群的积或等化子仍是阿贝尔群。它不保持余积：$\mathbb{Z} \oplus \mathbb{Z}$ 是阿贝尔的，而 $\mathbb{Z} \ast \mathbb{Z}$ 不是。

第六章说明了这一规律。有左伴随的函子保持极限，而遗忘函子的左伴随是自由函子。所以，不保持余极限的遗忘函子没有右伴随。

遗忘函子$U \colon \mathsf{Top} \to \mathsf{Set}$有新的表现。由@thm:lim-top可知，空间图的极限和余极限，作为底层集合，分别就是底层集合的极限和余极限。所以$U$保持极限与余极限。但$U$不反映它们。

1. 令$\mathbb{R}_d$为集合$\mathbb{R}$赋予离散拓扑。恒等映射$\mathbb{R}_d \to \mathbb{R}$是图（只有一个对象$\mathbb{R}$及其恒等态射）上的锥。它在$\mathsf{Set}$中的像是双射，所以是那里的极限。它不是$\mathsf{Top}$中的极限，因为锥$1_{\mathbb{R}}$不能通过连续映射分解到它。
2. 集合$\mathbb{R}^2$配备离散拓扑，加上两个投影映射，构成一对$\mathbb{R}, \mathbb{R}$上的锥。它在$\mathsf{Set}$中的像是积。它在$\mathsf{Top}$中不是积，因为积拓扑不是离散的。
3. 对偶地，到不可分拓扑的恒等映射$\mathbb{R} \to \mathbb{R}_i$是只有一个对象$\mathbb{R}$的图的余锥。它是$\mathsf{Set}$中的余极限，而不是$\mathsf{Top}$中的余极限。

所以$U$既不生成极限，也不生成余极限。空间的锥只有当其顶点具有恰当的拓扑时才是极限，而集合看不出拓扑。

## 函子范畴中的极限

函子范畴$[\mathcal{C}, \mathcal{E}]$中的图，在每个$\mathcal{C}$的对象处给出$\mathcal{E}$中的一个图。极限在那里逐对象计算。

::: theorem thm:lim-pointwise (函子范畴中的极限)
设$\mathcal{C}$和$J$小，并设$D \colon J \to [\mathcal{C}, \mathcal{E}]$为一个图。对$\mathcal{C}$的每个对象$X$，设$D_X \colon J \to \mathcal{E}$为图$i \mapsto D(i)(X)$，设$(L(X), p_X)$为$D_X$的极限。那么，只有一种方式使$L$成为函子$\mathcal{C} \to \mathcal{E}$，使得每个族$p_i = (p_{i, X})_X$都是自然变换$L \Rightarrow D(i)$。在这个函子下，$(L, p)$是$D$的极限。特别地，当$\mathcal{E}$完备时，$[\mathcal{C}, \mathcal{E}]$完备。
:::

::: proof
设$f \colon X \to Y$是$\mathcal{C}$中的态射。对$J$中的$u \colon i \to j$，$D(u)$的自然性给出$D(u)_Y \circ D(i)(f) = D(j)(f) \circ D(u)_X$。因此
$$ D(u)_Y \circ D(i)(f) \circ p_{i, X} = D(j)(f) \circ D(u)_X \circ p_{i, X} = D(j)(f) \circ p_{j, X} , $$
并且态射$D(i)(f) \circ p_{i, X}$构成以$L(X)$为顶点、指向$D_Y$的锥。所以存在唯一的$L(f) \colon L(X) \to L(Y)$满足
$$ p_{i, Y} \circ L(f) = D(i)(f) \circ p_{i, X} \quad \text{for all } i . $$
这个方程是$p_i$在$f$处的自然性方块，所以$L(f)$没有别的选择。对$g \colon Y \to Z$，$L(g) \circ L(f)$和$L(g \circ f)$都满足$g \circ f$的方程，各用一次该方程即可。它们分解同一个指向$D_Z$的锥，所以相等。同理，$L(1_X) = 1_{L(X)}$。所以$L$是函子，每个$p_i$都是自然的，且$(L, p)$是$D$上的锥，因为$D(u) \circ p_i = p_j$在每个$X$处成立。

设$(T, t)$是$D$上的锥，其中$t_i \colon T \Rightarrow D(i)$。在每个$X$处，态射$t_{i, X}$构成$D_X$上的锥，所以存在唯一的$m_X \colon T(X) \to L(X)$满足$p_{i, X} \circ m_X = t_{i, X}$。对$f \colon X \to Y$，态射$L(f) \circ m_X$和$m_Y \circ T(f)$都给出
$$ p_{i, Y} \circ L(f) \circ m_X = D(i)(f) \circ t_{i, X} = t_{i, Y} \circ T(f) = p_{i, Y} \circ m_Y \circ T(f) . $$
它们分解同一个指向$D_Y$的锥，所以相等，且$m$是自然的。它是唯一的锥态射，因为每个分量都唯一。
:::

::: lean thm:lim-pointwise
:::

对偶命题逐对象计算余极限，所以$[\mathcal{C}, \mathsf{Set}]$是完备且余完备的。下面给出三个例子。

1. *作用。* $G$-集就是函子$\mathsf{B}G \to \mathsf{Set}$。两个$G$-集$X$和$Y$的积是$X \times Y$，其作用为$g \cdot (x, y) = (g \cdot x, g \cdot y)$。余积是不交并，$G$在每部分上作用。
2. *箭头。* 函子$\mathsf{2} \to \mathsf{Set}$就是映射$f \colon A \to B$。$f$与$f' \colon A' \to B'$的积是$f \times f' \colon A \times A' \to B \times B'$。
3. *预层。* 对空间$X$，$X$的开集偏序上的预层构成函子范畴。预层$C(-, \mathbb{R})$与$C(-, \mathbb{Z})$的积，把开集$V$映为$C(V, \mathbb{R}) \times C(V, \mathbb{Z})$。

该定理给出了交换两个极限的规则。设$I$和$J$很小，且设$D \colon I \times J \to \mathcal{E}$为一个函子。由@thm:fnt-bifunctor知，$D$是函子$I \to [J, \mathcal{E}]$，也是一个函子$J \to [I, \mathcal{E}]$。

::: corollary cor:lim-commute (极限与极限可交换。)
设$\mathcal{E}$完备，并设$D \colon I \times J \to \mathcal{E}$为函子，其中$I$和$J$小。则
$$ \lim_{i} \lim_{j} D(i, j) \cong \lim_{(i, j)} D(i, j) \cong \lim_{j} \lim_{i} D(i, j) . $$
:::

::: proof
以$T$为顶点、指向图$i \mapsto \lim_j D(i, j)$的锥，是一族在$i$中相容的态射$T \to \lim_j D(i, j)$。由@def:lim-limit可知，每个这样的态射都是$j$中相容的一族$T \to D(i, j)$。所以该锥是一族$t_{ij} \colon T \to D(i, j)$，与$I$和$J$的态射相容。这些态射生成$I \times J$的态射，所以这是$D$上的锥。这种对应关于$T$是自然的，所以两个极限表示同一个预层$\operatorname{Cone}(-, D)$，由@prop:lim-representation和@thm:yon-unique可知它们同构。第二个同构由对称性得到。
:::

::: lean cor:lim-commute
:::

例如，$(X \times Y) \times Z \cong X \times (Y \times Z)$，因为两者都是三个对象上的离散图的极限。$f \times f' \colon A \times A' \to B \times B'$在$\mathsf{Grp}$中的核是$\ker f \times \ker f'$，因为核是等化子，而等化子与积可交换。极限一般不与余极限可交换。@sec:lim-filtered找到了一个它们可交换的情形。

::: check chk:lim-preservation
1. 遗忘函子$\mathsf{Ab} \to \mathsf{Set}$是否把余积$\mathbb{Z} \oplus \mathbb{Z}$连同它的两个包含映射，变为集合的余积？
2. 证明函子$\operatorname{Hom}(\{\ast\}, -) \colon \mathsf{Top} \to \mathsf{Set}$与遗忘函子同构。
3. 设$G = \mathbb{Z}/2$通过加法作用在$X = G$上，也作用在单点集$Y$上。求$X$和$Y$在$G$-集范畴中的积和余积的元素个数与轨道个数。
:::
