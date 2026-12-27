---
title: 答案与解法
---

## 自我检测

::: answer chk:lind-arrays
1. 生成函数是$x(x + 1)(x + 2)/6 = (2x + 3x^2 + x^3)/6$，所以 $\mathbb{P}(K_3 = 1) = \frac13$、$\mathbb{P}(K_3 = 2) = \frac12$ 和 $\mathbb{P}(K_3 = 3) = \frac16$。在$6$个置换中，两个$3$循环有一个循环，三个对换有两个循环，恒等置换有三个循环。
2. 对 $k = 1, 2, 3$，取 $X_{3,k} = (I_k - 1/k)/s_3$，其中 $s_3^2 = 0 + \frac14 + \frac29 = \frac{17}{36}$。项 $X_{3,1}$ 等于 $0$，因为总有 $I_1 = 1$。
3. $\operatorname{Var} Y_k = \mathbb{E} Y_k^2 = k^2 \cdot \frac{1}{k^2} = 1$。由并集界，概率至多为 $\sum_{k > m} 1/k^2 \le \int_m^\infty x^{-2} \, dx = 1/m$。
:::

::: answer chk:lind-condition
1. 对每个 $n$，都有 $L_n(\varepsilon) = \mathbb{E}[Z^2 \mathbf{1}\{\lvert Z \rvert > \varepsilon\}] > 0$，所以林德伯格条件不成立。但每个 $n$ 时 $S_n = Z$ 都服从正态分布，所以 $S_n \Rightarrow Z$。费勒条件也不成立，因为那一份是 $1$。
2. 当 $s_n \ge 2$ 时 $\lvert X_{n,k} \rvert = \lvert I_k - 1/k \rvert / s_n \le 1/s_n \le \frac12$，所以求和中只计入大于 $0.5$ 的值。满足 $s_n \ge 2$ 的最小 $n$ 是 $158$。事实上，对 $k \ge 2$ 有 $\lvert I_k - 1/k \rvert \le 1 - 1/k$，所以只需 $n = 150$ 就有 $L_n(0.5) = 0$。
3. 因为$\lvert X_{n,k} \rvert \le 1/s_n$，$\sum_k \mathbb{E} X_{n,k}^4 \le s_n^{-2} \sum_k \mathbb{E} X_{n,k}^2 = 1/s_n^2 \to 0$。
:::

::: answer chk:lind-theorem
1. 林德伯格条件使@eq:lind-sum-bound中的项 $t^2 L_n(\varepsilon)$ 趋于 $0$。费勒条件 $m_n \to 0$ 把 $x_k$ 放在 $[0, 1]$ 中，并使 $\sum_k x_k^2 / 2 \to 0$ 成立。它不是额外的假设，因为 @prop:lind-lyapunov-implies 的第2部分由林德伯格条件推出它。
2. 取 $m = 1$ 和 $\sigma_1 = 1$ 时，这个界是 $\lVert f''' \rVert (\varepsilon/6 + 0.27) + \lVert f'' \rVert \, \mathbb{E}[Z^2 \mathbf{1}\{\lvert Z \rvert > \varepsilon\}]$，它是正的。左边是 $0$。只有所有 $\sigma_k$ 都很小时，这个界才有用。
3. 函数$g$在$[0, 1]$之外是常数，所以要使 $g'''$ 存在且连续，$g'$、$g''$ 和 $g'''$ 在 $0$ 和 $1$ 处必须为零。在 $g' = -140 v^3 (1 - v)^3$ 下，因子 $v^3$ 使 $g'$、$g''$ 和 $g'''$ 在 $0$ 处为零，因子 $(1 - v)^3$ 使它自己在 $1$ 处为零。当幂为 $1$ 时，$g' = -6v(1 - v)$ 和 $g''(0) = -6$ 是右导数，左导数却是 $g'' = 0$，所以 $g''$ 在 $0$ 处跳跃。
:::

::: answer chk:lind-examples
1. 这里 $a_k^2 = 1/k$，所以 $s_n^2 = H_n \to \infty$，且 $\max_k a_k^2 / s_n^2 = 1/H_n \to 0$。这是 @ex:lind-weighted-signs 中 $b = -\frac12$ 的情形，所以 $S_n / s_n \Rightarrow Z$。
2. 这个混合分布是对称的，因此$\mathbb{P}(S > 0) = \frac12$，与$Z$相同。每一个对称分布在这里都给出$\frac12$，所以这个概率无法区分混合分布与正态分布。
3. $\prod_{k \ge 2} (1 - 1/k^2) = \prod_{k \ge 2} \frac{(k - 1)(k + 1)}{k^2} = \lim_n \frac{1}{2} \cdot \frac{n + 1}{n} = \frac12$.
:::

::: answer chk:lind-multivariate
1. 由@prop:lind-gaussian-linear的第2部分及$B = (1, -1)$，得$X_1 - X_2 \sim N(0, 1 - 1.6 + 1) = N(0, 0.4)$。数对$(X_1, X_2 - cX_1)$是以$\operatorname{Cov}(X_1, X_2 - cX_1) = 0.8 - c$为协方差的高斯向量。对于$c = 0.8$，该协方差为$0$，而@prop:lind-uncorrelated-independent说明二者相互独立。
2. $q = (1, \ldots, 1)/\sqrt{6}$ 和 $P = I - \frac16 J$，其中 $J$ 的所有元素均为 $1$。则 $Pq = q - q \langle q, q \rangle = 0$。
3. 是的。如果各$X_j \sim N(\mu_j, \sigma_j^2)$相互独立，则$\varphi_X(t) = \prod_j e^{i t_j \mu_j - \sigma_j^2 t_j^2/2}$，其中的@eq:lind-gaussian-chf成立，$\sigma_j^2$构成对角矩阵。
:::

::: answer chk:lind-berry-esseen
1. $3/\sqrt{n} \le 0.01$需要$n \ge 90\,000$。$0.4748/\sqrt{n} \le 0.01$需要$n \ge 2255$。
2. 然后$T = \infty$，且@prop:chf-density的反演公式需要$\varphi$可积。对格点分布来说，它不可积，而且该分布根本没有密度。平滑后，$X + Y$的特征函数在$[-T, T]$之外为零。
3. @thm:lind-berry-esseen的误差界是$3 \cdot 2.7333 / 10 = 0.820$，为真实值的十倍。@prop:berry-esseen的误差界是$0.4748 \cdot 0.27333 = 0.1298$，约为$1.6$倍的真实值。
:::

::: answer chk:lind-stable
1. 由@thm:lind-stable和@exr:lind-cauchy-limit，$S_n / n$趋于特征函数为$e^{-\pi \lvert t \rvert / 2}$的分布，即尺度为$\pi/2$的柯西分布。它不几乎必然收敛。对每个$k$，$\limsup_n S_n / n$不依赖于$X_1, \ldots, X_k$，所以由@thm:indep-kolmogorov-01它几乎必然是常数。那么几乎必然的极限将是一个常数$c$，并且$S_n / n \Rightarrow \delta_c$，但这不是柯西分布。
2. 由@prop:chf-sum可知，该和的特征函数为$e^{-c_1 \lvert t \rvert^\alpha} e^{-c_2 \lvert t \rvert^\alpha} = e^{-(c_1 + c_2) \lvert t \rvert^\alpha}$；再由@prop:chf-vector-uniqueness在维度$1$下可确定分布。
3. 是的。$1/(1 - it) = \big( (1 - it)^{-1/n} \big)^n$，且$(1 - it)^{-1/n}$是形状为$1/n$、速率为$1$的伽马分布的特征函数。@exr:chf-gamma的计算对每个实数形状$a > 0$都成立：在积分号下求导得$\varphi'(t) = ia \varphi(t)/(1 - it)$，因此$\varphi(t) = (1 - it)^{-a}$。
:::

## 练习题

::: solution exr:lind-growing-uniform
1. $\operatorname{Var} Y_k = \frac{1}{2k} \int_{-k}^{k} y^2 \, dy = k^2/3$，且$\sum_{k \le n} k^2 / 3 = n(n + 1)(2n + 1)/18$。
2. $s_n^2 \ge 2n^3/18 = n^3/9$，所以 $\lvert Y_k \rvert / s_n \le n / s_n \le 3/\sqrt{n} \to 0$对所有 $k \le n$成立。由@prop:lind-lyapunov-implies的第4部分可知，Lindeberg条件成立，且@thm:lind-lindeberg-feller给出$S_n / s_n \Rightarrow Z$。
3. 不是。此时$\operatorname{Var} Y_k = 4^k/3$，最后一项所占份额为$4^n / \sum_{k \le n} 4^k \to \frac34$，因此费勒条件不成立。如同@exr:lind-binary-signs，$S_n / 2^n$与$\sum_{j=0}^{n-1} 2^{-j} V_j$同分布，其中$V_j$在$[-1, 1]$上均匀分布，该分布趋于$W = \sum_{j \ge 0} 2^{-j} V_j$的分布。由于$\lvert W \rvert \le 2$，$S_n / s_n$的极限是有界的，不是正态分布。
:::

::: solution exr:lind-cycle-moments
1. $\mathbb{E} I_k = 1/k$且$\operatorname{Var} I_k = 1/k - 1/k^2$，由独立性可知方差相加。当$n = 10$时，$H_{10} = 7381/2520 = 2.9290$且$\sum_{k \le 10} 1/k^2 = 1.5498$，因此方差为$1.3792$。
2. 对于$k \le x \le k + 1$，$1/x \le 1/k$，所以$H_n \ge \int_1^{n+1} dx/x = \log(n + 1)$。对于$k - 1 \le x \le k$，$1/x \ge 1/k$，所以$H_n - 1 \le \int_1^n dx/x = \log n$。由于$H_n - \operatorname{Var} K_n = \sum_{k \le n} 1/k^2 < 2$，$\operatorname{Var} K_n / \log n \to 1$。
:::

::: solution exr:lind-gaussian-linear
1. $(U, V) = BX$与$B = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$。然后$B \Sigma B^{\mathsf T} = \begin{pmatrix} 3.6 & 0 \\ 0 & 0.4 \end{pmatrix}$，所以$(U, V) \sim N(0, B \Sigma B^{\mathsf T})$。
2. 该矩阵是对角矩阵，所以由@prop:lind-uncorrelated-independent可知$U$和$V$相互独立。两者都关于$0$对称，所以$\mathbb{P}(U > 0, V > 0) = \frac12 \cdot \frac12 = \frac14$。
:::

::: solution exr:lind-records
1. 由@ex:clt-records可知，$R_n$是若干独立指示变量之和，且$\mathbb{P}(I_k = 1) = 1/k$，因此$\mathbb{E} R_n = H_n$且$\operatorname{Var} R_n = s_n^2 \le H_n$。对$\varepsilon > 0$，由切比雪夫不等式（@thm:chebyshev-inequality）得$\mathbb{P}(\lvert R_n - H_n \rvert > \varepsilon \log n) \le H_n / (\varepsilon^2 (\log n)^2) \to 0$，因为$H_n \le 1 + \log n$。所以$(R_n - H_n)/\log n \to 0$依概率成立，且$H_n / \log n \to 1$。
2. 由$H_{1000} = 7.4855$与$s_{1000} = 2.4169$得：$1 - \Phi((11.5 - H_n)/s_n) = 0.0484$，且$1 - \Phi((12 - H_n)/s_n) = 0.0309$。由$\log 1000 = 6.9078$得：$1 - \Phi((12 - 6.9078)/2.6283) = 0.0263$。
3. 第一个最好，但仍偏小$14\%$。$R_n$的分布接近泊松分布，右尾比正态分布长。精确值为$\sum_{k \ge 12} \mathbb{P}(K_{1000} = k)$，它来自@alg:lind-cycles将$1000$个伯努利分布卷积得到的分布。
:::

::: solution exr:lind-cycles-lyapunov
1. $\lvert I_k - 1/k \rvert \le 1$，所以$\mathbb{E} \lvert I_k - 1/k \rvert^3 \le \mathbb{E}(I_k - 1/k)^2 = v_k$且$\rho_n \le s_n^2 / s_n^3 = 1/s_n \to 0$。
2. 由$p = 1/k$与$q = 1 - p$得$\mathbb{E} \lvert I_k - p \rvert^3 = p q^3 + q p^3 = pq(1 - 2pq) = v_k - 2 v_k^2$。所以$\rho_n s_n = 1 - 2 \sum_k v_k^2 / s_n^2 \to 1$，因为$\sum_k v_k^2 \le \sum_k 1/k^2 < 2$。当$n = 10$时，$1/s_n = 0.8515$与$\rho_n = 0.5592$相比；当$n = 10^5$时，$1/s_n = 0.3094$与$\rho_n = 0.2903$相比。乘积$\rho_n s_n$分别为$0.657$和$0.938$。
:::

::: solution exr:lind-binary-signs
1. $s_n^2 = (4^{n+1} - 4)/3$，所以最后一项所占份额为$4^n / s_n^2 = 3 \cdot 4^n / (4^{n+1} - 4) \to \frac34$。
2. $j = n - k$，所以$S_n / 2^n = \sum_{j=0}^{n-1} 2^{-j} \varepsilon_{n-j}$，且符号$\varepsilon_{n-j}$是相互独立的公平符号。特征函数为$\prod_{j=0}^{n-1} \cos(t/2^j)$。应用$\sin 2u = 2 \sin u \cos u$$n$次，得$\sin 2t = 2^n \sin(t/2^{n-1}) \prod_{j=0}^{n-1} \cos(t/2^j)$。当$n \to \infty$时，$2^n \sin(t/2^{n-1}) \to 2t$，因此乘积趋于$\sin(2t)/(2t)$，即$[-2, 2]$上均匀分布的特征函数（@prop:chf-table和@prop:chf-basic）。由@thm:chf-levy-continuity，$S_n / 2^n$依分布趋于该分布。
3. $s_n / 2^n \to \sqrt{4/3} = 2/\sqrt{3}$。由@prop:clt-affine可知，$S_n / s_n$趋于$(\sqrt{3}/2) U$的分布，其中$U$在$[-2, 2]$上均匀分布，即该分布在$[-\sqrt{3}, \sqrt{3}]$上均匀分布。其方差为$1$，这是必然的。
:::

::: solution exr:lind-chi-squared
1. $\mathbb{E} e^{s Z_1^2} = \frac{1}{\sqrt{2\pi}} \int e^{-(1 - 2s) z^2/2} \, dz = (1 - 2s)^{-1/2}$，通过代入$y = \sqrt{1 - 2s} \, z$。
2. 由@thm:mgf-sum-independent可知，$\lvert Z \rvert^2$的矩生成函数为$(1 - 2s)^{-k/2}$，在$s < \frac12$范围内成立。分布$\operatorname{Gamma}(\frac{k}{2}, \frac12)$具有$\int_0^\infty e^{sx} f(x) \, dx = (\frac12)^{k/2} / (\frac12 - s)^{k/2} = (1 - 2s)^{-k/2}$，这是通过在伽马积分中进行变量代换$y = (\frac12 - s) x$得到的。两者在$0$附近均有限，因此@thm:mgf-uniqueness得出$\lvert Z \rvert^2 \sim \chi^2(k)$。
3. $\lvert QZ \rvert^2 = \langle Z, Q^{\mathsf T} Q Z \rangle = \lvert Z \rvert^2$。又由@prop:lind-gaussian-linear得$QZ \sim N(0, Q Q^{\mathsf T}) = N(0, I)$，所以$QZ$与$Z$同分布，而$\lvert QZ \rvert^2$与$\lvert Z \rvert^2$同分布。
:::

::: solution exr:lind-sqrt-array
1. $\operatorname{Var} Y_k = k \cdot \frac1k = 1$，所以$s_n^2 = n$，且每一项所占份额为$1/n$。项$Y_k / \sqrt{n}$的模超过$\varepsilon$，当且仅当它不满足$0$且不满足$k > \varepsilon^2 n$；此时它贡献其全部方差$1/n$。所以$L_n(\varepsilon) = \#\{k \le n : k > \varepsilon^2 n\}/n \to 1 - \varepsilon^2$。
2. 费勒条件成立，而林德伯格条件不成立，因此根据@thm:lind-lindeberg-feller的第2部分，$S_n / \sqrt{n}$不趋于$N(0, 1)$。
3. 设 $z_k = -\frac1k (1 - \cos(t\sqrt{k/n}))$，因此 $\varphi_{Y_k/\sqrt{n}}(t) = 1 + z_k$。由于 $1 - \cos x \le x^2/2$，得 $\lvert z_k \rvert \le t^2/(2n)$。如同第2部分证明@thm:lind-lindeberg-feller中所述，$\lvert \prod_k (1 + z_k) - e^{\sum_k z_k} \rvert \le \sum_k \lvert z_k \rvert^2 \le t^4/(4n) \to 0$。和 $-\sum_k z_k = \frac1n \sum_k \frac{n}{k} (1 - \cos(t \sqrt{k/n}))$ 是定义在 $(0, 1]$ 上的有界连续函数 $(1 - \cos t\sqrt{u})/u$ 的黎曼和，因此它趋近于积分。由 $u = v^2/t^2$，积分值为 $2 \int_0^t (1 - \cos v)/v \, dv$。数值上，极限在 $t = 1$ 处为 $e^{-0.4796} = 0.6190$，在 $t = 2$ 处为 $e^{-1.6948} = 0.1836$，与正态分布的 $0.6065$ 和 $0.1353$ 相比。
:::

::: solution exr:lind-vector-lindeberg
1. 设 $v_n = \sum_k \langle a, C_{n,k} a \rangle$，为 $\langle a, \sum_k X_{n,k} \rangle$的方差。则 $v_n \to v = \langle a, \Sigma a \rangle > 0$。由于 $\lvert \langle a, x \rangle \rvert \le \lvert a \rvert \lvert x \rvert$，
$$ \frac{1}{v_n} \sum_k \mathbb{E}\big[ \langle a, X_{n,k} \rangle^2 \mathbf{1}\{\lvert \langle a, X_{n,k} \rangle \rvert > \varepsilon \sqrt{v_n}\} \big] \le \frac{\lvert a \rvert^2}{v_n} \sum_k \mathbb{E}\big[ \lvert X_{n,k} \rvert^2 \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon \sqrt{v_n} / \lvert a \rvert\} \big] , $$
趋向于 $0$，因为 $\varepsilon \sqrt{v_n}/\lvert a \rvert$ 在 $n$ 足够大时始终大于一个固定的正数。
2. 由第1部分及@thm:lind-lindeberg-feller得$\langle a, S_n \rangle / \sqrt{v_n} \Rightarrow Z$，由@prop:clt-affine得$\langle a, S_n \rangle \Rightarrow N(0, v)$。若$v = 0$，则$\mathbb{E} \langle a, S_n \rangle^2 = v_n \to 0$，切比雪夫不等式给出$\langle a, S_n \rangle \to 0$依概率成立，因而依分布成立。两种情况都有$\langle a, S_n \rangle \Rightarrow \langle a, W \rangle$且$W \sim N(0, \Sigma)$，由@thm:chf-cramer-wold得$S_n \Rightarrow W$。
:::

::: solution exr:lind-gaussian-density
1. $Z$具有密度$(2\pi)^{-d/2} e^{-\lvert z \rvert^2/2}$。映射$z \mapsto \mu + Az$可逆，其雅可比行列式为$\lvert \det A \rvert = \sqrt{\det \Sigma}$。由@thm:linear-change-volume可知，$X$具有密度$(2\pi)^{-d/2} e^{-\lvert A^{-1}(x - \mu) \rvert^2 / 2} / \sqrt{\det \Sigma}$，且$\lvert A^{-1} y \rvert^2 = \langle y, (A A^{\mathsf T})^{-1} y \rangle = \langle y, \Sigma^{-1} y \rangle$。
2. 对于$\Sigma = \begin{pmatrix} \sigma_1^2 & \rho \sigma_1 \sigma_2 \\ \rho \sigma_1 \sigma_2 & \sigma_2^2 \end{pmatrix}$、$\det \Sigma = \sigma_1^2 \sigma_2^2 (1 - \rho^2)$和$\langle y, \Sigma^{-1} y \rangle = \frac{1}{1 - \rho^2} \big( \frac{y_1^2}{\sigma_1^2} - \frac{2\rho y_1 y_2}{\sigma_1 \sigma_2} + \frac{y_2^2}{\sigma_2^2} \big)$，得到@def:bivariate-normal的密度。
3. 由$\Sigma = Q \Lambda Q^{\mathsf T}$和$w = Q^{\mathsf T} y$，以及$\langle y, \Sigma^{-1} y \rangle = \sum_j w_j^2 / \lambda_j$可知，水平集是椭圆，其坐标轴沿特征向量方向，半轴长度为$\sqrt{c \lambda_j}$。在例题中，特征向量为$(1, 1)/\sqrt{2}$和$(1, -1)/\sqrt{2}$，对应的特征值为$1.8$和$0.2$。长轴是短轴的$3$倍。
:::

::: solution exr:lind-sample-mean
1. 向量$(X_1, \ldots, X_n) \sim N(\mu \mathbf{1}, \sigma^2 I)$由@chk:lind-multivariate的答案得到，题中向量是该向量在一次线性映射下的像。@prop:lind-gaussian-linear的第二部分适用。
2. $\operatorname{Cov}(\bar X, X_i) = \sigma^2/n$ 和 $\operatorname{Var} \bar X = \sigma^2/n$，所以 $\operatorname{Cov}(\bar X, X_i - \bar X) = 0$。根据 @prop:lind-uncorrelated-independent 的两组情形形式，$\bar X$ 与向量 $(X_i - \bar X)_i$ 独立，因而也与样本方差独立，样本方差是它的函数。
3. 设 $Z_i = (X_i - \mu)/\sigma$，所以 $Z \sim N(0, I)$，且设 $q = (1, \ldots, 1)/\sqrt{n}$。则 $(X_i - \bar X)/\sigma$是以 $P = I - q q^{\mathsf T}$ 表示的 $PZ$ 的坐标，且 $\sum_i (X_i - \bar X)^2 / \sigma^2 = \lvert PZ \rvert^2 \sim \chi^2(n - 1)$，这由 @prop:lind-pearson 证明的最后一段得出。
:::

::: solution exr:lind-berry-esseen-bounded
1. $\rho = \mathbb{E} \lvert X - \mu \rvert^3 \le M \, \mathbb{E}(X - \mu)^2 = M \sigma^2$，所以 $\rho/\sigma^3 \le M/\sigma$。
2. 这里 $\rho/\sigma^3 = 0.82/0.3 = 2.7333$，所以 $3\rho/\sigma^3 = 8.2$。要证明界限 $8.2/\sqrt{n} \le 0.01$成立，需要 $n \ge 820^2 = 672\,400$。要证明界限 $0.4748 \cdot 2.7333/\sqrt{n} = 1.2978/\sqrt{n} \le 0.01$成立，需要 $n \ge 16\,843$。
3. $0.842/\sqrt{n} \le 0.01$式对$n \ge 84.2^2$成立，所以大约有$n = 7100$。
:::

::: solution exr:lind-one-sided-pareto
1. 设 $m = \mathbb{E} X$ 和 $s = t/n^{1/\alpha}$。则 $\psi(s) - 1 = e^{-ism} \big( \mathbb{E} e^{isX} - 1 - ism \big) + \big( e^{-ism}(1 + ism) - 1 \big)$。最后一个括号的模最多为 $C s^2$，且 $n s^2 = t^2 n^{1 - 2/\alpha} \to 0$。对于第一项，$\mathbb{E} e^{isX} - 1 - ism = \int_1^\infty (e^{isx} - 1 - isx) \alpha x^{-\alpha - 1} \, dx$，代入 $x = n^{1/\alpha} y$ 得到 $n(\mathbb{E} e^{isX} - 1 - ism) = \int_{n^{-1/\alpha}}^\infty (e^{ity} - 1 - ity) \alpha y^{-\alpha - 1} \, dy$。它趋近于在 $(0, \infty)$ 上的积分，该积分收敛：在 $0$ 附近，被积函数至多为 $\alpha t^2 y^{1 - \alpha}/2$，在 $\infty$ 附近至多为 $\alpha (2 + \lvert t \rvert y) y^{-\alpha - 1}$，且满足 $1 < \alpha < 2$。此外，$e^{-ism} \to 1$。
2. $\Gamma(-\frac32) = \frac{4}{3}\sqrt{\pi}$，所以 $\alpha \Gamma(-\alpha) = 2\sqrt{\pi}$。借助 $\cos(3\pi/4) = -\sqrt{2}/2$ 和 $\sin(3\pi/4) = \sqrt{2}/2$，该积分是 $2\sqrt{\pi} \cdot \frac{\sqrt{2}}{2} \lvert t \rvert^{3/2} (-1 - i \operatorname{sgn} t) = -\sqrt{2\pi} \lvert t \rvert^{3/2} (1 + i \operatorname{sgn} t)$。
3. 设$z = \psi(s) - 1$和$L$为$nz$的极限。则$\operatorname{Re} z \le 0$，因此$\lvert e^z \rvert \le 1$，且对于很小的$\lvert z \rvert$有$\lvert e^z - 1 - z \rvert \le \lvert z \rvert^2$。由@lem:chf-power-gap，$\lvert \psi(s)^n - e^{nz} \rvert \le n \lvert z \rvert^2 = (n \lvert z \rvert)^2 / n \to 0$，且$e^{nz} \to e^L$。极限$e^L$在$0$处连续，所以由@thm:chf-levy-continuity得到依分布收敛。$L$的实部是$\alpha \Gamma(-\alpha) \cos(\pi\alpha/2) \lvert t \rvert^\alpha = -\Gamma(1 - \alpha) \cos(\pi\alpha/2) \lvert t \rvert^\alpha = -c_\alpha \lvert t \rvert^\alpha$，因为$\Gamma(1 - \alpha) = -\alpha \Gamma(-\alpha)$。对于$\alpha = 3/2$，这等于$-\sqrt{2\pi} \lvert t \rvert^{3/2}$，如同第2部分所述。
:::

::: solution exr:lind-cauchy-limit
1. 在$[\delta, T]$上使用分部积分得到$\int_\delta^T \frac{1 - \cos u}{u^2} \, du = \Big[ -\frac{1 - \cos u}{u} \Big]_\delta^T + \int_\delta^T \frac{\sin u}{u} \, du$。括号内的表达式当$\delta \to 0$和$T \to \infty$趋于无穷时趋近于$0$，而最后一个积分由@lem:chf-sine-integral可知趋于$\pi/2$。
2. 由@thm:lind-stable可知，$S_n / n$趋近于特征函数为$e^{-\pi \lvert t \rvert / 2}$的分布。由@prop:chf-table及@prop:chf-basic的第4部分可知，这是$\frac{\pi}{2} C$的分布，其中$C$服从标准柯西分布。$C$的四分位数为$\pm 1$，因为$\mathbb{P}(C \le 1) = \frac12 + \frac{1}{\pi} \arctan 1 = \frac34$。所以极限分布的四分位数为$\pm \pi/2 = \pm 1.5708$。
3. 极限值是 $e^{-\pi/2} = 0.2079$。模拟的 $0.2058$ 与之相差 $0.002$，小于模拟的误差。
:::

::: solution exr:lind-lindeberg-1922
兰兰通过一个光滑函数将和的分布函数与正态分布进行比较，如@cor:lind-replacement-clt所示，并逐个将各项替换为正态变量。他对每次替换的估计是该项大小的三阶量，如@thm:lind-replacement的证明所示。需要三阶导数，因为被替换的项与正态项具有相同的前两个矩。泰勒展开必须展开到三阶，才能使余项相对于该项的方差变得很小，而截断于$\varepsilon$会使三阶矩变为$\varepsilon$倍的方差。
:::

::: solution exr:lind-feller-1936
费勒要求每一项在行内依概率一致地小，并要求正态极限成立，他证明了此时林德伯格条件成立。@thm:lind-lindeberg-feller的证明用特征函数完成了同样的推导。正态极限给出$\sum_k \mathbb{E}[1 - \cos tX_{n,k}] \to t^2/2$。在$X_{n,k}$取绝对值不超过$\varepsilon$时，$1 - \cos y \le y^2/2$，而绝对值大于$\varepsilon$的取值总和贡献至多$2/\varepsilon^2$，由切比雪夫不等式得到。这推出$\limsup_n L_n(\varepsilon) \le 4/(t^2 \varepsilon^2)$。取较大的$t$即可完成证明。这里用实部，是因为$1 - \cos$至少为$0$，所以不能有抵消来掩盖大的项。
:::

::: solution exr:lind-cycle-distance
1. @ex:lind-cycles-clt的程序给出$n = 10, 10^2, 10^3, 10^4$时$d_n = 0.18195$、$0.13141$、$0.10574$和$0.08946$。
2. $d_n \sqrt{n}$依次为$0.575$、$1.314$、$3.344$和$8.946$，并且无界增长。$d_n s_n$依次为$0.2137$、$0.2477$、$0.2556$和$0.2553$，并保持在$0.26$附近。所以$d_n$像$1/s_n$一样下降，这类似于$1/\sqrt{\log n}$。这个速率由和的离散程度$s_n$决定，而不是由项数$n$决定。
3. $d_n / \rho_n$依次为$0.3254$、$0.3007$、$0.2873$和$0.2773$，远低于$3$。对于不同的分布，定理需要更大的常数，但此比值接近二项分布的取值$0.31$。
:::

::: solution exr:lind-lean
二阶矩是$1$，因为在每一点上$X_0^2 = 1$。

```lean
open MeasureTheory ProbabilityTheory Filter
open scoped Real Topology

example {Ω Ω' : Type*} {mΩ : MeasurableSpace Ω} {mΩ' : MeasurableSpace Ω'}
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    {X : ℕ → Ω → ℝ} {Y : Ω' → ℝ} (hY : HasLaw Y (gaussianReal 0 1) P')
    (hsign : ∀ i ω, X i ω = 1 ∨ X i ω = -1) (h0 : P[X 0] = 0)
    (hindep : iIndepFun X P) (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun (n : ℕ) ω ↦ (√n)⁻¹ * ∑ k ∈ Finset.range n, X k ω) atTop Y
      (fun _ ↦ P) P' := by
  have h1 : P[X 0 ^ 2] = 1 := by
    have h : X 0 ^ 2 = fun _ ↦ (1 : ℝ) := by
      funext ω
      rcases hsign 0 ω with h | h <;> simp [h]
    rw [h]
    simp
  exact tendstoInDistribution_inv_sqrt_mul_sum hY h0 h1 hindep hident
```
:::
