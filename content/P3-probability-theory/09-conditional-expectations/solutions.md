---
title: 答案与解法
---

## 自我检测

::: answer chk:cexp-partition
1. 在奇数结果上，$\frac13(1 + 9 + 25) = \frac{35}{3}$；在偶数结果上，$\frac13(4 + 16 + 36) = \frac{56}{3}$。
2. $\omega$ 在 $[j 2^{-k}, (j + 1) 2^{-k})$ 上的平均值是中点 $(j + \frac12) 2^{-k}$。
3. $Z$ 取值 $0, 1, 2$，$\mathbb{E}[X \mid Z]$ 在这些点上的值分别为 $0$、$\frac12$ 和 $1$。所以 $\mathbb{E}[X \mid Z] = Z/2$。
:::

::: answer chk:cexp-projection
1. 向量$\mathbf{1}_A/\sqrt{\mathbb{P}(A)}$和$\mathbf{1}_{A^c}/\sqrt{\mathbb{P}(A^c)}$是正交归一的，并且张成$L^2(\mathcal{G})$。投影为$\frac{\mathbb{E}[X \mathbf{1}_A]}{\mathbb{P}(A)} \mathbf{1}_A + \frac{\mathbb{E}[X \mathbf{1}_{A^c}]}{\mathbb{P}(A^c)} \mathbf{1}_{A^c}$，如@prop:cexp-partition所示。
2. 取 $Z = 0$: $\mathbb{E}[X^2] = \mathbb{E}[(X - Y)^2] + \mathbb{E}[Y^2] \ge \mathbb{E}[Y^2]$。
3. $N = \{Y_1 < 0\} \cup \bigcup_n \{Y_n > Y_{n+1}\}$，且每个集合都属于 $\mathcal{G}$，因为 $Y_n$ 是 $\mathcal{G}$-可测的。
:::

::: answer chk:cexp-properties
1. 由线性性、@prop:cexp-independent 和 @thm:cexp-properties 的第 4 部分，得 $\mathbb{E}[X + Z \mid Z] = \mathbb{E}[X] + Z$。由 @prop:indep-mean-product 可知乘积 $XZ$ 可积，第 4 部分又给出 $\mathbb{E}[XZ \mid Z] = Z \, \mathbb{E}[X]$。
2. Jensen 不等式给出 $\mathbb{E}[X \mid \mathcal{G}]^2 \le \mathbb{E}[X^2 \mid \mathcal{G}]$。
3. $\mathbb{E}[X]$ 和 $X$（@exr:cexp-extremes）。
:::

::: answer chk:cexp-probability
1. $0$在$\{1, 2\}$上，并且$\frac34$在$\{3, 4, 5, 6\}$上。
2. 由 @thm:cexp-properties 的第 3 部分，取 $X = \mathbf{1}_A$。
3. $\mathbb{P}(A)$，由@prop:cexp-independent得出。
:::

::: answer chk:cexp-conditional-independence
1. $\mathbb{P}(A \cap B \mid \mathcal{F}) = \mathbf{1}_{A \cap B} = \mathbf{1}_A \mathbf{1}_B$.
2. $\mathbb{P}(S_3 = 3) = \frac14$ 由 @prop:cexp-random-bias 的第一部分得出，$\mathbb{P}(X_4 = 1 \mid S_3 = 3) = \frac45$ 由第三部分得出。
3. $\frac{n + 1}{n + 2} \to 1$.
:::

::: answer chk:cexp-regular
1. $\kappa(y, dx) = \frac1y \mathbf{1}_{(0, y)}(x) \, dx$，且 $\mathbb{E}[X] = \int_0^1 \frac{y}{2} \, dy = \frac14$。
2. $\mathbb{P}(X \in B, Y \in A) = \mathbb{P}_X(B) \mathbb{P}_Y(A) = \int_A \mathbb{P}_X(B) \, \mathbb{P}_Y(dy)$，这正是 @eq:cexp-regular。
3. $e^{-Y}$.
:::

::: answer chk:cexp-gaussian
1. $a = 1$，所以 $\mathbb{E}[X \mid Y] = Y$，且 $v = 4 - 1 = 3$。
2. $g_k \to 1$，$m_k \to Y_k$，且 $p_k \to 0$：在极限中，精确测量的结果就是答案。
3. $p_k = p_k^- r/(p_k^- + r) \le r$.
:::

## 习题

::: solution exr:cexp-die
1. $\mathbb{E}[X \mid \mathcal{G}]$ 在 $\{1, 2\}$ 上是 $1.5$，在 $\{3, 4, 5, 6\}$ 上是 $4.5$。$\mathbb{E}[X^2 \mid \mathcal{G}]$ 为 $\frac{1 + 4}{2} = 2.5$ 和 $\frac{9 + 16 + 25 + 36}{4} = 21.5$。
2. $\frac13 \cdot 1.5 + \frac23 \cdot 4.5 = 0.5 + 3 = 3.5$.
3. $2.5 - 2.25 = 0.25$ 和 $21.5 - 20.25 = 1.25$。
:::

::: solution exr:cexp-extremes
1. 唯一的 $\{\emptyset, \Omega\}$ 可测变量是常数；由 @eq:cexp-defining 取 $G = \Omega$，可知该常数只能是 $\mathbb{E}[X]$。$\{\emptyset, \Omega\}$ 中唯一的零测集是 $\emptyset$，所以这个版本处处唯一。
2. $X$是$\mathcal{F}$-可测且可积的，并满足@eq:cexp-defining。
3. 常数 $\mathbb{E}[X]$ 是 $\mathcal{G}$-可测的。对 $G \in \mathcal{G}$，当 $\mathbb{P}(G) = 0$ 时，@eq:cexp-defining 两边都是 $0$；当 $\mathbb{P}(G) = 1$ 时，两边都是 $\mathbb{E}[X]$。所以 $\mathbb{E}[X \mid \mathcal{G}] = \mathbb{E}[X]$。
:::

::: solution exr:cexp-tower-partitions
设 $C$ 是 $\mathcal{Q}$ 的一个单元，即 $\mathcal{P}$ 中位于它里面的那些单元 $B_i$ 的并。在 $C$ 上，
$$ \mathbb{E}\big[\mathbb{E}[X \mid \sigma(\mathcal{P})] \bigm| \sigma(\mathcal{Q})\big] = \frac{1}{\mathbb{P}(C)} \sum_{B_i \subseteq C} \frac{\mathbb{E}[X \mathbf{1}_{B_i}]}{\mathbb{P}(B_i)} \, \mathbb{P}(B_i) = \frac{\mathbb{E}[X \mathbf{1}_C]}{\mathbb{P}(C)} , $$
它在 $C$ 上等于 $\mathbb{E}[X \mid \sigma(\mathcal{Q})]$。按质量加权的“平均值的平均”仍是平均值。
:::

::: solution exr:cexp-triangle
1. 密度在三角形上等于 $2$。给定 $Y = y$ 时，$X$ 在 $(y, 1)$ 上均匀分布；给定 $X = x$ 时，$Y$ 在 $(0, x)$ 上均匀分布。所以 $\mathbb{E}[X \mid Y] = \frac{1 + Y}{2}$ 且 $\mathbb{E}[Y \mid X] = \frac{X}{2}$。
2. $\mathbb{E}[X] = \int_0^1 2x \cdot x \, dx = \frac23$ 且 $\mathbb{E}[Y] = \int_0^1 2y(1 - y) \, dy = \frac13$。于是 $\mathbb{E}\big[\frac{1 + Y}{2}\big] = \frac23$ 且 $\mathbb{E}\big[\frac X2\big] = \frac13$。
3. 对 $0 < y < 1$，取 $\kappa(y, dx) = \frac{1}{1 - y} \mathbf{1}_{(y, 1)}(x) \, dx$；对其余的 $y$，取固定的转移律。
:::

::: solution exr:cexp-total-variance
1. 设 $Y = \mathbb{E}[X \mid \mathcal{G}] \in L^2$。展开 $(X - Y)^2$，并用 @thm:cexp-properties 的第4部分：$\mathbb{E}[XY \mid \mathcal{G}] = Y^2$ 和 $\mathbb{E}[Y^2 \mid \mathcal{G}] = Y^2$。因此 $\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - 2Y^2 + Y^2$。
2. 由@thm:cexp-properties的第1部分和第3部分，有$\mathbb{E}[\operatorname{Var}(X \mid \mathcal{G})] = \mathbb{E}[X^2] - \mathbb{E}[Y^2]$和$\operatorname{Var} Y = \mathbb{E}[Y^2] - \mathbb{E}[X]^2$。相加。
3. $\operatorname{Var} X = \frac{35}{12} = 2.9167$。$\mathbb{E}[\operatorname{Var}(X \mid \mathcal{G})] = \frac13 \cdot 0.25 + \frac23 \cdot 1.25 = 0.9167$，以及$\operatorname{Var}(\mathbb{E}[X \mid \mathcal{G}]) = \frac13 (1.5 - 3.5)^2 + \frac23 (4.5 - 3.5)^2 = 2$。
:::

::: solution exr:cexp-exchangeable
1. 由@prop:cexp-random-bias的第1部分，两者都是$\frac{1! \, 1!}{3!} = \frac16$。
2. 由第1部分，一个序列的概率只取决于其中1的个数，置换不会改变这一点。
3. $\operatorname{Cov}(X_1, X_2) = \frac13 - \frac14 = \frac{1}{12}$。由第2部分，所有配对都具有这个协方差，所以 $\operatorname{Var}(S_n) = \frac n4 + \frac{n(n - 1)}{12} = \frac{n(n + 2)}{12}$。这是 $\{0, \ldots, n\}$ 上均匀分布的方差，正如 @prop:cexp-random-bias 的第1部分所说。它像 $n^2/12$ 一样增长，而不像 $n/4$ 那样增长。
:::

::: solution exr:cexp-symmetric-sum
1. 设 $S = X + X'$。$(X, X')$ 和 $(X', X)$ 具有相同的分布，因此对每个博雷尔集 $B$，都有 $\mathbb{E}[X \mathbf{1}\{S \in B\}] = \mathbb{E}[X' \mathbf{1}\{S \in B\}]$。所以 $\mathbb{E}[X \mid S]$ 的一个版本对 $X'$ 也满足 @eq:cexp-defining。
2. 由第1部分及线性性质，$2 \, \mathbb{E}[X \mid S] = \mathbb{E}[X + X' \mid S] = S$。
3. 对所有配对做同样的论证，得到每个 $i$ 都有 $\mathbb{E}[X_i \mid S_n] = \mathbb{E}[X_1 \mid S_n]$，其和为 $S_n$。所以 $\mathbb{E}[X_1 \mid S_n] = S_n/n$。
:::

::: solution exr:cexp-ci-examples
1. 事件 $\{X + Z = 1\}$ 的概率是 $\frac12$。在它上面，$\mathbb{P}(X = 1 \mid X + Z) = \mathbb{P}(Z = 1 \mid X + Z) = \frac12$ 成立，但 $\mathbb{P}(X = 1, Z = 1 \mid X + Z) = 0 \ne \frac14$ 成立。
2. 给定 $U$，@eq:cexp-bias-model 给出两个条件分布的乘积 $U^{x_1 + x_2}(1 - U)^{2 - x_1 - x_2}$。@prop:cexp-random-bias 的第2部分表明它们不独立。
3. 第1部分给出相互独立但不条件独立的变量，第2部分给出相反的情况。
:::

::: solution exr:cexp-poisson-mixture
1. $\kappa(y, \{k\}) = e^{-y} y^k/k!$。由 @thm:cexp-disintegration，
$$ \mathbb{P}(N = k) = \int_0^\infty e^{-y} \frac{y^k}{k!} \, e^{-y} \, dy = \frac{1}{k!} \int_0^\infty y^k e^{-2y} \, dy = \frac{1}{2^{k + 1}} , $$
取值于 $\{0, 1, 2, \ldots\}$ 的几何分布。
2. $\mathbb{E}[N \mid Y] = Y$，所以 $\mathbb{E}[N] = 1$。由 @exr:cexp-total-variance，得 $\operatorname{Var} N = \mathbb{E}[Y] + \operatorname{Var} Y = 2$。
3. $\mathbb{P}(Y \in A, N = k) = \int_A e^{-2y} y^k/k! \, dy$。除以 $2^{-k - 1}$：给定 $N = k$，$Y$ 的密度为 $2^{k + 1} y^k e^{-2y}/k!$，即形状参数为 $k + 1$、速率为 $2$ 的伽马分布。
:::

::: solution exr:cexp-self-adjoint
1. $Z - PZ$ 与 $L^2(\mathcal{G})$ 正交，而后者包含 $PX$。所以 $\mathbb{E}[Z \, PX] = \mathbb{E}[PZ \, PX]$。把 $X$ 和 $Z$ 的角色互换。
2. 线性是 @thm:cexp-properties 的第1部分。$PX$ 是 $\mathcal{G}$-可测的，所以 $P(PX) = PX$。由 @prop:cexp-best-predictor 取 $Z = 0$，得到这个界。
3. $RX$ 是 $\mathcal{H}$-可测的，所以它也是 $\mathcal{G}$-可测的，且 $P R X = R X$。由塔性质得 $R P X = R X$。在 $L^2$ 中，$L^2(\mathcal{H}) \subseteq L^2(\mathcal{G})$。先投影到较小子空间，等于先投影到较大子空间，再投影到较小子空间。
:::

::: solution exr:cexp-gaussian-vector
1. 设 $A = \Sigma_{XY} \Sigma_{YY}^{-1}$ 和 $W = X - \mu_X - A(Y - \mu_Y)$。由 @prop:lind-gaussian-linear，向量 $(W, Y)$ 是高斯向量，$W$ 与 $Y$ 的协方差为 $\Sigma_{XY} - A \Sigma_{YY} = 0$。由 @prop:lind-uncorrelated-independent，$W$ 与 $Y$ 独立。其协方差矩阵为
$$ \Sigma_{XX} - A \Sigma_{YX} - \Sigma_{XY} A^{\mathsf T} + A \Sigma_{YY} A^{\mathsf T} = \Sigma_{XX} - \Sigma_{XY} \Sigma_{YY}^{-1} \Sigma_{YX} . $$
2. 逐坐标进行，如同 @prop:cexp-gaussian 中那样，得 $\mathbb{E}[X \mid Y] = \mu_X + A(Y - \mu_Y)$。分布 $N\big(\mu_X + A(y - \mu_Y), \Sigma_{XX} - \Sigma_{XY} \Sigma_{YY}^{-1} \Sigma_{YX}\big)$ 是正则条件分布，同样用到 Tonelli 定理。
:::

::: solution exr:cexp-kalman-steady
1. $f(p) = r - \frac{r^2}{p + q + r}$，所以 $f'(p) = \frac{r^2}{(p + q + r)^2}$，位于 $(0, 1)$中，因为 $p \ge 0$，由于 $q > 0$。
2. $f$ 把 $[0, \infty)$ 映入 $[0, r)$，且 $\lvert f(p) - f(p') \rvert \le \frac{r^2}{(q + r)^2} \lvert p - p' \rvert$，是一个压缩映射。所以 $p_k$ 收敛到不动点。$f(p) = p$ 即 $p(p + q + r) = (p + q) r$，也就是 $p^2 + qp - qr = 0$，只有一个正根。由于 $f$ 递增，$p_1 \ge p_0$ 推出 $p_2 \ge p_1$，依此类推；而 $p_1 \le p_0$ 推出一个非增序列。
3. $p_\infty = \frac{-1 + \sqrt{17}}{2} = 1.5616$。收益趋于$\frac{p_\infty + q}{p_\infty + q + r} = \frac{p_\infty}{r} = 0.3904$。
:::

::: solution exr:cexp-markov-ci
1. 在每个正概率的单元 $\{X_0 = i_0, \ldots, X_n = i\}$ 上，@eq:markov-property 给出 $\mathbb{P}(X_{n+1} = j \mid \mathcal{F}_n) = P(i, j)$。对级数用条件控制收敛，乘以 $f(j)$ 并对 $j$ 求和。
2. 由塔性质和 @thm:cexp-properties 的第4部分，
$$ \mathbb{P}(X_{n+1} = j, X_{n+2} = l \mid \mathcal{F}_n) = \mathbb{E}\big[\mathbf{1}\{X_{n+1} = j\} \, \mathbb{P}(X_{n+2} = l \mid \mathcal{F}_{n+1}) \bigm| \mathcal{F}_n\big] = P(X_n, j) P(j, l) . $$
3. 第2部分右边是 $\sigma(X_n)$-可测的，所以由塔性质，它也是给定 $X_n$ 的条件概率。$\sigma(X_{n+1}, X_{n+2})$ 中的每个事件都是 $\{X_{n+1} = j, X_{n+2} = l\}$ 的可数不交并，由条件单调收敛可把它们相加。因为 $\sigma(\sigma(X_n), \mathcal{F}_{n-1}) = \mathcal{F}_n$，@prop:cexp-ci-forms 给出结论。
:::

::: solution exr:cexp-borel-limits
1. $f_Y(y) = y + \frac12$，并且在 $[0, 1]$ 上 $\kappa(y, dx) = \frac{x + y}{y + 1/2} \, dx$。它对 $y$ 连续。
2. 由 @prop:cexp-borel-kolmogorov 的第2部分，极限为 $\kappa(\frac12, [0, \frac12]) = \int_0^{1/2} (x + \frac12) \, dx = \frac18 + \frac14 = \frac38$。
3. 几乎必然 $X > 0$，且 $Y = \frac12$ 时恰有 $Z = 0$。事件 $\{\lvert Z \rvert < \varepsilon\}$ 即 $\{\lvert Y - \frac12 \rvert < \varepsilon X\}$，在 $X$ 大时较宽。由于 $x + y$ 对 $y$ 是线性的，对 $\varepsilon \le \frac12$，
$$ \mathbb{P}\big(X \le \tfrac12, \lvert Z \rvert < \varepsilon\big) = \int_0^{1/2} 2\varepsilon x \big(x + \tfrac12\big) \, dx = 2\varepsilon \cdot \frac{5}{48} , $$
同样地，$\mathbb{P}(\lvert Z \rvert < \varepsilon) = 2\varepsilon \cdot \frac{7}{12}$。所以极限是 $\frac{5}{28} = 0.1786$，而不是 $\frac38$。两个变量 $Y$ 和 $Z$ 有相同的零概率事件，但它们通过不同的事件趋近它，如同 @rem:ce-borel-kolmogorov 中球面上的情形。
:::

::: solution exr:cexp-kolmogorov1933
1. 柯尔莫哥洛夫在结果空间上固定一个函数 $u$，并把 $\mathbf{P}_u(B)$ 定义为 $u$ 取值的函数。它对取值集合 $A$ 满足 $\mathbb{P}(B \cap \{u \in A\}) = \int_A \mathbf{P}_u(B) \, \mathbb{P}^{(u)}(du)$，其中 $\mathbb{P}^{(u)}$ 是 $u$ 的分布。在我们的记号中，在 $u = Y(\omega)$ 处的 $\mathbf{P}_u(B)$ 是 $\mathbb{P}(B \mid Y)$ 的一个版本，公式是集合 $B$ 上的 @eq:cexp-regular。存在性来自 Nikodym 定理 [@nikodym1930]。
2. 柯尔莫哥洛夫在一个依赖于所涉事件的零测集之外证明 $\mathbf{P}_u$ 满足这些公理。这是 @ex:cexp-bad-versions 之前的陈述。例子表明，所有序列的零测集合起来可能覆盖整个空间，所以 $\mathbf{P}_u$ 对任何 $u$ 都不必是概率。
3. 柯尔莫哥洛夫解释了博雷尔的悖论。落在某个大圆上是一个概率为零的事件。给定它的条件概率本身没有意义，只有作为函数 $u$ 的一族 $\mathbf{P}_u$ 的一部分才有意义。这是 @prop:cexp-borel-kolmogorov 的第1部分。第2部分加上沿缩小事件的极限，当核连续时，它选出一个值。
:::

::: solution exr:cexp-doob1953
1. Doob 用定义性质 @eq:cexp-defining 定义相对于 Borel 域的条件期望，并用 Radon–Nikodym 定理证明其存在。这就是 N6，@def:radn-conditional。
2. 广义条件期望是常数与条件变量的闭线性包的正交投影。它通常比@thm:cexp-l2-projection更差，后者在$L^2(\mathcal{G})$的整个空间上进行投影。对于高斯向量，@prop:cexp-gaussian的第一部分表明$\mathbb{E}[X \mid Y]$关于$Y$是仿射的，因此位于线性包内，两个投影一致。
3. Doob 通过条件分布函数的有理值证明存在性，如 @thm:cexp-regular-exists 中那样。单调极限补上其他值，例外零测集是可数并。Doob 还把结果推广到与实轴上某个 Borel 集双射的空间，且该双射可测、逆也可测。
:::

::: solution exr:cexp-binned
1. 运行结果：

| 盘子$Y$ | 数量 | $Y$ 的平均值 | $X$ 的平均值 | $0.8 \times$$Y$ 的平均值 |
| --- | --- | --- | --- | --- |
| $[-2.5, -2)$ | $1708$ | $-2.2145$ | $-1.7659$ | $-1.7716$ |
| $[-2, -1.5)$ | $4341$ | $-1.7143$ | $-1.3891$ | $-1.3715$ |
| $[-1.5, -1)$ | $9086$ | $-1.2248$ | $-0.9813$ | $-0.9799$ |
| $[-1, -0.5)$ | $14998$ | $-0.7341$ | $-0.5920$ | $-0.5873$ |
| $[-0.5, 0)$ | $19276$ | $-0.2456$ | $-0.1968$ | $-0.1965$ |
| $[0, 0.5)$ | $19247$ | $0.2470$ | $0.1943$ | $0.1976$ |
| $[0.5, 1)$ | $14842$ | $0.7351$ | $0.5883$ | $0.5881$ |
| $[1, 1.5)$ | $9025$ | $1.2226$ | $0.9680$ | $0.9781$ |
| $[1.5, 2)$ | $4493$ | $1.7139$ | $1.3764$ | $1.3711$ |
| $[2, 2.5)$ | $1668$ | $2.2049$ | $1.7775$ | $1.7639$ |

后两列的差异在约两个标准误 $0.6/\sqrt{\text{count}}$ 以内。

2. 由@prop:cexp-gaussian可知，$X = \rho Y + W$与$W$独立于$Y$和$\operatorname{Var} W = 1 - \rho^2$。给定$Y \in J$，$W$的分布不变，且$\operatorname{Var}(X \mid Y \in J) = \rho^2 \operatorname{Var}(Y \mid Y \in J) + 1 - \rho^2$成立。在宽度为$0.5$的区间内，若$Y$的密度几乎平坦，则$\operatorname{Var}(Y \mid Y \in J)$接近$0.5^2/12 = 0.0208$，因此样本方差接近$0.36 + 0.64 \cdot 0.0208 = 0.373$。
3. 现在 $\operatorname{Var}(X \mid Y \in J)$ 约为 $0.75$，所以有 $n_J$ 对的桶的标准误约为 $\sqrt{0.75/n_J}$，我们需要 $n_J \ge 30\,000$。在 $[-1, 1]$ 内质量最小的桶是 $[-1, -0.9)$ 和 $[0.9, 1)$，质量为 $\Phi(1) - \Phi(0.9) = 0.0254$。所以大约需要 $30\,000/0.0254 \approx 1.2 \times 10^6$ 对。
:::

::: solution exr:cexp-lean-independent
$X$ 的 σ-代数包含在 `mΩ` 中，因为 $X$ 可测，而 $X$ 对其自身的 σ-代数是强可测的。该定理要求测度在 `𝒢` 上 σ-有限，这对概率测度成立。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} {𝒢 : MeasurableSpace Ω} [mΩ : MeasurableSpace Ω] {μ : Measure Ω}
    [IsProbabilityMeasure μ] {X : Ω → ℝ} (hX : Measurable X) (h𝒢 : 𝒢 ≤ mΩ)
    (hind : Indep (MeasurableSpace.comap X inferInstance) 𝒢 μ) :
    μ[X | 𝒢] =ᵐ[μ] fun _ => μ[X] := by
  have : SigmaFinite (μ.trim h𝒢) := by infer_instance
  exact condExp_indep_eq hX.comap_le h𝒢 (comap_measurable X).stronglyMeasurable hind
```
:::
