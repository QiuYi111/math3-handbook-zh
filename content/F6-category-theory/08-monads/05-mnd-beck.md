---
title: 贝克单子定理
---

比较函子$K \colon \mathcal{D} \to \mathcal{C}^T$对幺半群和带基点的集合是同构的，对空间则不是等价的。本节探讨$K$在什么情况下是等价的。**贝克定理**给出了一个关于特定形式余等化子的条件。

## 分裂余等化子

::: definition def:mnd-split-coequalizer (分裂余等化子)
范畴中的**分裂余等化子**是由态射$f, g \colon A \to B$、$e \colon B \to C$、$s \colon C \to B$和$t \colon B \to A$构成的图示，满足
$$ e \circ f = e \circ g , \qquad e \circ s = 1_C , \qquad f \circ t = 1_B , \qquad g \circ t = s \circ e . $$
:::

::: lean def:mnd-split-coequalizer
:::

这个名字是名副其实的：$e$是$f$和$g$的余等化子。设$h \colon B \to Z$满足$h \circ f = h \circ g$。则
$$ h = h \circ f \circ t = h \circ g \circ t = h \circ s \circ e , $$
所以$h$由$h \circ s$经$e$分解。分解是唯一的，因为$e$是分裂满射，从而是满射（@def:cat-split）。这四个方程都是复合之间的等式，所以每个函子都把分裂余等化子送到分裂余等化子。这就是该定义的原因：分裂余等化子就是每个函子都保持的余等化子。@fig:mnd-split画出了图示和主要实例。

::: figure fig:mnd-split {fig=f6-mnd-split width=0.9}
一个分裂余等化子及其两个截面，以及单子的每个代数所给出的分裂余等化子。左图：两个映射$f, g \colon A \to B$、一个映射$e \colon B \to C$，以及截面$s \colon C \to B$和$t \colon B \to A$。方程为$e \circ f = e \circ g$、$e \circ s = 1$、$f \circ t = 1$和$g \circ t = s \circ e$，它们使$e$成为$f$和$g$的余等化子。右图：对于单子$T$的一个代数$(X, a)$，配对$\mu_X$、$T(a)$，有余等化子$a$和截面$\eta_X$、$\eta_{T(X)}$。程序对 maybe 单子的$6$个代数和幂集单子在含$1$、$2$或$3$个点的集合上的$9$个代数，分别验证这四个方程。
:::

以下是三个实例。

1. *代数。* 设 $(X, a)$ 为 $T$ 的一个代数。取 $f = \mu_X$、$g = T(a)$、$e = a$、$s = \eta_X$ 和 $t = \eta_{T(X)}$。这四个方程分别是该代数的结合律、单位律、单子的左单位律，以及自然性 $T(a) \circ \eta_{T(X)} = \eta_X \circ a$。
2. *满射。* 在$\mathsf{Set}$中，设$e \colon B \to C$是满射，并有截面$s$。设$A = \{(b, b') : e(b) = e(b')\}$带有两个投影$f$和$g$，且设$t(b) = (b, s(e(b)))$。则$f \circ t = 1$和$g \circ t = s \circ e$。
3. *分裂幂等元。* 设$e \circ s = 1_C$，并令$p = s \circ e$。则$1_B, p \colon B \to B$、$e$、$s$和$t = 1_B$构成一个分裂余等化子，因为$e \circ p = e \circ s \circ e = e$。

设$G \colon \mathcal{D} \to \mathcal{C}$是一个函子。若$G(f)$和$G(g)$是$\mathcal{C}$中某个分裂余等化子的一部分，则称$\mathcal{D}$中的配对$f, g \colon A \to B$是$G$-分裂的。构造这种配对的余等化子，是构造极限（@def:lim-preserves）的对偶。

## 单子函子

::: definition def:mnd-monadic (单子函子)
函子$G \colon \mathcal{D} \to \mathcal{C}$称为**单子的**，如果它有左伴随$F$，且单子$T = G F$的比较函子$K \colon \mathcal{D} \to \mathcal{C}^T$是范畴的等价。
:::

::: lean def:mnd-monadic
:::

所以$\mathcal{D}$的对象就是$T$的代数（在等价意义下）。以下是三个实例。

1. 遗忘函子$\mathsf{Mon} \to \mathsf{Set}$是单子的，且$K$是同构（@thm:mnd-list-monoids）。
2. 从带点集合到$\mathsf{Set}$的遗忘函子是单子的，其单子为 maybe 单子。
3. 对于每个单子$T$，函子$U^T \colon \mathcal{C}^T \to \mathcal{C}$是单子的，因为由@thm:mnd-initial-terminal中的唯一性，它的比较函子是$\mathcal{C}^T$的恒等函子。

::: theorem thm:mnd-beck (贝克单子定理)
设$G \colon \mathcal{D} \to \mathcal{C}$有左伴随$F$。则$G$是单子当且仅当$G$创造$G$-分裂对的余等化子。
:::

::: proof
我们证明该条件使$G$成为单子，而@exr:mnd-beck证明其逆命题。设$\eta$和$\varepsilon$为单位和余单位，设$T = G F$，设$K$为比较函子。

1. 自由呈现是$G$-分裂的。设$(X, a)$为一个代数。在$\mathcal{D}$中的对$F(a), \varepsilon_{F(X)} \colon F T(X) \to F(X)$经$G$映射到$T(a)$和$\mu_X$。由上述第一种情形可知，$a$带有$s = \eta_X$和$t = \eta_{T(X)}$是该对的分裂余等化子。
2. *$K$本质上是满射。* 根据假设，第1步给出了该对的一个余等化子$q \colon F(X) \to Y$，以及它与$\varphi \circ G(q) = a$之间的同构$\varphi \colon G(Y) \to X$。我们证明$\varphi$是代数间的态射$K(Y) \to (X, a)$，即$\varphi \circ G(\varepsilon_Y) = a \circ T(\varphi)$。映射$G(q) = \varphi^{-1} \circ a$是分裂满射，$T(G(q))$也是分裂满射。因此，只需在$T(G(q))$之后比较两边。$\varepsilon$在$q$处的自然性给出$\varphi \circ G(\varepsilon_Y) \circ T(G(q)) = \varphi \circ G(q) \circ \mu_X = a \circ \mu_X$。另一边是$a \circ T(\varphi \circ G(q)) = a \circ T(a)$。由$(X, a)$的结合律，这两边相等。如果一个代数间的态射在$\mathcal{C}$中是同构，那么它的逆也是代数间的态射。所以$K(Y) \cong (X, a)$。
3. 每个 $\varepsilon_Y$ 都是余等化子。$F G(\varepsilon_Y), \varepsilon_{F G(Y)} \colon F G F G(Y) \to F G(Y)$ 通过 $G$ 映射到 $T(G(\varepsilon_Y))$ 和 $\mu_{G(Y)}$。它们具有来自代数 $K(Y)$ 的分裂余等化子 $G(\varepsilon_Y)$。$\varepsilon$ 在 $\varepsilon_Y$ 上的自然性表明 $\varepsilon_Y$ 余等化了该对。由于 $G$ 反射余等化子，$\varepsilon_Y$ 是余等化子，因此是满射。所以 $G$ 是忠实的：由 $G(h) = G(h')$ 我们得到 $h \circ \varepsilon_Y = \varepsilon_{Y'} \circ F G(h) = h' \circ \varepsilon_Y$。然后 $K$ 也是忠实的，因为 $K(h) = G(h)$。
4. *$K$是满的。* 设$u \colon K(Y) \to K(Y')$是代数间的态射，因此$u \circ G(\varepsilon_Y) = G(\varepsilon_{Y'}) \circ T(u)$。令$k = \varepsilon_{Y'} \circ F(u) \colon F G(Y) \to Y'$。$\varepsilon$在$F(u)$和$\varepsilon_{Y'}$处的自然性给出
$$ k \circ \varepsilon_{F G(Y)} = \varepsilon_{Y'} \circ F G(\varepsilon_{Y'}) \circ F T(u) = \varepsilon_{Y'} \circ F(u \circ G(\varepsilon_Y)) = k \circ F G(\varepsilon_Y) . $$
由第3步，有$k = h \circ \varepsilon_Y$，其中$h \colon Y \to Y'$。那么由三角恒等式和$\eta$的自然性，可得$G(h) = G(h) \circ G(\varepsilon_Y) \circ \eta_{G(Y)} = G(k) \circ \eta_{G(Y)} = G(\varepsilon_{Y'}) \circ \eta_{G(Y')} \circ u = u$。
5. *结论。* $K$是满忠实且本质上是满射的，因此它是一个等价（@thm:eqv-criterion）。
:::

::: lean thm:mnd-beck
:::

## 代数范畴是单子的

::: proposition prop:mnd-grp-monadic (群、环和模是单子的) {lean="none: Mathlib has the theorem of Beck but not its hypotheses for groups, rings and modules, and each case needs the creation of split coequalizers, which is long"}
从$\mathsf{Grp}$、$\mathsf{CRing}$和$\mathsf{Mod}_R$到$\mathsf{Set}$的遗忘函子都是单子的。
:::

::: proof
我们给出$\mathsf{Grp}$的证明。自由群是左伴随（@prop:adj-free-group）。设$f, g \colon A \to B$是同态，并设$e \colon B \to C$、$s$和$t$是底层映射的分裂余等化子。在$C$上定义$c \cdot c' = e(s(c) s(c'))$。对$b, b' \in B$，有$s(e(b)) = g(t(b))$和$b = f(t(b))$，所以
$$ e(b) \cdot e(b') = e(g(t(b) \, t(b'))) = e(f(t(b) \, t(b'))) = e(b b') . $$
所以$e$保持乘积，同样它也保持单位元和逆元。由于$e$是满射，$B$的群公理传递到$C$，并且这是$C$上唯一使$e$成为同态的群结构。若$h \colon B \to H$是同态且满足$h \circ f = h \circ g$，则$h = (h \circ s) \circ e$，并由同样的计算$h \circ s$也是同态，因为$h(s(e(b)) s(e(b'))) = h(b b')$。所以$e$是$\mathsf{Grp}$中的余等化子。若同态$q \colon B \to Y$使$U(q)$成为余等化子，则满足$\varphi \circ q = e$的双射$\varphi$是同态，所以$q$也是余等化子。所以$U$创造这些余等化子，从而@thm:mnd-beck适用。

相同的计算适用于每种运算：环中的加法与乘法，以及模中的加法与每一项标量乘法。左伴随函子是多项式环和自由模（@ex:adj-free-three）。
:::

同样的论证适用于$\mathsf{Ring}$，它的左伴随（由@thm:aft-general得出，或显式地）是变量不可交换的多项式环。在每种情况下，$\mathsf{Set}^T$都是具有给定运算和公理的结构的范畴，精确到等价。

## 空间不是单子的。

::: proposition prop:mnd-top-not-monadic (空间不是单子的。) {lean="none: this library has only the left adjoint, not the claim that the functor is not monadic"}
遗忘函子$U \colon \mathsf{Top} \to \mathsf{Set}$有左伴随，但它不是单子的。
:::

::: proof
左伴随是离散空间函子$D$（@prop:adj-discrete-indiscrete）。伴随的双射把一个映射映为自身，所以单位和余单位都是恒等映射。因此单子$U D$是恒等单子。由@thm:mnd-initial-terminal之后的第三个实例，$K = U$，而它不是满的。所以$K$不是等价。

用@thm:mnd-beck的语言说，$U$不反映$U$-分裂对的余等化子。设$Y$是集合$\{0, 1\}$上的离散空间，$Y'$是不可分空间。恒等映射$q \colon Y \to Y'$余等化该对$1_Y, 1_Y$，且$U(q)$是$1, 1$在$\mathsf{Set}$中的分裂余等化子。但$1_Y$不能通过$q$分解，因为恒等映射$Y' \to Y$不连续。
:::

所以遗忘函子的单子所对应的代数只看到运算和方程。拓扑结构不是这种形式。@sec:mnd-ultrafilter表明紧豪斯多夫空间是这种形式，其中超滤子代替了列表。

::: check chk:mnd-beck
1. 在带基点集合$(X, x_0)$上的也许单子的一个代数的分裂余等化子中，$T(a)$在$T(T(X))$的两个新点上是怎样的？
2. 为什么每个函子都保持分裂余等化子，而并非每个函子都保持余等化子？
3. 遗忘函子$\mathsf{Haus} \to \mathsf{Set}$是单子的吗？利用离散空间是豪斯多夫空间这一事实。
:::
