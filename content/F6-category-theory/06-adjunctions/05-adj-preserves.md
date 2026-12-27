---
title: 唯一性、复合与极限
---

本节证明三个一般结论。一个函子至多有一个左伴随，且在同构意义下唯一。伴随可以复合。右伴随保持极限，左伴随保持余极限。第三个结论是判断伴随是否存在的主要判据。

## 伴随是唯一的

::: theorem thm:adj-unique (伴随是唯一的)
设 $G \colon \mathcal{D} \to \mathcal{C}$ 是一个函子，它有两个左伴随 $F$ 和 $F'$，对应的单位分别为 $\eta$ 和 $\eta'$。那么对每个对象 $X$，恰好存在一个自然同构 $\theta \colon F \Rightarrow F'$，满足 $G(\theta_X) \circ \eta_X = \eta'_X$。同样，一个函子的两个右伴随也是自然同构的。
:::

::: proof
由 @thm:adj-universal-arrows，$(F(X), \eta_X)$ 和 $(F'(X), \eta'_X)$ 都是从 $X$ 到 $G$ 的万有箭头。因此，恰好存在一个 $\theta_X \colon F(X) \to F'(X)$ 满足 $G(\theta_X) \circ \eta_X = \eta'_X$，也恰好存在一个 $\theta'_X \colon F'(X) \to F(X)$ 满足 $G(\theta'_X) \circ \eta'_X = \eta_X$。于是 $G(\theta'_X \circ \theta_X) \circ \eta_X = \eta_X$，而 $1_{F(X)}$ 也有同样的性质，所以由唯一性得 $\theta'_X \circ \theta_X = 1_{F(X)}$。同样，$\theta_X \circ \theta'_X = 1_{F'(X)}$，因此 $\theta_X$ 是同构。

对于自然性，令 $u \colon X \to X'$。由 $\eta$ 和 $\eta'$ 的自然性，
$$ G(F'(u) \circ \theta_X) \circ \eta_X = G(F'(u)) \circ \eta'_X = \eta'_{X'} \circ u , $$
$$ G(\theta_{X'} \circ F(u)) \circ \eta_X = G(\theta_{X'}) \circ \eta_{X'} \circ u = \eta'_{X'} \circ u . $$
$F'(u) \circ \theta_X$ 和 $\theta_{X'} \circ F(u)$ 都是满足 $G(h) \circ \eta_X = \eta'_{X'} \circ u$ 的态射 $h \colon F(X) \to F'(X')$，所以它们相等。关于右伴随的陈述是对偶的，其中的万有箭头从 $F$ 到各对象 $Y$。
:::

::: lean thm:adj-unique
:::

因此我们可以谈论一个函子的左伴随。左伴随的每一种描述都给出同一个对象，在同构意义下唯一，而且该同构保持单位。例如，集合 $S$ 上的自由阿贝尔群可以构造为 $\mathbb{Z}^{(S)}$，也可以构造为自由群对其换位子群取商，还可以构造为 $S$ 上的自由 $\mathbb{Z}$-模。@thm:adj-unique 表明，只要知道这三种构造都是同一个遗忘函子的左伴随，不用任何计算就能得出它们一致。

## 伴随可以复合

::: proposition prop:adj-compose (伴随的复合)
设 $F \colon \mathcal{C} \to \mathcal{D}$ 和 $F' \colon \mathcal{D} \to \mathcal{E}$ 是函子，分别有伴随 $F \dashv G$ 和 $F' \dashv G'$。那么 $F' \circ F \dashv G \circ G'$，这由双射
$$ \mathcal{E}(F'(F(X)), Z) \xrightarrow{\ \varphi'\ } \mathcal{D}(F(X), G'(Z)) \xrightarrow{\ \varphi\ } \mathcal{C}(X, G(G'(Z))) . $$
:::

::: proof
两个双射的复合还是双射。对 $u \colon X_1 \to X$，取 $h \colon F'(F(X)) \to Z$ 和 $k \colon Z \to Z_1$，在 $\varphi'$ 处用 @eq:adj-natural，并以 $F(u)$ 代替 $u$，得到 $\varphi'(k \circ h \circ F'(F(u))) = G'(k) \circ \varphi'(h) \circ F(u)$。再对 $\varphi$ 用 @eq:adj-natural，以 $G'(k)$ 代替 $k$，得到
$$ \varphi(\varphi'(k \circ h \circ F'(F(u)))) = G(G'(k)) \circ \varphi(\varphi'(h)) \circ u , $$
这就是复合的 @eq:adj-natural。
:::

::: lean prop:adj-compose
:::

三个实例展示了@prop:adj-compose与@thm:adj-unique如何共同作用。

1. 自由群函子 $F \colon \mathsf{Set} \to \mathsf{Grp}$ 是遗忘函子 $U$ 的左伴随，阿贝尔化是包含函子 $I \colon \mathsf{Ab} \to \mathsf{Grp}$ 的左伴随（@prop:adj-abelianization）。因此 $S \mapsto F(S)^{\mathrm{ab}}$ 是 $U \circ I$（阿贝尔群的遗忘函子）的左伴随。自由阿贝尔群 $\mathbb{Z}^{(S)}$ 也是同一个函子的左伴随（@ex:adj-free-three）。由 @thm:adj-unique，$F(S)^{\mathrm{ab}} \cong \mathbb{Z}^{(S)}$，其中同构把每个字母 $s$ 的类映到 $e_s$。
2. 群环函子是单位函子的左伴随（@sec:adj-gallery），因此 $S \mapsto \mathbb{Z}[F(S)]$ 是 $R \mapsto R^{\times}$（看作集合）的左伴随。环同态 $\mathbb{Z}[F(S)] \to R$ 是从 $S$ 到 $R$ 的单位的映射。取 $S = \{x\}$，则 $F(S) \cong \mathbb{Z}$，而环 $\mathbb{Z}[\mathbb{Z}]$ 是洛朗多项式环 $\mathbb{Z}[x, x^{-1}]$，它到交换环 $R$ 的同态就是 $R$ 中的单位。
3. 给定集合 $Y$ 和 $Y'$，连续两次用 @prop:adj-exponential 可知，函子 $(- \times Y) \times Y'$ 是 $((-)^{Y'})^Y$ 的左伴随。这个左伴随同构于 $- \times (Y \times Y')$，后者又是 $(-)^{Y \times Y'}$ 的左伴随。对右伴随使用 @thm:adj-unique 就得到 $(Z^{Y'})^Y \cong Z^{Y \times Y'}$。这个同构关于 $Z$ 是自然的。

## 右伴随保持极限

::: theorem thm:adj-preserves-limits (右伴随保持极限)
设 $F \dashv G$ 是伴随，其中 $G \colon \mathcal{D} \to \mathcal{C}$。那么 $G$ 保持 $\mathcal{D}$ 中存在的每个极限，$F$ 保持 $\mathcal{C}$ 中存在的每个余极限。
:::

::: proof
设 $D \colon J \to \mathcal{D}$ 是一个图，其极限为 $(L, p)$。由于 $G$ 是函子，$(G(L), G p)$ 是 $G \circ D$ 上的锥。设 $(T, t)$ 是 $G \circ D$ 上的锥，且 $t_i \colon T \to G(D(i))$。对 $J$ 中的 $u \colon i \to j$，@eq:adj-natural-inverse 给出
$$ D(u) \circ \varphi^{-1}(t_i) = \varphi^{-1}(G(D(u)) \circ t_i) = \varphi^{-1}(t_j) , $$
所以转置 $\varphi^{-1}(t_i) \colon F(T) \to D(i)$ 构成 $D$ 上的锥。对 $v \colon T \to G(L)$，@eq:adj-natural-inverse 给出 $\varphi^{-1}(G(p_i) \circ v) = p_i \circ \varphi^{-1}(v)$。由于 $\varphi^{-1}$ 是单射，$G(p_i) \circ v = t_i$ 成立当且仅当 $p_i \circ \varphi^{-1}(v) = \varphi^{-1}(t_i)$。由 @def:lim-limit，对所有 $i$，恰好存在一个 $m \colon F(T) \to L$ 满足 $p_i \circ m = \varphi^{-1}(t_i)$。因此 $v = \varphi(m)$ 是唯一一个对所有 $i$ 都满足 $G(p_i) \circ v = t_i$ 的态射，从而 $(G(L), G p)$ 是 $G \circ D$ 的极限。关于 $F$ 的陈述是对偶的。
:::

::: lean thm:adj-preserves-limits
:::

@fig:adj-preserves 把证明写成一串双射，并且对 $X$ 自然。第一个和第三个双射来自伴随，第二个来自极限，如同 @prop:lim-representation 中那样。

::: figure fig:adj-preserves {fig=f6-adj-preserves width=0.9}
右伴随保持极限的证明可以写成一串双射。设 $F \dashv G$，设 $D$ 是 $F$ 的陪域中的图，且它有极限。由伴随，态射 $X \to G(\lim D)$ 对应于态射 $F(X) \to \lim D$；由极限，这些又对应于从 $F(X)$ 到 $D$ 的锥。对锥的每条边再用一次伴随，它们就对应于从 $X$ 到 $G \circ D$ 的锥。因此，带边 $G(p_i)$ 的 $G(\lim D)$ 是 $G \circ D$ 的极限。程序采用有限集上的伴随 $- \times Y \dashv (-)^Y$，其中 $Y = \{0, 1\}$，以及从 $B = \{0, \dots, 5\}$ 到 $C = \{0, 1, 2\}$ 的平行对 $f(b) = b \bmod 3$ 和 $g(b) = 2b \bmod 3$。对每个至多 $2$ 个元素的集合 $X$，它构造链中的四个集合，并验证它们大小相同。对每个 $h \colon X \to E^Y$，设 $E$ 是相等化子，它还验证映入 $B^Y$ 的边 $x \mapsto (y \mapsto h(x)(y))$ 是 $X$ 上对 $G \circ D$ 的锥。
:::

这解释了第 5 章中的一个模式。遗忘函子 $U \colon \mathsf{Grp} \to \mathsf{Set}$ 有左伴随，所以它保持极限，正如 @prop:lim-grp-creates 用手算所证明的那样。环、模和阿贝尔群的遗忘函子也是如此。函子 $(-)^Y$ 保持 $f$ 和 $g$ 的相等化子 $E = \{0, 3\}$，位置参见 @fig:adj-preserves：映射 $Y \to B$ 的两个复合相等，当且仅当它的值落在 $E$ 中。反过来说，阿贝尔化是左伴随，所以自由积 $G \ast H$ 的阿贝尔化是阿贝尔群的余积 $G^{\mathrm{ab}} \oplus H^{\mathrm{ab}}$。

极限本身是伴随。设$\Delta \colon \mathcal{C} \to \mathcal{C}^J$将一个对象映射为常值图。以$T$为顶点、对$D$构成的锥是一个自然变换$\Delta(T) \Rightarrow D$，因此极限的定义说明了$\mathcal{C}^J(\Delta(T), D) \cong \mathcal{C}(T, \lim D)$。当每一个形状为$J$的图都有极限时，$\Delta \dashv \lim$，同样地，$\operatorname{colim} \dashv \Delta$。对于具有两个对象的离散$J$，这就是@sec:adj-gallery的伴随$\Delta \dashv \times$。

## 没有伴随函子的函子

空图的极限是终对象，其余积是始对象。因此，右伴随函子将终对象映射为终对象，左伴随函子将始对象映射为始对象。这可以快速证明某些函子不存在伴随。

1. 遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$没有右伴随函子。平凡群在$\mathsf{Grp}$中是初始对象，但$U$将其映射为一个单点集，该集合在$\mathsf{Set}$中不是初始对象。
2. 自由群函子$F \colon \mathsf{Set} \to \mathsf{Grp}$没有左伴随。单点集在$\mathsf{Set}$中是终对象，但$F$把它映为$\mathbb{Z}$，而它在$\mathsf{Grp}$.
3. 从域到集合的遗忘函子没有左伴随函子。一个左伴随函子会将空集映射到一个初始域，而由@prop:lim-fields可知，不存在初始域。这正是@sec:adj-free在新语言中的论证。

乘积能作更细致的检验。从现在起，$D \colon \mathsf{Set} \to \mathsf{Top}$指@prop:adj-discrete-indiscrete的离散函子，而不是一个图示。它是左伴随函子，因此保持余极限。它保持终对象和有限积，因为离散空间的有限积仍是离散空间。但它不保持无限积。$\mathsf{Top}$中离散空间$\{0, 1\}$的积$\{0, 1\}^{\mathbb{N}}$具有积拓扑；在积拓扑中，每个基本开集只限定有限多个坐标，因此没有任何单点是开集。如果$D$保持这个积，那么从$D(\{0, 1\}^{\mathbb{N}})$到该积的映射（在点上是恒等映射）就是同胚。所以$D$不是右伴随函子。

@thm:adj-preserves-limits的逆命题几乎成立。弗雷德的伴随函子定理说：从完备的局部小范畴出发的函子，如果保持极限，并满足一个大小条件——解集条件@freyd1964，那么它有左伴随函子。第七章证明了这一点。

::: check chk:adj-preserves
1. 多项式环$\mathbb{Z}[S]$是遗忘函子$\mathsf{CRing} \to \mathsf{Set}$的左伴随，且$\mathbb{Z}[S] \otimes \mathbb{Z}[T]$是$\mathsf{CRing}$中的余积。利用@thm:adj-preserves-limits，可以证明$\mathbb{Z}[S] \otimes \mathbb{Z}[T] \cong \mathbb{Z}[S \sqcup T]$。
2. 包含函子$I \colon \mathsf{Ab} \to \mathsf{Grp}$是否有右伴随函子？用余积$\mathbb{Z} \oplus \mathbb{Z}$来检验它。
3. 遗忘函子$U \colon \mathsf{Top} \to \mathsf{Set}$的两个伴随函子都存在。它保持哪些极限和余极限？
:::
