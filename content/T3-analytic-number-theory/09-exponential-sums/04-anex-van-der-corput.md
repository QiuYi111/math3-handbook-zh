---
title: 范德科比特方法
---

现在设$f$是光滑函数，其导数经过许多整数。如果$f''$小，就在$f'$接近整数处把区间切开。如果$f''$不小，就先用差分$f(x + h) - f(x)$替换$f$，差分的导数更小。

## 二阶导数

::: theorem thm:anex-second-derivative (二阶导数判别法)
设$a \le b$和$N \ge b - a + 1$为整数，$\lambda > 0$和$R \ge 1$。设$f$在$[a, b]$上二阶可导，且对所有$x$∈$[a, b]$有$\lambda \le f''(x) \le R\lambda$，或对所有$x$有$\lambda \le -f''(x) \le R\lambda$。则
$$ \Big|\sum_{n = a}^b e(f(n)) \Big| \le 3 R N \sqrt\lambda + \frac{6}{\sqrt\lambda} . $$ {#eq:anex-second-derivative}
:::

::: proof
若$\lambda \ge \frac14$，则首项至少为$\frac32 N$，且平凡界已足够。设$\lambda < \frac14$。由$f$到$-f$将和变为它的复共轭，因此设$f'' \ge \lambda$。则$f'$是严格递增的。由中值定理可知，其值域的长度$L$至多为$R \lambda N$。

放入$\delta = \sqrt{\lambda / \pi}$，所以$\delta < \frac12$。对于整数$k$，满足$|f'(x) - k| < \delta$的点构成一个区间，如果存在的话。它的长度最多为$\frac{2\delta}{\lambda}$，因为$f'' \ge \lambda$。因此它至多包含$\frac{2\delta}{\lambda} + 1$个整数，我们在此处使用平凡界限。至多$L + 1 + 2\delta \le L + 2$个整数$k$出现。

其他点位于至多 $L + 2$ 个区间内，在这些区间内有 $k + \delta \le f'(x) \le k + 1 - \delta$，其中 $k$ 满足条件。在每个区间上，@thm:anex-kusmin-landau 至多给出 $\frac{2}{\pi\delta}$。在我们的 $\delta$ 下，$\frac{2\delta}{\lambda}$ 和 $\frac{2}{\pi\delta}$ 都等于 $\frac{2}{\sqrt{\pi\lambda}}$。由于 $1 < \frac{1}{2\sqrt\lambda}$，该和的绝对值至多为 $(R \lambda N + 2) (\frac{4}{\sqrt{\pi\lambda}} + 1) \le (R\lambda N + 2) \frac{2.8}{\sqrt\lambda}$。这证明了该界。
:::

第一项计算$f'$经过的整数$k$的个数，约为$\lambda N$个。每个这样的整数给出约$\frac{1}{\sqrt\lambda}$个方向相近的项。

## 范德科比特不等式

在正方形$|S|^2 = \sum_n \sum_m z_n \bar z_m$中，所有差值$h = n - m$直到$N$都会出现。范德科比特不等式只用$|h| < H$的那些，而$H$可以任选。

::: lemma lem:anex-van-der-corput (范德科比特不等式)
设$1 \le H \le N$为整数。对每个整数$n$，设$z_n$为一个复数，且$z_n = 0$不在$N$个连续整数所构成的集合内。则
$$ \Big|\sum_n z_n \Big|^2 \le \frac{N + H - 1}{H} \sum_{|h| < H} \Big( 1 - \frac{|h|}{H} \Big) \sum_n z_{n + h} \, \overline{z_n} . $$ {#eq:anex-van-der-corput}
:::

::: proof
每一项$z_n$在双重和$\sum_m \sum_{0 \le r < H} z_{m + r}$中出现$H$次。因此这个双重和是$H \sum_n z_n$。内层和在至多$N + H - 1$个$m$的取值下不为零。由柯西-施瓦茨不等式
$$ H^2 \Big|\sum_n z_n \Big|^2 \le (N + H - 1) \sum_m \Big|\sum_{0 \le r < H} z_{m + r} \Big|^2 = (N + H - 1) \sum_{0 \le r, s < H} \sum_m z_{m + r} \, \overline{z_{m + s}} . $$
对$m$求和只取决于$h = r - s$。它等于$\sum_n z_{n + h} \overline{z_n}$。差为$h$的数对$(r, s)$有$H - |h|$个。再除以$H^2$。
:::

我们称此为**范德科比特不等式**。若对$[a, b]$中的整数取$z_n = e(f(n))$，则$h = 0$项至多为$N$，而$h$与$-h$给出共轭值。由$N + H - 1 \le 2N$可得
$$ \Big|\sum_{n = a}^b e(f(n)) \Big|^2 \le \frac{2N^2}{H} + \frac{4N}{H} \sum_{h = 1}^{H - 1} \Big|\sum_{n = a}^{b - h} e(f(n + h) - f(n)) \Big| . $$ {#eq:anex-difference-step}
空的内层和为0。改进来自第二项。$f(x + h) - f(x)$的$j$阶导数是$h f^{(j + 1)}(\xi)$，其中$\xi$介于$x$和$x + h$之间。若$f$像幂或对数，则它比$f^{(j)}$小得多。

## 高阶导数

::: theorem thm:anex-kth-derivative (k阶导数判别法)
设$k \ge 2$为整数且$K = 2^{k - 1}$。设$a \le b$和$N \ge b - a + 1$为整数，$\lambda > 0$和$R \ge 1$。设$f$在$[a, b]$上$k$次可导，且对所有$x$∈$[a, b]$有$\lambda \le f^{(k)}(x) \le R\lambda$，或对所有$x$有$\lambda \le -f^{(k)}(x) \le R\lambda$。则
$$ \Big|\sum_{n = a}^b e(f(n)) \Big| \le 6 R^{2/K} N \lambda^{\frac{1}{2K - 2}} + 8 N^{1 - \frac 2K} \lambda^{- \frac{1}{2K - 2}} . $$ {#eq:anex-kth-derivative}
:::

常数 6 和 8 与 $k$无关。下一节需要这一点。对于 $k = 3$，常数稍好一些。

::: theorem thm:anex-third-derivative (三阶导数判别法)
将$k = 3$代入@thm:anex-kth-derivative，得$\lambda \le f''' \le R\lambda$或$\lambda \le -f''' \le R\lambda$在$[a, b]$上成立。则$e(f(n))$在$a \le n \le b$上的和的绝对值至多为$5 \sqrt R \, N \lambda^{1/6} + 7 \sqrt N \, \lambda^{-1/6}$。
:::

::: proof
我们对$k$进行归纳法证明两个定理。对于$k = 2$，我们有$K = 2$，而@thm:anex-second-derivative给出了常数$C_1 = 3$和$C_2 = 6$代替6和8的界限。

设 $k \ge 3$，所以 $K \ge 4$，且假设该界对 $k - 1$ 成立，常数为 $C_1$ 和 $C_2$。我们可以取 $f^{(k)} \ge \lambda$。

*第一步：简单情形。* 如果 $\lambda \ge 1$，则第一项至少为 $N$。令 $\lambda < 1$，并代入 $H = \lceil \lambda^{-1/(K - 1)} \rceil$。如果 $H > N$，那么 $\lambda^{-1/(K - 1)} > N$，且第二项至少为 $N^{1 - 2/K} N^{1/2} \ge N$。因此令 $H \le N$。注意 $\lambda^{-1/(K - 1)} \le H \le 2 \lambda^{-1/(K - 1)}$。

*第二步：差值。* 对$1 \le h < H$，函数$f(x + h) - f(x)$在$[a, b - h]$上的$k - 1$阶导数介于$h\lambda$与$R h\lambda$之间。对$k - 1$，数$K$换成$\frac K2$，并且$2 \cdot \frac K2 - 2 = K - 2$。所以@eq:anex-difference-step中的内和至多为$C_1 R^{4/K} N (h\lambda)^c + C_2 N^{1 - 4/K} (h\lambda)^{-c}$，其中$c = \frac{1}{K - 2} \le \frac12$。

*第3步：对$h$求和。* 我们有$\sum_{h < H} h^c \le H^{1 + c}$和$\sum_{h < H} h^{-c} \le 2 H^{1 - c}$。所以由@eq:anex-difference-step得到$|S|^2 \le \frac{2N^2}{H} + 4 C_1 R^{4/K} N^2 (H\lambda)^c + 8 C_2 N^{2 - 4/K} (H\lambda)^{-c}$。

*第4步：选择$H$。* 由第1步，数$H\lambda$介于$\lambda^{(K - 2)/(K - 1)}$与这个数的两倍之间。所以$(H\lambda)^{-c} \le \lambda^{-1/(K - 1)}$和$(H\lambda)^c \le \sqrt2 \, \lambda^{1/(K - 1)}$。另外$\frac1H \le \lambda^{1/(K - 1)}$。合起来
$$ |S|^2 \le (2 + 4 \sqrt2 \, C_1) R^{4/K} N^2 \lambda^{\frac{1}{K - 1}} + 8 C_2 N^{2 - \frac 4K} \lambda^{- \frac{1}{K - 1}} . $$
取平方根，并用$\sqrt{u + v} \le \sqrt u + \sqrt v$。这就是$k$的界，常数为$\sqrt{2 + 4 \sqrt2 \, C_1}$和$\sqrt{8 C_2}$。

*第五步：常数。* 由$C_1 = 3$和$C_2 = 6$得到$\sqrt{2 + 12\sqrt2} < 5$和$\sqrt{48} < 7$。这是@thm:anex-third-derivative。如果$C_1 \le 6$和$C_2 \le 8$，则有$2 + 4\sqrt2 \cdot 6 < 36$和$8 \cdot 8 = 64$，因此新的常数仍不超过6和8。这证明了@thm:anex-kth-derivative对所有$k$成立。
:::

::: example ex:anex-zeta-block (一个ζ函数求和的块)
设$f(u) = -\frac{t}{2\pi} \log u$在$[N + 1, 2N]$上。则$|f^{(k)}(u)| = \frac{(k - 1)! \, t}{2\pi u^k}$，所以可以取$R = 2^k$。第二次检验给出$O(t^{1/2} + N t^{-1/2})$，第三次检验给出$O(N^{1/2} t^{1/6} + N t^{-1/6})$。当$N < t^{2/3}$时，第三次更好。常数不够好：当$t = 10^6$、$N = 10^4$时，和的大小为54.0，而第二次检验给出2694。
:::

::: pitfall pit:anex-one-sign
导数$f^{(k)}$必须保持一个符号，其大小只能乘以因子$R$。在像$[1, N]$这样的长区间内，对数的导数会变化一个很大的因子。因此，首先将该区间分成若干块$M < n \le 2M$。
:::

## 第二个过程

从$f$到$f(x + h) - f(x)$的这一步是范德科普的第一方法。他的第二方法把一个和变成另一个和，后者通常更短。由泊松公式（@thm:anzf-poisson），$e(f(n))$的和约等于对$\nu$中的每个整数求$e(f(x) - \nu x)$的积分，再把这些积分加起来。设$f'' > 0$。除非方程$f'(x) = \nu$在$[a, b]$中有解$x_\nu$，否则该积分很小。在这个点附近，积分类似于高斯函数的积分，结果是
$$ \sum_{a < n \le b} e(f(n)) = e(\tfrac18) \sum_{f'(a) \le \nu \le f'(b)} \frac{e(f(x_\nu) - \nu x_\nu)}{\sqrt{f''(x_\nu)}} + \text{errors} . $$ {#eq:anex-process-b}
我们陈述它但不加证明，也不使用它。假设条件和误差项见[@titchmarsh1986，第4章]。可以交替使用这两种方法（@exr:anex-exponent-pairs）。

::: check chk:anex-van-der-corput
1. 设 $f(n) = \frac{n^2}{200}$ 和 $N = 1000$。@thm:anex-second-derivative 给出什么？
2. 在@thm:anex-kth-derivative的证明中，为什么我们需要对所有的$\lambda > 0$都有$k - 1$的界，而不只是对小的那些？
:::
