---
title: 答案与解法
---

## 自我检测

::: answer chk:logi-family
1. 固定点$p_\mu$在$1 < \mu \le 3$时吸引；当$\mu < 3$时，其乘数在$(-1, 1)$中；在$\mu = 3$时，由@thm:logi-global可知其乘数为1。取$\mu = 1 + hr$，这就意味着$0 < h \le 2/r$。
2. 当$\mu = 2.5$时，$p_\mu = 0.6$，乘数为$2 - \mu = -0.5$。当$\mu = 4$时，$p_\mu = \frac34$，乘数为$-2$。
3. 在$I$上，映射$f$递减，所以轨道从$p_\mu$的一侧跳到另一侧，因此@lem:logi-monotone不适用。映射$f^2$在$I$上递增，所以该引理适用。
:::

::: answer chk:logi-period-doubling
1. 这个周期是$\{ \frac12, \frac{1 + \sqrt5}{4} \} = \{ 0.5, 0.809 \}$，它的乘数是$5 - (\sqrt5)^2 = 0$。
2. 乘数是$5 - 6 = -1$。该周期不再吸引，附近产生一个吸引的$4$-周期。
3. 是的。每个$\mu > 3$都给出一个$2$-周期，这里为$\{ \frac37, \frac67 \}$，但它的乘数$-\frac54$表明它是排斥的。
:::

::: answer chk:logi-sharkovskii
1. $7 \triangleright 10 \triangleright 12 \triangleright 24 \triangleright 96 \triangleright 64 \triangleright 1$，因为$10 = 2 \cdot 5$，$12 = 4 \cdot 3$，$24 = 8 \cdot 3$和$96 = 32 \cdot 3$。
2. 这里$20 = 4 \cdot 5$。它强制$40 = 8 \cdot 5$、$28 = 4 \cdot 7$和$16$存在，而不强制$3$或$5$，因为它们在它之前出现。
3. 不是。$6 = 2 \cdot 3$在$10 = 2 \cdot 5$之前，所以素数周期$6$的点会强制素数周期$10$的点存在。
:::

::: answer chk:logi-li-yorke
1. 由于$3.835 > 1 + \sqrt8$，该映射有一个$3$-周期，因而有所有周期。只有$3$-周期吸引，见@cor:logi-one-cycle。
2. 不是。对每个$n$，距离$|f^n(x) - f^n(y)|$都等于$q_2 - q_1$，所以它的下极限为正。
3. 不一定。假设要求的是周期$3$的点，而素周期$5$的点并不强制它存在（@exr:logi-period-five）。
:::

::: answer chk:logi-schwarzian
1. 对于$e^x$，各阶导数都是$e^x$，并且$S f = 1 - \frac32 = -\frac12$。对于$x^3$，$S f = 6/(3x^2) - \frac32 (6x/(3x^2))^2 = 2/x^2 - 6/x^2 = -4/x^2$。
2. 为负，这是把@prop:logi-schwarzian-composition应用两次得到的。
3. 临界点$\frac12$，以及该周期中的各点。
:::

::: answer chk:logi-feigenbaum
1. $\mu_5 \approx \mu_4 + (\mu_4 - \mu_3)/\delta = 3.564407 + 0.020317/4.669 = 3.568758$。表给出的值为$3.568759$。
2. $\mu_\infty \approx s_3 + (s_3 - s_2)/(\delta - 1) = 3.5546409 + 0.0560792/3.6692 = 3.569925$，比真值低$2 \cdot 10^{-5}$。
3. 乘数是$0$，由@prop:logi-superstable得到。不是：同一命题表明，$4$-周期是唯一的吸引周期。
:::

::: answer chk:logi-kneading
1. $RRR\ldots$较大：公共部分是$RR$，有两个字母$R$，且$L < R$。 $RLLL\ldots$较大：公共部分是$RLL$，有一个字母$R$，所以第四个字母的顺序相反。
2. @thm:logi-global的证明表明，$f_\mu$把$I = [\frac12, \frac{\mu}{4}]$映入自身，所以对一切$k$都有$f_\mu^k(\frac12) \ge \frac12$。若对某个$k \ge 1$等号成立，则$\frac12$会落在某个周期上，而该周期不是不动点，因为$f_\mu(\frac12) = \frac{\mu}{4} > \frac12$。当$\mu \le 3$时，所有轨道都趋于不动点，所以不存在这样的周期。因此每个字母都是$R$。
3. $W_3 = RLRRRLR$有五个字母 $R$，所以是 $x = L$ 和 $W_4 = RLRRRLR\,L\,RLRRRLR$。
:::

## 练习题

::: solution exr:logi-fixed-multipliers
1. 乘数$2 - \mu$在$\mu = 2$处为零，此时$p_2 = \frac12$，并在$\mu = \frac52$处等于$-\frac12$。
2. $f_\mu$的不动点也是$f_\mu^2$的不动点，所以$f_\mu(x) - x = -x (\mu x - \mu + 1)$整除$f_\mu^2(x) - x$。展开得
$$ f_\mu^2(x) - x = -x (\mu x - \mu + 1) \bigl( \mu^2 x^2 - \mu (\mu + 1) x + \mu + 1 \bigr) . $$
在$\mu = 3$时，二次因式为$9x^2 - 12x + 4 = (3x - 2)^2$，并且$\mu x - \mu + 1 = 3x - 2$。
3. 由中值定理，$f_\mu(x) - p_\mu = f_\mu'(\xi)(x - p_\mu)$在$\xi$介于$x$与$p_\mu$之间。在$p_\mu$附近，$f_\mu'(\xi)$接近$2 - \mu$，因此当$\mu < 2$时为正，当$\mu > 2$时为负。在第一种情况下，$f_\mu(x) - p_\mu$与$x - p_\mu$同号，在第二种情况下则异号。轨道保持接近$p_\mu$，因为$p_\mu$具有吸引作用。
:::

::: solution exr:logi-seven-halves
1. $f(\frac37) = \frac72 \cdot \frac37 \cdot \frac47 = \frac67$和$f(\frac67) = \frac72 \cdot \frac67 \cdot \frac17 = \frac37$。在公式中，$(\mu + 1)(\mu - 3) = \frac92 \cdot \frac12 = \frac94$，且$q_{1,2} = (\frac92 \mp \frac32)/7 = \frac37, \frac67$。
2. $f'(x) = \frac72 (1 - 2x)$给出$f'(\frac37) = \frac12$和$f'(\frac67) = -\frac52$，乘积为$-\frac54 = 5 - (\frac52)^2$。不动点$p_\mu = \frac57$的乘数为$2 - \frac72 = -\frac32$。两者都不吸引。
3. $\mu_2 = 3.449 < 3.5 < \mu_3 = 3.544$，所以吸引周期为$4$。数值上为$0.38282$，$0.50088$，$0.82694$，$0.87500$。
:::

::: solution exr:logi-order
1. 顺序从$3, 5, 7, 9, 11, 13, 15, 17$开始，到$16, 8, 4, 2, 1$结束。
2. 周期$6 = 2 \cdot 3$强制所有数存在，奇数$m \ge 3$除外。周期$9$强制所有数存在，$3$、$5$和$7$除外。周期$16$强制$8$、$4$、$2$和$1$存在。
3. 设$n = 2^a m$且$m \ge 3$为奇数是一个周期。则$n \triangleright 2^a (m + 2) \triangleright 2^a (m + 4) \triangleright \cdots$，因此由@thm:logi-sharkovskii可知，所有这些都是周期。若所有周期都是$2$的幂，且$2^a$是一个周期，则所有较小的$2$的幂也是周期。因此，该集合是$\{ 1, 2, \ldots, 2^a \}$，对应最大的周期$2^a$，或在没有最大周期时，是所有$2$的幂。
:::

::: solution exr:logi-euler
1. $y_{n+1} = (1 + hr) y_n - hr \, y_n^2/K = \mu y_n \bigl( 1 - hr \, y_n/(\mu K) \bigr)$。两边乘以$hr/(\mu K)$得$x_{n+1} = \mu x_n (1 - x_n)$。
2. 映射$f_\mu$把$[0, 1]$映入自身，当且仅当$\mu/4 \le 1$，即$h \le 3/r$。当$h > 3/r$时，点$x_0 = \frac12$给出$x_1 = \mu/4 > 1$和$x_2 < 0$。当$x < 0$时，有$f_\mu(x) = \mu x (1 - x) < \mu x < x$，所以$x_n$递减，并趋于$-\infty$，因为$0$以下没有不动点。种群$y_n$变为负数。
3. 这里$\mu = 3.2$，迭代趋于$2$-周期$q_1 = 0.51304$，$q_2 = 0.79946$（@exr:logi-two-cycle-global）。取$y = \mu K x/(hr) = 1.4545 x$时，数值为$0.7462$和$1.1628$，分居容量$1$的两侧。
:::

::: solution exr:logi-superstable-two
1. $f_\mu(\frac12) = \frac{\mu}{4}$和$f_\mu(\frac{\mu}{4}) = \mu^2 (4 - \mu)/16$。当$\mu^2 (4 - \mu) = 8$时，它等于$\frac12$，即$\mu^3 - 4\mu^2 + 8 = 0$，且$(\mu - 2)(\mu^2 - 2\mu - 4) = \mu^3 - 4\mu^2 + 8$。
2. 根为$2$和$1 \pm \sqrt5$。只有$1 + \sqrt5 = 3.236$在$(2, 4]$内，且此时$f_\mu(\frac12) = \frac{1 + \sqrt5}{4} \ne \frac12$，所以素周期为$2$。又有$3 < 3.236 < 3.449$。
3. 在$\mu = 1 + \sqrt5$时，$(\mu + 1)(\mu - 3) = (2 + \sqrt5)(\sqrt5 - 2) = 1$，所以$q_{1,2} = (2 + \sqrt5 \mp 1)/(2 + 2\sqrt5)$。由此得到$q_1 = \frac12$和$q_2 = (3 + \sqrt5)/(2 + 2\sqrt5) = \frac{1 + \sqrt5}{4}$。乘数是$5 - (\sqrt5)^2 = 0$。
:::

::: solution exr:logi-schwarzian-examples
1. $f' = \mu (1 - 2x)$、$f'' = -2\mu$和$f''' = 0$，所以$S f = -\frac32 \bigl( 2/(1 - 2x) \bigr)^2 = -6/(1 - 2x)^2$。
2. $f' = 3(x^2 - 1)$，$f'' = 6x$，$f''' = 6$，和
$$ S f = \frac{2}{x^2 - 1} - \frac32 \cdot \frac{4x^2}{(x^2 - 1)^2} = -\frac{2(2x^2 + 1)}{(x^2 - 1)^2} < 0 . $$
3. 设$\Delta = ad - bc$，则$f' = \Delta/(cx + d)^2$，$f''/f' = -2c/(cx + d)$，$f'''/f' = 6c^2/(cx + d)^2$。所以$S f = 6c^2/(cx + d)^2 - \frac32 \cdot 4c^2/(cx + d)^2 = 0$。
4. 把$f'(x) = a \prod_i (x - a_i)$写成实系数$a_i$，其中至少有一个。于是$N = f''/f' = \sum_i 1/(x - a_i)$，$N' = -\sum_i 1/(x - a_i)^2 < 0$，所以$S f = N' - \frac12 N^2 < 0$。
5. $f' = 3x^2 + 1$, $f'' = 6x$, $f''' = 6$, 所以 $S f(0) = 6 > 0$。方程 $f'$的根是 $\pm i/\sqrt3$，它们不是实数。
:::

::: solution exr:logi-period-three-hand
1. 这些值给出周期$0 \mapsto \frac12 \mapsto 1 \mapsto 0$。在$[0, \frac12]$上，$f(x) = \frac12 + x > x$；在$[\frac12, 1]$上，$f(x) = 2 - 2x$；不动点为$\frac23$。
2. $f(\frac13) = \frac56$ 和 $f(\frac56) = 2 - \frac53 = \frac13$。
3. $f(I) = J$和$f(J) = [0, 1]$，所以$I \to J$，$J \to I$和$J \to J$。设$x \in I$沿循环走。于是$x_1 = \frac12 + x$，$x_2 = 2 - 2x_1 = 1 - 2x$，$x_3 = 2 - 2x_2 = 4x$和$x_4 = 2 - 8x$。令$x_4 = x$得$x = \frac29$，轨道$\frac29, \frac{13}{18}, \frac59, \frac89$沿循环走。这四个点互不相同，所以最小周期为$4$。
4. 由@thm:logi-period-three可知，每个$n \ge 1$都成立。
:::

::: solution exr:logi-newton-superstable
1. 由@exr:logi-superstable-two的第一部分可得$G$。在@eq:logi-parameter-derivative中，$x_1 = \frac{\mu}{4}$和$x_1' = \frac14$，且$x_2' = \frac{\mu}{4}(1 - \frac{\mu}{4}) + \mu (1 - \frac{\mu}{2}) \frac14 = \frac{\mu}{2} - \frac{3\mu^2}{16}$，也就是$G'(\mu)$。
2. $G(3.2) = 0.012$和$G'(3.2) = -0.32$，因此该步骤得到$3.2375$，误差为$1.4 \cdot 10^{-3}$。接下来的两个步骤得到$3.2360701$和$3.2360679775$，误差分别为$2 \cdot 10^{-6}$和$5 \cdot 10^{-12}$。
3. $G'$在$\mu = \frac83$处为零，此处$G$取最大值$\frac{16}{27} - \frac12 > 0$。在这点附近，步长$G/G'$非常大：从$2.7$出发，下一步到$8.17$，落在$[0, 4]$之外。
:::

::: solution exr:logi-doubling-operator
1. $D(\mathrm{id})(x) = \frac23 + x$在$[0, \frac13]$上，$2 - 3x$在$[\frac13, \frac23]$上，且$x - \frac23$在$[\frac23, 1]$上。不动点是$\frac12$。点$x \in [0, \frac13]$前往$\frac23 + x$再返回$x$，因此其基本周期为$2$。基本周期为$\{ 1, 2 \} = \{ 1 \} \cup 2 \{ 1 \}$。
2. 这里$S$包含所有数字，除了$3$，而$D g$的周期是$1$以及数字$2k$与$k \ne 3$。因此$10$、$12$和$20$是周期，而$3$和$6$不是。
3. 证明表明，除$z$外，每个周期点都落在外三段中，且最小周期为偶数。外三段不含不动点，因为$F$把它们互换。所以$z$是唯一的不动点，也不存在其他奇数周期。
:::

::: solution exr:logi-kneading-word
1. 轨道是$0.87464$，$0.38360$，$0.82724$，$0.5$，所以$K = RLRC$。
2. 在$s_1$以下它是$RRR\ldots$，在其以上它是$RLRL\ldots$。第二个点$f_\mu^2(\frac12)$在$s_1$处穿过$\frac12$，轨道随之沿着$2$-周期运动，该周期的点$q_1$在$s_1$之前位于$\frac12$之上，之后位于其下。
3. 长度$\ell_n$满足$\ell_1 = 1$和$\ell_{n+1} = 2 \ell_n + 1$，所以$\ell_n = 2^n - 1$。设$r_n$为字母$R$在$W_n$中的个数，且$r_1 = 1$。若$r_n$为奇数，则$x = L$为奇数，$r_{n+1} = 2 r_n$为偶数。若$r_n$为偶数，则$x = R$为奇数，$r_{n+1} = 2 r_n + 1$为偶数。因此$r_n$为奇数当且仅当$n$为奇数；$x$在$L$为奇数时为$n$，在$R$为偶数时为$n$。
:::

::: solution exr:logi-tent-periods
1. 当$n = 1$时，这就是定义。映射$T$以斜率$\pm 2$把每个区间$[k 2^{-n}, (k + 1) 2^{-n}]$线性地映到区间$[k' 2^{-(n-1)}, (k' + 1) 2^{-(n-1)}]$上，而由归纳法，$T^{n-1}$把它映到$[0, 1]$上，斜率为$\pm 2^{n-1}$。在$2^n$个区间中的每一个上，$T^n(x) - x$都严格单调且变号，所以恰有一个零点。满足$0 < j < 2^n$的公共端点$j 2^{-n}$不是不动点，因为$T^n$把它映到$0$或$1$。所以共有$2^n$个不动点，共轭映射$h$把它们映到$f_4^n$的不动点。
2. $T^3$有$8$个不动点：是$T$的不动点的$0$和$\frac23$，以及两个$3$循环$\frac27 \mapsto \frac47 \mapsto \frac67$和$\frac29 \mapsto \frac49 \mapsto \frac89$。经$h(x) = \sin^2(\pi x/2)$作用后，它们变为$\sin^2(\pi/7), \sin^2(2\pi/7), \sin^2(3\pi/7) = 0.1883, 0.6113, 0.9505$和$\sin^2(\pi/9), \sin^2(2\pi/9), \sin^2(4\pi/9) = 0.1170, 0.4132, 0.9698$。
3. 不动点$0$的乘子为$4$。$(0, 1)$中长度为$f_4$的周期来自$(0, 1)$中避开$\frac12$的一个$T$周期，因为$\frac12 \mapsto 1 \mapsto 0$。在该处$h$可微，且$h' \ne 0$；对$f_4^n \circ h = h \circ T^n$应用链式法则可知，其乘子为$(T^n)' = \pm 2^n$。所以每个周期都是排斥的。
:::

::: solution exr:logi-feigenbaum-compute
1. `Superstable(15)`返回$s_0, \ldots, s_{11}$以及$n = 12$处`Newton`的误差。间隔$s_{12} - s_{11}$约为$5 \cdot 10^{-8}$，而$G$沿一条$4096$步的轨道计算。在根附近，其舍入误差超出步长$10^{-15} \mu$所能分辨的范围，所以步长始终不会低于容差。比值为$\delta_9 = 4.669201157$和$\delta_{10} = 4.669201190$，所以它们给出$\delta$，精确到大约七位数字。
2. 各比值为 $-2.6547$，$-2.5318$，$-2.5087$，$-2.5041$，$-2.5032$，$-2.50296$，$-2.50292$，$-2.502910$，$-2.5029084$，$-2.5029079$。最后一个与 $-\alpha = -2.5029078750$ 有七位数字一致。
3. 正弦族给出$s_1 = 0.7777338$、$s_2 = 0.8463822$、$s_3 = 0.8614504$、$s_4 = 0.8646942$，比值为$4.0457$、$4.5559$、$4.6452$、$4.6641$、$4.6681$、$4.66897$、$4.66915$、$4.66919$、$4.669199$。正如@thm:logi-feigenbaum所述，它们趋近于同一个$\delta$，不过最初的几个比值与逻辑斯蒂族的不同。
:::

::: solution exr:logi-lean
```lean
import Mathlib.Dynamics.PeriodicPts.Lemmas
import Mathlib.Algebra.Order.Field.Rat
import Mathlib.Tactic.NormNum

/-- The logistic map with `μ = 7/2`, on the rationals. -/
def logi (x : ℚ) : ℚ := 7 / 2 * x * (1 - x)

theorem logi_three : logi (3 / 7) = 6 / 7 := by
  norm_num [logi]

theorem logi_six : logi (6 / 7) = 3 / 7 := by
  norm_num [logi]

theorem logi_isPeriodicPt : Function.IsPeriodicPt logi 2 (3 / 7) := by
  show logi^[2] (3 / 7) = 3 / 7
  rw [Function.iterate_succ_apply', Function.iterate_one, logi_three, logi_six]

theorem logi_not_fixed : ¬ Function.IsFixedPt logi (3 / 7) := by
  intro h
  have h' : logi (3 / 7) = 3 / 7 := h
  rw [logi_three] at h'
  norm_num at h'

theorem logi_minimalPeriod : Function.minimalPeriod logi (3 / 7) = 2 :=
  Function.minimalPeriod_eq_prime logi_isPeriodicPt logi_not_fixed
```

该文件已对照 Mathlib 检查。
:::

::: solution exr:logi-two-cycle-global
1. 映射$f_\mu$在$I$上递减，其中$f_\mu(\frac12) = \frac{\mu}{4}$和$f_\mu(\frac{\mu}{4}) = \mu^2 (4 - \mu)/16$。由@exr:logi-superstable-two，这至少为$\frac12$，当且仅当$(\mu - 2)(\mu^2 - 2\mu - 4) \le 0$，而这对$2 \le \mu \le 1 + \sqrt5$成立。所以$f_\mu(I) \subseteq I$，而$f_\mu^2$是$I$上两个递减映射的复合，在$I$上递增。
2. $q_1 \ge \frac12$意味着$1 \ge \sqrt{(\mu + 1)(\mu - 3)}$，即$\mu^2 - 2\mu - 4 \le 0$。此外有$q_2 = f_\mu(q_1) \le \frac{\mu}{4}$，且由@prop:logi-two-cycle得$q_1 < p_\mu < q_2$。$f_\mu^2$的不动点为$0$、$p_\mu$、$q_1$和$q_2$，以及$0 \notin I$。
3. $f_\mu^2(x) - x$的四个根互不相同，所以都是单根，且在每个根处变号。在$p_\mu$处，$f_\mu^2$的斜率为$(2 - \mu)^2 > 1$，所以$f_\mu^2(x) - x$在那里由负变正。因此它在$[\frac12, q_1)$上为正，在$(q_1, p_\mu)$上为负，在$(p_\mu, q_2)$上为正，在$(q_2, \frac{\mu}{4}]$上为负。由于$f_\mu^2$在$I$上递增且固定$q_1$、$p_\mu$和$q_2$，它把$[\frac12, q_1]$、$[q_1, p_\mu]$、$[p_\mu, q_2]$和$[q_2, \frac{\mu}{4}]$各自映到自身。对每个区间分别应用@lem:logi-monotone，再结合上面的符号，$[\frac12, p_\mu)$中的点的轨道趋于$q_1$，$(p_\mu, \frac{\mu}{4}]$中的点的轨道趋于$q_2$。
4. 对于$x \in (0, 1)$，$f_\mu(x) \in (0, \frac{\mu}{4}]$。若它位于$\frac12$之下，轨道会增大但仍保持在$\frac12$之下，因为$f_\mu(t) > t$在$(0, p_\mu)$上，且它无法收敛到$\frac12$之下，因为那里没有不动点。因此，存在某个$f_\mu^k(x)$位于$I$内。由第3部分可知，该点在$f_\mu^2$作用下的轨道趋向于$q_1$或趋向于$q_2$，除非它是$p_\mu$，那么它的$f_\mu^{2n+1}$趋向于周期中的另一个点。
:::

::: solution exr:logi-period-five
1. $1 \mapsto 3 \mapsto 4 \mapsto 2 \mapsto 5 \mapsto 1$.
2. $f(I_1) = [3, 5] = I_3 \cup I_4$、$f(I_2) = [4, 5] = I_4$、$f(I_3) = [2, 4] = I_2 \cup I_3$和$f(I_4) = [1, 2] = I_1$。所以边是$I_1 \to I_3$、$I_1 \to I_4$、$I_2 \to I_4$、$I_3 \to I_2$、$I_3 \to I_3$和$I_4 \to I_1$。
3. 只有$I_4$覆盖$I_1$，只有$I_1$和$I_2$覆盖$I_4$。所以循环$I_1 \to A \to B \to I_1$需要$B = I_4$和$A \in \{ I_1, I_2 \}$，但$I_1$两者都不覆盖。经过$I_2$的循环是$I_2 \to I_4 \to I_1 \to I_2$，而$I_1$不覆盖$I_2$。经过$I_4$的循环会经过$I_1$。因此长度为$3$的循环留在$I_3$中。在$I_3$上，$f(x) = 10 - 2x$，其中有不动点$\frac{10}{3}$，且$|f(x) - \frac{10}{3}| = 2 |x - \frac{10}{3}|$。所以$I_3$中的每个点都会离开它。
4. 整数$1, \ldots, 5$的周期为$5$，所以最小周期为$3$的点及其各次像都落在区间$I_i$内。每个$f(I_i)$都是若干完整区间的并集，因此，若$x \in I_i$且$f(x)$落在$I_j$内，则$I_i \to I_j$。于是轨道沿一个长度为$3$的环路走；由第3部分，这迫使它是一个不动点，即$\frac{10}{3}$。所以不存在最小周期为$3$的点，但存在最小周期为$5$的点。
:::

::: solution exr:logi-convex
1. 设 $N = f''/f'$，所以 $(\log |f'|)' = N$。则 $u' = -\frac12 u N$ 和 $u'' = -\frac12 (u' N + u N') = u \bigl( \frac14 N^2 - \frac12 N' \bigr)$。因此 $-2u''/u = N' - \frac12 N^2 = S f$ 由 @eq:logi-schwarzian-n 得出。
2. $|f'|$在$x$处的正局部极小值是$u$的局部极大值，这需要$u''(x) \le 0$。但$S f < 0$给出$u'' > 0$。
3. 对$f_\mu$在$x < \frac12$上，$u = (\mu (1 - 2x))^{-1/2}$和$u'' = 3\mu^2 (\mu (1 - 2x))^{-5/2}$，所以$-2u''/u = -6/(1 - 2x)^2$。$x > \frac12$的情形相同。对莫比乌斯映射$u = |cx + d|/\sqrt{|ad - bc|}$，它在$-d/c$两侧都是线性的，所以$S f = 0$。
:::

::: solution exr:logi-sharkovskii-full
1. 令 $x_1 < \cdots < x_n$ 为该循环，$j$ 为满足 $f(x_j) > x_j$ 的最大下标，因此 $I = [x_j, x_{j+1}]$ 覆盖自身。Sharkovskii 的论证找到另一个区间 $K$，它位于该循环的点与 $I \to K \to I$ 之间。该回环给出 $y \in I$ 与 $f(y) \in K$ 及 $f^2(y) = y$。若 $y$ 是不动点，则它应位于 $I \cap K$ 中，而该集合为空集或为该循环的一个点，且该循环的点的素周期为 $n \ge 2$。所以 $y$ 的素周期为 $2$。
2. 取$m$为大于$1$的最小奇数周期。可以归纳证明：在$k$步中从$I_1$覆盖到的区间，每步增加一个，从而得到环路$I_1 \to \cdots \to I_{m-1}$。还可以证明，$I_{m-1}$覆盖每个满足$j$为奇数的$I_j$。考虑一个长度为$k$的环路，它不是更短环路的重复，也不是$I_1 \to I_1 \to \cdots$。如@thm:logi-period-three的证明中那样，它给出的点不在该周期上，所以其最小周期为$k$。
3. 对于$b = a$和$m' > m$，使用$g = f^{2^a}$。在$g$下，该点的素周期（基本周期）为$m$；在奇数情形下，得到在$g$下素周期为$m'$的点。根据@lem:logi-iterate-period，其在$f$下的素周期为$2^c m'$，且$c \le a$。若$c < a$，则$f$的素周期为$2^c m'$；将情形$b > a$应用于$2^c m'$和$2^a m'$，可得素周期$2^a m'$。
:::

::: solution exr:logi-li-yorke-chaos
1. 对于一个$3$-循环$x < y < z$，或者$f(x) = y$、$f(y) = z$、$f(z) = x$、$a = x$与$f^3(a) = a$一起成立，或者循环方向相反，此时$a = z$给出反向不等式。满足$f^3(a) < a$的点符合假设条件，它不具有周期$3$，甚至可能根本不是周期点。
2. 他们的引理指出：若$f(I) \supseteq J$对紧区间成立，则$J = f(Q)$对紧区间$Q \subseteq I$成立；并且，若区间序列$I_n$满足$f(I_n) \supseteq I_{n+1}$，则存在一点$x$，使得对所有$n$都有$f^n(x) \in I_n$。前者是@prop:logi-covering的第2部分，后者是无穷序列情形的第3部分。
3. 对于参数区间中的每一个$r$，他们从两个区间$K = [b, c]$和$L = [a, b]$中选取一个序列，使得$L$只在平方时刻$n = k^2$出现，其频率由$r$决定。该引理给出一个随之变化的点。两个不同的参数给出在无穷多个平方时刻上不一致的序列，他们证明这使上极限保持为正。在平方时刻之间，这两个点在$K$上一起运行越来越长的时间段，他们证明这使两条轨道靠近，从而得到下极限$0$。
4. 如果$x \in S$趋于一个周期，那么该周期中存在一点$p$，使得$f^n(x) - f^n(p) \to 0$。于是$\limsup |f^n(x) - f^n(p)| = 0$，而这是定理所排除的。
:::
