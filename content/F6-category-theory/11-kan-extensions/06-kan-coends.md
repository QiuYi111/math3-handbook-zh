---
title: 端与余端
---

本节定义余端与端，即双变量函子沿对角线的余极限与极限。它们用一种记号写出逐点公式、自然变换和模的张量积。

## 余楔与余端

设$H \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$为一个函子。对于$f \colon c \to c'$，用$H(f, c) \colon H(c', c) \to H(c, c)$和$H(c', f) \colon H(c', c) \to H(c', c')$分别表示$H$在$(f, 1_c)$和$(1_{c'}, f)$上的值。

::: definition def:kan-coend (余端与端)
$H$的一个*cowedge（余楔）*是一个对象$e$，连同一族态射$w_c \colon H(c, c) \to e$，使得
$$ w_c \circ H(f, c) = w_{c'} \circ H(c', f) \quad \text{for each } f \colon c \to c' . $$ {#eq:kan-cowedge}
$H$的一个**余端**是一个泛余楔$(\int^{c} H(c, c), w)$：对每个余楔$(e, v)$，恰有一个$u \colon \int^{c} H(c, c) \to e$使得对所有$c$都有$u \circ w_c = v_c$。对偶地，一个*楔*是一族$w_c \colon e \to H(c, c)$，满足$H(c, f) \circ w_c = H(f, c') \circ w_{c'}$，而一个*端*$\int_{c} H(c, c)$是泛楔。
:::

::: lean def:kan-coend
:::

当$\mathcal{C}$是小范畴且$\mathcal{E} = \mathsf{Set}$时，余端是集合
$$ \int^{c} H(c, c) = \Big( \coprod_c H(c, c) \Big) \Big/ \big( H(f, c)(x) \sim H(c', f)(x) \text{ for } f \colon c \to c' \text{ and } x \in H(c', c) \big) , $$
（模去由所给规则生成的等价关系）。它是两个映射$\coprod_{f} H(c', c) \to \coprod_c H(c, c)$的余等化子，如@def:lim-equalizer所示。端是满足对所有$f \colon c \to c'$都有$H(c, f)(x_c) = H(f, c')(x_{c'})$的族$(x_c) \in \prod_c H(c, c)$构成的集合。@fig:kan-coend画出了条件@eq:kan-cowedge，并计算了一个余端和一个端。

::: figure fig:kan-coend {fig=f6-kan-coend width=0.95}
楔条件，以及 $\mathsf{B}S_3$ 的同态函子的余端。左图：$H \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ 的一个楔是满足每个 $f \colon c \to c'$ 的 $w_c \colon H(c, c) \to e$ 的族，即 $w_c \circ H(f, c) = w_{c'} \circ H(c', f)$。余端是 universal 楔。右图：对于 $\mathcal{C} = \mathsf{B}S_3$ 和 $H$，同态函子 $H(\ast, \ast) = S_3$ 和 $f$ 分别通过 $x \mapsto x f$ 和 $x \mapsto f x$ 作用。余端在 $x f \sim f x$ 意义下等于 $S_3$，即共轭类集合：$3$ 个类，包含 $1$、$2$ 和 $3$ 个元素。程序计算这些类以及余端，即所有 $f$ 上满足 $f a = a f$ 的元素集合 $a$。余端有 $1$ 个元素，因为 $S_3$ 的中心是 $\{1\}$。
:::

下面给出三个例子。

1. *共轭类。* 对于群$G$和$\mathsf{B}G$的同函子，规则$x f \sim f x$就是$y \sim f y f^{-1}$，其中$y = x f$。所以余端是$G$的共轭类集合（@def:act-conjugacy-class），端是中心（@def:hom-center）。
2. *平衡积。* 设 $H$ 在 $A$ 上有右作用，在 $X$ 上有左作用。让 $H$ 作用于 $A \times X$ 的两个坐标，在第一个坐标上用 $A$ 上的作用，在第二个坐标上用 $X$ 上的作用。把各个有序对按 $(a h, x) \sim (a, h \cdot x)$ 认作等价，得到的集合 $A \times_H X$ 就是沿 $\mathsf{B}H$ 取的余端。当 $A = G$ 时，它就是 @eq:kan-induced 中的诱导 $G$ 集。
3. *自然变换。* 下一个命题将$\operatorname{Nat}(F, G)$表示为一个端。对于$\mathsf{B}G$的恒等函子，它再次给出中心。

::: proposition prop:kan-end-nat (自然变换作为端)
设$\mathcal{C}$是小范畴，$\mathcal{D}$是局部小范畴，$F, G \colon \mathcal{C} \to \mathcal{D}$是函子。则
$$ \operatorname{Nat}(F, G) = \int_{c} \mathcal{D}(F(c), G(c)) , $$ {#eq:kan-end-nat}
是$\mathcal{C}^{\mathrm{op}} \times \mathcal{C}$上的函子$(c', c) \mapsto \mathcal{D}(F(c'), G(c))$的端。
:::

::: proof
端的一个元素是一族$\alpha_c \in \mathcal{D}(F(c), G(c))$。对于$f \colon c \to c'$，映射$H(c, f)$将$\alpha_c$映到$G(f) \circ \alpha_c$，而$H(f, c')$将$\alpha_{c'}$映到$\alpha_{c'} \circ F(f)$。所以这族元素满足的条件是$G(f) \circ \alpha_c = \alpha_{c'} \circ F(f)$，这正是$\alpha$的自然性。
:::

::: lean prop:kan-end-nat
:::

## 逐点公式作为余端

::: proposition prop:kan-coend-formula (逐点公式作为余端) {lean="none: Mathlib has the coend as a colimit but no computation of it for sets and no link to the pointwise left Kan extension, and comparing the two colimits is long"}
设$K \colon \mathcal{C} \to \mathcal{D}$和$F \colon \mathcal{C} \to \mathsf{Set}$为函子，其中$\mathcal{C}$是小范畴，$\mathcal{D}$是局部小范畴。则
$$ (\operatorname{Lan}_K F)(d) \cong \int^{c} \mathcal{D}(K(c), d) \times F(c) . $$ {#eq:kan-coend-formula}
:::

::: proof
令$H(c', c) = \mathcal{D}(K(c'), d) \times F(c)$。对于$f \colon c \to c'$，映射$H(f, c)$将$(a, x)$映到$(a \circ K(f), x)$，而$H(c', f)$将$(a, x)$映到$(a, F(f)(x))$。所以余端是数对$(a, x)$的集合，模去$(a \circ K(f), x) \sim (a, F(f)(x))$。这正是@sec:kan-pointwise对$F \circ P_d$的余极限所给出的关系，其中$f \colon (c, a \circ K(f)) \to (c', a)$，所以@eq:kan-pointwise给出了结论。
:::

对于余完备的$\mathcal{E}$和$F \colon \mathcal{C} \to \mathcal{E}$，积$\mathcal{D}(K(c), d) \times F(c)$变成$F(c)$的余积，每个态射$K(c) \to d$对应一个拷贝，公式的形式不变。

## 模的张量积作为余端 {#sec:kan-link-a6 link=A6}

本节将本章与A6联系起来，本书其余部分不依赖本节。环$R$是只有一个对象的范畴，其同态集$R$是阿贝尔群，复合就是乘法。右$R$-模$M$是$R^{\mathrm{op}}$上的函子，且在态射上是可加的；左模$N$是$R$上的这类函子。把集合的积换成阿贝尔群的张量积，构造函子$(\ast, \ast) \mapsto M \otimes_{\mathbb{Z}} N$。这时，到阿贝尔群$e$的余楔就是同态$w \colon M \otimes_{\mathbb{Z}} N \to e$，满足对所有$r$都有$w(m r \otimes n) = w(m \otimes r n)$。这些就是@def:tnsm-balanced-map中的平衡映射$M \times N \to e$。所以这个函子的余端就是泛平衡映射；由@thm:tnsm-universal可知，它就是@def:tnsm-tensor-product中模的张量积$M \otimes_R N$。@sec:tnsm-construction中的构造就是这个余端的余等化公式。

::: check chk:kan-coends
1. 计算$\mathsf{B}(\mathbb{Z}/3)$的同函子的余端和端。
2. 计算偏序集$\mathsf{2}$的同函子的余端和端。
3. 设$A$是右$H$-集。证明$A \times_H H \cong A$，其中$H$从左作用于自身。
:::
