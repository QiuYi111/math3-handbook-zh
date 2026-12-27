---
title: 用根表示表达式
---

$x^2 - 5x + 3 = 0$的根是$\frac{5 \pm \sqrt{13}}{2}$。它们平方的和是多少？我们可以先把两个根分别平方再相加，但这要处理根式，比较麻烦。韦达定理能更快地得出答案，而且不用求根。

## 对称表达式

::: definition def:vieta-symmetric (对称表达式)
关于两个字母$r$和$s$的表达式，如果交换$r$和$s$后不变，就称为**对称式**。
:::

和$r + s$与积$rs$是对称的。$r^2 + s^2$、$\frac1r + \frac1s$、$(r - s)^2$和$r^2s + rs^2$也是对称的。差$r - s$不是对称的：交换后得到$s - r$，当$r \ne s$时，这是不同的数。$r + 2s$也不是对称的。

为什么对称表达式正好适用于韦达公式？方程的系数并不说明哪个根是$r$，哪个根是$s$。和$S$与积$P$确定了这对根，却没有说明它们的顺序。在@fig:vieta-swap中，直线$x + y = 5$与曲线$xy = 3$交于$(r, s)$和$(s, r)$两点，其中一点是另一点关于直线$y = x$的镜像。只用$S$和$P$算出的数，对两种顺序必须相同。

::: figure fig:vieta-swap {fig=s15-vieta-swap width=0.8}
点$(x, y)$的和为$x + y = 5$（一条直线），积为$xy = 3$（一条有两个分支的曲线）。两个公共点是$(r, s)$和$(s, r)$，它们关于虚线$y = x$互为镜像。
:::

## 主要公式

设 $S = r + s$ 和 $P = rs$。和的平方（@thm:sp-square-sum）等于 $S^2 = r^2 + 2rs + s^2$。所以
$$ r^2 + s^2 = S^2 - 2P. $$
@fig:vieta-square-sum 用面积展示了这一点，适用于正数 $r$ 和 $s$。

::: figure fig:vieta-square-sum {fig=s15-vieta-square-sum width=0.6}
边长为$r + s$的正方形面积为$S^2$。它由面积为$r^2$和$s^2$的两个正方形，以及两个面积为$rs$的长方形组成。所以$r^2 + s^2 = S^2 - 2P$。
:::

更多公式可依此类推。

::: proposition prop:vieta-symmetric (用和与积表示的公式)
设 $S = r + s$ 和 $P = rs$。则
$$ r^2 + s^2 = S^2 - 2P, \qquad (r - s)^2 = S^2 - 4P, \qquad r^3 + s^3 = S^3 - 3PS, $$
并且当$r$和$s$不为0时，
$$ \frac1r + \frac1s = \frac{S}{P}, \qquad \frac{r}{s} + \frac{s}{r} = \frac{S^2 - 2P}{P}. $$
:::

::: proof
第一个公式在上方。第二个公式是$(r - s)^2 = r^2 + s^2 - 2rs = (S^2 - 2P) - 2P = S^2 - 4P$。第三个公式是和的立方（@prop:sp-cube-sum）得到$S^3 = r^3 + 3r^2s + 3rs^2 + s^3 = r^3 + s^3 + 3rs(r + s)$，所以$r^3 + s^3 = S^3 - 3PS$。第四个公式是$\frac1r + \frac1s = \frac{s + r}{rs} = \frac{S}{P}$。最后一个公式是$\frac{r}{s} + \frac{s}{r} = \frac{r^2 + s^2}{rs} = \frac{S^2 - 2P}{P}$。
:::

::: example ex:vieta-symmetric
设$r$和$s$为$x^2 - 5x + 3 = 0$的根。判别式为$25 - 12 = 13 > 0$，因此根存在，且$S = 5$，$P = 3$。然后
$$ r^2 + s^2 = 25 - 6 = 19, \qquad \frac1r + \frac1s = \frac53, \qquad r^3 + s^3 = 125 - 45 = 80. $$
:::

第二个公式@prop:vieta-symmetric给出了根之间的距离。

::: proposition prop:vieta-distance (根之间的距离)
若$ax^2 + bx + c = 0$的根为$r$和$s$，判别式为$D \ge 0$，则
$$ (r - s)^2 = \frac{D}{a^2} \quad \text{and} \quad |r - s| = \frac{\sqrt{D}}{|a|}. $$
:::

::: proof
由@thm:vieta-formulas和@prop:vieta-symmetric，得$(r - s)^2 = \frac{b^2}{a^2} - \frac{4c}{a} = \frac{b^2 - 4ac}{a^2} = \frac{D}{a^2}$。数$|r - s|$不为负，它的平方是$\frac{D}{a^2}$。所以$|r - s| = \sqrt{\frac{D}{a^2}} = \frac{\sqrt{D}}{|a|}$。
:::

对于$x^2 - 5x + 3 = 0$，根相距$\sqrt{13}$。这与公式一致：根$\frac{5 + \sqrt{13}}{2}$和$\frac{5 - \sqrt{13}}{2}$相差$\sqrt{13}$。

::: pitfall pit:vieta-square-of-sum (平方和)
平方和不是和的平方。对于$x^2 - 5x + 3 = 0$的根，$r^2 + s^2 = 19$，但$(r + s)^2 = 25$。不要漏掉$-2P$这一项。
:::

## 由旧方程导出新方程

有了这些公式，不用求出根，也能写出一个方程，使它的根由另一个方程的根构成。

::: example ex:vieta-new-equation
设$r$和$s$是方程$x^2 - 5x + 3 = 0$的根。求一个以$r^2$和$s^2$为根的方程。

新根的和是$r^2 + s^2 = 19$，积是$r^2s^2 = (rs)^2 = 9$。由@prop:vieta-converse可知，它们是方程$t^2 - 19t + 9 = 0$的根。
:::

## 根的幂

设 $p_n = r^n + s^n$ 对于 $n = 0, 1, 2, \ldots$。因此 $p_0 = 2$，$p_1 = S$ 和 $p_2 = S^2 - 2P$。下一个结果逐步计算所有 $p_n$。

::: proposition prop:vieta-power-sums (幂的和)
设$S = r + s$和$P = rs$，并设$p_n = r^n + s^n$。那么对每个$n \ge 2$，
$$ p_n = S\,p_{n-1} - P\,p_{n-2}. $$
:::

::: proof
展开右边：
$$ (r + s)(r^{n-1} + s^{n-1}) - rs(r^{n-2} + s^{n-2}) = r^n + rs^{n-1} + sr^{n-1} + s^n - r^{n-1}s - rs^{n-1}. $$
中间项抵消，留下$r^n + s^n = p_n$。
:::

对于$x^2 - 5x + 3 = 0$，利用$S = 5$和$P = 3$：
$$ p_3 = 5 \cdot 19 - 3 \cdot 5 = 80, \qquad p_4 = 5 \cdot 80 - 3 \cdot 19 = 343. $$
$p_3$的值与@ex:vieta-symmetric一致。每一个$p_n$都是整数，虽然根不是整数。@exr:vieta-power-sums把这用于方程$x^2 - x - 1 = 0$。

这些例子提示了一个一般结论：关于$r$和$s$的每个对称多项式，都可写成关于$S$和$P$的多项式。这里不证明。这是高等代数中的一个定理，对任意多个字母都成立。

::: check chk:vieta-symmetric
1. 哪些表达式是对称的？(a) $r^2s + rs^2$ (b) $r^2 - s^2$ (c) $(r + 1)(s + 1)$ (d) $\frac{r}{s}$
2. 设$r$和$s$为$x^2 - 6x + 4 = 0$的根。求$r^2 + s^2$、$\frac1r + \frac1s$和$|r - s|$。
3. 用$S$和$P$写出$(r + 1)(s + 1)$。
4. 设$r$和$s$为$x^2 - 3x + 1 = 0$的根。求$r^4 + s^4$。
:::
