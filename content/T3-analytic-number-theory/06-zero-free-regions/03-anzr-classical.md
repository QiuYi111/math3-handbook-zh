---
title: zeta 的经典区域
---

## 角不等式

@thm:gz-no-zeros-line的证明用下式清除了直线$\sigma = 1$
$$ 3 + 4 \cos\theta + \cos 2\theta = 2 (1 + \cos\theta)^2 \ge 0 . $$ {#eq:anzr-angle}
当$\sigma > 1$时有$-\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + it) = \sum_n \Lambda(n) n^{-\sigma} \cos(t \log n)$。所以由@eq:anzr-angle和$\theta = t \log n$，对所有实数$t$都有
$$ -3 \, \frac{\zeta'}{\zeta}(\sigma) - 4 \operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + it) - \operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + 2it) \ge 0 . $$ {#eq:anzr-three-four-one}
等号的情况很重要（@fig:anzr-trigonometric）：$\sigma = 1$附近的零点需要对大多数素数有$\cos(\gamma \log p)$接近$-1$，于是$\cos(2\gamma \log p)$接近$1$。

::: figure fig:anzr-trigonometric {fig=t3-anzr-trigonometric width=0.8}
和$3 + 4\cos\theta + \cos 2\theta$（实线）及其各部分$3$（点线）、$4\cos\theta$（虚线）和$\cos 2\theta$（点划线）。该和只在$\theta = \pi$处等于$0$。
:::

设$\sigma = 1 + \delta$，且设$\beta + i\gamma$为零点。位于$1$的极点在第一项中贡献约$\frac3\delta$。零点在第二项中贡献约$-\frac{4}{\delta + 1 - \beta}$。若$1 - \beta$远小于$\delta$，则和约为$-\frac1\delta$，其余部分必须补偿这一差距。其余部分的量级为$\log|\gamma|$。因此，$1 - \beta$不能小于一个常数除以$\log|\gamma|$。

## 关于ζ函数的两个界限

要得到常数的数值，我们需要两个带有数字的估计值。第一个是
$$ - \frac{\zeta'}{\zeta}(\sigma) < \frac{1}{\sigma - 1} \qquad (1 < \sigma \le 2) . $$ {#eq:anzr-pole}
函数$x^{-\sigma}$是凸函数。因此它在$[n, n + 1]$上的积分最多不超过两端值的平均值，而$n \ge 1$上的和得到$\zeta(\sigma) \ge \frac{1}{\sigma - 1} + \frac12$。函数$x^{-\sigma} \log x$先上升后下降，最大值为$\frac{1}{e\sigma}$。所以它在$n$上的和最多不超过其积分加上这个最大值，且$-\zeta'(\sigma) \le \frac{1}{(\sigma - 1)^2} + \frac{1}{e\sigma}$。由于$\frac{1}{e\sigma} < \frac12 \le \frac{1}{2(\sigma - 1)}$，这小于$\frac{1}{\sigma - 1} \zeta(\sigma)$。

第二个是$\zeta(s)$在@eq:anzr-center的圆盘中的大小的界：
$$ |\zeta(s)| \le 2.4 \, |t|^{7/16} \qquad \big( \tfrac{9}{16} \le \sigma \le \tfrac{25}{16} , \ |t| \ge 13 \big) . $$ {#eq:anzr-zeta-size}
设$t > 0$，取$K = 0$及@eq:anzf-zeta-em中的最小整数$N \ge t$。对$n < N$的求和至多为$1 + \int_1^t x^{-9/16} dx = \frac{16}{7} t^{7/16} - \frac97$。接下来两项至多为$\frac{(t + 1)^{7/16}}{t} + \frac12 t^{-9/16}$，小于$\frac97$。由@eq:anzf-em-bound可知余项至多为
$$ \frac{|s| |s + 1|}{12 (\sigma + 1)} N^{-\sigma - 1} \le \frac{(t + 3)^2}{18.75} \, t^{-25/16} \le \frac{(16/13)^2}{18.75} \, t^{7/16} < 0.081 \, t^{7/16} . $$
合起来这小于 $2.37 \, t^{7/16}$。

对于$\sigma > 1$我们也需要$\big| \frac{1}{\zeta(s)} \big| = \big| \sum_n \mu(n) n^{-s} \big| \le \zeta(\sigma)$。在$\sigma = \frac{17}{16}$处，这最多为$1 + \frac{1}{\sigma - 1} = 17$。

## 定理

$\zeta(s)$的**无零点区域**是形式为$\sigma \ge 1 - \eta(t)$的集合，其中$\eta$是一个正的函数，且该集合不含$\zeta(s)$的任何零点。

::: theorem thm:anzr-zeta (经典区域，德拉瓦莱·普桑)
存在常数$c > 0$，使得对满足以下条件的$s \neq 1$都有$\zeta(s) \neq 0$：
$$ \sigma \ge 1 - \frac{c}{\log(|t| + 2)} . $$ {#eq:anzr-zeta}
可以取 $c = \frac{1}{4100}$。
:::

::: proof
*低处零点。* 该区域位于$\sigma > 0$，且$\zeta$在$\sigma \ge 1$处没有零点。因此只需考虑非平凡零点。由@prop:anzf-no-low-zero知，它们满足$|\gamma| > 14$。所以$1$处的极点永远不会靠近我们的圆盘。由于$\zeta(\bar s) = \overline{\zeta(s)}$，设$\rho = \beta + i\gamma$为零点，且满足$\gamma > 14$。不妨设$\beta \ge \frac{13}{16}$，否则无需证明。

*局部公式。* 对中心$s_0 = \frac{17}{16} + i\gamma$取$R = \frac12$使用@lem:anzr-local。在大圆盘内，高度介于$13$和$\gamma + \frac12$之间。由@eq:anzr-zeta-size和$\frac{1}{|\zeta(s_0)|} \le 17$，可取$M = M_1 = \log 40.8 + \frac{7}{16} \log(\gamma + \frac12)$。零点$\rho$与$s_0$的距离不超过$\frac14$。设$\sigma = 1 + \delta$，其中$0 < \delta \le \frac{3}{16}$。在@eq:anzr-one-sided中保留零点$\rho$，舍去其他零点。对中心$\frac{17}{16} + 2i\gamma$，舍去所有零点：
$$ -\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + i\gamma) \le 32 M_1 - \frac{1}{\sigma - \beta} , \qquad -\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + 2i\gamma) \le 32 M_2 , $$
其中$M_2 = \log 40.8 + \frac{7}{16} \log(2\gamma + \frac12)$。

*综合起来。* 在$t = \gamma$处取@eq:anzr-three-four-one，并结合@eq:anzr-pole，得到
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 32 (4 M_1 + M_2) . $$ {#eq:anzr-main-inequality}
设$U = \log(\gamma + 2)$。则$\log(2\gamma + \frac12) \le U + \log 2$且$4 M_1 + M_2 \le 5 \log 40.8 + \frac{7}{16} \log 2 + \frac{35}{16} U < 18.85 + 2.1875 \, U < 9U$，因为$U > \log 16$且$6.8125 \cdot \log 16 = 18.88\ldots$。所以@eq:anzr-main-inequality中的最后一项小于$288 U$。

*选取$\delta$。* 取$\delta = \frac{u}{288 U}$，其中数$u$介于$0$和$1$之间。则$\frac{4}{\delta + 1 - \beta} < \frac{3 + u}{\delta}$，所以
$$ 1 - \beta > \delta \Big( \frac{4}{3 + u} - 1 \Big) = \frac{u (1 - u)}{3 + u} \cdot \frac{1}{288 U} . $$ {#eq:anzr-choice}
第一个因子在$u = \sqrt{12} - 3 = 0.4641\ldots$处最大，此时为$(2 - \sqrt3)^2 = 0.07179\ldots$。所以$1 - \beta > \frac{1}{4012 \, U} > \frac{1}{4100 \, U}$，又$\delta < \frac{3}{16}$，正是我们需要的。
:::

::: example ex:anzr-constant (常数从哪里来)
三个数给出$4100$。因子$32$是$\frac{16}{R}$。$9$是$\frac{4M_1 + M_2}{U}$的界：在$\gamma = 14$处为$8.905$，并随$\gamma \to \infty$降至$\frac{35}{16}$。第三个数是$(2 - \sqrt3)^{-2} = 13.93$。高度较大时，乘积为$32 \cdot \frac{35}{16} \cdot 13.93 = 975$。
:::

一般来说，一个恒非负的三角和$a_0 + a_1 \cos\theta + \dots$会引出@eq:anzr-choice中的因子$\frac{u (a_1 - a_0 - u)}{a_0 + u}$。该方案有其最大值和最优的$u$：

```go file=examples/T3/regions/regions.go region=gain
d := math.Sqrt(a1) - math.Sqrt(a0)
return d * d, math.Sqrt(a0) * d
```

其余系数乘到误差上，而@exr:anzr-polynomials比较两个和。条件$a_1 > a_0$是必需的（@exr:anzr-coefficients）。

## 更好的常数

更好的方法加入了更多想法，并利用已算出的零点。卡迪里在2005年证明了$\zeta(s)$没有满足以下条件的零点：
$$ \sigma \ge 1 - \frac{1}{5.69693 \, \log|t|} , \qquad |t| \ge 2 $$ {#eq:anzr-kadiri}
［@kadiri2005］。我们陈述此结果，不予证明。下表比较两者的宽度。

| $t$ | $10^3$ | $10^6$ | $10^{12}$ |
|---|---|---|---|
| $\frac{1}{5.69693 \log t}$ | $0.0254$ | $0.0127$ | $0.00635$ |
| $\frac{1}{4100 \log(t + 2)}$ | $0.0000353$ | $0.0000177$ | $0.00000883$ |

两个常数相差$720$倍，但形状相同：当$t$的平方增大时，宽度减半。

::: check chk:anzr-classical
1. 证明中为什么使用高度$2\gamma$？
2. 在@eq:anzr-main-inequality中，用$3$代替$4$。这时不等式说明什么？
3. 假设已知$|\zeta(s)| \le e^{\sqrt{\log|t|}}$对$\sigma \ge \frac{9}{16}$及较大的$|t|$成立。该证明会给出多大的宽度？
:::
