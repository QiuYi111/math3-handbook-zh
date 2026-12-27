---
title: 对数
---

方程$e^x = 2$有解：$\exp$连续，$\exp 0 = 1 < 2 < e = \exp 1$，且@thm:intermediate-value给出一个$x \in (0, 1)$。由于$\exp$严格递增，因此仅有一个解。其值为$x = 0.693147\dots$，我们称之为$\ln 2$。本节将$e^x = y$的解表示为$y$的函数。

::: definition def:log (自然对数)
**自然对数**函数$\ln : (0, \infty) \to \mathbb{R}$是指数函数$\exp$的反函数：对$y > 0$，$\ln y$是唯一满足$\exp x = y$的实数$x$。因此
$$ \exp(\ln y) = y \quad\text{for } y > 0, \qquad \ln(\exp x) = x \quad\text{for all real } x . $$ {#eq:elem-log-inverse}
:::

这个定义是合理的。$\exp$严格递增（@prop:elem-exp-positive），所以是单射，其值域为$(0, \infty)$（@prop:elem-exp-image）。因此，每个$y > 0$都恰好对应一个$x$，使得$\exp x$。根据@thm:continuous-inverse，$\ln$在$(0, \infty)$上连续且严格递增。如@fig:elem-exp-log所示，它的图像是$\exp$的图像关于直线$y = x$的镜像。因为$\exp 0 = 1$且$\exp 1 = e$，所以得到$\ln 1 = 0$且$\ln e = 1$。

许多书籍将$\log$写作$\ln$。在本书中，$\ln$是自然对数，其他底数的对数则携带其底数，如$\log_{10}$。

## 规则

对数的法则就是$\exp$的法则，倒过来读。

::: proposition prop:log-rules (对数的运算法则)
对于 $x, y > 0$及每一个整数 $n$：

1. $\ln(xy) = \ln x + \ln y$;
2. $\ln(1/x) = -\ln x$ 和 $\ln(x/y) = \ln x - \ln y$；
3. $\ln(x^n) = n \ln x$;
4. $\ln x \le x - 1$，等号仅在$x = 1$成立。
:::

::: proof
1. 设 $a = \ln x$ 和 $b = \ln y$。由 @thm:exp-add得 $\exp(a + b) = \exp a \exp b = xy$。所以 $a + b$是指数为 $xy$的数，即 $\ln(xy)$。
2. 由第1部分可知，$\ln x + \ln(1/x) = \ln 1 = 0$。然后 $\ln(x/y) = \ln x + \ln(1/y) = \ln x - \ln y$。
3. 由@prop:elem-exp-positive的第4部分可知，$\exp(n \ln x) = (\exp \ln x)^n = x^n$。
4. 将$t = \ln x$代入$\exp t \ge 1 + t$：$x \ge 1 + \ln x$。等式$\exp t = 1 + t$仅在$t = 0$时成立：对于$t > 0$，项$t^2/2$使$\exp t$变大，而对于$t < 0$，@prop:elem-exp-positive的证明会产生正余数。
:::

::: lean prop:log-rules
:::

第一部分说明了对数为何被发明：对数表可以将乘积转化为和。例如 $\ln 6 = \ln 2 + \ln 3 = 0.693147 + 1.098612 = 1.791759$。

## 导数

::: theorem thm:elem-log-derivative (ln 的导数)
$\ln$在$(0, \infty)$上可导，且
$$ \ln' x = \frac{1}{x} . $$ {#eq:elem-log-derivative}
:::

::: proof
$\exp$可导且严格递增，在处处满足$\exp' = \exp > 0$。由@thm:inverse-derivative可知，反函数$\ln$在每个$y = \exp x$处均可导，且
$$ \ln' y = \frac{1}{\exp'(x)} = \frac{1}{\exp x} = \frac{1}{y} . $$
:::

利用链式法则（@thm:chain-rule），对于一个可导的$f$，其满足$f > 0$，
$$ (\ln f)' = \frac{f'}{f} . $$ {#eq:elem-log-diff}
例如 $(\ln(1 + x^2))' = 2x/(1 + x^2)$。商 $f'/f$是 $f$的*相对*变化率。对于 $f = \exp$，它处处等于1：指数函数在每个$x$单位内都以自身相同的分数增长。

## 以面积定义的对数

第11章遇到了函数$L(x) = \int_1^x dt/t$关于$x > 0$的表达式，并发现它具有对数的性质。现在我们证明它是我们的$\ln$。

::: proposition prop:elem-log-integral (以积分定义的对数)
对于每一个 $x > 0$，
$$ \ln x = \int_1^x \frac{dt}{t} . $$ {#eq:elem-log-integral}
:::

::: proof
函数$1/t$在$(0, \infty)$上连续。由@thm:ftc-first知，$L(x) = \int_1^x dt/t$可导，且$L'(x) = 1/x$。由@thm:elem-log-derivative知，$\ln' x = 1/x$也可导。因此$(L - \ln)' = 0$在$(0, \infty)$上成立，再由@prop:zero-derivative-constant知$L - \ln$是常数。在$x = 1$处两者都为0，所以这个常数为0。
:::

所以$\ln 2$是双曲线$y = 1/t$在$t = 1$与$t = 2$之间的面积，如@fig:elem-log-area所示。规则$\ln 3 = \ln 2 + \ln \tfrac32$指出，从1到3的面积等于从1到2的面积加上从2到3的面积。从2到3的面积等于从1到$\tfrac32$的面积，这是关于双曲线的一个事实：代换$t = 2s$（@thm:substitution）可将前者转化为后者。

::: figure fig:elem-log-area {fig=n1-log-area width=0.8}
$y = 1/t$从$t = 1$到$t = 2$下的面积是$\ln 2 = 0.693147$（深色），从$t = 2$到$t = 3$下的面积是$\ln \tfrac32 = 0.405465$（浅色）。两块合起来是$\ln 3 = 1.098612$。
:::

::: remark rem:elem-two-routes (两条通往同一函数的路径)
许多书走相反的路线：先用@eq:elem-log-integral定义$\ln x$，从积分推出它的法则，再把$\exp$定义为$\ln$的反函数。由@prop:elem-log-integral，两条路线得到的是同样的两个函数；@exr:elem-log-integral-route请你走第二条路线。级数路线不需要积分，同样的方法也能得到第5节的$\sin$和$\cos$。积分路线不需要级数，但导出正弦函数没有这么直接。
:::

对数函数无限增长，但增长很慢。由$\ln(2^n) = n \ln 2$知，它要到$x = e^{100} \approx 2.7 \times 10^{43}$才达到100。@fig:elem-log-area也说明了它为什么无界：由代换$t = 2^k s$，对每个$k$，$1/t$从$2^{k}$到$2^{k+1}$下的面积都是$\ln 2$，把这些部分不断相加就无界。

::: check chk:elem-log
1. 化简 $\ln(e^3 \sqrt e)$ 和 $\exp(2 \ln 3)$。
2. 求 $\ln(\ln x)$ 对 $x > 1$ 的导数。
3. 解$e^{2x} - 3 e^x + 2 = 0$。（令$u = e^x$。）
:::
