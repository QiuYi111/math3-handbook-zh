---
title: 答案与解法
---

## 自我检测

::: answer chk:hyt-logic
1. $P_0(T \ge 3) = \frac{17}{70} = 0.243$。只有区域$\{4\}$（大小为$\frac{1}{70} = 0.014$）低于 0.05。
2. $\sqrt{25} \cdot \frac12 = 2.5$，所以功效是$\Phi(2.5 - 1.645) = \Phi(0.855) = 0.804$。
3. $n \ge \bigl(\frac{2.326 + 1.282}{0.5}\bigr)^2 = 52.1$，所以需要53个观测值。
:::

::: answer chk:hyt-p-values
1. $p = \sum_{k=9}^{30} \binom{30}{k} (\frac16)^k (\frac56)^{30-k} = 0.0506$它使用上尾。
2. $p(2.1) = 1 - \Phi(2.1) = 0.0179$。取$z_u = \Phi^{-1}(1 - u)$，则对$0 < u < 1$有$P(p(T) \le u) = P(T \ge z_u) = 1 - \Phi(z_u - 1) = \Phi(1 - z_u)$。
3. p值相互独立且服从均匀分布，因此概率为$1 - 0.95^{10} = 0.401$。
:::

::: answer chk:hyt-neyman-pearson
1. $L(x) = 2x$增大，因此最优检验在$x > 0.95$时拒绝，其功效为$1 - 0.95^2 = 0.0975$。
2. 水平是$P_{1/2}(X \ge 9) = 0.0107$，功效是$P_{0.8}(X \ge 9) = 0.3758$。
3. 最后一步把$k\,(\alpha - E_0 \phi)$从下方用0来界定。它用到了$\alpha - E_0 \phi \ge 0$，并且需要$k \ge 0$。
:::

::: answer chk:hyt-ump
1. 对于$\lambda < \lambda'$，比值是$(\frac{\lambda'}{\lambda})^n e^{(\lambda' - \lambda) T}$，它随$T$增大而增大。UMP检验在$\sum_i x_i < \frac12 \chi^2_{2n, 1 - \alpha}$时拒绝，因为在$\lambda = 1$下$2\sum_i X_i \sim \chi^2(2n)$。
2. 不对。比值$\frac{1 + x^2}{1 + (x - 1)^2}$在$\frac12$处为$x = 0$，在$x = 1$处为2，并且当$x \to \infty$趋近于无穷大时趋于1。
3. $P_{0.8}(T \ge 15) = 0.0173$，所以在5%水平上拒绝。
:::

::: answer chk:hyt-t-tests
1. $t = \frac{\sqrt 9 (996 - 1000)}{6} = -2$，且$|t| < 2.306$。该检验不拒绝$\mu = 1000$。
2. 配对检验的自由度是$10 - 1 = 9$，合并检验的自由度是$10 + 10 - 2 = 18$。
3. 在$d$处的功效是$P(|Z + \delta| > c\sqrt{V/k})$，$|Z - \delta| = |-Z + \delta|$有相同的分布，因为$-Z$与$Z$同分布。
:::

::: answer chk:hyt-likelihood-ratio
1. $-2 \ln \Lambda = 2\Bigl(x \ln \frac{x}{n p_0} + (n - x) \ln \frac{n - x}{n (1 - p_0)}\Bigr)$，其中$0 \ln 0 = 0$。
2. 零假设施加了三个限制，所以$r = 3$。
3. $\Lambda_n^{1/5} = \bigl(1 + \frac{2.262^2}{9}\bigr)^{-1} = 0.638$，所以 $\Lambda_n = 0.638^5 = 0.105$。
:::

::: answer chk:hyt-chi-squared
1. $6 - 1 - 2 = 3$.
2. $\sum_j E_{ij} = \frac{R_i}{n} \sum_j C_j = \frac{R_i}{n} \cdot n = R_i$.
3. 由第2部分可知，$O_{ij} - E_{ij}$的每一行及每一列的和均为0，因此$O_{11} - E_{11} = -(O_{12} - E_{12}) = -(O_{21} - E_{21}) = O_{22} - E_{22}$。
:::

::: answer chk:hyt-duality
1. 它对所有$\mu_0 < 2.1$和所有$\mu_0 > 3.4$都拒绝。
2. 阈值为 0.0125、0.0167、0.025 和 0.05。霍尔姆法拒绝前三个，邦费罗尼校正法拒绝一个。
3. 并集界对任何事件都成立，并且只用到每个p值的分布。
:::

## 练习题

::: solution exr:hyt-t-data
$t = \frac{\sqrt{10}\,(17.58 - 18)}{\sqrt{1.753}} = -1.003$，且$|t| < 2.262$，所以检验不拒绝。由于$|t| < t_{9, 0.10} = 1.383$，双侧p值高于0.2，其值为0.342。这并不能说明均值是18（@pit:hyt-accept）。
:::

::: solution exr:hyt-binomial-p
$p = P_{1/2}(X \le 8) = \sum_{k=0}^{8} \binom{20}{k} 2^{-20} = 0.252$。双侧p值为$2 \cdot 0.252 = 0.503$。数据与$p = \frac12$相符。
:::

::: solution exr:hyt-size-region
1. $P(X = 5) = \frac1{32} = 0.031$ 和 $P(X \ge 4) = \frac{6}{32} = 0.1875$。
2. $0.8^5 = 0.328$，且$0.8^5 + 5 \cdot 0.8^4 \cdot 0.2 = 0.737$。
3. 检验的$P(X \ge c)$分别为$1, \frac{31}{32}, \frac{26}{32}, \frac{16}{32}, \frac{6}{32}, \frac{1}{32}$和0。不存在水平为0.05的这种检验。
:::

::: solution exr:hyt-exponential-np
1. 取$s = \sum_i x_i$，得$L = \frac{2^5 e^{-2s}}{e^{-s}} = 32 e^{-s}$，它随$s$递减。最优检验在$s < c$时拒绝。在$\lambda = 1$下，$2S \sim \chi^2(10)$，所以$P(2S < 3.940) = 0.05$，$c = 1.970$。
2. 在$\lambda = 2$下，$4S \sim \chi^2(10)$，所以幂是$P(\chi^2(10) < 7.880) = 0.359$。
3. 该检验不依赖于备择假设$\lambda = 2$，且该分布族在$-S$上具有单调似然比。@thm:hyt-karlin-rubin适用。
:::

::: solution exr:hyt-z-power
1. $n \ge \bigl(\frac{1.645 + 0.842}{0.3}\bigr)^2 = 68.7$，所以是69。
2. $n \ge \bigl(\frac{1.960 + 0.842}{0.3}\bigr)^2 = 87.2$，所以是88。
3. $\beta(d) = \Phi\bigl(\sqrt n\,(d - \frac{z_\alpha}{\sqrt n})\bigr)$是$\mathcal N(\frac{z_\alpha}{\sqrt n}, \frac1n)$的分布函数。它的中位数是$\frac{z_\alpha}{\sqrt n}$，此处功效为$\frac12$。
:::

::: solution exr:hyt-die
每个$E_i = 10$，所以$X^2 = \frac{25 + 4 + 1 + 4 + 0 + 100}{10} = 13.4 > 11.070$。该检验拒绝了“骰子公平”这一假设，p值为0.020。点6贡献了13.4中的10。
:::

::: solution exr:hyt-two-by-two
1. 取$E_{11} = \frac{(a + b)(a + c)}{n}$，则$a - E_{11} = \frac{a(a + b + c + d) - (a + b)(a + c)}{n} = \frac{ad - bc}{n}$。由@chk:hyt-chi-squared可知，四个差的绝对值都是$\frac{|ad - bc|}{n}$。所以$X^2 = \frac{(ad - bc)^2}{n^2} \sum_{ij} \frac{1}{E_{ij}}$。四项$\frac{n}{R_i C_j}$相加得$\frac{n \cdot n \cdot n}{(a + b)(c + d)(a + c)(b + d)}$，因为$\sum_i \frac{1}{R_i} = \frac{n}{R_1 R_2}$，列也同理。
2. $a = 30$，$b = 20$，$c = 15$，$d = 35$：$ad - bc = 750$，以及$X^2 = \frac{100 \cdot 750^2}{50 \cdot 50 \cdot 45 \cdot 55} = 9.09 > 6.635$。该检验在1%水平上拒绝独立性，$p = 0.0026$。
:::

::: solution exr:hyt-sleep-paired
1. $t = \frac{\sqrt{10}\,(1.58 - 1)}{1.230} = 1.491 < 1.833$。该检验不拒绝，单侧p值为0.085。数据表明有改善，但并不能说明改善超过一小时。
2. $t_W = \frac{2.33 - 0.75}{\sqrt{(3.201 + 4.009)/10}} = 1.861$，连同$\nu = 17.8$和$p = 0.079$，与配对检验的0.0028相比。两列高度相关，因为一名患者用一种药睡得好，用另一种药也睡得好。Welch检验把患者之间的差异算作噪声，而配对检验则消除了这种差异。
:::

::: solution exr:hyt-t-power-compute
1. `TPower`在$n = 32$处给出的功效为0.782，在$n = 33$处为0.795，在$n = 34$处为0.808，所以$n = 34$。z公式给出$\bigl(\frac{1.960 + 0.842}{0.5}\bigr)^2 = 31.4$，所以是32：它忽略了估计$\sigma$的代价。
2. 模拟得到的功效标准误差为$\sqrt{0.8 \cdot 0.2 / 20000} = 0.0028$，因此这两个数值的差应约为0.006以内。
3. 对于$d = 0.2$，$n = 199$；对于$d = 0.8$，$n = 15$。在对数尺度上，这些点大致落在一条斜率为$-2$的直线上：$n$略高于$\frac{7.85}{d^2}$，即z公式，且差距在$d$较大时最为显著。
:::

::: solution exr:hyt-prove-np
1. 检验$\phi \equiv \alpha$的水平为$\alpha$，功效为$\alpha$。由于$\phi^*$最佳，故$E_1 \phi^* \ge \alpha$。
2. 若$E_1 \phi^* = \alpha$，则$\phi \equiv \alpha$也是最佳检验。证明@prop:hyt-no-two-sided-ump的论证表明，每一个最佳检验在$f_1 > k f_0$处取值为1，在$f_1 < k f_0$处取值为0，几乎处处成立。由于$\phi \equiv \alpha$不取这两个值，故$f_1 = k f_0$几乎处处成立。积分得$k = 1$，因此$f_1 = f_0$几乎处处成立。
3. 在可数样本空间上，$E_1 \phi^* - E_1 \phi - k(E_0 \phi^* - E_0 \phi) = \sum_x (\phi^*(x) - \phi(x))(f_1(x) - k f_0(x))$，且每一项至少为0，由证明中的符号论证可知。
:::

::: solution exr:hyt-prove-p-uniform
1. 设$F$为$T$在$H_0$下的分布函数。则$p = P_0(T \ge t) = 1 - F(t)$，因为$P_0(T = t) = 0$。由@thm:quantile-transform知，$F(T)$在$[0, 1]$上服从均匀分布，所以$1 - F(T)$也服从均匀分布。
2. 对于$U$均匀分布，$P(-2 \ln U > x) = P(U < e^{-x/2}) = e^{-x/2}$，有$\chi^2(2)$定律。一个由$k$个相互独立的$\chi^2(2)$变量构成的和服从$\chi^2(2k)$分布（@prop:sdist-chi-squared-additive）。
3. $-2(\ln 0.08 + \ln 0.11 + \ln 0.06) = 15.09 > 12.592$，因此联合检验被拒绝，伴随 $p = 0.020$，尽管单个研究均未被拒绝。
:::

::: solution exr:hyt-t-lrt
设 $N = m + n$。在均值固定的情况下，最佳 $\sigma^2$是平方偏差的平均值，似然函数的最大值是 $(\hat\sigma^2)^{-N/2}$的常数倍。在整个 $\Theta$范围内，$N \hat\sigma^2 = \sum_i (x_i - \bar x)^2 + \sum_j (y_j - \bar y)^2 = (N - 2) s_p^2$都成立。在 $H_0$条件下，共同均值为 $\bar z = \frac{m \bar x + n \bar y}{N}$，且
$$ N \hat\sigma_0^2 = (N - 2) s_p^2 + m(\bar x - \bar z)^2 + n(\bar y - \bar z)^2 = (N - 2) s_p^2 + \frac{mn}{N}(\bar x - \bar y)^2 . $$
所以$\Lambda^{-2/N} = \frac{\hat\sigma_0^2}{\hat\sigma^2} = 1 + \frac{mn (\bar x - \bar y)^2}{N (N - 2) s_p^2} = 1 + \frac{T^2}{N - 2}$，因为$\frac{mn}{N} = (\frac1m + \frac1n)^{-1}$。
:::

::: solution exr:hyt-prove-holm
1. 兰兰拒绝$H_{(j)}$当且仅当$p_{(i)} \le \frac{\alpha}{m - i + 1}$对所有$i \le j$成立，即当$(m - i + 1) p_{(i)} \le \alpha$对所有$i \le j$成立时。在$\alpha < 1$条件下，这即为$\tilde p_{(j)} \le \alpha$。
2. $(m - i + 1) p_{(i)}$ 的取值为 0.010、0.036、0.048、0.063、0.120、0.205、0.48、0.81、0.96 和 0.81。它们的运行最大值为 0.010、0.036、0.048、0.063、0.120、0.205、0.48、0.81、0.96 和 0.96。其中三个不超过 0.05。
3. 设$j$为真实零假设中p值最小的一个在原排序中的位置。若某个真实零假设被拒绝，则$H_{(j)}$也被拒绝，因此$(m - j + 1) p_{(j)} \le \alpha$。由于$m - j + 1 \ge m_0$，这推出$p_{(j)} \le \frac{\alpha}{m_0}$，由并集界可知，该事件的概率至多为$\alpha$。
:::

::: solution exr:hyt-uniform-ump
1. 设$c = (1 - \alpha)^{1/n}$。对于$\theta \ge c$，$\beta(\theta) = P_\theta(\max_i X_i > c) = 1 - (\frac{c}{\theta})^n$；对于$\beta(\theta) = 0$，$\theta < c$。它是递增的，因此水平为$\beta(1) = 1 - c^n = \alpha$。
2. 固定 $\theta_1 > 1$，设 $\psi$的水平为 $\alpha$。在 $\{\max_i x_i \le 1\}$上，相对于 $\theta_1$的密度为 $\theta_1^{-n}$，相对于 $\theta = 1$的密度为 1。因此 $E_{\theta_1}[\psi \mathbf 1\{\max \le 1\}] = \theta_1^{-n} E_1 \psi \le \theta_1^{-n} \alpha$。在 $\{\max_i x_i > 1\}$上，$\psi \le 1$，该集合的概率为 $1 - \theta_1^{-n}$。所以 $E_{\theta_1} \psi \le 1 - \theta_1^{-n}(1 - \alpha) = \beta(\theta_1)$。
3. $c = 0.95^{0.1} = 0.99488$，且$\beta(1.2) = 1 - \frac{0.95}{1.2^{10}} = 0.847$。
:::

::: hint exr:hyt-neyman-pearson-1933
错误出现在论文早期，作为第一类和第二类错误，主要结果则通过两个似然比来选择区域。将其条件与@thm:hyt-neyman-pearson的第2部分比较。
:::

::: hint exr:hyt-pearson-1900
皮尔逊统计量是$X^2$的@def:sim-chi-squared。对每个实例，计算单元格数量和从数据中拟合的参数个数，并将$k - 1$与$k - 1 - d$进行比较。
:::

::: hint exr:hyt-holm-1979
霍姆法的证明基于布尔不等式，与@prop:hyt-holm的证明类似。对于加权形式，采用相同的证明，只需将事件$p_i > \alpha w_i / W_0$代入每个真实零假设$i$，其中$W_0$是真实零假设的总权重。
:::
