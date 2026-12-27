---
title: 一个基上的方案
---

## 具有结构态射的方案

$\mathbb{R}$上的代数是一个带有从$\mathbb{R}$出发的同态的环。对于方案，箭头方向相反，而且底可以是任意方案。

::: definition def:fpr-over (基上的方案)
设$S$为一个方案。**S-方案**是一个方案$X$，连同态射$X \to S$，称为*结构态射*。从$X$到$Y$的*$S$-态射*是态射$h : X \to Y$，使得$h$与$Y \to S$的复合等于$X$的结构态射。我们把$S$-态射的集合记作$\operatorname{Hom}_S(X, Y)$。若$S = \operatorname{Spec} A$，我们也说*$A$-方案*和*$A$-态射*。
:::

::: lean def:fpr-over
:::

由@thm:aff-adjunction可知，一个$A$-方案就是方案$X$，连同同态$A \to \Gamma(X, \mathcal{O}_X)$。所以所有环$\mathcal{O}_X(U)$都是$A$-代数，而这些限制映射是$A$-线性的。一个态射是$A$-态射，当且仅当它的函数拉回是$A$-线性的。对于域，这就是@rem:lrs-linear的条件。取$S = \operatorname{Spec} k$，我们就得到@sec:schm-points中的$k$-方案和$k$-态射。每个方案都以唯一一种方式成为$\mathbb{Z}$-方案（@cor:aff-canonical-map），而且所有态射都是$\mathbb{Z}$-态射。

::: example ex:fpr-over (三个基上的相同方案)
设 $X = \operatorname{Spec}\mathbb{C}$。有多少个态射 $X \to X$？

1. 在$\mathbb{C}$上有一个，就是恒等式。
2. 在$\mathbb{R}$上有两个：恒等映射和复共轭。
3. 在$\mathbb{Z}$上，每个域同态$\mathbb{C} \to \mathbb{C}$对应一个。这样的同态有无穷多个。

现在设$X = \mathbb{A}^1_{\mathbb{C}} = \operatorname{Spec}\mathbb{C}[t]$。一个$\mathbb{C}$-态射$\operatorname{Spec}\mathbb{C} \to X$是一个数$c$，即$t$的像。一个在$\mathbb{Z}$上的态射是一个数，再加上一个同态$\mathbb{C} \to \mathbb{C}$。
:::

一个$S$-态射$S \to X$称为$X \to S$的*截面*。圆的整数解是$C \to \operatorname{Spec}\mathbb{Z}$的截面。对于一个域$k$，$X \to \operatorname{Spec} k$的截面是满足$k \to \kappa(x)$为同构（@prop:schm-points）的点$x$。它们被称为*$k$-有理点*，构成集合$X(k)$。

## 纤维积

设$X$和$Y$是$S$-方案。我们寻找这样的$S$-方案：它的点是$X$的一个点与$Y$的一个点组成的对。这里的“点”指取值于方案$T$的点。F6给出了这一一般概念（@def:lim-pullback）。

::: definition def:fpr-fibre-product (概形的纤维积)
设$f : X \to S$和$g : Y \to S$是方案的态射。方案$X$和$Y$在$S$上的**纤维积**是方案$X \times_S Y$，连同态射$p : X \times_S Y \to X$和$q : X \times_S Y \to Y$，使得$f \circ p = g \circ q$，并具有如下泛性质：对每个方案$T$，以及所有满足$f \circ a = g \circ b$的态射$a : T \to X$和$b : T \to Y$，存在唯一的态射$h : T \to X \times_S Y$，使得$p \circ h = a$且$q \circ h = b$。我们记作$h = (a, b)$。
:::

::: lean def:fpr-fibre-product
:::

定义说明，方块@fig:fpr-square在方案范畴中是一个拉回。就取值于$T$的点而言，我们有一个双射。
$$ (X \times_S Y)(T) \to X(T) \times_{S(T)} Y(T) , \qquad h \mapsto (p \circ h, q \circ h) , $$ {#eq:fpr-functor}
对每个方案$T$，这个双射都是自然的，即关于$T$自然。这里$X(T)$是所有态射$T \to X$的集合。只有当$X$是$k$-方案且$k$是域本身时，$X(k)$才表示$k$-态射，如@sec:schm-points所示。右边是集合的纤维积：在$S(T)$中有相同像的对$(a, b)$。如果$T$是一个$S$-方案，我们可以限制到$S$-态射，从而得到
$$ \operatorname{Hom}_S(T, X \times_S Y) = \operatorname{Hom}_S(T, X) \times \operatorname{Hom}_S(T, Y) . $$ {#eq:fpr-functor-base}
所以$X \times_S Y$是$X$与$Y$在$S$-方案范畴中的积。

::: figure fig:fpr-square {fig=g13-fpr-square width=0.66}
纤维积的泛性质。每一对在$S$上一致的对$(a, b)$，都恰好来自一个态射$h$，即虚线箭头。
:::

纤维积在满足$p$和$q$的唯一同构意义下是唯一的。这对每个拉回都成立，因为$h$的唯一性。下一节将证明它总是存在。我们通常用等号表示这样的同构。

有几个事实只由泛性质推出。我们有$X \times_S S = X$和$X \times_S Y = Y \times_S X$。对于$S$-态射$u : X \to X'$和$v : Y \to Y'$，存在一个态射$u \times v : X \times_S Y \to X' \times_S Y'$，由对$(u \circ p, v \circ q)$给出。两个恒等态射组成的对给出*对角线*
$$ \Delta_X = (\mathrm{id}_X, \mathrm{id}_X) : X \to X \times_S X . $$ {#eq:fpr-diagonal}
在取值于$T$的点上，它表现为$a \mapsto (a, a)$。第六章用对角线的这个性质排除有两个原点的直线。一个$S$-态射$u : X \to Y$有*图像*$(\mathrm{id}_X, u) : X \to X \times_S Y$，而@exr:fpr-graph把图像与$Y$的对角线联系起来。

::: example ex:fpr-equal-functions (你所熟悉的纤维积)
1. 设$f_1, f_2 : X \to \mathbb{A}^1_{\mathbb{Z}}$是定义在$X$上的两个函数。$f_1$与$f_2$在$\mathbb{A}^1_{\mathbb{Z}}$上的纤维积，其$T$-值点为$(a, b)$，且满足$a^\flat(f_1) = b^\flat(f_2)$。它是方程$f_1(x) = f_2(x')$在$X$两个点上的解。
2. 设$S$是方案$S'$的一个开子方案，且$X$和$Y$是$S$-方案。两个态射$T \to S$在作为指向$S'$的态射时相等时才相等。因此$X \times_S Y = X \times_{S'} Y$。
:::

基础很重要。当基础的环变大时，两个点必须在更多方面一致，因此乘积会变小。我们会看到$\operatorname{Spec}\mathbb{C} \times_{\mathbb{C}} \operatorname{Spec}\mathbb{C}$是一个点，乘积$\mathbb{R}$有两个点，而乘积$\mathbb{Q}$有无穷多个点。这里$\times_{\mathbb{C}}$代表$\times_{\operatorname{Spec}\mathbb{C}}$。

::: check chk:fpr-base
1. 设$A$为一个环。有哪些$A$-态射$\mathbb{A}^1_A \to \mathbb{A}^1_A$？
2. 找出所有$\mathbb{R}$-态射$\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}[t]$。它们的像是什么？
3. 用@eq:fpr-functor证明$X \times_X Y = Y$对每个态射$Y \to X$成立。
4. 设$u : X \to Y$为一个$S$-态射。$u$是否由其图确定？哪一个复合能还原出$u$？
:::
