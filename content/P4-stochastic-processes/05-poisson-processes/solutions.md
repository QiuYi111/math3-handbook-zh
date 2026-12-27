---
title: 答案与解法
---

## 自测

::: answer chk:ppp-opening
1. 设 $U_i = \mathbf{1}\{X_i \in A\}$ 和 $V_i = \mathbf{1}\{X_i \in B\}$。对于 $i \ne j$，$U_i$ 和 $V_j$ 是独立的。对于 $i = j$，$U_i V_i = 0$，因此 $\operatorname{Cov}(U_i, V_i) = -pq$。和的协方差是 $-npq$。
2. 平均值是 $m = 1.2694$。概率是 $1 - e^{-m}(1 + m) = 1 - 0.2810 \cdot 2.2694 = 0.362$。
3. 一平方千米包含四个小方块，因此平均值是 $4 \cdot 0.9323 = 3.73$。
:::

::: answer chk:ppp-point-processes
1. $L_N(t \mathbf{1}_A) = \mathbb{E}[e^{-t N(A)}]$。当 $t \to \infty$ 时，$e^{-tN(A)}$ 趋于 $\mathbf{1}\{N(A) = 0\}$，且不超过 $1$。由控制收敛定理可得结论。
2. 这些点是独立的，所以 $L_N(f) = \prod_{i=1}^{n} \mathbb{E}[e^{-f(X_i)}] = \big(\int e^{-f} \, d\mu\big)^n$。
3. 对博雷尔集 $A$，有 $\Lambda(A) = \sum_n \mathbb{P}(U + n \in A) = \sum_n \int_n^{n+1} \mathbf{1}_A(x) \, dx$，$A$ 为勒贝格测度。这两个计数都等于 $\mathbf{1}\{U < \frac12\}$，所以它们相等，但不独立。
:::

::: answer chk:ppp-poisson
1. 两个集合不相交：正方形从$x = 2$开始。均值分别为$2\pi$和$2$，所以概率是$e^{-2\pi} \cdot 2 e^{-2} = 0.00051$。
2. 由@prop:ppp-conditional可知，这三个点在正方形上是相互独立且均匀分布的，因此概率为$(\frac12)^3 = \frac18$。
3. 所有点都位于$0$，点的个数服从分布$\operatorname{Poisson}(3)$。第3部分不成立，因为$\Lambda(\{0\}) = 3 > 0$。当至少有两个点时，这些点会重合。
:::

::: answer chk:ppp-mapping
1. 半径为$r$的球的质量为$\frac43 \pi \lambda r^3$，所以密度为$4 \pi \lambda r^2$。
2. 保留的点强度为$e^{-x} \, dx$，总质量为$1$。因此，点的个数服从分布$\operatorname{Poisson}(1)$。
3. 是的。像测度给每个整数赋予质量$\lambda$，并且是 σ-有限的，因此@thm:ppp-mapping适用。它有原子，点也不互不相同：一个整数上有$\operatorname{Poisson}(\lambda)$个点。
:::

::: answer chk:ppp-campbell
1. $(X_i, Y_i)$ 构成一个强度为 $\lambda \, dx \otimes \nu$ 的泊松点过程。当这些积分绝对收敛时，$f(x, y) = y h(t - x)$ 的均值为 $\lambda \int y \, \nu(dy) \int h$，方差为 $\lambda \int y^2 \, \nu(dy) \int h^2$。
2. 对$a > 0$和$x \ge 1$，有$x^{-a} \le 1$，所以$\min(x^{-a}, 1) = x^{-a}$，而$\int_1^\infty x^{-a} \, dx$只在$a > 1$时有限。当$a > 1$时，该和几乎必然有限，均值为$1/(a - 1)$。当$a \le 1$时，由第3部分可知，它几乎必然为无穷。
3. 不是。这个和有$n$个独立项，所以方差是$n \big(\int f^2 \, d\mu - (\int f \, d\mu)^2\big)$。若$\Lambda = n\mu$，第2部分会给出$n \int f^2 \, d\mu$。
:::

::: answer chk:ppp-nonhomogeneous
1. $m(t) = 3t^2$，因此 $m(\frac12) = \frac34$，概率为$e^{-3/4} = 0.472$。在已知有一位顾客的条件下，到达时间在$[0, 1]$上的密度为$\lambda(t)/m(1) = 2t$。
2. 设$Y_1 < Y_2 < \cdots$为独立的$\operatorname{Exp}(1)$间隙之和。取$T_i = \sqrt{Y_i / 3}$，即$m(T_i) = Y_i$的解，只要$T_i \le 1$。
3. 对第一次灾难$x_1$之前的$c$，有$n_1 = 0$，而@eq:ppp-profile的第一项为$0$。要数到变化前的第一次灾难，$c$必须至少为$x_1$，而$x_1 - a = 0.20$年并不算小，因为第一次灾难发生在1851年3月中旬$1851$。
:::

::: answer chk:ppp-levy
1. @prop:ppp-compound第2部分中函数的乘积是
$$ \exp\big(t(\lambda_1 \varphi_1(u) + \lambda_2 \varphi_2(u) - \lambda_1 - \lambda_2)\big) = \exp\big(t \lambda (\varphi(u) - 1)\big) , $$
其中$\lambda = \lambda_1 + \lambda_2$，$\varphi = (\lambda_1 \varphi_1 + \lambda_2 \varphi_2)/\lambda$。所以速率是$\lambda$，跳跃分布是混合分布$(\lambda_1 \rho_1 + \lambda_2 \rho_2)/\lambda$。
2. $\mathbb{E}[e^{iuX_t}] = e^{3iut} e^{-4u^2 t/2}$，因此三元组是 $(3, 4, 0)$。
3. 它是$1$。对于$c < \lambda\mu$，$S_n/n \to \mu - c/\lambda > 0$几乎必然成立，因此$S_n \to \infty$且通过$u$。对于$c = \lambda\mu$和指数型索赔，可与保费率$c' > c$比较：具有$c'$的盈余更大，因此具有$c$的破产概率至少为$\frac{\lambda\mu}{c'} e^{-R'u}$，在$R' = \frac1\mu - \frac{\lambda}{c'}$下成立。当$c' \downarrow c$时，它趋于$1$。
:::

::: answer chk:ppp-link-p2
1. 没有参数需要估计，因此有$6 - 1 = 5$。
2. $\chi^2(29)$的平均值是$29$，小于或等于$5$的取值概率远低于$0.001$。每年的计数会过于规则，不符合独立点的特征。通常的检验方法，对较大值拒绝，却无法发现这一点。
3. 每年的均值相同，不同年份的计数仍是独立的泊松变量。因此，各年计数的分布与恒定速率情形相同。
:::

::: solution exr:ppp-clarke-three
一个正方形有$3$次击中，概率为$p = e^{-0.9323} \, 0.9323^3 / 6 = 0.05316$。期望值是$576p = 30.62$。数值为$\operatorname{Bin}(576, p)$，因此标准差是$\sqrt{576 \, p(1 - p)} = 5.38$。观测值比均值高$4.38/5.38 = 0.81$个标准差。
:::

::: solution exr:ppp-quake-month
一个月的平均值为$15.2/12 = 1.267$，因此概率是$e^{-1.267} = 0.282$。对$90$天，平均值为$15.2 \cdot 90/365.25 = 3.745$，概率为$e^{-3.745} = 0.0236$。间隔服从指数分布，平均为$365.25/15.2 = 24.0$天。
:::

::: solution exr:ppp-sum
和从$0$开始，其路径递增且右连续。对$t_0 < t_1 < \cdots < t_k$，两个过程的$2k$增量相互独立，所以对应项之和也相互独立。由@lem:ppp-poisson-sum，$(s, t]$上的和服从分布$\operatorname{Poisson}((\lambda + \lambda')(t - s))$。这就是速率为$\lambda + \lambda'$的定义。对$0 \le k \le n$，
$$ \mathbb{P}(N_1 = k \mid N_1 + N'_1 = n) = \frac{e^{-\lambda} \lambda^k / k! \cdot e^{-\lambda'} \lambda'^{\,n-k} / (n - k)!}{e^{-\lambda - \lambda'} (\lambda + \lambda')^n / n!} = \binom{n}{k} \Big(\frac{\lambda}{\lambda + \lambda'}\Big)^k \Big(\frac{\lambda'}{\lambda + \lambda'}\Big)^{n-k} . $$
所以分布是 $\operatorname{Bin}(n, \lambda/(\lambda + \lambda'))$。
:::

::: solution exr:ppp-conditional
1. 给定$\kappa$，每个点独立地以概率$p$给出因子$1 - x$，以概率$q$给出因子$1 - y$。一个因子的期望值为$1 - px - qy$。因此，乘积的条件期望值为$(1 - px - qy)^\kappa$。
2. 由$y = 0$及$x = 0$，第一部分得$\mathbb{E}[(1-x)^{N(A)}] = H(px)$和$\mathbb{E}[(1-y)^{N(A^c)}] = H(qy)$。由独立性得$H(px + qy) = H(px) H(qy)$对$x, y \in [0, 1]$。代入$u = px$和$v = qy$。

   $H$ 在 $[0, 1)$ 上递减且为正，在 $[0, 1]$ 上连续，且 $H(0) = 1$，因为 $\kappa$ 有限。令 $s = \min(p, q)$。对 $u, v \in [0, s]$，有 $H(u + v) = H(u)H(v)$。所以对 $jx \le s$，有 $H(jx) = H(x)^j$；对有理数 $r \in [0, 1]$，有 $H(rs) = H(s)^r$，先对 $r = 1/n$，再对 $r = j/n$。由连续性，在 $[0, s]$ 上有 $H(u) = e^{-cu}$，且 $c = -\ln H(s)/s \ge 0$。含 $v \le s$ 的等式可逐步延拓：若在 $[0, w]$ 上有 $H(u) = e^{-cu}$，在 $x \le 1$ 时满足 $x \in [w, w + s]$，则写 $x = u + v$，其中 $u \le p$，$v \le q$ 且 $u, v \le w$。只要 $x \le \min(p, w) + \min(q, w)$，这就可以做到。在 $w = s$ 处，右边为 $2s$。若 $s < w$，则当 $w \le \max(p, q)$ 时右边为 $w + s$，之后为 $1$。因此在 $[0, 1]$ 上有 $H(x) = e^{-cx}$。

   因此，对 $z \in [0, 1]$ 有 $\mathbb{E}[z^\kappa] = H(1 - z) = e^{-c(1 - z)} = \sum_k e^{-c} \frac{c^k}{k!} z^k$。幂级数的系数唯一，所以 $\kappa \sim \operatorname{Poisson}(c)$。
:::

::: solution exr:ppp-thinning
先设 $0 < m = \Lambda(S) < \infty$，$\mu = \Lambda/m$。过程有 $\kappa \sim \operatorname{Poisson}(m)$ 个点 $X_i$，它们独立，服从分布 $\mu$，且与 $\kappa$ 独立。给定这些点后，硬币相互独立，且 $\mathbb{P}(\varepsilon_i = 1 \mid X_i) = p(X_i)$。所以配对 $(X_i, \varepsilon_i)$ 相互独立，不依赖于 $\kappa$，并且
$$ \mathbb{P}(X_i \in A, \varepsilon_i = 1) = \int_A p \, d\mu = \frac{\Lambda_1(A)}{m} , \qquad \mathbb{P}(X_i \in A, \varepsilon_i = 0) = \frac{\Lambda_0(A)}{m} . $$
由 @thm:ppp-existence 的第1步，在 $S \times \{0, 1\}$ 上服从同一个律 $\hat\mu$ 的 $\operatorname{Poisson}(m)$ 个独立点构成强度为 $m \hat\mu$ 的泊松点过程。这里 $m\hat\mu$ 在 $S \times \{1\}$ 上是 $\Lambda_1$，在 $S \times \{0\}$ 上是 $\Lambda_0$。保留的点是它在 $S \times \{1\}$ 中的点，其余的则是 $S \times \{0\}$ 中的点。由 @prop:ppp-restriction 的第1部分，这两个过程相互独立且都是泊松过程，强度分别为 $\Lambda_1$ 和 $\Lambda_0$。

对于一个σ-有限的$\Lambda$，该过程可以表示为若干个质量有限的$B_1, B_2, \ldots$上的独立过程之和。第一部分为各部分提供了独立的过程对。所有这些过程共同构成独立性。@prop:ppp-restriction的第二部分用于保留点和其他点，给出了强度$\sum_j \Lambda_1(\cdot \cap B_j) = \Lambda_1$和$\Lambda_0$。两个求和使用了互不重叠的独立过程组，因此它们是相互独立的。
:::

::: solution exr:ppp-polar
1. 映射$x \mapsto (\lvert x \rvert, \text{angle of } x)$按极坐标将去掉原点的勒贝格测度映为$(0, \infty) \times [0, 2\pi)$上的$r \, dr \, d\theta$。由@thm:ppp-mapping可知，配对$(R_i, \Theta_i)$构成一个泊松点过程，其强度为
$$ \lambda r \, dr \, d\theta = (2\pi\lambda r \, dr) \otimes \frac{d\theta}{2\pi} . $$
由@thm:ppp-marking可知，这也是一个距离泊松过程的强度，该过程的强度为$2\pi\lambda r \, dr$，并带有独立的均匀标记。由@thm:ppp-existence的第2部分可知，这两个过程具有相同的分布。
2. $\lambda\pi R_k^2$是速率为$1$（@ex:ppp-distances）的泊松过程的到达时间。因此加上独立的$\operatorname{Exp}(1)$间隔，得到$Y_1 < Y_2 < \cdots$。令$R_k = \sqrt{Y_k/(\lambda\pi)}$，为每个点赋一个独立的均匀角度，当$R_k$超过圆盘半径时停止。
3. $\mathbb{P}(R > r) = e^{-ar^3}$，其中$a = \frac43\pi\lambda$。平均数为
$$ \int_0^\infty e^{-ar^3} \, dr = \frac{1}{3} a^{-1/3} \int_0^\infty s^{-2/3} e^{-s} \, ds = \frac13 \Gamma\big(\tfrac13\big) a^{-1/3} = \Gamma\big(\tfrac43\big) \Big(\frac{3}{4\pi\lambda}\Big)^{1/3} \approx 0.554 \, \lambda^{-1/3} . $$
:::

::: solution exr:ppp-time-change
函数$m$连续且递增，且$m(0) = 0$。对$0 < y < m(\infty)$，集合$\{t : m(t) \ge y\}$是非空闭集，因此其最小值$g(y)$存在。此外，$g(y) \le t$当且仅当$y \le m(t)$。

设$Y_1 < Y_2 < \cdots$是$(M_t)$的到达时间。由@ex:ppp-line和@prop:ppp-restriction可知，$(0, m(\infty))$中的点构成一个泊松点过程，其强度为勒贝格测度。该测度在$g$下的像给出$[0, t]$的质量，对$\{y < m(\infty) : y \le m(t)\}$而言这个质量是$m(t)$。集合$[0, t]$构成一个π-系统且具有有限质量，因此由@prop:salg-sigma-finite-uniqueness可知其像是$\lambda(s) \, ds$。由@thm:ppp-mapping可知，点$g(Y_i)$构成一个强度为$\lambda(s) \, ds$的泊松点过程。

满足$Y_i < m(\infty)$和$g(Y_i) \le t$的$i$的个数，等于满足$Y_i \le m(t)$和$Y_i < m(\infty)$的$i$的个数。存在某个$Y_i$等于$m(\infty)$这一事件的概率为$0$。在该事件之外，这个数等于$M_{m(t)}$，且对所有$t$同时成立。

第一个点满足$\mathbb{P}(T_1 > t) = \mathbb{P}(N_t = 0) = e^{-m(t)}$。若$m(\infty) < \infty$，则没有点，其概率为$e^{-m(\infty)}$。在$\lambda$连续的地方，$T_1$的密度为$\lambda(t) e^{-m(t)}$。
:::

::: solution exr:ppp-compound-sum
1. 配对$(T_i, \xi_i)$构成强度为$\lambda \, dx \otimes \rho$的泊松点过程，且$X_s = \sum_i f_s(T_i, \xi_i)$，其中$f_s(x, y) = y \mathbf{1}\{x \le s\}$。这些函数可积且平方可积。@thm:ppp-campbell的第2部分给出
$$ \operatorname{Cov}(X_s, X_t) = \int_0^\infty \int y^2 \, \mathbf{1}\{x \le s\} \mathbf{1}\{x \le t\} \, \rho(dy) \, \lambda \, dx = \lambda \min(s, t) \, \mathbb{E}[\xi_1^2] . $$
2. 设$\mu$和$v$分别为$\xi_1$的均值和方差。给定$N_t = n$时，该和的均值为$n\mu$，方差为$nv$。因此$\mathbb{E}[X_t] = \mu \, \mathbb{E}[N_t] = \lambda t \mu$，且
$$ \operatorname{Var}(X_t) = \mathbb{E}[N_t v] + \operatorname{Var}(N_t \mu) = \lambda t v + \lambda t \mu^2 = \lambda t \, \mathbb{E}[\xi_1^2] . $$
3. 取$\lambda = 1$个月和$\mathbb{E}[\xi_1^2] = 2$时，总共$12$个月的总和均值为$12$，方差为$24$，标准差为$4.90$。相关系数为$6 \cdot 2 / \sqrt{12 \cdot 24} = \sqrt{1/2} = 0.707$。
:::

::: solution exr:ppp-largest
配对$(T_i, \xi_i)$构成强度为$\lambda \, dx \otimes \rho$的泊松点过程。当没有点对落在$[0, t] \times (y, \infty)$中时，最大索赔不超过$y$。该集合的质量为$\lambda t(1 - F(y))$，一个$\operatorname{Poisson}(a)$型随机变量以概率$e^{-a}$取值为$0$。（没有索赔时，最大索赔记为$0$。）

对$\lambda = 1$、$t = 12$和$1 - F(y) = e^{-y}$，中位数由$12 e^{-y} = \ln 2$解出。因此$y = \ln(12/\ln 2) = 2.85$。大于$5$的索赔在一年内出现的概率为$1 - \exp(-12e^{-5}) = 0.078$。
:::

::: solution exr:ppp-gamma
1. 由@eq:ppp-campbell-chf，当$\psi(u) = \int_0^\infty (e^{iuy} - 1) y^{-1} e^{-y} \, dy$时$\varphi_t(u) = e^{t\psi(u)}$。在$u$中被积函数的导数为$i e^{iuy} e^{-y}$，其绝对值为$e^{-y}$，且可积。因此可以在积分号下求导，且
$$ \psi'(u) = \int_0^\infty i e^{-(1 - iu)y} \, dy = \frac{i}{1 - iu} . $$
因此$\varphi_t' = t\psi'\varphi_t = \frac{it}{1 - iu} \varphi_t$，且$\varphi_t(0) = 1$。
2. 设$\chi(u) = \frac{1}{\Gamma(t)} \int_0^\infty e^{iux} x^{t-1} e^{-x} \, dx$。同样可以在积分号下求导。分部积分得到
$$ \chi'(u) = \frac{i}{\Gamma(t)} \int_0^\infty x^t e^{-(1 - iu)x} \, dx = \frac{i}{\Gamma(t)} \cdot \frac{t}{1 - iu} \int_0^\infty x^{t-1} e^{-(1 - iu)x} \, dx = \frac{it}{1 - iu} \chi(u) , $$
因为$x^t e^{-(1 - iu)x}$在$0$处为$0$，并在$\infty$处趋于$0$。另外$\chi(0) = 1$。函数$\varphi_t = e^{t\psi}$没有零点，且
$$ \Big(\frac{\chi}{\varphi_t}\Big)' = \frac{\chi'\varphi_t - \chi\varphi_t'}{\varphi_t^2} = 0 . $$
所以$\chi = \varphi_t$，且由@thm:chf-uniqueness可知$X_t \sim \operatorname{Gamma}(t, 1)$。当$t = 1$时，这就是$\operatorname{Exp}(1)$。
:::

::: solution exr:ppp-coal-year
统计每年$y$之前的灾害数，并用@eq:ppp-profile（取$a = 1851$和$b = 1963$）计算$\ell(y)$。常数速率的对数似然含有相同的项$-n$，所以增益为$\ell(y) - 191 \ln(191/112) + 191$。最佳年份是$1892$，其前有$127$次灾害，从此之后有$64$次灾害。两段的速率分别为每年$127/41 = 3.098$次和$64/71 = 0.901$次，增益为$34.99$。允许变更时间自由的拟合略好一些，变更在$1890$年3月，增益为$36.56$。变更时间自由时可以取在连续密集灾害的末尾。

从$1887$年到$1894$年，每一年的增益与最佳值之差都在$2$以内。所以数据只能把变更时间确定在几年之内。这与@ex:ppp-coal中$2.0$年的标准差一致。
:::

::: solution exr:ppp-existence
设$B_1, B_2, \ldots$为互不相交的博雷尔集，并集为$\mathbb{R}$，质量为$m_j = \Lambda(B_j) < \infty$。去掉满足$m_j = 0$的集合，并令$M_0 = 0$和$M_j = m_1 + \cdots + m_j$。区间$[M_{j-1}, M_j)$把$[0, \Lambda(\mathbb{R}))$分成若干段。设$F_j$为概率$\mu_j = \Lambda(\cdot \cap B_j)/m_j$的分布函数，其在$(0, 1)$上的分位数函数为$F_j^{-1}$。令
$$ g(x) = F_j^{-1}\Big(\frac{x - M_{j-1}}{m_j}\Big) , \qquad M_{j-1} < x < M_j , $$
且在点$M_{j-1}$处$g = 0$。该函数可测。若$x$在$(M_{j-1}, M_j)$上是均匀的，则由分位数变换可知，$(x - M_{j-1})/m_j$在$(0, 1)$上是均匀的，且$g(x)$服从分布$\mu_j$。所以$(M_{j-1}, M_j)$上勒贝格测度的像是测度$m_j \mu_j = \Lambda(\cdot \cap B_j)$。点$M_{j-1}$的勒贝格测度为$0$。对$j$求和：$g$把$[0, \Lambda(\mathbb{R}))$上的勒贝格测度映为$\Lambda$。

设$N$为$[0, \infty)$上速率为$1$的齐次泊松过程，这是 P3 用指数间隔构造的（@ex:ppp-line）。由@prop:ppp-restriction可知，它在$[0, \Lambda(\mathbb{R}))$上的限制是泊松过程。由于$\Lambda$是σ-有限的，@thm:ppp-mapping说明点$g(T_i)$构成$\mathbb{R}$上强度为$\Lambda$的泊松点过程。
:::

::: solution exr:ppp-lines
1. $\ell(p, \theta)$到原点的距离为$\lvert p \rvert$。当$\lvert p \rvert \le r$时，直线与闭圆盘相交。这组点对的质量为$\lambda \cdot 2r \cdot \pi$，所以这个数服从分布$\operatorname{Poisson}(2\pi\lambda r)$。
2. 设$e_\theta = (\cos\theta, \sin\theta)$。平移$w \in \mathbb{R}^2$把$\{x \cdot e_\theta = p\}$映到$\{x \cdot e_\theta = p + w \cdot e_\theta\}$。因此在线对上，它对应映射$(p, \theta) \mapsto (p + w \cdot e_\theta, \theta)$。固定$\theta$时，它平移$p$，而平移保持勒贝格测度。由托内利定理，该映射保持$\lambda \, dp \, d\theta$。所以由@thm:ppp-mapping可知，新的直线构成强度相同的泊松点过程，且由@thm:ppp-existence的第2部分可知，它们具有相同的分布。
3. 由第2部分，设线段的端点为$0$和$L e_\alpha$。当$p$介于$0$与$L \cos(\theta - \alpha)$之间时，直线$\ell(p, \theta)$与线段相交。这些点对的质量为
$$ \lambda \int_0^\pi L \, \lvert \cos(\theta - \alpha) \rvert \, d\theta = 2 \lambda L , $$
因为$\lvert \cos \rvert$的周期为$\pi$，且一个周期上的积分为$2$。所以这个数是$\operatorname{Poisson}(2\lambda L)$。
:::

::: solution exr:ppp-size-bias
1. 两边关于$g$都是线性的，并保持递增极限。矩形$A \times \{n\}$满足$\emptyset$，构成一个π-系统，所以由单调类论证，只需取$g(x, k) = \mathbf{1}_A(x) \mathbf{1}\{k = n\}$。把$A$分成$A \setminus B$和$A \cap B$。

   设$A \cap B = \emptyset$。则$N(A)$和$N(B)$相互独立，因此$\mathbb{E}[N(A) \mathbf{1}\{N(B) = n\}] = \Lambda(A) \, \mathbb{P}(N(B) = n)$。这正是右边，因为在$A$上$\mathbf{1}_B(x) = 0$。

   设$A \subseteq B$。当$\Lambda(B) = 0$时，两边都为$0$。否则，给定$N(B) = n$时，由@prop:ppp-conditional可知$N(A)$的均值为$n \Lambda(A)/\Lambda(B)$。当$n \ge 1$时，左边为
$$ n \, \frac{\Lambda(A)}{\Lambda(B)} \, e^{-\Lambda(B)} \frac{\Lambda(B)^n}{n!} = \Lambda(A) \, e^{-\Lambda(B)} \frac{\Lambda(B)^{n-1}}{(n-1)!} = \Lambda(A) \, \mathbb{P}(N(B) + 1 = n) , $$
   这正是右边。当$n = 0$时，两边都为$0$。
2. 取$S = B$和$g(x, n) = n$。第1部分给出$\mathbb{E}[N(B)^2] = \Lambda(B)(\Lambda(B) + 1)$。再取$\Lambda(B) = \lambda$，比值$\mathbb{E}[N(B)^2]/\mathbb{E}[N(B)]$为$1 + \lambda = 1.932$。该点本身给它所在的方格增加了$1$。

   表中$1$到$4$这些类别共有$211 + 186 + 105 + 28 = 530$次击中，所以最后一个方格为$537 - 530 = 7$。按击中次数计的平均值为$(211 + 4 \cdot 93 + 9 \cdot 35 + 16 \cdot 7 + 49)/537 = 1059/537 = 1.972$，接近$1.932$。按方格计的平均值为$0.932$。
:::

::: solution exr:ppp-lundberg
1. 在$r \ge 0$区间上，$h(r) = \lambda(\mathbb{E}[e^{r\xi_1}] - 1) - cr$处有限。由于$\xi_1 > 0$，$r \mapsto e^{r\xi_1}$是严格凸函数，$h$也是严格凸函数。我们有$h(0) = 0$。商式$(e^{r\xi_1} - 1)/r$随着$r \downarrow 0$趋于$\xi_1$递减，因此由控制收敛定理得$h(r)/r \to \lambda\mu - c < 0$，且$h < 0$在$0$附近成立。一个满足$h(0) = 0$的严格凸函数至多还有一个零点。
2. 如同@prop:ppp-ruin所示，设$S_n = \sum_{i \le n} (\xi_i - cG_i)$。则
$$ \mathbb{E}\big[e^{R(\xi_1 - cG_1)}\big] = \mathbb{E}[e^{R\xi_1}] \, \frac{\lambda}{\lambda + cR} = 1 , $$
由关于$R$的方程可知。因此$e^{RS_n}$是均值为$1$的鞅。令$\tau$为首次使得$S_n > u$的$n$。由@prop:mart-stopped可知，
$$ 1 = \mathbb{E}[e^{RS_{\tau \wedge n}}] \ge \mathbb{E}[e^{RS_\tau} \mathbf{1}\{\tau \le n\}] \ge e^{Ru} \, \mathbb{P}(\tau \le n) . $$
设$n \to \infty$：$\mathbb{P}(\tau < \infty) \le e^{-Ru}$。
3. 方程为$e^R - 1 = 1.25R$，解为$R = 0.4308$。对于$u = 5$，其上界为$e^{-2.154} = 0.116$。对于均值相同的指数型索赔，破产概率为$0.294$。因此，在均值相同时，索赔金额有变化的情形风险更高。
:::

::: solution exr:ppp-kingman
1. 第一步需要具有给定分布的独立随机变量。概率空间的乘积在任意可测空间上都能构造可数多个这样的变量，因此无需引入拓扑结构。其计算只用到计数。第二步使用了@lem:ppp-poisson-sum和可数求和，同样成立。对于第三步，“分布”必须指计数的联合分布，然后利用@prop:ppp-law中从步骤2到步骤1的结论就够了。第四步涉及球和可分性，但不成立。
2. 来自不同区域$B_j$的两个点不同。在同一区域中，这些点相互独立，服从分布$\mu$，且$\mu(\{x\}) = 0$。对角线$D$属于乘积σ-代数，因此由Tonelli定理，对于$i \ne k$，
$$ \mathbb{P}(X_i = X_k) = (\mu \otimes \mu)(D) = \int \mu(\{x\}) \, \mu(dx) = 0 . $$
这样的点对有可数多个，因此这些点几乎必然互不相同。
3. 设$D \in \mathcal{S} \otimes \mathcal{S}$。由生成元生成的σ-代数中的集合，属于由可数多个生成元所生成的σ-代数。因此$D$属于由矩形$A_i \times A_k$生成的σ-代数，其中可数多个集合$A_1, A_2, \ldots \in \mathcal{S}$。对每个$i$，集合$A_i$和$A_i^c$中有一个是可数的。这些可数集的并是可数的，因此存在两个点$x \ne y$不在其中。于是对每个$i$，点$x$和$y$或者都在$A_i$中，或者都在$A_i^c$中。满足$(x, x) \in C \iff (x, y) \in C$的集合$C$构成一个σ-代数，它包含所有这些矩形。因此它包含$D$。但$(x, x) \in D$且$(x, y) \notin D$，矛盾。
:::

::: solution exr:ppp-horse-kicks
1. 总的死亡人数为$65 + 44 + 9 + 4 = 122$，因此均值为$0.61$。对$k = 0, \ldots, 3$，期望人数$200 \, e^{-0.61} \, 0.61^k/k!$分别为$108.67$、$66.29$、$20.22$和$4.11$，对$4$及以上为$0.71$。它们与数据接近，但均值是用同一组数据拟合的。
2. 设$J$为随机样本，设$Z$为计数，给定$J$时其分布为$\operatorname{Poisson}(r_J)$。则$\mathbb{E}[Z^2 \mid J] = r_J + r_J^2$。所以
$$ \operatorname{Var}(Z) = \mathbb{E}[r_J] + \mathbb{E}[r_J^2] - \mathbb{E}[r_J]^2 = \mathbb{E}[Z] + \operatorname{Var}(r_J) . $$
3. 平方和为$65 + 88 + 27 + 16 = 196$，因此样本方差为$(196 - 200 \cdot 0.61^2)/199 = 0.611$。$\operatorname{Var}(r_J)$的估计值为$0.611 - 0.61 = 0.001$。这并不能说明各速率相等。对于$n$个独立的$\operatorname{Poisson}(m)$计数，样本方差与样本均值之差的标准误约为$m\sqrt{2/n}$，此处为$0.061$。因此，数据不能排除各速率的方差为$0.12$，对应每年标准差为$0.35$，超过均值速率的一半。
4. 由@prop:ppp-restriction或@lem:ppp-poisson-sum可知，若各年份相互独立，则第$j$组的$20$年总和服从$\operatorname{Poisson}(20 r_j)$分布。这些总和保留了各组之间的差异，而合并的表格会把这些差异混在一起。若所有速率相等，则由@prop:ppp-conditional可知，在给定总计的条件下，各组的总额服从概率相等的多项分布。因此，这些数值离散较大说明各速率不相等。一个总和的均值约为$12$，因此其相对误差约为$1/\sqrt{12} \approx 0.29$，小于单一年份的相对误差。
:::

::: solution exr:ppp-lean-sum
对于独立变量，其和的分布是两个分布的卷积，即`ProbabilityTheory.IndepFun.map_add_eq_map_conv_map₀`。然后重写这两个分布，并应用卷积的结果。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} [IsProbabilityMeasure P]
    {X Y : Ω → ℕ} (a b : NNReal) (hX : Measurable X) (hY : Measurable Y)
    (hXY : IndepFun X Y P) (ha : P.map X = poissonMeasure a)
    (hb : P.map Y = poissonMeasure b) :
    P.map (X + Y) = poissonMeasure (a + b) := by
  rw [hXY.map_add_eq_map_conv_map₀ hX.aemeasurable hY.aemeasurable, ha, hb,
    poissonMeasure_conv_poissonMeasure]
```

Mathlib 也包含带有`HasLaw`的命题，即`ProbabilityTheory.IndepFun.hasLaw_add_poissonMeasure`。
:::
