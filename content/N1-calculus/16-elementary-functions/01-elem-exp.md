---
title: 指数函数
---

在学校里，$e^x$是“数$e$自乘$x$次”。这在$x = 3$时成立，对$x = \tfrac23$中的根也成立，但对$x = \sqrt 2$却不成立。我们从另一端开始。我们通过一个对任意实数$x$都收敛的级数来定义一个函数，并从级数出发证明其运算规则。只有在此之后，才证明它与$e^x$在$e^x$已有意义的地方一致。

::: definition def:exp (指数函数)
**指数函数** $\exp : \mathbb{R} \to \mathbb{R}$是
$$ \exp x = \sum_{n=0}^\infty \frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \frac{x^4}{24} + \cdots . $$ {#eq:elem-exp-series}
:::

该级数对每一个$x$都绝对收敛。对于$x = 0$，它是$1 + 0 + 0 + \cdots = 1$。对于$x \ne 0$，各项$a_n = |x|^n/n!$的比值为$a_{n+1}/a_n = |x|/(n + 1) \to 0$，所以$\sum a_n$由@thm:ratio-test收敛。因此$\exp$在整个$\mathbb{R}$上有定义，且$\exp 0 = 1$。

部分和$P_n(x) = \sum_{k=0}^n x^k/k!$是多项式。@fig:elem-exp-partial-sums展示了它们如何趋近于$\exp$。在接近0的地方，几个项就足够了。远离0时需要很多项，因为项$|x|^k/k!$先增大，只有当$k > |x|$时才开始减小。

::: figure fig:elem-exp-partial-sums {fig=n1-exp-partial-sums width=1}
指数级数的前几项和$P_1, P_2, P_3$与$P_6$（黑色）及$\exp$（彩色）在$[-4, 3]$上。在0附近，它们都与$\exp$一致。$P_6$在窗口大部分区域接近$\exp$，但在$x = -4$处却为$2.16$，而$\exp(-4) = 0.018$。
:::

## 加法法则

$\exp$的主要性质能将和转化为积。第4章在@ex:ser-cauchy-exp中完成了这项工作，使用了柯西乘积。

::: theorem thm:exp-add (加法法则)
对所有实数$x$和$y$，
$$ \exp(x + y) = \exp x \cdot \exp y . $$ {#eq:elem-exp-add}
:::

::: proof
两个级数都绝对收敛，因此由@thm:cauchy-product可知，它们的乘积等于柯西乘积$\sum c_n$之和，其中
$$ c_n = \sum_{k=0}^n \frac{x^k}{k!} \cdot \frac{y^{n-k}}{(n-k)!} = \frac{1}{n!} \sum_{k=0}^n \binom{n}{k} x^k y^{n-k} = \frac{(x + y)^n}{n!} , $$
由二项式定理可知，这些$c_n$的和为$\exp(x + y)$。
:::

::: lean thm:exp-add
:::

许多结论都可由@eq:elem-exp-add推出，不需要其他东西。

::: proposition prop:elem-exp-positive (正负与顺序)
1. $\exp x \cdot \exp(-x) = 1$，所以 $\exp x \ne 0$ 和 $\exp(-x) = 1/\exp x$。
2. 对所有$x$，$\exp x > 0$；对所有$x$，$\exp x \ge 1 + x$。
3. $\exp$在$\mathbb{R}$上严格递增。
4. 对所有整数$n$，$\exp(n x) = (\exp x)^n$。
:::

::: proof
1. 由@thm:exp-add，$\exp x \cdot \exp(-x) = \exp 0 = 1$。
2. 对于$x \ge 0$，级数的所有项都至少为0，所以$\exp x \ge 1 + x \ge 1 > 0$。对于$x < 0$，$\exp x = 1/\exp(-x) > 0$。关于$x < 0$的不等式：若$x \le -1$，则$1 + x \le 0 < \exp x$。若$-1 < x < 0$，则$1 + x$之后的项为$x^2/2 + x^3/6 + \cdots$，这是一个绝对值递减的交错级数。由@thm:alternating-series-test可知，其和介于部分和$x^2/2$与$x^2/2 + x^3/6 = \tfrac{x^2}{6}(3 + x) > 0$之间，因此为正数。
3. 设 $h > 0$。则 $\exp h \ge 1 + h > 1$，所以 $\exp(x + h) = \exp x \cdot \exp h > \exp x$，因为 $\exp x > 0$。
4. 对于$n \ge 0$，这里对$n$作归纳，用到@thm:exp-add。对于$n < 0$，使用第1部分。
:::

## 1处的值是e

第三章将欧拉数定义为$e = \lim (1 + 1/n)^n$（@def:euler-number）。该级数得出相同的数值，且速度更快。

::: proposition prop:elem-exp-one (指数函数在 1 处的值为 e)
$$ \exp 1 = \sum_{k=0}^\infty \frac{1}{k!} = e . $$
:::

::: proof
设 $e_n = (1 + 1/n)^n$。二项式定理给出
$$ e_n = \sum_{k=0}^n \binom{n}{k} \frac{1}{n^k} = \sum_{k=0}^n \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} = \sum_{k=0}^n \frac{1}{k!} \Bigl(1 - \frac1n\Bigr) \cdots \Bigl(1 - \frac{k - 1}{n}\Bigr) . $$ {#eq:elem-en-binomial}
每个因子$1 - j/n$都在$[0, 1]$中，因此$e_n \le \sum_{k=0}^n 1/k! \le \exp 1$。取极限得$e \le \exp 1$。

另一方面，固定$m$。对$n \ge m$，从@eq:elem-en-binomial中去掉满足$k > m$的项；这些项都至少为0。所以
$$ e_n \ge \sum_{k=0}^m \frac{1}{k!} \Bigl(1 - \frac1n\Bigr) \cdots \Bigl(1 - \frac{k - 1}{n}\Bigr) . $$
右边是一个有限和，每个因子当$n \to \infty$时趋近于1。由@thm:limit-algebra，且由于极限保持非严格不等式，得$e \ge \sum_{k=0}^m 1/k!$。这对每一个$m$都成立，因此$e \ge \exp 1$。
:::

$\sum 1/k!$的部分和很快趋近$e$。求和到$k = 5$得$2.716667$，误差为$1.6 \times 10^{-3}$；求和到$k = 10$得$2.7182818011$，误差为$2.7 \times 10^{-8}$；求和到$k = 14$的误差为$8.2 \times 10^{-13}$。对比$e_{1000} = 2.71692$，它只有两位小数正确。

现在 $\exp$与学校所定义的 $e$的幂一致。根据 @prop:elem-exp-positive的第4部分，对每个整数 $n$都有 $\exp n = e^n$。对于一个有理数 $p/q$，当 $q \ge 1$成立时，第4部分给出 $(\exp(p/q))^q = \exp p = e^p$。因此 $\exp(p/q)$是一个正数，其 $q$次幂为 $e^p$。由 @thm:reals-nth-root可知，这样的数只有一个，即 $e^{p/q}$。所以
$$ \exp r = e^r \quad\text{for every rational } r . $$ {#eq:elem-exp-rational}
对于无理数$x$，$e^x$没有更早的含义，我们把$\exp x$作为它的定义。从现在起，$e^x$和$\exp x$是同一个函数的两个名称。第3节将这一概念推广到所有底数。

## 导数

::: theorem thm:exp-derivative (指数函数的导数)
$\exp$在$\mathbb{R}$上可导，且$\exp' = \exp$。
:::

::: proof
先看 0 处。对于$0 < |h| \le 1$，
$$ |\exp h - 1 - h| = \Bigl| \sum_{k=2}^\infty \frac{h^k}{k!} \Bigr| \le h^2 \sum_{k=2}^\infty \frac{|h|^{k-2}}{k!} \le h^2 \sum_{k=2}^\infty \frac{1}{k!} = h^2 (e - 2) < h^2 , $$ {#eq:elem-exp-near-zero}
由@prop:elem-exp-one和$e < 3$得@eq:cpl-e-bounds。除以$|h|$：$|(\exp h - 1)/h - 1| < |h|$，因此$(\exp h - 1)/h \to 1$为$h \to 0$。在任意$x$时，@thm:exp-add成立。
$$ \frac{\exp(x + h) - \exp x}{h} = \exp x \cdot \frac{\exp h - 1}{h} \to \exp x . $$
:::

同样的结果可由第15章的@thm:power-series-differentiable得出，该式对幂级数逐项求导：$\sum x^n/n!$的导数是$\sum n x^{n-1}/n! = \sum x^{n-1}/(n-1)!$，即同一个级数。上述直接证明展示了某一特例中的思路。由于可导函数是连续的，$\exp$是连续的。

::: proposition prop:elem-exp-image (指数函数 exp 的图像)
$\exp x \to \infty$等于$x \to \infty$，且$\exp x \to 0$等于$x \to -\infty$。$\exp$的像为$(0, \infty)$。
:::

::: proof
$\exp x \ge 1 + x$给出了第一个极限，$\exp x = 1/\exp(-x)$给出了第二个。图像是一个区间，由@cor:int-image-interval得出，它位于$(0, \infty)$之中，并包含任意接近0且很大的数值。因此它是$(0, \infty)$。
:::

::: check chk:elem-exp
1. 计算 $P_4(1)$ 和 $P_4(-1)$，并将它们与 $e = 2.71828$ 和 $1/e = 0.36788$ 比较。
2. 使用@thm:exp-add来证明$\exp(x - y) = \exp x / \exp y$。
3. 求$\exp(3x^2)$的导数，并说明使用了哪个法则。
:::
