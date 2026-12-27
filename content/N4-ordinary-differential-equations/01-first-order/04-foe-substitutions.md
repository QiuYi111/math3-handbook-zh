---
title: 代换
---

换一个未知函数，可以把方程变成我们能解的形式。例如，对$y' = (t + y)^2$，新的未知量$v = t + y$满足$v' = 1 + v^2$，这是可分离方程，所以$v = \tan(t + C)$，并且$y = \tan(t + C) - t$。本节介绍三类方程，每类都有标准的代换方法。

## 齐次方程

::: definition def:foe-homogeneous (齐次方程)
形如
$$ y' = F\Big( \frac{y}{t} \Big) , $$ {#eq:foe-homogeneous}
其中$F$在区间上连续，该方程是一阶**齐次方程**。它考虑在满足$t \ne 0$的集合上。
:::

::: lean def:foe-homogeneous
:::

右边在$t$和$y$同时乘以同一个$\lambda \ne 0$时保持不变。因此，从原点出发的每条射线上的斜率场相同，且一个缩放$(t, y) \mapsto (\lambda t, \lambda y)$能将解映射为解。一个形式为$M + N y' = 0$的方程，其中$M$和$N$是同次的齐次多项式$d$，就属于此类。除以$t^d$即可看出这一点。

::: proposition prop:foe-homogeneous (代换 v = y/t)
在满足$t \ne 0$的区间上，可导函数$y$是@eq:foe-homogeneous的解，当且仅当$v = y/t$是可分离方程的解。
$$ t \, v' = F(v) - v . $$ {#eq:foe-homogeneous-v}
:::

::: proof
由$y = tv$得$y' = v + t v'$。所以$y' = F(y/t)$成立当且仅当$v + t v' = F(v)$。
:::

::: lean prop:foe-homogeneous
:::

::: example ex:foe-homogeneous (一个齐次方程)
对$t > 0$和$y > 0$，考虑$y' = (t^2 + y^2)/(ty)$。右端是$F(v) = (1 + v^2)/v = 1/v + v$，所以@eq:foe-homogeneous-v成为$t v' = 1/v$。分离变量得$v \, dv = dt/t$，所以$\tfrac12 v^2 = \ln t + C$，并且
$$ y = t \sqrt{2 \ln t + 2C} . $$
解存在于$t > e^{-C}$。当$t$减小到$e^{-C}$时，解趋于$0$，斜率趋于无穷大。
:::

$F(v) = v$的根给出@eq:foe-homogeneous-v的常数解$v = c$，即@eq:foe-homogeneous的解$y = ct$。这些解是沿其方向的射线，斜率场恰好沿这些射线指向。

## 伯努利方程

::: definition def:foe-bernoulli (伯努利方程)
设$n$为一个实数，满足$n \ne 0$和$n \ne 1$，且$p$与$q$在某个区间上连续。方程
$$ y' + p(t) \, y = q(t) \, y^n $$ {#eq:foe-bernoulli}
是一个**伯努利方程**。
:::

::: lean def:foe-bernoulli
:::

当$n = 0$或$n = 1$时，方程是线性的。对其他$n$，方程不是线性的，但$y^{1 - n}$满足一个线性方程。

::: proposition prop:foe-bernoulli (代换 w = y^{1-n})
设$y$是在区间$J$上的正可导函数，且设$w = y^{1 - n}$。则$y$在$J$上满足@eq:foe-bernoulli当且仅当$w$满足线性方程。
$$ w' + (1 - n) \, p(t) \, w = (1 - n) \, q(t) . $$ {#eq:foe-bernoulli-linear}
:::

::: proof
链式法则给出 $w' = (1 - n) y^{-n} y'$。若 $y$ 满足 @eq:foe-bernoulli，则
$$ w' = (1 - n) y^{-n} \big( q y^n - p y \big) = (1 - n) \big( q - p \, y^{1 - n} \big) = (1 - n) (q - p w) , $$
这就是@eq:foe-bernoulli-linear。反过来，若$w$是@eq:foe-bernoulli-linear的解，则$y = w^{1/(1 - n)}$；把同样的计算倒过来，就得到@eq:foe-bernoulli，因为$y^{-n} \ne 0$。
:::

::: lean prop:foe-bernoulli
:::

对于整数$n$，同样的证明对负解也成立；对每个满足$y \ne 0$的区间上的解也成立。若$n > 0$，函数$y = 0$也是解，但代换看不到它。

::: example ex:foe-logistic-bernoulli (再看逻辑方程)
逻辑方程@eq:foe-logistic是$y' - r y = -(r/K) y^2$，即 Bernoulli 方程，其中$n = 2$。令$w = 1/y$，则@eq:foe-bernoulli-linear为$w' + r w = r/K$，其解为$w = 1/K + C e^{-rt}$。所以
$$ y(t) = \frac{1}{1/K + C e^{-rt}} = \frac{K}{1 + KC e^{-rt}} , $$
$y(0) = y_0$给出$KC = K/y_0 - 1$。这是N1的公式，现在无需使用部分分式即可求得。
:::

::: example ex:foe-bernoulli-linear (会爆破的 Bernoulli 方程)
考虑$y' = y - t y^2$。这里$p = -1$，$q = -t$，$n = 2$，所以$w = 1/y$是$w' + w = t$的解。由@eq:foe-linear-solution得$w = t - 1 + C e^{-t}$，代入$y(0) = y_0$得$C = 1 + 1/y_0$。@fig:foe-bernoulli画出两族解。若$y_0 > 0$，则$C > 1$，且$w$保持为正：它在$t = \ln C$处取得最小值$\ln C > 0$。所以$y = 1/w$对所有$t \ge 0$都存在，并按$1/t$衰减。若$y_0 = -1$，则$C = 0$，$y = 1/(t - 1)$，当$t \to 1$时它趋于$-\infty$。线性解$w$的零点就是 Bernoulli 解的爆破点。
:::

::: figure fig:foe-bernoulli {fig=n4-foe-bernoulli width=1.0}
(a) $w' + w = t$的解$w = t - 1 + Ce^{-t}$，取$C = \tfrac32, 2, 3$（墨色）和$C = 0, \tfrac12$（强调色），都趋近于直线$w = t - 1$。(b) $y' = y - ty^2$满足$y(0) = 2, 1, \tfrac12, -1, -2$的解$y = 1/w$。在$w$与$0$相交处，即$t = 0.768$和$t = 1$（虚线），解$y$趋于$-\infty$。
:::

## 黎卡提方程

::: definition def:foe-riccati (黎卡提方程)
设$q_0$、$q_1$和$q_2$在区间$J$上连续。方程
$$ y' = q_0(t) + q_1(t) \, y + q_2(t) \, y^2 $$ {#eq:foe-riccati}
是一个 **黎卡提方程**。
:::

::: lean def:foe-riccati
:::

当$q_2 = 0$时，方程是线性的；当$q_0 = 0$时，它是 Bernoulli 方程，其中$n = 2$。一般情形下，解的公式并不存在，@fig:foe-opening中的方程$y' = y^2 - t$就是一个例子。但有两种代换可使方程化为线性。

::: theorem thm:foe-riccati-linear (黎卡提方程可化为线性方程)
在区间$J$上考虑@eq:foe-riccati。

1. 设$y_1$是$J$上的一个解。函数$y = y_1 + 1/v$是解，当且仅当$v$是以下线性方程的解，其中$v \ne 0$可微：
$$ v' = -\big( q_1 + 2 q_2 y_1 \big) v - q_2 . $$ {#eq:foe-riccati-known}
2. 设$q_2$为$C^1$类，且在$J$上无零点。一个函数$y = -u'/(q_2 u)$，其中$u$二次可微且无零点，是解，当且仅当$u$满足二阶线性方程
$$ u'' - \Big( q_1 + \frac{q_2'}{q_2} \Big) u' + q_0 q_2 \, u = 0 . $$ {#eq:foe-riccati-second}
:::

::: proof
1. 我们有$y' = y_1' - v'/v^2$，又由$y_1' = q_0 + q_1 y_1 + q_2 y_1^2$得
$$ q_0 + q_1 y + q_2 y^2 = y_1' + \frac{q_1}{v} + \frac{2 q_2 y_1}{v} + \frac{q_2}{v^2} . $$
所以$y$是解，当且仅当$-v'/v^2 = (q_1 + 2 q_2 y_1)/v + q_2/v^2$。两边乘以$-v^2$，得@eq:foe-riccati-known。

2. 设$z = q_2 y = -u'/u$。则$z' = -u''/u + (u'/u)^2 = -u''/u + z^2$。另一方面，$y$是解，当且仅当
$$ z' = q_2' y + q_2 y' = \frac{q_2'}{q_2} z + q_0 q_2 + q_1 z + z^2 . $$
比较$z'$的两个表达式。函数$y$是解，当且仅当$-u''/u = (q_1 + q_2'/q_2) z + q_0 q_2$；在$z = -u'/u$下，这就是@eq:foe-riccati-second除以$-u$。
:::

::: lean thm:foe-riccati-linear
:::

第一部分说明：因为@eq:foe-riccati-known是一阶线性方程，所以由一个解经过两次积分就能得到其余所有解。第二部分把黎卡提方程与二阶线性方程联系起来，后者是第5章和第6章的内容。$u$的零点是$y$趋于无穷大的点。

::: example ex:foe-riccati-known (已知的一个解)
对于$y' = (y - t)^2 + 1$，函数$y_1 = t$是一个解：两边都等于$1$。这里$q_2 = 1$和$q_1 = -2t$，所以$q_1 + 2 q_2 y_1 = 0$，且@eq:foe-riccati-known是$v' = -1$。因此$v = C - t$，其他解为
$$ y = t + \frac{1}{C - t} , $$
每一项都在一个以$t = C$为起点或终点的区间上。
:::

::: example ex:foe-airy (常例与艾里函数)
对于$y' = y^2 - t$，有$q_0 = -t$、$q_1 = 0$和$q_2 = 1$。代入$y = -u'/u$得到[艾里方程]{.idx}
$$ u'' = t \, u . $$
其解构成由艾里函数$\mathrm{Ai}$和$\mathrm{Bi}$张成的函数平面；第6章用幂级数构造这两个函数。当$t \to \infty$时，$\mathrm{Ai}(t)$衰减，$\mathrm{Bi}(t)$增长，二者都像$e^{\pm \frac23 t^{3/2}}$乘以$t$的某次幂。增长解$u$满足$u'/u \approx \sqrt{t}$，给出$y \approx -\sqrt{t}$，这是位于@ex:foe-funnel的漏斗中的一个解。衰减解$u = \mathrm{Ai}$满足$u'/u \approx -\sqrt{t}$，给出位于@ex:foe-antifunnel的反漏斗中唯一的解$y = -\mathrm{Ai}'/\mathrm{Ai}$。由$\mathrm{Ai}(0) = 3^{-2/3}/\Gamma(\tfrac23)$和$\mathrm{Ai}'(0) = -3^{-1/3}/\Gamma(\tfrac13)$，其初值为
$$ y(0) = -\frac{\mathrm{Ai}'(0)}{\mathrm{Ai}(0)} = \frac{3^{1/3} \, \Gamma(\tfrac23)}{\Gamma(\tfrac13)} = 0.72901 \ldots , $$
二分法找到的数值。这里$\Gamma$是伽马函数。
:::

::: check chk:foe-substitutions
1. 把$y' = y/t + 1$当作齐次方程求解，再把答案代入线性方程检验。
2. 用哪个代换能把$y' + y = t y^3$化为一阶线性方程？这个方程是什么？
3. 证明$y = 1$是$y' = y^2 - 2y + 1$的解，并用@thm:foe-riccati-linear求出其他解。
:::
