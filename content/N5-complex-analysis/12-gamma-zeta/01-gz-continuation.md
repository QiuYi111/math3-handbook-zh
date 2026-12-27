---
title: 解析延拓
---

一个全纯函数常由一个公式给出，例如幂级数或积分，而该公式只在平面的一部分有意义。本节说明如何逐步延拓这样的函数，以及为什么每一步至多有一个结果。

## 函数元

::: definition def:gz-function-element (函数元)
一个**函数项**是形如$(f, D)$的数对，其中$D$是一个开圆盘，$f$在$D$上全纯。函数项$(g, E)$是函数项$(f, D)$的**直接解析延拓**，当且仅当$D \cap E \ne \emptyset$与$f = g$在$D \cap E$上成立。
:::

::: lean def:gz-function-element
:::

两个圆盘的交集是凸的，因此是连通的。根据恒等定理（@thm:cif-identity），圆盘$E$以及在$D \cap E$内的一个小圆盘上$f$的取值决定了$g$。因此，对于给定的$E$，其直接延拓至多有一个。这种关系是对称的，但不具有传递性：$(g, E)$可以延拓$(f, D)$，$(h, F)$也可以延拓$(g, E)$，而$f \ne h$在$D \cap F$上并不成立。在@ex:gz-log-chain中，对数的直接延拓链最终回到最初的圆盘，但带有新的取值。

::: example ex:gz-geometric (等比数列)
级数$f(z) = \sum_{n \ge 0} z^n$的收敛圆为$D(0, 1)$，和为$\frac{1}{1 - z}$。在$b = -\frac12$处，$\frac{1}{1 - z}$的展开式为
$$ \frac{1}{1 - z} = \frac{1}{\frac32 - (z + \frac12)} = \sum_{n \ge 0} \Big( \frac23 \Big)^{n+1} \Big( z + \frac12 \Big)^n , $$
其半径为$\frac32$。因此，$(g, D(-\frac12, \frac32))$（其中$g$是这个新级数）是$(f, D(0, 1))$的直接延拓，新圆盘延伸到$-2$。根据@thm:cps-recentering，将$f$的级数在$b$处重新展开后，它总在$D(b, 1 - |b|)$上收敛。其半径是$b$到最近奇点的距离，这里的最近奇点是$1$，所以它可以大于$1 - |b|$。
:::

这样的步骤链将 $f$ 延伸到一个更大的集合。每一步都使用新中心处前一个元素的级数，其收敛圆盘延伸至函数无法全纯的最近点。

## 沿路径的延拓

::: definition def:gz-continuation-path (沿路径的延拓)
设$\gamma \colon [0, 1] \to \mathbb{C}$为一条路径。一个**沿路径的解析延拓**$\gamma$是由有限个函数项$(f_0, D_0), \dots, (f_n, D_n)$及其上的点$0 = s_0 < s_1 < \dots < s_n = 1$构成的序列，使得

1. $\gamma([s_j, s_{j+1}]) \subseteq D_j$对于$j < n$，和$\gamma(1) \in D_n$；
2. 对$j < n$，$(f_{j+1}, D_{j+1})$是$(f_j, D_j)$的直接延拓。

我们说，$(f_n, D_n)$是由$(f_0, D_0)$沿$\gamma$延拓得到的。
:::

::: lean def:gz-continuation-path
:::

点$\gamma(s_{j+1})$位于$D_j$和$D_{j+1}$中，因此两个圆盘相交。@fig:gz-chain展示了一条链。其中每个元素都是一个幂级数，每个圆盘都位于其中心级数收敛域之内。

::: figure fig:gz-chain {fig=n5-gz-chain width=0.55}
一条沿路径$\gamma(s) = 4s + 1.2 i \sin(\pi s)$从$z_0 = 0$到$z_5 = 4$的圆盘链$D_0, \dots, D_5$，其中心为$z_j = \gamma(j/5)$。叉号表示函数的奇点。每个圆盘的半径是到最近叉号距离的$0.9$倍，路径从$z_j$到$z_{j+1}$的每一段都位于$D_j$中，每个中心$z_{j+1}$都位于$D_j$中。
:::

## 唯一性

两条沿相同路径的链可以使用不同的圆盘和不同的点 $s_j$。下一个定理说明，最终结果与这些选择无关。

::: theorem thm:gz-uniqueness (沿同一路径的延拓的唯一性) {lean="none: needs a common subdivision of two continuations along a path; the proof is long"}
设$(f_0, D_0), \dots, (f_n, D_n)$（对应点$s_j$）和$(g_0, E_0), \dots, (g_m, E_m)$（对应点$t_k$）是沿同一路径$\gamma$的两个延拓。若在$\gamma(0)$附近$f_0 = g_0$，则在$D_n \cap E_m$上$f_n = g_m$。
:::

::: proof
设$I_j = [s_j, s_{j+1}]$（$j < n$），并令$I_n = \{1\}$，按同样方式由点$t_k$定义$J_k$。我们对$j + k$归纳证明：若$I_j \cap J_k \ne \emptyset$，则在$D_j \cap E_k$上$f_j = g_k$。该集合是凸的，并包含路径上的一点，因此是一个区域。由恒等定理，只需在其中一个小圆盘上证明$f_j = g_k$即可。

当$j + k = 0$时，这正是假设。设$j + k > 0$，且$I_j \cap J_k \ne \emptyset$，并假设$s_j \ge t_k$；另一种情况交换两者的角色即可。于是$j \ge 1$，又$s_j \in J_k$，所以以$s_j$为右端点的区间$I_{j-1}$与$J_k$相交。由归纳假设，在$D_{j-1} \cap E_k$上有$f_{j-1} = g_k$。点$p = \gamma(s_j)$属于$D_{j-1}$、$D_j$和$E_k$。在$p$附近一个小圆盘上，三个集合都包含该圆盘，有$f_j = f_{j-1} = g_k$。故在$D_j \cap E_k$上$f_j = g_k$。

最后$I_n = J_m = \{1\}$，该结论给出在$D_n \cap E_m$上的$f_n = g_m$。
:::

因此，终端元素在$\gamma(1)$附近由初始元素和路径唯一确定。在 Mathlib 中，这里用到的恒等定理是`AnalyticOnNhd.eqOn_of_preconnected_of_eventuallyEq`。

::: example ex:gz-log-chain (圆上的对数)
设$D_j = D(e^{2\pi i j/8}, 1)$（$j = 0, \dots, 8$），并设$f_0$是$D_0$上的主对数（@def:cps-principal-log）。没有$D_j$包含$0$，所以在每个$D_j$上都有一个$\log z$的分支。选取$f_{j+1}$为在$D_j \cap D_{j+1}$上等于$f_j$的分支。取$\gamma(s) = e^{2\pi i s}$和$s_j = j/8$，这是沿$\gamma$的一个延拓，因为每一段弧的转角为$\frac{\pi}{4}$，其上每一点到起点的距离至多为$2 \sin \frac{\pi}{8} < 1$。每一步把中心处的值加上$\frac{\pi i}{4}$，所以$f_8(1) = 2\pi i$。圆盘$D_0$和$D_8$相同，但$f_8 = f_0 + 2\pi i$。所以沿闭合路径延拓，回到原处时可以带上新的值。
:::

::: check chk:gz-continuation
1. 求关于$b = \frac{i}{2}$的级数$\frac{1}{1 - z}$的半径。
2. $(\operatorname{Log}(z), D(-1 + i, 1))$是$(\operatorname{Log}(z), D(-1 - i, 1))$的直接延拓吗？请说明理由。
3. 设$f(z) = \sum_{n \ge 1} \frac{z^n}{n}$在$D(0, 1)$上。$z$的函数是$f$，每条$f$的延拓在哪一点停止？
:::
