---
title: 对数
---

设$f = \log x$在$(0, 1)$上。由于$\int_0^1 \log x \, dx = -1$，均值为$-1$，且$\log x > -1$恰好在$x > \frac1e$处成立。$\log x + 1$在$0$上下两部分的积分相等，因此
$$ \int_0^1 |\log x + 1| \, dx = 2 \int_0^{1/e} (-1 - \log x) \, dx = -2 \big[ x \log x \big]_0^{1/e} = \frac2e . $$ {#eq:hbm-log-oscillation}

现在取$(0, r)$，令$x = ry$。由于$\log(ry) = \log r + \log y$，函数只相差一个常数。这使均值发生平移，但不改变到均值的距离。因此对一切$r > 0$，
$$ \frac1r \int_0^r \Big| \log x - (\log r - 1) \Big| \, dx = \frac2e . $$ {#eq:hbm-log-scaling}
一个有界的函数不可能在所有地方都有大值。对数函数确实有大值，但在每个尺度上，相对于该尺度的均值而言，这些大值是罕见的。

::: example ex:hbm-log-levels (水平集)
$\log x$在$(0, 1)$上远离其均值的频率是多少？当$t \ge 1$时，不等式$\log x + 1 > t$没有解$x < 1$。因此$|\log x + 1| > t$意味着$\log x < -1 - t$，且
$$ |\{ x \in (0, 1) : |\log x + 1| > t \}| = e^{-1-t} \qquad (t \ge 1) . $$ {#eq:hbm-log-levels}
每一段长度$1$在$t$中将测量值除以$e$。由于@eq:hbm-log-scaling，$(0, r)$的相同份额远离均值超过$(0, r)$，对每一个$r$而言。
:::

对数从何而来？设$f = \operatorname{sgn}$，它被$1$所界住。积分$\frac1\pi \int \frac{\operatorname{sgn} y}{x - y} \, dy$在无穷远处发散。我们在$|y| = R$处截断$f$。$1_{[a, b]}$的变换是$\frac1\pi \log \big| \frac{x - a}{x - b} \big|$，所以
$$ H(\operatorname{sgn} \cdot 1_{[-R, R]})(x) = \frac1\pi \log \frac{x^2}{|x^2 - R^2|} = \frac2\pi \log |x| - \frac2\pi \log R - \frac1\pi \log \Big| 1 - \frac{x^2}{R^2} \Big| . $$ {#eq:hbm-sgn}
当$R \to \infty$时，最后一项趋于$0$，且对有界的$x$是一致的。常数$\frac2\pi \log R$趋于$\infty$。因此，只有忽略常数时极限才存在，此时极限为$\frac2\pi \log |x|$。第 7.4 节对所有有界函数严格证明了这一点。

::: check chk:hbm-opening
1. 求$f(x) = x$在$(0, r)$上到其均值的平均距离。它在$r$中一致有界吗？
2. 当$0 < t < 1$时，@eq:hbm-log-levels的集合有多大？
3. $3 \log x + 5$在$(0, r)$上到其均值的平均距离是多少？
:::
