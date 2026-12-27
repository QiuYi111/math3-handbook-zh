---
title: 矩与导数
---

设$X$服从均值为$1$的指数分布，所以$\varphi(t) = 1/(1 - it)$。像对实分式那样求导，得$\varphi'(t) = i/(1 - it)^2$和$\varphi''(t) = 2i^2/(1 - it)^3$。在$t = 0$处，它们分别为$\varphi'(0) = i$和$\varphi''(0) = -2$。与矩$\mathbb{E} X = 1$和$\mathbb{E} X^2 = 2$比较，得到$\varphi'(0) = i \, \mathbb{E} X$和$\varphi''(0) = i^2 \, \mathbb{E} X^2$。形式上，对$\mathbb{E}[e^{itX}]$在均值号内求导：每次求导都会带下一个因子$iX$。本节把这个法则严格化，并且需要对$e^{ix}$的泰勒多项式给出一个精确的界。

## 指数函数的两个界

对于实数 $x$ 和 $n \ge 0$，设
$$ R_n(x) = e^{ix} - \sum_{k=0}^{n} \frac{(ix)^k}{k!} . $$
Go 程序对$n = 1$和$2$计算$\lvert R_n(x) \rvert$，并与$\lvert x \rvert^{n+1} / (n + 1)!$和$2 \lvert x \rvert^n / n!$中的较小者比较：

| $x$ | $0.1$ | $0.5$ | $1$ | $2$ | $4$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\lvert R_1(x) \rvert$ | $0.00500$ | $0.12413$ | $0.48626$ | $1.78749$ | $5.03604$ | $7.10361$ |
| $n = 1$的界 | $0.00500$ | $0.125$ | $0.5$ | $2$ | $8$ | $16$ |
| $\lvert R_2(x) \rvert$ | $0.00017$ | $0.02074$ | $0.16357$ | $1.23714$ | $7.93117$ | $31.64094$ |
| $n = 2$的界 | $0.00017$ | $0.02083$ | $0.16667$ | $1.33333$ | $10.66667$ | $64$ |

在$0$附近，第一个界几乎是精确的。当$x$很大时，第二个界更小：它的增长像$x^n$而不像$x^{n+1}$，因为$e^{ix}$始终在单位圆上，而多项式会增长。@fig:chf-taylor画出了误差和这两个界。

::: figure fig:chf-taylor {fig=p3-chf-taylor width=1.0 panels=2}
$\lvert R_n(x) \rvert$是$e^{ix}$（实线）的泰勒多项式的误差，其中 (a) $n = 1$，(b) $n = 2$，并与界$x^{n+1}/(n + 1)!$（虚线）和$2x^n/n!$（点线）对比。误差始终小于两者中的较小者。
:::

::: proposition prop:chf-taylor-bound ($e^{ix}$的泰勒界)
对于实数 $x$ 和 $n \ge 0$，
$$ \lvert R_n(x) \rvert \le \min\Big( \frac{\lvert x \rvert^{n+1}}{(n + 1)!} , \frac{2 \lvert x \rvert^n}{n!} \Big) . $$
:::

::: proof
我们首先通过关于$n$的归纳法证明
$$ R_n(x) = \frac{i^{n+1}}{n!} \int_0^x (x - s)^n e^{is} \, ds . $$ {#eq:chf-taylor-remainder}
复函数的积分按实部和虚部分别定义，$\int_0^x$在$x < 0$时表示$-\int_x^0$。当$n = 0$时，右边为$i \int_0^x e^{is} \, ds = e^{ix} - 1 = R_0(x)$，因为$e^{is}$的导数是$i e^{is}$（@lem:chf-complex-exp）。假设@eq:chf-taylor-remainder对$n$成立。分部积分得
$$ \int_0^x (x - s)^n e^{is} \, ds = \frac{x^{n+1}}{n + 1} + \frac{i}{n + 1} \int_0^x (x - s)^{n+1} e^{is} \, ds . $$
乘以 $i^{n+1}/n!$。第一项变为 $(ix)^{n+1}/(n + 1)!$，所以
$$ R_{n+1}(x) = R_n(x) - \frac{(ix)^{n+1}}{(n + 1)!} = \frac{i^{n+2}}{(n + 1)!} \int_0^x (x - s)^{n+1} e^{is} \, ds . $$
因为$\lvert e^{is} \rvert = 1$，所以@eq:chf-taylor-remainder得出$\lvert R_n(x) \rvert \le \frac{1}{n!} \big\lvert \int_0^x \lvert x - s \rvert^n \, ds \big\rvert = \frac{\lvert x \rvert^{n+1}}{(n + 1)!}$。

对于第二个界，设$n \ge 1$。由于$\frac{i^n}{(n - 1)!} \int_0^x (x - s)^{n-1} \, ds = \frac{(ix)^n}{n!}$，把@eq:chf-taylor-remainder用于$n - 1$得
$$ R_n(x) = R_{n-1}(x) - \frac{(ix)^n}{n!} = \frac{i^n}{(n - 1)!} \int_0^x (x - s)^{n-1} (e^{is} - 1) \, ds . $$
由$\lvert e^{is} - 1 \rvert \le 2$可知，此值至多为$\frac{2}{(n - 1)!} \cdot \frac{\lvert x \rvert^n}{n} = \frac{2 \lvert x \rvert^n}{n!}$。对于$n = 0$，有$\lvert R_0(x) \rvert = \lvert e^{ix} - 1 \rvert \le 2$。
:::

## 矩提供导数

::: theorem thm:chf-moments (矩与特征函数的导数)
设 $n \ge 1$ 和 $\mathbb{E} \lvert X \rvert^n < \infty$。则：

1. $\varphi$具有$n$阶连续导数，且$\varphi^{(k)}(t) = \mathbb{E}\big[(iX)^k e^{itX}\big]$对$k \le n$成立，因此$\varphi^{(k)}(0) = i^k \, \mathbb{E} X^k$；
2. 当$t \to 0$时，
$$ \varphi(t) = \sum_{k=0}^{n} \frac{(it)^k}{k!} \mathbb{E} X^k + o(\lvert t \rvert^n) ; $$
3. 更精确地说，对所有实数 $t$，
$$ \Big\lvert \varphi(t) - \sum_{k=0}^{n} \frac{(it)^k}{k!} \mathbb{E} X^k \Big\rvert \le \lvert t \rvert^n \, \mathbb{E}\Big[ \min\Big( \frac{\lvert t \rvert \lvert X \rvert^{n+1}}{(n + 1)!} , \frac{2 \lvert X \rvert^n}{n!} \Big) \Big] . $$
:::

::: proof
由于$\lvert x \rvert^k \le 1 + \lvert x \rvert^n$对于$k \le n$，所有矩$\mathbb{E} \lvert X \rvert^k$与$k \le n$都是有限的。

第一部分。对$k$归纳。假设$\varphi^{(k)}(t) = \mathbb{E}[(iX)^k e^{itX}]$对$k < n$成立。函数$(ix)^k e^{itx}$在$t$处的导数为$(ix)^{k+1} e^{itx}$，其模至多为$\lvert x \rvert^{k+1}$。这个界与$t$无关，且$\mathbb{E} \lvert X \rvert^{k+1} < \infty$。所以对实部和虚部应用@thm:mct-parameter-derivative，得$\varphi^{(k+1)}(t) = \mathbb{E}[(iX)^{k+1} e^{itX}]$。同一个界和@thm:mct-parameter-continuity表明每个$\varphi^{(k)}$都连续。

第三部分：将$x = tX$代入@prop:chf-taylor-bound并取平均值。由@lem:chf-modulus可知，左边至多为$\mathbb{E} \lvert R_n(tX) \rvert$，而@prop:chf-taylor-bound的界给出了右边。

第二部分。设$M_t = \min\big( \lvert t \rvert \lvert X \rvert^{n+1}/(n + 1)! , 2 \lvert X \rvert^n / n! \big)$。则$M_t \le 2 \lvert X \rvert^n / n!$，它可积，且当$t \to 0$时在每一点有$M_t \to 0$。由控制收敛定理（@thm:mct-dominated），$\mathbb{E} M_t \to 0$，所以第三部分的界为$o(\lvert t \rvert^n)$。
:::

第 3 部分中的两个界用途不同。第一个需要$\mathbb{E} \lvert X \rvert^{n+1} < \infty$，误差量级为$\lvert t \rvert^{n+1}$。第二个只需要$n$阶矩，下一章林德伯格定理的证明用的就是两者的较小者。

::: corollary cor:chf-second-order (二阶展开)
如果$\mathbb{E} X = 0$和$\mathbb{E} X^2 = \sigma^2 < \infty$，那么
$$ \varphi(t) = 1 - \frac{\sigma^2 t^2}{2} + o(t^2) \qquad (t \to 0) , $$
并且 $\big\lvert \varphi(t) - 1 + \frac{\sigma^2 t^2}{2} \big\rvert \le t^2 \, \mathbb{E}\big[ \min\big( \lvert t \rvert \lvert X \rvert^3 / 6 , X^2 \big) \big]$ 对所有 $t$ 成立。
:::

::: proof
这就是@thm:chf-moments中取$n = 2$的情形。
:::

对于在$[-\sqrt{3}, \sqrt{3}]$上的均匀分布，其均值为$0$，方差为$1$，特征函数为$\sin(\sqrt{3} t) / (\sqrt{3} t)$。在$t = 0.1$处，它等于$0.995007$，且$1 - t^2/2 = 0.995$。

## 反过来，奇数阶不成立

标准柯西分布有$\mathbb{E} \lvert X \rvert = \infty$，而$e^{-\lvert t \rvert}$在$0$处不可导：右导数为$-1$，左导数为$1$。所以一阶矩的不存在可从$\varphi$看出。反过来，@exr:chf-second-derivative表明，如果$\varphi''(0)$存在，那么$\mathbb{E} X^2 < \infty$。对每个偶数阶都成立。对奇数阶不成立：存在分布，它的$\mathbb{E} \lvert X \rvert = \infty$，但特征函数在$0$处可导 [@durrett2019]。

::: check chk:chf-moments
1. 使用@thm:chf-moments求$\mathbb{E} X$和$\mathbb{E} X^2$，针对参数为$\lambda$的泊松分布$X$。
2. 在$x = 0.1$和$n = 1$时，@prop:chf-taylor-bound中的哪个界更小？在$x = 8$时呢？
3. $1 - t^4$能否在$t = 0$附近成为方差有限分布的特征函数？
:::
