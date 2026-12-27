---
title: 一个具有最大值的双线性型
---

第11章需要对满足条件$mn \le u$的乘积$mn$求和，并对每个特征取最坏的$u$。我们证明这个条件只多付出一个对数因子。

## 没有这个条件

设$a_1, \dots, a_M$和$b_1, \dots, b_N$为复数，令$A^2 = \sum_m |a_m|^2$，$B^2 = \sum_n |b_n|^2$，其中$A, B \ge 0$。由于$\chi(mn) = \chi(m) \chi(n)$，对所有配对求和就化为乘积。由柯西-施瓦茨不等式，并两次使用@thm:anls-multiplicative，
$$ \sum_{q \le Q} \frac q{\varphi(q)} {\sum_{\chi \bmod q}}^{\!\!*} \, \Big| \sum_{m \le M} \sum_{n \le N} a_m b_n \chi(mn) \Big| \le \sqrt{M + Q^2} \, \sqrt{N + Q^2} \, A B . $$ {#eq:anls-product}
当$M$和$N$接近$Q^2$时，这个量约为$Q^2 A B$。平凡的界约为$Q^2 \sqrt{MN} \, A B$。所以两个变量各节省一个平方根。

## 分离变量

把条件$mn \le u$写成乘积的积分时用的是狄利克雷积分（@prop:res-dirichlet-integral）。

::: lemma lem:anls-separation
设$T > 0$，$\beta > 0$，并设$\alpha \ne \pm\beta$为实数。若$|\alpha| < \beta$，令$\kappa = 1$；若$|\alpha| > \beta$，令$\kappa = 0$。则
$$ \Big| \frac1\pi \int_{-T}^T e^{i\alpha t} \, \frac{\sin \beta t}t \, dt - \kappa \Big| \le \frac2{T \, \big| |\alpha| - \beta \big|} . $$
:::

::: proof
只有$e^{i\alpha t}$的偶部$\cos \alpha t$会被计入，所以可以取$\alpha \ge 0$。代入$2 \cos \alpha t \, \sin \beta t = \sin (\beta + \alpha)t + \sin (\beta - \alpha)t$后，第一项是
$$ \frac1\pi \int_0^T \frac{\sin (\beta + \alpha)t}t \, dt + \frac1\pi \int_0^T \frac{\sin (\beta - \alpha)t}t \, dt . $$
对于$c > 0$，我们有$\int_0^T \frac{\sin ct}t \, dt = \frac\pi2 - \int_{cT}^\infty \frac{\sin t}t \, dt$。一次分部积分可将最后一个积分控制在$\frac2{cT}$以内。对于$c < 0$，符号发生改变。因此这两项是$\frac12$和$\pm\frac12$，总误差至多为$\frac1\pi \cdot \frac4{T|\beta - \alpha|}$，且$\frac4\pi < 2$。
:::

我们将它用于$\alpha = \log mn$和$\beta = \log u$。那么$e^{i\alpha t} = m^{it} n^{it}$是一个乘积，且$|m^{it}| = |n^{it}| = 1$。因此系数会发生变化，但它们的绝对值不变。

::: theorem thm:anls-bilinear (带最大值约束的双线性大筛法)
存在一个绝对常数$C$，对所有整数$M, N, Q \ge 1$以及所有复数$a_m$和$b_n$
$$ \sum_{q \le Q} \frac q{\varphi(q)} {\sum_{\chi \bmod q}}^{\!\!*} \, \max_u \Big| \sum_{\substack{m \le M, \, n \le N \\ mn \le u}} a_m b_n \chi(mn) \Big| \le C \sqrt{M + Q^2} \, \sqrt{N + Q^2} \, A B \log(2MN) . $$ {#eq:anls-bilinear}
最大值是对所有实数$u$取的，并且在关于特征的和式内部。
:::

::: proof
*$u$的取值。* 当$u < 1$时，内层和为0。只有当$u$越过不超过$MN$的整数时，内层和才会变化。然后取$u = k + \frac12$，其中整数$1 \le k \le MN$。于是，对每个满足$1 \le j \le MN$的整数$j$，都有$j \ne u$，并且
$$ \Big| \log \frac ju \Big| \ge \log \frac{k + 1}{k + \frac12} \ge \frac{1/2}{k + 1} \ge \frac1{4MN} , $$
因为 $\log \frac{k + 1/2}k$，$j = k$ 的值大于 $\log \frac{k + 1}{k + 1/2}$。

*积分。* 设 $T = (MN)^{3/2}$，对一个特征 $\chi$令
$$ F(t) = \sum_{m \le M} a_m m^{it} \chi(m) , \qquad G(t) = \sum_{n \le N} b_n n^{it} \chi(n) . $$
由@lem:anls-separation，取$\alpha = \log mn \ge 0$和$\beta = \log u > 0$，再乘以$a_m b_n \chi(mn)$并求和，
$$ \sum_{mn \le u} a_m b_n \chi(mn) = \frac1\pi \int_{-T}^T F(t) \, G(t) \, \frac{\sin(t \log u)}t \, dt + E , $$
$$ |E| \le \sum_{m, n} |a_m b_n| \, \frac{8MN}T \le \sqrt M A \cdot \sqrt N B \cdot \frac{8MN}T = 8AB . $$

*最大值消失。* 令$\ell = \log(2MN)$。由于$1 < u \le 2MN$，对所有这样的$u$都有$\big| \frac{\sin(t \log u)}t \big| \le \min\big(\ell, \frac1{|t|}\big)$。因此，对每个特征，对$u$的最大值至多为
$$ \frac1\pi \int_{-T}^T |F(t) \, G(t)| \min\Big(\ell, \frac1{|t|}\Big) \, dt + 8AB . $$
@eq:anls-bilinear的左边是这些项的有限和，因此可以将求和移到积分号内。对每个$t$，由@eq:anls-product，取系数$a_m m^{it}$和$b_n n^{it}$，可知$\frac q{\varphi(q)} |F(t) G(t)|$的和至多为$\sqrt{M + Q^2} \sqrt{N + Q^2} \, AB$。该最小值的积分至多为
$$ 2 \int_0^1 \ell \, dt + 2 \int_1^T \frac{dt}t = 2\ell + 3 \log(MN) \le 5\ell . $$
模$q$的本原特征至多有$\varphi(q)$个，因此$8AB$这些项之和至多为$8AB \sum_{q \le Q} q \le 8Q^2 AB$。这个和至多为$8 \sqrt{M + Q^2} \sqrt{N + Q^2} \, AB$，而$8 \le 12\ell$。综合以上，我们可以取$C = \frac5\pi + 12 < 14$。
:::

对数来自对$\frac1{|t|}$的积分。作为检验，取随机符号$a_m$和$b_n$，并取$M = 30$、$N = 50$和$Q = 10$。@eq:anls-product中的和是392.9，加入最大值后是610.2。@eq:anls-product的右边是$\sqrt{130 \cdot 150 \cdot 30 \cdot 50} = 5408.3$。

::: check chk:anls-bilinear
1. 对$u$的最大值可以移到对$\chi$的求和之外。这两个命题中，哪一个更强？
2. 令$N = 1$。当@thm:anls-bilinear成立时，对和 $\sum_{m \le u} a_m \chi(m)$ 能得出什么？
:::
