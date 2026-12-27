---
title: 无复数的证明
---

命题$\psi(x) \sim x$中不含复数。五十年来，每个证明都使用了直线$\sigma = 1$附近的 ζ 函数。1949 年，Selberg 和 Erdős 发表了不依赖@selberg1949和@erdos1949的证明。他们从关于素数和两个素数乘积的公式出发。

## 平静的和

给每个素数$p$权重$\log^2 p$，给每对数$pq$的乘积权重$\log p \log q$，按因子的每个顺序计算。因此$6 = 2 \cdot 3 = 3 \cdot 2$的权重为$2 \log 2 \log 3$，$4 = 2 \cdot 2$的权重为$\log^2 2$。程序得到以下结果。

| $x$ | $\sum_{p \le x} \log^2 p$ | $\sum_{pq \le x} \log p \log q$ | 和 | $2x \log x$ | $\frac1x \cdot$ 差 |
| --- | --- | --- | --- | --- | --- |
| $10^2$ | 309.1 | 177.3 | 486.4 | 921.0 | $-4.3466$ |
| $10^4$ | 81 399.4 | 56 378.0 | 137 777.4 | 184 206.8 | $-4.6429$ |
| $10^6$ | 12 796 869.5 | 10 168 349.2 | 22 965 218.7 | 27 631 021.1 | $-4.6658$ |

最后一列保持有界。因此，该和为$2x \log x$，误差大小为$x$。@fig:anpt-selberg展示了两部分如何相加。

::: figure fig:anpt-selberg {fig=t3-anpt-selberg width=1}
左图：对于$n \le 60$，每个素数处的权重$\log^2 p$（实心柱）和每个两个素数乘积处的权重（带点的虚柱）。右图：截至$x$的权重之和除以$x$。粗曲线表示所有权重之和，细曲线属于素数，点曲线属于乘积。虚线为$2 \log x$。
:::

::: theorem thm:anpt-selberg (塞尔伯格对称公式)
对于 $x \ge 2$
$$ \sum_{p \le x} \log^2 p + \sum_{pq \le x} \log p \log q = 2x \log x + O(x) . $$ {#eq:anpt-selberg}
第二个求和遍历所有满足$pq \le x$的素数有序对$(p, q)$。满足$p = q$的数对只计一次。
:::

这是**塞尔伯格对称公式**。证明考察一个函数，其关于因数的和为$\log^2$：
$$ \Lambda_2(n) = \Lambda(n) \log n + \sum_{ab = n} \Lambda(a) \Lambda(b) , \qquad \sum_{d \mid n} \Lambda_2(d) = \log^2 n . $$ {#eq:anpt-lambda-two}
要得到第二个公式，将$\log n = \sum_{d \mid n} \Lambda(d)$乘以$\log n = \log d + \log \frac nd$。含$\log d$的部分是$\sum_{d \mid n} \Lambda(d) \log d$。另一部分中$\log \frac nd = \sum_{e \mid n/d} \Lambda(e)$，因此它是所有满足$de \mid n$的$d, e$上$\Lambda(d) \Lambda(e)$的求和。

所以由莫比乌斯反演得$\Lambda_2 = \mu * \log^2$。对$\mu(d)$的求和很难控制。但如果从$\log^2$中减去一个求和几乎相同的函数$h$，剩下的部分就非常小，平凡界$\lvert \mu(d) \rvert \le 1$就足够了。我们选择$h$，使$\mu * h$是一个简单函数。

::: proof
第一步：两个具有相同和的函数。对于$y \ge 1$，我们将$\sum_{n \le y} \log^2 n$与一个积分进行比较。函数$\log^2$是递增的，所以
$$ \sum_{n \le y} \log^2 n = y \log^2 y - 2y \log y + 2y + O(\log^2 2y) . $$ {#eq:anpt-log-squares}
现在令$h(n) = \tau(n) \log n - 2\gamma\, \tau(n) + 4\gamma^2$。由@thm:ands-divisor得$D(t) = \sum_{n \le t} \tau(n) = t \log t + (2\gamma - 1)\, t + O(\sqrt t)$。由分部求和得到
$$ \sum_{n \le y} \tau(n) \log n = D(y) \log y - \int_1^y \frac{D(t)}{t}\, dt = y \log^2 y + (2\gamma - 2)\, y \log y + (2 - 2\gamma)\, y + O(\sqrt y \log 2y) . $$
这里 $\int_1^y (\log t + 2\gamma - 1)\, dt = y \log y + (2\gamma - 2)\, y + O(1)$。我们减去 $2\gamma D(y)$，加上 $4\gamma^2 y$。$y \log y$的系数变为 $2\gamma - 2 - 2\gamma = -2$。$y$的系数变为 $2 - 2\gamma - 2\gamma(2\gamma - 1) + 4\gamma^2 = 2$。因此，$h$的和的主要项与 @eq:anpt-log-squares相同，且
$$ \Delta(y) = \sum_{n \le y} \big( \log^2 n - h(n) \big) = O(\sqrt y \log 2y) = O(y^{3/4}) \qquad (y \ge 1) . $$ {#eq:anpt-delta}

*第2步：莫比乌斯反演。* 我们有$\tau(n) \log n = 2 \sum_{d \mid n} \log d$，因为因数$d$和$\frac nd$两两配对。所以$h = \mathbf{1} * k$，其中$k(n) = 2 \log n - 2\gamma + 4\gamma^2 \varepsilon(n)$。于是$\Lambda_2 - k = \mu * (\log^2 - h)$，并且
$$ \Big\lvert \sum_{n \le x} (\Lambda_2(n) - k(n)) \Big\rvert = \Big\lvert \sum_{d \le x} \mu(d)\, \Delta\Big( \frac xd \Big) \Big\rvert \le C \sum_{d \le x} \Big( \frac xd \Big)^{3/4} \le 4C x , $$
因为$\sum_{d \le x} d^{-3/4} \le \int_0^x t^{-3/4}\, dt = 4 x^{1/4}$。由@eq:ands-log-factorial，对$x \ge 2$有$\sum_{n \le x} k(n) = 2x \log x + O(x)$。所以
$$ \sum_{n \le x} \Lambda(n) \log n + \sum_{ab \le x} \Lambda(a) \Lambda(b) = 2x \log x + O(x) . $$ {#eq:anpt-selberg-lambda}

*第3步：去掉素数幂。* 在第一个和式中，满足$j \ge 2$的项$n = p^j$至多贡献$(\psi(x) - \theta(x)) \log x \le 8 \sqrt x \log x = O(x)$，由@eq:anpt-psi-theta。在第二个和式中，去掉其中$a$或$b$是幂$p^j$$j \ge 2$的配对。由对$y \ge 1$成立的$\psi(y) \le 4y$，它们至多贡献
$$ 2 \sum_p \sum_{j \ge 2} \log p\; \psi\Big( \frac{x}{p^j} \Big) \le 8x \sum_p \sum_{j \ge 2} \frac{\log p}{p^j} = 8x \sum_p \frac{\log p}{p(p - 1)} = O(x) . $$
剩下的就是@eq:anpt-selberg。
:::

满足$p = q$的数对只贡献$O(\sqrt x \log x)$。但满足$p \ne q$的数对必须算两次，否则主项会改变。

::: remark rem:anpt-selberg-series
为什么这个公式简单而$\psi(x) \sim x$复杂？函数$\Lambda_2$的狄利克雷级数是$\frac{\zeta''(s)}{\zeta(s)}$。在$s = 1$处它有一个二阶极点，由此得到$2x \log x$。若$\zeta(s)$在直线$\sigma = 1$上有一个单零点，则只会产生一个单极点，因此会出现规模为$x$的项。该公式在其误差项中预留了这样的项空间，因此其证明无需知道不存在零点。
:::

## 证明如何结束

对于素数本身，该公式取如下形式。由分部求和得$\sum_{p \le x} \log^2 p = \theta(x) \log x - \int_2^x \frac{\theta(t)}{t}\, dt = \theta(x) \log x + O(x)$。所以
$$ \theta(x) \log x + \sum_{p \le x} \log p\; \theta\Big( \frac xp \Big) = 2x \log x + O(x) . $$ {#eq:anpt-selberg-theta}
如果$\theta(x)$过大，那么$\theta(\frac xp)$在平均值上就必须过小，反之亦然。这就是对称性。

设$\alpha$和$\beta$是$\frac{\theta(x)}{x}$的下极限和上极限。除以$x \log x$，并用$\sum_{p \le x} \frac{\log p}{p} = \log x + O(1)$（@thm:ands-mertens）。满足$\frac{\theta(x)}{x} \to \beta$的$x \to \infty$的序列给出$\beta + \alpha \le 2$，满足$\frac{\theta(x)}{x} \to \alpha$的序列给出$\alpha + \beta \ge 2$。所以$\alpha + \beta = 2$。

若极限存在，则它为1。要证明$\alpha = \beta$是困难的一步，需要比对称性更多的东西。塞尔伯格在论文引言中讲述了它如何被发现。厄尔多斯用这个公式证明了：对每个$\delta > 0$和足够大的$x$，在$x$与$x + \delta x$之间有超过$K(\delta) \frac{x}{\log x}$个素数。利用这一结果，塞尔伯格推出了$\alpha = \beta$。所以第一个证明用到了两人的工作。随后论文给出了第二种方法，它不用厄尔多斯的结果。

第二种方法用到$R(x) = \theta(x) - x$。该公式用权重$\frac{1}{n \log x}$对值$\big\lvert \frac nx R(\frac xn) \big\rvert$求平均，在允许一个小误差的意义下给出$\frac{\lvert R(x) \rvert}{x}$的界。函数$\frac{R(x)}{x}$变化缓慢，它与$\frac{dx}{x}$的积分有界。所以它不能以同一符号远离0，而平均值小于最大值。若$\limsup \frac{\lvert R(x) \rvert}{x}$为正，它就会小于自身。在@exr:anpt-elementary中，你完整地做了这件事，用$\psi$代替$\theta$。

::: check chk:anpt-selberg
1. 计算$n = 1, 2, 4, 6, 30$时的$\Lambda_2(n)$，并对$n = 6$验证@eq:anpt-lambda-two。
2. 对哪些$n$有$\Lambda_2(n) \ne 0$？
3. 函数 $\log^2$ 和证明中的函数 $h$ 的和几乎相同。将 $h(1)$ 和 $h(2)$ 与 $\log^2 1$ 和 $\log^2 2$ 进行比较。在每个 $n$ 处，这些函数是否彼此接近？
:::
