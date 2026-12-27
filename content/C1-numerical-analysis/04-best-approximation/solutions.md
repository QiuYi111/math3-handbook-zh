---
title: 答案与解法
---

## 自我检测

::: answer chk:bap-normed
1. $\lVert x \rVert_1 = 1$、$\lVert x \rVert_2 = \sqrt{2/3} \approx 0.816$和$\lVert x \rVert_\infty = 1$。链条读作$1 \le \sqrt{2} \cdot 0.816 \approx 1.155 \le 2$。
2. 证明需要闭且有界的集合$\{ w \in W : \lVert w \rVert \le 2 \lVert f \rVert \}$是紧致的。在无限维空间中，闭且有界的集合未必是紧致的，最小化序列可能没有收敛的子列。
3. 2-范数中的最佳常数是平均值 $\frac{1}{2} \int_{-1}^{1} x^2 \, dx = \frac{1}{3}$。
:::

::: answer chk:bap-least-squares
1. 方程是 $c_0 + \frac{1}{2} c_1 = \frac{1}{3}$ 和 $\frac{1}{2} c_0 + \frac{1}{3} c_1 = \frac{1}{4}$。其解为 $c_1 = 1$、$c_0 = -\frac{1}{6}$，因此直线是 $x - \frac{1}{6}$。
2. $p_0 = 1$，$p_1 = x - \frac{1}{2}$和$p_2 = x^2 - x + \frac{1}{6}$。
3. $\int_{-1}^{1} \frac{1}{2}(3x^2 - 1) \, dx = \frac{1}{2}(2 - 2) = 0$.
:::

::: answer chk:bap-chebyshev
1. $T_5 = 16 x^5 - 20 x^3 + 5x$，和 $T_5(\cos \frac{\pi}{5}) = \cos \pi = -1$。
2. 填入$x = 1 + t$。关于$x$的首一三次多项式是关于$t \in [-1, 1]$的首一三次多项式，因此最小范数为$2^{-2} \lVert T_3 \rVert_\infty = \frac{1}{4}$，由$\frac{1}{4} T_3(x - 1)$达到。
3. 利用$n = 5$和$\lVert \sin^{(6)} \rVert_\infty \le 1$可得上界为$1/(2^5 \cdot 6!) = 1/23040 \approx 4.3 \cdot 10^{-5}$。
:::

::: answer chk:bap-minimax
1. 误差$f - c$取遍$\min f - c$与$\max f - c$之间的所有值，所以当这两者大小相等、符号相反时，最大范数最小。此时误差在两点以相反符号达到$\pm (\max f - \min f)/2$，这就是$n + 2$对$n = 0$的情形。
2. 符号在$n + 2 = 3$个点上交替，所以由@prop:bap-de-la-vallee-poussin得$0.09 \le E_1(f)$，此误差的最大范数至少为$0.12$，因而它给出上界。
3. 未知数是$n + 1$的$p$的系数以及水平$E$，因此线性方程组需要$n + 2$个方程。另外，@thm:bap-equioscillation要求在$n + 2$个点上交替。
:::

::: answer chk:bap-series
1. $x^3 = \frac{3}{4} T_1 + \frac{1}{4} T_3$，所以$a_1 = \frac{3}{4}$，$a_3 = \frac{1}{4}$，其他系数是$0$。
2. 这根旗杆位于$2 = \frac{1}{2}(\rho + \rho^{-1})$，所以$\rho = 2 + \sqrt{3} \approx 3.73$。每增加一度，就多给出$\log_{10} \rho \approx 0.57$位数字。
3. $\operatorname{sign} x$有一个大小为$2$的跳跃，所以$V = 2$且$\lvert a_k \rvert \le 4/(\pi k)$。真正的奇数系数是$\frac{4}{\pi} (-1)^{(k - 1)/2}/k$，所以这个上界是紧的。$\lvert x \rvert$的系数（即它的积分）以快于$k$一次的幂次衰减。
:::

::: answer chk:bap-near-best
1. $b_3 = b_4 = 0$，$b_2 = 3$，$b_1 = 2 + 2 \cdot \frac{1}{2} \cdot 3 = 5$，所以$p(\frac{1}{2}) = 1 + \frac{1}{2} \cdot 5 - 3 = \frac{1}{2}$。直接地，$1 + 2 \cdot \frac{1}{2} + 3 (2 \cdot \frac{1}{4} - 1) = \frac{1}{2}$。
2. 由@eq:bap-degree，$n \approx 12 \log 10/\log 2 \approx 40$。
3. 该公式得出$2/(1 - 4) = -\frac{2}{3}$，以及$\int_{-1}^{1} (2x^2 - 1) \, dx = \frac{4}{3} - 2 = -\frac{2}{3}$。
:::

## 练习题

::: hint exr:bap-t4-t5
两次使用$T_{n + 1} = 2x T_n - T_{n - 1}$，从$T_2 = 2x^2 - 1$和$T_3 = 4x^3 - 3x$开始。
:::

::: solution exr:bap-t4-t5
1. $T_4 = 2x(4x^3 - 3x) - (2x^2 - 1) = 8x^4 - 8x^2 + 1$ 和 $T_5 = 2x T_4 - T_3 = 16 x^5 - 20 x^3 + 5x$。
2. $T_4(\frac{1}{2}) = \frac{1}{2} - 2 + 1 = -\frac{1}{2}$，和 $\cos \frac{4\pi}{3} = -\frac{1}{2}$。
3. 由$T_4 = 8x^4 - 8x^2 + 1$和$x^2 = \frac{1}{2}(T_0 + T_2)$得$x^4 = \frac{1}{8}(3 T_0 + 4 T_2 + T_4)$。
:::

::: hint exr:bap-zeros-t3
零点是 $\cos \frac{(2j - 1)\pi}{6}$，极值点是 $\cos \frac{j \pi}{3}$。
:::

::: solution exr:bap-zeros-t3
1. 零点是 $\frac{\sqrt{3}}{2}$、$0$ 和 $-\frac{\sqrt{3}}{2}$。极值点是 $1, \frac{1}{2}, -\frac{1}{2}, -1$，其中 $T_3 = 1, -1, 1, -1$。
2. $\frac{1}{4} T_3 = x^3 - \frac{3}{4} x$是首一多项式，其最大范数为$\frac{1}{4} \lVert T_3 \rVert_\infty = \frac{1}{4}$。
3. $x(x^2 - 1)$在$\pm 1/\sqrt{3}$处取得极值，其大小为$2/(3\sqrt{3}) \approx 0.385$。大约是$1.54$倍大。
:::

::: hint exr:bap-ls-line
Gram矩阵是$H_2$，右边是$(\int_0^1 e^{x} \, dx, \int_0^1 x e^{x} \, dx) = (e - 1, 1)$。第三部分中，最小最大直线的误差具有导数为零的双重极值点。
:::

::: solution exr:bap-ls-line
1. $c_1 = 12 \bigl( 1 - \frac{1}{2}(e - 1) \bigr) = 1.6903$ 和 $c_0 = e - 1 - \frac{1}{2} c_1 = 0.8731$。
2. 误差在$x = 1$处最大，为$e - 0.8731 - 1.6903 = 0.1548$。
3. 误差 $e^{x} - c - (e - 1)x$ 在两端等于 $1 - c$，且在 $x^* = \log(e - 1) = 0.5413$ 处最小。大小相等但符号交替的误差给出 $c = 0.8941$ 和 $E_1 = 0.1059$。最小二乘线的误差最大，为 $1.46$ 倍。
:::

::: hint exr:bap-check-alternation
找出每个误差的极值，并统计它们交替出现的点数。对于一条直线，需要3个点；对于二次曲线，需要4个点。
:::

::: solution exr:bap-check-alternation
1. 对。误差$x^2 - \frac{1}{2}$在$-1, 0, 1$处等于$\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}$，三点。
2. 对。误差$x^3 - \frac{3}{4} x = \frac{1}{4} T_3$在$T_3$的四个端点处交替出现。
3. 错误。误差$x^2 - x$仅在$\frac{1}{2}$处达到其极值$-\frac{1}{4}$。最佳直线为$x - \frac{1}{8}$，如@sec:bap-minimax所示。
:::

::: hint exr:bap-strict-convex
假设$p \ne q$在距离$d > 0$处都达到最优，并将定义应用于$(f - p)/d$和$(f - q)/d$。
:::

::: solution exr:bap-strict-convex
1. 若$d = 0$则$f \in W$，且$f$是其自身的唯一最佳逼近。否则$u = (f - p)/d$和$v = (f - q)/d$的范数为$1$和$u \ne v$。则$\lVert f - \frac{1}{2}(p + q) \rVert = d \lVert \frac{1}{2}(u + v) \rVert < d$，且$\frac{1}{2}(p + q) \in W$比最佳逼近更近，这不可能。
2. 根据平行四边形法则，$\lVert \frac{1}{2}(u + v) \rVert_2^2 = 1 - \lVert \frac{1}{2}(u - v) \rVert_2^2 < 1$对于$u \ne v$的范数$1$。
3. $\lVert 1 \rVert_\infty = \lVert x \rVert_\infty = 1$，并且$\frac{1}{2}(1 + x)$也在$x = 1$处达到$1$。
:::

::: hint exr:bap-nonhaar
看$x = 0$和$x = \pm 1$处的错误。
:::

::: solution exr:bap-nonhaar
1. 误差$1 - \lvert x \rvert - cx$在$1$处为$x = 0$，在$-c$处为$x = 1$，在$x = -1$处为$c$。它在$[-1, 0]$上及在$[0, 1]$上呈线性变化，因此其最大范数为$\max(1, \lvert c \rvert)$。
2. 每个满足$\lvert c \rvert \le 1$的$cx$都有误差$1$；$W$中没有任何元素能做得更好，因为每个元素在$0$处都取$0$。
3. 唯一性证明取两个最佳逼近之差$q$，并证明它有太多零点。对$\mathcal{P}_n$，非零的$q$至多有$n$个零点。在$W$中，非零元素$x$在$0$处为零，而这里是误差唯一的极值点，所以推不出矛盾。Haar 条件 [@haar1918] 排除了这种情况。
:::

::: hint exr:bap-legendre-rec
$\alpha_k = \langle x p_k, p_k \rangle / \langle p_k, p_k \rangle$ 和 $\beta_k = \langle p_k, p_k \rangle / \langle p_{k - 1}, p_{k - 1} \rangle$。
:::

::: solution exr:bap-legendre-rec
1. 由归纳法可知，$p_k$像$x^{k}$一样只含偶次项或只含奇次项，因此$x p_k^2$是奇函数，它在$[-1, 1]$上的积分为$0$。
2. $\langle 1, 1 \rangle = 2$和$\langle x, x \rangle = \frac{2}{3}$，所以$\beta_1 = \frac{1}{3}$和$p_2 = x^2 - \frac{1}{3}$。然后$\langle p_2, p_2 \rangle = \frac{2}{5} - \frac{4}{9} + \frac{2}{9} = \frac{8}{45}$，所以$\beta_2 = \frac{4}{15}$和$p_3 = x p_2 - \frac{4}{15} x = x^3 - \frac{3}{5} x$。
3. $P_2 = \frac{1}{2}(3x^2 - 1) = \frac{3}{2} p_2$ 和 $P_3 = \frac{1}{2}(5x^3 - 3x) = \frac{5}{2} p_3$。
:::

::: hint exr:bap-best-constant
在1-范数下，考虑当$c$发生微小变化时，$\int \lvert f - c \rvert$如何改变。
:::

::: solution exr:bap-best-constant
1. 在最大范数下，最佳常数是$\frac{1}{2}(e + e^{-1}) = \cosh 1 \approx 1.543$，如@sec:bap-minimax所示。在2-范数下，它是平均值$\frac{1}{2}(e - e^{-1}) = \sinh 1 \approx 1.175$。在1-范数下，它是$1 = e^{0}$，见第2部分。
2. $\int_{-1}^{1} \lvert f - c \rvert \, dx$对$c$的导数是$\{ f < c \}$的长度减去$\{ f > c \}$的长度。当两个长度相等时，它为零，且$e^{x} > 1$恰好在$x > 0$时成立。
3. $1 < 1.175 < 1.543$。这个函数是凸的，在$x = 1$附近上升很快；最大范数对那里的大值最敏感，1-范数最不敏感。
:::

::: hint exr:bap-sqrt-line
误差是凹的，因此其交替点为$0$，一个内点和$1$。
:::

::: solution exr:bap-sqrt-line
1. 设误差为$\sqrt{x} - a - bx$。在$0$和$1$处值相等，得$b = 1$；内部极值出现在$1/(2\sqrt{x}) = 1$处，即$x = \frac{1}{4}$。然后由$-a = -E$和$\frac{1}{4} - a = E$得$a = E = \frac{1}{8}$。
2. 正则方程$c_0 + \frac{1}{2} c_1 = \frac{2}{3}$和$\frac{1}{2} c_0 + \frac{1}{3} c_1 = \frac{2}{5}$给出$\frac{4}{15} + \frac{4}{5} x$。它的最大误差在$x = 0$处为$\frac{4}{15}$，超过$\frac{1}{8}$的两倍。
3. 对于$x = t^2$，误差为$t - \frac{1}{8} - t^2$，在$t = 0, \frac{1}{2}, 1$处取值为$-\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}$。空间$\operatorname{span}\{1, t^2\}$在$[0, 1]$上满足哈尔条件，因此三个交替点可以再次证明答案是最优的。
:::

::: hint exr:bap-abs-coeffs
由对称性可知奇数项系数为零。对于$k = 2m$，将$2 \cos \theta \cos 2m\theta = \cos(2m + 1)\theta + \cos(2m - 1)\theta$应用于$[0, \frac{\pi}{2}]$。
:::

::: solution exr:bap-abs-coeffs
1. $a_{2m} = \frac{2}{\pi} \int_0^{\pi/2} \bigl( \cos(2m + 1)\theta + \cos(2m - 1)\theta \bigr) d\theta = \frac{2}{\pi} \Bigl( \frac{(-1)^{m}}{2m + 1} + \frac{(-1)^{m + 1}}{2m - 1} \Bigr) = \frac{4}{\pi} \cdot \frac{(-1)^{m + 1}}{4m^2 - 1}$，和 $a_0 = \frac{1}{2} \cdot \frac{4}{\pi}$。
2. 由于$\lvert T_k \rvert \le 1$，对于$n = 2M$或$2M + 1$，误差至多为$\frac{4}{\pi} \sum_{m > M} \frac{1}{4m^2 - 1} = \frac{2}{\pi} \sum_{m > M} \Bigl( \frac{1}{2m - 1} - \frac{1}{2m + 1} \Bigr) = \frac{2}{\pi (2M + 1)}$。在$x = 0$处，所有省略项都同号，因此这个上界能达到。
3. 截断误差约为$2/(\pi n) \approx 0.64/n$，和$E_n(\lvert x \rvert) \approx 0.28/n$，因此截断损失了一个约$2.3$的因子。
:::

::: hint exr:bap-remez-exp
误差$e^{x} - f_n$接近$a_{n + 1} T_{n + 1}$，且对大的$k$成立$I_k(1) \approx 2^{-k}/k!$。
:::

::: solution exr:bap-remez-exp
1. 程序打印$E_n \cdot 2^{n} (n + 1)!$，它从$n = 1$时的约$1.12$下降到$n = 4$时的$1.0496$，再降到$n = 8$时的$1.0278$。
2. 截断误差$e^{x} - f_n$是$a_{n + 1} T_{n + 1}$加上许多更小的项，因此它几乎在$T_{n + 1}$的$n + 2$个极值点处等摆动，幅度为$a_{n + 1}$。由@prop:bap-de-la-vallee-poussin可知，$E_n$接近$a_{n + 1} = 2 I_{n + 1}(1) \approx 2^{-n}/(n + 1)!$，其比值趋于$1$。
3. 插值误差与$E_n$的比值趋向于$2$，如@sec:bap-near-best中的输出所示。
:::

::: hint exr:bap-weak-alternation
第一问中，这个和是差商$q[x_0, \dots, x_n]$。第三问中，把结果用于$T_n$的$n + 1$个极值点上的$2^{1 - n} T_n - p$。
:::

::: solution exr:bap-weak-alternation
1. 拉格朗日形式给出$q[x_0, \dots, x_n] = \sum_j q(x_j)/\ell'(x_j)$，即次数为$n$的插值多项式的首项系数。该插值多项式本身是$q$，次数小于$n$，因此其和为$0$。
2. $\ell'(x_j) = \prod_{i \ne j} (x_j - x_i)$有$n - j$个负因子，所以它的符号是$(-1)^{n - j}$。于是每一项$q(x_j)/\ell'(x_j)$的符号与$(-1)^{n}$相同，或为$0$。和为$0$，因此每一项都是$0$，而$q$有$n + 1$个零点。所以$q = 0$。
3. 设$p$是次数为$n$的首一多项式，满足$\lVert p \rVert_\infty \le 2^{1 - n}$，且$q = 2^{1 - n} T_n - p \in \mathcal{P}_{n - 1}$。在按递增次序排列的极值点$\cos(j\pi/n)$处，$T_n$的取值为$\pm 1$，符号交替，所以$\pm (-1)^{j} q(x_j) = 2^{1 - n} \mp (-1)^{j} p(x_j) \ge 0$保持同一符号。第二问给出$q = 0$。
4. 设$p^*$和$p$都是最佳逼近，并设$f - p^*$在$x_0 < \dots < x_{n + 1}$处等于$\sigma (-1)^{j} E_n(f)$。那么$q = p - p^* \in \mathcal{P}_n$满足$\sigma (-1)^{j} q(x_j) = E_n(f) - \sigma (-1)^{j} (f - p)(x_j) \ge 0$。把$n$换成$n + 1$，第二问就给出$q = 0$。
:::

::: hint exr:bap-gauss-nodes
第一问中，取$w_j = \int_a^b \ell_j \, w \, dx$，并使用零点处的拉格朗日基函数。第二问中，写成$q = s p_n + r$，其中$s, r \in \mathcal{P}_{n - 1}$。
:::

::: solution exr:bap-gauss-nodes
1. 每一个$q \in \mathcal{P}_{n - 1}$等于其插值$\sum_j q(x_j) \ell_j$，所以$\int q w = \sum_j q(x_j) \int \ell_j w$。
2. 令$q = s p_n + r$。由于$p_n$与$\mathcal{P}_{n - 1}$正交，积分$\int s p_n w$等于$0$。又因为$p_n(x_j) = 0$，所以$q(x_j) = r(x_j)$。因此$\int q w = \int r w = \sum_j w_j r(x_j) = \sum_j w_j q(x_j)$。
3. 对$i \ne j$有$\ell_j^2 \in \mathcal{P}_{2n - 2}$和$\ell_j(x_i) = 0$，所以$w_j = \sum_i w_i \ell_j(x_i)^2 = \int \ell_j^2 w \, dx > 0$。
:::

::: hint exr:bap-hilbert-cond
第二问中，令$x = \frac{1}{2}(1 + t)$，并在$[-1, 1]$上应用@thm:bap-chebyshev-minimal。
:::

::: solution exr:bap-hilbert-cond
1. $\lambda_{\max} \ge e_0^{\mathsf T} H_n e_0 = 1$，且任何$c$的雷利商介于$\lambda_{\min}$与$\lambda_{\max}$之间。
2. $x$中次数为$m$的首一多项式，等于$2^{-m}$乘以$t$中一个首一多项式，因此最小范数是$2^{-m} \cdot 2^{1 - m} = 2 \cdot 4^{-m}$。取$m = n - 1$，得到$2 \cdot 4^{1 - n}$。
3. 对于这些系数 $c^{\mathsf T} H_n c = \int_0^1 p^2 \, dx \le 4 \cdot 16^{1 - n}$ 和 $c^{\mathsf T} c \ge 1$，因为首项系数是 $1$。所以 $\lambda_{\min} \le 64/16^{n}$ 和 $\kappa_2(H_n) \ge 16^{n}/64$。对于 $n = 10$，这得到 $1.7 \cdot 10^{10}$，与真实值 $1.6 \cdot 10^{13}$ 相矛盾；真实的每行增长接近 $33$ 在 $n = 10$，而不是 $16$。
:::

::: hint exr:bap-bv-one
利用恒等式逐项积分$f' = \sum b_k T_k$，或者在$\theta$中对@eq:bap-cheb-coeff分部积分。
:::

::: solution exr:bap-bv-one
1. 在@eq:bap-cheb-coeff中分部积分得到$a_k = \frac{2}{\pi k} \int_0^{\pi} f'(\cos \theta) \sin \theta \sin k\theta \, d\theta$，因为边界项为零。结合$2 \sin \theta \sin k\theta = \cos(k - 1)\theta - \cos(k + 1)\theta$，对$k \ge 2$有$(b_{k - 1} - b_{k + 1})/(2k)$。
2. $\nu = 0$的情形得到$\lvert b_j \rvert \le 2V/(\pi j)$，因此$\lvert a_k \rvert \le \frac{V}{\pi k} \Bigl( \frac{1}{k - 1} + \frac{1}{k + 1} \Bigr) = \frac{2V}{\pi (k^2 - 1)}$。
3. 对于$\lvert x \rvert$、$f' = \operatorname{sign} x$和$V = 2$，因此上界为$4/(\pi (k^2 - 1))$。由@exr:bap-abs-coeffs可知，这恰好是偶数$k$时的$\lvert a_k \rvert$。
:::
