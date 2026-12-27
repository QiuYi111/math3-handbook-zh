---
title: 练习
---

::: exercise exr:logi-fixed-multipliers {level=1}
1. 对于哪些$\mu$，$f_\mu$的不动点$p_\mu$是超稳定的？对于哪些$\mu$，它的乘数是$-\frac12$？
2. 证明$(f_\mu^2(x) - x)/(f_\mu(x) - x) = \mu^2 x^2 - \mu (\mu + 1) x + (\mu + 1)$，并由此推出$f_3^2(x) - x = -x (3x - 2)^3$。
3. 设$1 < \mu < 3$，并设$x$接近$p_\mu$。证明$x$的轨道在$\mu < 2$时从一侧趋近$p_\mu$，而在$\mu > 2$时从两侧交替趋近。
:::

::: exercise exr:logi-seven-halves {level=1}
设 $\mu = \frac72$。

1. 验证$\{ \frac37, \frac67 \}$是$f_\mu$的$2$周期轨道，并与@prop:logi-two-cycle的公式比较。
2. 证明该循环的乘数是$-\frac54$，并求$p_\mu$的乘数。两者中哪个吸引？
3. 利用@sec:logi-period-doubling的表格，求$f_\mu$的吸引周期轨道的周期。
:::

::: exercise exr:logi-order {level=1}
1. 写出肖可夫斯基序的前八个数和后五个数。
2. 如果一个区间上的连续映射有一个最小周期为$6$的点，它必定还有哪些最小周期？有最小周期为$9$的点呢？有最小周期为$16$的点呢？
3. 设$f$是区间上的连续映射。证明：若$f$有一个周期不是$2$的幂的周期轨道，则它有无穷多个周期的周期轨道。并证明：若它的所有周期都是$2$的幂，则这些周期恰为$1, 2, \ldots, 2^a$（对某个$a$），或为$2$的全部幂。
:::

::: exercise exr:logi-euler {level=1}
设$y' = r y (1 - y/K)$，其中$r, K > 0$，并设$h > 0$为步长。

1. 写出欧拉步$y_{n+1} = y_n + h r y_n (1 - y_n/K)$，并证明$x_n = hr \, y_n/(\mu K)$（其中$\mu = 1 + hr$）满足@eq:logi-euler。
2. 对哪些$h$，每个满足$0 < x_0 < 1$的$y_0$都能对所有$n$有$0 \le x_n \le 1$？当$h$增大时，某些$y_0$会怎样？
3. 设$r = K = 1$，$h = 2.2$。求欧拉迭代格式在长期运行中的振荡范围。
:::

::: exercise exr:logi-superstable-two {level=2}
1. 证明$f_\mu^2(\frac12) = \frac12$当且仅当$\mu^3 - 4\mu^2 + 8 = 0$，并把该式分解为$(\mu - 2)(\mu^2 - 2\mu - 4)$。
2. 由此推出：$s_1 = 1 + \sqrt5$是$(2, 4]$中唯一使$\frac12$具有最小周期$2$的参数，并验证$\mu_1 < s_1 < \mu_2$。
3. 验证$2$周期轨道$\{ \frac12, \frac{1 + \sqrt5}{4} \}$与@prop:logi-two-cycle一致，并验证乘数$5 - (\mu - 1)^2$在$s_1$处为零。
:::

::: exercise exr:logi-schwarzian-examples {level=2}
1. 证明$S f_\mu(x) = -6/(1 - 2x)^2$。
2. 对$f(x) = x^3 - 3x$计算$S f$，并证明只要$f'(x) \ne 0$，它就在此处处处为负。
3. 证明满足$ad - bc \ne 0$的莫比乌斯映射$f(x) = (ax + b)/(cx + d)$有$S f = 0$。
4. 设$f$是次数至少为$2$的多项式，其导数只有实根。利用@eq:logi-schwarzian-n证明：只要$f' \ne 0$，就有$S f < 0$。
5. 证明对$f(x) = x^3 + x$有$S f(0) > 0$。第4部分中的哪个假设不成立？
:::

::: exercise exr:logi-period-three-hand {level=2}
设$f \colon [0, 1] \to [0, 1]$在$[0, \frac12]$和$[\frac12, 1]$上为线性，且$f(0) = \frac12$、$f(\frac12) = 1$、$f(1) = 0$。

1. 验证$0, \frac12, 1$是$3$周期轨道，并求$f$的不动点。
2. 验证$\{ \frac13, \frac56 \}$是$2$周期轨道。
3. 设$I = [0, \frac12]$、$J = [\frac12, 1]$。画出@prop:logi-covering的覆盖图，并利用回路$I \to J \to J \to J \to I$，通过解线性方程求一个最小周期为$4$的周期轨道。
4. $f$有哪些最小周期？
:::

::: exercise exr:logi-newton-superstable {level=2}
设 $G(\mu) = f_\mu^2(\frac12) - \frac12$。

1. 证明$G(\mu) = \mu^2 (4 - \mu)/16 - \frac12$，并说明由@eq:logi-parameter-derivative可得$G'(\mu) = \mu (8 - 3\mu)/16$。
2. 从$\mu = 3.2$出发做一步牛顿迭代，并把结果与$s_1 = 1 + \sqrt5$比较。
3. $G'$在哪里为零？解释为什么从该点附近的初始值出发做牛顿迭代，找不到$s_1$。
:::

::: exercise exr:logi-doubling-operator {level=2}
设$D$为@eq:logi-doubling中的算子。

1. 写出$D(\mathrm{id})$在$[0, 1]$的三等分区间上的表达式。求它的不动点，并证明$[0, \frac13]$上每个点的最小周期为$2$。
2. 设$g$具有$5$那段尾部的最小周期，就像@exr:logi-period-five中的映射经尺度变换后一样。在$3$、$6$、$10$、$12$、$20$中，哪些是$D g$的最小周期？
3. 直接根据@prop:logi-tails的证明说明：$D g$恰有一个不动点，没有其他奇最小周期。
:::

::: exercise exr:logi-kneading-word {level=2}
1. 在$\mu = s_2 = 3.4985617$处，对$k = 1, \ldots, 4$计算$f_\mu^k(\frac12)$，并读出揉捏序列。
2. 当$\mu$略小于和略大于$s_1$时，揉捏序列分别是什么？
3. 证明$W_n$是由@eq:logi-doubling-word生成的词，它含$2^n - 1$个字母；第$x$个字母在$n$为奇数时为$L$，在$n$为偶数时为$R$。
:::

::: exercise exr:logi-tent-periods {level=2}
设$T(x) = 1 - |1 - 2x|$为帐篷映射，$f_4$为$\mu = 4$的逻辑斯蒂映射。

1. 证明$T^n$在每个区间$[j 2^{-n}, (j + 1) 2^{-n}]$上是斜率为$\pm 2^n$的线性函数，并把每个区间映到$[0, 1]$上。由此推出$T^n$，从而$f_4^n$恰有$2^n$个不动点。
2. 找出映射$T$的两个$3$周期轨道，并用@prop:orb-tent-logistic的共轭把它们对应到映射$f_4$上。
3. 证明每一个$f_4$的周期都是排斥的，符合@cor:logi-one-cycle。
:::

::: exercise exr:logi-feigenbaum-compute {level=2 compute=true}
使用`logistic`包中的函数`Superstable`、`Deltas`和`Newton`（@alg:logi-superstable）。

1. 对$n$计算$s_n$，直到$15$。牛顿法在何处不再满足容差？原因是什么？这些比值给出了$\delta$的多少位数字？
2. 对$n \le 11$计算$d_n = f_{s_n}^{2^{n-1}}(\frac12) - \frac12$和比值$d_n/d_{n+1}$，并将它们与$-\alpha$比较。
3. 修改对应族$g_\mu(x) = \mu \sin(\pi x)$的代码，临界点为$\frac12$，起点为$s_0 = \frac12$，导数为$x_{k+1}' = \sin(\pi x_k) + \mu \pi \cos(\pi x_k) \, x_k'$。求$0.78$附近的$s_1$，计算间隙的比值，并与$\delta$比较。
:::

::: exercise exr:logi-lean {level=2 lean=true}
在Lean中，在有有理数上定义逻辑斯蒂映射$\mu = \frac72$，`def logi (x : ℚ) : ℚ := 7 / 2 * x * (1 - x)`。证明$\frac37$的最小周期为$2$，即`Function.minimalPeriod logi (3 / 7) = 2`。用`norm_num`计算这两个值，最后以`Function.minimalPeriod_eq_prime`结束。
:::

::: exercise exr:logi-two-cycle-global {level=3}
设 $3 < \mu \le 1 + \sqrt5$，设 $q_1 < q_2$为 @prop:logi-two-cycle的 $2$-循环。

1. 证明$f_\mu$将$I = [\frac12, \frac{\mu}{4}]$映射到自身，并且$f_\mu^2$在$I$上单调递增。
2. 证明$\frac12 \le q_1 < p_\mu < q_2 \le \frac{\mu}{4}$，并证明$f_\mu^2$在$I$中没有其他不动点。
3. 证明：在$f_\mu^2$作用下，$I$中除$p_\mu$外的每一点的轨道趋近于$q_1$或$q_2$。
4. 推出：除非轨道落在$p_\mu$上，否则每个$x \in (0, 1)$的轨道都趋于$2$-周期。
:::

::: exercise exr:logi-period-five {level=3}
设$f \colon [1, 5] \to [1, 5]$在每个区间$[i, i + 1]$上都是线性的，且$f(1) = 3$、$f(2) = 5$、$f(3) = 4$、$f(4) = 2$、$f(5) = 1$。

1. 验证$1, 3, 4, 2, 5$是一个$5$-周期。
2. 设 $I_i = [i, i + 1]$。求四个区间的覆盖图。
3. 证明该图中除$I_3 \to I_3 \to I_3$外没有长度为$3$的环，并且轨道始终留在$I_3$中的唯一点是不动点$\frac{10}{3}$。
4. 推出$f$没有素周期为$3$的点。为什么这说明$5$不能迫使$3$出现？
:::

::: exercise exr:logi-convex {level=3}
设$f$在区间上具有三阶连续导数，且$f' \ne 0$，并设$u = |f'|^{-1/2}$。

1. 证明 $S f = -2 u''/u$。所以 $S f < 0$ 当且仅当 $u'' > 0$。
2. 再次推导@lem:logi-minimum：若$S f < 0$，则$|f'|$没有正的局部极小值。
3. 求逻辑斯蒂映射和莫比乌斯映射的$u$，并对照@exr:logi-schwarzian-examples检查第1部分。
:::

::: exercise exr:logi-sharkovskii-full {level=4 source=sharkovskii1964}
Sharkovskii的论文[@sharkovskii1964]完整证明了@thm:logi-sharkovskii。

1. 找出论证：素周期为$n \ge 2$的周期轨道会迫使素周期为$2$的周期轨道出现。利用@prop:logi-covering的覆盖关系把它写出来，并注意所得的点不是不动点。
2. 完成大纲中的奇数情形：证明覆盖图包含它所声称的环，并且每个环都给出一个具有所述素周期的点。
3. 对$b = a$和$m' > m$进行一般情况的归纳。
:::

::: exercise exr:logi-li-yorke-chaos {level=4 source=li1975}
阅读Li和Yorke的论文[@li1975]。

1. 找出他们主要定理的假设：一个点$a$满足$f^3(a) \le a < f(a) < f^2(a)$，或满足反向不等式。证明一个$3$-周期给出这样的点，并且这样的点不必是周期点。
2. 找出他们在区间上的引理，并与@prop:logi-covering比较。
3. 按照他们构造打乱集的方法进行。他们使用哪些区间序列？为什么集合中的两点满足@def:logi-scrambled的两个条件？
4. 证明@thm:logi-li-yorke的最后一个条件意味着集合中没有点趋于周期轨道。
:::
