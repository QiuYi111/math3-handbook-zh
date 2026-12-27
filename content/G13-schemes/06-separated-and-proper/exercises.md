---
title: 练习
---

::: exercise exr:vlc-limits {level=1}
求$(t^2 : t : 1)$和$(1/t : 1/t^2 : 1)$在$\mathbb{P}^2$中于$t = 0$处及$t = \infty$处的极限。
:::

::: exercise exr:vlc-reduction {level=1}
将点 $(6 : 10 : 15)$ 模 $\mathbb{P}^2(\mathbb{Q})$、$2$、$3$ 和 $5$ 化简。然后找出一个点，其模 $(1 : 1 : 0)$ 的化简结果为 $2$，模 $(0 : 1 : 1)$ 的化简结果为 $3$。
:::

::: exercise exr:vlc-diagonal-line {level=1}
1. 求$\mathbb{A}^1_k \times_k \mathbb{A}^1_k = \operatorname{Spec} k[x, y]$中$\mathbb{A}^1_k$的对角线对应的理想。
2. 设$k = \mathbb{R}$，设$P$为$\mathbb{A}^1_{\mathbb{R}}$中的点$(x^2 + 1)$。求乘积中落在点对$(P, P)$上方的所有点。其中哪些点在对角线上？
:::

::: exercise exr:vlc-closed-immersion {level=1}
由@def:vlc-proper证明闭浸入是恰当的。开浸入在什么情形下是恰当的？
:::

::: exercise exr:vlc-composition {level=2}
设$f : X \to Y$和$g : Y \to Z$是分离的。证明$g \circ f$是分离的。将$X$在$Z$上的对角线写成两个态射的复合。
:::

::: exercise exr:vlc-two-planes {level=2}
将$\mathbb{A}^2_k$的两个副本$U_1$和$U_2$沿原点的补集按恒等映射粘合。设$X$为所得结果。

1. 证明$U_1 \cap U_2$不是仿射的，且$X$在$k$上不是分离的。
2. 找出$X \to \operatorname{Spec} k$的赋值图，该图有两个提升。
3. $X \to \operatorname{Spec} k$是否是准分离的？
:::

::: exercise exr:vlc-open-point {level=2}
设$R$是一个离散赋值环，其分式域为$K$。证明$\operatorname{Spec} K \to \operatorname{Spec} R$是有限型且准有限的，并且不是恰当的。对每个赋值环$R$，它都是有限型的吗？
:::

::: exercise exr:vlc-proper-affine {level=2}
设$A$是一个环，使得$\operatorname{Spec} A$在域$k$上是恰当的。证明$A$在$k$上有限维。考察$\operatorname{Spec} A$在$\mathbb{P}^1_k$中的像，在元素$a \in A$作用下。
:::

::: exercise exr:vlc-image {level=2}
设$X$在$S$上是恰当的，$Y$在$S$上是分离的，且$u : X \to Y$是一个$S$-态射。

1. 用赋值判别准则证明$u(X)$是闭的。使用@thm:vlc-closed-image，而不用@prop:vlc-image。
2. 设$S = \operatorname{Spec} k$，且设$Y$在$k$上是仿射且有限型的。证明$u(X)$是有限集。
:::

::: exercise exr:vlc-cancel {level=3}
设$f : X \to Y$和$g : Y \to Z$是态射，使得$g \circ f$是恰当的，$g$是分离的。证明$f$是恰当的。然后给出一个例子，其中$g \circ f$恰当，$g$不分离，$f$不恰当。
:::

::: exercise exr:vlc-g7 {level=3}
设$k$是代数闭的。

1. 证明@prop:vlc-g7。先说明$(Y \times_k Y)_0$是预簇$Y_0$与自身的乘积，且两者有相同的闭集。
2. 设$Y$在$k$上是约化且恰当的。证明$Y_0$是一个完备簇。
:::

::: exercise exr:vlc-dvr-not-enough {level=3}
设$V$是环$k[x^{1/n}]_{(x^{1/n})}$的并，这里$n \ge 1$，这些环位于域$k(x^{1/n})$的并$K$之中。

1. 证明$V$是一个赋值环，其值群为$\mathbb{Q}$，且$j : \operatorname{Spec} K \to \operatorname{Spec} V$是有限型的开浸入。
2. 证明$j$的每个以离散赋值环为底环的赋值图都恰好有一个提升。
3. 证明$j$不是恰当的。在@sec:vlc-valuative-proper中，我们说过：在良好的基上，离散赋值环就足够了。这一命题的哪个假设不成立？
:::

::: exercise exr:vlc-plane {level=3}
证明态射$(x : y) : \mathbb{A}^2_k \setminus \{0\} \to \mathbb{P}^1_k$不能延拓到$\mathbb{A}^2_k$。证明@thm:vlc-extend在哪一步失效？
:::

::: exercise exr:vlc-valuations {level=3}
证明$x \mapsto \mathcal{O}_{\mathbb{P}^1_k, x}$是从$\mathbb{P}^1_k$的点到$k(t)$中包含$k$的赋值环的双射。这里$k(t)$本身也算作一个赋值环。哪个点给出它？
:::

::: exercise exr:vlc-curves-isomorphic {level=3}
设$C$和$C'$是关于$k$的正规曲线，其函数域在$k$上同构。证明$C$和$C'$在$k$上同构。
:::

::: exercise exr:vlc-quasi-finite {level=4 source=grothendieck1966}
设$Y$是诺特概形，$f : X \to Y$是恰当的准有限态射。利用@thm:mph-zariski证明$f$是有限的。给出一个满射、分离但非有限的准有限态射的例子。
:::

::: exercise exr:vlc-random {level=2 compute=true}
编写一个程序，找出一个没有公因数的整数向量，对应于点$\mathbb{P}^n(\mathbb{Q})$。对于$100$个随机点$\mathbb{P}^3(\mathbb{Q})$以及所有小于$30$的素数，将该向量约简，并与@alg:vlc-reduce的结果进行比较。为何必须比较点而非向量？
:::

::: exercise exr:vlc-lean {level=2 lean=true}
在 Lean 中陈述并证明：概形的闭浸入是 proper（恰当）的。不要使用 proper 态射的实例：给出该定义的三个部分。
:::

::: lean exr:vlc-lean
:::

## 讨论讨论

1. 向朋友解释：为什么在度量空间中，“每个序列至多有一个极限”和“对角线是闭的”说的是同一件事。对概形来说，什么取代了序列？
2. 有理数有分母，但$\mathbb{P}^1$的有理点是整点。这两件事怎么能同时成立？
3. 定义在域上的 proper（恰当）概形，具有紧致流形的哪些性质？图中对紧集的哪个描绘在这里是错的？

项目：选取$\mathbb{P}^2(\mathbb{Q})$中的一个有理点和一个定义在$\mathbb{Z}$上、经过该点的平面三次曲线。将该点和该曲线对模小于$30$的素数做约化，并标出那些素数：在这些素数处，约化后的点位于约化后的曲线上，并且是奇点。
