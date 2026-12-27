---
title: 勒让德方程
---

方程
$$ (1 - t^2) y'' - 2t y' + \lambda y = 0 $$ {#eq:frob-legendre}
带实参数$\lambda$的方程称为**勒让德方程**。它来自球坐标系下的拉普拉斯方程，其中$t = \cos \theta$是到轴的夹角的余弦，N9 中对此作了推导。本节在常点$0$（@def:frob-ordinary-point）处用级数方法求解它。

## 递推关系

以$y = \sum_k a_k t^k$为依据，@eq:frob-legendre的四项在$t^k$处贡献系数$(k + 2)(k + 1) a_{k+2}$、$-k(k - 1) a_k$、$-2k a_k$和$\lambda a_k$。所以
$$ a_{k+2} = \frac{k(k + 1) - \lambda}{(k + 2)(k + 1)} \, a_k . $$ {#eq:frob-legendre-recurrence}
递推关系只把$a_k$与$a_{k+2}$联系起来。取$a_0 = 1$、$a_1 = 0$得到偶解，取$a_0 = 0$、$a_1 = 1$得到奇解。系数$p = -2t/(1 - t^2)$和$q = \lambda/(1 - t^2)$的级数半径都是$1$，所以由@thm:frob-analytic知两个级数在$|t| < 1$时都收敛。

写$\lambda = n(n + 1)$。每个实数$\lambda \ge -\frac14$都可写成这种形式，其中$n \ge -\frac12$是实数，这时@eq:frob-legendre-recurrence的分子可因式分解为
$$ k(k + 1) - n(n + 1) = (k - n)(k + n + 1) . $$
若$n$是非负整数，则$a_{n+2} = 0$，且以后同奇偶性的系数都为零。两个级数中有一个是$n$次多项式。若$\lambda$不能写成这种形式，则没有系数为零，比值$a_{k+2}/a_k$趋于$1$，两个级数的半径都恰好为$1$。

::: example ex:frob-legendre-zero (情形 $n = 0$)
当$\lambda = 0$时，偶级数是常数$1$。奇级数满足$a_{k+2} = \frac{k}{k + 2} a_k$，所以$a_{2m+1} = \frac{1}{2m + 1}$，
$$ y(t) = t + \frac{t^3}{3} + \frac{t^5}{5} + \cdots = \frac12 \ln \frac{1 + t}{1 - t} . $$
这个第二个解在$(-1, 1)$的两端都趋于无穷大。它是$Q_0$，是@ex:lvar-legendre-q的函数$Q_1$的伴随函数。
:::

一般来说，如果级数不终止，其系数在大$k$时近似于某个常数乘以$1/k$，解在$1$或$-1$处出现对数奇点。此处不证明这一点。在应用中，$t = \cos \theta$遍历整个$[-1, 1]$，只有多项式解在那里保持有界。第八章将重新讨论这个问题，作为特征值问题：值$\lambda = n(n + 1)$即为特征值。

## 勒让德多项式

多项式解在$t = 1$处不为零。要看出这一点，用莱布尼茨法则对@eq:frob-legendre求$m$阶导数。得到
$$ (1 - t^2) y^{(m+2)} - 2(m + 1) t \, y^{(m+1)} + (n - m)(n + m + 1) \, y^{(m)} = 0 , $$
在$t = 1$处第一项为零。因此对每个$m$，$y^{(m+1)}(1)$是$y^{(m)}(1)$的倍数。若$y(1) = 0$，则所有导数在$1$处都为零，而具有这一性质的多项式只能是$0$。因此可以用$1$处的值来定这个因式。

::: definition def:frob-legendre-poly (勒让德多项式)
当$n = 0, 1, 2, \dots$时，**勒让德多项式**$P_n$是方程@eq:frob-legendre在$\lambda = n(n + 1)$和$P_n(1) = 1$条件下的多项式解。
:::

::: lean def:frob-legendre-poly
:::

前六个是
$$ \begin{aligned} P_0 &= 1 , & P_1 &= t , & P_2 &= \tfrac12 (3t^2 - 1) , \\ P_3 &= \tfrac12 (5t^3 - 3t) , & P_4 &= \tfrac18 (35 t^4 - 30 t^2 + 3) , & P_5 &= \tfrac18 (63 t^5 - 70 t^3 + 15 t) . \end{aligned} $$
$P_n$与$n$奇偶性相同，次数为$n$，且在$[-1, 1]$上满足$|P_n| \le 1$。@fig:frob-legendre画出了它们。

::: figure fig:frob-legendre {fig=n4-frob-legendre width=0.9}
勒让德多项式$P_0$到$P_5$定义在$[-1, 1]$上。它们都在$t = 1$处取$1$，在$t = -1$处取$(-1)^n$。$P_n$在$(-1, 1)$内有$n$个单零点，且$P_n$与$P_{n+1}$的零点交替出现。
:::

系数都是有理数，程序可以精确算出它们。`series`包中的函数`Legendre`按@eq:frob-legendre-recurrence做有理数运算，从$a_0 = 1$或$a_1 = 1$开始，最后除以系数之和，即$1$处的值：

```go file=examples/N4/series/series.go region=legendre
a[n%2].SetInt64(1)
for k := n % 2; k+2 <= n; k += 2 {
    r := big.NewRat(int64((k-n)*(k+n+1)), int64((k+2)*(k+1)))
    a[k+2].Mul(a[k], r)
}
sum := new(big.Rat)
for _, c := range a {
    sum.Add(sum, c)
}
for _, c := range a {
    c.Quo(c, sum)
}
```

它的测试检查了$P_5$以及$P_4(0) = \frac38$。

## 罗德里格公式

::: proposition prop:frob-rodrigues (罗德里格公式)
对于$n \ge 0$，
$$ P_n(t) = \frac{1}{2^n \, n!} \, \frac{d^n}{dt^n} (t^2 - 1)^n . $$ {#eq:frob-rodrigues}
:::

::: proof
设 $u = (t^2 - 1)^n$。则 $u' = 2n t (t^2 - 1)^{n-1}$，所以
$$ (t^2 - 1) \, u' = 2n t \, u . $$
用莱布尼茨法则对两边求$n + 1$阶导数。因为$(t^2 - 1)''' = 0$且$t'' = 0$，左边只剩前三项，右边只剩前两项：
$$ (t^2 - 1) u^{(n+2)} + 2(n + 1) t \, u^{(n+1)} + n(n + 1) u^{(n)} = 2n t \, u^{(n+1)} + 2n(n + 1) u^{(n)} . $$
当$v = u^{(n)}$时，它就是$(t^2 - 1) v'' + 2t v' - n(n + 1) v = 0$，即@eq:frob-legendre取$\lambda = n(n + 1)$并乘以$-1$。所以$v$是次数为$n$的多项式解。多项式解空间是$1$维的，因为@eq:frob-legendre-recurrence的两个级数中有一个不终止，所以$v$是$P_n$的倍数。为求出这个因子，写$u = (t - 1)^n (t + 1)^n$。用莱布尼茨法则求$n$阶导数时，除一项外每一项都含因子$t - 1$。剩下的一项为$n! \, (t + 1)^n$，所以$v(1) = 2^n n!$。
:::

## 正交性

$(1 - t^2) y'' - 2t y'$项是导数$\big( (1 - t^2) y' \big)'$，因此勒让德方程可以写成
$$ \big( (1 - t^2) P_n' \big)' + n(n + 1) P_n = 0 . $$ {#eq:frob-legendre-selfadjoint}

::: theorem thm:frob-legendre-orthogonal (勒让德多项式的正交性)
当$m \ne n$时，
$$ \int_{-1}^{1} P_m(t) P_n(t) \, dt = 0 . $$
:::

::: proof
将@eq:frob-legendre-selfadjoint乘以$P_m$，把$P_m$的同一方程乘以$P_n$，然后相减：
$$ \big( (1 - t^2) P_n' \big)' P_m - \big( (1 - t^2) P_m' \big)' P_n = \big( m(m + 1) - n(n + 1) \big) P_m P_n . $$
由乘积法则，左边是$(1 - t^2)(P_n' P_m - P_m' P_n)$的导数。在$[-1, 1]$上积分。因子$1 - t^2$在两端为零，所以左边积分为$0$。因为对$m \ne n \ge 0$有$m(m + 1) \ne n(n + 1)$，故$P_m P_n$的积分为$0$。
:::

::: lean thm:frob-legendre-orthogonal
:::

用罗德里格公式和分部积分可得范数，
$$ \int_{-1}^{1} P_n(t)^2 \, dt = \frac{2}{2n + 1} , $$ {#eq:frob-legendre-norm}
公式见@exr:frob-legendre-norm。用 A2 的语言说，$P_n$是关于内积$\langle f, g \rangle = \int_{-1}^1 f g \, dt$的多项式空间的正交基。$N$次多项式$f$可写成$\sum_{n \le N} c_n P_n$，其中$c_n = \frac{2n + 1}{2} \int_{-1}^1 f P_n \, dt$。

::: check chk:frob-legendre
1. 使用@eq:frob-legendre-recurrence由$a_1 = 1$求出$P_3$，并将其归一化。
2. 直接检验 $\int_{-1}^1 P_1 P_3 \, dt = 0$。
3. 将$t^2$表示为$P_0$与$P_2$的组合。
:::
