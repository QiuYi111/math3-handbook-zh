---
title: 答案与解法
---

## 自我检测

::: answer chk:jll-opening
1. 位图的每个像素是 0 或 1，所以$x - y$的每一项是$-1$，取值为 0 或 1。它的平方在像素不同的位置等于 1，而$\lVert x - y \rVert^2$把这些平方加起来。
2. 一个线性映射满足$f(x) - f(y) = f(x - y)$。所以像点的平方距离等于$f(x - y)$的平方长度，其平均值等于$\lVert x - y \rVert^2$。
3. 两个得分之差是$x - y$在前$k$个主方向张成空间上的正交投影，以标准正交基表示。正交投影永远不会使向量变长。两个点都减去均值，因此在$x - y$中相互抵消。
:::

::: answer chk:jll-subgaussian
1. $\operatorname{E} e^{tX} = \frac12 e^t + \frac12 e^{-t} = \cosh t$。这个变量落在$[-1, 1]$内，所以由@prop:jll-gaussian-bounded得到界的近似值$2^2/4 = 1$。变量$3X$落在$[-3, 3]$内，由该命题得到$6^2/4 = 9$，它也等于$3^2 \cdot 1$。
2. 一般不成立。$X + X = 2X$落在$\operatorname{subG}(4\sigma^2)$内，而对随机符号来说，更小的界并不成立（@exr:jll-independence）。两项不独立。
3. $P(\lvert S - 50 \rvert \ge 20) \le 2 e^{-2 \cdot 400/100} = 2 e^{-8}$，大约是$6.7 \cdot 10^{-4}$。
:::

::: answer chk:jll-norm
1. 由@eq:jll-chi，$\lVert f(x) \rVert^2 = \lVert x \rVert^2 Q/k$，其中$Q \sim \chi^2(k)$。因此均值为$\lVert x \rVert^2$，方差为$\lVert x \rVert^4 \cdot 2k/k^2 = 2 \lVert x \rVert^4 / k$。
2. 这个界是1.318，大于1，但任何概率都不超过1。
3. $(r^{\mathsf T} x)^2 = (r_1 + r_2)^2$在两个符号相同时等于4，不相同时等于0，两种情况各以概率$\frac12$出现。因此$\operatorname{E} (r^{\mathsf T} x)^2 = 2 = \lVert x \rVert^2$，且$\operatorname{E} \lVert Rx \rVert^2 / k = 2$。
:::

::: answer chk:jll-lemma
1. 满足$x_i = x_j$的一对点对每个$f$都满足@eq:jll-keep，此时$0 \le 0 \le 0$成立，所以永远不会失败。证明用到$f(x_i) - f(x_j) = f(x_i - x_j)$的线性性质，这就把关于一对点的问题变成关于一个固定向量的问题。
2. 由于$\ln n^2 = 2 \ln n$，右边变为原来的两倍。当$\varepsilon = 0.25$时，分母是$\frac1{32} - \frac1{192} = \frac5{192}$，而不是$\frac1{12}$。所以右边乘以因子$\frac{192}{60} = 3.2$。
3. 当$48 \ln n < 1024$时，也就是$n < e^{64/3}$，大约是$1.8 \cdot 10^9$。
:::

::: answer chk:jll-subspace
1. 把$v$换成$cv$时，@eq:jll-embedding的两边都乘以$c^2$。因此，只要不等式对$v / \lVert v \rVert$成立，就对$v \ne 0$成立；并且它对$v = 0$也成立。
2. 两个点相距 2。当$\rho \le 2$时，$\rho$-网必须包含这两个点；当$\rho > 2$时，一个点就够了。界$1 + 2/\rho$至少为 2，当且仅当$\rho \le 2$。
3. $GU$的第$i$行是$g_i^{\mathsf T} U$，其中$g_i$是$G$的第$i$行。它的第$j$个元素是$g_i^{\mathsf T} u_j$，由@thm:normal-affine可知它服从均值为 0、方差为$\lVert u_j \rVert^2 = 1$的正态分布。同一行的两个元素协方差为$u_j^{\mathsf T} u_l = 0$，而元素互不相关的联合正态向量其元素相互独立。不同的行相互独立。
:::

::: answer chk:jll-sketch
1. $Xb - y = [X \ y] \begin{bmatrix} b \\ -1 \end{bmatrix}$是$[X \ y]$各列的线性组合。
2. 对每个$b$，该因子都使$\lVert S(Xb - y) \rVert$乘以$1/\sqrt{m}$。正的因子不会改变哪个$b$使其最小。
3. 平方比至多为$(1 + 0.5)/(1 - 0.5) = 3$，因此范数之比至多为$\sqrt{3}$。
:::

::: answer chk:jll-randomized
1. $A \Omega$的第$i$行是$a_i^{\mathsf T} \Omega = (\Omega^{\mathsf T} a_i)^{\mathsf T}$。矩阵$\Omega^{\mathsf T}$是$\ell \times n$矩阵，元素是相互独立的标准正态随机变量，并且对所有行都相同。所以每一行都是$a_i$在一次高斯随机投影下的像，不带因子$1/\sqrt{\ell}$。
2. 中间不等式，$\lVert f(x_i) - f(x_{j'}) \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2$。
3. 许多位图的平方距离相等。这时 10 个最近邻的索引集合不唯一，凡是与第 10 近的点距离相同的邻点，都和这 10 个点一样近。
:::

## 习题解答

::: solution exr:jll-mean-variance
由@eq:jll-chi，$\lVert f(x) \rVert^2 = \lVert x \rVert^2 Q / k$，其中$Q \sim \chi^2(k)$；而$Q$的均值为$k$，方差为$2k$（@prop:sdist-chi-squared-mgf）。所以
$$ \operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2 , \qquad \operatorname{Var} \lVert f(x) \rVert^2 = \frac{\lVert x \rVert^4}{k^2} \cdot 2k = \frac{2 \lVert x \rVert^4}{k} . $$
这个比值的标准差是$\sqrt{2/k}$，当$k \ge 200$时不超过 0.1。
:::

::: solution exr:jll-million
当$\varepsilon = 0.1$时，分母是$\frac{1}{200} - \frac{1}{3000} = \frac{7}{1500}$，且$4 \ln 10^6 = 24 \ln 10$。所以$k \ge 24 \ln 10 \cdot \frac{1500}{7} = 11841.9$，需要 11842 行。当$\varepsilon = 0.2$时，分母是$\frac{13}{750}$，且$k \ge 24 \ln 10 \cdot \frac{750}{13} = 3188.2$，所以需要 3189 行。当$n = 10^9$、$\varepsilon = 0.1$时，$4 \ln n = 36 \ln 10$，得到$k \ge 17762.8$，需要 17763 行。点数增加一千倍，行数只需再多一半。失真缩小一半，所需行数却增加三倍多。
:::

::: solution exr:jll-sign-proxy
$\operatorname{E} X = 0$和$\operatorname{E} e^{tX} = \cosh t$。这两个级数是
$$ \cosh t = \sum_{j \ge 0} \frac{t^{2j}}{(2j)!} , \qquad e^{t^2/2} = \sum_{j \ge 0} \frac{t^{2j}}{2^j \, j!} . $$
乘积$(2j)!$含有$j$个偶数因子$2, 4, \dots, 2j$，它们的乘积是$2^j j!$。所以$(2j)! \ge 2^j j!$，第一个级数的每一项都不超过第二个级数的对应项，并且$\cosh t \le e^{t^2/2}$。
:::

::: solution exr:jll-uniform-proxy
1. $\operatorname{E} e^{tU} = \frac12 \int_{-1}^1 e^{tu} \, du = \frac{e^t - e^{-t}}{2t} = \frac{\sinh t}{t}$.
2. 这两个级数是
$$ \frac{\sinh t}{t} = \sum_{j \ge 0} \frac{t^{2j}}{(2j + 1)!} , \qquad e^{t^2/6} = \sum_{j \ge 0} \frac{t^{2j}}{6^j \, j!} . $$
我们要证明$(2j + 1)! \ge 6^j j!$。当$j = 0$时，两边都等于 1。从$j$到$j + 1$，左边多乘因子$(2j + 2)(2j + 3) = 2(j + 1)(2j + 3)$，右边多乘因子$6(j + 1)$；由于$2j + 3 \ge 3$，右边的因子不比左边的大。所有项都非负，所以$\sinh(t)/t \le e^{t^2/6}$。取$\operatorname{E} U = 0$，即得$U \in \operatorname{subG}(\frac13)$。
3. 由@exr:jll-variance-proxy，每个界至少为$\operatorname{Var} U = \frac13$。
:::

::: solution exr:jll-coins
每次投掷的结果都在$[0, 1]$内，所以$\sum_i (b_i - a_i)^2 = 1000$，而@eq:jll-hoeffding的两个尾概率给出
$$ P(\lvert S - 500 \rvert \ge s) \le 2 e^{-2 s^2 / 1000} = 2 e^{-s^2/500} . $$
当$s = 50$时，界为$2 e^{-5} = 0.0135$。当$s^2 \ge 500 \ln 200$时，界不超过 0.01，即$s \ge 51.47$，所以最小的整数是$s = 52$。$S$的标准差是$\sqrt{250}$，52 在 3 到 4 个标准差之间。
:::

::: solution exr:jll-variance-proxy
在$t$和$-t$处对@eq:jll-subgaussian取界，得到$\operatorname{E} e^{\lvert tX \rvert} \le \operatorname{E} e^{tX} + \operatorname{E} e^{-tX} < \infty$。因此矩生成函数在 0 附近有限，并且
$$ \operatorname{E} e^{tX} = 1 + t \operatorname{E} X + \frac{t^2}{2} \operatorname{E} X^2 + o(t^2) , \qquad e^{\sigma^2 t^2 / 2} = 1 + \frac{\sigma^2 t^2}{2} + o(t^2) . $$
若$\operatorname{E} X = \mu \ne 0$，则当$t$很小、且与$\mu$同号时，左边是$1 + t\mu + o(t)$，大于右边。所以@eq:jll-subgaussian迫使$\mu = 0$。然后两边减 1，除以$t^2$，再令$t \to 0$：$\operatorname{E} X^2 \le \sigma^2$。由于均值为 0，这就是方差。
:::

::: solution exr:jll-tail-moments
$$ \operatorname{E} X^2 = \int_0^\infty 2s \, P(\lvert X \rvert \ge s) \, ds \le \int_0^\infty 4s \, e^{-s^2/2} \, ds = \Big[ -4 e^{-s^2/2} \Big]_0^\infty = 4 . $$
@exr:jll-variance-proxy给出了更优的界限$\operatorname{E} X^2 \le 1$。尾部界限因忽略了矩生成函数而损失了一个因子。
:::

::: solution exr:jll-independence
1. 由@prop:jll-gaussian-bounded可知，随机符号属于$\operatorname{subG}(1)$；再由@thm:jll-subgaussian-sum，取$a_1 = a_2 = 1$，得到$X + X' \in \operatorname{subG}(2)$。
2. $\operatorname{E} e^{2tX} = \frac12 (e^{2t} + e^{-2t}) = \cosh 2t$。级数给出
$$ \cosh 2t - e^{t^2} = (1 + 2t^2 + O(t^4)) - (1 + t^2 + O(t^4)) = t^2 + O(t^4) , $$
对于小的$t \ne 0$而言，其值为正。因此@eq:jll-subgaussian在$\sigma^2 = 2$处不成立。
3. 方差代理 4：由缩放得$2X \in \operatorname{subG}(4)$，且$\operatorname{Var} 2X = 4$，所以由@exr:jll-variance-proxy可知，更小的方差代理都不成立。
:::

::: solution exr:jll-signs-mean
对一行$r$，设$Y = (r^{\mathsf T} x)^2 = \sum_j x_j^2 + 2 \sum_{j < l} r_j r_l x_j x_l$。每个乘积$r_j r_l$（其中$j < l$）都是一个随机符号。不同配对的两个这样的乘积互不相关，因为当两对不相同时，$\operatorname{E} r_j r_l r_{j'} r_{l'} = 0$。所以$\operatorname{E} Y = \lVert x \rVert^2$，并且
$$ \operatorname{Var} Y = 4 \sum_{j < l} x_j^2 x_l^2 = 2 \Big( \lVert x \rVert^4 - \sum_j x_j^4 \Big) . $$
$k$行相互独立，因此$\lVert Rx \rVert^2 / k$的均值为$\lVert x \rVert^2$，方差为$\operatorname{Var} Y / k$。它总是不大于高斯方差$2 \lVert x \rVert^4 / k$。它等于 0 当且仅当$\sum_j x_j^4 = \lVert x \rVert^4$，即$x$至多有一个非零分量。此时，对每个$R$，都有$\lVert Rx \rVert^2 = k \lVert x \rVert^2$。
:::

::: solution exr:jll-inner-products
由线性性质，$f(x)^{\mathsf T} f(y) = \frac14 (\lVert f(x + y) \rVert^2 - \lVert f(x - y) \rVert^2)$。减去$x^{\mathsf T} y = \frac14 (\lVert x + y \rVert^2 - \lVert x - y \rVert^2)$：
$$ \lvert f(x)^{\mathsf T} f(y) - x^{\mathsf T} y \rvert \le \frac{\varepsilon}{4} \big( \lVert x + y \rVert^2 + \lVert x - y \rVert^2 \big) = \frac{\varepsilon}{4} \big( 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 \big) . $$
将@thm:jll-lemma应用于$2n$个点$x_1, \dots, x_n, -x_1, \dots, -x_n$。它们的差值包括$x_i - x_j$和$x_i + x_j$。对于单位向量，误差最多为$\varepsilon$，其中$\ln (2n)$代替$\ln n$出现在@eq:jll-bound中。
:::

::: solution exr:jll-lean-mgf
Mathlib 中的引理`mgf_id_gaussianReal`指出，`gaussianReal μ v`的矩生成函数是函数`fun t => Real.exp (μ * t + v * t ^ 2 / 2)`。因此，一次重写即可完成第一个目标。对于标准正态分布，这次重写留下`Real.exp (0 * t + 1 * t ^ 2 / 2) = Real.exp (t ^ 2 / 2)`，其中把`v`转换为实数。然后`simp`去掉因子 0 和 1。

```lean
import Mathlib.Probability.Distributions.Gaussian.Real

open ProbabilityTheory

theorem jll_mgf_normal (μ : ℝ) (v : NNReal) (t : ℝ) :
    mgf id (gaussianReal μ v) t = Real.exp (μ * t + v * t ^ 2 / 2) := by
  rw [mgf_id_gaussianReal]

theorem jll_mgf_std_normal (t : ℝ) :
    mgf id (gaussianReal 0 1) t = Real.exp (t ^ 2 / 2) := by
  rw [mgf_id_gaussianReal]
  simp
```
:::

::: solution exr:jll-chi-best
1. 设$\varphi(\lambda) = -\lambda (1 + \varepsilon) k - \frac{k}{2} \ln (1 - 2\lambda)$为上界的对数。则$\varphi'(\lambda) = -(1 + \varepsilon) k + k/(1 - 2\lambda)$和$\varphi''(\lambda) = 2k/(1 - 2\lambda)^2 > 0$。因此$\varphi$是凸函数，其最小值在$1 - 2\lambda = 1/(1 + \varepsilon)$处取得，即$\lambda = \varepsilon / (2(1 + \varepsilon))$处。此时$\varphi = -\frac{k}{2} (\varepsilon - \ln (1 + \varepsilon))$，即@eq:jll-chi-upper。
2. 对$\lambda > 0$设$\psi(\lambda) = \lambda (1 - \varepsilon) k - \frac{k}{2} \ln (1 + 2\lambda)$。它是凸函数，且由$\psi'(\lambda) = 0$可得$1 + 2\lambda = 1/(1 - \varepsilon)$，因此$\lambda = \varepsilon/(2(1 - \varepsilon))$和$\psi = \frac{k}{2} (\varepsilon + \ln (1 - \varepsilon))$。
3. 当$\varepsilon + \ln (1 - \varepsilon) \le -(\varepsilon - \ln (1 + \varepsilon))$时，下界较小，即当$\ln \frac{1 + \varepsilon}{1 - \varepsilon} \ge 2\varepsilon$时。这成立，因为$\ln \frac{1 + \varepsilon}{1 - \varepsilon} = 2 \sum_{j \ge 0} \frac{\varepsilon^{2j+1}}{2j+1}$，且级数中每一项都为正。由@thm:jll-chi-squared的证明可知，下指数的绝对值至多为$-\varepsilon^2/2$。上指数$\varepsilon - \ln(1 + \varepsilon)$小于$\varepsilon^2/2$，因为当$\varepsilon > 0$时，有$\ln(1 + \varepsilon) > \varepsilon - \varepsilon^2/2$。因此，上尾需要三次项。
:::

::: solution exr:jll-beta
取新的$k$后，$k (\varepsilon^2/2 - \varepsilon^3/3)/2 \ge (2 + \beta) \ln n$。因此一对以至多$2 e^{-(2 + \beta) \ln n} = 2 n^{-2-\beta}$的概率失败。由并集界限，某一对失败的概率至多为
$$ \frac{n (n - 1)}{2} \cdot 2 n^{-2-\beta} < n^{-\beta} . $$
对于位图，取$\beta = 1$，右侧为$\frac{6}{4}$乘以$359.706$，即 539.56，所以取 540 行。
:::

::: solution exr:jll-net-lower
1. 开球$B(t, \rho)$（$t \in T$）覆盖$B$。因此它们的体积之和至少为$B$的体积：$\lvert T \rvert c_d \rho^d \ge c_d$，从而$\lvert T \rvert \ge \rho^{-d}$。
2. 取一个极大分离集$T \subseteq B$，与@thm:jll-net的证明中一样。若某个$y \in B$对所有$t \in T$都有$\lVert y - t \rVert \ge \rho$，就可以把$y$加入$T$。因此$\rho$是一个$T$-网。球$B(t, \rho/2)$两两不交，且都包含在$B(0, 1 + \rho/2)$中，由体积可得$\lvert T \rvert \le (1 + 2/\rho)^d$。
3. 最小规模介于$(1/\rho)^d$与$(1 + 2/\rho)^d$之间。当$\rho < 1$时，两端都是大于 1 的数的幂，因此都随$d$指数增长。
:::

::: solution exr:jll-sketch-coefficients
1. $X \tilde b - y = X (\tilde b - \hat b) + \hat r$。由正规方程（@thm:normal-equations），$X^{\mathsf T} \hat r = 0$，所以对每个$c$有$(Xc)^{\mathsf T} \hat r = c^{\mathsf T} X^{\mathsf T} \hat r = 0$。由勾股定理即得该恒等式。
2. 由@eq:jll-sketch及第一部分，得$\lVert X (\tilde b - \hat b) \rVert^2 \le \big( \frac{1 + \varepsilon}{1 - \varepsilon} - 1 \big) \lVert \hat r \rVert^2 = \frac{2\varepsilon}{1 - \varepsilon} \lVert \hat r \rVert^2$。
3. 设$\sigma_p$为$X$的最小奇异值。则$\lVert Xc \rVert \ge \sigma_p \lVert c \rVert$，所以
$$ \lVert \tilde b - \hat b \rVert \le \frac{1}{\sigma_p} \sqrt{\frac{2\varepsilon}{1 - \varepsilon}} \, \lVert \hat r \rVert . $$
当$X$病态严重时，$\sigma_p$很小。沿$\sigma_p$的右奇异向量改变$b$，对$Xb$影响很小，因此残差几乎察觉不到，系数可以大幅变动。
:::

::: solution exr:jll-random-subspace
1. 设$Q_1 = g_1^2 + \dots + g_k^2$和$Q_2 = g_{k+1}^2 + \dots + g_d^2$。它们相互独立，分布律分别为$\chi^2(k)$和$\chi^2(d - k)$，且满足$\lVert g \rVert^2 = Q_1 + Q_2$，因此有$L = Q_1/(Q_1 + Q_2)$。由对称性可知，数值$\operatorname{E} y_i^2$相等，其和为$\operatorname{E} \lVert y \rVert^2 = 1$。所以每个数值为$1/d$，从而有$\operatorname{E} L = k/d$。
2. 然后 $L = Q_1 / (Q_1 + Q_2) \le (1 + a) k / ((1 - a) d)$。
3. 设$a = \varepsilon / (2 + \varepsilon)$，$h(a) = a^2/2 - a^3/3$。若$L > (1 + \varepsilon) k/d$，则$Q_1 > (1 + a) k$或$Q_1 + Q_2 < (1 - a) d$。由于$Q_1 + Q_2 \sim \chi^2(d)$且$d \ge k$，由@thm:jll-chi-squared和并集界限得到
$$ P\big( L > (1 + \varepsilon) k/d \big) \le e^{-k h(a)/2} + e^{-d h(a)/2} \le 2 e^{-k h(a)/2} . $$
对于下尾，设 $a' = \varepsilon/(2 - \varepsilon)$，因此 $(1 - a')/(1 + a') = 1 - \varepsilon$。事件 $L < (1 - \varepsilon) k/d$需要 $Q_1 < (1 - a') k$或$Q_1 + Q_2 > (1 + a') d$，其概率至多为 $2 e^{-k h(a')/2}$。由于 $a \le a'$且$h$在 $(0, 1)$上单调递增，两尾的概率均不超过 $2 e^{-k h(a)/2}$。
4. 对满足$x_i \ne x_j$的一对，令$u = (x_i - x_j) / \lVert x_i - x_j \rVert$。则$\lVert \sqrt{d/k} \, P u \rVert^2$服从$(d/k) L$的分布，因此这对以至多$4 e^{-k h(a)/2}$的概率失败。若$k \ge (4 \ln n + 2 \ln 2) / h(\varepsilon/(2 + \varepsilon))$，此概率至多为$2/n^2$，对所有对应用并集界限，成功概率至少为$1/n$，与@thm:jll-lemma中一样。当$\varepsilon$很小时，$h(\varepsilon/(2 + \varepsilon))$接近$\varepsilon^2/8$，因此这个简单证明所需的行数约为@eq:jll-bound所要求的四倍。Dasgupta 和 Gupta 直接给出了$L$的分布界，没有损失这个因子 [@dasgupta2003]。
:::

::: solution exr:jll-achlioptas
1. 根据多项式定理，$(r^{\mathsf T} x)^{2q}$是若干项$c_\alpha \prod_j (r_j x_j)^{\alpha_j}$的和，包含$c_\alpha > 0$和$\sum_j \alpha_j = 2q$，且$(g^{\mathsf T} x)^{2q}$与$g$中将$r$替换后具有相同的项。由独立性可知，每一项的期望为$c_\alpha \prod_j x_j^{\alpha_j} \operatorname{E} r_j^{\alpha_j}$。若某些$\alpha_j$为奇数，则$\operatorname{E} r_j^{\alpha_j} = \operatorname{E} g_j^{\alpha_j} = 0$。若所有项均为偶数，则$\prod_j x_j^{\alpha_j} \ge 0$和$\operatorname{E} r_j^{\alpha_j} = 1 \le \operatorname{E} g_j^{\alpha_j}$。因此，对于$r$每一项至多不超过$g$对应的项。
2. 对$t \ge 0$，$e^{tY} = \sum_q t^q Y^q / q!$的各项非负，所以第 1 部分给出$\operatorname{E} e^{tY} \le \operatorname{E} e^{t (g^{\mathsf T} x)^2}$。变量$g^{\mathsf T} x$是标准正态变量（@thm:normal-affine），因此它的平方服从$\chi^2(1)$的分布，右端为$(1 - 2t)^{-1/2}$。$R$的行相互独立，所以$\operatorname{E} e^{t \lVert Rx \rVert^2} \le (1 - 2t)^{-k/2}$，且@thm:jll-chi-squared上尾的证明无需改动即适用。
3. $Y$的交叉项均值为 0，因此$\operatorname{E} Y = \lVert x \rVert^2 = 1$，再有第 1 部分得$\operatorname{E} Y^2 \le \operatorname{E} (g^{\mathsf T} x)^4 = 3$。所以$\operatorname{E} e^{-\lambda Y} \le 1 - \lambda + \frac32 \lambda^2$。如下尾的证明那样，对$e^{-\lambda \lVert Rx \rVert^2}$用 Markov 不等式，得到
$$ P\big( \lVert Rx \rVert^2 \le (1 - \varepsilon) k \big) \le e^{\lambda (1 - \varepsilon) k} \big( \operatorname{E} e^{-\lambda Y} \big)^k \le \Big( e^{\lambda (1 - \varepsilon)} \big( 1 - \lambda + \tfrac32 \lambda^2 \big) \Big)^k . $$
4. 两条尾部现在最多都是 $e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2}$，因此 @eq:jll-one-vector 对于 $Rx/\sqrt{k}$ 成立，对每个 $x$ 在归一化到长度为 1 后都成立。@exr:jll-beta 的证明则给出成功概率 $1 - n^{-\beta}$。
:::

::: hint exr:jll-bitmaps-draws
每个种子用一个 400 行的矩阵，并对每个$k$取其前$k$行，正如函数`Extremes`所做。失真取$1 - \min r_{ij}$与$\max r_{ij} - 1$中的较大者。每个种子在每个$k$都需要全部 1613706 对，因此要逐行更新平方距离，正如`Recall`所做。
:::
