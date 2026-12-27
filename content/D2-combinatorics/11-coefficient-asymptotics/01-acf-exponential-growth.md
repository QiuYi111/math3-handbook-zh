---
title: 指数增长
---

D1 用大 O 记号比较了数列（@def:big-o）。本章的要求更高：给出公式$b_n$，其中$a_n / b_n \to 1$。这时我们写$a_n \sim b_n$，并称$a_n$与$b_n$渐近。例如，斐波那契数满足$F_n \sim \varphi^n / \sqrt5$，其中$\varphi = (1 + \sqrt5)/2$；卡塔兰数满足$C_n \sim 4^n / (\sqrt\pi \, n^{3/2})$。本章大多数公式都是下面的形式：
$$ a_n \sim C \, K^n n^{\beta} , $$ {#eq:acf-shape}
共三部分，大小各异。指数因子$K^n$最大，因子$n^\beta$增长较慢，常数因子$C$排在最后。本节要求出$K$。

## 增长率

::: definition def:acf-growth-rate (指数增长速率) {lean="none: this library has it only for real sequences and a finite growth rate"}
实数或复数序列$(a_n)$的**指数增长率**为$K \ge 0$，是指对每个$\varepsilon > 0$：

1. 当$n$充分大时，有$\lvert a_n \rvert \le (K + \varepsilon)^n$，并且
2. 对无穷多个$n$，有$\lvert a_n \rvert \ge (K - \varepsilon)^n$。

如果这些数的绝对值$\lvert a_n \rvert^{1/n}$无界，增长率就是$\infty$。
:::

每个序列恰好有一个增长率：它是$\lvert a_n \rvert^{1/n}$的子序列极限中最大的一个，也就是 N1 中的上极限。当$\lvert a_n \rvert^{1/n}$有极限时，增长率就是这个极限。凡是使增长率变化小于任意$(1 + \varepsilon)^n$的因子都可以忽略：$n^3 2^n$和$2^n / n$的增长率都是 2，因为$n^{3/n} \to 1$。所以增长率只看$K$，即@eq:acf-shape，别的都看不见。

::: example ex:acf-catalan-growth (卡塔兰数)
在$2n + 1$个数$\binom{2n}{k}$中，$\binom{2n}{n}$最大，而这些数的和为$4^n$。所以$4^n / (2n + 1) \le \binom{2n}{n} \le 4^n$。再由$C_n = \binom{2n}{n} / (n + 1)$，
$$ \frac{4^n}{(n + 1)(2n + 1)} \le C_n \le 4^n , $$
两边取$n$次根后都趋于 4。所以卡塔兰数的增长率是 4。阶乘的增长率是$\infty$，因为$n! \ge (n/2)^{n/2}$。贝尔数也比任何$K^n$增长得快；而数$B_n / n!$的增长率是 0，这一点由@sec:acf-saddle-bound给出。统计带标号的对象时，自然要研究指数生成函数。
:::

## 比例

商$a_{n+1} / a_n$容易计算，常用来求出增长率。

::: lemma lem:acf-ratio (增长率的比值判别法)
设$a_n > 0$，并设$a_{n+1} / a_n \to K$。那么$a_n^{1/n} \to K$。
:::

::: proof
设$\varepsilon > 0$，取$N$，使得当$m \ge N$时，有$K - \varepsilon \le a_{m+1}/a_m \le K + \varepsilon$。对$m = N, \dots, n - 1$把这些不等式相乘：
$$ a_N (K - \varepsilon)^{n - N} \le a_n \le a_N (K + \varepsilon)^{n - N} . $$
两边取$n$次根。因为对每个常数$c > 0$都有$c^{1/n} \to 1$，所以两边的$n$次根分别趋于$K - \varepsilon$和$K + \varepsilon$。因此当$n$充分大时，$K - 2\varepsilon \le a_n^{1/n} \le K + 2\varepsilon$。
:::

::: lean lem:acf-ratio
:::

反过来不成立。数列定义为：当$n$为偶数时$a_n = 2^n$，当$n$为奇数时$a_n = 2^{n+1}$。它有$a_n^{1/n} \to 2$，但相邻两项的比值交替为 4 和 1。@fig:acf-ratio给出了本书三个数列的比值。斐波那契数的比值很快趋于$\varphi$。卡塔兰数的比值为$C_{n+1}/C_n = 2(2n + 1)/(n + 2) = 4 - 6/(n + 2)$，只以$1/n$的速度趋于 4。

::: figure fig:acf-ratio {fig=d2-acf-ratio width=0.9}
卡塔兰数、莫茨金数和斐波那契数的比值$a_{n+1}/a_n$，画到$n$不超过 40，彩色虚线标出它们的增长率 4、3 和$\varphi \approx 1.618$。当$n = 8$时起，斐波那契数的比值与$\varphi$一致到三位小数。另外两个比值从下方逼近极限，速度像$1/n$。
:::

这种缓慢逼近是有原因的。如果$a_n \sim C K^n n^\beta$，并且相邻比值能按$1/n$展开，那么
$$ \frac{a_{n+1}}{a_n} = K \Bigl( 1 + \frac{1}{n} \Bigr)^{\beta} \bigl( 1 + o(1/n) \bigr) = K \Bigl( 1 + \frac{\beta}{n} + o(1/n) \Bigr) . $$
对卡塔兰数，$4 - 6/(n + 2) = 4 (1 - \frac{3}{2n} + \dots)$，所以比值预测出$\beta = -3/2$。斐波那契数的比值以几何速度趋于$\varphi$，预测的$\beta$是 0。比值可以用来快速猜测@eq:acf-shape，本章其余部分则从生成函数出发证明这些猜测。

## 有理生成函数

第六章发现，从分母根中绝对值最小的根出发，可以得到具有有理生成函数的序列的增长情况（@eq:tfm-dominant）。下一个命题是这一规则关于增长速率的一般形式。

::: proposition prop:acf-rational-growth (有理函数的增长率) {lean="none: needs partial fractions over `ℂ`"}
设$A(x) = P(x)/Q(x)$，其中多项式$P$和$Q$没有公共根，$Q(0) \ne 0$，且$Q$有根。设$\rho$是$Q$的复根中绝对值最小的那个。那么$A$的系数$a_n$的指数增长率为$1/\rho$。
:::

::: proof
由部分分式（@rem:gf-partial-fractions），当$n$超过$\deg P$时，
$$ a_n = \sum_{i} q_i(n) \, \lambda_i^n , $$
其中$1/\lambda_i$是$Q$的不同根，$q_i$是一个多项式，其次数比该根的重数少 1。没有哪个$q_i$是 0，因为$P$和$Q$没有公共根。这个和式直接给出@def:acf-growth-rate的上界：$\lvert a_n \rvert \le c \, n^{d} \rho^{-n}$，其中$c$和$d$为常数。

证明下界：设$d$是满足$\lvert \lambda_i \rvert = 1/\rho$的各个$q_i$中次数最大者，再设$c_i$是这些$q_i$中$n^d$的系数。其中有些为 0，但至少有一个不为 0。写成$\lambda_i = \omega_i / \rho$，其中$\lvert \omega_i \rvert = 1$。于是
$$ \frac{a_n \rho^n}{n^d} = S(n) + o(1), \qquad S(n) = \sum_i c_i \, \omega_i^n . $$
$\lvert S(n) \rvert^2$除以$n = 0, \dots, N - 1$的平均值是
$$ \sum_i \lvert c_i \rvert^2 + \sum_{i \ne j} c_i \bar c_j \, \frac1N \sum_{n=0}^{N-1} (\omega_i / \omega_j)^n . $$
每个内层和都是公比$\omega_i/\omega_j \ne 1$的几何级数，项都在单位圆上，所以有界，第二部分趋于 0。因此平均值趋于$\sum \lvert c_i \rvert^2 > 0$，于是存在$\delta > 0$，使得对无穷多个$n$有$\lvert S(n) \rvert \ge \delta$。对这些$n$，当它充分大时，有$\lvert a_n \rvert \ge \tfrac{\delta}{2} n^d \rho^{-n}$，它至少是$(1/\rho - \varepsilon)^n$。
:::

$Q$的根一定是复数。函数$1/(1 + x^2)$在整个实轴上都有定义且光滑，但它的系数是$1, 0, -1, 0, 1, \dots$，增长率为 1。原因在于$1 + x^2$有一对根$\pm i$。这是本章的第一条原理：生成函数在复平面上失去定义的点，即它的奇点，决定增长率，其中离原点最近的那些点起作用。下一节（N1 的链接节）对所有幂级数严格说明这一点，而@sec:acf-poles为有理函数补上了因子$n^\beta$。

::: check chk:acf-exponential-growth
1. 求$n^2 3^n$的增长率、求$\binom{3n}{n}$的增长率，并求下面数列的增长率：偶数$n$时为$5^n$，奇数$n$时为 0。
2. 一个正数列的比值满足$a_{n+1}/a_n = 3 - 15/(2n) + O(1/n^2)$。它们提示@eq:acf-shape中的$K$和$\beta$应取多少？
3. 求$1/(1 - x - 2x^2)$与$1/(4 + x^2)$的系数的增长率。
:::
