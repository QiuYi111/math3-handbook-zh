---
title: 鞍点界
---

级数$e^z$完全没有奇点，@sec:acf-poles的方法无法说明$1/n!$。对一个简单的不等式，仍能对所有系数非负的级数以及所有$n$给出好的界。

::: theorem thm:acf-saddle-bound (鞍点界)
设$a_n \ge 0$对所有$n$成立，且设$A(r) = \sum a_k r^k$在$0 < r < R$处收敛。则对每个$n$和每个满足$0 < r < R$的$r$，
$$ a_n \le \frac{A(r)}{r^n} . $$ {#eq:acf-saddle-bound}
:::

::: proof
$A(r)$的所有项都非负，所以其中一项不超过总和：$a_n r^n \le A(r)$。
:::

::: lean thm:acf-saddle-bound
:::

该不等式对每一个$r$成立，最优解最小化$A(r)/r^n$，或其对数$\log A(r) - n \log r$。在最小值处导数为0，由此得到方程。
$$ a(r) = n , \qquad\text{where}\quad a(r) = \frac{r A'(r)}{A(r)} . $$ {#eq:acf-saddle-equation}

::: definition def:acf-saddle-point (鞍点)
设$a_n \ge 0$，且设$A$至少有两个非零系数。$A(r)/r^n$的[saddle point]{.idx}是@eq:acf-saddle-equation在$(0, R)$中的解$r = r_n$（如果存在）。界$a_n \le A(r_n)/r_n^n$称为**鞍点界**。
:::

::: lean def:acf-saddle-point
:::

这个名字来自复平面：在那里，$r_n$是$\lvert A(z) / z^n \rvert$的鞍点；@sec:acf-saddle-point显示了这个曲面。解如果存在，就是唯一的。记$p_k = a_k r^k / A(r)$：这些数非负且和为1，而$a(r) = \sum k \, p_k$是这些权重下$k$的平均值。其导数满足
$$ b(r) = r \, a'(r) = \sum_k k^2 p_k - \Bigl( \sum_k k \, p_k \Bigr)^2 , $$ {#eq:acf-saddle-variance}
$k$的方差，当$a_k$中有两个非零时为正。所以$a(r)$递增，方程$a(r) = n$至多有一个解。函数$b(r)$的值在@sec:acf-saddle-point中。

::: example ex:acf-factorial-bound (阶乘)
对于$A(r) = e^r$，该界说$1/n! \le e^r / r^n$对所有$r > 0$成立。这里$a(r) = r$，鞍点是$r = n$，最佳界为$n! \ge (n/e)^n$。@fig:acf-saddle-bound展示了$e^r / r^5$与$1/5! \approx 0.0083$，其最小值$e^5/5^5 \approx 0.0475$在$r = 5$处取得。该界偏大，相差因子$5.70$；由斯特林公式，一般相差约为$\sqrt{2\pi n}$的因子。不用最小值时，这个界差得多：$r = 1$给出$1/n! \le e$。
:::

::: figure fig:acf-saddle-bound {fig=d2-acf-saddle-bound width=0.9}
$e^r / r^5$作为$1/5! = 1/120$关于$r$的函数，在对数坐标上的上界。每个$r > 0$给出一个上界，其中鞍点$r = 5$处为最佳上界，已着色。虚线表示真实值$1/120$。
:::

鞍点界无需奇点，因此适用于快速增长计数的指数生成函数。

::: proposition prop:acf-bell-bound (贝尔数的一个界）{lean=“none: 需要贝尔级数 `exp(e^x - 1)`, not in Mathlib"}
设$r_n$为$r e^r = n$的正解。则
$$ B_n \le n! \, \frac{e^{e^{r_n} - 1}}{r_n^n} = n! \, \frac{e^{n/r_n - 1}}{r_n^n} . $$
特别地，$B_n / n!$的增长率为 0。
:::

::: proof
由@eq:lbl-bell-egf，$\sum B_n r^n / n! = e^{e^r - 1}$，系数非负。这里$a(r) = r e^r$，所以鞍点满足$r e^r = n$，于是$e^r = n/r$。@thm:acf-saddle-bound给出该界。由于界$B_n/n! \le e^{e^r - 1} r^{-n}$对每个固定的$r > 0$成立，$B_n / n!$的增长率对每个$r$都至多为$1/r$，所以它是0。
:::

对于$n = 10$，$r_{10} \approx 1.7455$，该界约为$B_{10} = 115975$的$13.5$倍。对于$n = 100$，约为$B_{100}$的$52.7$倍。比值接近$\sqrt{2\pi n (1 + r_n)}$，它增长得像$\sqrt{n \log n}$一样，而@sec:acf-saddle-point可以消去这一项。

## 划分数

划分数的生成函数$P(x) = \prod_{m \ge 1} 1/(1 - x^m)$为@eq:ptid-euler-product，在$0 \le r < 1$处收敛，且系数非负。它的对数是一些简单项之和：
$$ \log P(r) = \sum_{m \ge 1} \log \frac{1}{1 - r^m} = \sum_{m \ge 1} \sum_{k \ge 1} \frac{r^{mk}}{k} = \sum_{k \ge 1} \frac{1}{k} \, \frac{r^k}{1 - r^k} . $$ {#eq:acf-log-partitions}
这个二重和的各项都非负，所以求和顺序无关紧要。

::: proposition prop:acf-partition-bound (划分数的上界）{lean=“none: 需要欧拉乘积中`log`项的上界)`, long"}
对所有$n \ge 1$，
$$ p(n) \le e^{\pi \sqrt{2n/3}} . $$
:::

::: proof
对$0 < r < 1$和$k \ge 1$，$1 - r^k = (1 - r)(1 + r + \dots + r^{k-1}) \ge (1 - r) \, k \, r^{k-1}$，因为$k$个项中每一项都至少为$r^{k-1}$。所以$r^k / (1 - r^k) \le r / \bigl(k (1 - r)\bigr)$，而@eq:acf-log-partitions给出
$$ \log P(r) \le \frac{r}{1 - r} \sum_{k \ge 1} \frac{1}{k^2} = \frac{\pi^2}{6} \, \frac{r}{1 - r} , $$
由欧拉求和$\sum 1/k^2 = \pi^2/6$。令$r = e^{-t}$，其中$t > 0$。则$r/(1 - r) = 1/(e^t - 1) \le 1/t$，所以$\log P(e^{-t}) \le \pi^2 / (6t)$。由@thm:acf-saddle-bound，
$$ \log p(n) \le \log P(e^{-t}) + n t \le \frac{\pi^2}{6t} + n t . $$
右边在$t = \pi / \sqrt{6n}$处最小，此时两项都等于$\pi \sqrt{n/6}$，它们的和为$2\pi\sqrt{n/6} = \pi \sqrt{2n/3}$。
:::

证明没有用$P(r)/r^n$的精确鞍点，而是用了更简单的界$e^{\pi^2/(6t) + nt}$的鞍点。对于$n = 100$，该界为$e^{25.65} \approx 1.4 \cdot 10^{11}$，而真值是$p(100) = 190{,}569{,}292$。指数是对的：@sec:acf-partitions表明$\log p(n) \sim \pi \sqrt{2n/3}$，所以该界的损失只是一个比任何$e^{\varepsilon \sqrt n}$增长都慢的因子。

::: check chk:acf-saddle-bound
1. 求$(1 + x)^{2n}$中$x^n$的系数的鞍点界，并与$n = 5$时的$\binom{2n}{n}$比较。
2. 对于$A(r) = 1/(1 - r)$，$a(r)$是什么？鞍点是什么？该界给出什么？
3. 求贝尔数在$n = 3$时的$r_n$（保留两位数字），以及$B_3 = 5$的界。
:::
