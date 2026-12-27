---
title: 最坏情况、平均情况与分析工具
---

在包含 10 个不同数字的列表中查找$x$，依次将它和每个数字比较。如果$x$是第一个数字，比较一次就能找到它。如果它是最后一个数字，或者不在列表中，则需要比较十次。如果$x$在列表中的某个随机位置，每个位置的概率都是$1/10$，平均比较次数为$(1 + 2 + \dots + 10)/10 = 5.5$。同一个算法有多种成本，本节为它们命名。接着介绍计算这些成本的工具：用积分估计的和、$n!$的大小，以及通过猜测来求解的递推式。

## 最坏情况与平均情况

::: definition def:amz-worst-case (最坏情况成本)
设$c(I)$为算法在输入$I$上的步骤数。其**最坏情况代价**是函数
$$ T(n) = \max \{\, c(I) : I \text{ an input of size } n \,\} . $$
:::

::: lean def:amz-worst-case
:::

这是算法 D1 的运行时间。它是一个保证：规模为$n$的任何输入，成本都不超过$T(n)$。书中不加说明地说“成本”时，指的是最坏情况成本。

::: definition def:amz-average-case (平均情况成本)
对每个$n$，在规模为$n$的输入上固定一个概率分布，并令$I_n$是服从该分布的随机输入。算法的**平均情况成本**是这个期望值：
$$ A(n) = \mathbb{E}[c(I_n)] = \sum_{I} \Pr[I_n = I] \, c(I) . $$
:::

::: lean def:amz-average-case
:::

平均情况下的成本不超过最坏情况下的成本，因为平均值不会超过最大值。它取决于分布情况，且该分布必须符合算法的实际使用。

::: example ex:amz-search-average (平均情况下的线性搜索)
设$x$是列表中$n$个数字之一，它所在的位置$K$在$\{1, \dots, n\}$上均匀分布。线性搜索需要比较$K$次，所以其平均情况成本为$\mathbb{E}[K] = (1 + 2 + \dots + n)/n = (n+1)/2$。它的最坏情况成本为$n$。两者都是$\Theta(n)$。如果$x$位于位置 1 的概率为$1/2$，而在其余位置上均匀分布，则平均值为$1/2 + (n+2)/4$，虽然更小，但仍为$\Theta(n)$。
:::

## 小 o 和小 omega

D1 说：当$f(n)/g(n) \to 0$时，$g$比$f$增长得快。我们记作$f(n) = o(g(n))$，并记作$f(n) = \omega(g(n))$当$g(n) = o(f(n))$时。由@prop:growth-hierarchy可得$n = o(n \log n)$、$\log n = o(\sqrt{n})$和$n^2 = \omega(n \log n)$。如果$f(n) = o(g(n))$，那么$f(n) = O(g(n))$，但$f(n)$不是$\Omega(g(n))$。小 o 比较增长速度，大 O 则用常数给出上界。

## 和与积分

代价往往是许多项之和，例如一个循环的代价为$\sum_{k=1}^{n} \log_2 k$，其中第$k$次循环的代价是$\log_2 k$。积分可以从上下两边界定这样的和。

::: proposition prop:amz-sum-integral (和与积分的界限)
设$a < b$为整数，且$f$在$[a, b]$上非减。则
$$ \sum_{k=a}^{b-1} f(k) \le \int_a^b f(x)\,dx \le \sum_{k=a+1}^{b} f(k) . $$
如果$f$在$[a, b]$上是非递增的，则两个不等式方向相反。
:::

::: proof
对于$k \le x \le k + 1$，我们有$f(k) \le f(x) \le f(k+1)$。在$[k, k+1]$上积分得$f(k) \le \int_k^{k+1} f(x)\,dx \le f(k+1)$。把$k = a, \dots, b - 1$的这些不等式加起来。对于非增的$f$，所有不等式的方向都反过来。
:::

::: lean prop:amz-sum-integral
:::

取$f(x) = 1/x$，在$[1, n+1]$和$[1, n]$上分别积分，就得到调和数$H_n = 1 + 1/2 + \dots + 1/n$的界$\ln(n+1) \le H_n \le 1 + \ln n$，如@prop:harmonic-log所示。@fig:amz-sum-integral展示了$f(x) = \log_2 x$的情形。由于$\ln x$的原函数是$x \ln x - x$，函数$\log_2 x$的原函数是$x \log_2 x - x \log_2 e$。

::: figure fig:amz-sum-integral {fig=d12-amz-sum-integral width=0.8}
和 $\log_2 2 + \dots + \log_2 8 = \log_2 8!$作为七个矩形的面积。位于 $[k, k+1]$上的矩形高为 $\log_2 k$，因此它在 $\log_2 x$之下且在 $\log_2(x - 1)$之上。面积 15.30 介于 13.90 之间，即函数 $\log_2 x$从 1 到 8 的积分，和 16.99 之间，即其从 1 到 9 的积分。
:::

## n! 的大小

数字$n!$是$n$个项目的排列数，第二章表明，用比较排序需要$\log_2 n!$次比较。初步估计很简单。$n!$的$n$个因数都不超过$n$，所以$n! \le n^n$。满足$k \geq n/2$的因数$k$都至少为$n/2$，这样的因数至少有$n/2$个，所以$n! \geq (n/2)^{n/2}$。取对数得$\frac{n}{2} \log_2 \frac{n}{2} \le \log_2 n! \le n \log_2 n$，因此$\log_2 n! = \Theta(n \log n)$。积分还能给出第二项。

::: proposition prop:amz-log-factorial (n! 的对数)
对于$n \geq 2$，
$$ n \log_2 n - (n - 1) \log_2 e \;\le\; \log_2 n! \;\le\; n \log_2 n - n \log_2 e + \log_2 n + 2 \log_2 e . $$
所以 $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$。
:::

::: proof
我们有$\log_2 n! = \sum_{k=2}^{n} \log_2 k$，且$\log_2 x$是递增的。@prop:amz-sum-integral在$[1, n]$上给出下界
$$ \log_2 n! \geq \int_1^n \log_2 x\,dx = n \log_2 n - n \log_2 e + \log_2 e . $$
在$[1, n+1]$上得$\log_2 n! \le (n+1) \log_2 (n+1) - n \log_2 e$。又因为$\ln(1 + y) \le y$，有$\log_2(n+1) = \log_2 n + \log_2(1 + 1/n) \le \log_2 n + (\log_2 e)/n$。所以$(n+1) \log_2(n+1) \le n \log_2 n + \log_2 n + 2 \log_2 e$，这里用到了$(n+1)/n \le 2$。这样就得到了上界。
:::

::: lean prop:amz-log-factorial
:::

对于$n = 8$的界限是$13.90 \le 15.30 \le 18.34$，且在$[1, 9]$上的积分单独计算得16.99。

## 递推式：先猜想，再证明

D1 用主定理（@thm:master-theorem）解出了分治算法的递推式。当规模不是 2 的幂，或递推式是其他形式时，一个简单方法仍然有效：先猜出答案，再用强归纳法证明。

::: example ex:amz-guess (任意 n 的归并排序)
归并排序最多需要$T(n)$次比较，其中$T(1) = 0$和$T(n) = T(\lceil n/2 \rceil) + T(\lfloor n/2 \rfloor) + n - 1$对$n \geq 2$成立。较小的取值提示我们猜测$T(n) \le n \lceil \log_2 n \rceil$。它对$n = 1$成立。设$n \geq 2$和$k = \lceil \log_2 n \rceil$，则$n \le 2^k$和$\lceil n/2 \rceil \le 2^{k-1}$。因此对两半$m = \lceil n/2 \rceil$和$m = \lfloor n/2 \rfloor$都有$\lceil \log_2 m \rceil \le k - 1$，由归纳假设得
$$ T(n) \le \lceil n/2 \rceil (k - 1) + \lfloor n/2 \rfloor (k - 1) + n - 1 = nk - 1 < nk . $$
:::

::: pitfall pit:amz-guess-constant (常数不能增大)
下面是一个错误的证明，声称由$T(n) = 2T(\lfloor n/2 \rfloor) + n$可得$T(n) = O(n)$。"假设对$m < n$$T(m) \le cm$成立。那么$T(n) \le 2c \lfloor n/2 \rfloor + n \le (c + 1) n = O(n)$。"错误在于：所断言的$T(n) \le cn$用的是同一个$c$，而$(c+1)n$并不至多是$cn$。事实上$T(n) = \Theta(n \log n)$。归纳法只能证明一个确定的不等式，不能证明带有$O$的陈述。
:::

::: check chk:amz-analysis
1. 一个列表以概率$1/2$在统一位置持有$x$，否则不持有。线性搜索的平均情况成本是多少？
2. 用@prop:amz-sum-integral从两边界定$\sum_{k=1}^{n} \sqrt{k}$。
3. $2^n = o(3^n)$？$\log_2 n! = o(n \log n)$？
:::
