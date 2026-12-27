---
title: 答案与解法
---

## 【略】

::: answer chk:ce-discrete
1. 已知$X = 0$，最后两次抛掷的结果决定$Y$，所以$Y$的取值为 0、1、2，对应的概率为$\frac14, \frac12, \frac14$。已知$Y = 3$，表格@fig:ce-table的单元格$(1, 3)$和$(2, 3)$的值都是$\frac{2}{16}$，所以$X$取 1 或 2，两种取值的概率各为$\frac12$。
2. 六组配对$(1, 6), \ldots, (6, 1)$的和都是 7，且概率相等，所以对$x = 1, \ldots, 6$有$p_{X \mid S}(x \mid 7) = \frac16$，并且$\mathbb{E}[X \mid S = 7] = 3.5$。
3. 不对。对$y$求和时，每个$x$条件下的和都是 1；但对$x$求和时，和不一定为 1。在@fig:ce-table中，对$x = 0, 1, 2$有$p_{Y \mid X}(0 \mid x)$取$\frac14, 0, 0$，其和为$\frac14$。
:::

::: answer chk:ce-densities
1. 对$0 < x < 1$有$f_X(x) = \int_0^x 2 \, dy = 2x$。所以对$0 < y < x$有$f_{Y \mid X}(y \mid x) = \frac{2}{2x} = \frac1x$：已知$X = x$，变量$Y$在$(0, x)$上均匀分布，且$\mathbb{E}[Y \mid X = x] = \frac x2$。
2. 对$0 < y < x < 1$有$f_{X,Y}(x, y) = f_X(x) f_{Y \mid X}(y \mid x) = \frac1x$。于是对$0 < y < 1$有$f_Y(y) = \int_y^1 \frac{dx}{x} = -\ln y$。
3. $\mathbb{P}(K = 1) = \int_0^1 p \, dp = \frac12$且$\mathbb{P}(K = 0) = \int_0^1 (1 - p) \, dp = \frac12$。
:::

::: answer chk:ce-tower
1. $\mathbb{E}[XY] = \mathbb{E}[\mathbb{E}[XY \mid X]] = \mathbb{E}[X \, \mathbb{E}[Y \mid X]] = \mathbb{E}[X(X + 1)]$这里$X$服从二项分布，参数为$n = 2$和$p = \frac12$，所以$\mathbb{E}[X] = 1$且$\mathbb{E}[X^2] = \frac12 + 1 = \frac32$。因此$\mathbb{E}[XY] = \frac52$。
2. 已知$N = n$，销售额的均值为$20n$，所以为$\mathbb{E}[\text{sales}] = \mathbb{E}[20N] = 1000$欧元。
3. 由线性性和塔法则，$\mathbb{E}[Y - \mathbb{E}[Y \mid X]] = \mathbb{E}[Y] - \mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y] - \mathbb{E}[Y] = 0$。
:::

::: answer chk:ce-variance
1. 相对于土壤均值 3、6、9 的平方偏差分别为 1、0、0、1，4、1、1、4，以及 9、1、1、9，所以方差分别为$\frac12$、$\frac52$和 5。组内部分为$\frac13 (\frac12 + \frac52 + 5) = \frac83$。组间部分为$\frac13 (9 + 0 + 9) = 6$。相对于 6 的十二个平方偏差之和为 104，所以总方差为$\frac{104}{12} = \frac{26}{3} = \frac83 + 6$。
2. $\mathbb{E}[Y \mid X] = \frac X2$且$\operatorname{Var}(Y \mid X) = \frac{X^2}{12}$。所以$\operatorname{Var}(Y) = \mathbb{E}[\frac{X^2}{12}] + \operatorname{Var}(\frac X2) = \frac{1}{36} + \frac{1}{48} = \frac{7}{144}$。
3. 对于独立的$X$和$Y$，$\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$是常数，所以它的方差为 0。当且仅当$\operatorname{Var}(Y) = 0$时等号成立，也就是$Y$以概率 1 为常数。
:::

::: answer chk:ce-best-predictor
1. 最佳预测是$\mathbb{E}[Y \mid X] = X + 1$。它的均方误差是$\mathbb{E}[\operatorname{Var}(Y \mid X)] = \frac12$，因为无论$X$取何值，最后两次抛掷的方差都是$\frac12$。
2. $\mathbb{E}[Y \mid X = 2] = 0.5 \cdot 2 = 1$，均方误差为$1 - 0.25 = 0.75$。由对称性，$\mathbb{E}[X \mid Y = 2] = 1$也同样成立。
3. 最佳线性预测是较小函数族$a + bX$中的最佳选择。在圆盘中，$\operatorname{Cov}(X, Y) = 0$，所以最佳线性预测是常数$\mathbb{E}[Y] = \frac{4}{3\pi}$，误差为$\operatorname{Var}(Y) \approx 0.0699$。曲线$\frac12 \sqrt{1 - x^2}$的误差为$\frac{1}{16} = 0.0625$。
:::

::: answer chk:ce-general
1. 对于$B = \{x\}$，性质 2 说明$\mathbb{E}[Y \mathbf{1}_{\{X = x\}}] = g(x) \, p_X(x)$。除以$p_X(x) > 0$：$g(x) = \mathbb{E}[Y \mathbf{1}_{\{X = x\}}] / \mathbb{P}(X = x) = \mathbb{E}[Y \mid X = x]$。
2. 映射$x \mapsto x^3$有连续逆映射$t \mapsto t^{1/3}$，所以$X$和$X^3$决定相同的事件。映射$x \mapsto x^2$会丢失符号。对于$X = \pm 1$，其概率为$\frac12$和$Y = X$，有$\mathbb{E}[Y \mid X] = X$，但$\mathbb{E}[Y \mid X^2] = 0$。
3. 带状区域出现的概率是$\frac{1}{4\pi} \cdot 2\pi \int_{-\varepsilon}^{\varepsilon} \cos \varphi \, d\varphi = \sin \varepsilon$。两个扇形区域出现的概率是$\frac{1}{4\pi} \cdot 4\varepsilon \int_{-\pi/2}^{\pi/2} \cos \varphi \, d\varphi = \frac{2\varepsilon}{\pi}$。
:::

::: answer chk:ce-random-sums
1. 收入为$2N$，均值为 60 欧元，方差为$4 \cdot 25 = 100$。加上 2 或 3 欧元，$\mu = 2.5$且$\sigma^2 = 0.25$，所以由@thm:wald-identity得均值$30 \cdot 2.5 = 75$，方差$30 \cdot 0.25 + 6.25 \cdot 25 = 163.75$。
2. 设$N$为抛掷到第一次出现正面的次数，它是一个停时，且满足$\mathbb{E}[N] = 2$。反面出现的次数为$S = X_1 + \cdots + X_N$，由沃尔德恒等式得$\mathbb{E}[S] = 2 \cdot \frac12 = 1$。
3. 要确定第$n$次抛掷恰好紧接在第一次正面之前，我们必须看到第$n + 1$次抛掷的结果。事件$\{N = n\}$不由$X_1, \ldots, X_n$决定。
:::

## 练习题

::: solution exr:ce-table
1. 第$x = 0$行的和为 0.4，所以$p_{Y \mid X}(\cdot \mid 0)$给出对$y = 0, 1, 2$的概率$\frac14, \frac12, \frac14$。第$x = 1$行的和为 0.6，所以$p_{Y \mid X}(\cdot \mid 1)$给出$\frac13, \frac16, \frac12$。
2. $\mathbb{E}[Y \mid X = 0] = \frac12 + 2 \cdot \frac14 = 1$且$\mathbb{E}[Y \mid X = 1] = \frac16 + 2 \cdot \frac12 = \frac76$。所以$\mathbb{E}[Y \mid X] = 1 + \frac X6$。塔法则给出$0.4 \cdot 1 + 0.6 \cdot \frac76 = 1.1$，直接计算得$\mathbb{E}[Y] = 0.3 + 2 \cdot 0.4 = 1.1$。
3. 第$y = 2$列的和为 0.4，所以$p_{X \mid Y}(0 \mid 2) = \frac14$且$p_{X \mid Y}(1 \mid 2) = \frac34$。
4. 不对：第 1 部分中的两个条件分布不同。例如，$\mathbb{P}(X = 0, Y = 0) = 0.1$，但$\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = 0.4 \cdot 0.3 = 0.12$。
:::

::: solution exr:ce-density
1. $f_X(x) = \int_0^1 (x + y) \, dy = x + \frac12$，所以对$0 \le y \le 1$有$f_{Y \mid X}(y \mid x) = \frac{x + y}{x + 1/2}$。
2. $\mathbb{E}[Y \mid X = x] = \frac{\int_0^1 y(x + y) \, dy}{x + 1/2} = \frac{x/2 + 1/3}{x + 1/2} = \frac{3x + 2}{6x + 3}$。塔法则给出$\int_0^1 (\frac x2 + \frac13) \, dx = \frac14 + \frac13 = \frac{7}{12}$。直接计算，$f_Y(y) = y + \frac12$且$\mathbb{E}[Y] = \frac13 + \frac14 = \frac{7}{12}$。
3. $\mathbb{P}(Y > \frac12 \mid X = 0) = \int_{1/2}^1 2y \, dy = \frac34$且$\mathbb{P}(Y > \frac12 \mid X = 1) = \frac23 \int_{1/2}^1 (1 + y) \, dy = \frac23 \cdot \frac78 = \frac{7}{12}$。
:::

::: solution exr:ce-dice
1. $X_2$与$X_1$独立，所以$\mathbb{E}[S \mid X_1] = X_1 + \mathbb{E}[X_2] = X_1 + \frac72$且$\operatorname{Var}(S \mid X_1) = \operatorname{Var}(X_2) = \frac{35}{12}$。
2. 配对$(3, 6), (4, 5), (5, 4), (6, 3)$的和为 9，且概率相等。所以在已知$S = 9$时，$X_1$在$\{3, 4, 5, 6\}$上均匀分布。
3. $(X_1, X_2)$和$(X_2, X_1)$具有相同的联合分布，而$S$是二者的同一函数。所以$X_1$和$X_2$在给定$S = s$时具有相同的条件分布，也具有相同的条件均值。于是$2 \, \mathbb{E}[X_1 \mid S] = \mathbb{E}[X_1 + X_2 \mid S] = S$。
:::

::: solution exr:ce-two-heads
1. 如果第一次抛掷是反面，我们抛一次后重新开始：期望是$1 + m$。如果前两次都是正面，$T = 2$。如果结果是正面、反面，我们抛两次后重新开始：期望是$2 + m$。这些情况的概率分别为$\frac12, \frac14, \frac14$。所以$m = \frac12 + \frac m2 + \frac12 + \frac12 + \frac m4$，所以$\frac m4 = \frac32$且$m = 6$。
2. 成对的抛掷$(1, 2), (3, 4), \ldots$相互独立，每对都是两个正面的概率为$\frac14$。如果$T > 2k$，那么前$k$对中没有一对是两个正面，所以$\mathbb{P}(T > 2k) \le (\frac34)^k$。由@prop:tail-formula得$\mathbb{E}[T] = \sum_{n \ge 0} \mathbb{P}(T > n) \le 2 \sum_{k \ge 0} (\frac34)^k = 8$。
3. 等待第一次出现正面（意味着 2），然后等待第一次出现反面（期望为 2）：期望为 4。对于正面、正面，正面之后的反面会丢掉进展；对于正面、反面，再出现一个正面会保持进展。
4. 令$q = 1 - p$，同样的论证给出$m = q(1 + m) + 2p^2 + pq(2 + m)$。于是$m(1 - q - pq) = q + 2p^2 + 2pq = 1 + p$，且$1 - q - pq = p^2$。所以$\mathbb{E}[T] = \frac{1 + p}{p^2}$，当$p = \frac12$时其值为 6。
:::

::: solution exr:ce-normal-regression
1. 以标准单位计，$x = \frac{189 - 175}{7} = 2$，所以儿子的均值为$175 + 0.5 \cdot 2 \cdot 7 = 182$厘米。条件标准差为$7 \sqrt{1 - 0.25} \approx 6.06$厘米。
2. $\mathbb{P}(Y > 189 \mid X = 189) = 1 - \Phi\big(\frac{7}{6.06}\big) \approx 1 - \Phi(1.15) \approx 0.125$.
3. 该分布在$X$和$Y$中是对称的，所以父亲的平均身高也是 182 厘米。
4. 两条回归线$y - 175 = 0.5(x - 175)$和$x - 175 = 0.5(y - 175)$是不同的直线，且都向均值靠拢，因为$|\rho| < 1$。身高的离散程度保持不变，因为条件分布各自有自己的离散程度。
:::

::: solution exr:ce-binning-sim
1. 事件$\{a \le X < b\}$的概率是$\frac2\pi \int_a^b \sqrt{1 - x^2} \, dx$，且$\mathbb{E}[Y \mathbf{1}_{\{a \le X < b\}}] = \frac2\pi \int_a^b \int_0^{\sqrt{1 - x^2}} y \, dy \, dx = \frac2\pi \int_a^b \frac{1 - x^2}{2} \, dx$。将第二项除以第一项。结果就是`BinExact`中包装好的那个。
2. 用测试所用的种子值，对`BinExact`的最大误差在$10^3$个点时约为0.05，在$10^5$个点时约为0.002。每个区间的均值都是独立项的平均值，所以由@thm:variance-of-sum可知其标准差为$\sigma / \sqrt{\text{count}}$。点数增加一百倍，误差大约缩小到原来的十分之一；这个种子值算是略微走了运。
3. 一个桶里约有五分之一的点，所以误差大约增大$\sqrt 5$倍，达到0.01左右。对`BinExact`的最大误差出现在中间的桶，那里$Y$的分布最分散。与桶中心的曲线相比，两端的桶误差最大，因为曲线在那里更陡。
4. 按`y`分桶，用`j := int(y * float64(k))`决定$0 \le y < 1$，再把`math.Abs(x)`加到`sum[j]`上。已知$Y = y$时，变量$X$在$(-\sqrt{1 - y^2}, \sqrt{1 - y^2})$上均匀分布，所以$|X|$在$(0, \sqrt{1 - y^2})$和$\mathbb{E}[\,|X| \mid Y = y] = \frac12 \sqrt{1 - y^2}$上也均匀分布。这个函数与之前相同，因为交换坐标轴时，点集$(|X|, Y)$所在的半圆区域不会改变。
:::

::: solution exr:ce-lean-tower
Mathlib 中的定理是

```lean
theorem MeasureTheory.integral_condExp (hm : m ≤ m₀) [hμm : SigmaFinite (μ.trim hm)] :
    ∫ x, (μ[f | m]) x ∂μ = ∫ x, f x ∂μ
```

一个概率测度是有限的，因此其在`m`上的限制是有限且σ-有限的；Lean能够找到这个实例。证明仅有一行：

```lean
  exact integral_condExp hm
```

该定理不需要`Y`可积：当`Y`不可积时，按Mathlib的约定，两边都是0。
:::

::: solution exr:ce-prediction
1. 写出$\mu_X, \mu_Y$作为均值。对于固定的$b$，最佳$a$是通过@exr:exp-best-constant对$Y - bX$求均值，因此$a = \mu_Y - b \mu_X$。误差为$\mathbb{E}[((Y - \mu_Y) - b(X - \mu_X))^2] = \operatorname{Var}(Y) - 2b \operatorname{Cov}(X, Y) + b^2 \operatorname{Var}(X)$。关于$b$的二次函数在$b = \operatorname{Cov}(X, Y) / \operatorname{Var}(X)$处取得最小值，其值为$\operatorname{Var}(Y) - \operatorname{Cov}(X, Y)^2 / \operatorname{Var}(X) = \operatorname{Var}(Y)(1 - \rho^2)$。
2. 由塔式法则得$\mu_Y = \alpha + \beta \mu_X$。用@prop:ce-take-out，得$\mathbb{E}[XY] = \mathbb{E}[X(\alpha + \beta X)] = \alpha \mu_X + \beta \mathbb{E}[X^2]$。减去$\mu_X \mu_Y = \alpha \mu_X + \beta \mu_X^2$，得$\operatorname{Cov}(X, Y) = \beta \operatorname{Var}(X)$。所以$\beta = b$，且$\alpha = a$。
3. $\mathbb{E}[Y \mid X] = X + 1$是线性的，因此根据第2部分，最佳线性预测为$1 + X$。验证：$\operatorname{Cov}(X, Y) = \operatorname{Var}(X) = \frac12$，所以$b = 1$和$a = 2 - 1 = 1$。
:::

::: solution exr:ce-poisson-split
1. $\mathbb{P}(K = k, L = l) = \mathbb{P}(N = k + l) \binom{k + l}{k} p^k q^l = e^{-\lambda} \frac{\lambda^{k + l}}{(k + l)!} \cdot \frac{(k + l)!}{k! \, l!} p^k q^l$。写出$e^{-\lambda} = e^{-p\lambda} e^{-q\lambda}$即可得到公式。它是$k$的函数与$l$的函数的乘积，所以$K$和$L$相互独立，且分别服从均值为$p\lambda$和$q\lambda$的泊松分布。
2. 已知$N = n$时，$K$服从参数为$n$和$p$的二项分布，所以$\mathbb{E}[K \mid N] = pN$。又$N = K + L$，其中$L$与$K$独立，所以$\mathbb{E}[N \mid K] = K + q\lambda$。
:::

::: solution exr:ce-general-check
1. 设$B$为博雷尔集。事件$\{W \in B\}$是$\{U \le \frac12\}$（若$\frac12 \in B$）与$\{U > \frac12, U \in B\}$的并。在第二个事件上$g(W) = W = U$，所以性质2的两边在那里相等。在第一个事件上，$\mathbb{E}[U \mathbf{1}_{\{U \le 1/2\}}] = \int_0^{1/2} u \, du = \frac18$且$\mathbb{E}[g(W) \mathbf{1}_{\{U \le 1/2\}}] = \frac14 \cdot \frac12 = \frac18$。
2. 是的。$\mathbb{P}(W = 0.7) = \mathbb{P}(U = 0.7) = 0$，因此$\tilde g(W) = g(W)$以概率1成立，性质2中的期望值不变。
3. 不对。集合$B = \{\frac12\}$给出$\frac18 = g(\frac12) \cdot \frac12$，所以$g(\frac12) = \frac14$被迫成立，因为$\mathbb{P}(W = \frac12) = \frac12 > 0$。
:::

::: solution exr:ce-variance-zero
1. 设$g(x) = \mathbb{E}[Y \mid X = x]$。离散情形下，$\mathbb{E}[\operatorname{Var}(Y \mid X)] = \sum_x p_X(x) \sum_y (y - g(x))^2 p_{Y \mid X}(y \mid x) = \sum_{x, y} (y - g(x))^2 p_{X,Y}(x, y) = \mathbb{E}[(Y - g(X))^2]$。有密度时，把求和换成积分。这就是对$h(X, Y) = (Y - g(X))^2$的塔式法则。
2. 由@thm:total-variance，等号成立当且仅当$\mathbb{E}[\operatorname{Var}(Y \mid X)] = 0$，也就是由第1部分，当且仅当$\mathbb{E}[(Y - \mathbb{E}[Y \mid X])^2] = 0$。由@thm:markov-inequality，非负变量只在以概率1等于0时期望才是0。
:::

::: hint exr:ce-slice-limit
写出$\mathbb{P}(Y \le y, \, x \le X \le x + h) = \int_x^{x + h} F(s) \, ds$和$\mathbb{P}(x \le X \le x + h) = \int_x^{x + h} f_X(s) \, ds$。两式都除以$h$。由在$x$处的连续性，两个商分别趋于$F(x)$和$f_X(x) > 0$，并且$\frac{F(x)}{f_X(x)} = \int_{-\infty}^{y} \frac{f(x, t)}{f_X(x)} \, dt$。
:::

::: hint exr:ce-random-sum-variance
1. 对泊松分布，$\mathbb{E}[N] = \operatorname{Var}(N) = \lambda$，所以由@thm:wald-identity得$\lambda \sigma^2 + \mu^2 \lambda = \lambda \, \mathbb{E}[X_1^2]$。
2. $\{N = n\}$是$X_1 = \cdots = X_{n-1} = 0$且$X_n = 1$的事件。前$N$个指示变量之和计算的是第一个正面出现之前的反面数再加一，所以$S = 1$且$\operatorname{Var}(S) = 0$。取$\mu = \frac12$、$\sigma^2 = \frac14$、$\mathbb{E}[N] = 2$、$\operatorname{Var}(N) = 2$时，公式给出$\frac12 + \frac12 = 1$。
3. 证明用到这样一个事实：给定$N = n$时，各项仍保持原来的分布。在这里，给定$N = n$时，前$n$项是固定的。
:::

::: hint exr:ce-wald-proof
1. $\{N \ge i\}$是$\{N \le i - 1\}$的补事件，它由$X_1, \ldots, X_{i-1}$决定。这些与$X_i$独立。
2. 由第1部分可知，$\mathbb{E}[X_i \mathbf{1}_{\{N \ge i\}}] = \mu \, \mathbb{P}(N \ge i)$。将$i \le m$相加，并使用@prop:tail-formula：$\sum_{i \ge 1} \mathbb{P}(N \ge i) = \mathbb{E}[N]$。
3. $\min(N, m)$是有界停时，所以$\mathbb{E}[X_1 + \cdots + X_{\min(N, m)}] = \mu \, \mathbb{E}[\min(N, m)]$。两边都随$m$递增。右边由尾部公式，极限是$\mu \, \mathbb{E}[N]$。左边的和递增趋于$S$，其期望由单调收敛定理趋于$\mathbb{E}[S]$，此定理由N6证明。
:::

::: hint exr:ce-mean-independence
1. 这是@prop:independent-conditioning。
2. $\mathbb{E}[XY] = \mathbb{E}[X \, \mathbb{E}[Y \mid X]] = \mathbb{E}[X] \, \mathbb{E}[Y]$由@prop:ce-take-out得出。
3. $\operatorname{Cov}(X, X^2) = \mathbb{E}[X^3] - 0 = 0$，但$\mathbb{E}[Y \mid X] = X^2$不是常数。给定$Y = 1$时，$X = \pm 1$分别以概率$\frac12$取值；给定$Y = 0$时，$X = 0$。所以$\mathbb{E}[X \mid Y] = 0 = \mathbb{E}[X]$，且$X$与$Y$均值独立。
4. 在那个例子中$\mathbb{E}[Y \mid X] = 0 = \mathbb{E}[Y]$，但$\mathbb{P}(X = 0, Y = 0) = \frac13 \ne \frac13 \cdot \frac13$。
:::

::: hint exr:ce-conditional-jensen
1. 对每个满足$p_X(x) > 0$的$x$，把@thm:jensen用于服从分布$p_{Y \mid X}(\cdot \mid x)$的变量。它的均值是$g(x) = \mathbb{E}[Y \mid X = x]$，所以$\varphi(g(x)) \le \mathbb{E}[\varphi(Y) \mid X = x]$。
2. 取$\varphi(t) = t^2$和$\varphi(t) = |t|$，并使用塔式法则取期望。
3. $\mathbb{E}[Y \mid X]$是$Y$向@fig:ce-projection所作垂线的垂足，所以它的长度$\sqrt{\mathbb{E}[\mathbb{E}[Y \mid X]^2]}$不超过$Y$的长度。
:::

::: hint exr:ce-borel-kolmogorov
1. 一个角度小矩形的面积是$\cos \varphi \, d\lambda \, d\varphi$，球面的面积是$4\pi$。
2. 给定$|\Phi| < \varepsilon$时，变量$\Lambda$的密度为$\frac{1}{\sin \varepsilon} \int_{-\varepsilon}^{\varepsilon} \frac{\cos \varphi}{4\pi} \, d\varphi = \frac{1}{2\pi}$。对每个$\varepsilon$，它都是均匀分布。
3. 给定$|\Lambda| < \varepsilon$，变量$\Phi$在每个$\varepsilon$上的密度为$\frac12 \cos \varphi$，且在赤道附近权重更大。
4. 转过之后，楔形变成围绕新赤道的两个月牙形，在旧的两极处很细。它们收缩为与带状区域相同的圆，但沿圆周的宽度不同。
5. 经度装置生成带状区域和均匀分布；纬度装置生成楔形区域和密度$\frac12 \cos \varphi$。
:::
