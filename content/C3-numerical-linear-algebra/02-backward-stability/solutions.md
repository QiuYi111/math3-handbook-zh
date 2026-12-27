---
title: 答案与解法
---

## 自我检测

::: answer chk:bks-opening
1. $m_1 = 4$和$S_1 = 0$。对于$x_2 = 7$：$d_2 = 3$，$m_2 = 5.5$和$S_2 = 3 \cdot 1.5 = 4.5$。对于$x_3 = 13$：$d_3 = 7.5$，$m_3 = 8$和$S_3 = 4.5 + 7.5 \cdot 5 = 42$。对于$x_4 = 16$：$d_4 = 8$，$m_4 = 10$和$S_4 = 42 + 8 \cdot 6 = 90$。
2. $S_4 = 90$ 和 $n m^2 = 4 (10^8 + 10)^2$，所以 $\kappa = \sqrt{1 + 4 (10^8 + 10)^2 / 90} \approx 2.108 \cdot 10^7$。
3. 方差仅取决于偏差 $x_i - m$，平移不会改变这些偏差。条件数通过 $n m^2 / S_n$依赖于均值，平移会改变均值。
:::

::: answer chk:bks-model
1. $u = 2^{-4} = 0.0625$。最大的数是$(2 - 2^{-3}) \cdot 2^3 = 15$，最小的正规格化数是$2^{-2} = 0.25$。
2. 在$2^{11}$与$2^{12}$之间相差为2。因此$2049$是$2048$与$2050$之间的平局，且四舍五入为$2048$，其最后一位是0。$2050$位于格式中。$2051$是$2050$与$2052$之间的平局，且四舍五入为$2052$。平局出现在$2049$和$2051$。
3. @lem:bks-gamma-rules的第2部分给出$(1 + \theta_2)(1 + \theta_3) = 1 + \theta_5$，然后得到$(1 + \theta_5)/(1 + \theta_1) = 1 + \theta_6$。所以$\lvert \theta_6 \rvert \le \gamma_6 = 6/(2048 - 6) \approx 2.94 \cdot 10^{-3}$。
:::

::: answer chk:bks-products
1. 前两项通过了全部7次加法，而第$i \ge 2$项只通过了$9 - i$次，因此各项经过的加法次数为$7, 7, 6, 5, 4, 3, 2, 1$。在内积中，最后一项得到常数$\gamma_2$，因为它的乘法和加法各贡献一个因子。在普通求和中，它得到$\gamma_1$。
2. $\lvert A \rvert \, \lvert B \rvert = 2 - 10^{-8}$ 和 $AB = 10^{-8}$。因此 @eq:bks-matmul 允许相对误差 $\gamma_2 (2 - 10^{-8})/10^{-8} \approx 4 \cdot 10^8 u \approx 4.4 \cdot 10^{-8}$。
3. $(256/32)^{\log_2 12} = 12^3 = 1728$和$32^2 + 5 \cdot 32 = 1184$，所以方括号内的值为$1728 \cdot 1184 - 5 \cdot 256 = 2\,044\,672$。经典方法的常数是$256^2 = 65\,536$。
:::

::: answer chk:bks-stability
1. $J = \begin{bmatrix} 1 & -1 \end{bmatrix}$作为从$\infty$-范数到$\mathbb{R}$上的映射，其算子范数为2。取$\lVert x \rVert_\infty = 1$和$f(x) = 10^{-6}$，可得$\kappa = 2 \cdot 10^6$。
2. $\operatorname{fl}(x_1 + x_2) = x_1 (1 + \delta) + x_2 (1 + \delta) = f(x + \Delta x)$与$\Delta x = \delta x$相乘，得到$\varepsilon = u$和$\Delta y = 0$。由于$f$是线性的，常数$C$为0，定理给出相对误差界$\kappa u$，其中$\kappa = 2 \lVert x \rVert_\infty / \lvert x_1 + x_2 \rvert$。真正的相对误差是$\lvert \delta \rvert \le u$。因此，当$x_1$和$x_2$符号相反时，这个界是悲观的。
3. 是的：$\det \hat{A} = -2^{-104} \ne 0$。从$\hat{A}$到秩至多为一的矩阵的距离是$\sigma_2(\hat{A}) = \lvert \det \hat{A} \rvert / \sigma_1(\hat{A}) \approx 2^{-105}$，因为$\sigma_1(\hat{A}) \approx 2$。所以，一个秩一矩阵与$\hat{A}$相差约$2^{-105}$，但后向稳定性要求精确相等，而没有任何秩一矩阵等于$\hat{A}$。
:::

::: answer chk:bks-backward-error
1. $r = (0.01, 0.01)$、$E \lvert y \rvert + f = (5.99, 13.99)$和$D_2 = I$。所以$D_1 = \operatorname{diag}(0.01/5.99, 0.01/13.99)$，$\Delta A$的行是$(1, 2) \cdot 0.01/5.99$和$(3, 4) \cdot 0.01/13.99$，以及$\Delta b = -(3 \cdot 0.01/5.99, 7 \cdot 0.01/13.99)$。第一行中，$(b + \Delta b)_1 - ((A + \Delta A) y)_1 = 0.01 - 0.01 (3 + 2.99)/5.99 = 0$。第二行与$13.99 = 7 + 6.99$相同。
2. 分母满足$\lVert A \rVert \, \lVert y \rVert \le \lVert A \rVert \, \lVert y \rVert + \lVert b \rVert$，这给出第一个不等式。对第二个不等式，每个$i$都满足$(\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert)_i \le \lVert A \rVert_\infty \lVert y \rVert_\infty + \lVert b \rVert_\infty$。取一行$i$，其中$\lvert r_i \rvert = \lVert r \rVert_\infty$。于是$\omega(y) \ge \lvert r_i \rvert / (\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert)_i \ge \eta(y)$。当$r_i \ne 0$时，对满足$b_i = 0$和$a_{ij} y_j = 0$的行有$\omega(y) = \infty$，并且这对所有$j$都成立。
3. $\operatorname{cond}(A) \le \kappa_\infty(A) = 10^{12}$，所以$\omega(y) \operatorname{cond}(A) \le 2.2 \cdot 10^{-4}$。于是@eq:bks-omega-forward给出相对误差至多为$400 u / (1 - 2.2 \cdot 10^{-4}) \approx 4.4 \cdot 10^{-14}$。若只用范数形式的后向误差$2u$，只能得到约$4 \cdot 10^{12} u \approx 4.4 \cdot 10^{-4}$。
:::

::: answer chk:bks-triangular
1. $T^{-1}$有行$(1, 0)$和$(-10^6, 1)$，所以$\kappa_\infty(T) = (10^6 + 1)^2 \approx 10^{12}$。$\lvert T^{-1} \rvert \, \lvert T \rvert$有行$(1, 0)$和$(2 \cdot 10^6, 1)$，所以$\operatorname{cond}(T) = 2 \cdot 10^6 + 1$。对于$x = (1, -10^6)$，$\lvert T \rvert \, \lvert x \rvert = (1, 2 \cdot 10^6)$和$\lvert T^{-1} \rvert (1, 2 \cdot 10^6) = (1, 3 \cdot 10^6)$，所以$\operatorname{cond}(T, x) = 3$。
2. 在@eq:bks-triangular-backward中右边项不变。@eq:cond-componentwise-bound中的因子2来自$A$和$b$两处扰动，而这里只有$T$发生变化。
3. 该界要求$\gamma_n \operatorname{cond}(T) < 1$。这对$n = 10$、$20$和$40$都成立，误差$2.46u$、$2.86u$和$24.9u$都低于$\gamma_n \operatorname{cond}(T, x)$。对于$n = 60$，$\gamma_{60} \operatorname{cond}(T) \approx 1.7 \cdot 10^4$，所以该命题给不出界。
:::

::: answer chk:bks-precision
1. 积是 $\hat{z} = (1, 2, 3)$，部分和是 $\hat{s} = (1, 3, 6)$。运行上界是 $u (1 + 3 + 6 + 1 + 2 + 3) = 16 u$。真误差为 0，因为所有运算都是精确的。
2. $2049 = 2^{11} + 1$需要12位，因此它是半精度格式所缺失的第一个整数。在具有$p$位的格式中，$2^p + 1$是$2^p$与$2^p + 2$之间的平局，且四舍五入到$2^p$。因此，全为1的和在$2^p$处停止。
3. 相邻数是$2048$和$2050$，$2049$位于中间。因此每个数的概率都是$\frac12$，均值为$\frac12 (2048 + 2050) = 2049$。
:::

## 练习题

::: solution exr:bks-formats-by-hand
1. $u = 2^{-11} \approx 4.88 \cdot 10^{-4}$。最大数是$(2 - 2^{-10}) \cdot 2^{15} = 65504$，最小正规格化数是$2^{-14} \approx 6.10 \cdot 10^{-5}$。
2. $u = 2^{-8} \approx 3.91 \cdot 10^{-3}$。最大数是$(2 - 2^{-7}) \cdot 2^{127} \approx 3.39 \cdot 10^{38}$，最小正规格化数是$2^{-126} \approx 1.18 \cdot 10^{-38}$。
3. 在半精度中，$70000$位于$65504 + 16$之上，比最大数高半个间隔，因此溢出为$\infty$。$2047 < 2^{11}$是一个可用11位表示的整数，所以半精度能精确存储它。在bfloat16中，$2^{16}$与$2^{17}$之间的间隔是$2^9 = 512$，而$70000/512 \approx 136.7$，因此bfloat16存储$137 \cdot 512 = 70144$。$2^{10}$与$2^{11}$的间隔为8，所以$2047$变为$2048$。测试`TestExerciseNumbers`检查范围。
:::

::: solution exr:bks-tenth
1. $0.1 = 1.100110011001100\ldots_2 \cdot 2^{-4}$，周期为$1100$。半精度在小数点后保留10个二进制位，$1.1001100110$，下一位是0，所以向下舍入为$819/8192$。bfloat16保留7个二进制位，$1.1001100$，接下来的位是$11\ldots$，所以向上舍入为$1.1001101_2 \cdot 2^{-4} = 205/2048$。
2. 在半精度中$(819/8192 - 1/10)/(1/10) = -1/4096 = -u/2$。在bfloat16中相对误差为$1/1024 = u/4$。
3. $\operatorname{fl}(0.2) = 819/4096$，所以精确和是$2457/8192$。在$\frac14$与$\frac12$之间，间隔为$2^{-12} = 2/8192$，所以和是$2456/8192$与$2458/8192$平局的结果。平局取偶数有效数字，即$1228 \cdot 2^{-12} = 307/1024$。但$\operatorname{fl}(0.3) = 1229/4096$，所以等式在最后一个单位处差1。
:::

::: solution exr:bks-variance-decimal
1. 平方$10201$、$10404$和$10609$分别舍入为$1.020 \cdot 10^4$、$1.040 \cdot 10^4$和$1.061 \cdot 10^4$。它们的和是$3.121 \cdot 10^4$。平均数是$306/3 = 102$，而$3 \cdot \operatorname{fl}(102^2) = 3.120 \cdot 10^4$。因此，单趟公式给出$10/2 = 5$。
2. 两遍计算：偏差$-1$、$0$和$1$是精确的，而$(1 + 0 + 1)/2 = 1$。Welford方法：$m_1 = 101$、$S_1 = 0$；然后$d_2 = 1$、$m_2 = 101.5$、$S_2 = 0.5$；然后$d_3 = 1.5$、$m_3 = 102.0$、$S_3 = 0.5 + 1.5 \cdot 1 = 2.0$。因此$s^2 = 1$。
3. $\kappa = \sqrt{1 + 3 \cdot 102^2/2} = \sqrt{15607} \approx 124.9$，所以$\kappa u \approx 0.062$和$\kappa^2 u \approx 7.8$。单趟误差4的量级为$\kappa^2 u$。另外两种算法在这里是精确的，远在其界限之内。
:::

::: solution exr:bks-gamma-numbers
1. 当$1 - nu \ge \frac12$时，$\gamma_n = nu/(1 - nu) \le 2nu$成立。当$1/(1 - nu) \le 1.01$时，$\gamma_n \le 1.01\,nu$成立，即$nu \le 1/101 \approx 0.0099$。
2. 在半精度中$\gamma_{186} = 186/(2048 - 186) \approx 0.0999$和$\gamma_{187} \approx 0.1005$，因此$n = 186$。在bfloat16中$\gamma_{23} = 23/233 \approx 0.0987$和$\gamma_{24} = 24/232 \approx 0.1034$，因此$n = 23$。测试`TestExerciseNumbers`同时检验两者。
3. $nu = 10^4/2048 \approx 4.9 > 1$，所以$\gamma_n$未定义，而@prop:bks-dot-order没有保证。成对求和有常数$\gamma_{15} \approx 7.4 \cdot 10^{-3}$，因为$\lceil \log_2 10^4 \rceil + 1 = 15$。
:::

::: solution exr:bks-gamma-sharp
1. 由二项式定理，当$n \ge 2$时，$(1 + u)^n = 1 + nu + \binom{n}{2} u^2 + \ldots > 1 + nu$。
2. $(1 - u)^{-1} \ge 1 + u$，所以 $(1 - u)^{-n} \ge (1 + u)^n \ge 1 + nu$。伯努利不等式 $(1 - u)^n \ge 1 - nu$ 给出 $(1 - u)^{-n} \le 1/(1 - nu) = 1 + \gamma_n$。
3. 对于$nu \le \frac12$，有$(1 - u)^{-n} = 1 + nu + \frac{n(n + 1)}{2} u^2 + O(n^3 u^3)$和$\gamma_n = nu + n^2 u^2 + O(n^3 u^3)$。它们的差是$\frac{n(n - 1)}{2} u^2 + O(n^3 u^3) = O(n^2 u^2)$。
:::

::: solution exr:bks-lean-gamma-two
```lean
import Mathlib

theorem gamma_two (u : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1) :
    (1 + u) ^ 2 - 1 ≤ 2 * u / (1 - 2 * u) := by
  rw [le_div_iff₀ (by linarith)]
  nlinarith [sq_nonneg u, mul_nonneg h0 (sq_nonneg u)]

theorem two_roundings (u d₁ d₂ : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1)
    (hd₁ : |d₁| ≤ u) (hd₂ : |d₂| ≤ u) :
    |(1 + d₁) * (1 + d₂) - 1| ≤ 2 * u / (1 - 2 * u) := by
  have e : (1 + d₁) * (1 + d₂) - 1 = d₁ + d₂ + d₁ * d₂ := by ring
  have h : |d₁ + d₂ + d₁ * d₂| ≤ (1 + u) ^ 2 - 1 := by
    calc |d₁ + d₂ + d₁ * d₂| ≤ |d₁| + |d₂| + |d₁ * d₂| := abs_add_three _ _ _
      _ = |d₁| + |d₂| + |d₁| * |d₂| := by rw [abs_mul]
      _ ≤ u + u + u * u := add_le_add (add_le_add hd₁ hd₂) (mul_le_mul hd₁ hd₂ (abs_nonneg _) h0)
      _ = (1 + u) ^ 2 - 1 := by ring
  rw [e]
  exact h.trans (gamma_two u h0 h1)
```
第一个证明乘以$1 - 2u > 0$，用`le_div_iff₀`。此时不等式为$(2u + u^2)(1 - 2u) \le 2u$，即$-3u^2 - 2u^3 \le 0$，而`nlinarith`由$u^2 \ge 0$和$u \cdot u^2 \ge 0$证明它。第二个证明展开乘积，用三角不等式估计三项，从而归约为最大乘积$(1 + u)^2$，第一个定理给出其界。
:::

::: solution exr:bks-sum-order
1. 部分和$\hat{s}_k$对$k = 2, \dots, n$乘以因子$1 + \delta_k$。项$x_1$和$x_2$经过全部$n - 1$次加法，而$x_i$在$i \ge 2$时经过$n + 1 - i$。由@lem:bks-gamma-rules，$\hat{s} = \sum_i x_i (1 + \theta^{(i)})$，其中$\lvert \theta^{(i)} \rvert \le \gamma_{n - 1}$对$i = 1$，$\gamma_{n + 1 - i}$对$i \ge 2$。三角不等式给出该界。
2. 权重$\gamma_{n - 1}, \gamma_{n - 1}, \gamma_{n - 2}, \dots, \gamma_1$递减。根据重排不等式，权重与$\lvert x_i \rvert$的乘积之和在最大权重与最小$\lvert x_i \rvert$配对时最小，即按$\lvert x_i \rvert$递增的顺序排列。
3. 从小端开始：$0.004 + 0.004 = 0.008$，依此类推到$0.040$，全部精确。然后$1 + 0.04 = 1.04$得到精确和。从大端开始：$1 + 0.004 = 1.004$舍入为$1.00$，这种情况发生十次，所以结果是$1.00$，误差为$0.04$。
:::

::: solution exr:bks-running-sum
1. 按照模型的第二种形式，$\hat{s}_i (1 + \eta_i) = \hat{s}_{i - 1} + x_i$，因此当$i \ge 2$时$\hat{s}_i = \hat{s}_{i - 1} + x_i - \eta_i \hat{s}_i$，且$\hat{s}_1 = x_1$。将这些相加得$\hat{s}_n = s - \sum_{i = 2}^{n} \eta_i \hat{s}_i$，而$\lvert \eta_i \rvert \le u$给出该界。
2. $\lvert \hat{s}_i \rvert \le (1 + \gamma_{i - 1}) \sum_{j \le i} \lvert x_j \rvert$，且$\sum_{i = 2}^{n} \sum_{j \le i} \lvert x_j \rvert \le (n - 1) \sum_j \lvert x_j \rvert$。因此运行界至多为$(n - 1) u (1 + \gamma_{n - 1}) \sum_j \lvert x_j \rvert = \gamma_{n - 1} \sum_j \lvert x_j \rvert$，因为$(n - 1) u (1 + \gamma_{n - 1}) = \gamma_{n - 1}$。
3. 部分和为$-1, 0, -1, 0, \dots$，全部精确。运行界为$u (n/2 - 1)$，来自从3到$n - 1$的奇数$i$。先验界为$\gamma_{n - 1} n \approx n^2 u$。两者都在真实误差0之上，但运行界约小$2n$倍。
:::

::: solution exr:bks-mixed-example
1. 取$\Delta x = 0$和$\Delta y = (0, (x + 1) - \operatorname{fl}(x + 1))$。然后$\hat{y} + \Delta y = f(x)$。根据模型，$\lvert (x + 1) - \operatorname{fl}(x + 1) \rvert \le u \lvert x + 1 \rvert \le u \lVert y \rVert_\infty$。这是@eq:bks-mixed，其中$c = 1$。
2. $\hat{y} = (2^{-60}, 1)$，因为$1 + 2^{-60}$舍入为1。第一个分量迫使$\tilde{x} = 2^{-60}$，于是$f(\tilde{x})$的第二个分量是$1 + 2^{-60} \ne 1$。
3. $J = (1, 1)^{\mathsf T}$的范数是1，所以$\kappa_f(x) = \lvert x \rvert / \max(\lvert x \rvert, \lvert x + 1 \rvert)$。在$x = 2^{-60}$处，$\kappa_f(x) \approx 2^{-60}$，但相对误差约为$2^{-60}$。于是@def:bks-mixed-stable需要$c \ge 1/u$，所以该算法不是前向稳定的。混合稳定算法的误差包含项$\varepsilon'$的@eq:bks-forward-from-backward，而$\kappa$并不乘这一项。
:::

::: solution exr:bks-stochastic-mean
1. $\operatorname{E}[\operatorname{sr}(x)] = \bigl( b (x - a) + a (b - x) \bigr)/(b - a) = x$. 然后 $\operatorname{E}[\operatorname{sr}(x)^2] - x^2 = \bigl( b^2 (x - a) + a^2 (b - x) \bigr)/(b - a) - x^2 = (x - a)(b - x)$. 两个数的乘积，在它们的和为 $b - a$ 的情况下，当这两个数都为 $(b - a)/2$ 时最大。
2. 当$x$处于正常范围且$2^e \le \lvert x \rvert < 2^{e + 1}$时，间隔为$b - a = 2^{e - p + 1} = 2u \cdot 2^e \le 2u \lvert x \rvert$。误差为$x - a$或$b - x$，两者都不超过$b - a$。
3. $2049$位于$2048$和$2050$之间，因此概率为$\frac12$。每一步以概率$\frac12$独立地通过2048，因此步数服从几何分布，其均值为2。
:::

::: solution exr:bks-eta-by-hand
1. $Ay = (3.01, 2)$，所以$r = (-0.01, 0)$。又$\lVert A \rVert_\infty = 3$，$\eta(y) = 0.01/(3 \cdot 1.01 + 3) = 1/603 \approx 1.658 \cdot 10^{-3}$。向量$\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert$为$(6.01, 4)$，所以$\omega(y) = 0.01/6.01 = 1/601 \approx 1.664 \cdot 10^{-3}$。测试`TestExerciseNumbers`同时检验两者。
2. $D_1 = \operatorname{diag}(-1/601, 0)$和$D_2 = I$，所以$\Delta A$的行是$-(2, 1)/601$和$(0, 0)$，且$\Delta b = (3/601, 0)$。在第一行，$(A + \Delta A) y = 3.01 - 3.01/601$与$b + \Delta b = 3 + 3/601$一致，因为$6.01/601 = 0.01$。
3. 前向误差是$0.01$。$A^{-1}$的行是$(1, -1)$和$(-1, 2)$，所以$\kappa_\infty(A) = 9$，而@eq:bks-eta-forward给出$(18/603)/(1 - 9/603) = 18/594 \approx 0.030$。此外，$\lvert A^{-1} \rvert \, \lvert A \rvert$的行是$(3, 2)$和$(4, 3)$，所以$\operatorname{cond}(A) = 7$和$\operatorname{cond}(A, x) = 7$。然后@eq:bks-omega-forward给出$14/594 \approx 0.024$，更精确一些。
:::

::: solution exr:bks-triangular-two
1. $\hat{x}_1 = (b_1/t_{11})(1 + \delta_1)$，所以$t_{11} (1 + \delta_1)^{-1} \hat{x}_1 = b_1$，且$(1 + \delta_1)^{-1} = 1 + \theta_1$。接着$\hat{x}_2 = \bigl( b_2 - t_{21} \hat{x}_1 (1 + \delta_2) \bigr)(1 + \delta_3)(1 + \delta_4)/t_{22}$，所以$t_{22} (1 + \delta_3)^{-1} (1 + \delta_4)^{-1} \hat{x}_2 + t_{21} (1 + \delta_2) \hat{x}_1 = b_2$。由此得到$\Delta t_{21} = \delta_2 t_{21}$和$\Delta t_{22} = \theta_2 t_{22}$。
2. 使用FMA时，$\operatorname{fl}(b_2 - t_{21} \hat{x}_1) = (b_2 - t_{21} \hat{x}_1)(1 + \delta_3)$只舍入一次。因此$\Delta t_{21} = 0$，而$t_{22}$仍带因子$\theta_2$。
3. 三个界限均不超过$\gamma_2 \lvert t_{ij} \rvert$，因此$\lvert \Delta T \rvert \le \gamma_2 \lvert T \rvert$结合$\Delta b = 0$。由@eq:bks-omega-def可知，这等于$\omega_{\lvert T \rvert, 0}(\hat{x}) \le \gamma_2$，即$n = 2$情形下的@eq:bks-triangular-backward。
:::

::: solution exr:bks-eigen-backward
1. 条件是 $\Delta A \, y = \lambda y - Ay = r$。然后 $\lVert r \rVert_2 \le \lVert \Delta A \rVert_2 \lVert y \rVert_2$，所以 $\lVert \Delta A \rVert_2 \ge \lVert r \rVert_2 / \lVert y \rVert_2$。矩阵 $\Delta A = r y^* / (y^* y)$ 给出 $\Delta A \, y = r$，并由 @lem:cond-rank-one 其范数为 $\lVert r \rVert_2 \lVert y \rVert_2 / \lVert y \rVert_2^2 = \lVert r \rVert_2 / \lVert y \rVert_2$。
2. $\lVert \lambda y - Ay \rVert_2$在$\lambda y$是$Ay$在过$y$的直线上的正交投影时最小，即当$y^* (\lambda y - Ay) = 0$成立时取最小值。因此$\lambda = y^* A y / y^* y$。
3. 这对数值在$(A - \lambda I + \Delta A) y = 0$时满足$(A - \lambda I) y = 0$。这是由矩阵$A - \lambda I$、$b = 0$、$f = 0$和$\lVert E \rVert_2 = 1$构成的@thm:bks-rigal-gaches。其残差为$0 - (A - \lambda I) y = r$，定理给出$\lVert r \rVert_2 / \lVert y \rVert_2$。
:::

::: solution exr:bks-blocked-dot
1. $x_i y_i$项的因子来自其乘积，最多有$b - 1$个来自块内的加法，最多有$k - 1$个来自块和的加法。因此它最多有$b + k - 1$个因子，由@lem:bks-gamma-rules得$\lvert \theta^{(i)} \rvert \le \gamma_{b + k - 1}$。三角不等式给出了这个上界。
2. 由算术–几何平均不等式，当$b = n/b$时，$b + n/b - 1$取得最小值。于是$b = \sqrt n$，常数是$2\sqrt n - 1$。
3. 对于$n = 10^6$，常数为$10^6$、$1999$和$21$。它们都不能描述@fig:bks-dot-error。从左到右求和时，在$n = 10^6$处的误差为$3\sqrt n \, u \approx 3000u$，而配对求和的误差始终低于$2u$。这是与`TestDotError`中不同的随机数据，所以该常数与@sec:bks-products中的$2.44$不同。这些界针对最坏情况，而实际出现的误差表现得像$\sqrt n \, u$，正如@prop:bks-probabilistic所解释的。
:::

::: solution exr:bks-kahan-determinant
1. FMA 计算 $\operatorname{fl}(-bc + w)$时，对精确值 $w - bc$进行一次舍入。该值位于 $F$内，因此舍入不会改变它。
2. $f = (ad - w)(1 + \varepsilon_1)$. 因为 $ad - w + e = ad - bc = x$，所以 $f + e = x + (ad - w) \varepsilon_1$，且 $\hat{x} = (f + e)(1 + \varepsilon_2)$。因此 $\hat{x} - x = x \varepsilon_2 + (ad - w) \varepsilon_1 (1 + \varepsilon_2)$。这里 $ad - w = x - e$ 和 $\lvert e \rvert \le u \lvert bc \rvert$，所以 $\lvert \hat{x} - x \rvert \le u \lvert x \rvert + u (1 + u)(\lvert x \rvert + u \lvert bc \rvert)$。这就是界限。
3. $ad = 1 - 2^{-60}$舍入为1，因为离它最近的1以下的值与之相差$2^{-53}$。所以朴素结果是$1 - 1 = 0$，相对误差为1。Kahan 算法给出$w = 1$、$e = 0$和$f = \operatorname{fl}(ad - 1) = -2^{-60}$，结果是精确的，所以$\hat{x} = -2^{-60} = x$。测试`TestExerciseNumbers`用`math.FMA`检验这两个结果。
:::

::: solution exr:bks-chebyshev-bound
1. $\operatorname{E}\bigl[ (\sum_i \delta_i)^2 \bigr] = \sum_i \operatorname{E}[\delta_i^2] + \sum_{i \ne j} \operatorname{E}[\delta_i] \operatorname{E}[\delta_j] = \sum_i \operatorname{E}[\delta_i^2] \le n u^2$，由独立性和均值为0得出。
2. 切比雪夫不等式给出 $\operatorname{P}\bigl( \lvert \sum_i \delta_i \rvert > \lambda \sqrt n \, u \bigr) \le n u^2 / (\lambda^2 n u^2) = 1/\lambda^2$。
3. 对于$\lambda = 10$，失败概率这里是$10^{-2}$，在@prop:bks-probabilistic中约为$2 e^{-50} \approx 3.9 \cdot 10^{-22}$。仅凭方差的界允许存在厚尾。Hoeffding 不等式利用了每个$\delta_i$有界这一点，由此得到按$e^{-\lambda^2/2}$衰减的尾概率。
:::

::: solution exr:bks-chan-variance
设 $d_i = \operatorname{fl}(x_i - \hat{m}) = (x_i - \hat{m})(1 + \alpha_i)$。每一项$\operatorname{fl}(d_i^2)$含三个因子，求和最多再增加$n - 1$。因此$\hat{S} = \sum_i (x_i - \hat{m})^2 (1 + \theta^{(i)})$，其中$\lvert \theta^{(i)} \rvert \le \gamma_{n + 2}$。交叉项如@prop:bks-welford的证明中那样消去，故$\sum_i (x_i - \hat{m})^2 = S_n + n (m - \hat{m})^2 = S_n + n m^2 \varepsilon^2$。于是$\lvert \hat{S} - S_n \rvert \le \gamma_{n + 2} (S_n + n m^2 \varepsilon^2) + n m^2 \varepsilon^2$，除以$S_n$即得此界。对于同号数据，$\operatorname{fl}(\sum x_i)/n$的相对误差至多为$\gamma_n$。由于$n m^2 / S_n \le \kappa^2$，最后一项至多为$\gamma_n^2 \kappa^2 (1 + \gamma_{n + 2}) \approx n^2 \kappa^2 u^2$。Chan、Golub 和 LeVeque 加上修正项$-\bigl( \sum_i d_i \bigr)^2 / n$，消除了$\hat{m}$的大部分误差，并给出了一次性公式及更新公式的界 [@chan1983]。
:::

::: solution exr:bks-strassen-error
设$e(m)$是阶数$m$的界中的常数，使得$\lVert C - \hat{C} \rVert_{\max} \le e(m) u \lVert A \rVert_{\max} \lVert B \rVert_{\max} + O(u^2)$。对于$m = n_0$，由@thm:bks-matmul可知经典方法给出$\lvert C - \hat{C} \rvert \le \gamma_{n_0} \lvert A \rvert \, \lvert B \rvert$，且$\lvert A \rvert \, \lvert B \rvert$的每个元素至多为$n_0 \lVert A \rVert_{\max} \lVert B \rVert_{\max}$，所以$e(n_0) = n_0^2$。在阶数$2m$这一层，每个$C$块是七个乘积中两个或四个之和，每个乘积的因子是至多两个块的和。在$C_{11} = M_1 + M_4 - M_5 + M_7$中，四个乘积的因子$4$、$2$、$2$和$4$来自其因子的大小，由此得到$12 e(m)$。加法带来的误差大小为$c \, m u \lVert A \rVert_{\max} \lVert B \rVert_{\max}$。因此$e(2m) \le 12 e(m) + c m$。代入可验证@eq:bks-strassen的方括号满足该递推，且$c = 50$与$e(n_0) = n_0^2$，Higham 的书中详细计算了加法次数 [@higham2002]。

最后一部分取$1 \times 1$块，其中$a_{11} = 1$、$a_{12} = 2^{-60}$、$b_{12} = 0$和$b_{22} = 1$取双精度。于是$c_{12} = a_{12} b_{22} = 2^{-60}$和$(\lvert A \rvert \, \lvert B \rvert)_{12} = 2^{-60}$。Strassen 方法用$M_3 = a_{11} (b_{12} - b_{22}) = -1$和$M_5 = \operatorname{fl}(a_{11} + a_{12}) b_{22} = 1$构成$c_{12} = M_3 + M_5$，所以$\hat{c}_{12} = 0$。误差$2^{-60}$等于$(\lvert A \rvert \, \lvert B \rvert)_{12}$，因此不存在满足$c_n u < 1$的关于$c_n u \lvert A \rvert \, \lvert B \rvert$的界。
:::

::: solution exr:bks-harmonic-compute
测验`TestExerciseNumbers`中的函数`harmonic`同时完成两部分。

1. 舍入到最近时，求和在$k = 513$处不再变化，值为$7.0859375$。之后的所有项都被丢弃，误差为$9.7876 - 7.0859 \approx 2.70$。
2. 使用随机舍入时，五个种子分别得到$9.680$、$9.719$、$9.844$、$9.797$和$9.695$，误差大小在$0.009$到$0.108$之间。
3. 在4到8之间，半精度的间距是$2^{2 - 10} = 2^{-8}$。小于间距一半的项$2^{-9} = 1/512$加到总和上并舍入到最近时会被丢弃。所以总和停在$k = 513$。随机舍入平均仍会加上$1/k$，所以总和继续增长。
:::
