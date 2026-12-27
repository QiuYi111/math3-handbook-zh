---
title: Fredholm算子与指标
---

设$F$是从$\mathbb{K}^m$到$\mathbb{K}^n$的线性映射，秩为$r$。其核的维数是$m - r$，其值域的余维数是$n - r$。差值$(m - r) - (n - r) = m - n$与$F$无关。对这两个空间之间的所有映射，它都一样，因此在每次$F$变换下保持不变。在无限维情形中，对一类算子也定义了同样的差值，并且它在微小变化和紧扰动下保持不变。右移算子$S$的核为$\{0\}$，值域的余维数为$1$，因此差值为$-1$。@fig:fred-index展示了$S$及其伴随算子$S^*$。

::: figure fig:fred-index {fig=n7-fred-index width=0.95}
左：右移算子$S$将$e_n$映到$e_{n+1}$。它的核是$\{0\}$，它的值域不包含方向$e_1$，因此其余核的维数为$1$。右：左移算子$S^*$将$e_{n+1}$映到$e_n$，将$e_1$映到$0$。它的核由$e_1$张成，且它是满射。
:::

## 指标

::: definition def:fred-operator (弗雷德霍姆算子)
设$X$和$Y$是巴拿赫空间。算子$F \in B(X, Y)$称为**Fredholm算子**，如果它的核$\ker F$是有限维的，且它的值域$\operatorname{ran} F$在$Y$中的余维数有限。
:::

::: lean def:fred-operator
:::

::: definition def:fred-index (指标)
$F \in B(X, Y)$的余核是商空间$\operatorname{coker} F = Y / \operatorname{ran} F$。Fredholm算子$F$的**指标**是
$$ \operatorname{ind} F = \dim \ker F - \dim \operatorname{coker} F . $$
:::

::: lean def:fred-index
:::

定义中的余维数是余核作为向量空间的维数，不涉及拓扑。下一个引理表明，此时值域是闭的。

::: lemma lem:fred-closed-range (有限余维的值域是闭的)
设$X$和$Y$是巴拿赫空间，且$F \in B(X, Y)$的值域余维数有限。则$\operatorname{ran} F$是闭的。
:::

::: proof
取$y_1, \dots, y_c \in Y$，使其等价类构成$Y / \operatorname{ran} F$的一组基。$F$的核是闭的，因此$X / \ker F$是巴拿赫空间（@thm:bsp-quotient-banach），且$F$在它上面诱导出单射有界算子$\tilde F$，满足$\tilde F(x + \ker F) = F x$。用$\Phi(\xi, a) = \tilde F \xi + \sum_i a_i y_i$定义$\Phi \colon (X / \ker F) \times \mathbb{K}^c \to Y$，积空间上取范数$\lVert \xi \rVert + \sum_i |a_i|$。$\Phi$有界、线性且是双射。由@thm:omap-bounded-inverse，其逆有界。因此$\operatorname{ran} F = \Phi \big( (X / \ker F) \times \{0\} \big)$是有界映射$\Phi^{-1}$下闭集的原像，所以是闭的。
:::

::: lean lem:fred-closed-range
:::

所以Fredholm算子的余核是有限维赋范空间。下面是最先的几个例子。

1. 可逆算子的指标为$0$。有限维空间之间的算子是Fredholm算子，其指标为$\dim X - \dim Y$。
2. 设$T \in B(X)$是紧算子，且$z \ne 0$。由@thm:fred-riesz和@prop:fred-solvability，$z - T$是Fredholm算子，其指标为$0$。
3. 设$X_1$是$X$中余维数为$c$的闭子空间。$X_1$到$X$的嵌入是Fredholm算子，其指标为$-c$。

::: proposition prop:fred-shift-index (移位的指数)
在$\ell^p$上（$1 \le p \le \infty$），右移算子$S$是Fredholm算子，满足$\operatorname{ind} S = -1$；左移算子$S^*$是Fredholm算子，满足$\operatorname{ind} S^* = 1$。
:::

::: proof
$S$是单射，其值域是所有满足$x_1 = 0$的$x$构成的集合。这个值域是$x \mapsto x_1$的核，因此其余维数为$1$。$S^*$是满射，因为$S^* S = I$；其核是所有满足$x_k = 0$的$x$（$k \ge 2$）构成的集合，由$e_1$张成。
:::

::: lean prop:fred-shift-index
:::

## 乘积与微小变化

::: proposition prop:fred-index-product (乘积的指标)
设$X$、$Y$和$Z$为巴拿赫空间，设$F \in B(X, Y)$和$G \in B(Y, Z)$为Fredholm算子。则$G F$为Fredholm算子，且$\operatorname{ind} (G F) = \operatorname{ind} F + \operatorname{ind} G$。
:::

::: proof
设$d = \dim(\ker G \cap \operatorname{ran} F)$。$G F$的核是所有满足$F x \in \ker G$的$x$构成的集合。映射$F$将它映满到$\ker G \cap \operatorname{ran} F$上，核为$\ker F$。所以$\dim \ker (G F) = \dim \ker F + d$。对于值域，$Z / \operatorname{ran} (G F)$的维数为$\dim \operatorname{coker} G + \dim \big( \operatorname{ran} G / G(\operatorname{ran} F) \big)$。映射$G$诱导出$Y / (\operatorname{ran} F + \ker G)$到$\operatorname{ran} G / G(\operatorname{ran} F)$的双射。空间$(\operatorname{ran} F + \ker G) / \operatorname{ran} F$的维数为$\dim \ker G - d$。所以
$$ \dim \operatorname{coker} (G F) = \dim \operatorname{coker} G + \dim \operatorname{coker} F - \dim \ker G + d . $$
两个维数都是有限的，其差为$\operatorname{ind} F + \operatorname{ind} G$。
:::

::: lean prop:fred-index-product
:::

::: proposition prop:fred-open (Fredholm算子构成一个开集)
设$X$和$Y$是巴拿赫空间，设$F \in B(X, Y)$是Fredholm算子。存在$\delta > 0$，使得每个满足$\lVert G - F \rVert < \delta$的$G \in B(X, Y)$都是Fredholm算子，且$\operatorname{ind} G = \operatorname{ind} F$。
:::

::: proof
写出以$X_1$为直和项、补空间@prop:hahn-finite-complemented的分解$X = \ker F \oplus X_1$，以及以$\dim Y_1 = \dim \operatorname{coker} F$为补空间的$Y = \operatorname{ran} F \oplus Y_1$。对$G \in B(X, Y)$，用$\Phi_G(x, y) = G x + y$定义$\Phi_G \colon X_1 \times Y_1 \to Y$。映射$\Phi_F$有界且是双射，因此由@thm:omap-bounded-inverse知它有有界逆。又$\lVert \Phi_G - \Phi_F \rVert \le \lVert G - F \rVert$成立。如同@cor:cmap-invertible-open的证明中所说，若$\lVert G - F \rVert < \delta = 1 / \lVert \Phi_F^{-1} \rVert$成立，则$\Phi_G = \Phi_F \big( I - \Phi_F^{-1} (\Phi_F - \Phi_G) \big)$可逆。固定这样的$G$，令$\iota$为从$X_1$到$X$的包含映射。则$G \iota$是单射，其值域$G(X_1) = \Phi_G(X_1 \times \{0\})$的补空间为$Y_1$。所以$G \iota$是Fredholm算子，指标为$-\dim Y_1 = -\dim \operatorname{coker} F$。$G$的值域包含$G(X_1)$，故其余维数有限。$G$的核与$X_1$的交只有$0$，所以$\dim \ker G \le \dim \ker F$。于是$G$是Fredholm算子。由上文第3项，$\iota$的指标为$-\dim \ker F$。由@prop:fred-index-product，$\operatorname{ind} G = \operatorname{ind} (G \iota) - \operatorname{ind} \iota = \operatorname{ind} F$。
:::

::: lean prop:fred-open
:::

::: theorem thm:fred-index-stable (紧扰动不改变指标)
设$X$和$Y$为巴拿赫空间，设$F \in B(X, Y)$为Fredholm算子，设$T \in B(X, Y)$为紧算子。则$F + T$为Fredholm算子，且$\operatorname{ind} (F + T) = \operatorname{ind} F$。
:::

::: proof
取$X_1$和$Y_1$如前一个证明。映射$F$把$X_1$双射到巴拿赫空间$\operatorname{ran} F$（由@lem:fred-closed-range知它是闭的），因此它在该空间上有有界逆。设$Q$是$Y$沿$Y_1$到$\operatorname{ran} F$上的投影，其范数不超过@thm:omap-complemented，并令$G = (F|_{X_1})^{-1} Q \in B(Y, X)$。则
$$ G F = I - P_1 , \qquad F G = I - P_2 , $$
其中$P_1$是$X$沿$X_1$到$\ker F$上的投影，且$P_2 = I - Q$。两者都是有限秩算子。所以$G (F + T) = I - T_1$和$(F + T) G = I - T_2$，其中$T_1 = P_1 - G T$和$T_2 = P_2 - T G$是紧算子（@prop:fred-ideal）。又$\ker (F + T) \subseteq \ker (I - T_1)$，由@thm:fred-riesz知它是有限维的。而$\operatorname{ran} (F + T) \supseteq \operatorname{ran} (I - T_2)$，由@prop:fred-solvability知其余维数有限。所以$F + T$是Fredholm算子。

同样的结论对$F + t T$（$0 \le t \le 1$）也成立。函数$t \mapsto \operatorname{ind} (F + t T)$在$[0, 1]$上是局部常值的，这是由@prop:fred-open得到的，因为$\lVert (F + s T) - (F + t T) \rVert = |s - t| \lVert T \rVert$。于是使该函数取值$\operatorname{ind} F$的那些$t$组成的集合，在$[0, 1]$中既开又闭，并且它包含$0$。由于$[0, 1]$连通，它就是整个$[0, 1]$。
:::

::: lean thm:fred-index-stable
:::

这个证明包含阿特金森定理的两部分：算子$F \in B(X, Y)$是Fredholm算子，当且仅当存在$G \in B(Y, X)$，使得$G F - I$和$F G - I$都是紧算子。第一段对Fredholm算子$F$构造了$G$，然后取$T = 0$，证明这样的$G$会使$F$成为Fredholm算子。取$F = I$，该定理再次说明$I - T$的指标为$0$。

::: check chk:fred-index
1. 设$P$是$\ell^2$在$e_1$的张成空间上的正交投影。$P$是Fredholm算子吗？$I - P$呢？若其中某个是指标存在的Fredholm算子，求其指标。
2. 设$F \in B(X)$是单射的Fredholm算子，指标为$0$。$F$可逆吗？
3. 设$F \in B(X, Y)$是Fredholm算子，$X_1 \subseteq X$是$c$的闭子空间，余维数有限。$F$在$X_1$上的限制是Fredholm算子吗？它的指标是多少？
:::
