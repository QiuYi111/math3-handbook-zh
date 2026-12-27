---
title: 贝祖恒等式
---

一家商店有一架天平和两种砝码，分别重5克和3克，数量不限。它能称出1克藏红花吗？把两个5克的砝码放在一盘，三个3克的砝码放在另一盘：两边的差是$2 \cdot 5 - 3 \cdot 3 = 1$克。用4克和6克的砝码就不行：这样砝码无论如何加减，结果都是偶数。问题就是：哪些整数能写成$ax + by$，其中$x$和$y$都是整数（允许是负数）？答案是：恰好是$\gcd(a, b)$的倍数。本节证明这一点，并给出一个算法，用来求出$x$和$y$。

## 恒等式

::: theorem thm:bezout (贝祖恒等式)
设$a$和$b$是整数，且不同时为0。存在整数$x$和$y$，使得
$$ ax + by = \gcd(a, b) . $$
此外，$\gcd(a, b)$是形如$ax + by$的正整数中最小的一个，其中$x, y \in \mathbb{Z}$。
:::

::: lean thm:bezout
:::

方程$ax + by = \gcd(a, b)$叫作**贝祖恒等式**，$x$和$y$叫作贝祖系数。例如$\gcd(5, 3) = 1 = 5 \cdot 2 + 3 \cdot (-1)$，这就是那个藏红花称重问题，以及$\gcd(30, 12) = 6 = 30 \cdot 1 + 12 \cdot (-2)$。

这个证明再次用到良序原理，就像证明@thm:division-algorithm时一样。我们取$a$与$b$的最小正整数线性组合，并证明它就是最大公约数。

::: proof
设$S = \{ax + by \mid x, y \in \mathbb{Z} \text{ and } ax + by \geq 1\}$，这是自然数的一个集合。它不是空集：取$x = a$和$y = b$就得到$a^2 + b^2 \geq 1$，因为$a$和$b$不同时为0。由@thm:well-ordering，$S$有最小元素$d = ax_0 + by_0$。

首先，$d$整除$a$。相除得$a = qd + r$，其中$0 \leq r < d$。于是
$$ r = a - q(ax_0 + by_0) = a(1 - qx_0) + b(-qy_0) $$
是$a$和$b$的整数线性组合。如果$r \geq 1$，那么$r \in S$且$r < d$，这与$d$的选取矛盾。所以$r = 0$，从而$d \mid a$。同理可得$d \mid b$。所以$d$是公因数，且$d \leq \gcd(a, b)$。

其次，$g = \gcd(a, b)$整除$a$和$b$，所以它也整除$ax_0 + by_0 = d$，依据是@prop:divides-rules的第3部分。$g$和$d$都是正数，所以由第4部分得$g \leq d$。因此$d = g$。
:::

证明表明最大公约数可以写成$ax + by$的形式，但没有说明怎样求$x$和$y$。下面就来解决这个问题。先看一个推论：最大公约数不只是数值上最大，在整除性上也最“强”。

::: corollary cor:div-divides-gcd (公因数能整除最大公因数。)
$a$和$b$的每个公因数都整除$\gcd(a, b)$。
:::

::: proof
如果$a = b = 0$，那么$\gcd(a, b) = 0$，并且每个整数都整除0。否则写出$\gcd(a, b) = ax + by$。$a$和$b$的公因数整除$ax + by$，依据是@prop:divides-rules的第3部分。
:::

## 扩展算法

为了求出$x$和$y$，运行欧几里得算法，并把每个余数记录成$a$和$b$的整数线性组合。前两个数是$a = a \cdot 1 + b \cdot 0$和$b = a \cdot 0 + b \cdot 1$。每个新的余数是$r_{k+1} = r_{k-1} - q r_k$，所以它的系数等于$r_{k-1}$的系数减去$q$乘$r_k$的系数。这就是**扩展欧几里得算法**。下面用它算$a = 252$和$b = 198$，它们的最大公约数已在@sec:gcd中求出：

| 余数 | 商 | $x$ | $y$ | 验算 |
| --- | --- | --- | --- | --- |
| 252 | | 1 | 0 | $252 = 252 \cdot 1 + 198 \cdot 0$ |
| 198 | 1 | 0 | 1 | $198 = 252 \cdot 0 + 198 \cdot 1$ |
| 54 | 3 | 1 | $-1$ | $54 = 252 - 198$ |
| 36 | 1 | $-3$ | 4 | $36 = 198 - 3 \cdot 54$ |
| 18 | 2 | 4 | $-5$ | $18 = 54 - 36$ |
| 0 | | $-11$ | 14 | $0 = 36 - 2 \cdot 18$ |

每一行的商，是上一行的余数除以本行余数所得的商，然后用它算出下一行。最后一个非零余数所在的那一行给出$18 = 252 \cdot 4 + 198 \cdot (-5)$。验证：$1008 - 990 = 18$。

::: algorithm alg:extended-euclid (扩展欧几里得算法)
1. 给定 $a, b \in \mathbb{N}$
2. 置$(r_0, x_0, y_0) = (a, 1, 0)$和$(r_1, x_1, y_1) = (b, 0, 1)$
3. 当 $r_1 \neq 0$
4. | 将集合 $q$ 设为 $r_0$ 除以 $r_1$ 的商
5. | 集合 $(r_0, x_0, y_0, r_1, x_1, y_1) = (r_1, x_1, y_1, r_0 - q r_1, x_0 - q x_1, y_0 - q y_1)$
6. 返回 $(r_0, x_0, y_0)$
:::

数$r_0$和$r_1$的变化与@alg:euclid相同，所以算法会停止，结束时$r_0 = \gcd(a, b)$。循环不变式是$r_0 = a x_0 + b y_0$和$r_1 = a x_1 + b y_1$。它在开始时成立，每一轮也保持成立，因为
$$ r_0 - q r_1 = (a x_0 + b y_0) - q (a x_1 + b y_1) = a (x_0 - q x_1) + b (y_0 - q y_1) . $$
所以最后有$\gcd(a, b) = a x_0 + b y_0$。这用能算出$x$和$y$的方法，对自然数再次证明了@thm:bezout。Go语言中的同样代码：

```go file=examples/F1/euclid/euclid.go region=extended
// Invariant: r0 = a*x0 + b*y0 and r1 = a*x1 + b*y1.
r0, x0, y0 := a, int64(1), int64(0)
r1, x1, y1 := b, int64(0), int64(1)
for r1 != 0 {
    q := r0 / r1
    r0, r1 = r1, r0-q*r1
    x0, x1 = x1, x0-q*x1
    y0, y1 = y1, y0-q*y1
}
return r0, x0, y0
```

贝祖系数不唯一。由$18 = 252 \cdot 4 + 198 \cdot (-5)$和$0 = 252 \cdot (-11) + 198 \cdot 14$可得，对每个整数$t$都有$18 = 252 \cdot (4 - 11t) + 198 \cdot (-5 + 14t)$。@exr:div-all-solutions表明这些就是全部。

## 哪些方程有解

::: proposition prop:div-linear-solvable (线性方程的整数解)
设$a$和$b$是整数，且不同时为0，设$c$是整数。方程$ax + by = c$有整数解$x$和$y$，当且仅当$\gcd(a, b) \mid c$。
:::

::: proof
设 $g = \gcd(a, b)$。若 $ax + by = c$，则 $g$整除 $c$，因为它整除 $a$和 $b$。反之，设 $c = gk$。由 @thm:bezout得 $g = ax_0 + by_0$。则 $c = a(kx_0) + b(ky_0)$。
:::

@fig:bezout-line展示了这些解作为点。方程$ax + by = c$在平面上是一条直线，整数解是这条直线上坐标均为整数的点。直线$3x + 5y = 1$经过这样的点，相邻点之间相距一步$(5, -3)$。直线$4x + 6y = 1$不经过任何这样的点，因为$\gcd(4, 6) = 2$不能整除1。

::: figure fig:bezout-line {fig=f1-bezout-line width=1.0}
整数点在直线上。（a）直线$3x + 5y = 1$经过整数点$(-3, 2)$、$(2, -1)$和$(7, -4)$。（b）直线$4x + 6y = 1$位于整数点之间，不经过任何整数点；虚线$4x + 6y = 2$经过空心点$(-1, 1)$和$(2, -1)$。
:::

## 互质整数

::: definition def:coprime (互质整数)
两个整数$a$和$b$是**互质**，或称互素，如果$\gcd(a, b) = 1$。
:::

15 和 28 互素，而 12 和 18 不是。两个连续整数互素（@ex:div-consecutive），且连续的斐波那契数也互素（@exr:div-fibonacci-coprime）。由 @thm:bezout 和 @prop:div-linear-solvable 可知，$a$ 和 $b$ 互素当且仅当 $ax + by = 1$ 有整数解。@fig:visible-points 给出了一幅图：一个坐标为正整数的点 $(x, y)$ 满足 $\gcd(x, y) = 1$ 当且仅当从原点到该点的线段上没有其他整数点。

::: figure fig:visible-points {fig=f1-visible-points width=0.5}
整数点$(x, y)$具有$1 \leq x, y \leq 12$。填充的点满足$\gcd(x, y) = 1$，空心的点不满足。经过$(6, 4)$的射线最先遇到$(3, 2)$；从原点看，$(3, 2)$遮挡了$(6, 4)$、$(9, 6)$和$(12, 8)$。
:::

下一个引理是互素数的主要用途。它是第九章用于质因数分解唯一性的工具。

::: lemma lem:div-coprime-divides (约去互素因子)
设$a$、$b$和$c$为整数，且$a \mid bc$和$\gcd(a, b) = 1$。则$a \mid c$。
:::

::: proof
由@thm:bezout可知，存在$x$和$y$，满足$ax + by = 1$。乘以$c$：$c = acx + bcy$。现在$a$整除$acx$，且$a$整除$bcy$，因为$a \mid bc$。所以$a$整除它们的和，即$c$。
:::

这就证明了@ex:div-combination。已知$7 \mid 2(5n + 4)$，且$\gcd(7, 2) = 1$，所以$7 \mid 5n + 4$。假设$\gcd(a, b) = 1$是必需的：$6 \mid 4 \cdot 3$，但$6 \nmid 3$。

::: corollary cor:div-coprime-product (互质的因数)
如果$a \mid c$，$b \mid c$和$\gcd(a, b) = 1$，那么$ab \mid c$。
:::

::: proof
设$c = ak$。则$b \mid ak$，且$\gcd(b, a) = 1$，所以由@lem:div-coprime-divides得$b \mid k$。设$k = bl$，则$c = abl$。
:::

例如，一个能被 3 和 4 整除的整数也能被 12 整除。没有这个前提条件，推论就不成立：12 能被 4 和 6 整除，但不能被 24 整除。

## 最小公倍数

::: definition def:lcm (最小公倍数)
设$a$和$b$为整数。一个整数$m$满足$a \mid m$和$b \mid m$，称为$a$和$b$的**公倍数**。若$a$和$b$均非零，则**最小公倍数**$\operatorname{lcm}(a, b)$是所有正公倍数中最小的一个。我们还规定$\operatorname{lcm}(a, 0) = \operatorname{lcm}(0, b) = 0$。
:::

$a$和$b$的正的公倍数有$\lvert ab \rvert$，所以根据良序原理，其中的最小公倍数存在。例如，4 的倍数是$4, 8, 12, 16, 20, 24, \dots$，6 的倍数是$6, 12, 18, 24, \dots$，所以$\operatorname{lcm}(4, 6) = 12$。最小公倍数就是通分时用的公分母：$\frac14 + \frac16 = \frac{3}{12} + \frac{2}{12} = \frac{5}{12}$。

::: proposition prop:div-lcm-divides (公倍数是最小公倍数的倍数。)
$a$与$b$的公倍数都是$\operatorname{lcm}(a, b)$的倍数。
:::

::: proof
若$a$或$b$为 0，唯一的公倍数是 0，而 0 是 0 的倍数。否则，设$l = \operatorname{lcm}(a, b)$，再设$m$为一个公倍数，作带余除法得$m = ql + r$，其中$0 \leq r < l$。则$r = m - ql$是公倍数，因为$a$和$b$都整除$m$和$l$。若$r \geq 1$，它就是小于$l$的正公倍数，这不可能。因此$r = 0$，且$l \mid m$。
:::

最大公约数与最小公倍数之间有一个公式关联。

::: proposition prop:gcd-times-lcm (gcd 与 lcm 的乘积)
对于正整数$a$和$b$，$\gcd(a, b) \cdot \operatorname{lcm}(a, b) = ab$。
:::

::: proof
设 $d = \gcd(a, b)$，并写出 $a = da'$ 和 $b = db'$。由 $d = ax + by$ 得到 $d = d(a'x + b'y)$，所以 $a'x + b'y = 1$，且 $a'$ 与 $b'$ 互素。设 $L = da'b'$。则 $L = ab' = a'b$ 是 $a$ 和 $b$ 的公倍数。

设$m$为一个正的公倍数，$m = ak = da'k$。由于$b = db'$整除$m = da'k$，约去$d$得$b' \mid a'k$。因为$\gcd(b', a') = 1$，@lem:div-coprime-divides得$b' \mid k$，设为$k = b't$，其中$t \geq 1$。则$m = da'b't = Lt \geq L$。所以$L$是最小的正公倍数：$L = \operatorname{lcm}(a, b)$。最后$d \cdot L = da' \cdot db' = ab$。
:::

对于$a = 252$和$b = 198$，这得到$\operatorname{lcm}(252, 198) = 252 \cdot 198 / 18 = 14 \cdot 198 = 2772$。要计算最小公倍数，可使用欧几里得算法求最大公约数，再进行除法运算；这样无需列出倍数。

最大公因数和最小公倍数也是第 6 章的两个边界。按整除关系给 60 的正因数排序，如@fig:hasse-divisors-12的哈斯图所示。在@fig:divisor-lattice-60中，12 和 20 的公因数是同时位于二者下方的因数；根据@cor:div-divides-gcd，这个顺序中最大的那个是$\gcd(12, 20) = 4$。公倍数是同时位于二者上方的元素；根据@prop:div-lcm-divides，其中最小的是$\operatorname{lcm}(12, 20) = 60$。用第 6 章的话说，在整除关系下，最小公倍数是$\{a, b\}$的最小上界（@def:least-upper-bound），最大公因数则是最大下界。

::: figure fig:divisor-lattice-60 {fig=f1-divisor-lattice-60 width=0.5}
60 的十二个正因数，按可整除关系排序：从 $d$ 到 $pd$ 有一条线，对应一个素数 $p$。标出因数 12 和 20。它们的最大公因数 4 是位于两者之下的最高因数，最小公倍数 60 是位于两者之上的最低因数。
:::

::: pitfall pit:div-bezout-converse
由$ax + by = c$可知，$\gcd(a, b)$整除$c$，但不能推出$\gcd(a, b) = c$。例如，$3 \cdot 2 + 4 \cdot (-1) = 2$，但$\gcd(3, 4) = 1$。逆命题仅对$c = 1$成立：若$ax + by = 1$，则$\gcd(a, b)$整除1，因此它等于1。要证明$d = \gcd(a, b)$，只需说明$d$是公因数，并且$d = ax + by$对某些整数$x$和$y$成立。
:::

::: check chk:div-bezout
1. 用扩展欧几里得算法求整数$x$和$y$，满足$21x + 13y = 1$。
2. $6x + 15y = 9$是否有整数解？$6x + 15y = 10$呢？
3. 计算 $\operatorname{lcm}(21, 6)$ 与 @prop:gcd-times-lcm。
4. 证明若$\gcd(a, b) = 1$，则$\gcd(a, a + b) = 1$。
:::
