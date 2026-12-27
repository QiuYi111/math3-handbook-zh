---
title: 根与不动点
---

介值定理把一个关于“是否存在”的问题，转化为两个符号相反的数值。本节三次用到它：求多项式的根、求映射的不动点，以及函数图像的水平弦。

偶次多项式可能没有实根，如$x^2 + 1$所示。奇次多项式至少有一个实根。对于$p(x) = x^3 - 10x^2 - 5$，在$0$、$1$和$5$处的函数值都是负的；但当$x$很大时，项$x^3$比其余各项之和还大，因此在那里$p(x) > 0$。当$x$是绝对值很大的负数时，项$x^3$是负的，且绝对值比其余各项之和还大，因此$p(x) < 0$。

::: proposition prop:odd-degree-root (奇数次多项式有一个实根)
设 $p(x) = c_n x^n + c_{n-1} x^{n-1} + \dots + c_0$，其中 $n$为奇数且 $c_n \ne 0$。则 $p(c) = 0$对某个实数 $c$成立。
:::

::: proof
除以$c_n$，得$c_n = 1$。令$S = |c_0| + |c_1| + \dots + |c_{n-1}|$和$M = \max(1, 2S)$。对于$|x| \ge M$，
$$ \left| \frac{c_{n-1}}{x} + \frac{c_{n-2}}{x^2} + \dots + \frac{c_0}{x^n} \right| \le \frac{|c_{n-1}| + \dots + |c_0|}{|x|} = \frac{S}{|x|} \le \frac12 , $$
因为 $|x|^j \ge |x|$，所以 $j \ge 1$。然后 $p(x) = x^n (1 + r(x))$，其中 $r(x)$是左边的和，且 $1 + r(x) \ge \tfrac12 > 0$。因此 $p(M)$的符号为 $M^n > 0$，而 $p(-M)$的符号为 $(-M)^n < 0$，因为 $n$是奇数。多项式 $p$由 @prop:polynomials-continuous可知是连续的，且在 $[-M, M]$上满足 @thm:intermediate-value，故存在一个根。
:::

::: lean prop:odd-degree-root
:::

对于$x^3 - 10x^2 - 5$的证明得到$S = 15$和$M = 30$。然后得到$p(30) = 17995 > 0$和$p(-30) = -36005 < 0$。这个界限较为宽松：根位于10与11之间，因为$p(10) = -5$和$p(11) = 116$。

求不动点是第二个用途。把区间映到自身的映射，会把大多数点挪到别的位置。问题是：有没有某个点留在原地不动？

::: definition def:int-fixed-point (不动点)
设$f : D \to \mathbb{R}$。若点$p \in D$满足$f(p) = p$，则称它是$f$的一个**不动点**。
:::

在图像上，不动点就是图像与对角线$y = x$的交点。@fig:int-fixed-point展示了两个把$[0, 1]$映入$[0, 1]$的映射。单位正方形中的一条曲线，从左边界出发，起点在对角线上或其上方，到右边界结束，终点在对角线上或其下方。若一笔画成，它必然与对角线相交。

::: figure fig:int-fixed-point {fig=n1-fixed-point-diagonal width=0.9}
从$[0, 1]$到$[0, 1]$的连续映射与对角线$y = x$。(a)$f(x) = 0.9 - 0.8x + 0.3x^2$的起点在对角线上方，终点在对角线下方，并且只有一个不动点$p \approx 0.5505$。(b)$f(x) = x - 3(x - 0.2)(x - 0.5)(x - 0.85)$有三个不动点$0.2$、$0.5$和$0.85$。
:::

::: proposition prop:fixed-point-interval (区间内的不动点)
设$f : [a, b] \to [a, b]$连续。则$f$有不动点。
:::

::: proof
设$g(x) = f(x) - x$，它在$[a, b]$上连续。由于$f(a) \ge a$和$f(b) \le b$，我们有$g(a) \ge 0 \ge g(b)$。由@thm:intermediate-value可知存在一个$p \in [a, b]$，满足$g(p) = 0$，即$f(p) = p$。
:::

::: example ex:int-fixed-points (不动点)
1. 设$f(x) = (x^2 + 1)/3$在$[0, 1]$上。对于$0 \le x \le 1$，我们得到$\tfrac13 \le f(x) \le \tfrac23$，因此$f$将$[0, 1]$映射到自身，并有一个不动点。方程$x^2 + 1 = 3x$给出$p = (3 - \sqrt5)/2 \approx 0.382$；另一个解$(3 + \sqrt5)/2$不在$[0, 1]$中。
2. 映射$f(x) = x^2$在$[0, 1]$上有两个不动点：$0$和$1$。该命题只保证至少有一个，而不是恰好一个。
3. 反例。映射$x \mapsto x + 1$在$\mathbb{R}$上没有不动点：$\mathbb{R}$不是有界闭区间。映射$x \mapsto x/2$在$(0, 1]$上没有不动点：这个区间不闭。把$[0, 1]$映入自身的映射，当$x < \tfrac12$时取$f(x) = 1$，当$x \ge \tfrac12$时取$f(x) = 0$，它没有不动点：它不连续。
:::

第三个用途是弦。一条山间小路，起点和终点高度相同。这段山路的图像上，是否存在一条长度为路径全长一半的水平弦？@fig:int-chord展示了一个轮廓上的这种弦。

::: figure fig:int-chord {fig=n1-universal-chord width=0.8}
$f(x) = 4x(1 - x)(0.4 + x)$在$[0, 1]$上的图像，其中$f(0) = f(1) = 0$。它有一条长度为$\tfrac12$的水平弦，两端在图像上高度相同；还有一条长度为$\tfrac13$的水平弦。
:::

::: proposition prop:int-half-chord (长度为一半的水平弦)
设$f$在$[0, 1]$上连续，且$f(0) = f(1)$成立。则存在一个$x \in [0, \tfrac12]$，使得$f(x + \tfrac12) = f(x)$成立。
:::

::: proof
令$g(x) = f(x + \tfrac12) - f(x)$对$x \in [0, \tfrac12]$成立。它连续，且
$$ g(0) + g(\tfrac12) = \big(f(\tfrac12) - f(0)\big) + \big(f(1) - f(\tfrac12)\big) = f(1) - f(0) = 0 . $$
所以$g(0)$和$g(\tfrac12)$要么都等于$0$，要么符号相反。两种情况下，@thm:intermediate-value都能给出一个$x \in [0, \tfrac12]$，使$g(x) = 0$。
:::

同样的想法结合$g(x) = f(x + \tfrac1n) - f(x)$可得，对每一个$n \ge 1$，对应的弦长为$1/n$。对于不是$1/n$形式的长度，该命题可能不成立；@exr:int-universal-chord同时给出了两部分内容。

::: pitfall pit:int-into-itself
@prop:fixed-point-interval要求把$[a, b]$映入同一区间$[a, b]$的映射。映射$f(x) = x + 1$在$[0, 1]$上连续，取值在闭区间$[1, 2]$内，但它没有不动点。证明一开始就不成立：$f(b) \le b$是错的。
:::

::: check chk:int-roots-fixed-points
1. 写出对$p(x) = x^3 + 4x - 2$证明@prop:odd-degree-root时$M$的取法，并检查$p(M)$和$p(-M)$的符号。
2. 证明$f(x) = 1 - x^3$在$[0, 1]$中有不动点，并将其定位在一个长度为$\tfrac14$的区间内。
3. 为什么@prop:fixed-point-interval不适用于$[0, 1]$上的$f(x) = 2x$，尽管$f$有不动点0？
:::
