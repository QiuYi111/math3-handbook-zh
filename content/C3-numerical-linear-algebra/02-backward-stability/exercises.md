---
title: 练习
---

::: exercise exr:bks-formats-by-hand {level=1}
使用@sec:bks-model的表格。

1. 对于半精度（$p = 11$，$e_{\min} = -14$，$e_{\max} = 15$），计算$u$，即最大的有限数和最小的正正规数。
2. 对 bfloat16（$p = 8$，$e_{\min} = -126$，$e_{\max} = 127$）做同样的处理。
3. 求两种格式分别对$70000$和$2047$存储的数值。
:::

::: exercise exr:bks-tenth {level=1}
1. 把$0.1$写成二进制，并分别求出$\operatorname{fl}(0.1)$在半精度和 bfloat16 下作为分数的值。
2. 计算两个数的相对误差，并与每种格式的$u$进行比较。
3. 在半精度下，把和舍入后，$\operatorname{fl}(0.1) + \operatorname{fl}(0.2) = \operatorname{fl}(0.3)$是否成立？请结合$0.3$附近各数之间的间隔说明。
:::

::: exercise exr:bks-variance-decimal {level=1}
用 4 位有效数字的十进制算术计算，每次运算都将其精确结果舍入到 4 位。设数据为$101$、$102$和$103$，样本方差为 1。

1. 用@eq:bks-variance的单遍公式计算方差，其中$n m^2$按$n \cdot \operatorname{fl}(m^2)$计算。
2. 用两遍算法和韦尔福德更新公式@eq:bks-welford分别计算它。
3. 计算$\kappa$的具体值（由@eq:bks-variance-kappa定义），并将三个误差分别与$\kappa u$和$\kappa^2 u$比较，其中$u = \frac12 10^{-3}$。
:::

::: exercise exr:bks-gamma-numbers {level=1}
1. 证明当$nu \le \frac12$时$\gamma_n \le 2nu$，当$nu \le 0.0099$时$\gamma_n \le 1.01\,nu$。
2. 求半精度和 bfloat16 下满足$\gamma_n < 0.1$的最大$n$。
3. 一个长度为$n = 10^4$的内积在半精度下计算。@prop:bks-dot-order保证什么？它对成对求和保证什么？
:::

::: exercise exr:bks-gamma-sharp {level=2}
@lem:bks-gamma-rules用$\gamma_n$给出$n$个因子$1 + \delta_i$的乘积的界。本题说明这个界接近实际情况。

1. 证明当$n \ge 2$且$u > 0$时$(1 + u)^n - 1 > nu$，所以界$nu$一般并不成立。
2. 证明$(1 - u)^{-n} - 1 \ge nu$，并证明当$nu < 1$时$(1 + u)^n - 1 \le (1 - u)^{-n} - 1 \le \gamma_n$。
3. 证明 $\gamma_n - \bigl( (1 - u)^{-n} - 1 \bigr) = O(n^2 u^2)$，因此该上界在一阶意义下是紧的。
:::

::: exercise exr:bks-lean-gamma-two {level=2 lean=true}
在 Lean 中、基于$\mathbb{R}$，检验@lem:bks-gamma-rules中$n = 2$的情形。第一条陈述是最大乘积$(1 + u)^2$的界。第二条把它用于两次舍入，其中$\lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le u$。

```lean
import Mathlib

theorem gamma_two (u : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1) :
    (1 + u) ^ 2 - 1 ≤ 2 * u / (1 - 2 * u) := by
  sorry

theorem two_roundings (u d₁ d₂ : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1)
    (hd₁ : |d₁| ≤ u) (hd₂ : |d₂| ≤ u) :
    |(1 + d₁) * (1 + d₂) - 1| ≤ 2 * u / (1 - 2 * u) := by
  sorry
```
:::

::: exercise exr:bks-sum-order {level=2}
设$\hat{s}$为按标准模型从左到右累加$x_1, \dots, x_n$所得的和。

1. 证明 $\lvert \hat{s} - s \rvert \le \gamma_{n - 1} \lvert x_1 \rvert + \sum_{i = 2}^{n} \gamma_{n + 1 - i} \lvert x_i \rvert$。
2. 推导可知，对于同号的数，$\lvert x_i \rvert$的递增顺序给出最小的界。
3. 在三位十进制算术中，将$1$与十个$0.004$相加，分别按两种顺序进行。将两种结果与精确和比较。
:::

::: exercise exr:bks-running-sum {level=2}
1. 将@prop:bks-running-dot的证明方法推广到从左到右累加$n$个$F$。证明$\lvert \hat{s}_n - s \rvert \le u \sum_{i = 2}^{n} \lvert \hat{s}_i \rvert$。
2. 证明这个运行上界在$u$的一阶近似下永远不会超过约$\gamma_{n - 1} \sum_i \lvert x_i \rvert$。
3. 设 $x_i = (-1)^i$ 对于 $i = 1, \dots, n$，其中 $n$ 为偶数。比较运行界与先验界。
:::

::: exercise exr:bks-mixed-example {level=2}
设$f(x) = (x, x + 1)$将$\mathbb{R}$映射到$\mathbb{R}^2$，并让算法返回$\hat{y} = (x, \operatorname{fl}(x + 1))$。

1. 证明该算法在@def:bks-mixed-stable意义下关于$\infty$-范数是混合前向-后向稳定的。
2. 证明它不是向后稳定的：对于双精度下的$x = 2^{-60}$，没有任何$\tilde{x}$能产生$f(\tilde{x}) = \hat{y}$。
3. 该算法是前向稳定的吗？计算$\kappa_f(x)$在@eq:bks-kappa-jacobian的$\infty$-范数下的值。
:::

::: exercise exr:bks-stochastic-mean {level=2}
设 $x$ 位于 $F$ 的两个相邻数 $a < b$ 之间，且 $\operatorname{sr}(x)$ 以概率 $(x - a)/(b - a)$ 取 $b$，否则取 $a$，如 @sec:bks-precision 所示。

1. 证明$\operatorname{E}[\operatorname{sr}(x)] = x$，且$\operatorname{sr}(x)$的方差不超过$(x - a)(b - x) \le (b - a)^2/4$。
2. 证明$\lvert \operatorname{sr}(x) - x \rvert \le 2u \lvert x \rvert$，因此随机舍入满足标准模型，其中$2u$代替$u$。
3. 一个由一组成的和已达到$s = 2048$的半精度值。求$\operatorname{sr}(2049) = 2050$的概率，以及和首次超过2048所需的期望步数。
:::

::: exercise exr:bks-eta-by-hand {level=2}
设$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$，$b = (3, 2)$和$y = (1.01, 0.99)$，因此解为$x = (1, 1)$。

1. 计算 $r = b - Ay$、$\eta(y)$在 $\infty$-范数下的值以及 $\omega(y)$。
2. 求出$\Delta A$和$\Delta b$，利用$(A + \Delta A) y = b + \Delta b$达到$\omega(y)$，如同@thm:bks-oettli-prager的证明所示。
3. 计算前向误差，并与界限 @eq:bks-eta-forward 和 @eq:bks-omega-forward 进行比较。
:::

::: exercise exr:bks-triangular-two {level=2}
设$T = \begin{bmatrix} t_{11} & 0 \\ t_{21} & t_{22} \end{bmatrix}$，并在标准模型下用前向代入法求解$Tx = b$。

1. 证明存在$(T + \Delta T) \hat{x} = b$，使得$\lvert \Delta t_{11} \rvert \le \gamma_1 \lvert t_{11} \rvert$、$\lvert \Delta t_{21} \rvert \le \gamma_1 \lvert t_{21} \rvert$和$\lvert \Delta t_{22} \rvert \le \gamma_2 \lvert t_{22} \rvert$成立。
2. 如果电脑用 FMA 计算$b_2 - t_{21} \hat{x}_1$，那么因子$t_{21}$去了哪里？
3. 推导$\omega_{\lvert T \rvert, 0}(\hat{x}) \le \gamma_2$，并与@eq:bks-triangular-backward比较。
:::

::: exercise exr:bks-eigen-backward {level=3}
设 $A$为 $n \times n$，$y \ne 0$是一个向量，$\lambda$是一个数，且设 $r = \lambda y - Ay$。使用 2-范数。

1. 证明 $\min \{ \lVert \Delta A \rVert_2 : (A + \Delta A) y = \lambda y \} = \lVert r \rVert_2 / \lVert y \rVert_2$，并找出一个秩为一的 $\Delta A$，使其达到该值。
2. 对于固定的$y$，使此反向误差最小的$\lambda$是瑞利商$y^* A y / y^* y$。
3. 将第一部分与系统$(A - \lambda I) y = 0$中的@thm:bks-rigal-gaches关联起来，结合$f = 0$和$\lVert E \rVert_2 = 1$。
:::

::: exercise exr:bks-blocked-dot {level=3}
计算$n = kb$，并在$k$个长度为$b$的块中计算$x^{\mathsf T} y$。每个块的和从左到右进行，且$k$个块的和从左到右相加。

1. 证明 $\lvert \hat{s} - s \rvert \le \gamma_{b + k - 1} \lvert x \rvert^{\mathsf T} \lvert y \rvert$。
2. 证明$b \approx \sqrt n$使$b + k - 1$最小，约为$2\sqrt n$。
3. 比较常数$n$、$2\sqrt n$和$\lceil \log_2 n \rceil + 1$在$n = 10^6$中的情况。哪一个常数@fig:bks-dot-error表示发生的误差？
:::

::: exercise exr:bks-kahan-determinant {level=3}
卡恩算法用一个融合乘加（FMA）计算$x = ad - bc$：$w = \operatorname{fl}(bc)$，$e = \operatorname{fma}(-b, c, w)$，$f = \operatorname{fma}(a, d, -w)$和$\hat{x} = \operatorname{fl}(f + e)$。

1. 假设乘积的误差$w - bc$存在于$F$中，当不发生下溢时此式成立。证明$e = w - bc$恰好成立。
2. 证明 $\lvert \hat{x} - x \rvert \le (2u + u^2) \lvert x \rvert + u^2 (1 + u) \lvert bc \rvert$。
3. 在双精度下，设$a = 1 + 2^{-30}$、$d = 1 - 2^{-30}$和$b = c = 1$。计算朴素结果$\operatorname{fl}(\operatorname{fl}(ad) - \operatorname{fl}(bc))$以及卡恩算法的结果。
:::

::: exercise exr:bks-chebyshev-bound {level=3}
设$\delta_1, \dots, \delta_n$相互独立，均值为 0，且$\lvert \delta_i \rvert \le u$。

1. 证明 $\operatorname{E}\bigl[ (\sum_i \delta_i)^2 \bigr] \le n u^2$。
2. 利用切比雪夫不等式证明：$\lvert \sum_i \delta_i \rvert \le \lambda \sqrt n \, u$以至少$1 - 1/\lambda^2$的概率成立。
3. 比较$\lambda = 10$中的失败概率与@prop:bks-probabilistic中的失败概率。为何第二个情形需要超过方差？
:::

::: exercise exr:bks-chan-variance {level=4 source=chan1983}
第一次遍历返回均值 $\hat{m} = m (1 + \varepsilon)$。证明两遍算法返回 $\hat{S}$ 与
$$ \frac{\lvert \hat{S} - S_n \rvert}{S_n} \le \gamma_{n + 2} + \frac{n m^2 \varepsilon^2}{S_n} (1 + \gamma_{n + 2}) . $$
对于同号数据，$\lvert \varepsilon \rvert \le \gamma_n$成立，且最后一项至多约为$n^2 \kappa^2 u^2$，其中$\kappa$是归一化条件数的@eq:bks-variance-kappa。然后阅读：陈、戈卢布和莱文奎（Chan、Golub 和 LeVeque）说明单遍公式的误差界约为$\kappa^2 u$，韦尔福德更新的误差界约为$\kappa u$；以及修正项如何改进两遍算法。
:::

::: exercise exr:bks-strassen-error {level=4 source=higham2002}
证明@prop:bks-strassen。采用斯特拉森方法的一层迭代，对七个乘积项和十八个加法运算在最大范数下的误差进行界估计。然后像高哈姆《数值线性代数》第23章中所述，求解该递推关系中的常数。说明经典方法在此范数下得到的常数为$n^2$，并解释为何斯特拉森方法不存在形式为$\lvert C - \hat{C} \rvert \le c_n u \lvert A \rvert \, \lvert B \rvert$的界。
:::

::: exercise exr:bks-harmonic-compute {level=2 compute=true}
使用包`examples/C3/fpa`中的`Round`和`RoundStochastic`。

1. 在半精度下，将$1/k$加上$k = 1, \dots, 10^4$，对每一项和每一个部分和均四舍五入到最近值。找出第一个$k$，使得和不再变化，并给出最终的和。
2. 对五个种子使用随机舍入法。将结果与$H_{10^4} \approx 9.7876$进行比较。
3. 解释：就近舍入求和为何停止变化，并用求和值附近各半精度数之间的间距来说明。
:::

## 讨论

- 一位同事说：“我的解的残差是$10^{-15}$，因此该解精确到15位数字。” 与@thm:bks-rigal-gaches、@eq:bks-eta-forward以及$\varepsilon$族的@fig:bks-oettli-prager进行讨论。
- 逆向误差分析将算法的误差归咎于数据。在什么情况下这种观点是公平的？在什么情况下数据并不应承担误差责任？结合@fig:bks-backward-forward和@prop:bks-outer-product讨论。
- 最坏情况界$\gamma_n$按$n$增长，但@fig:bks-dot-error的误差按$\sqrt n$增长。程序库应报告最坏情况界、实时误差界，还是概率界？
- 小项目：编写一个 Go 程序，用单精度进行 LU 分解求解$Ax = b$，并用双精度对结果进行迭代修正，如第三章所述。使用函数`examples/C3/fpa`测量每轮迭代的$\eta$和$\omega$，找出修正失效时的$\kappa_\infty(A)$大小。
