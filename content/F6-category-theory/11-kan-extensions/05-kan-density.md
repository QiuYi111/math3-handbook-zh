---
title: 密度定理
---

本节说明每个预层都是可表预层的余极限。然后，小范畴上的函子沿 Yoneda 嵌入扩张到所有预层，且该扩张是一个左伴随。

## 预层是可表对象的余极限

设 $\mathcal{C}$ 是小范畴，$P$ 是 $\mathcal{C}$ 上的预层（@def:yon-presheaf）。设 $\pi \colon \operatorname{el}(P) \to \mathcal{C}$ 是元素范畴（@def:yon-elements）的投影 $(c, p) \mapsto c$。对每个对象 $(c, p)$，Yoneda 引理（@thm:yon-lemma）给出自然变换 $\hat{p} \colon \mathsf{y}(c) \Rightarrow P$，满足对 $f \colon x \to c$ 有 $\hat{p}_x(f) = P(f)(p)$。设 $f \colon (c', p') \to (c, p)$ 是 $\operatorname{el}(P)$ 中的态射，因此 $P(f)(p) = p'$。对 $g \colon x \to c'$，
$$ \hat{p}_x(f \circ g) = P(g)(P(f)(p)) = P(g)(p') = \hat{p}'_x(g) . $$
所以 $\hat{p} \circ \mathsf{y}(f) = \hat{p}'$，变换 $\hat{p}$ 构成一个以 $P$ 为顶点、对 $\mathsf{y} \circ \pi$ 的余锥。

::: theorem thm:kan-density (密度定理)
设 $\mathcal{C}$ 是小范畴，$P$ 是 $\mathcal{C}$ 上的预层。余锥 $(\hat{p})$ 是余极限余锥，所以
$$ P \cong \operatorname{colim}_{(c, p) \in \operatorname{el}(P)} \mathsf{y}(c) . $$ {#eq:kan-density}
每个预层都是可表预层的余极限。
:::

::: proof
由 @thm:lim-pointwise 的对偶可知，只需在每个对象 $x$ 处检验该余极限。由 @prop:lim-set 可知，集合 $\mathsf{y}(c)(x) = \mathcal{C}(x, c)$ 的余极限是数对 $[(c, p), f]$（其中 $f \colon x \to c$）构成的集合，模去对每个态射 $f \colon (c', p') \to (c, p)$ 由 $[(c', p'), g] \sim [(c, p), f \circ g]$ 生成的关系。余锥把 $[(c, p), f]$ 映为 $P(f)(p)$。由 $\operatorname{el}(P)$ 中的态射 $f \colon (x, P(f)(p)) \to (c, p)$ 得到 $[(x, P(f)(p)), 1_x] \sim [(c, p), f]$。因此每个等价类都包含一个数对 $[(x, q), 1_x]$，该映射把它映为 $q$。两个类若像相同（都是 $q$），就都包含 $[(x, q), 1_x]$，所以它们相等，因而该映射是双射。
:::

::: lean thm:kan-density
:::

这个结果就是**密度定理**：可表预层是稠密的，因为每个预层都由它们粘合而成。@fig:kan-density 计算了 $\mathsf{2}$ 上一个预层的余极限。

::: figure fig:kan-density {fig=f6-kan-density width=0.95}
范畴 $\mathsf{2}$ 上的预层 $P$，表示为可表对象的余极限。左侧：预层 $P$ 的元素范畴 $\operatorname{el}(P)$，其中 $P(1) = \{a\}$、$P(0) = \{b, c\}$ 和 $P(u)(a) = b$ 对应态射 $u \colon 0 \to 1$。它的对象是 $(0, b)$、$(0, c)$ 和 $(1, a)$，只有一个不是恒等态的态射：$u \colon (0, b) \to (1, a)$。右侧：可表预层 $\mathsf{y}(0)$、$\mathsf{y}(0)$ 和 $\mathsf{y}(1)$，每个对应 $\operatorname{el}(P)$ 的一个对象。$\mathsf{y}(0)$ 在 $(0, b)$ 处的一份沿 $\mathsf{y}(u)$ 与 $\mathsf{y}(1)$ 粘合，而在 $(0, c)$ 处的那份保持独立。程序在每个对象处计算余极限，得到 $0$ 处有 $2$ 个元素，$1$ 处有 $1$ 个元素。
:::

下面给出三个实例。

1. *$\mathsf{2}$ 上的预层。* $\mathsf{2}$ 上的预层是一个映射 $P(1) \to P(0)$。根据 @fig:kan-density，它由各个部分粘合而成：对 $P(1)$ 中每个元素，有一份 $\mathsf{y}(1)$；对 $P(0)$ 中每个元素，有一份 $\mathsf{y}(0)$。
2. *图。* 对有两个态射 $s, t \colon 0 \to 1$ 的范畴，预层就是有向图。可表预层 $\mathsf{y}(0)$ 是一个顶点，$\mathsf{y}(1)$ 是一条边，这条边有两个不同的端点。定理把每个图构造成：每个顶点对应一个顶点的可表副本，每条边对应一条边的可表副本，并沿源映射与靶映射粘合起来。
3. *群。* 对群 $G$，$\mathsf{B}G$ 上的预层是右 $G$-集 $X$，而 $\mathsf{y}(\ast)$ 是 $G$ 从右侧作用在自身上的结果。$\operatorname{el}(X)$ 的一个对象是元素 $x$，一个态射 $x' \to x$ 是一个 $g$，满足 $x g = x'$。因此 $X$ 由每个元素对应的一份 $G$ 粘合而成，而轨道 $x G$ 是 $G$ 模去 $x$ 的稳定子。

## 沿 Yoneda 嵌入的扩张

::: theorem thm:kan-yoneda-extension (沿 Yoneda 嵌入的扩张)
设 $\mathcal{C}$ 是小范畴，$\mathcal{E}$ 是局部小且余完备的范畴，$F \colon \mathcal{C} \to \mathcal{E}$ 是一个函子。

1. 左 Kan 扩张 $\operatorname{Lan}_{\mathsf{y}} F$ 存在，它是逐点计算的，并且
$$ (\operatorname{Lan}_{\mathsf{y}} F)(P) = \operatorname{colim}_{(c, p) \in \operatorname{el}(P)} F(c) . $$ {#eq:kan-realization}
它的单位 $F \Rightarrow (\operatorname{Lan}_{\mathsf{y}} F) \circ \mathsf{y}$ 是同构。
2. 函子 $\operatorname{Lan}_{\mathsf{y}} F$ 是 $R \colon \mathcal{E} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ 的左伴随，其中 $R(e) = \mathcal{E}(F(-), e)$。
3. 每个保持余极限的函子 $L \colon [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$，若 $L \circ \mathsf{y} \cong F$，就与 $\operatorname{Lan}_{\mathsf{y}} F$ 同构。
:::

::: proof
$(\mathsf{y} \downarrow P)$ 的对象是数对 $(c, a)$，其中 $a \colon \mathsf{y}(c) \Rightarrow P$。由 Yoneda 引理，$a = \hat{p}$ 恰好对应一个 $p \in P(c)$。态射 $(c, \hat{p}) \to (c', \hat{p}')$ 是一个 $f \colon c \to c'$，满足 $\hat{p}' \circ \mathsf{y}(f) = \hat{p}$，也就是满足 $P(f)(p') = p$。因此 $(\mathsf{y} \downarrow P) \cong \operatorname{el}(P)$，底范畴为 $\mathcal{C}$。范畴 $\operatorname{el}(P)$ 是小范畴，所以余极限存在，由 @thm:kan-pointwise 得到第 1 部分。单位是同构，因为 $\mathsf{y}$ 是全忠实函子（@thm:yon-embedding），这由 @sec:kan-pointwise 得出。

第2部分中，从余极限@eq:kan-realization到$e$的态射是一个余锥，即一族态射$F(c) \to e$，其中每个态射都是$R(e)(c)$的元素。余锥条件说明这族态射构成一个自然变换$P \Rightarrow R(e)$，而@exr:kan-yoneda-unique验证了具体细节。

第3部分中，将$P$写成余极限@eq:kan-density。于是$L(P) \cong \operatorname{colim} L(\mathsf{y}(c)) \cong \operatorname{colim} F(c)$，并且这些同构关于$P$是自然的。
:::

::: lean thm:kan-yoneda-extension
:::

第3部分指出，$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$是$\mathcal{C}$的自由余完备化：从这个范畴出发且保持余极限的函子，由它在表示对象上的取值决定。@fig:kan-yoneda-extension计算了一个扩张。

::: figure fig:kan-yoneda-extension {fig=f6-kan-yoneda-extension width=0.95}
沿Yoneda嵌入的扩张，针对有两个态射$s, t \colon 0 \to 1$的范畴。左图：该范畴上的预层$P$是一个有向图，顶点为$P(0)$，边为$P(1)$，态射$P(s)$和$P(t)$分别给出每条边的源和目标。三角形有$3$个顶点和$3$条边。右图：函子$F$将$0$映到一个点，将$1$映到区间$[0, 1]$，并将$s$和$t$映到区间的两个端点。然后$\operatorname{Lan}_{\mathsf{y}} F$为每条边粘贴一个区间，把区间的两端粘到该边两个顶点对应的点上，并将三角形映成一个圆。程序构建了三角形的元素范畴，其中有$6$个对象和$6$个非恒等态射。它验证了粘合后的空间是连通的，欧拉示性数为$0$，每个点有两个端点。
:::

下面给出三个例子。

1. *恒等函子。* 对于$F = \mathsf{y}$，由@thm:kan-density可知余极限@eq:kan-realization是$P$。因此$\operatorname{Lan}_{\mathsf{y}} \mathsf{y}$是恒等函子，$R$是恒等映射，因为$R(Q)(c) = \operatorname{Nat}(\mathsf{y}(c), Q) \cong Q(c)$。
2. *图与空间。* 对于如@fig:kan-yoneda-extension所述的$F$，$\operatorname{Lan}_{\mathsf{y}} F$将一个图映成一个空间：每个顶点对应一个点，每条边对应一个区间。右伴随$R$将一个空间$X$映成一个图，其顶点是$X$中的点，边是路径$[0, 1] \to X$。
3. *单纯集。* 设$\mathcal{C}$为单纯范畴，其对象为链$[n] = \{0 < 1 < \dots < n\}$，态射为单调映射。它的预层就是单纯集。对于$F([n])$，即标准的$n$-单纯形，$\operatorname{Lan}_{\mathsf{y}} F$是几何实现，$R$是空间的奇异复形。对于把链$[n]$看作一个范畴得到的$F([n])$，$R$将一个小范畴映成它的神经。

神经是G5中单纯方法的起点。

::: check chk:kan-density
1. 设$P$是$\mathsf{2}$上的预层，满足$P(1) = \{a, a'\}$和$P(0) = \{b\}$。列出$\operatorname{el}(P)$的对象和非恒等态射。
2. 设$P$是有一个顶点和一个环的图。描述如@fig:kan-yoneda-extension所述的$F$所对应的$(\operatorname{Lan}_{\mathsf{y}} F)(P)$。
3. 对于@fig:kan-yoneda-extension中的图函子$F$，描述$R(X)$中从顶点$x$出发回到自身的边。
:::
