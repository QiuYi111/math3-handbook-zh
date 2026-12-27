---
title: 斯内德科的F分布
---

本和兰兰运行两台切割钢棒的机器。这两台机器精度相同吗？每台各取一组钢棒样本，计算样本方差。由@thm:sdist-normal-sample知，每个样本方差都是一个卡方变量的倍数，且两者相互独立。两个相互独立的卡方变量各自除以自己的自由度后的比值，服从本节的$F$分布。第11章和第12章也用到相同的比值。

## 定义与密度

::: definition def:sdist-f ($F$ 定律)
设$U$和$V$相互独立，$U \sim \chi^2(m)$且$V \sim \chi^2(n)$。下面这个量的分布
$$ F = \frac{U / m}{V / n} $$
是自由度为$m$和$n$的**F分布**。我们记作$F \sim F(m, n)$；它的上分位点记作$F_{m,n,\alpha}$，其中$\mathbb{P}(F > F_{m,n,\alpha}) = \alpha$。
:::

::: lean def:sdist-f
:::

$m$和$n$的顺序很重要：$m$属于分子，$n$属于分母。$\frac Um$和$\frac Vn$的均值都是1，所以当$m$和$n$都很大时，$F$接近1。

::: proposition prop:sdist-f-density ($F$定律的密度及其与beta分布的关联) {lean="none: Mathlib has no F law and no density of a quotient of independent variables; the proof is long"}
设$F \sim F(m, n)$。则$F$的密度为
$$ f_{m,n}(x) = \frac{(m/n)^{m/2}}{\mathrm{B}(\frac m2, \frac n2)} \, x^{m/2 - 1} \Big(1 + \frac{m}{n}x\Big)^{-(m+n)/2} , \qquad x > 0 , $$ {#eq:sdist-f-density}
而变量$Y = \frac{mF}{mF + n}$服从分布$\operatorname{Beta}(\frac m2, \frac n2)$。
:::

::: proof
按定义写出$F = \frac{U/m}{V/n}$。数对$(U, V)$在$(0, \infty)^2$上的密度为$g_m(u) g_n(v)$，其中$g_k$同@eq:sdist-chi-squared-density。作变量变换，令$x = \frac{nu}{mv}$和$w = v$。逆变换为$u = \frac mn xw$、$v = w$，雅可比行列式为$\frac mn w$。由@thm:jd-change-of-variables知，$(F, W)$的密度为$g_m(\frac mn xw) \, g_n(w) \frac mn w$。对$w$积分：
$$ f_{m,n}(x) = \frac{(m/n)^{m/2} x^{m/2 - 1}}{2^{(m+n)/2} \Gamma(\frac m2)\Gamma(\frac n2)} \int_0^\infty w^{\frac{m+n}{2} - 1} \exp\Big(-\frac w2\Big(1 + \frac mn x\Big)\Big) \, dw . $$
伽马积分给出$\Gamma(\frac{m+n}{2}) \, 2^{(m+n)/2} (1 + \frac mn x)^{-(m+n)/2}$，再由$\mathrm{B}(a, b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a + b)}$（@eq:cl-beta-gamma）得到@eq:sdist-f-density。

对于贝塔分布，注意$Y = \frac{mF}{mF + n} = \frac{U}{U + V}$。映射$x \mapsto y = \frac{mx}{mx + n}$把$(0, \infty)$递增地映到$(0, 1)$上，其反函数为$x = \frac nm \frac{y}{1 - y}$，导数为$\frac{dx}{dy} = \frac nm \frac{1}{(1 - y)^2}$。此外$1 + \frac mn x = \frac{1}{1 - y}$。所以$Y$的密度为
$$ \begin{aligned} f_{m,n}\Big(\frac nm \frac{y}{1 - y}\Big) \frac nm \frac{1}{(1 - y)^2} &= \frac{1}{\mathrm{B}(\frac m2, \frac n2)} \Big(\frac{y}{1 - y}\Big)^{m/2 - 1} (1 - y)^{(m+n)/2} \frac{1}{(1 - y)^2} \\ &= \frac{y^{m/2 - 1}(1 - y)^{n/2 - 1}}{\mathrm{B}(\frac m2, \frac n2)} , \end{aligned} $$
这就是$\operatorname{Beta}(\frac m2, \frac n2)$（@def:beta-law）的密度。
:::

@fig:sdist-f-densities展示了其中四种密度。当$m = 1$或$m = 2$时，密度在0处最大。当$m \ge 3$时，密度在$\frac{m - 2}{m} \frac{n}{n + 2}$处达到峰值，该点小于1。

::: figure fig:sdist-f-densities {fig=p2-sdist-f-densities width=1}
$F(1, 10)$、$F(3, 20)$、$F(10, 10)$和$F(30, 60)$在$0 < x \le 5.2$上的密度曲线。每条曲线的上侧5%分位点都标在横轴上：4.965、3.098、2.978和1.649。两个自由度都增大时，分布越来越集中在1附近。
:::

## 两个恒等式

::: proposition prop:sdist-t-squared-f (平方与倒数)
1. 若$T \sim t(k)$，则$T^2 \sim F(1, k)$。
2. 若$F \sim F(m, n)$，则$\frac1F \sim F(n, m)$。

所以$F_{1,k,\alpha} = t_{k,\alpha/2}^2$，$F_{m,n,1-\alpha} = \frac{1}{F_{n,m,\alpha}}$。
:::

::: proof
第一部分：写出$T = \frac{Z}{\sqrt{V/k}}$。于是$T^2 = \frac{Z^2/1}{V/k}$，其中$Z^2 \sim \chi^2(1)$由@prop:sdist-chi-squared-additive可知与$V \sim \chi^2(k)$相互独立。这正是$F(1, k)$的定义。第二部分：$\frac1F = \frac{V/n}{U/m}$是同样形式的比值，只是把$U$和$V$的角色互换。

关于这些点：$\mathbb{P}(T^2 > t_{k,\alpha/2}^2) = \mathbb{P}(|T| > t_{k,\alpha/2}) = \alpha$，这是由$t(k)$的对称性得出的。又$\mathbb{P}(F < \frac{1}{F_{n,m,\alpha}}) = \mathbb{P}(\frac1F > F_{n,m,\alpha}) = \alpha$，所以$\frac{1}{F_{n,m,\alpha}}$就是上方概率为$1 - \alpha$的点。
:::

::: lean prop:sdist-t-squared-f
:::

例如$t_{10,0.025}^2 = 2.2281^2 = 4.965 = F_{1,10,0.05}$。$F$分布表只列出小$\alpha$的上侧分位点；第二部分则给出下侧分位点。

## 两个样本方差的比值

设$X_1, \ldots, X_{n_1}$独立同分布于$\mathcal{N}(\mu_1, \sigma_1^2)$，$Y_1, \ldots, Y_{n_2}$独立同分布于$\mathcal{N}(\mu_2, \sigma_2^2)$，且两个样本相互独立。由@thm:sdist-normal-sample、$\frac{(n_1 - 1)S_1^2}{\sigma_1^2} \sim \chi^2(n_1 - 1)$和$\frac{(n_2 - 1)S_2^2}{\sigma_2^2} \sim \chi^2(n_2 - 1)$，这两个量相互独立。把每个量除以它的自由度：
$$ \frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2} \sim F(n_1 - 1, n_2 - 1) . $$ {#eq:sdist-variance-ratio}
当$\sigma_1 = \sigma_2$时，两个样本方差的比值$\frac{S_1^2}{S_2^2}$服从$F(n_1 - 1, n_2 - 1)$，不管$\sigma$和两个总体的均值取什么值。

::: example ex:sdist-two-machines (比较两台机器)
汤姆量了他机器上的10根杆，兰兰量了她机器上的15根杆。他们得到$s_1^2 = 0.042$和$s_2^2 = 0.020$平方毫米，比值为2.10。如果两台机器的$\sigma$相同，这个比值就是$F(9, 14)$的一个取值。两侧各2.5%的分位点分别是$F_{9,14,0.025} = 3.209$和$F_{9,14,0.975} = \frac{1}{F_{14,9,0.025}} = \frac{1}{3.798} = 0.263$。2.10介于两者之间，所以对$F \sim F(9, 14)$来说，$\mathbb{P}(F > 2.10) = 0.103$。
:::

::: pitfall pit:sdist-f-order (哪个自由度在前)
$F(9, 14)$和$F(14, 9)$是两个不同的分布：它们的上侧2.5%分位点分别是3.209和3.798。第一个数属于分子方差的自由度。常见的错误之一是：把一个样本作分子，却把另一个样本的自由度排在前面。另一个错误是去查上侧分位点表，结果查到的是下侧分位点。这时应使用$F_{m,n,1-\alpha} = \frac{1}{F_{n,m,\alpha}}$，把两个自由度交换位置。数据有重尾时，比值的分布会明显偏离$F$，原因见@pit:sdist-variance-not-robust。
:::

## 计算分布函数

由@prop:sdist-f-density，对贝塔变量$Y$有$\mathbb{P}(F \le x) = \mathbb{P}(Y \le \frac{mx}{mx + n})$。贝塔分布的分布函数就是正则化不完全贝塔函数
$$ I_x(a, b) = \frac{1}{\mathrm{B}(a, b)} \int_0^x t^{a-1}(1 - t)^{b-1} \, dt , \qquad 0 \le x \le 1 , $$
所以$\mathbb{P}(F \le x) = I_{mx/(mx+n)}(\frac m2, \frac n2)$。对$t$，由@prop:sdist-t-squared-f的第一部分和对称性，对$x \ge 0$有
$$ \mathbb{P}(T > x) = \frac12 \mathbb{P}(F(1, k) > x^2) = \frac12 I_{k/(k + x^2)}\Big(\frac k2, \frac12\Big) , $$ {#eq:sdist-t-tail}
这里最后一步用了$1 - I_x(a, b) = I_{1-x}(b, a)$，它可由代换$t \mapsto 1 - t$得出。

为计算$I_x(a, b)$，我们使用连分数 [@olver2026, §8.17(v)]：
$$ I_x(a, b) = \frac{x^a(1 - x)^b}{a \, \mathrm{B}(a, b)} \cdot \cfrac{1}{1 + \cfrac{d_1}{1 + \cfrac{d_2}{1 + \cdots}}} , $$ {#eq:sdist-beta-fraction}
其中$d_{2m+1} = -\frac{(a + m)(a + b + m)x}{(a + 2m)(a + 2m + 1)}$，$d_{2m} = \frac{m(b - m)x}{(a + 2m - 1)(a + 2m)}$。当$x < \frac{a + 1}{a + b + 2}$很小时它收敛很快，此时参数靠近贝塔分布的均值附近。对较大的$x$，我们改算$I_{1-x}(b, a)$，这样参数就落在收敛较好的一侧。

::: algorithm alg:sdist-incomplete-beta (正则化不完全贝塔函数)
输入：$a > 0$，$b > 0$，$0 \le x \le 1$。输出：$I_x(a, b)$。

1. 若$x = 0$，返回0。若$x = 1$，返回1。
2. 若$x \ge \frac{a + 1}{a + b + 2}$，则返回$1 - I_{1-x}(b, a)$。计算时执行第3至第5步，但把$a$和$b$互换，并用$1 - x$代替$x$。
3. 设$w = \exp\big(\ln\Gamma(a + b) - \ln\Gamma(a) - \ln\Gamma(b) + a\ln x + b\ln(1 - x)\big)$，$C = 1$，$D = \frac{1}{1 + d_1}$，$h = D$。
4. 对$m = 1, 2, \ldots$：先令$d = d_{2m}$，再令$d = d_{2m+1}$，并设$D = \frac{1}{1 + dD}$，$C = 1 + \frac dC$，$h = hCD$。当$|CD - 1| < \varepsilon$时停止。
5. 返回$\frac{wh}{a}$。
:::

`examples/P2/dist/incbeta.go`中的Go代码逐行实现上述算法。

## 计算分位点

上侧分位点是方程$\mathbb{P}(T > x) = \alpha$的根。尾部概率随$x$增大而减小，且它的导数是密度的相反数，所以可以用牛顿法。但如果起点不好，牛顿迭代可能跳出范围。二分法总能收敛，但很慢。下面的算法维护一个包含根的区间：牛顿步落在这个区间内就用牛顿步，否则就把区间对半分。

::: algorithm alg:sdist-quantile (在区间内用牛顿步求分位点)
输入：在$[\ell, \infty)$上连续且递增的函数$g$，满足$g(\ell) \le 0$；它的导数$g'$；以及起始点$h > \ell$。输出：方程$g$的根$x$。

1. 当$g(h) < 0$时，设$\ell = h$，$h = 2h$。最后设$x = \frac{\ell + h}{2}$。
2. 重复：
3. | 计算$v = g(x)$。若$v = 0$，返回$x$。若$v < 0$，设$\ell = x$，否则设$h = x$。
4. | 设$x' = x - \frac{v}{g'(x)}$。若$x'$不在$(\ell, h)$内，则设$x' = \frac{\ell + h}{2}$。
5. | 若$|x' - x| \le 4 \cdot 10^{-16}|x'|$或$h - \ell \le 4 \cdot 10^{-16} h$，返回$x'$。否则设$x = x'$。
:::

求上侧分位点$t_{k,\alpha}$时，程序在$[0, \infty)$上解方程$g(x) = \alpha - \mathbb{P}(T > x) = 0$，导数取$g' = f_k$。对$\chi^2$和$F$，程序改为在小尾上求解：当$\alpha = 10^{-10}$时，方程$\mathbb{P}(V \le x) = 1 - 10^{-10}$只能保留尾部约6位数字，因为$1 - 10^{-10}$在$10^{-16}$附近有误差。方程$\mathbb{P}(V > x) = 10^{-10}$则能保留全部16位数字。软件包`examples/P2/dist`给出$t_{10,0.025} = 2.2281388520$、$\chi^2_{1,0.05} = 3.8414588207$和$F_{3,20,0.05} = 3.0983912121$。

::: check chk:sdist-f
1. 利用$t_{20,0.025} = 2.086$求$F_{1,20,0.05}$。
2. 已知$F_{10,5,0.05} = 4.735$，求点$c$，使得$\mathbb{P}(F < c) = 0.05$，其中$F \sim F(5, 10)$。
3. 设$Y \sim \operatorname{Beta}(2, 3)$。$\frac{3Y}{2(1 - Y)}$服从哪个$F$分布？
:::
