---
title: 共轭定理
---

从这里开始，$G$是紧致连通李群，$T$是$G$的极大环面，其韦伊群为$W$。

::: theorem thm:mtor-conjugacy (极大环面共轭) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$G$是紧致连通李群，$T$是$G$的极大环面。

1. $G$的每一个元素都与$T$中的某个元素共轭。
2. 如果$T'$是$G$的另一个极大环面，那么存在$g \in G$，使得$T' = gTg^{-1}$。
:::

对于$U(n)$，第一部分就是谱定理：每个酉矩阵都有由特征向量组成的标准正交基。对于$SO(m)$，它就是@prop:mtor-angles。一般情形需要一个不用特征向量的证明。我们同时考察所有共轭，借助映射
$$ q \colon G/T \times T \to G , \qquad q(gT, t) = gtg^{-1} . $$ {#eq:mtor-q}
两边的维数都是$\dim G$。我们证明$q$的次数是$|W|$。次数不为$0$的映射是满射。

::: proof
若$T = G$，则第一部分成立，且极大环面$T'$包含在$T$中，所以$T' = T$。这也包括平凡群的情形。所以设$T \ne G$。

*映射。* 对于$s \in T$，有$(gs)t(gs)^{-1} = gtg^{-1}$，所以$q$是良定义的。映射$G \times T \to G$，$(g, t) \mapsto gtg^{-1}$，是光滑的，且$G \to G/T$是淹没（@thm:gsub-quotient），所以$q$是光滑的。空间$G/T \times T$和$G$紧致且连通。

*导数。* 在$\mathfrak{g}$上取$\operatorname{Ad}(G)$保持的标量积（@thm:lhaa-averaging）。设$\mathfrak{m}$是$\mathfrak{t}$的正交补。由于$\operatorname{Ad}(T)$保持$\mathfrak{t}$，它也保持$\mathfrak{m}$。对固定的$g$，映射$X \mapsto \frac{d}{ds}\big|_{s=0} g\exp(sX)T$是从$\mathfrak{m}$到$G/T$在$gT$处的切空间的同构。设$X \in \mathfrak{m}$和$H \in \mathfrak{t}$，考虑曲线$(g\exp(sX)T, t\exp(sH))$。它在$q$下的像左乘$(gtg^{-1})^{-1}$后是
$$ g\big( t^{-1}\exp(sX)t \cdot \exp(sH) \cdot \exp(-sX) \big)g^{-1} . $$
在$s = 0$处的导数是
$$ \operatorname{Ad}(g)\big( (\operatorname{Ad}(t^{-1}) - 1)X + H \big) . $$ {#eq:mtor-dq}
因此在这些等同下，$dq$是$\mathfrak{m} \oplus \mathfrak{t} = \mathfrak{g}$到自身的线性映射。映射$\operatorname{Ad}(g)$是正交的，且$\det\operatorname{Ad}(g)$在连通群$G$上连续，所以它等于$1$。其余部分保持$\mathfrak{m}$不变，并在$\mathfrak{t}$上为恒等。因此
$$ \det dq_{(gT, t)} = \det\big( (\operatorname{Ad}(t^{-1}) - 1)|_{\mathfrak{m}} \big) . $$ {#eq:mtor-jacobian}
它不依赖于$g$。

*定向。* 选取$\mathfrak{m}$和$\mathfrak{t}$的定向，并给$\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{t}$取直和的定向。左平移把它们分别带到$T$和$G$上。在$G/T$上，我们使用$\mathfrak{m}$到$gT$处切空间的同构。它依赖于$g$。如果把$g$换成$gs$，其中$s \in T$，则
$$ gs\exp(uX)T = g\exp(u\operatorname{Ad}(s)X)T , $$
所以同构会改变为$\operatorname{Ad}(s)|_{\mathfrak{m}}$。其行列式为$1$或$-1$，并在$s$中连续。由于$T$是连通的，因此它是$1$。所以切空间在$gT$处的定向是良定义的，并且因为$G \to G/T$具有光滑局部截面而连续变化。以这些定向来看，$dq$的符号等于@eq:mtor-jacobian的符号。

*生成元处的符号。* 设$t$是$T$的拓扑生成元（@thm:mtor-kronecker）。映射$\operatorname{Ad}(t^{-1})|_{\mathfrak{m}}$是正交的，因此其特征值的绝对值为$1$。假设它有特征值$1$，且满足$X \in \mathfrak{m}$。则对所有$k$，有$\operatorname{Ad}(t^k)X = X$；所以对所有$s \in T$，有$\operatorname{Ad}(s)X = X$；且对所有$H \in \mathfrak{t}$，有$[H, X] = 0$。由于$\mathfrak{t}$是极大阿贝尔子群（@prop:mtor-maximal），故$X \in \mathfrak{t} \cap \mathfrak{m} = 0$。假设它有特征值$-1$。则$\operatorname{Ad}(t^{-2})$在$\mathfrak{m}$上有特征值$1$。但$t^2$也是拓扑生成元，所以这不可能。因此所有特征值都是非实数，且成对$\mu, \bar\mu$出现。于是$\dim G/T$是偶数，且
$$ \det dq_{(gT, t)} = \prod (\mu - 1)(\bar\mu - 1) = \prod |\mu - 1|^2 > 0 , $$ {#eq:mtor-positive}
其中乘积遍历所有数对。

*生成元的原像。* 设$q(gT, s) = t$且$s \in T$。则$g^{-1}tg = s \in T$，所以$t$的所有幂都在$gTg^{-1}$中。该群是闭的，所以$T \subseteq gTg^{-1}$。由于$T$是极大的，两者相等，且$g \in N(T)$。所以$t$的原像是满足$nT \in W$的点$(nT, n^{-1}tn)$，且共有$|W|$个。在每个原像处，第二个分量又是$T$的拓扑生成元，所以由@eq:mtor-positive，$dq$的符号是$+1$。因此$t$是$q$的正则值，且@prop:drc-degree-count给出
$$ \deg q = |W| \ge 1 . $$ {#eq:mtor-degree}
不是满射的映射度数为$0$。所以$q$是满射，这是第一部分。

*第二部分.* 设$t'$是$T'$的一个拓扑生成元。由第1部分知$t' = gtg^{-1}$与$t \in T$。因此$t' \in gTg^{-1}$，进而得$T' \subseteq gTg^{-1}$。由于$T'$是极大的，故$T' = gTg^{-1}$。
:::

度数是借助紧致连通定向流形的最高阶上同调定义的。G4陈述了所需的定理（@thm:drc-top-cohomology），并采用了某本书证明中的一个步骤。其余证明在此完成。

::: example ex:mtor-degree-two (映射 $S^2 \times S^1 \to S^3$)
设$G = SU(2)$为单位四元数群，$T$是由$\cos\theta + \sin\theta\,\mathbf{i}$构成的圆。映射$gT \mapsto g\mathbf{i}g^{-1}$把$G/T$与纯单位四元数构成的球面$S^2$等同起来（@thm:gsub-quotient，@prop:gsub-orbit）。则
$$ q(u, \theta) = \cos\theta + \sin\theta \; u . $$ {#eq:mtor-su2-map}
每个满足$x \ne \pm1$的$x \in S^3$有两个原像$(u, \theta)$和$(-u, -\theta)$。两者都按符号$+1$计数，所以度数为$2 = |W|$。点$1$和$-1$的整个球面都是原像。@fig:mtor-degree展示了一个点的两个原像。
:::

::: figure fig:mtor-degree {fig=g12-mtor-degree width=1.0}
映射$q \colon S^2 \times S^1 \to S^3$。左图：点$u$∈$S^2$及其对径点。中图：圆上的角$\theta$和$-\theta$。右图：$S^3$中由$1$、$\mathbf{i}$和$\mathbf{j}$张成的部分。点对$(u, \theta)$和点对$(-u, -\theta)$有相同的像$x$。该曲线是$\{u\} \times S^1$的像，它是经过$x$的极大环面。
:::

## 初步结论

::: corollary cor:mtor-exp-onto (指数映射是满射) {lean="none: Mathlib has no exponential map of a Lie group"}
设$G$是一个紧致连通李群。则$\exp \colon \mathfrak{g} \to G$是满射。
:::

::: proof
设 $x = gtg^{-1}$ 与 $t \in T$。由 @thm:gexp-abelian 得 $t = \exp H$ 与 $H \in \mathfrak{t}$。所以 $x = \exp(\operatorname{Ad}(g)H)$。
:::

::: corollary cor:mtor-center (中心) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
设$G$为紧致连通李群。中心$Z(G)$是$G$的所有极大环面的交集。
:::

::: proof
设$z \in Z(G)$，并设$T$为极大环面。由@thm:mtor-conjugacy，有$z = gtg^{-1}$，其中$t \in T$。由于$z$是中心的，故$t = g^{-1}zg = z$。所以$z \in T$。反之，设$x$属于所有极大环面，并设$y \in G$。则$y$属于某个极大环面。该群是阿贝尔群，且包含$x$，所以$xy = yx$。
:::

由定理的第2部分，$G$的所有极大环面维数相同。

::: definition def:mtor-rank (秩)
设$G$为紧致连通李群。紧致李群的**秩**$G$是其极大环面的维数。
:::

::: lean def:mtor-rank
:::

由@ex:mtor-classical-tori，群$U(n)$、$SO(2n)$、$SO(2n + 1)$和$Sp(n)$的秩为$n$，而$SU(n)$的秩为$n - 1$。极大环面的乘积$T_1 \times T_2$是$G_1 \times G_2$的极大环面，所以秩相加。

::: pitfall pit:mtor-hypotheses (两个假设都是必需的)
*连通性。* 群$O(2)$是紧致的，它的极大环面是$SO(2)$。反射不属于任何环面。*紧致性。* $SL(2, \mathbb{R})$中的环面是紧致群。$\operatorname{diag}(2, \frac12)$的幂无界，所以该元素不属于任何环面。
:::

::: check chk:mtor-conjugacy
1. 求$SU(3) \times SO(4)$的秩。
2. 设$T \subset SO(3)$为绕$z$轴的旋转。由$q$，绕$z$轴旋转$180^\circ$的原像有多少个？在@eq:mtor-jacobian处该处的行列式是多少？
3. 使用@cor:mtor-center证明$U(2)$的中心由数量矩阵构成。
:::
