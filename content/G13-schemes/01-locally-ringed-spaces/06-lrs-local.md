---
title: 局部环空间
---

## 取值需要一个极大理想

一个一般的带环空间的茎可能有多个极大理想，或者没有。我们希望恰好有一个，就像在函数空间中那样。

回顾A6的内容，一个交换环$A$是局部环当且仅当$A \ne 0$，且两个非单位之和仍是非单位（@def:flen-local-ring）。那么非单位构成一个理想$\mathfrak{m}_A$，且这是唯一的极大理想（@prop:flen-local-ideal）。反之，若一个环恰好有一个极大理想$\mathfrak{m}$，则它是局部环，因为每个非单位都属于某个极大理想（@cor:rquo-nonunit-maximal），因而属于$\mathfrak{m}$。

::: definition def:lrs-local-hom (局部同态)
设$A$和$B$为局部环，其极大理想分别为$\mathfrak{m}_A$和$\mathfrak{m}_B$。环同态$\varphi : A \to B$称为**局部环之间的局部同态**，当且仅当$\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$。
:::

::: lean def:lrs-local-hom
:::

::: lemma lem:lrs-local-hom (条件的三种形式)
对于局部环的同态$\varphi : A \to B$，下列条件等价。

1. $\varphi$是局部的。
2. $\varphi^{-1}(\mathfrak{m}_B) = \mathfrak{m}_A$.
3. 如果$\varphi(a)$是$B$的单位，那么$a$是$A$的单位。

在这种情况下，$\varphi$诱导出一个字段同态 $A/\mathfrak{m}_A \to B/\mathfrak{m}_B$。
:::

::: proof
单位在每个环同态下映射为单位，因此$\varphi^{-1}(\mathfrak{m}_B)$中不含单位，且$\varphi^{-1}(\mathfrak{m}_B) \subseteq \mathfrak{m}_A$。条件1是另一个包含关系，所以条件1和条件2等价。这个包含关系说明一个非单位$a$有一个非单位$\varphi(a)$，即条件3。最后的结论由$\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$得出。
:::

::: lean lem:lrs-local-hom
:::

包含$\mathbb{Z}_{(p)} \to \mathbb{Q}$不是局部的，因为$p$变成单位。还原$\mathbb{Z}_{(p)} \to \mathbb{F}_p$是局部的。

::: definition def:lrs-locally-ringed (局部环空间)
**局部环化空间**是一个环化空间$(X, \mathcal{O}_X)$，它满足对每个$x \in X$，其茎$\mathcal{O}_{X,x}$都是局部环。我们记其极大理想为$\mathfrak{m}_x$，其剩余域为$\kappa(x) = \mathcal{O}_{X,x}/\mathfrak{m}_x$。对于函数$h \in \mathcal{O}_X(U)$和点$x \in U$，*值*$h(x) \in \kappa(x)$是芽$h_x$所在的类。

一个*局部环化空间的态射*是一个环化空间的态射$(f, f^\flat) : X \to Y$，使得对于每个$x \in X$，$f^\flat_x : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$都是局部同态。
:::

::: lean def:lrs-locally-ringed
:::

局部环化空间中任何非空开集上的茎都不是零环。因此，对于每个非空开集$U$，$1 \ne 0$在$\mathcal{O}_X(U)$中成立。环$\mathcal{O}_X(\varnothing)$是零环，但空集没有茎。因此空空间也是局部环化空间。

局部同态的复合仍是局部的（@exr:lrs-local-compose），因此局部环化空间构成一个范畴。两个局部环化空间之间的环化空间同构是该范畴中的态射，因为局部环的同构是局部的。

## 条件的含义

::: proposition prop:lrs-vanish (零点沿态射拉回为零点) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to Y$是环化空间的态射，设$X$和$Y$是局部环化空间。下列条件等价。

1. $f$是局部环化空间的态射。
2. 对于每一个开集$V \subseteq Y$，每一个$h \in \mathcal{O}_Y(V)$以及每一个满足$h(f(x)) = 0$的$x \in f^{-1}(V)$，函数$f^\flat(h)$在$x$处的值为$0$。

在这种情况下，存在一个域同态$\kappa(f(x)) \to \kappa(x)$，它对所有$h$把$h(f(x))$送到$f^\flat(h)(x)$。因此，$h(f(x)) = 0$当且仅当$f^\flat(h)(x) = 0$。
:::

::: proof
$h$在$f(x)$处的值为$0$，当且仅当芽$h_{f(x)}$属于$\mathfrak{m}_{f(x)}$。由@eq:lrs-stalk-ring，$f^\flat(h)$在$x$处的芽是$f^\flat_x(h_{f(x)})$。$\mathcal{O}_{Y,f(x)}$的每个元素都是一个芽$h_{f(x)}$。因此，条件2说明，对所有$x$，$f^\flat_x$把$\mathfrak{m}_{f(x)}$送入$\mathfrak{m}_x$，这正是条件1。这个域同态就是@lem:lrs-local-hom给出的同态，并且它是单射。
:::

## 三个例子

::: example ex:lrs-continuous (连续函数)
设$h$是拓扑空间$X$中一点$x$附近的连续实值函数。若$h(x) \ne 0$，则$h$在$x$附近的某个开集上没有零点，且$1/h$在此处连续。所以$h_x$是单位。若$h(x) = 0$，则$h_x$不是单位。因此非单位元素是环同态$\mathcal{C}_{X,x} \to \mathbb{R}$的核$h_x \mapsto h(x)$。故$\mathcal{C}_{X,x}$是局部环，$\mathfrak{m}_x$是这个核，且$\kappa(x) = \mathbb{R}$。

所以$(X, \mathcal{C}_X)$是一个局部环空间，抽象值$h(x) \in \kappa(x)$是通常的值。对于连续映射$f : X \to Y$，其与$f^\flat(h) = h \circ f$的态射满足@prop:lrs-vanish的条件2。同样，带有G7函数的空间是一个局部环空间，具有$\kappa(x) = k$，根据@prop:lrs-functions之前的说明。
:::

::: example ex:lrs-not-local (不是局部的态射)
设$R$是离散赋值环，其分式域为$K$，设$X = \{s, \eta\}$是@ex:lrs-two-point的空间，带包含映射$R \to K$。茎$R$和$K$都是局部环，所以$X$是一个局部环空间，其中$\kappa(s) = R/\mathfrak{m}_R$、$\kappa(\eta) = K$。令$T = (\{\ast\}, K)$。由@ex:lrs-map-from-point，环空间之间的态射$T \to X$是$X$的一个点，连同它的茎到$K$的一个同态。我们比较其中两个（@fig:lrs-local）。

1. *向开点。* 将 $\ast$ 映射到 $\eta$，带有恒等式 $K \to K$。这个同态是局部的。$X$ 上的函数是元素 $a \in R$，它拉回至 $a \in K$。
2. *对闭点而言。* 将 $\ast$ 映射到 $s$，带有包含关系 $R \to K$。这是一个带结构层的空间态射。但 $\pi$ 是 $\mathfrak{m}_R$ 的一个生成元，在 $K$ 中是单位，因此该包含关系不是局部的。函数 $\pi$ 在 $s$ 处的值为 $0$，其逆像在该点处的值为 $\pi \ne 0$。

在整体函数上，两个态射给出同一个同态$R \to K$。对茎的条件排除了第二个，第二章需要这一点。
:::

::: figure fig:lrs-local {fig=g13-lrs-local width=0.95}
从一个顶点出发的两个环空间态射，该点带有域$K$。左图：该点映到$\eta$，同态取$K$的恒等映射。右图：该点映到$s$，而$R$到$K$的包含映射把非单位元$\pi$映成单位元。只有左图是局部环空间态射。空心圆表示开点。
:::

::: example ex:lrs-tangent (从二重点出发的映射是切向方向)
设$P = (\{\ast\}, k[\varepsilon])$。满足$a \ne 0$的元素$a + b\varepsilon$的逆是$a^{-1} - a^{-2}b\varepsilon$，元素$b\varepsilon$的平方是$0$。所以$k[\varepsilon]$是局部环，极大理想是$(\varepsilon)$，剩余域是$k$，且$P$是局部环空间。

设$k$是代数闭域，设$Y$为G7中的仿射直线$\mathbb{A}^1$，并赋予其正则函数。它在$a$处的茎是$t$中多项式的分式$g/h$构成的环，其中$h(a) \ne 0$。我们寻找局部环空间的$k$-线性态射$P \to Y$。设$\ast \mapsto a$。函数$t - a$在$a$处为零，所以由@prop:lrs-vanish，它的拉回值为$0$。因此$t \mapsto a + b\varepsilon$（对某个$b \in k$），并且与@eq:lrs-derivative中一样，多项式$g$映到
$$ g(a + b\varepsilon) = g(a) + b \, g'(a) \, \varepsilon . $$
对每个$b$，这恰好以一种方式延拓到茎上，因为每个满足$h(a) \ne 0$的$h$都映成单位。因此，局部环空间的$k$-线性态射$P \to \mathbb{A}^1$就是由一个点和该点处一个切向量组成的对$(a, b)$。
:::

::: check chk:lrs-local
1. 这些只有一个点的环空间，哪些是局部环空间：环$\mathbb{Z}$、$\mathbb{Z}/8$、$\mathbb{Z}/6$、$k[\varepsilon]$，以及零环？
2. 包含 $k \to k[\varepsilon]$ 是局部的吗？同态 $k[\varepsilon] \to k$ 是局部的吗？
3. 在@ex:lrs-not-local中，令$\ast \mapsto s$，并用同态$R \to R/\mathfrak{m}_R$代替包含映射，点上取域$R/\mathfrak{m}_R$。这是局部环空间态射吗？
:::
