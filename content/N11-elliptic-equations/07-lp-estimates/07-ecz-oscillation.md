---
title: 有界振荡
---

## 什么取代了有界

当$p = \infty$时，不等式不成立（@prop:ecz-endpoint），但$\partial_{12} u$至多像对数那样增长。要精确表达这一点，我们需要一个对$\log r$而言有限、且不受常数影响的量。它就是立方体上的平均振荡$\frac{1}{|Q|} \int_Q |w - w_Q| \, dx$。

对$w = \log |x|$，它对所有立方体都可由一个常数控制：改变尺度只会给$w$加上一个常数，而常数不计。在与边长相比远离$0$的立方体上，$w$几乎为常数。这里需要两个事实。算子$T$将有界函数映为有界平均振荡函数。而这样的函数即使取指数后仍可积。

::: proposition prop:ecz-bounded-oscillation (有界右端项)
存在一个仅依赖于$n$的常数$C$，使得对$f \in L^2(\mathbb{R}^n) \cap L^\infty(\mathbb{R}^n)$及每一个立方体$Q$
$$ \frac{1}{|Q|} \int_Q |Tf - (Tf)_Q| \, dx \le C \, \lVert f \rVert_\infty . $$ {#eq:ecz-bounded-oscillation}
:::

::: proof
设$y_Q$是$Q$的中心，$s$是其边长，设$B$是以$y_Q$为中心、半径为$s \sqrt n$的球。设$f = f_1 + f_2$，其中在$B$上$f_1 = f$，在外部$f_1 = 0$。对近的部分，使用柯西-施瓦茨不等式和$L^2$中的界：
$$ \frac{1}{|Q|} \int_Q |T f_1| \, dx \le \Big( \frac{1}{|Q|} \int |T f_1|^2 \, dx \Big)^{1/2} \le \Big( \frac{|B|}{|Q|} \Big)^{1/2} \lVert f \rVert_\infty . $$
对远的部分，令$m = \int_{\mathbb{R}^n \setminus B} K(y_Q - y) f(y) \, dy$。这是有限的，因为在那里$K$和$f$都在$L^2$中。由@eq:ecz-off-support和@eq:ecz-kernel-difference，并交换$x$与$y$的角色，对几乎每个$x \in Q$有
$$ |T f_2(x) - m| \le \lVert f \rVert_\infty \int_{|y - y_Q| > s\sqrt n} \frac{C s}{|y - y_Q|^{n+1}} \, dy \le C \, \lVert f \rVert_\infty . $$
$|Tf - m|$在$Q$上的平均值至多为$C \lVert f \rVert_\infty$。对任意常数$m$，$|w - w_Q|$的平均值至多是$|w - m|$的平均值的两倍。
:::

## 指数函数

@fig:ecz-oscillation展示了单位区间上的对数。其超过均值$s$的点所成集合，其测度按$e^{-s}$的速率衰减。下一个引理说明：对所有有界平均振荡函数，这都是最坏情形。证明反复使用停止立方体，每次都在上一层的立方体内进行。

::: figure fig:ecz-oscillation {fig=n11-ecz-oscillation width=0.95}
函数$w = \log \frac1x$在$Q_0 = (0, 1)$上。 (a) $w$及其在$Q_0$上的平均值$1$，以及在$(0, \frac12)$和$(0, \frac14)$上的平均值，每一步增长$\log 2$。 (b) 在对数尺度上，集合中满足$|w - 1| > s$的部分的测度。对于$s \ge 1$，其值为$e^{-1-s}$。
:::

::: lemma lem:ecz-exponential (指数可积性)
设$Q_0$是一个立方体，且$w \in L^1(Q_0)$。又设$M > 0$，并且对每个立方体$Q \subseteq Q_0$，都有$\frac{1}{|Q|} \int_Q |w - w_Q| \, dx \le M$。此时有$c_n = 2^{-n-1} \log 2$
$$ \big| \{ x \in Q_0 : |w - w_{Q_0}| > s \} \big| \le 2 e^{-c_n s / M} \, |Q_0| \qquad \text{for all } s \ge 0 , $$ {#eq:ecz-exponential}
$$ \frac{1}{|Q_0|} \int_{Q_0} e^{c \, |w - w_{Q_0}|} \, dx \le 3 \quad \text{and} \quad \frac{1}{|Q_0|} \int_{Q_0} e^{c w} \, dx \cdot \frac{1}{|Q_0|} \int_{Q_0} e^{-c w} \, dx \le 9 , \qquad c = \frac{c_n}{2M} . $$ {#eq:ecz-exponential-mean}
:::

::: proof
将$w$除以$M$，使$M = 1$。

*一步。* 设$Q$是$Q_0$中的立方体，取$w - w_Q$在$Q$中高度为$2$的停止立方体$Q_k$。这样做是允许的，因为$|w - w_Q|$的平均值至多为$1$。由@lem:ecz-stopping-cubes得
$$ \sum_k |Q_k| \le \frac12 |Q| , \qquad |w_{Q_k} - w_Q| \le 2^{n+1} , \qquad |w - w_Q| \le 2 \ \text{ almost everywhere outside } \textstyle\bigcup_k Q_k . $$

*所有步骤。* 从$Q_0$开始。对它的每个停止立方体做一步，再对每个停止立方体的停止立方体做一步，如此继续。第$m$步所有立方体的体积之和至多为$2^{-m} |Q_0|$。设$x \in Q_0$不在第$m$步的任何一个立方体中。除去一个零测集，存在最小的步骤$j \le m$，使$x$不在该步的任何一个立方体中。从$Q_0$往下经过$j - 1$个立方体，在最后一个立方体中，$w$与其平均值之差至多为$2$。所以
$$ |w(x) - w_{Q_0}| \le (j - 1) \, 2^{n+1} + 2 \le m \, 2^{n+1} . $$
因此，对$m = 0, 1, 2, \dots$，有$|\{ |w - w_{Q_0}| > m \, 2^{n+1} \}| \le 2^{-m} |Q_0|$。对$s \ge 0$，令$m$为$2^{-n-1} s$的整数部分，则$2^{-m} \le 2 \cdot 2^{-s / 2^{n+1}} = 2 e^{-c_n s}$。

*积分。* 根据分层公式，结合$c = \frac12 c_n$，
$$ \frac{1}{|Q_0|} \int_{Q_0} e^{c \, |w - w_{Q_0}|} \, dx = 1 + \int_0^\infty c \, e^{cs} \, \frac{|\{ |w - w_{Q_0}| > s \}|}{|Q_0|} \, ds \le 1 + \int_0^\infty 2c \, e^{-cs} \, ds = 3 . $$
上一条结论中的两个因子分别至多为$3 e^{c w_{Q_0}}$和$3 e^{-c w_{Q_0}}$。
:::

上一条结论将在第9章中使用。若$w$是正函数$u$的对数，它比较$u$的一个小幂次与$\frac1u$的同一幂次的平均值。在 Harnack 不等式的证明中，这是从正幂次过渡到负幂次的桥梁。

::: example ex:ecz-log (对数)
设$w = \log \frac1x$在$(0, 1)$上。其均值为$1$，且
$$ \int_0^1 e^{c w} \, dx = \int_0^1 x^{-c} \, dx = \frac{1}{1 - c} \qquad \text{for } c < 1 , $$
而当$c \ge 1$时，积分为无穷大。因此需要一个依赖于振荡大小的指数$c$。函数$w$在$(0, 1)$上的平均振荡为$2 \int_0^{1/e} (\log \frac1x - 1) \, dx = \frac2e \approx 0.736$。由伸缩性，它在每个区间$(0, a)$上取值相同。
:::

两个结果合起来说明：若函数$u \in C_c^\infty(\mathbb{R}^n)$满足$|\Delta u| \le 1$，则$e^{c \, |D^2 u - (D^2 u)_Q|}$在每个立方体$Q$上的平均值有界，其中$c$和这个界只依赖于$n$。这正是在$p = \infty$处 Calderón-Zygmund 不等式的正确端点。

::: check chk:ecz-oscillation
1. 证明：对每个常数$m$，$|w - w_Q|$在$Q$上的平均值至多是$|w - m|$的平均值的两倍。
2. 计算$(0, \frac12)$的指示函数在$(0, 1)$上的平均振荡。指示函数的最大平均振荡是多少？
3. 在满足$a \le 1$的区间$(0, a)$上，$\sqrt{\log \frac1x}$是否有有界平均振荡？
4. 当$n = 1$且$M = 1$时，$c$在@eq:ecz-exponential-mean中的值是多少？
:::
