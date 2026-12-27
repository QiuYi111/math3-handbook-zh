---
title: 正则性定理
---

我们来到了本卷的主要定理。第11章的两个结果，把所有极小化子的正则性问题归结为一个关于锥的问题。第12.4节回答了这个问题。

回顾第11章中的锥。在$\mathbb{R}^k$中，*奇异极小化锥* 是一个在$\mathbb{R}^k$中的周长极小化子$C$，它是一个以$0$为顶点的锥，并且满足$0 \in \operatorname{sing} C$。

::: proposition prop:scon-no-cone (八维及以下不存在奇异锥) {lean="none: Mathlib has no sets of finite perimeter"}
对于$2 \le k \le 7$，在$\mathbb{R}^k$中不存在奇异极小化锥。
:::

::: proof
假设存在一个，设$k$是具有奇异极小化锥$C$的最小维数。由@prop:mnsr-cones-low可知$k \ge 4$。

*顶点是唯一的奇点。* 当$2 \le j < k$时，$\mathbb{R}^j$中不存在奇异极小化锥。所以@thm:mnsr-dimension-reduction以$N = k$适用于$\mathbb{R}^k$中的极小化子$C$：集合$\operatorname{sing} C$是离散的。它也是一个锥。如果它包含一点$x \ne 0$，就会包含过$x$的射线，而这不可能是离散的。因此$\operatorname{sing} C = \{0\}$。

*其余部分是平的。* 设$M = \operatorname{reg} C$，即$C$去掉$0$后的边界。它不是空集，否则$1_C$几乎处处为常数，边界就会是空集。集合$\Sigma = M \cap S^{k-1}$是紧的。$M$在点$x$处的法向量与$x$正交，因此$\Sigma$是球面上的一个光滑超曲面，而$M$是以它为底的锥。由@prop:scon-minimizer-stable可知，$M$是稳定极小超曲面。由于$4 \le k \le 7$，@thm:scon-stable-cones与超平面$P$给出$M = P \setminus \{0\}$。

*矛盾。* $C$的边界是$P$。在$P$的两个开侧面上，函数$1_C$几乎处处为常数。这两个常数不同，否则边界会是空集。因此，$C$在相差一个零测集的意义下是半空间，而$0$是正则点。这与$0 \in \operatorname{sing} C$矛盾。
:::

::: theorem thm:scon-regularity (周长极小化子的正则性) {lean="none: Mathlib has no sets of finite perimeter"}
设$n \ge 2$，设$E$是开集$U \subset \mathbb{R}^n$中的周长极小化子。$E$的代表元选取为使它的边界是$\lvert D 1_E \rvert$的支撑。

1. 若$n \le 7$，则$E$在$U$中的边界是$C^\infty$类超曲面，且在每一点附近，$E$位于其一侧。
2. 若$n = 8$，则奇点集$\operatorname{sing} E$在$U$中是闭集，并且在$U$中没有极限点。因此，$U$的每个紧子集至多包含有限个奇点。
3. 若$n \ge 9$，则$\operatorname{sing} E$的豪斯多夫维数至多为$n - 8$。

在所有情形下，$U$中其余的边界都是$C^\infty$类的稳定极小超曲面，或者是空集。
:::

::: proof
由@prop:scon-no-cone可知，取$N = 8$时@thm:mnsr-dimension-reduction的假设成立。该定理的三种情形$n < N$、$n = N$和$n > N$正是三个论断。当$n \le 7$时，奇点集是空集，因此$U$中的每一边界点都是正则点，这就是论断1。最后一句是@prop:scon-minimizer-stable。
:::

@fig:scon-singular给出了维数的界。

::: figure fig:scon-singular {fig=n20-scon-singular width=0.8}
$\mathbb{R}^n$中周长极小化子的奇点集的维数界。当$n \le 7$时，该集合是空集。从$n = 8$起，上界为$n - 8$。边界本身的维数是$n - 1$，因此两者之差总是$7$。
:::

这个定理有很长的作者名单：De Giorgi 和 Reifenberg 给出了最早的正则性结果；Fleming、De Giorgi、Almgren 和 Simons 研究了锥；Federer 研究了奇点集的维数［@dephilippispaolini2009；@fleming1962；@degiorgi1965；@almgren1966；@simons1968；@federer1970］。下面梳理证明的各个部分分别起什么作用。

- 小余量定理（@thm:mnsr-epsilon）指出，若在一个球内边界几乎平坦，则在更小的球内边界是光滑的。因此，奇点是指无论放大多少倍都看起来不平坦的点。
- 单调性与紧致性（@thm:mnsr-cones）将某点处的放大转化为最小化锥。
- 降维去掉了锥中除顶点外的所有奇点。
- 当$n \le 7$时，稳定性和 Simons 恒等式去掉了顶点。

::: example ex:scon-soap (定理未涵盖的情形)
三个沿一条直线相交、夹角为$120°$的半平面是肥皂膜的一个模型。它们在$\mathbb{R}^3$中沿一条直线奇异。这不与@thm:scon-regularity矛盾：这三个半平面不是*一个*集合$E$的边界，因为有三个区域在该直线上相交。该定理讲的是所有集合中面积最小的情形，而非只求驻定的曲面。在$\mathbb{R}^4$中，以$S^1 \times S^1$为底的锥是驻定的，而且是奇异的。
:::

当$n = 8$时的论断比“维数至多为$0$”更强，因为维数为$0$的集合可以是不可数的，甚至是稠密的。下一节将表明，数$8$不能再改进。

::: check chk:scon-regularity
1. 证明为什么取带有奇异锥的最小维数？
2. 当$n \ge 9$时，定理对测度$\mathcal{H}^{n-7}(\operatorname{sing} E)$说了什么？
3. 设$E$是$\mathbb{R}^8$中的一个极小化子，并且是以$0$为顶点的锥。证明$\operatorname{sing} E \subset \{0\}$。
:::
