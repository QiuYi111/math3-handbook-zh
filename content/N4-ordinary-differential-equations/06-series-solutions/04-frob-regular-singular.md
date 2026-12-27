---
title: 正则奇点
---

在奇点处，解不必是解析的。欧拉—柯西方程$t^2 y'' + a t y' + b y = 0$的解为@prop:lvar-euler-cauchy，它显示了在$t = 0$处可能出现的情形：解可以是$t^r$的形式，其幂$r$为实数或复数，也可以是$t^r \ln t$的形式。本节专门讨论那些方程近似于欧拉—柯西方程的奇点，并求出可能的幂。

## 正则奇点与非正则奇点

将@eq:frob-second-order乘以$t^2$。若$t p(t)$和$t^2 q(t)$在$0$处解析，我们可以将方程写为
$$ t^2 y'' + t \, \tilde p(t) \, y' + \tilde q(t) \, y = 0 , \qquad \tilde p(t) = \sum_m \tilde p_m t^m , \quad \tilde q(t) = \sum_m \tilde q_m t^m , $$ {#eq:frob-regular-form}
其中$\tilde p = t p$和$\tilde q = t^2 q$是解析的。当$\tilde p$和$\tilde q$为常数时，这就是欧拉-柯西方程；一般地，其他项在$0$附近小一个因子$t$。

::: definition def:frob-regular-singular (正则奇点与非正则奇点)
若$(t - t_0) p(t)$和$(t - t_0)^2 q(t)$在$t_0$处解析，则$y'' + p(t) y' + q(t) y = 0$的奇点$t_0$是**正则奇点**。不是正则奇点的奇点称为**非正则奇点**。
:::

::: lean def:frob-regular-singular
:::

若正则奇点在$t_0 \ne 0$，我们将变量平移为$s = t - t_0$，并在$s$中采用@eq:frob-regular-form。以下设该点为$0$，并省略波浪号：从现在起，$p$和$q$表示@eq:frob-regular-form中的解析系数
$$ t^2 y'' + t \, p(t) \, y' + q(t) \, y = 0 . $$ {#eq:frob-regular}

::: example ex:frob-singular-kinds (三个奇点)
1. 方程$t^2 y'' + t y' + (t^2 - \nu^2) y = 0$具有形式@eq:frob-regular，其中$p = 1$，$q = t^2 - \nu^2$。因此$0$是正则奇点。
2. 勒让德方程@eq:frob-legendre在$t_0 = 1$处：除以$1 - t^2$后，其系数为$-2t/(1 - t^2)$和$\lambda/(1 - t^2)$。于是$(t - 1) \cdot \frac{-2t}{1 - t^2} = \frac{2t}{1 + t}$和$(t - 1)^2 \cdot \frac{\lambda}{1 - t^2} = -\frac{\lambda (t - 1)}{1 + t}$在$1$处解析，$1$是正则奇点。由对称性，$-1$也是正则奇点。
3. 方程$t^2 y'' + (3t - 1) y' + y = 0$有$t p(t) = (3t - 1)/t$，它在$0$处不解析。点$0$是非正则奇点。
:::

在非正则奇点处，级数可能完全失效。对第三个方程，尝试$y = \sum_k a_k t^k$。$t^k$的系数是$k(k - 1) a_k + 3k a_k - (k + 1) a_{k+1} + a_k$，所以$(k + 1) a_{k+1} = (k + 1)^2 a_k$和$a_k = k! \, a_0$。级数$\sum_k k! \, t^k$逐项满足方程，但只在$t = 0$处收敛。

## 指示方程

对于@eq:frob-regular，我们尝试幂乘以一个级数，
$$ y = t^r \sum_{k \ge 0} a_k t^k , \qquad a_0 \ne 0 , \quad t > 0 . $$ {#eq:frob-ansatz}
项$a_k t^{r+k}$在$t^2 y''$中贡献$(r + k)(r + k - 1) a_k t^{r+k}$，在$t y'$中贡献$(r + k) a_k t^{r+k}$。乘以$p$和$q$的级数，并收集$t^{r+k}$的系数。令
$$ F(r) = r(r - 1) + p_0 r + q_0 $$ {#eq:frob-indicial}
结果是
$$ F(r + k) \, a_k + \sum_{j=0}^{k-1} \big( (r + j) \, p_{k-j} + q_{k-j} \big) a_j = 0 , \qquad k \ge 0 . $$ {#eq:frob-frobenius-recurrence}
对于$k = 0$，和为空，由于$a_0 \ne 0$，需要$F(r) = 0$。

::: definition def:frob-indicial (指数方程)
二次方程$F(r) = r(r - 1) + p_0 r + q_0 = 0$称为@eq:frob-regular在$0$处的**指标方程**，其中$p_0 = p(0)$，$q_0 = q(0)$。它的根是$0$处的指标。
:::

::: lean def:frob-indicial
:::

@eq:frob-regular的指标方程就是欧拉-柯西方程$t^2 y'' + p_0 t y' + q_0 y = 0$的方程@eq:lvar-indicial，其中系数固定在$0$处的值。两根之和为$1 - p_0$，两根之积为$q_0$。

对于根$r$，只要$F(r + k) \ne 0$，关系式@eq:frob-frobenius-recurrence就能由$a_0, \dots, a_{k-1}$确定$a_k$。若对某个$k \ge 1$，$r + k$是另一个根，即两根相差一个正整数，则该关系式失效。由此得到根$r_1$和$r_2$的三种情形，当它们为实数时，规定$r_1 \ge r_2$：

1. $r_1 - r_2$不是整数。两个根都产生一个级数。
2. $r_1 = r_2$。只有一个根，第二个解必取另一种形式。
3. $r_1 - r_2 = N$是正整数。根$r_1$给出一个级数。对于$r_2$，第$k = N$步有$F(r_2 + N) = 0$，而递推式只有在其中的和为零时才能解出$a_N$。

@fig:frob-indicial展示了方程@ex:frob-singular-kinds的三种情况，其中$F(r) = r^2 - \nu^2$。

::: figure fig:frob-indicial {fig=n4-frob-indicial width=1.0}
$t^2 y'' + t y' + (t^2 - \nu^2) y = 0$ 的指示多项式 $F(r) = r^2 - \nu^2$，其根用圆圈标出，点 $r_2 + k$、$k = 0, 1, 2, 3$ 用实心点标出，这些点是从下根 $r_2 = -\nu$ 出发的递推式要除以 $F$ 的位置。左图，$\nu = \frac13$：没有使 $k \ge 1$ 成立的点 $r_2 + k$ 是根。中图，$\nu = 0$：两个根重合。右图，$\nu = 1$：点 $r_2 + 2$ 是上根，满足 $F = 0$。
:::

## 复数指数

$F$的根可以是复数，例如欧拉—柯西方程$t^2 y'' + t y' + y = 0$在$F(r) = r^2 + 1$时的情况。当$t > 0$时，我们定义$t^r = e^{r \ln t}$，并且@eq:frob-frobenius-recurrence的计算对复数$r$和复数$a_k$依然成立。如果系数是实数，则一个解的共轭也是解，因此$t^r \sum a_k t^k$的实部和虚部都是实解。两个复根$\alpha \pm i\beta$之差为$2i\beta$，它不是整数，所以它们属于第一种情况。本章其余部分中，根都是实数。

::: check chk:frob-regular-singular
1. 判断$t^3 y'' + y = 0$和$t^2 (1 - t) y'' + t y' - y = 0$的奇点类型。
2. 求$t^2 y'' + 3 t y' + (1 + t) y = 0$在$0$处的指示方程及其指数。
3. 证明：把方程写成@eq:frob-regular的形式时，常点处的指数为$0$和$1$。
:::
