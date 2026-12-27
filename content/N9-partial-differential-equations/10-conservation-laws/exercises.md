---
title: 练习
---

::: exercise exr:pcs-first-shock {level=1}
解 Burgers 方程，其中$g = 3$对应$x < 0$，$g = 1$对应$x > 0$。求$u(1.9, 1)$。
:::

::: exercise exr:pcs-first-fan {level=1}
解 Burgers 方程，其中$g = 0$对应$x < 0$，$g = 2$对应$x > 0$。对所有$t > 0$，求$u(1, t)$。
:::

::: exercise exr:pcs-queue {level=1}
在限速为$60$公里/小时的道路上，每公里有$30$辆汽车。红灯亮起。队列中每公里有$150$辆汽车。在交通模型中，队列末端以多快的速度移动？一分钟后队列有多长？其中停着多少辆汽车？
:::

::: exercise exr:pcs-two-fluxes {level=1}
令$g = 0$对应$x < 0$，$g = 1$对应$x > 0$。求$f(u) = \frac12 u^2$和$f(u) = u(1 - u)$的熵解。第二个解对汽车意味着什么？
:::

::: exercise exr:pcs-standing {level=2}
始终令$u = u_-$对应$x < 0$，$u = u_+$对应$x > 0$。直接从@eq:pcs-integral出发，不使用@thm:pcs-rankine-hugoniot，证明：$u$是积分意义下的解，当且仅当$f(u_-) = f(u_+)$。
:::

::: exercise exr:pcs-other-law {level=2}
求$(\frac12 u^2)_t + (\frac13 u^3)_x = 0$这一守恒律在@pit:pcs-multiply时的跃变速度。并与 Burgers 方程中从$1$到$0$的跃变进行比较。
:::

::: exercise exr:pcs-green-light {level=2}
在$t = 0$时刻，$x = 0$处的灯变绿。道路在$x < 0$处拥堵，在$x > 0$处空旷。求交通模型中的密度，以及停在$x = -d$处的汽车的路径。它何时通过红绿灯？
:::

::: exercise exr:pcs-join {level=2}
设$u_1 > u_2 > u_3$。解 Burgers 方程，初值为：在$x < 0$处取$g = u_1$，在$0 < x < d$处取$g = u_2$，在$x > d$处取$g = u_3$。激波在何时、何处汇合？这个时间如何依赖于$u_2$？
:::

::: exercise exr:pcs-four-pieces {level=2}
设$a > 0$。对$t > 0$，令$u = -a$当$-\frac{at}{2} < x < 0$时，$u = a$当$0 < x < \frac{at}{2}$时，其余区域为$u = 0$。证明$u$是 Burgers 方程在初值$g = 0$下的积分意义下的解。哪一个跃变是不允许的？
:::

::: exercise exr:pcs-energy {level=3}
设$u$是 Burgers 方程的熵解。

1. 将@eq:pcs-entropy在$k$上积分，并证明：对$t > 0$上的每个检验函数$\psi \ge 0$，都有$\iint (\frac12 u^2\psi_t + \frac13 u^3\psi_x) \, dx \, dt \ge 0$。
2. 证明激波每秒破坏$\int \frac12 u^2 \, dx$的量是$\frac{1}{12} |[u]|^3$。对@ex:pcs-box和$t > 2$的情况进行验证。
:::

::: exercise exr:pcs-decay-proof {level=3}
证明 @prop:pcs-decay。
:::

::: exercise exr:pcs-cole-hopf-proof {level=3}
证明@prop:pcs-cole-hopf。对于界和数据，先说明$u^\varepsilon(x, t)$是$g$各值的平均值。
:::

::: exercise exr:pcs-cubic {level=3}
设$f(u) = u^3$。求$u_- = 1$和$u_+ = -1$的熵解。从$1$处出发的一道激波开始，到达值$w$，其速度为$f'(w)$。
:::

::: exercise exr:pcs-l1-scheme {level=3}
设$f$严格凸，并由满足$|U_j^0|, |V_j^0| \le B$和$\frac\tau h M \le 1$的数据用Godunov格式计算出$U_j^k$和$V_j^k$。设$\sum_j |U_j^0 - V_j^0| < \infty$。证明$\sum_j |U_j^k - V_j^k|$不随$k$增大。将$U_j^k$和$V_j^k$与从$\max(U_j^k, V_j^k)$开始的阶跃进行比较。
:::

::: exercise exr:pcs-lax1957 {level=4 source=lax1957}
拉克丝发现了解在长时间后的形态。设$u$为Burgers方程在$[-R, R]$之外为$0$的有界$g$下的熵解。设$P = -\min_y \int_{-\infty}^y g \, dx$和$Q = \max_y \int_y^\infty g \, dx$。令$N(x, t) = \frac xt$在$-\sqrt{2Pt} < x < \sqrt{2Qt}$时成立，其余区域为$N = 0$。

1. 证明将$g$替换为$u(\cdot, t)$后，$P$和$Q$不变。
2. 证明$\int |u(x, t) - N(x, t)| \, dx \le \frac{C}{\sqrt t}$对$t \ge 1$成立。当$t$很大时，从$u(\cdot, t)$中能恢复多少$g$？
3. 拉克丝如何陈述一般凸通量的结果？
:::

::: exercise exr:pcs-oleinik1957 {level=4 source=oleinik1957}
奥莱尼克使用单侧界证明了唯一性，这早于克鲁茨科夫定理。设$f \in C^2(\mathbb{R})$且$f'' \ge \theta > 0$。设$u$是一个积分解，其数据如@eq:pcs-data所示，且存在常数$E$，使得对几乎所有的$t$、所有$z > 0$以及几乎所有的$x$，$u(x + z, t) - u(x, t) \le \frac{Ez}{t}$成立。

1. 证明$u$是熵解。
2. 奥莱尼克如何证明这样的$u$至多有一个？她解的是哪个线性方程？
:::

::: exercise exr:pcs-order {level=2 compute=true}
用Godunov格式，对$\frac\tau h = 0.8$和$h = \frac{1}{20}, \frac{1}{40}, \dots, \frac{1}{320}$计算@ex:pcs-box在$t = 1$和$t = 4$处的解。测量$h\sum_j |U_j - \bar u_j|$，其中$\bar u_j$是单元上的精确平均值。误差以多快的速度下降？
:::

::: exercise exr:pcs-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，证明：若$u_- \ne u_+$，则@eq:pcs-speed在$f(u) = \frac12 u^2$时的激波速度为$\frac12 (u_- + u_+)$。
:::

## 讨论

- 观察一个交通灯处的排队。密度在哪里发生跃变，又在哪里缓慢变化？跃变是随汽车一起移动，还是汽车穿过跃变？
- 无黏性方程更简单，却仍需依赖有黏性方程中的规则。当$\varepsilon$设为$0$时，丢失了哪些信息？
- 两位朋友用两种格式计算同一个激波。两者的结果都很锐利，但激波的位置不同。在没有精确解的情况下，他们如何判断谁是正确的？
- 项目：从桥上拍摄绿灯亮起时的车辆。在$(x, t)$平面中画出它们的路径，并与@exr:pcs-green-light进行比较。
