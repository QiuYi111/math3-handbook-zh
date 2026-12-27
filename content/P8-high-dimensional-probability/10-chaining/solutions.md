---
title: 答案与解法
---

## 自我检测

::: answer chk:chn-opening
1. $\frac58 = 5 \cdot 2^{-3}$的分子是奇数，所以$t_2 = \frac48 = \frac12$。这个点属于$D_1$，所以$t_1 = \frac12$。它的父节点是$t_0 = 0$。
2. 我们需要$2 m \log 2 > 4.90^2$，也就是$m \ge 18$。网格$D_{18}$有$262{,}145$个点。
3. 不对。第$k$步的界变为$\frac1k \sqrt{2 \log(2^{k-1} + 1)}$，其数量级为$1/\sqrt k$。对$k$求和是发散的。
:::

::: answer chk:chn-increments
1. $X_s - X_t = (s - t) g$的方差是$(s - t)^2$。因此距离是$\lvert s - t \rvert$。
2. $X_{f+1} - X_f = 0$，因为$P_N$和$P$在常数上一致。距离$\lVert f - h \rVert_\infty$给出了正确的界，但可能远大于所需。下面的数$\inf_c \lVert f - h - c \rVert_\infty$也适用。
3. $\sup_{t \in D} Y_t$是$1$，若$U \in D$，否则是$0$。由于$D$是可数的，$\mathbb{P}(U \in D) = 0$，均值为$0$。
:::

::: answer chk:chn-dudley
1. 对于$\varepsilon \le 1$，半径为$\varepsilon$的开球只包含它的中心，因此$N = M$。对于$\varepsilon > 1$，一个球就够了。积分是$\sqrt{\log M}$。
2. 从$X_t - X_{t_0}$到$X_t$的步骤用了$\mathbb{E} X_{t_0} = 0$。另外，@eq:chn-links需要均值为$0$的增量。
3. 不同点之间的距离都是$1$。因此对$\varepsilon \le 1$，$N(\varepsilon) = \infty$，积分是$\infty$。上确界几乎必然也是$\infty$，因为$g_t$相互独立且无界。
:::

::: answer chk:chn-tails
1. $2 e^{-u^2} \le 0.001$对$u \ge \sqrt{\log 2000} = 2.757$成立。
2. 于是每一层的例外事件概率为$2 e^{-u^2}$，对所有层求和是无穷的。
3. 这里$I = \Delta \sqrt{\log 2}$，所以界是$19 K \Delta ( u + 0.833 )$。用$t = K \Delta u$代入结论（1）得到$K \Delta u$，例外事件相同。该定理多了一个常数因子和一个常数项。
:::

::: answer chk:chn-continuity
1. 连续版本几乎所有样本路径在所有有理点上与$Y$一致，并且几乎必然有$Y_t = 0$。所以它就是过程$X_t = 0$，除了一个概率为$0$的事件。
2. 是的。半径为$\varepsilon$的球是长度为$2 \varepsilon^{10}$的区间。所以$\log N$的数量级是$10 \log(1/\varepsilon)$，它的平方根积分有限。关于$d$连续的路径，关于$\lvert s - t \rvert$也连续。
3. $\omega(\delta)$在$\delta$减小时不增大。因此对每条路径，极限都存在，且对每个$\delta$都不超过$\omega(\delta)$。其均值至多为$\mathbb{E} \omega(\delta) \to 0$，而一个处处不小于$0$、均值又为$0$的变量几乎必然为$0$。
:::

::: answer chk:chn-smooth
1. 当$0 \le t < 1$时，有$F(t) = \frac12$和$F_N(t) = N_0/N$，其中位于$0$的点数为$N_0$。所以差值为$\lvert \frac{N_0}{N} - \frac12 \rvert$。
2. 只要$a < 2$即可，因为这时$\varepsilon^{-a/2}$在$0$处的积分有限。
3. $N^{-1/10} = 0.1$需要$N = 10^{10}$个点。
:::

::: answer chk:chn-vc
1. 由因子$4$可得。
2. 在上确界范数下，两个不同集合的距离为$1$。因此当$\varepsilon \le 1$时，覆盖数就是$\mathcal{A}$中全部集合的个数，它可以是无穷。
3. 只要均值不超过$\frac\eta2$，且$e^{-N(\eta/2)^2/2} \le \rho$成立就够了。这对$N \ge 9216 \, d/\eta^2$和$N \ge 8 \log(1/\rho)/\eta^2$都成立。
:::

::: answer chk:chn-gap
1. 距离是 $\sqrt{1 + 1/(1 + \log 2)} = 1.261$。根据 @sec:chn-dudley 的第一个答案，积分是 $1.261 \sqrt{\log 2} = 1.050$。
2. 不对。当$x_k = \sqrt{2 \log k}$时，$\mathbb{P}(\lvert g_k \rvert \ge x_k)$之和的项的数量级为$1/(k \sqrt{\log k})$，所以求和发散。这些变量独立，因此有无穷多个$k$满足$\lvert g_k \rvert \ge x_k$。对这些$k$，$\lvert X_k \rvert$不小于接近$\sqrt2$的值。
3. 对于第1至第4部分中的集合。对于球和立方体，由体积可得：半径取$\Delta(T)$的一个小常数倍时，$\log N \ge cn$。$\ell^1$球的顶点之间距离至少为$\sqrt2$，因此半径为$\frac{1}{\sqrt2}$的开球最多容纳其中一个，于是$S \ge \sqrt{\frac12 \log(2n)}$。第4部分中有许多这样的$s$坐标集合：它们两两只有少数公共元素，由此得到正确数量级。我们不证明这一点。第5部分只给出上界。
:::

::: answer chk:chn-computing
1. 中心是$0$、$3$和$1$，对应$\rho_1 = 3$、$\rho_2 = 1$和$\rho_3 = 0$。所以$Q = 2 \sqrt{\log 2} + \sqrt{\log 3} = 2.713$。
2. 所有$\rho_j$都加倍了，所以$Q$也加倍了。宽度也加倍了。
:::

## 习题

::: solution exr:chn-two-points
$X_s - X_t \sim N(0, a^2)$，所以$\mathbb{E} \max(X_s, X_t) = \frac12 \mathbb{E} \lvert X_s - X_t \rvert = a/\sqrt{2 \pi} = 0.399 a$。当$\varepsilon \le a$时$N(\varepsilon) = 2$，当$\varepsilon > a$时$N(\varepsilon) = 1$。积分积到$\Delta/2$的界是$4 \sqrt2 \cdot \frac a2 \sqrt{\log 2} = 2.355 a$，另一个界是$4.71 a$。第一个大了$5.9$倍。
:::

::: solution exr:chn-line
1. $N = \lfloor 2 \rfloor + 1 = 3$。半径为$\frac12$的球是长度为$\frac12$的开区间，两个这样的区间会漏掉一个点。中心取$\frac16, \frac12, \frac56$即可，因为每个点到其中一个中心的距离至多为$\frac16 < \frac14$。
2. 半径为$\varepsilon$的球是长度为$2r$的开区间，其中$r = \varepsilon^{1/b}$。如前，$N$个球够用当且仅当$2 N r > A$。所以$N([0, A], d, \varepsilon) = \lfloor \frac{A}{2 \varepsilon^{1/b}} \rfloor + 1$。当$\varepsilon \le 1$时，它至多为$(1 + \frac A2) \varepsilon^{-1/b}$，并且
$$ \sqrt{\log N} \le \sqrt{\log(1 + \tfrac A2)} + \sqrt{\tfrac1b \log \tfrac1\varepsilon} . $$
右边的函数在$(0, 1)$上的积分有限。当$\varepsilon \ge 1$时，被积函数有界，且当$\varepsilon > A^b$时它为$0$。
:::

::: solution exr:chn-zero
1. $\lVert X_s - X_t \rVert_{\psi_2} \le K \cdot 0 = 0$，所以对一切$\kappa > 0$和$u > 0$都有$\mathbb{P}(\lvert X_s - X_t \rvert \ge u) \le 2 e^{-u^2/\kappa^2}$。令$\kappa \to 0$。则几乎必然有$X_s = X_t$。
2. 一般而言，只对可数的$T$成立。在@ex:chn-bad-version中，过程$(Y_t)$在$d = 0$时具有亚高斯增量。但对每个结果，$Y_U = 1$，且对其他所有$t$，$Y_t = 0$。
:::

::: solution exr:chn-diameter
令$\Delta = \Delta(T)$。当$\varepsilon > \Delta$时，一个球就够了，所以被积函数是$0$。函数$N(T, d, \varepsilon)$关于$\varepsilon$不增，所以$(\Delta/2, \Delta)$上的积分不超过$(0, \Delta/2)$上的积分。对于距离为$\Delta$的两个点，被积函数在整个$(0, \Delta]$上都是$\sqrt{\log 2}$，两个积分相等。
:::

::: solution exr:chn-sum-integral
设 $N_k = N(T, d, \varepsilon_k)$。

1. $S \le 2J$式出现在@thm:chn-dudley的证明中。对于$\varepsilon > \varepsilon_{k+1}$，我们有$N(T, d, \varepsilon) \le N_{k+1}$。所以
$$ J \le \sum_{k=1}^\infty ( \varepsilon_k - \varepsilon_{k+1} ) \sqrt{\log N_{k+1}} = \sum_{k=1}^\infty \varepsilon_{k+1} \sqrt{\log N_{k+1}} \le S . $$
2. 现在$\varepsilon_{k-1} = \varepsilon_k/q$，且$\varepsilon_k = (\varepsilon_k - \varepsilon_{k+1})/(1 - q)$。证明的两步在$(0, q \Delta)$上的积分前给出因子$\frac{\sqrt2}{q (1 - q)}$。乘积$q(1 - q)$在$q = \frac12$处取最大值，此时该因子为$4 \sqrt2$。
:::

::: solution exr:chn-separable
1. 设$V_m$是$X_s(\omega)$（其中$s \in D$且$d(s, t) < \frac1m$）在$[-\infty, \infty]$中的闭包。这个集合非空，因为$D$稠密；它也是紧集。集合$V_m$递减，且$C_t(\omega) = \bigcap_m V_m$：若取交集中的一点，就对每个$m$得到一个$s_m$。所以$C_t(\omega)$是非空闭集。设$s_k \in D$且$s_k \to t$。则$X_{s_k} \to X_t$依概率收敛，且有一个子列几乎必然收敛（@prop:lsp-riesz-subsequence）。所以几乎必然有$X_t \in C_t$。
2. 事件$X_t \in C_t$表示：对一切$m$和$j$，都存在$s \in D$，使$d(s, t) < \frac1m$且$\lvert X_s - X_t \rvert < \frac1j$。它由可数多个事件构成。$C_t$的最大元素是$\inf_m \sup \{ X_s : s \in D, \, d(s, t) < \frac1m \}$。所以$\tilde X_t$是随机变量，且由第1部分知几乎必然有$\tilde X_t = X_t$。对$t \in D$，常数序列说明$X_t \in C_t$，所以对每个结果都有$\tilde X_t = X_t$。因此$\tilde X_t \in C_t(\omega)$总是某个$\tilde X_{s_k}(\omega)$的极限，其中$s_k \in D$且$s_k \to t$。
3. 设$F_1 \subseteq F_2 \subseteq \cdots$有限非空，其并集为$D$。在$F_n$上的最大值递增到$\sup_D X_t = \sup_T \tilde X_t$，且都至少等于可积的$\max_{F_1} X_t$。由单调收敛定理，$\mathbb{E} \sup_T \tilde X_t = \lim_n \mathbb{E} \max_{F_n} X_t$，它不超过@eq:chn-sup-finite中的数。反过来，对有限的$F \subseteq T$，有$\mathbb{E} \max_F X_t = \mathbb{E} \max_F \tilde X_t \le \mathbb{E} \sup_T \tilde X_t$。
:::

::: solution exr:chn-lipschitz-lower
高度为$\frac{1}{2m} \le \frac12$，斜率为$\pm 1$。因此$2^m$个帐篷之和中的每一个都属于$\mathcal{F}$。两个不同的和在某个帐篷的顶部相差$\frac{1}{2m} \ge 2 \varepsilon$。半径为$\varepsilon$的开球至多容纳其中一个，所以$N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \ge 2^m$。当$x \ge 1$时，有$\lfloor x \rfloor \ge x/2$，因此$m \ge \frac{1}{8 \varepsilon}$。
:::

::: solution exr:chn-cross
集合$K$是$2n$个点$\pm e_i$的凸包，直径为$2$。我们对$\frac12 K$应用@lem:gcp-maurey，半径为$\frac\varepsilon2$。当$\varepsilon \le 1$时，
$$ \log N(K, \varepsilon) \le \Big\lceil \frac{4}{\varepsilon^2} \Big\rceil \log(2n) \le \frac{5 \log(2n)}{\varepsilon^2} . $$
对于$\varepsilon > 1$，一个球就够了。因此，对$\varepsilon \ge \frac1n$的积分至多为$\sqrt{5 \log(2n)} \int_{1/n}^1 \frac{d\varepsilon}{\varepsilon} = \sqrt{5 \log(2n)} \, \log n$。对于$\varepsilon \le \frac1n$，我们使用$N(K, \varepsilon) \le (1 + \frac2\varepsilon)^n \le (\frac3\varepsilon)^n$并代入$\varepsilon = \frac vn$。根函数是凹的且$\int_0^1 \log \frac1v \, dv = 1$，所以
$$ \int_0^{1/n} \sqrt{n \log(3/\varepsilon)} \, d\varepsilon = \frac{1}{\sqrt n} \int_0^1 \sqrt{\log(3n) + \log(1/v)} \, dv \le \sqrt{\frac{\log(3n) + 1}{n}} \le 1.2 . $$
由于$\log(2n) \le 2 \log n$，该和至多为$C (\log n)^{3/2}$。宽度至多为$\sqrt{2 \log(2n)}$（@prop:gcp-width-table）。因此这个上界大了数量级为$\log n$的因子。
:::

::: solution exr:chn-monotone
1. 对于$a \in (0, 1]$，函数$\mathbf{1}\{x \ge a\}$属于$\mathcal{M}$，其中两个函数之间的距离为$1$。半径为$\varepsilon \le \frac12$的开球最多包含这些无穷多个函数中的一个。
2. 对于固定的$u$，集合$\{ f > u \}$为空集，或者它是$[c, 1]$或$(c, 1]$，对某些$c$成立。设$F$和$F_N$分别为$P$和$P_N$的分布函数。这些集合的误差为$F(c^-) - F_N(c^-)$和$F(c) - F_N(c)$。因此每个绝对值至多为$Z = \sup_x \lvert F_N(x) - F(x) \rvert$。由$P_N - P$与$du$乘积的菲比尼定理得出
$$ \lvert P_N f - Pf \rvert = \Big\lvert \int_0^1 ( P_N(f > u) - P(f > u) ) \, du \Big\rvert \le Z . $$
$\mathbf{1}_{(c, 1]}$函数属于$\mathcal{M}$，因此对$\mathcal{M}$的上确界等于$Z$。由@eq:vcu-dkw-mean可知，其基于Dvoretzky、Kiefer与Wolfowitz不等式及其最佳常数，得$\mathbb{E} Z \le \sqrt{\pi/(2N)} \le 1.26/\sqrt N$。
:::

::: solution exr:chn-two-sided
如果$\Delta = 0$，则两边都是$0$。

1. 对于$\varepsilon < \Delta/2$，半径为$\varepsilon$的开球内的点到中心的距离小于$2 \varepsilon < \Delta$，因此一个球不够。然后$S \ge \varepsilon \sqrt{\log 2}$对所有$\varepsilon < \Delta/2$成立。
2. $T$位于一个半径为$\Delta$的闭球内，且在其中一点处。由@prop:rmn-volume可知，经平移和尺度变换后，有$N(T, \varepsilon) \le (1 + 2\Delta/\varepsilon)^n \le (3 \Delta/\varepsilon)^n$成立，其中$\varepsilon \le \Delta$成立。如同@exr:chn-cross所述，
$$ \int_0^{\Delta/n} \sqrt{\log N(T, \varepsilon)} \, d\varepsilon \le \Delta \sqrt{\frac{\log(3n) + 1}{n}} \le 1.2 \, \Delta \le 3 S , $$
因为根最大对应$n = 2$，且第1部分给出$\Delta \le 2.41 \, S$。对于其他尺度$\sqrt{\log N(T, \varepsilon)} \le S/\varepsilon$和$\int_{\Delta/n}^{\Delta/2} \frac{d\varepsilon}{\varepsilon} = \log \frac n2 \le \log n$。

由@thm:chn-dudley、$w(T) \le 4 \sqrt2 \, S (3 + \log n)$，以及$3 \le 5 \log n$对$n \ge 2$。
:::

::: solution exr:chn-cube
1. 设$m = \lceil 3/\varepsilon \rceil$和$h = \frac1m$。立方体有$m^3$个单元格，边长为$h$，中心为$x_c$。对于$f \in \mathcal{F}_3$，放置$v_c = h \lfloor f(x_c)/h \rfloor$。遍历所有单元格，使得按此顺序的两个相邻单元格共面。则$f(x_c)$在一步内变化至多为$h$，而$v_c$的变化为$-h$、$0$或$h$。在第一个单元格的角点$0$处，有$\lvert f(x_c) \rvert \le \frac{\sqrt3}{2} h < h$，因此$v_c$为$-h$或$0$。这最多产生$3^{m^3}$个族$(v_c)$。若$f$和$\tilde f$属于同一族，则对$x$在单元格$c$中成立。
$$ \lvert f(x) - \tilde f(x) \rvert \le 2 \cdot \tfrac{\sqrt3}{2} h + \lvert f(x_c) - \tilde f(x_c) \rvert < (\sqrt3 + 1) h < 3h \le \varepsilon . $$
每个家庭对应一个函数，形成一个网络。由于$m \le (3 + \sqrt3)/\varepsilon < 5/\varepsilon$，我们得到$\log N \le 125 \log 3 \cdot \varepsilon^{-3}$。
2. 设$\Delta$为$\mathcal{F}_n$的直径。由$\lvert f(x) \rvert \le \lvert x \rvert$可知，它至多为$2 \sqrt n$。设$\varepsilon_k = 2^{-k} \Delta$，并选取$m \ge 1$满足$\varepsilon_m \le a < \varepsilon_{m-1}$。如果$a \ge \Delta$，就把每个$f$与一个固定函数作比较。否则，$f$的链终止于$f_m$，且$\lVert f - f_m \rVert_\infty < \varepsilon_m$成立，$f$与$f_m$的误差之差小于$2a$。如同@thm:chn-dudley的证明中那样，$k \le m$中链节的代价至多为$\frac{4 \sqrt2}{\sqrt N}$乘以$(\varepsilon_{m+1}, \Delta/2)$上的积分。这里$\varepsilon_{m+1} = \frac14 \varepsilon_{m-1} > \frac a4$。该积分为@eq:chn-truncated。当$n = 3$时，积分至多为$\sqrt C \int_{a/4}^\infty \varepsilon^{-3/2} \, d\varepsilon = 4 \sqrt{C/a}$。取$a = N^{-1/3}$时，两项都具有量级$N^{-1/3}$。对于$E_N$，我们减去$f(0)$，并利用$-f \in \mathcal{F}_3$对$f \in \mathcal{F}_3$成立。
3. 函数$f(x) = \min_i \lvert x - \xi_i \rvert$是$1$-Lipschitz的，且$P_N f = 0$。集合$\{ f < r \}$位于$N$个球内，因此其概率至多为$\frac{4 \pi}{3} N r^3$。当$r = ( \frac{3}{8 \pi N} )^{1/3} = 0.492 \, N^{-1/3}$时，这等于$\frac12$。所以对每个样本都有$Pf \ge \frac r2 \ge 0.24 \, N^{-1/3}$。
:::

::: solution exr:chn-psi1
1. 范数$\lVert \cdot \rVert_{\psi_1}$是关于$\psi(x) = e^x - 1$的Orlicz范数，其中$\psi^{-1}(N) = \log(1 + N)$。所以@prop:sgv-orlicz-maximum把@eq:chn-links替换为界$K r \log(1 + M)$。在@thm:chn-dudley的证明中，当$m \to \infty$时，第一项仍趋于$0$。所以
$$ \mathbb{E} \sup_t X_t \le \sum_{k=1}^\infty K \varepsilon_{k-1} \log(1 + N_k) = 2K \sum_{k=1}^\infty \varepsilon_k \log(1 + N_k) \le 4 K \int_0^{\Delta(T)/2} \log ( 1 + N(T, d, \varepsilon) ) \, d\varepsilon . $$
2. 对于$a < 1$，因为被积函数至多为$\varepsilon^{-a}$量级。当$a < 2$时，Dudley积分是有限的。增量的尾部更重，因此需要更小的集合。
3. 设$\xi_1, \ldots, \xi_M$相互独立，且$\mathbb{P}(\xi_i > x) = e^{-x}$，并设$X_i = \xi_i - 1$。对于$i \ne j$，所有范数$\lVert X_i - X_j \rVert_{\psi_1}$都等于同一个数，因此在$K = 1$下所有距离都相等。$\max_i \xi_i$的均值为$1 + \frac12 + \cdots + \frac1M \ge \log M$。所以最大值的均值像$\log M$一样增长，而$\sqrt{\log M}$的量级更小。
:::

::: solution exr:chn-moments
1. 由Jensen不等式，$( \mathbb{E} \max_i \lvert Z_i \rvert )^p \le \mathbb{E} \max_i \lvert Z_i \rvert^p \le \sum_i \mathbb{E} \lvert Z_i \rvert^p \le M r^p$。
2. 取证明@thm:chn-continuity中的网$U_k$，其半径为$r_k = 2^{-k} \delta$，并取从$t \in F$到$t_0 \in U_0$的链。令$R$为步骤$1, \ldots, m$中各链节绝对值之和，加上从$t_m$到$t$最后一步的绝对值。则对所有$t \in F$有$\lvert X_t - X_{t_0} \rvert \le R$。由第1部分
$$ \mathbb{E} R \le \lvert F \rvert^{1/p} r_m + \sum_{k=1}^m ( A r_k^{-a} )^{1/p} r_{k-1} , \qquad \sum_{k=1}^\infty 2 A^{1/p} r_k^{1 - a/p} = C_1 \delta^{1 - a/p} . $$
当$m \to \infty$时，第一项趋于$0$。对于每一对形如$(s_0, t_0)$且满足$s, t \in F$与$d(s, t) < \eta$的对$(u, v) \in U_0^2$，选取一个这样的对$(s^{uv}, t^{uv})$。则$\lvert X_u - X_v \rvert \le 2R + \lvert X_{s^{uv}} - X_{t^{uv}} \rvert$。所以对所有满足$d(s, t) < \eta$的$s, t \in F$。
$$ \lvert X_s - X_t \rvert \le 4R + \max_{u, v} \lvert X_{s^{uv}} - X_{t^{uv}} \rvert . $$
这样的对至多有$( A \delta^{-a} )^2$个。由第1部分，最后一个最大值的均值至多为$A^{2/p} \delta^{-2a/p} \eta$。
3. 该界与$F$无关，因此对$F$的可数稠密集$D$也成立。首先选择$\delta$使得第一项很小，然后选择$\eta$使得第二项很小。因此，对$\eta \to 0$有$\mathbb{E} \omega(\eta) \to 0$，其中$\omega$来自@thm:chn-continuity的证明。该证明的其余部分仅使用了上述内容以及概率收敛性。
:::

::: solution exr:chn-cosines
1. 如果$k \ge h^{-1/2}$，则$\log(k + 1) \ge \frac12 \log(1/h)$，且当$C_\delta = 4 \cdot 2^{1 + \delta}$时结论成立。如果$k < h^{-1/2}$，则$k^2 h^2 \le h$和$\log(k + 1) \ge \log 2$。这里结论成立，是因为$h (\log(1/h))^{1 + \delta}$在$0 < h \le \frac12$上有界。
2. 由于$\lvert \cos ks - \cos kt \rvert \le \min(2, k \lvert s - t \rvert)$，且当$k \ge 2$时$\log(k + 1) \le 2 \log k$，第1部分在常数中计入$k = 1$这一项，给出：当$h = \lvert s - t \rvert \le \frac12$时
$$ d(s, t)^2 \le \sum_{k=1}^\infty a_k^2 \min(4, k^2 h^2) \le B^2 (\log(1/h))^{-(1 + \delta)} $$
其中$B > 0$有限。所以如果$h \le \frac12$且$\log(1/h) > (B/\varepsilon)^{2/(1 + \delta)}$，则$d(s, t) < \varepsilon$。这一长度的区间给出$\log N([0, 2\pi], d, \varepsilon) \le C + (B/\varepsilon)^{2/(1 + \delta)}$，其中$C$为常数。根至多为$\sqrt C + (B/\varepsilon)^{1/(1 + \delta)}$。它在$0$处的积分有限，因为$\frac{1}{1 + \delta} < 1$。由@thm:chn-continuity可知，存在一个版本，其路径关于$d$一致连续。由于当$\lvert s - t \rvert \to 0$时$d(s, t) \to 0$，它们在$[0, 2\pi]$上连续。
3. $\frac1k (\log k)^{1 + \delta - 2b}$的和是有限的，当且仅当$2b - 1 - \delta > 1$。这样的$\delta > 0$存在，当且仅当$b > 1$。
:::

::: solution exr:chn-ellipsoid
1. 投影$\pi$到前$m$个坐标不会增大距离。所以一个$\mathcal{E}$网给出一个$\pi(\mathcal{E})$网，半径相同，点数不多于原来的点数。集合$\pi(\mathcal{E})$是$\mathbb{R}^m$中的椭球，半轴为$1/\sqrt k$、$k \le m$。它的体积是单位球体积的$(m!)^{-1/2}$倍。半径为$\varepsilon$的球，其体积是这个体积的$\varepsilon^m$倍。
2. 如$m! \le m^m$，第一部分结合$\varepsilon = \frac{1}{2 \sqrt m}$得$N \ge ( 2 \sqrt m )^m m^{-m/2} = 2^m$。对于$\frac{1}{2 \sqrt n} \le \varepsilon \le \frac12$，设$m = \lfloor \frac{1}{4 \varepsilon^2} \rfloor$。则$1 \le m \le n$，$\varepsilon \le \frac{1}{2 \sqrt m}$和$m \ge \frac{1}{8 \varepsilon^2}$。所以
$$ \int_0^\infty \sqrt{\log N(\mathcal{E}, \varepsilon)} \, d\varepsilon \ge \sqrt{\frac{\log 2}{8}} \int_{1/(2 \sqrt n)}^{1/2} \frac{d\varepsilon}{\varepsilon} = \sqrt{\frac{\log 2}{8}} \cdot \frac{\log n}{2} \ge 0.147 \log n . $$
:::

::: solution exr:chn-stationary
所有集合都是有限的，因此所有数都是有限的。$F$不会减少，且$F \ge 0$。

1. 当$M = 1$时，结论为$F(r) \ge F(\sigma a)$。设$M \ge 2$，并设$Y_i$为$X_t - X_{t_i}$在$t \in t_i + B(\sigma a)$上的最大值。在$t_i + B(\sigma a)$上和$B(\sigma a)$上的过程距离相同。所以，在两个方向上，由@thm:gcp-sudakov-fernique都可得$\mathbb{E} Y_i = F(\sigma a)$。作为标准高斯向量的函数，$Y_i$是Lipschitz的，常数为$\sigma a$。由@thm:lsi-herbst和@prop:sgv-maximum
$$ \mathbb{E} \max_i \lvert Y_i - F(\sigma a) \rvert \le \sigma a \sqrt{2 \log(2M)} \le 2 \sigma a \sqrt{\log M} . $$
所有集合$t_i + B(\sigma a)$都在$B(r)$中，因为$\frac r2 + \sigma a \le r$。所以$F(r)$至少是$\max_i (X_{t_i} + Y_i) \ge \max_i X_{t_i} + F(\sigma a) - \max_i \lvert Y_i - F(\sigma a) \rvert$的平均值。由@thm:gcp-sudakov对点$t_i$和半径$a$可知，$\mathbb{E} \max_i X_{t_i} \ge c \, a \sqrt{\log M}$。
2. 用半径为$\frac r2$的$e^{L(r/2)}$个球覆盖$T$，并将每个球用半径为$a$的$B(r/2)$的平移网覆盖。因此$e^{L(a)} \le e^{L(r/2)} N(B(r/2), d, a)$。由@prop:rmn-packing可知，$B(r/2)$中至少有$N(B(r/2), d, a)$个点，它们之间的距离不少于$a$。取部分1中的$\sigma = \min(\frac14, \frac c4)$，于是$c' = \frac c2$。
3. 放入 $q = \frac\sigma4$。然后 $\sigma a = 4 q^2 r$。设 $r_0 > 2 \Delta(T)$ 和 $r_j = (4q^2)^j r_0$，第二次运行时 $r_j' = 2 q r_j$。第2部分对所有 $j$ 和 $F \ge 0$ 成立
$$ c' q \sum_j r_j \sqrt{A_j} \le F(r_0) , \quad c' q \sum_j r_j' \sqrt{A_j'} \le F(r_0') , \quad A_j = L(q r_j) - L(\tfrac{r_j}{2}) , \; A_j' = L(q r_j') - L(\tfrac{r_j'}{2}) . $$
现在 $q r_j = \frac12 r_j'$ 和 $q r_j' = 2 q^2 r_j = \frac12 r_{j+1}$，所以没有空缺：$L(\frac12 r_{j+1}) = \sum_{i \le j} ( A_i + A_i' )$，因为 $L(\frac12 r_0) = 0$。因此
$$ \int_0^\infty \sqrt{L(\varepsilon)} \, d\varepsilon \le \sum_{j=0}^\infty \frac{r_j}{2} \sqrt{L(\tfrac12 r_{j+1})} \le \sum_{j=0}^\infty \frac{r_j}{2} \sum_{i \le j} \big( \sqrt{A_i} + \sqrt{A_i'} \big) \le \sum_{i=0}^\infty r_i \big( \sqrt{A_i} + \sqrt{A_i'} \big) , $$
因为 $\sum_{j \ge i} r_j \le 2 r_i$。最后一项和至多为 $\frac{1}{c' q} ( 1 + \frac{1}{2q} ) \, \mathbb{E} \sup_t X_t$。
4. 这里$d(s, t)^2 = \sum_k 2 a_k^2 (1 - \cos k(s - t))$仅依赖于$s - t$且是连续的。设$G_n$为$n$关于$\frac{2 \pi}{n}$模$2 \pi$的群。当$n$足够大时，每个$t$都存在一个$G_n$点，其距离小于$\varepsilon$，然后$N(T, d, 2 \varepsilon) \le N(G_n, d, \varepsilon)$。由Fatou引理（@thm:mct-fatou）及第3部分
$$ \frac12 \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon = \int_0^\infty \sqrt{\log N(T, d, 2 \varepsilon)} \, d\varepsilon \le C \, \mathbb{E} \sup_{t \in T} X_t . $$
:::

::: solution exr:chn-compute
1. 对于$j \ne k$，当$d(j, k)^2 = a_j^2 + a_k^2 \ge a_k^2 + a_n^2$成立时，若$j, k < n$成立，则$a_k^2 + a_n^2 \ge \varepsilon^2$成立，于是$k$在另一个点的任意邻域之外，必为中心。点$n$不在这些中心的任何邻域内，因此还需一个邻域。以$n$为中心的邻域也包含所有其他点$k < n$。当$b_k = \sqrt{a_k^2 + a_n^2}$适用于$k < n$和$b_n = 0$时，积分值为$\sum_{k=1}^{n-1} ( b_k - b_{k+1} ) \sqrt{\log(k + 1)}$。
2. $\mathbb{E} \max_{k \le n} X_k = \int_0^\infty ( 1 - \prod_k \Phi(u/a_k) ) \, du - \int_0^\infty \prod_k ( 1 - \Phi(u/a_k) ) \, du$.
3. 将因数的对数相加，并对邻居群使用一个值$k$，因为$a_k$变化缓慢。函数`GapMean`和`GapIntegral`在`examples/P8/chaining/`中实现了这一点：

| $n$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|---|
| 平均值 | $1.043$ | $1.287$ | $1.376$ | $1.419$ | $1.444$ | $1.460$ |
| 积分 | $1.547$ | $1.852$ | $2.037$ | $2.169$ | $2.274$ | $2.360$ |
:::

::: solution exr:chn-lean-link
为每个$s \in B$选择一个点$p(s) \in A$，满足$d(s, p(s)) < \varepsilon$。然后$x(s) = x(p(s)) + ( x(s) - x(p(s)) )$，且每一项不超过其最大值。

```lean
example {α : Type*} [MetricSpace α] (x : α → ℝ) (A B : Finset α)
    (hA : A.Nonempty) (hB : B.Nonempty) (ε : ℝ)
    (h : ∀ s ∈ B, ∃ t ∈ A, dist s t < ε) :
    ∃ p : α → α, (∀ s ∈ B, p s ∈ A ∧ dist s (p s) < ε) ∧
      B.sup' hB x ≤ A.sup' hA x + B.sup' hB (fun s => x s - x (p s)) := by
  classical
  have h' : ∀ s, ∃ t, s ∈ B → t ∈ A ∧ dist s t < ε := fun s => by
    by_cases hs : s ∈ B
    · obtain ⟨t, ht⟩ := h s hs
      exact ⟨t, fun _ => ht⟩
    · exact ⟨s, fun hs' => absurd hs' hs⟩
  choose p hp using h'
  refine ⟨p, hp, Finset.sup'_le hB x fun s hs => ?_⟩
  have h1 := Finset.le_sup' x (hp s hs).1
  have h2 := Finset.le_sup' (fun s => x s - x (p s)) hs
  linarith
```
:::
