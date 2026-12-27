---
title: 点态公式
---

本节通过逗点范畴上的余极限来计算Kan扩张，并再次得到$G$-集的@sec:kan-induced。

## 一个对象上的逗号范畴

设$K \colon \mathcal{C} \to \mathcal{D}$是一个函子，设$d$是$\mathcal{D}$中的一个对象。逗号范畴$(K \downarrow d)$的对象是一对一对的$(c, a)$，其中$c$是$\mathcal{C}$中的一个对象，$a \colon K(c) \to d$是一个态射。态射$(c, a) \to (c', a')$是$\mathcal{C}$中的一个态射$h \colon c \to c'$，且满足$a' \circ K(h) = a$。逗号范畴$(d \downarrow K)$是$(X \downarrow G)$中在$X = d$和$G = K$下为@def:aft-comma的范畴：它的对象是满足$a \colon d \to K(c)$的对$(c, a)$。

投影$P_d \colon (K \downarrow d) \to \mathcal{C}$把$(c, a)$映到$c$。一个态射$g \colon d \to d'$给出一个从$(K \downarrow d)$到$(K \downarrow d')$的函子$(c, a) \mapsto (c, g \circ a)$，它与这些投影相容。这个公式的意思是：从$K$的像出发，沿着每一种方式$a$到达$d$，$(\operatorname{Lan}_K F)(d)$都必须收到一个来自$F(c)$的映射；仅此而已。

## 这个公式

::: definition def:kan-pointwise (逐点Kan扩张)
设$(L, \eta)$是$F \colon \mathcal{C} \to \mathcal{E}$沿$K$的左Kan扩张。对$\mathcal{D}$中的每个对象$d$，这些态射
$$ \lambda_{(c, a)} = L(a) \circ \eta_c \colon F(c) \to L(d) , \qquad (c, a) \in (K \downarrow d) , $$
关于$F \circ P_d$构成一个余锥。如果这个余锥对每个$d$都是余极限，那么这个扩张称为**逐点Kan扩张**。对偶地，如果对每个$(c, a)$∈$(d \downarrow K)$，形如$\varepsilon_c \circ R(a) \colon R(d) \to F(c)$的态射都关于$d$构成一个极限，那么右Kan扩张$(R, \varepsilon)$是逐点的。
:::

::: lean def:kan-pointwise
:::

这些态射构成一个余锥：对$h \colon (c, a) \to (c', a')$，由$\eta$的自然性可得$L(a') \circ \eta_{c'} \circ F(h) = L(a') \circ L(K(h)) \circ \eta_c = L(a) \circ \eta_c$。因此，逐点Kan扩张满足
$$ (\operatorname{Lan}_K F)(d) = \operatorname{colim}_{(c, a) \in (K \downarrow d)} F(c) , \qquad (\operatorname{Ran}_K F)(d) = \lim_{(c, a) \in (d \downarrow K)} F(c) . $$ {#eq:kan-pointwise}

::: theorem thm:kan-pointwise (逐点公式)
设$K \colon \mathcal{C} \to \mathcal{D}$和$F \colon \mathcal{C} \to \mathcal{E}$是函子，其中$\mathcal{C}$是小范畴，$\mathcal{D}$是局部小范畴。对$\mathcal{D}$中的每个对象$d$，设$(L(d), \lambda^d)$是$F \circ P_d$的一个余极限。那么，恰好存在一个函子$L$，在这些点取这些值，并且对每个$g \colon d \to d'$都有$L(g) \circ \lambda^d_{(c, a)} = \lambda^{d'}_{(c, g \circ a)}$。取$\eta_c = \lambda^{K(c)}_{(c, 1_{K(c)})}$，则序对$(L, \eta)$是$F$沿$K$的逐点左Kan扩张。对偶地，范畴$(d \downarrow K)$上的极限给出逐点右Kan扩张。
:::

::: proof
对$g \colon d \to d'$，态射$\lambda^{d'}_{(c, g \circ a)}$关于$F \circ P_d$构成一个余锥，因此恰好有一个$L(g)$满足所述性质。经由余极限的分解的唯一性给出$L(g' \circ g) = L(g') \circ L(g)$和$L(1_d) = 1_{L(d)}$。对$\mathcal{C}$中的$f \colon c \to c'$，态射$f$在$(K \downarrow K(c'))$中从$(c, K(f))$到$(c', 1_{K(c')})$。因此$L(K(f)) \circ \eta_c = \lambda^{K(c')}_{(c, K(f))} = \eta_{c'} \circ F(f)$，并且$\eta$是自然的。另外$L(a) \circ \eta_c = \lambda^d_{(c, a)}$，所以@def:kan-pointwise的余锥就是余极限$\lambda^d$。

设$S \colon \mathcal{D} \to \mathcal{E}$是一个函子，并设$\alpha \colon F \Rightarrow S \circ K$。对$h \colon (c, a) \to (c', a')$，我们有$S(a') \circ \alpha_{c'} \circ F(h) = S(a') \circ S(K(h)) \circ \alpha_c = S(a) \circ \alpha_c$。因此，态射$S(a) \circ \alpha_c$关于$F \circ P_d$构成一个余锥，且它们可分解为$\beta_d \circ \lambda^d_{(c, a)}$，其中$\beta_d \colon L(d) \to S(d)$恰好唯一。对$g \colon d \to d'$，态射$S(g) \circ \beta_d$和$\beta_{d'} \circ L(g)$在每个$\lambda^d_{(c, a)}$上一致，因为两者都给出$S(g \circ a) \circ \alpha_c$。因此二者相等，并且$\beta$是自然的。在$(c, 1_{K(c)})$处，我们得到$\beta_{K(c)} \circ \eta_c = \alpha_c$，即@eq:kan-left。

设$\beta'$是另一个自然变换，且满足$\beta' K \circ \eta = \alpha$。那么$\beta'_d \circ \lambda^d_{(c, a)} = \beta'_d \circ L(a) \circ \eta_c = S(a) \circ \beta'_{K(c)} \circ \eta_c = S(a) \circ \alpha_c$。因此，由分解的唯一性得$\beta' = \beta$。右Kan扩张的证明就是对偶的证明。
:::

::: lean thm:kan-pointwise
:::

范畴$(K \downarrow d)$都是小范畴，因为$\mathcal{C}$是小范畴，且$\mathcal{D}$是局部小范畴。因此，当$\mathcal{E}$是余完备的（@def:lim-complete）时，每个函子$F$都有沿$K$的逐点左Kan扩张。$F$的两个左Kan扩张彼此同构，且同构保持单位；所以此时$F$沿$K$的每个左Kan扩张都是逐点的。在$\mathsf{Set}$中，@prop:lim-set给出余极限：$(\operatorname{Lan}_K F)(d)$是由满足$x \in F(c)$的对$((c, a), x)$构成的集合，模去由$((c, a), x) \sim ((c', a'), F(h)(x))$生成的等价关系，其中$h \colon (c, a) \to (c', a')$。

当$K$是全忠实函子（@def:fnt-full-faithful）时，对象$(c, 1_{K(c)})$是$(K \downarrow K(c))$中的终对象，因为对每个$a \colon K(c') \to K(c)$，恰好有一个$h \colon c' \to c$使$K(h)$。以终对象$t$为终对象的范畴上的余极限，就是在$t$处的取值，余投影为$1$。因此，沿全忠实函子$K$的逐点左Kan扩张的单位$\eta_c$是同构，而$\operatorname{Lan}_K F$在相差同构的意义上是$F$的扩张。

## 实例

@fig:kan-comma计算两个偏序集之间函子的逗号范畴。偏序集中至多有一个态射$K(c) \to d$，因此$(K \downarrow d)$是由满足$K(c) \le d$的元素$c$构成的满子偏序集。

::: figure fig:kan-comma {fig=f6-kan-comma width=0.95}
从偏序集$x \le z \ge y$到链$0 < 1 < 2$的函子$K$的逗号范畴$(K \downarrow d)$。左图：函子$K$，满足$K(x) = 0$、$K(y) = 1$和$K(z) = 2$。右图：逗号范畴$(K \downarrow 0)$、$(K \downarrow 1)$和$(K \downarrow 2)$，其中对象用墨色标出。它们分别有$1$、$2$、$3$个对象，以及$1$、$2$、$5$个态射。范畴$(K \downarrow 1)$是离散的，$(K \downarrow 2)$有终对象$z$，所以对每个$F$都有$(\operatorname{Lan}_K F)(1) = F(x) \sqcup F(y)$和$(\operatorname{Lan}_K F)(2) = F(z)$。程序取$F$，满足$F(x) = \{0\}$和$F(y) = F(z) = \{0, 1\}$，其中$F(x \le z)$把$0$映到$0$，$F(y \le z)$是恒等映射。它计算$\operatorname{Lan}_K F$和$\operatorname{Ran}_K F$，得到的大小是$1$、$3$、$2$，以及$1$、$2$、$2$。
:::

另三个实例把公式与先前结果作对照。

1. *余极限。* 沿$! \colon \mathcal{C} \to \mathsf{1}$，投影$(! \downarrow \ast) \to \mathcal{C}$是同构，因此@eq:kan-pointwise给出$\operatorname{colim} F$，如@prop:kan-limits所示。
2. *恒等函子。* 沿$1_{\mathcal{C}}$，公式再次给出$F$（@exr:kan-comma-identity）。
3. *诱导的$G$-集。* 沿$i \colon \mathsf{B}H \to \mathsf{B}G$，$(i \downarrow \ast)$的对象是元素$g \in G$，态射$g' \to g$就是满足$g h = g'$的$h \in H$。因此$\mathsf{Set}$中的余极限就是$G \times X$，模去$(g h, x) \sim (g, h \cdot x)$，即@eq:kan-induced；而$g'$的作用方式是$[g, x] \mapsto [g' g, x]$。对偶地，$(\ast \downarrow i)$对每个$h \in H$有一个态射$g \to h g$，其极限是所有满足$x_{h g} = h \cdot x_g$的族$(x_g)$构成的集合，即$\operatorname{Hom}_H(G, X)$。

::: check chk:kan-pointwise
1. 对@fig:kan-comma中的函子$K$，列出$(0 \downarrow K)$的对象和态射。对$|F(x)| = |F(y)| = |F(z)| = 2$，计算$(\operatorname{Ran}_K F)(0)$，其中两个映射$F(x) \to F(z)$和$F(y) \to F(z)$都等于恒等映射。
2. 假设对任何$c$，都不存在态射$K(c) \to d$。求$(\operatorname{Lan}_K F)(d)$。
3. 设$G = \mathbb{Z}/2$，$H = \{0\}$。用公式求$|X| = 3$时的$|(\operatorname{Lan}_i X)(\ast)|$和$|(\operatorname{Ran}_i X)(\ast)|$。
:::
