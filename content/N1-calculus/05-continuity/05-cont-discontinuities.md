---
title: 间断点的种类
---

一个停车场每小时收费2欧元。停留$t$小时需支付$f(t) = 2\lceil t \rceil$欧元，其中$t > 0$：2欧元对应$t = 1$，但$t = 1.01$对应4欧元。图像呈阶梯状，每过一整小时价格上升2欧元。该函数在$t = 1$处有左右极限，分别为从左侧趋近时的2欧元和从右侧趋近时的4欧元，两者不同。这是最常见的不连续情况，也是本章开头三种@fig:cont-failures情形中的第一种。

::: definition def:jump-discontinuity (跳跃间断点)
设$f$在包含$a$的某个区间上有定义。如果左右极限$f(a^-) = \lim_{x \to a^-} f(x)$和$f(a^+) = \lim_{x \to a^+} f(x)$都存在且不相等，则$f$在$a$处有**跳跃间断点**，数$f(a^+) - f(a^-)$称为$f$在$a$处的跳跃量。
:::

::: definition def:cont-removable (可去间断点)
如果$\lim_{x \to a} f(x) = L$存在，但$f(a) \ne L$，则$f$在$a$处有**可去间断点**。
:::

名字说明了我们可以做什么：将一个值$f(a)$改为$L$，新的函数在$a$处连续。同样地，一个在$a$处未定义但在此处有极限的函数，可以扩展为在$a$处连续的函数。函数$(x^2 - 1)/(x - 1)$在1处取值2后变为$x + 1$。这种跳跃无法通过这种方式消除：在$a$处没有一个值同时接近$f(a^-)$和$f(a^+)$。

其他所有间断点都至少有一个单侧极限不存在。这样的间断点有时称为本质间断点。它出现在函数无界增长的时候，例如$1/x$在0附近，不管0处取什么值；也出现在函数振荡的时候，例如$\sin(1/x)$在@fig:cont-failures(c)中的情形。

::: example ex:cont-classify (间断点的分类)
1. 向下取整函数$\lfloor x \rfloor$，即不超过$\le x$的最大整数（@def:reals-integer-part），在每个不是整数的$a$处连续：在区间$(\lfloor a \rfloor, \lfloor a \rfloor + 1)$上它是常数。在整数$n$处，它有$f(n^-) = n - 1$和$f(n^+) = n = f(n)$，跳跃量为1。
2. 设$f(x) = x^2$，其中$x \ne 1$且$f(1) = 2$。在1处的极限为1，间断点可去，如@fig:cont-failures(b)所示。
3. 符号函数在$x < 0$时取$-1$，在0处取$0$，在$x > 0$时取$1$，它在0处有大小为2的跳跃。无论在0处取什么值，它都不连续。
4. 设$f(x) = 1/x$，其中$x \ne 0$且$f(0) = 0$。则当$x \to 0^+$时，$f(x) \to \infty$，所以右极限不存在，该间断点是本质的。
:::

递增函数只可能出现第一种情形，即跳跃间断点。递增函数不会振荡，而且在$a$附近，它被$a$两侧点上的函数值限制住。所以它有单侧极限，就像有界的单调数列有极限一样（@thm:monotone-convergence）。

::: proposition prop:cont-monotone-one-sided (单调函数的单侧极限)
设$f$在开区间$I$上递增，即只要$x < y$在$I$内，就有$f(x) \le f(y)$；再设$a \in I$。则左右极限都存在，且
$$ f(a^-) = \sup\{f(x) : x \in I,\ x < a\} \le f(a) \le \inf\{f(x) : x \in I,\ x > a\} = f(a^+) . $$
所以$f$在$a$处要么连续，要么在$a$处有跳跃间断，跳跃量为$f(a^+) - f(a^-) > 0$。
:::

::: proof
集合$\{f(x) : x < a\}$非空，且以$f(a)$为上界，因此有上确界$s \le f(a)$（@def:reals-supremum）。令$\varepsilon > 0$。由于$s - \varepsilon$不是上界，存在$I$中的$c < a$，满足$f(c) > s - \varepsilon$。对每个满足$c < x < a$的$x$，函数递增，所以$s - \varepsilon < f(c) \le f(x) \le s$。取$\delta = a - c$，这就证明了$\lim_{x \to a^-} f(x) = s$。把大小顺序反过来，用同样的论证可知，右极限是下确界。如果两个单侧极限相等，那么它们都等于夹在中间的$f(a)$，由@prop:cont-two-sides可知函数在$a$处连续。否则就有跳跃。
:::

::: lean prop:cont-monotone-one-sided
:::

递减函数也有同样的性质，因为$-f$是递增的。递增函数仍可以有很多跳跃：$\lfloor x \rfloor$在每个整数处都有一个；@exr:cont-jumps-at-rationals构造了一个在每个有理数处都有跳跃的函数。但它的跳跃最多只有可数多个。

::: proposition prop:monotone-discontinuities-countable (单调函数有可数多个间断点。)
开区间$I$上的单调函数，至多有可数多个间断点。
:::

::: proof
设$f$递增；对递减的$f$，改用$-f$。由@prop:cont-monotone-one-sided知，每个间断点$a$都是跳跃，所以开区间$J_a = (f(a^-), f(a^+))$非空。由@thm:reals-rationals-dense可在$J_a$中选一个有理数$r(a)$。对两个间断点$a < b$，取一点$c$，满足$a < c < b$；于是
$$ f(a^+) \le f(c) \le f(b^-) , $$
所以$J_a$中的每一个点都小于$J_b$中的每一个点。这些区间互不相交，因此$r(a) \ne r(b)$。映射$a \mapsto r(a)$是从间断点集合到$\mathbb{Q}$的一个单射。有理数是可数的（F1，第10章），因此间断点的集合是可数的。
:::

这个证明并没有列出所有间断点，只给出了一个映入$\mathbb{Q}$的单射。@exr:cont-monotone-jumps给出了第二种证明，通过计数大的跳跃来完成。

::: pitfall pit:cont-jump-needs-both-limits
函数在$a$处不连续，不一定就在那里有跳跃。“跳跃”一词要求左右两个单侧极限都存在。函数$\sin(1/x)$无论在0处取什么值，在0处都没有跳跃；函数$1/x$也没有。关于单调函数的命题之所以有用，正是因为它排除了这些情况。
:::

::: check chk:cont-discontinuities
1. 把$f(x) = x/|x|$（其中$f(0) = 0$）在0处的间断点分类，并把$g(x) = x^2/|x|$（其中$g(0) = 1$）在0处的间断点分类。
2. 对于$f(x) = \lfloor 2x \rfloor$，列出$[0, 2]$中的间断点及其跳跃值。
3. 在$(0, 1)$上递增的函数能有可去间断点吗？用@prop:cont-monotone-one-sided说明。
:::
