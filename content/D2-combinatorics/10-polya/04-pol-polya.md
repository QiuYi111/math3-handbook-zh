---
title: 波利亚定理
---

循环指数在$p_j = k$处统计了所有着色方案（考虑$G$）。@fig:pol-opening这一行问得更细：每种颜色各有指定面数的类有多少个。波利亚定理用一个多项式把它们一次全求出来。思路是给每种颜色一个变量，再把变量的幂和代入$p_j$的位置。

## 权重与库存

设$G$是作用在$X$上的置换群，颜色是$1, \dots, k$。给颜色$i$变量$y_i$，给着色$f : X \to [k]$赋权
$$ w(f) = \prod_{x \in X} y_{f(x)} = y_1^{a_1} y_2^{a_2} \cdots y_k^{a_k} , $$
其中$a_i$是颜色$i$的点的个数。着色$g \cdot f = f \circ g^{-1}$在各个点上的颜色不变，只是移了位置，因此权重相同。所以同一轨道$O$中的所有着色权重相同，记为$w(O)$。

::: definition def:pol-pattern-inventory (模式清单)
$G$用$k$种颜色时的**模式清单**是多项式$\sum_O w(O)$，对所有轨道$O$求和，这些轨道是着色$X \to [k]$在$G$作用下的轨道。
:::

::: lean def:pol-pattern-inventory
:::

模式清单中$y_1^{a_1} \cdots y_k^{a_k}$的系数，是满足以下条件的轨道个数：在对应的着色中，对每个$i$，颜色$i$都有$a_i$个点。当$y_1 = \dots = y_k = 1$时，模式清单给出所有轨道的总数。用变量$b$和$w$表示黑、白两种颜色，就得到立方体各面的模式清单
$$ b^6 + b^5 w + 2 b^4 w^2 + 2 b^3 w^3 + 2 b^2 w^4 + b w^5 + w^6 , $$
如图@fig:pol-opening所示。

## 定理

伯恩赛德引理的证明也适用于权重。

::: lemma lem:pol-weighted-burnside (带权重的伯恩赛德引理)
设$G$作用在有限集$Y$上，$w$是定义在$Y$上的函数，取值在包含有理数的环中，且对所有$g$和$y$有$w(g \cdot y) = w(y)$。记$w(O)$为它在一个轨道$O$上的取值。则
$$ \sum_{O} w(O) = \frac{1}{\lvert G \rvert} \sum_{g \in G} \; \sum_{y \,:\, g \cdot y = y} w(y) . $$
:::

::: proof
对所有满足$g \cdot y = y$的配对$(g, y)$求和$w(y)$。先对$g$求和，得$\sum_g \sum_{g \cdot y = y} w(y)$；再对$y$求和，得$\sum_y \lvert G_y \rvert \, w(y)$。如@thm:pol-burnside的证明那样，一个轨道$O$上的点给出$\lvert O \rvert$项，每项等于$(\lvert G \rvert / \lvert O \rvert) \, w(O)$，相加得$\lvert G \rvert \, w(O)$。
:::

::: lean lem:pol-weighted-burnside
:::

取$w \equiv 1$时，引理就是@thm:pol-burnside。

::: theorem thm:pol-polya (波利亚定理) {lean="none: rests on the weighted Burnside lemma and the count of fixed colourings by cycles"}
设$G$是作用于$X$的置换群。$G$在$k$种颜色下的模式生成函数是循环指数$Z(G)$，其中每个$p_j$被幂和替代。
$$ p_j = y_1^j + y_2^j + \dots + y_k^j . $$ {#eq:pol-power-sum}
:::

::: proof
对着色应用@lem:pol-weighted-burnside，权重为$w(f)$。固定$g \in G$，它的循环是$C_1, \dots, C_c$。由@lem:pol-fixed-colourings可知，被$g$固定的着色，就是给每个循环$C_t$选一种颜色$i_t$的着色。这样的着色权重为$y_{i_1}^{\lvert C_1 \rvert} \cdots y_{i_c}^{\lvert C_c \rvert}$。颜色$i_1, \dots, i_c$可任取，因此这些权重之和可以分解因式：
$$ \sum_{g \cdot f = f} w(f) = \prod_{t=1}^{c} \bigl( y_1^{\lvert C_t \rvert} + \dots + y_k^{\lvert C_t \rvert} \bigr) = p_1^{m_1(g)} p_2^{m_2(g)} \cdots p_n^{m_n(g)} . $$
把对$g$的求和除以$\lvert G \rvert$。
:::

这个定理也叫**波利亚枚举定理**。它把一个需要群才能算的轨道计数，换成对一个多项式的代入。群只通过它的循环指数起作用，所以循环指数相同的两个群，其清单也相同。在`examples/D2/polya`中，`Inventory`用$p_j = 1 + y^j$对两种颜色做代入，$y^j$的系数就统计第二种颜色有$j$个点的类。

## 两个例子

对于正方形的四个角，把$p_j = b^j + w^j$代入@eq:pol-square。恒等项是$(b + w)^4$，其中$b^2 w^2$的系数是 6。项$2 p_4$没有这样的单项式。项$3 p_2^2 = 3 (b^2 + w^2)^2$给出$3 \cdot 2$，项$2 p_1^2 p_2$给出$2 \cdot 2$。所以在清单中这个系数是$(6 + 6 + 4)/8 = 2$。用同样的方法，整个清单是
$$ b^4 + b^3 w + 2 b^2 w^2 + b w^3 + w^4 , $$
而@fig:pol-inventory画出了这 6 个类及其对应的项。

::: figure fig:pol-inventory {fig=d2-pol-inventory width=0.95}
一个正方形四个角用两种颜色着色，在旋转和反射下等价的着色共有六种，按模式清单的各项画出。两个黑角的着色有两种：一种两个黑角相邻，另一种两个黑角相对，所以$b^2 w^2$的系数为 2。
:::

立方体的各面用三种颜色$r$、$s$和$t$着色，有多少类每种颜色恰好有两个面？把$p_j = r^j + s^j + t^j$代入@eq:pol-cube，逐项求$r^2 s^2 t^2$项的系数。

1. 在$p_1^6$中是多项式系数$6!/(2! \, 2! \, 2!) = 90$。
2. 在$p_1^2 p_4$中是 0，因为$p_4$只给 4 个面涂同一种颜色。
3. 在$p_1^2 p_2^2$中，两个 2-循环必须用不同的颜色，两个不动面用第三种颜色。共有$3 \cdot 2 = 6$种方法。
4. 在$p_3^2$中是 0。
5. 在$p_2^3$中，三个 2-循环分别用三种颜色，共有$3! = 6$种方法。

所以这个数是$(90 + 3 \cdot 6 + 6 \cdot 6)/24 = 144/24 = 6$。所有系数的和是 57，即@sec:pol-cycle-index。

::: check chk:pol-polya
1. 求$C_3$在 3 个位置上用两种颜色$b$和$w$的模式清单，并为每一项列出一个项链。
2. 用立方体各面的模式清单，求有 3 个黑面的类有多少个，并描述它们。
3. 求立方体顶点用两种颜色着色时，模式清单中$b^4 w^4$的系数。
:::
