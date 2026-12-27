---
title: 答案与解法
---

## 自我检测

::: answer chk:qdr-differences
1. $\frac{h}{2} f''(\xi) \approx \frac{10^{-3}}{2} e = 1.36 \cdot 10^{-3}$.
2. 在$h = 10^{-12}$处，减法约消去12位数字，舍入误差$u e/h \approx 3 \cdot 10^{-4}$占主导。在$h = 10^{-4}$处，截断误差$e h^{2}/6 \approx 4.5 \cdot 10^{-9}$占主导。
3. $\operatorname{Im}(1 + 0.1i)^{3} = 0.3 - 0.001 = 0.299$，因此复步长得到$2.99 = 3 - h^{2}$，如$-\frac{h^{2}}{6} f'''(1) = -h^{2}$所预测。
:::

::: answer chk:qdr-interpolatory
1. 由对称性 $\alpha_0 = \alpha_3 = p$ 和 $\alpha_1 = \alpha_2 = q$，结合 $2p + 2q = 3$ 与 $9p + 5q = 9$。因此 $p = \frac{3}{8}$ 和 $q = \frac{9}{8}$。
2. 该规则对$f = 1$成立，因此$\sum_j w_j = \int_a^b 1 = b - a$。
3. 至多 $10^{-10} \sum_j \lvert w_j \rvert$: $7.5 \cdot 10^{-10}$ 对于 $n = 12$，以及 $10^{-10}$ 对于西琴法则。
:::

::: answer chk:qdr-peano
1. $K(t) = \int_0^1 (x - t)_+^{0} \, dx - (0 - t)_+^{0} = 1 - t$对于$0 < t \le 1$，具有$\int_0^1 K = \frac{1}{2}$。所以$E(f) = \frac{1}{2} f'(\xi)$。
2. 将@eq:qdr-peano应用于$f = x^{m + 1}/(m + 1)!$，其$m + 1$阶导数为1。
3. $E(x^{4}) = \frac{243}{5} - \frac{3}{8}(0 + 3 + 48 + 81) = -0.9$，以及 $-0.9/4! = -\frac{3}{80}$。所以 $E(f) = -\frac{3}{80} f''''(\xi)$ 在 $[0, 3]$上。
:::

::: answer chk:qdr-euler-maclaurin
1. $B_3 = x^{3} - \frac{3}{2} x^{2} + \frac{1}{2} x + c$ 来自 $B_3' = 3B_2$，以及 $\int_0^1 B_3 = c = 0$。
2. $T_1(x^{2}) - \frac{1}{3} = \frac{1}{6}$，和 $\frac{B_2}{2}(f'(1) - f'(0)) = \frac{1}{12} \cdot 2 = \frac{1}{6}$。
3. 该规则给出$\frac{2\pi}{n} \sum_{j} e^{2\pi i jk/n}$，即单位根之和，当$n$不能整除$k$时，其值为0，如同积分。取实部。
:::

::: answer chk:qdr-gauss
1. 节点 $\frac{a + b}{2} + \frac{b - a}{2} x_j$ 和权重 $\frac{b - a}{2} w_j$。
2. $p_n$的零点位于$(a, b)$中，依据第四章。因此该规则永远不会在0处计算$x^{-1/2} \cos x$，但收敛速度较慢。
3. 特征多项式是 $\lambda(\lambda^{2} - \frac{1}{3} - \frac{4}{15}) = \lambda(\lambda^{2} - \frac{3}{5})$，零点为 $0$ 和 $\pm \sqrt{3/5}$。
:::

::: answer chk:qdr-clenshaw-curtis
1. 用$b_1 = 1$：$w_0 = w_2 = \frac{1}{2}(1 - \frac{1}{3}) = \frac{1}{3}$和$w_1 = 1 + \frac{1}{3} = \frac{4}{3}$，辛普森权重。
2. $\frac{1 + 8 + 12 + 8 + 1}{15} = 2$.
3. 对于整个函数$e^{x}$，高斯公式需要的函数值约为一半。对于另外两个函数，误差相近，而且当$n$加倍时，Clenshaw-Curtis 方法会复用已有的函数值。
:::

::: answer chk:qdr-adaptive
1. 关于$(0.74 - 0.75)/15 \approx -6.7 \cdot 10^{-4}$；改进后的值是$0.7393$。
2. 所以接受区间$\mathit{tol} \, \lvert J \rvert/(b - a)$的公差相加等于$\mathit{tol}$。
3. $\sin^{2}(4\pi x)$，在$0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$处为零，其积分值为$\frac{1}{2}$。
4. $5^{12} \approx 2.4 \cdot 10^{8}$.
:::

## 练习题

::: hint exr:qdr-central-sin
预测的误差是 $-0.0900 \, h^{2}$。
:::

::: solution exr:qdr-central-sin
这些错误是$-9.0005 \cdot 10^{-4}$、$-9.0050 \cdot 10^{-6}$和$-9.0050 \cdot 10^{-8}$。由于$-\frac{1}{6} \cos 1 = -0.090050$，预测结果是$-9.0050 \cdot 10^{-4}$、$-9.0050 \cdot 10^{-6}$和$-9.0050 \cdot 10^{-8}$。
:::

::: hint exr:qdr-midpoint-degree
测试 $1$、$x$ 和 $x^{2}$ 在 $[-1, 1]$ 上。勒让德多项式 $P_1(x) = x$ 有零点 $0$。
:::

::: solution exr:qdr-midpoint-degree
1. 在$[-1, 1]$上，规则是$2f(0)$。它给出$2$和$0$用于$1$和$x$，这些是正确的，以及$0$用于$x^{2}$，违背了$\frac{2}{3}$。次数为1。
2. 一个节点的高斯公式具有位于$P_1$的零点$0$的节点和权重$\int_{-1}^{1} 1 = 2$，因此它是$2f(0)$。
:::

::: hint exr:qdr-two-point-gauss
奇数次幂由于对称性，在两边都等于0。
:::

::: solution exr:qdr-two-point-gauss
1. 对于$1$：$2 = \int 1$。对于$x$和$x^{3}$：两边都为0。对于$x^{2}$：$\frac{1}{3} + \frac{1}{3} = \frac{2}{3} = \int x^{2}$。
2. 该规则给出$\frac{1}{9} + \frac{1}{9} = \frac{2}{9}$，误差为$\frac{2}{5} - \frac{2}{9} = \frac{8}{45}$。
3. 这个规则给出$2 \cosh(1/\sqrt{3}) = 2.342696$和$\int_{-1}^{1} e^{x} = 2 \sinh 1 = 2.350402$。这个规则比实际大小小了$7.7 \cdot 10^{-3}$。
:::

::: hint exr:qdr-second-difference-step
分子有三个近似值，其系数为$1, -2, 1$，因此其误差最多为$4 \varepsilon M_0$。
:::

::: solution exr:qdr-second-difference-step
1. 计算出的分子是 $f(x + h)(1 + \delta_+) - 2f(x)(1 + \delta_0) + f(x - h)(1 + \delta_-)$，与精确值相差至多 $(1 + 2 + 1) \varepsilon M_0$。除以 $h^{2}$，并加上截断误差 $\frac{h^{2}}{12} f^{(4)}(\xi)$，其大小为 @prop:qdr-central-error。
2. 设 $g(h) = \frac{M_4 h^{2}}{12} + \frac{4 \varepsilon M_0}{h^{2}}$。则 $g'(h) = \frac{M_4 h}{6} - \frac{8 \varepsilon M_0}{h^{3}}$在 $h_*^{4} = 48 \varepsilon M_0/M_4$处为零。在那里，$g$的两项相等，且 $g(h_*) = \frac{8 \varepsilon M_0}{h_*^{2}} = \frac{2}{\sqrt{3}} \sqrt{\varepsilon M_0 M_4}$是阶为 $\sqrt{\varepsilon}$的量。
3. 由$\varepsilon = u = 1.1 \cdot 10^{-16}$和$M_0 = M_4 = e$得：$h_* = (48u)^{1/4} \approx 2.7 \cdot 10^{-4}$，且误差界为$\frac{2}{\sqrt{3}} e \sqrt{u} \approx 3.3 \cdot 10^{-8}$。因此二阶差分可得到约8位$f''$。
:::

::: hint exr:qdr-open-two
用 $[0, 3]$ 与 $h = 1$ 及节点 $1$ 和 $2$ 进行计算。对于核函数，分别处理三个区间 $[0, 1]$、$[1, 2]$、$[2, 3]$。
:::

::: solution exr:qdr-open-two
1. 在$[0, 3]$中，力矩方程为$w_1 + w_2 = 3$和$w_1 + 2w_2 = \frac{9}{2}$，因此是$w_1 = w_2 = \frac{3}{2}$。按宽度缩放得到$3h$时，结果为$\frac{3h}{2}$。
2. 该规则对$1$和$x$完全精确。对于$x^{2}$，它给出$\frac{3}{2}(1 + 4) = 7.5$而非$9$。次数为1。
3. $K(t) = \frac{(3 - t)^{2}}{2} - \frac{3}{2} \bigl( (1 - t)_+ + (2 - t)_+ \bigr)$. 在$[0, 1]$处，它是$\frac{(3 - t)^{2}}{2} - \frac{3}{2}(3 - 2t) = \frac{t^{2}}{2}$。在$[1, 2]$处，它是$\frac{(3 - t)^{2}}{2} - \frac{3}{2}(2 - t) = \frac{t^{2} - 3t + 3}{2}$，由于$9 - 12 < 0$，此值为正。在$[2, 3]$处，它是$\frac{(3 - t)^{2}}{2}$。因此$K \ge 0$，并且由@eq:qdr-peano-mean得$E(f) = \frac{E(x^{2})}{2} f''(\xi) = \frac{9 - 7.5}{2} f''(\xi) = \frac{3}{4} f''(\xi)$。在一个宽度为$3h$的区间上，核函数缩放为$h^{2}$，积分缩放为$h$，从而得到$\frac{3h^{3}}{4} f''(\xi)$。
:::

::: hint exr:qdr-midpoint-kernel
$K(t) = \int_0^1 (x - t)_+ \, dx - (\frac{1}{2} - t)_+$.
:::

::: solution exr:qdr-midpoint-kernel
$\int_0^1 (x - t)_+ \, dx = \frac{(1 - t)^{2}}{2}$. 对于$t \ge \frac{1}{2}$，第二项为0，所以$K(t) = \frac{(1 - t)^{2}}{2}$。对于$t < \frac{1}{2}$，$K(t) = \frac{(1 - t)^{2}}{2} - (\frac{1}{2} - t) = \frac{t^{2}}{2}$。两部分均为正，且$\int_0^1 K = 2 \int_0^{1/2} \frac{t^{2}}{2} \, dt = \frac{1}{24}$。另外$E(x^{2})/2 = (\frac{1}{3} - \frac{1}{4})/2 = \frac{1}{24}$。因此$E(f) = \frac{1}{24} f''(\xi)$，对凸函数$f$而言为正值：中点法则的结果偏小。
:::

::: hint exr:qdr-simpson-kernel
对于 $t \ge 0$，只有节点 $1$ 给出非零的 $(x - t)_+^{3}$ 值。利用对称性，使用 $(x - t)^{3} = (x - t)_+^{3} - (t - x)_+^{3}$ 并结合立方项上 $E$ 为零的性质。
:::

::: solution exr:qdr-simpson-kernel
1. 对于$0 \le t \le 1$、$\int_{-1}^{1} (x - t)_+^{3} \, dx = \frac{(1 - t)^{4}}{4}$以及该法则给出$\frac{1}{3}(1 - t)^{3}$。所以$K(t) = \frac{1}{6} \Bigl( \frac{(1 - t)^{4}}{4} - \frac{(1 - t)^{3}}{3} \Bigr) = \frac{(1 - t)^{3}}{6} \cdot \frac{3(1 - t) - 4}{12} = -\frac{(1 - t)^{3}(1 + 3t)}{72}$。
2. 由于$E$在三次曲线$(x - t)^{3}$上恒为零，故$E((x - t)_+^{3}) = E((t - x)_+^{3})$。该法则及积分在$x \mapsto -x$下不变，因此$E((t - x)_+^{3}) = E((x + t)_+^{3})$，且此即为$6K(-t)$。所以$K(t) = K(-t)$。接着利用$s = 1 - t$，得$\int_{-1}^{1} K = -\frac{2}{72} \int_0^{1} s^{3}(4 - 3s) \, ds = -\frac{2}{72} \cdot \frac{2}{5} = -\frac{1}{90}$。
:::

::: hint exr:qdr-bernoulli-small
依次写出$k = 1, 2, 3, 4$的@eq:qdr-bernoulli-recurrence；每一步引入一个新未知数。
:::

::: solution exr:qdr-bernoulli-small
1. $k = 1$：$1 + 2B_1 = 0$，所以$B_1 = -\frac{1}{2}$。$k = 2$：$1 + 3B_1 + 3B_2 = 0$，所以$B_2 = \frac{1}{6}$。$k = 3$：$1 + 4B_1 + 6B_2 + 4B_3 = 4B_3 = 0$，所以$B_3 = 0$。$k = 4$：$1 + 5B_1 + 10B_2 + 10B_3 + 5B_4 = \frac{1}{6} + 5B_4 = 0$，所以$B_4 = -\frac{1}{30}$。
2. $B_4(x) = x^{4} - 2x^{3} + x^{2} - \frac{1}{30}$，和 $\int_0^1 B_4 = \frac{1}{5} - \frac{1}{2} + \frac{1}{3} - \frac{1}{30} = 0$。
3. 由$B_5 = 0$可知，情形$k = 6$为$1 - \frac{7}{2} + 21 \cdot \frac{1}{6} - 35 \cdot \frac{1}{30} + 7B_6 = -\frac{1}{6} + 7B_6 = 0$，因此$B_6 = \frac{1}{42}$。
:::

::: hint exr:qdr-three-point-gauss
$\pm \sqrt{3/5}$处的权重由对称性相等。
:::

::: solution exr:qdr-three-point-gauss
1. $5x^{3} - 3x = x(5x^{2} - 3)$，零点为$0$和$\pm \sqrt{3/5}$。
2. 设$w_0$为0处的权重，$w_1$为另外两个权重。则$w_0 + 2w_1 = 2$和$2w_1 \cdot \frac{3}{5} = \frac{2}{3}$，所以$w_1 = \frac{5}{9}$和$w_0 = \frac{8}{9}$。
3. 该规则得出$\frac{1}{9}(8 + 5e^{\sqrt{0.6}} + 5e^{-\sqrt{0.6}}) = 2.350337$，比实际值小了$6.5 \cdot 10^{-5}$。
:::

::: hint exr:qdr-gauss-weights
对于节点 $1/\sqrt{3}$，$\ell(x) = (\sqrt{3} x + 1)/2$。
:::

::: solution exr:qdr-gauss-weights
1. $\int_{-1}^{1} \ell = 1$ 和 $\int_{-1}^{1} \ell^{2} = \frac{1}{4} \int (3x^{2} + 2\sqrt{3} x + 1) = \frac{1}{4}(2 + 2) = 1$。
2. $\ell_0(x) = \frac{x(x - 1)}{2}$。然后$\int_{-1}^{1} \ell_0 = \frac{1}{3}$是权重，但$\int_{-1}^{1} \ell_0^{2} = \frac{1}{4} \int (x^{4} - 2x^{3} + x^{2}) = \frac{1}{4} \bigl( \frac{2}{5} + \frac{2}{3} \bigr) = \frac{4}{15}$。多项式$\ell_0^{2}$的次数为4，而辛普森法则仅对次数不超过3的多项式精确，因此@prop:qdr-gauss-weights-positive的论证不适用。
:::

::: hint exr:qdr-adaptive-hand
使用$\sqrt{0.25} = 0.5$、$\sqrt{0.125} = 0.353553$、$\sqrt{0.375} = 0.612372$、$\sqrt{0.625} = 0.790569$和$\sqrt{0.875} = 0.935414$。
:::

::: solution exr:qdr-adaptive-hand
1. $S_1 = \frac{1}{6}(0 + 4 \cdot 0.707107 + 1) = 0.638071$。两个半区间分别给出$0.225592$和$0.430934$，所以$S_2 = 0.656526$且$\delta = 0.018455 > 15 \cdot 10^{-3}$。分解。
2. 在$[0, \frac{1}{2}]$：$S_1 = 0.225592$，$S_2 = 0.232117$，$\delta = 0.006525 \le 15 \cdot 5 \cdot 10^{-4} = 0.0075$。接受$0.232117 + 0.006525/15 = 0.232552$。在$[\frac{1}{2}, 1]$：$\delta = 2.8 \cdot 10^{-5}$，接受$0.430964$。结果是$0.663516$。
3. 误差是$\frac{2}{3} - 0.663516 = 3.2 \cdot 10^{-3}$，是容差的三倍。其中绝大部分来自$[0, \frac{1}{2}]$，在$S_2$的真实误差为$3.6 \cdot 10^{-3}$，而估计值$\delta/15$仅为$4.4 \cdot 10^{-4}$。该估计假设将区间减半会使误差除以16。对于$\sqrt{x}$在$[0, h]$上的辛普森法，其误差是常数乘以$h^{3/2}$，因此减半区间只会使其除以$2^{3/2} \approx 2.8$。
:::

::: hint exr:qdr-midpoint-euler-maclaurin
规则$T_{2n}$使用旧节点和中点，步长为$h/2$。
:::

::: solution exr:qdr-midpoint-euler-maclaurin
1. $T_{2n} = \frac{h}{2} \bigl( \frac{1}{2} f(a) + \sum_{k = 1}^{n - 1} f(a + kh) + \frac{1}{2} f(b) \bigr) + \frac{h}{2} \sum_{k = 0}^{n - 1} f(a + (k + \frac{1}{2})h) = \frac{1}{2}(T_n + M_n)$.
2. 写出$\Delta_k = f^{(2k - 1)}(b) - f^{(2k - 1)}(a)$。由带步长$h/2$和$h$的@thm:qdr-euler-maclaurin，
$$ M_n - I = 2(T_{2n} - I) - (T_n - I) = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \bigl( 2 \cdot 2^{-2k} - 1 \bigr) h^{2k} \Delta_k + 2R_m(h/2) - R_m(h) . $$
余项至多为$C_m (b - a) \max \lvert f^{(2m)} \rvert \bigl( 2 \cdot 2^{-2m} h^{2m} + h^{2m} \bigr) \le 3 C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$。
3. 对于$k = 1$，因子$2^{-1} - 1 = -\frac{1}{2}$乘梯形公式的系数$\frac{B_2}{2}$。因此，$M_n$的主导误差为$-\frac{h^{2}}{24} \Delta_1$，即减去$T_n$的主导误差$\frac{h^{2}}{12} \Delta_1$的一半。
:::

::: hint exr:qdr-no-degree-2n
第二部分，将节点多项式乘以一个次数小于$n$的多项式，并应用该规则。
:::

::: solution exr:qdr-no-degree-2n
1. 设$q(x) = \prod_j (x - x_j)^{2}$，次数为$2n$。该求积公式给出$0$，因为$q$在每个节点处都为零。但$q \ge 0$，且除$n$个点外均为正，所以$\int \omega q > 0$。
2. 设 $r(x) = \prod_j (x - x_j)$，且设 $p$的次数小于 $n$。则 $rp$的次数至多为 $2n - 1$，因此 $\int \omega rp = \sum_j w_j r(x_j) p(x_j) = 0$。所以 $r$是次数为 $n$的首一多项式，与所有次数较低的多项式正交，由第四章的唯一性可知其为 $p_n$。节点是 $p_n$的零点，该求积公式对每个 $\ell_j$都精确成立，故 $w_j = \int \omega \ell_j$：该求积公式是高斯求积公式。
:::

::: hint exr:qdr-golub-welsch-weights
一个具有$PP^{T} = I$的方阵是可逆的，其逆矩阵为$P^{T}$。
:::

::: solution exr:qdr-golub-welsch-weights
1. 对于$k, l < n$，$\pi_k \pi_l$的次数至多为$2n - 2$，因此该规则是精确的：$\sum_j w_j \pi_k(x_j) \pi_l(x_j) = \int \omega \pi_k \pi_l = \delta_{kl}$。左边是$(PP^{T})_{kl}$。
2. $P$是$n \times n$且满足$PP^{T} = I$，所以$P^{T} = P^{-1}$和$P^{T}P = I$。$P^{T}P$的对角元素$j$为$w_j \sum_k \pi_k(x_j)^{2}$，所以它等于1。
3. $\lVert \pi(x_j) \rVert^{2} = \sum_k \pi_k(x_j)^{2} = 1/w_j$，以及 $\pi_0 = (\int \omega)^{-1/2}$。所以 $v^{(j)}_1 = \pi_0 \sqrt{w_j}$ 和 $(v^{(j)}_1)^{2} = w_j/\int \omega$。
:::

::: hint exr:qdr-complex-step-error
导数$f^{(k)}(x)$是实数，且$i^{2j + 1} = (-1)^{j} i$。
:::

::: solution exr:qdr-complex-step-error
1. 对于$0 < h < r$，泰勒级数$f(x + ih) = \sum_k f^{(k)}(x) (ih)^{k}/k!$收敛，且其系数为实数。虚部来自奇数项$k = 2j + 1$：$\operatorname{Im} f(x + ih) = \sum_{j \ge 0} (-1)^{j} f^{(2j + 1)}(x) h^{2j + 1}/(2j + 1)!$。再除以$h$。
2. 误差是$\sum_{j \ge 1} (-1)^{j} f^{(2j + 1)}(x) h^{2j}/(2j + 1)!$，每一项的大小至多为$M h^{2j}/r^{2j + 1}$。几何级数的和为$\frac{M}{r} \cdot \frac{h^{2}/r^{2}}{1 - h^{2}/r^{2}} = \frac{M h^{2}}{r^{3}(1 - h^{2}/r^{2})}$。
:::

::: hint exr:qdr-compute-gauss-cc
第二部分中，在$z = i/4$处使用$\rho = \lvert z + \sqrt{z^{2} - 1} \rvert$，并选取根使得$\rho > 1$成立。
:::

::: solution exr:qdr-compute-gauss-cc
1. 对于$n = 64$，高斯误差约为$2 \cdot 10^{-14}$，处于舍入误差的水平，克莱恩-柯蒂斯误差为$9.5 \cdot 10^{-13}$。对于$n = 128$，两种误差都处于舍入误差的水平，约为$10^{-16}$到$10^{-15}$的几倍。
2. $\sqrt{z^{2} - 1} = i\sqrt{17}/4$，所以$\rho = \frac{1 + \sqrt{17}}{4} \approx 1.281$。于是对$n = 8, 16, 32$，$\rho^{-2n}$为$0.019$，$3.6 \cdot 10^{-4}$和$1.3 \cdot 10^{-7}$，接近高斯误差$2.3 \cdot 10^{-2}$、$4.4 \cdot 10^{-4}$和$1.6 \cdot 10^{-7}$。克莱恩-柯蒂斯方法在这里也按$\rho^{-2n}$变化，在$n = 32$时远低于$\rho^{-n} = 3.6 \cdot 10^{-4}$。
:::
