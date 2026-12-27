---
title: 答案与解法
---

## 自我检测

::: answer chk:strm-problems
1. 乘以$e^{2t}$。由于$(e^{2t} y')' = e^{2t} (y'' + 2 y')$，方程化为$(e^{2t} y')' + \lambda e^{2t} y = 0$，其中$p = w = e^{2t}$、$q = 0$。
2. 条件$y'(a) = 0$就是$\cos\alpha \, y(a) - \sin\alpha \, p(a) y'(a) = 0$中$\alpha = \frac{\pi}{2}$的情形。条件$y(b) = 0$对应$\beta = \pi$。
3. 在$[0, 1]$上是奇异的，因为$p(t) = t$在$0$处为零。在$[1, 2]$上是正则的：$p = t$属于$C^1$类且为正，$q = 0$，$w = 1$。
:::

::: answer chk:strm-self-adjoint
1. $\langle 1, t \rangle_w = \int_{-1}^1 t (1 + t^2) \, dt = 0$，因为被积函数是奇函数。
2. 对$y = t$，$L y = -(t^2)' = -2t$；对$z = 1$，$L z = 0$。所以$z L y - y L z = -2t$，$-\big( p (y' z - y z') \big)' = -(t^2)' = -2t$。
3. 不能。@prop:strm-simple表明同一特征值的所有特征函数都是同一个函数的倍数，而$\sin t$和$\cos t$线性无关。
:::

::: answer chk:strm-sturm
1. 设$[s, s + \pi]$是这样的区间。函数$\sin(t - s)$满足$y'' + y = 0$，相邻的两个零点是$s$和$s + \pi$。由于$2 + \sin t \ge 1$，且两个系数在区间上不相等，由@thm:strm-comparison可知，$(s, s + \pi)$中每个解都有一个零点。
2. 不能。在$[0, 1]$上，系数满足$e^t \le e$，因此由@ex:strm-spacing可知，相邻零点至少相距$\pi / \sqrt{e} = 1.91$。
3. 是。这是@ex:strm-kneser中的欧拉方程，取$c = 1 > \frac14$，解为$\sqrt{t} \cos\big( \frac{\sqrt3}{2} \ln t - \varphi \big)$。
:::

::: answer chk:strm-pruefer
1. 取$y = \sin t$，则$p y' = \cos t$，所以$\rho = 1$，$\theta = t$。于是$\theta' = 1 = \cos^2 t + \sin^2 t$，这就是@eq:strm-pruefer，其中$p = 1$、$Q = 1$。
2. $y'(a) = 0$意味着$\cos\theta(a) = 0$，因此$\theta(a) = \frac{\pi}{2}$。
3. 对于$\lambda = 1$、$y = \sin t$和$\theta = t$，所以$\theta(\pi, 1) = \pi$。对于$\lambda = 4$，$y = \frac12 \sin 2t$的零点是$\frac{\pi}{2}$和$\pi$，其中角度经过$\pi$并达到$2\pi$。所以$\theta(\pi, 4) = 2\pi$。
:::

::: answer chk:strm-oscillation
1. 四个，由@thm:strm-oscillation。
2. $\ell = \int_0^1 (1 + t) \, dt = \frac32$，以及$\lambda_{10} \approx (10 \pi / 1.5)^2 = 438.6$。
3. 要$\lambda_3$，因为第$k$个特征函数有$k - 1$个零点。
:::

::: answer chk:strm-expansion
1. 方程$L y + c w y = \mu w y$就是$L y = (\mu - c) w y$。因此，$y$是新问题关于$\mu$的特征函数，当且仅当它是旧问题关于$\mu - c$的特征函数，且边界条件相同。
2. $f = \frac{1}{\sqrt2} \varphi_1 + \frac{3}{\sqrt2} \varphi_2$，所以$c_1 = \frac{1}{\sqrt2}$，$c_2 = \frac{3}{\sqrt2}$，且对$k \ge 3$有$c_k = 0$。
3. 数$1/\lambda_k$，其中$k \ge 1$，根据@prop:strm-green-compact的第1部分。数$0$不是$K$的特征值，因为$K f = 0$只对$f = 0$成立。
:::

::: answer chk:strm-rayleigh
1. $R[\sin \pi t] = \int_0^1 \pi^2 \cos^2 \pi t \, dt / \int_0^1 \sin^2 \pi t \, dt = \pi^2$.
2. 它是连续的，在$[0, \frac12]$和$[\frac12, 1]$上属于$C^1$类，并在$0$和$1$处为零。它的导数是$\pm 1$，所以分子是$1$，分母是$2 \int_0^{1/2} t^2 \, dt = \frac{1}{12}$。因此$R = 12$。
3. 由$1 \le w \le 2$得$\frac12 \int y'^2 / \int y^2 \le R[y] \le \int y'^2 / \int y^2$。对$y$取下确界，得$\frac{\pi^2}{2} \le \lambda_1 \le \pi^2$。
:::

## 习题

::: solution exr:strm-forms
1. $(\sqrt{1 - t^2} \, y')' = \sqrt{1 - t^2} \, y'' - \frac{t}{\sqrt{1 - t^2}} y'$。所以除以$\sqrt{1 - t^2}$得$(\sqrt{1 - t^2} \, y')' + \frac{\lambda}{\sqrt{1 - t^2}} y = 0$，其中$p = \sqrt{1 - t^2}$，$q = 0$，$w = (1 - t^2)^{-1/2}$。
2. 乘以$e^{-t^2}$得$(e^{-t^2} y')' + \lambda e^{-t^2} y = 0$，其中$p = w = e^{-t^2}$、$q = 0$。
3. 乘以$e^{-t}$得$(t e^{-t} y')' + \lambda e^{-t} y = 0$，其中$p = t e^{-t}$、$w = e^{-t}$，且$q = 0$。
4. 在$[-\frac12, \frac12]$上，切比雪夫问题和埃尔米特问题都是正则的，而拉盖尔问题不是，因为在$t \le 0$上有$p = t e^{-t} \le 0$。在$[1, 2]$上，埃尔米特问题和拉盖尔问题都是正则的，而切比雪夫的系数$\sqrt{1 - t^2}$没有定义。在整个区间上，这三个问题都是奇异的：切比雪夫问题中$p(\pm 1) = 0$，且$w$无界；埃尔米特问题的区间无界；拉盖尔问题中$p(0) = 0$，且区间也无界。
:::

::: solution exr:strm-mixed
1. $y(0) = 0$推出$\alpha = 0$，$y'(1) = 0$推出$\beta = \frac{\pi}{2}$。
2. 对于$\lambda = 0$，具有$y(0) = 0$的解是$c t$，和$y'(1) = c = 0$。对于$\lambda = -\nu^2 < 0$，它们是$c \sinh \nu t$，具有$y'(1) = c \nu \cosh \nu \ne 0$，适用于$c \ne 0$。对于$\lambda = \mu^2 > 0$，它们是$c \sin \mu t$，且$y'(1) = c \mu \cos \mu = 0$需要$\mu = (k - \frac12)\pi$。因此，$\lambda_k = \big( (k - \frac12)\pi \big)^2$与特征函数$\sin\big( (k - \frac12)\pi t \big)$相关。它们在$(0, 1)$中的零点是$t = j / (k - \frac12)$，具有$1 \le j < k - \frac12$，即$j = 1, \dots, k - 1$。
3. 解是$y = \sin(\mu t) / \mu$，其中$y' = \cos \mu t$，所以有$\tan\theta = \tan(\mu t) / \mu$，而$\theta$在$t = j\pi / \mu$处经过$j \pi$。在$\mu = (k - \frac12)\pi$处有$y'(1) = 0$和$y(1) \ne 0$，而角度已经经过了水平线$\pi, \dots, (k - 1)\pi$。所以$\theta(1) = \frac{\pi}{2} + (k - 1)\pi = \beta + (k - 1)\pi$。
:::

::: solution exr:strm-sine-zeros
1. $\sin 3t$和$\cos 3t$是$y'' + 9 y = 0$的线性无关解，因此@thm:strm-separation成立。
2. 由于$9 \le 10$，@thm:strm-comparison中的例外情形不会出现，因此$y'' + 10 y = 0$的每个解在$\sin 3t$的相邻零点$\frac{j\pi}{3}$和$\frac{(j+1)\pi}{3}$之间都有一个零点。
3. 解为$A \sin(\sqrt8 \, t - \varphi)$，其相邻零点相距$\pi / \sqrt8 = 1.11 > 1$。
:::

::: solution exr:strm-rayleigh-parabola
1. $\int_0^1 (1 - 2t)^2 \, dt = \frac13$和$\int_0^1 t^2 (1 - t)^2 \, dt = \frac{1}{30}$，所以$R = 10$，比$\pi^2 = 9.8696$大约高出$1.3$%。
2. $R = 12$，与@chk:strm-rayleigh的答案一致。
3. 由于$y = t - t^3$，$\int_0^1 (1 - 3t^2)^2 \, dt = \frac45$和$\int_0^1 (t - t^3)^2 \, dt = \frac{8}{105}$，所以$R = 10.5$。由帕塞瓦尔恒等式（与@thm:strm-rayleigh第2部分的证明相同），$R[y] - \lambda_1$是各间隙$\lambda_k - \lambda_1$按权重$c_k^2 / \sum_j c_j^2$的加权平均。函数$t (1 - t)$关于$\frac12$对称，因此它的偶模$\sin 2j\pi t$的系数为$0$。因子$1 + t$破坏了这个对称性，给出$\sin 2\pi t$的一个系数，而它的间隙$\lambda_2 - \lambda_1 = 3\pi^2$很大。
:::

::: solution exr:strm-lagrange
1. $L t = -1 + t^2$，$L t^2 = -(2t + 2t^2)' + t^3 = -2 - 4t + t^3$。于是$z L y - y L z = t^4 - t^2 + 2t + 4t^2 - t^4 = 3t^2 + 2t$，其中积分$2$。右边等于$\big[ (1 + t)(t \cdot 2t - 1 \cdot t^2) \big]_0^1 = \big[ (1 + t) t^2 \big]_0^1 = 2$。
2. 在$0$处，两个函数都为零。在$1$、$y' = -y$和$z' = -z$处，所以$y z' - y' z = -y z + y z = 0$。
3. $y = t$满足$y(0) = 0$，$z = 1$满足$z'(0) = 0$，并且在$0$处有$p (y z' - y' z) = -1$。这个命题要求两个函数在两端各自满足相同的条件。
:::

::: solution exr:strm-expansion-one
1. $\langle 1, \varphi_k \rangle = \sqrt2 \int_0^1 \sin\big( (k - \frac12)\pi t \big) \, dt = \frac{\sqrt2}{(k - \frac12)\pi} \big( 1 - \cos (k - \frac12)\pi \big) = \frac{\sqrt2}{(k - \frac12)\pi}$. 根据@thm:strm-expansion的第2部分，级数$\sum_k \langle 1, \varphi_k \rangle \varphi_k$在范数意义下收敛到$1$，且$\langle 1, \varphi_k \rangle \varphi_k = \frac{2}{(k - \frac12)\pi} \sin\big( (k - \frac12)\pi t \big)$。
2. 由帕塞瓦尔恒等式得$\sum_k \frac{2}{(k - \frac12)^2 \pi^2} = \| 1 \|^2 = 1$，所以$\sum_k \frac{8}{(2k - 1)^2} = \pi^2$。
3. 每个部分和在$0$处都为零。假设该级数在$[0, 1]$上一致收敛。那么它的和连续，且与$1$有相同的系数，因此由定理的第1部分可知它等于$1$，它在$0$处的值将是$1$。所以该级数在$0$附近不一致收敛。
:::

::: solution exr:strm-airy-zeros
1. 在$[0, 10]$上我们有$1 \le 1 + t \le 11$，而@ex:strm-spacing给出$\frac{\pi}{\sqrt{11}} = 0.947 \le t_2 - t_1 \le \pi$。
2. 由于$1 + t \ge 1$，与@thm:strm-comparison中的$\sin(t - s)$比较，可得每个开区间$(s, s + \pi)$内都有一个零点。三个两两不相交的区间$(0, \pi)$、$(\pi, 2\pi)$和$(2\pi, 3\pi)$都含于$[0, 10]$，所以至少有$3$个零点。十二个零点至少跨度为$11 \cdot 0.947 > 10$，所以至多有$11$个零点。
3. 在$[0, 5]$上$1 \le 1 + t \le 6$。零点间距至少为$\pi / \sqrt6 = 1.28$，所以至多有$4$个零点；再由$(0, \pi)$知至少有$1$个零点。在$[5, 10]$上$6 \le 1 + t \le 11$。每个长度为$\pi / \sqrt6 = 1.28$的开区间内都有一个零点，而三个不相交的这样的区间可以放进$[5, 10]$，所以至少有$3$个零点。零点间距至少为$0.947$，所以至多有$6$个零点。合起来，$[0, 10]$内的零点在$4$个到$10$个之间。
4. $\frac{1}{\pi} \int_0^{10} \sqrt{1 + t} \, dt = \frac{2}{3\pi} \big( 11^{3/2} - 1 \big) = 7.53$，这与图中$u$的$7$个零点相符。
:::

::: solution exr:strm-pruefer-explicit
1. 由$y = \sin(\mu t)/\mu$和$y' = \cos \mu t$得$\tan\theta = y / y' = \tan(\mu t)/\mu$。角度恰好在$y$的零点$j\pi / \mu$处经过$j\pi$。如果$\theta(1) = k\pi$，则$y(1) = 0$，所以对某个$j$有$\mu = j\pi$；而角度在$t = 1$之前已经经过$\pi, \dots, (j - 1)\pi$，所以$j = k$。
2. 由$y = \sinh(\nu t)/\nu$和$y' = \cosh \nu t > 0$得$\theta \in (0, \frac{\pi}{2})$，其中$\tan\theta = \tanh(\nu t)/\nu$。在$t = 1$处，这至多为$1/\nu$，所以$\theta(1) \to 0$。
3. $\cot\theta(1) = y'(1)/y(1)$ 在 $\lambda = -\nu^2$ 时为 $\nu \coth \nu$，在 $\lambda = 0$ 时为 $1$，在 $\lambda = \mu^2$ 时为 $\mu \cot \mu$。第一项随 $\lambda$ 增至 $0$ 而递减，因为 $\nu \coth \nu$ 随 $\nu$ 递增。最后一项在 $\mu$ 中的导数为 $(\sin \mu \cos \mu - \mu)/\sin^2 \mu < 0$。由于 $\cot$ 在每个区间 $(j\pi, (j + 1)\pi)$ 上递减且 $\theta(1)$ 连续，$\theta(1)$ 在值 $\mu = k\pi$ 之间递增。在 $\mu = k\pi$ 处，值 $\mu \cot\mu$ 从 $-\infty$ 跳至 $+\infty$，故 $\theta(1)$ 从下方越过 $k\pi$，并且在那里也递增。
:::

::: solution exr:strm-periodic
1. 边界项为$p (y z' - y' z)$在$2\pi$处的取值减去它在$0$处的取值。当$p = 1$时，且$y, y', z, z'$在两端取相同的值时，它等于$0$。于是@thm:strm-real-orthogonal的证明可以原样适用。
2. 两者都是$2\pi$-周期函数，并满足$-y'' = y$。@prop:strm-simple的证明利用了两个特征函数在$a$处满足一个分离条件，这迫使它们的韦朗斯克行列式在此处为零。周期条件并未给出仅涉及端点$a$的条件，且$\cos t$与$\sin t$的韦朗斯克行列式为$1$。
3. 特征函数$A \sin(n t + \varphi)$在$[0, 2\pi)$中有$2n$个零点：当有一个零点位于$0$时，在$(0, 2\pi)$中有$2n - 1$个；否则有$2n$个。这个计数并不是第$k$个特征值对应的$k - 1$，甚至并不由特征值决定。
:::

::: solution exr:strm-lower-bound
1. 设$L y = \lambda w y$，其中$y \ne 0$是实数。分部积分得$\lambda \int w y^2 = \int (p y'^2 + q y^2) + \cot\alpha \, y(a)^2 - \cot\beta \, y(b)^2$，其中当$\alpha = 0$或$\beta = \pi$时省略相应的一项。对于给定的角度$\cot\alpha \ge 0$和$\cot\beta \le 0$，有$\lambda \int w y^2 \ge \int q y^2 \ge \min(q/w) \int w y^2$。
2. 如果$q \ge 0$，那么$\lambda \ge 0$，而$\lambda = 0$要求$\int p y'^2 = 0$，所以$y$是常数$c \ne 0$；这时$q = 0$，两个边界项都为零，因此$\cot\alpha = \cot\beta = 0$：即$q = 0$的诺伊曼问题。
3. 条件$y'(1) = 2 y(1)$给出$\cot\beta = 2$，所以$\beta < \frac{\pi}{2}$。当$\lambda = -\nu^2$时，解$\sinh \nu t$在$\nu \cosh\nu = 2 \sinh \nu$时满足该条件，即$\tanh \nu = \frac{\nu}{2}$。牛顿法给出$\nu = 1.9150$，所以$\lambda = -3.6673$是特征值。
:::

::: solution exr:strm-compute
1. 前五个特征值是 $6.637406$、$35.709789$、$93.272832$、$179.570578$ 和 $294.623875$。
2. 特征函数在$(0, 1)$中有$0$、$1$、$2$、$3$和$4$个零点，正如@thm:strm-oscillation所述。
3. 这些偏差是$-0.3206$、$-0.4242$、$-0.4533$、$-0.4664$和$-0.4738$，正在趋近于$-\frac12$，如@fig:strm-weyl所示。
4. 对于$\lambda_5$，取$n = 250, 500, 1000$时的误差分别为$0.368$、$0.0369$和$0.00235$。比值$10.0$和$15.7$趋近于$16 = 2^4$，这是阶数为$4$的方法的因子。第一个比值离$16$更远，因为当$n = 250$时，误差还没有达到其渐近形式$C n^{-4}$。
:::

::: solution exr:strm-lean
$t \mapsto n \pi t$的导数是$n\pi$，这里用到`hasDerivAt_id`和`HasDerivAt.const_mul`。以`HasDerivAt.sin`和`HasDerivAt.cos`的形式使用链式法则，得到这两个导数，而`ring`符合这些形式。在$0$和$1$处的值由`Real.sin_zero`和`Real.sin_nat_mul_pi`得到，这由`simp`求出。该文件已与 Mathlib 核对。

```lean
open Real

theorem sin_mode_deriv (n t : ℝ) :
    HasDerivAt (fun t => Real.sin (n * π * t)) (n * π * Real.cos (n * π * t)) t := by
  have h : HasDerivAt (fun t => n * π * t) (n * π) t := by
    simpa using (hasDerivAt_id t).const_mul (n * π)
  convert h.sin using 1
  ring

theorem sin_mode_deriv2 (n t : ℝ) :
    HasDerivAt (fun t => n * π * Real.cos (n * π * t))
      (-(n * π) ^ 2 * Real.sin (n * π * t)) t := by
  have h : HasDerivAt (fun t => n * π * t) (n * π) t := by
    simpa using (hasDerivAt_id t).const_mul (n * π)
  convert h.cos.const_mul (n * π) using 1
  ring

theorem sin_mode_ends (n : ℕ) :
    Real.sin ((n : ℝ) * π * 0) = 0 ∧ Real.sin ((n : ℝ) * π * 1) = 0 := by
  constructor
  · simp
  · simp
```
:::

::: solution exr:strm-picone
1. 设 $F = \frac{u}{v} (p_1 u' v - p_2 u v') = p_1 u u' - p_2 u^2 \frac{v'}{v}$。利用 $(p_1 u')' = -Q_1 u$ 和 $(p_2 v')' = -Q_2 v$，
$$ F' = -Q_1 u^2 + p_1 u'^2 + Q_2 u^2 - p_2 \Big( \frac{2 u u' v'}{v} - \frac{u^2 v'^2}{v^2} \Big) , $$
等式右边展开后是同一个表达式。
2. 若$v \ne 0$在$[t_1, t_2]$上成立，则$F$在$C^1$处属于该类，并在$t_1$和$t_2$处消失，其中$u = 0$。因此右边积分等于$0$。三项均非负，故每一项均为零，且$u' v - u v' = 0$推出$(u/v)' = 0$。然后$u = c v$，且$u(t_1) = 0$与$v(t_1) \ne 0$结合得$c = 0$，所以$u = 0$，这为假。
3. 所以$v$在$[t_1, t_2]$中有零点。对于$p_1 = p_2$，这是@thm:strm-comparison在闭区间上的形式，其证明后给出，包含例外情况$v = c u$。该恒等式将其推广到$p_1 \ge p_2$。
:::

::: solution exr:strm-liouville
1. 写出$' = d/dt$，并使用$s' = \sqrt{w/p}$，所以得到$p s' = \sqrt{p w} = m^2$。然后$p y' = p s' (u/m)_s = m u_s - u m_s$，并$(p y')' = s' (m u_{ss} - u m_{ss})$。方程变为$-s' (m u_{ss} - u m_{ss}) + q u / m = \lambda w u / m$。除以$s' m$和$s' m^2 = w$得$-u_{ss} + \big( \frac{q}{w} + \frac{m_{ss}}{m} \big) u = \lambda u$。由于$m > 0$，$u$恰好在$y$为零的地方消失。
2. $u$的Prüfer角满足@eq:strm-pruefer以及$p = 1$和$Q = \lambda - \tilde q$，它的值介于$\lambda - C$与$\lambda + C$之间。由@lem:strm-angle-comparison知，$\theta_{\lambda - C} \le \theta \le \theta_{\lambda + C}$，其中$\theta_\mu$是常系数$\mu$在相同起点$0$下的角度。当$\mu > 0$时，角度$\theta_\mu$就是$\sin(\sqrt\mu \, s)$的角度，因此$\theta_\mu(\ell) \ge k\pi$当且仅当$\sqrt\mu \, \ell \ge k\pi$；而当$\mu \le 0$时，该角度始终低于$\pi$。在$\lambda = \lambda_k$处，角度为$k\pi$，位于$\ell$处，所以$\theta_{\lambda_k + C}(\ell) \ge k\pi$给出$\lambda_k + C \ge (k\pi/\ell)^2$，而$\theta_{\lambda_k - C}(\ell) \le k\pi$给出$\lambda_k - C \le (k\pi/\ell)^2$。
3. 所以$\lambda_k = (k\pi/\ell)^2 + O(1)$，由此得到@eq:strm-weyl。对于@ex:strm-euler，有$s = \ln(1 + t)$、$\ell = \ln 2$和$m = (1 + t)^{-1/2} = e^{-s/2}$，因此$\tilde q = m_{ss}/m = \frac14$和$C = \frac14$。精确的特征值$(k\pi/\ln 2)^2 + \frac14$满足这一上界。
:::

::: solution exr:strm-green-sum
1. 由@eq:bvp-green-eigen，$\int_0^1 G_0(t, s) \sin(k\pi s) \, ds = \sin(k\pi t)/(k\pi)^2$，乘以$\sqrt2$后得$K \varphi_k = \varphi_k / \lambda_k$。
2. $\varphi_k(\frac12)^2 = 2 \sin^2 \frac{k\pi}{2}$等于$2$当$k$为奇数，等于$0$当$k$为偶数，因此左边是$\frac{2}{\pi^4} \sum_{k \text{ odd}} k^{-4} = \frac{1}{48}$。在右边，是$G_0(\frac12, s) = \frac{s}{2}$当$s \le \frac12$成立，是$\frac{1 - s}{2}$当$s \ge \frac12$成立，所以$\int_0^1 G_0(\frac12, s)^2 \, ds = 2 \int_0^{1/2} \frac{s^2}{4} \, ds = \frac{1}{48}$。
3. $g = G_0(\frac12, \cdot)$的系数是$\langle g, \varphi_k \rangle = K \varphi_k(\frac12) = \varphi_k(\frac12)/\lambda_k$，因此左边是$\sum_k \langle g, \varphi_k \rangle^2$。@thm:strm-expansion第2部分中的帕塞瓦尔恒等式说明，这等于$\| g \|^2$，即右边。
:::

::: solution exr:strm-interlace-modes
1. $y_k$满足$(p y')' + Q_k y = 0$，其中$Q_k = \lambda_k w - q$和$Q_{k+1} - Q_k = (\lambda_{k+1} - \lambda_k) w > 0$。因此，@thm:strm-comparison的例外情形被排除，且$y_{k+1}$在$y_k$的两个相邻零点之间有一个严格零点。在狄利克雷边界条件下，$a$和$b$是$y_k$的零点。
2. $y_k$的零点$a = z_0 < z_1 < \dots < z_k = b$把区间分成$k$个小区间，每个小区间内部都含有$y_{k+1}$的一个零点。由@thm:strm-oscillation，$y_{k+1}$在$(a, b)$中恰好有$k$个零点，所以每个小区间中恰好有一个零点。
3. $y_2$有零点$0.4142$，$y_3$有零点$0.2599$和$0.5874$，分别位于$(0, 0.4142)$和$(0.4142, 1)$。$y_4$有零点$0.1892$、$0.4142$和$0.6818$，分别位于$(0, 0.2599)$、$(0.2599, 0.5874)$和$(0.5874, 1)$。
:::

::: solution exr:strm-sturm-paper
1. 第一部分指出，$V''$在$x$与$X$之间消失并改变符号，次数为$V'$次或更多。此外，从$x$开始计数，$V'$的每一个零点都大于同级的$V''$的零点。
2. 由$V = \rho \sin\theta$和$K \frac{dV}{dx} = \rho \cos\theta$可知，比值$K \frac{dV}{dx} / V$为$\cot\theta$。题设说明$\cot\theta''(x) \le \cot\theta'(x)$，且由于$\cot$在$(0, \pi)$上递减，这意味着$\theta''(x) \ge \theta'(x)$。
3. 角度满足$\theta' = f'(x, \theta)$和$\theta'' = f''(x, \theta)$，且$f = \frac{\cos^2\theta}{K} + G \sin^2\theta$。由$K'' \le K'$和$G'' \ge G'$得到$f' \le f''$。由@lem:strm-angle-comparison，$[x, X]$上成立$\theta' \le \theta''$。$V'$在$x$之后的第$j$个零点，是$\theta'$达到$j\pi$的点；在该点$\theta'' \ge j\pi$，所以$V''$在该点或此前取得它的第$j$个零点。因为$\theta''(X) \ge \theta'(X)$，$V''$的角度至少像$V'$的角度那样经过同样多的$j\pi$层级。
4. 斯图姆取$m$中不递减的$G(x, m)$和不递增的$K(x, m)$，它们从$m'$处的$G', K'$变到$m''$处的$G'', K''$，并取一个不递增的初始比值。他指出，$V''$在$[x, X]$中的变号次数超过$V'$的部分，恰好等于当$m$从$m'$增加到$m''$时$V(X, m)$变号的次数。在角度语言中，引理表明$\theta(X, m)$在$m$中不递减。每当它经过$\pi$的倍数，$V(X, m)$就变号，而解在区间内部增加一个零点。当$G = \lambda w - q$、$K = p$取参数$\lambda$时，$\theta(b, \lambda)$的严格递增是@prop:strm-pruefer-monotone，而数出它经过的$k\pi$层级就得到@thm:strm-oscillation。
:::

::: solution exr:strm-liouville-paper
1. 他的方程是$g \frac{\partial u}{\partial t} = \frac{\partial}{\partial x}\big( k \frac{\partial u}{\partial x} \big) - l u$，在$x$处有$\frac{\partial u}{\partial x} - h u = 0$，在$X$处有$\frac{\partial u}{\partial x} + H u = 0$。函数$V$满足他的方程（A），即$\frac{d}{dx}\big( k \frac{dV}{dx} \big) + (g r - l) V = 0$，并满足相同的条件（B）。所以$p = k$、$q = l$、$w = g$和$\lambda = r$。
2. 在$x$处，条件是$k V' = h k \, V$，所以$\cot\alpha = h k$，其中$\alpha \in (0, \frac{\pi}{2}]$适用于$0 \le h < \infty$，而$\alpha = 0$适用于$h = \infty$。在$X$处，$k V' = -H k \, V$，所以$\cot\beta = -H k$，其中$\beta \in [\frac{\pi}{2}, \pi)$成立，且$\beta = \pi$适用于$H = \infty$。这些是@exr:strm-lower-bound的角，其恒等式给出$r \int g V^2 \ge \int l V^2$。如果$l \ge 0$并非处处等于$0$，则右边为正，因为$V$仅有孤立零点。
3. 不同根意味着（C）式函数在每个根处改变符号。在本章中，这表现为$\theta(b, \lambda)$在@prop:strm-pruefer-monotone中的严格递增，即每一层仅被穿过一次，同时还有@prop:strm-simple，使得每个特征值对应一个特征函数。
4. $u(x, t) = \sum_n A_n e^{-r_n t} V_n(x)$，其中$A_n = \int_x^X g f V_n \, dx / \int_x^X g V_n^2 \, dx$，系数属于以$g$为权的加权内积。
:::
