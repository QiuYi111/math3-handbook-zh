---
title: 舍入误差
---

长度为$2^{20}$的变换在浮点运算中需要约$10^8$次操作，且几乎每次操作都有舍入。误差会不断增长，直到什么都不剩吗？不会：相对误差只按阶段数增长，约为$\log_2 N$。

我们采用 C3 的模型（@lem:bks-gamma-rules）。每次实数运算返回精确结果乘以$1 + \delta$，其中$\lvert \delta \rvert \le u$，$u$为单位舍入误差，且$\gamma_n = \frac{nu}{1 - nu}$。不会发生溢出或下溢。旋转因子也需要计算，我们必须说明它们算得多准。我们假设每个算出的因子$\hat w$与精确因子$w$满足$\lvert \hat w - w \rvert \le \mu$。如果实部和虚部都是正确舍入的精确值，则$\mu = u$成立。

::: theorem thm:fftp-rounding (基2变换的误差) {lean="none: Mathlib has no model of floating point arithmetic with unit roundoff, so the error bound for the radix-2 transform has no statement there"}
设$N = 2^t$，设$2u < 1$，并设$\hat X$是$x$在这种算术下做基2变换的结果，其中旋转因子的误差至多为$\mu$。设
$$ \eta = (1 + \mu)(1 + \sqrt2\, \gamma_2)(1 + u) - 1 . $$ {#eq:fftp-eta}
如果 $t\eta < 1$，那么
$$ \lVert \hat X - X \rVert_2 \le \big( (1 + \eta)^t - 1 \big)\, \lVert X \rVert_2 \le \frac{t \eta}{1 - t\eta}\, \lVert X \rVert_2 . $$ {#eq:fftp-round}
对于$\mu = u$我们有$\eta \approx (2 + 2\sqrt2)\, u \approx 4.83\, u$。因此相对误差最多约为$4.83\, u \log_2 N$。
:::

::: proof
由@thm:fagr-fft可知，变换对$x$的元素进行排序，然后经过$t$个阶段。每个阶段是一组$\frac N2$个蝴蝶$(a, b) \mapsto (a + wb, a - wb)$，带有$\lvert w \rvert = 1$，每个数都进入其中的一个。我们有
$$ \lvert a + wb \rvert^2 + \lvert a - wb \rvert^2 = 2 \lvert a \rvert^2 + 2 \lvert b \rvert^2 , $$ {#eq:fftp-butterfly}
因此一个阶段是$\sqrt2$乘以一个酉映射。

*一个乘积。*设$\hat w = c + is$，$b = f + ig$。$\hat w b$的计算实部为$cf(1 + \theta) - sg(1 + \theta')$，其中$\lvert \theta \rvert, \lvert \theta' \rvert \le \gamma_2$，乘法一次舍入，加法一次舍入。虚部同理。因此两个误差分别至多为$\gamma_2 (\lvert cf \rvert + \lvert sg \rvert)$和$\gamma_2 (\lvert cg \rvert + \lvert sf \rvert)$。两个界值的平方和为
$$ \gamma_2^2 \big( (c^2 + s^2)(f^2 + g^2) + 4 \lvert cfsg \rvert \big) \le 2 \gamma_2^2\, \lvert \hat w \rvert^2 \lvert b \rvert^2 , $$
因为 $2 \lvert cs \rvert \le c^2 + s^2$ 和 $2 \lvert fg \rvert \le f^2 + g^2$。所以计算出的乘积 $q$ 满足 $\lvert q - \hat w b \rvert \le \sqrt2\, \gamma_2 (1 + \mu) \lvert b \rvert$。由 $\lvert \hat w b - wb \rvert \le \mu \lvert b \rvert$ 得到 $\lvert q - wb \rvert \le \zeta \lvert b \rvert$，其中 $1 + \zeta = (1 + \mu)(1 + \sqrt2\, \gamma_2)$。

*一个蝴蝶。*这一对$(a + q, a - q)$与$(a + wb, a - wb)$相差$(q - wb)(1, -1)$，其范数为$\sqrt2\, \lvert q - wb \rvert \le \sqrt2\, \zeta\, \lVert (a, b) \rVert$。两个复数和的每个实部都有舍入，这使这一对的变化至多为$u$乘其范数。该范数为$\sqrt2\, \lVert (a, q) \rVert \le \sqrt2\, (1 + \zeta) \lVert (a, b) \rVert$。蝴蝶的总误差至多为$\sqrt2\, (\zeta + u(1 + \zeta)) \lVert (a, b) \rVert = \sqrt2\, \eta\, \lVert (a, b) \rVert$。

*所有阶段。*设$v_s$是经过$s$个阶段后的精确向量，$\hat v_s$是计算得到的向量。把精确的阶段作用于$\hat v_{s-1} - v_{s-1}$，会把它的范数乘以$\sqrt2$。由对所有蝴蝶求和，这一阶段的新误差至多为$\sqrt2\, \eta\, \lVert \hat v_{s-1} \rVert$。由于$\lVert v_s \rVert = \sqrt2\, \lVert v_{s-1} \rVert$，相对误差$\varepsilon_s = \lVert \hat v_s - v_s \rVert / \lVert v_s \rVert$满足
$$ \varepsilon_s \le \varepsilon_{s-1} + \eta (1 + \varepsilon_{s-1}) , \qquad \text{so} \qquad 1 + \varepsilon_s \le (1 + \eta)(1 + \varepsilon_{s-1}) . $$
取$\varepsilon_0 = 0$可得$1 + \varepsilon_t \le (1 + \eta)^t \le e^{t\eta} \le \frac{1}{1 - t\eta}$。（当$x = 0$时，一切为$0$。）
:::

增长很慢，因为每个数只经过$t$个阶段，而酉映射不会放大已有的误差。直接形式的和@eq:fftp-dft有$N$次连续加法，同类的界中把$\log_2 N$换成了$N$。

单精度情况下 $u = 2^{-24}$。对于 $N = 2^{16}$，其界限为 $4.6 \cdot 10^{-6}$。[@higham2002第24章]中的证明以另一种方式对误差进行分组，将 $1 + 4\sqrt2$ 替换为 $2 + 2\sqrt2$ 用于 $\mu = u$，此时界限变为 $6.3 \cdot 10^{-6}$。@fig:fftp-rounding 对随机复信号的测量误差进行了比较。结果大约小30倍，$1.6 \cdot 10^{-7}$在 $N = 2^{16}$ 处，因为不同符号的误差相互抵消。在双精度下，长度为 $2^{20}$ 的变换其相对误差最多为 $1.07 \cdot 10^{-14}$。

::: figure fig:fftp-rounding {fig=c6-fftp-rounding width=0.95}
单精度下基2变换在2-范数中的相对误差，每种长度对应一个随机复信号（点）。实线是$\mu = u$时的界@eq:fftp-round。虚线是$u \log_2 N$，点线是$u$。两轴均为对数坐标。
:::

该定理说明整个向量是准确的，而不是每个分量都准确。一个比其他分量小得多的分量$X[k]$可能有很大的相对误差。一个比整个频谱的范数低$-140$ dB 很多的单音，可能淹没在相对大小为$10^{-7}$的误差中。

::: pitfall pit:fftp-twiddle-recursion (用重复乘积计算旋转因子)
人们自然会想用$w^{k+1} = w^k \cdot w$计算旋转因子，从而省去对正弦和余弦的调用。这样误差$\mu$会随$k$增长，最坏情况下为$ku$。当$k$达到$\frac N2$时，这会使界失效，因为@eq:fftp-eta中完整包含了$\mu$。应单独计算每个因子，或用乘积阶数为$\log_2 k$的公式计算。
:::

::: check chk:fftp-rounding
1. 从$N = 2^{10}$到$N = 2^{20}$，界限增长了多少倍？
2. 逆变换是同一个算法，只是改用共轭因子并除以$N$。在$u$的一阶范围内，给出先做变换再做逆变换的相对误差界。
3. 信号$x[n] = e^{2\pi i n/N}$的变换在第1个频点处为$N$，其他频点处为$0$。程序打印出第5个频点的模值$4 \cdot 10^{-4}$，这是单精度下的结果，其中$N = 2^{16}$。这与定理矛盾吗？
:::
