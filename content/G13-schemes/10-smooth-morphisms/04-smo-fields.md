---
title: 场的微分
---

一个点的余域是基域的有限生成扩张，我们稍后会将其微分与方案的微分进行比较。$\Omega_{K/k}$在什么情况下衡量$K$的独立参数个数？在特征$p$的情形下需谨慎：$x^p - t$的导数是$0$。

::: proposition prop:smo-fields (域扩张的微分) {lean="none: the proof is long and is left to a later pass"}
设$K/k$是域的有限生成扩张。

1. 设 $k \subseteq L \subseteq K$中$K/L$有限且可分。则$K \otimes_L \Omega_{L/k} \to \Omega_{K/k}$是同构。特别地，$\Omega_{K/L} = 0$。
2. 如果$k$是完备域，那么$\dim_K \Omega_{K/k} = \operatorname{trdeg}_k K$。
3. 如果$\Omega_{K/k} = 0$，则$K/k$是有限且可分离的。
:::

::: proof
1. 由 A5，@thm:sepn-primitive-element，其中$K = L[x]/(g)$，且$g$不可约且可分离。设$\theta$是$x$的等价类，因此$g'(\theta) \neq 0$。设$D : L \to M$是到$K$-向量空间的$k$-导子，且$g^D \in M[x]$的系数为$D(g_i)$。$D$到$K$的扩张被$D(\theta)$确定，唯一条件是$g^D(\theta) + g'(\theta)D(\theta) = 0$。它恰好有一个解。所以每个导子都以唯一方式扩张。由@thm:smo-sequences，$\alpha$是单射，且其像是一个直和项。$\Omega_{K/L}$上的每个线性映射都扩张导子$0$，因此就是$0$。故$\Omega_{K/L} = 0$。
2. 由 G7，@lem:vdim-separating，存在$K/k$的一个超越基$x_1, \dots, x_d$，使得$K$在$L = k(x_1, \dots, x_d)$上是有限且可分的。域$L$是多项式环的局部化。所以由@prop:smo-jacobian和@prop:smo-base-change，$dx_1, \dots, dx_d$是$\Omega_{L/k}$的一组基。由第1部分，它也是$\Omega_{K/k}$的一组基。
3. 在特征$0$时，域$k$是完备域。由第2部分，该扩张是代数的，因而是有限的，且是可分的。现在设特征为$p$。

    *主张：* $K = k(K^p)$。否则，我们从$k(K^p)$出发，逐个添加有限多个元素，舍去不需要的元素，得到$K$。设$\theta$是最后添加到域$L$中的那个元素。则$\theta \notin L$且$\theta^p \in L$，所以$K = L[x]/(x^p - \theta^p)$。$x^p - \theta^p$的导数是$0$，因此$\Omega_{K/L} \cong K$。但$\Omega_{K/L}$是$\Omega_{K/k} = 0$的商。这证明了该主张。

    重复该命题可得$K = k(K^{p^m})$对所有$m$成立。设$x_1, \dots, x_d$是$K/k$和$L = k(x_1, \dots, x_d)$的一个超越基。元素$\theta \in K$在$L$上的极小多项式是$h(x^{p^m})$，其中$h$可分（由 A5，@prop:sepn-inseparable-form，多次应用可得）。所以$\theta^{p^m}$在$L$上可分。由于$K/L$是有限扩张，一个$m$对有限生成元集合就足够，进而对$K$的所有元素都足够。故$K = k(K^{p^m})$在$L$上可分。由第1部分，$\Omega_{K/k}$的维数为$d$。所以$d = 0$，且$K$在$k$上是有限且可分的。
:::

::: example ex:smo-inseparable-field (带有微分的域扩张)
设$k = \mathbb{F}_p(t^p) \subset K = \mathbb{F}_p(t)$。则$K = k[x]/(x^p - t^p)$，且$x^p - t^p$的导数为$0$。所以$\Omega_{K/k} = K\,dt$的维数为$1$，但超越次数为$0$。域$k$不是完备域，所以第2部分不适用。函数$t$在导子意义下不是常数，尽管$t^p \in k$。

几何上，这是在一般点处直线的弗罗贝尼乌斯映射，$t \mapsto t^p$。它在点上是双射的，但在每个点处其导数为$0$。
:::

::: check chk:smo-fields
1. 求$\Omega_{K/k}$在$k = \mathbb{Q}$与$K = \mathbb{Q}(x, \sqrt{x^3 - x})$上的基，并将$dy$表示为$y = \sqrt{x^3 - x}$。
2. 设 $K = \mathbb{F}_p(s, t)$。求 $\Omega_{K/k}$ 在 $k = \mathbb{F}_p$、$\mathbb{F}_p(s)$、$\mathbb{F}_p(s^p, t^p)$下的维数。
3. 第1部分的证明在哪里用到了$K/L$的可分性？
:::
