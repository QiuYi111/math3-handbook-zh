---
title: 正态数据的检验方法
---

z 检验需要标准差$\sigma$，而标准差很少已知。学生统计量用$S_n$代替$\sigma$，代价是其分布由$t$分布取代正态分布。第五章中的每一个枢轴统计量都以同样的方式给出一个检验：把参数固定在$H_0$下的取值，枢轴统计量就成为分布已知的统计量。

## 单样本

::: proposition prop:hyt-t-test (单样本t检验)
设$X_1, \ldots, X_n$是来自$\mathcal N(\mu, \sigma^2)$的 iid 样本，$n \ge 2$，并设
$$ T = \frac{\sqrt n (\bar X_n - \mu_0)}{S_n} . $$
当$|T| > t_{n-1, \alpha/2}$时拒绝$H_0 : \mu = \mu_0$的检验，对任意$\sigma$其水平为$\alpha$。对$H_0 : \mu \le \mu_0$的检验也是如此，当$T > t_{n-1, \alpha}$时拒绝。
:::

::: proof
在$\mu = \mu_0$下，对任意$\sigma$（@cor:sdist-t-normal-sample），$T$服从$t(n-1)$，因此$P(|T| > t_{n-1, \alpha/2}) = \alpha$。对单侧检验和$\mu < \mu_0$，写为$T = T_0 + \frac{\sqrt n (\mu - \mu_0)}{S_n}$，其中$T_0 = \frac{\sqrt n (\bar X_n - \mu)}{S_n}$服从$t(n-1)$。第二项为负，因此$P_\mu(T > t_{n-1,\alpha}) \le P(T_0 > t_{n-1,\alpha}) = \alpha$，在$\mu = \mu_0$处取等号。
:::

::: lean prop:hyt-t-test
:::

这是**t 检验**。对观测值$t$，其双侧检验的 p 值为$2 P(t(n-1) \ge |t|)$。函数`OneSampleT`作用于`examples/P2/hypothesis`，返回$t$、自由度和这个 p 值。

::: example ex:hyt-sleep-t (睡眠数据)
睡眠数据的十个差值（@ex:desc-sleep-pairs）是
$$ 1.2, \; 2.4, \; 1.3, \; 1.3, \; 0.0, \; 1.0, \; 1.8, \; 0.8, \; 4.6, \; 1.4 , $$
其中$\bar d = 1.58$，$s = 1.230$。配对设计给出一组差值样本，$\mu = 0$的 t 检验适用于它（@prop:cint-paired）：
$$ t = \frac{\sqrt{10} \cdot 1.58}{1.230} = 4.062 , $$
自由度为9。双侧 p 值为$2 P(t(9) \ge 4.062) = 0.0028$，单侧 p 值为0.0014。0.05 和 0.01 两个水平都拒绝原假设：第二种药物能增加睡眠。
:::

函数`PairedT`接收这两列，计算差值，并调用`OneSampleT`。在睡眠数据上，它返回$t = 4.0621$和$p = 0.0028$。

## 两个样本

::: proposition prop:hyt-two-sample (两样本t检验)
设$X_1, \ldots, X_m$和$Y_1, \ldots, Y_n$分别是来自$\mathcal N(\mu_1, \sigma^2)$和$\mathcal N(\mu_2, \sigma^2)$的独立样本，具有$m, n \ge 2$，令$S_p^2$为合并方差。在$H_0 : \mu_1 = \mu_2$下，统计量
$$ T = \frac{\bar X - \bar Y}{S_p \sqrt{\frac1m + \frac1n}} $$
服从分布$t(m+n-2)$。当$|T| > t_{m+n-2, \alpha/2}$时拒绝的检验，其水平为$\alpha$。
:::

::: proof
@thm:cint-two-sample-t的证明表明，对所有$\mu_1$、$\mu_2$和$\sigma$，$\frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{S_p \sqrt{1/m + 1/n}}$服从$t(m+n-2)$。在$H_0$下，项$\mu_1 - \mu_2$为0。
:::

::: lean prop:hyt-two-sample
:::

这是**两样本 t 检验**。对于安娜的电池（@ex:cint-batteries），均值分别为19.825小时和17.580小时，且$s_p^2 = \frac{7 \cdot 3.945 + 9 \cdot 1.753}{16} = 2.712$。所以
$$ t = \frac{2.245}{\sqrt{2.712 \cdot (\frac18 + \frac1{10})}} = 2.874 , $$
自由度为16，p 值为0.0110。在 0.05 水平上，品牌 A 的寿命更长。

合并 t 检验假设方差相等。**Welch 检验**放弃这一假设，使用统计量
$$ T_W = \frac{\bar X - \bar Y}{\sqrt{\frac{S_1^2}{m} + \frac{S_2^2}{n}}} , $$
在$H_0$下服从近似分布$t_\nu$（@prop:cint-welch）。对于电池数据，$t_W = 2.746$，$\nu = 11.71$，因此 p 值为0.0181。它比合并 t 检验的 p 值大，因为这里 Welch 检验的自由度更少，标准误更大。函数`TwoSampleT`和`Welch`可计算这两个检验。

## 两个方差

比较 $\sigma_1^2$ 和 $\sigma_2^2$，使用 $F = \frac{S_1^2}{S_2^2}$。在 $H_0 : \sigma_1 = \sigma_2$ 下，它满足规律 $F_{m-1, n-1}$（@def:sdist-f），因为 $\frac{(m-1) S_1^2}{\sigma^2}$ 和 $\frac{(n-1) S_2^2}{\sigma^2}$ 是独立的卡方变量（@thm:sdist-normal-sample）。双侧 F 检验在 $F > F_{m-1,n-1,\alpha/2}$ 或 $F < F_{m-1,n-1,1-\alpha/2}$ 时拒绝原假设。对于电池，$F = \frac{3.945}{1.753} = 2.251$ 具有 $(7, 9)$ 个自由度。限值为 0.207 和 4.197，双侧 p 值为 0.256：数据未显示方差存在差异。

这不能证明方差相等（@pit:hyt-accept），而且 F 检验对数据的正态性很敏感。许多统计学家一开始就用 Welch 检验。

## t 检验的力量

在$\mu \ne \mu_0$下，统计量$T$不再服从$t$分布。写$d = \frac{\mu - \mu_0}{\sigma}$，$\delta = \sqrt n\, d$，$k = n - 1$。则
$$ T = \frac{\sqrt n (\bar X_n - \mu_0) / \sigma}{S_n / \sigma} = \frac{Z + \delta}{\sqrt{V / k}} , $$
其中$Z \sim \mathcal N(0, 1)$和$V = \frac{k S_n^2}{\sigma^2} \sim \chi^2(k)$相互独立。$T$的分布是自由度为$k$、非中心参数为$\delta$的非中心$t$分布。双侧检验的效能只通过$d$和$n$依赖于$\mu$、$\sigma$和$n$。给定$V = v$，效能为$P(|Z + \delta| > c \sqrt{v / k})$，其中$c = t_{k, \alpha/2}$，然后对$V$的分布取平均。函数`TPower`用辛普森法则对`examples/P2/hypothesis`计算这个积分。

函数`TPowerSim`用模拟来验证，取 20,000 次运行并固定种子时，两者之差在0.01以内。表格和@fig:hyt-t-power给出$\alpha = 0.05$时的效能。

| $n$ | $d = 0.5$ | $d = 1$ |
|---|---|---|
| 5 | 0.141 | 0.401 |
| 10 | 0.293 | 0.803 |
| 20 | 0.565 | 0.989 |
| 40 | 0.869 | 1.000 |

::: figure fig:hyt-t-power {fig=p2-hyt-t-power width=1}
水平为0.05的双侧 t 检验，对效应量$d$的效能，样本量$n = 5$、10、20、40，由非中心$t$分布得到。虚线标出效能0.8，$n = 10$在$d = 1$附近达到该效能，$n = 40$在$d = 0.45$附近达到。
:::

对于$n = 10$和$d = 1$，已知$\sigma$的双侧 z 检验的效能为$\Phi(\sqrt{10} - 1.96) = 0.885$，而 t 检验为0.803。差别是只凭十个值估计$\sigma$的代价；有四十个值时差别很小。规划研究时，选择有意义的最小效应，求出效能为0.8或0.9所需的$n$（@exr:hyt-t-power-compute）。

::: pitfall pit:hyt-one-sided-after (看到数据后选择一侧)
水平为0.05的单侧检验在$t > t_{k, 0.05}$时拒绝，这比双侧检验的$t_{k, 0.025}$门槛低。如果先看$\bar x - \mu_0$的符号，再朝那个方向检验，那么当$|T| > t_{k, 0.05}$时就会拒绝。实际水平是0.10，是所报水平的两倍。应在看数据之前，根据问题选定一侧，并说明理由。
:::

::: check chk:hyt-t-tests
1. 九袋大米的平均质量为996克，$s = 6$克。在 0.05 水平上检验$\mu = 1000$对$\mu \ne 1000$，$t_{8, 0.025} = 2.306$。
2. 为什么睡眠数据的配对 t 检验自由度为9，而两列的合并 t 检验自由度为18？
3. 证明双侧 t 检验在$d$处的效能等于在$-d$处的效能。
:::
