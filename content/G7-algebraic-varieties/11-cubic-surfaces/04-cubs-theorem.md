---
title: 定理
---

## 三与三乘八

现在，数$27$很容易数清。只看一个平面（@fig:cubs-count）就够了。

::: theorem thm:cubs-27 (二十七条直线) {lean="none: Mathlib has no lines on smooth cubic surfaces with their count; the Lean files only check the configuration of the 27 lines"}
代数闭域上的$\mathbb{P}^3$中，每个光滑三次曲面恰好包含$27$条直线。这在任意特征下都成立。
:::

::: proof
设$S$为光滑三次曲面。由@thm:grsm-lines-surfaces知，它包含一条直线。由@thm:cubs-five-planes知，这条直线位于一个三切平面$H$内。设$l_1, l_2, l_3$为$S \cap H$中的三条直线。

设$m$为$S$的另一条直线。由@prop:cubs-plane-sections的第2部分，$m \not\subset H$。所以$m$与$H$交于一点$p$。这个点在$S \cap H$中，因此它在$l_1, l_2, l_3$中的某一条直线上。它不可能同时在两条直线上。否则这两条直线与$m$就是$S$中经过$p$的三条直线。由@prop:cubs-three-lines知，它们位于一个平面内，而这个平面是$H$。但$m \not\subset H$。

所以$S$中不在$H$上的每条直线，都恰好与$l_1$、$l_2$、$l_3$中的一条相交。由@thm:cubs-five-planes知，直线$l_i$恰好与十条直线相交。其中两条在$H$内，其余$8$条不在。因此全部直线的数目是
$$ 3 + 8 + 8 + 8 = 27 . $$ {#eq:cubs-count}
:::

::: figure fig:cubs-count {fig=g7-cubs-count width=0.72}
@thm:cubs-27的计数。这个三角形是一个三切平面及其三条直线。曲面上每条其他直线恰好与其中一条边相交，而每条边恰好与八条这样的直线相交。
:::

这个证明没有求出直线的方程，但给出了计算它们的一种方法。由一条直线出发，一个$5$次形式的零点给出另外十条直线，这样三步就得到全部直线。这些直线就是**三次曲面上的二十七条直线**。

曲面必须光滑。曲面$xyz = w^3$只有三条直线（@ex:grsm-three-lines），而@sec:cubs-real中的凯莱曲面有九条。三次曲线上的锥面包含无穷多条直线。域必须是代数闭域：在$\mathbb{R}$上，费马曲面只有三条直线。

::: corollary cor:cubs-skew (异面直线) {lean="none: the Lean files state the configuration of the 27 lines, but its identification with the lines of a smooth cubic surface needs the 27 lines theorem, which is not there"}
设$l$是光滑三次曲面$S$上的一条直线。恰好有$16$条$S$上的直线不与$l$相交。特别地，$S$包含两条异面直线。
:::

::: proof
一共有$27$条直线。其中一条是$l$，另有十条与$l$相交。所以剩下的$27 - 1 - 10 = 16$条不相交。
:::

::: example ex:cubs-fermat-ten (在费马曲面上计数)
直线$x + y = z + w = 0$与直线$x + \omega y = z + \omega'w = 0$相交当且仅当$\omega = 1$或$\omega' = 1$。这得到$4$条相同配对的直线。现在考虑直线$x + \omega z = y + \omega'w = 0$。公共点$[s : -s : t : -t]$满足$s = -\omega t$和$s = -\omega't$。因此，两条直线相交当且仅当$\omega = \omega'$，这得到$3$条直线。第三组配对同样得到$3$条直线。总和为$4 + 3 + 3 = 10$，正如定理所述。
:::

::: check chk:cubs-theorem
1. 证明中何时使用了$S$是光滑的这一性质？
2. 设$k = \mathbb{C}$，且设$F$具有实系数。证明$S$的实直线数量为奇数。
3. 有多少条$27$直线既不与两条给定的直线$l_1$和$l_2$相交，且这两条直线彼此相交？
:::
