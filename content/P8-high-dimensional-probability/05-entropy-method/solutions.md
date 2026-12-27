---
title: 答案与解法
---

## 自我检测

::: answer chk:lsi-opening
1. 乘积是随机符号，所以$\operatorname{Var} f(X) = 1$。固定其中一个因子后，乘积仍是随机符号，所以和是$1 + 1 = 2$。
2. 可能存在多个最长链，且点$i$不一定在它们之中。
:::

::: answer chk:lsi-poincare
1. $\operatorname{Var} g^2 = \mathbb{E}g^4 - 1 = 2$，以及$\mathbb{E}(2g)^2 = 4$。
2. 范数是$1$-Lipschitz 的，所以在任意维数下都有$\operatorname{Var} \lvert g \rvert \le 1$。由于$\mathbb{E}\lvert g \rvert^2 = n$，由此得到$\sqrt{n - 1} \le \mathbb{E}\lvert g \rvert \le \sqrt n$。
:::

::: answer chk:lsi-entropy
1. 用$F(\lambda) = \mathbb{E}e^{\lambda g_1} = e^{\lambda^2/2}$可得$\mathbb{E}[\lambda g_1 e^{\lambda g_1}] = \lambda F'(\lambda) = \lambda^2 F(\lambda)$。因此熵为$\frac{\lambda^2}2 e^{\lambda^2/2}$。
2. 对$T = \log(Y / \mathbb{E}Y)$，此处它是有界的。
:::

::: answer chk:lsi-relative
1. 设$\nu$为位于$0$处的点质量，$\mu$为均匀硬币。则$D(\nu \Vert \mu) = \log 2$，且$\mu$关于$\nu$没有密度。
2. 对于$f = c$，两边都等于$c$。$c - D(\nu \Vert \mu)$的上确界在$\nu = \mu$处取到。
:::

::: answer chk:lsi-gross
1. $\mathbf{1}_A$的均值为$k 2^{-n}$，且$\operatorname{Ent}(\mathbf{1}_A) = k2^{-n} \log(2^n/k)$。设$e$为这些边的条数。每条边在两端各计一次，因此@eq:lsi-cube的右边是$\frac12 \cdot 2e \cdot 2^{-n}$。所以$e \ge k \log(2^n/k)$。
2. 依分布收敛只对有界连续函数给出均值的极限。此外，常数$C'$需要导数有界。
:::

::: answer chk:lsi-herbst
1. 对所有$n$，该上界都是$e^{-t^2/2}$。当$t > \sqrt{2 \log 100} = 3.03$时，它小于$0.01$。
2. 若$F(\lambda) = \infty$，假设的右边为$\infty$，此时假设不提供任何信息。还需要导数$F'$。
:::

::: answer chk:lsi-self-bounding
1. 设$f_i$为去掉$x_i$后的和。则$f - f_i = x_i \in [0, 1]$，而这些差之和为$f$。所以@eq:lsi-self-bounding-tails成立，其中$m = \sum \mathbb{E}X_i$。
2. 是的。设$f_i$为其余各数中的最大者，当$n = 1$时取$0$。至多有一个差$f - f_i$为正，且它至多为$f \le 1$。
:::

::: answer chk:lsi-transport
1. 唯一的耦合是位于$(x, y)$的点质量，所以$W_1 = d(x, y)$。
2. 对每个耦合$\pi$，柯西–施瓦茨不等式给出$\big( \int \lvert x - y \rvert \, d\pi \big)^2 \le \int \lvert x - y \rvert^2 d\pi$。取下确界。
:::

::: answer chk:lsi-computing
熵只依赖于$f^2$，而这两个函数的平方相同。
:::

## 练习题

::: solution exr:lsi-two-values
1. $\mathbb{E}[Y \log Y] = pa \log a$，且$\mathbb{E}Y = pa$，所以$\operatorname{Ent}(Y) = pa \log a - pa \log(pa) = pa \log \frac1p$。
2. 熵$m \log \frac1p$趋于$\infty$。$\sqrt Y$的方差为$pa - p^2a = m(1 - p) \le m$。所以平方的熵能“看到”大的稀有值，而方差看不到。
:::

::: solution exr:lsi-sum
独立变量的方差可加，所以$\operatorname{Var} f(X) = \sum \operatorname{Var} u_i(X_i)$。固定除$X_i$外的所有坐标后，其余各项都是常数，所以$\operatorname{Var}^{(i)} f(X) = \operatorname{Var} u_i(X_i)$。
:::

::: solution exr:lsi-normal-laws
$\nu$相对于$\mu$的密度对数是$(a - b)x - \frac12(a^2 - b^2)$。它在$N(a, 1)$上的期望值为$(a - b)a - \frac12(a^2 - b^2) = \frac12(a - b)^2$。配对$(g_1 + a, g_1 + b)$的耦合代价为$\lvert a - b \rvert$。没有更便宜的耦合，因为$\mathbb{E}\lvert X - Y \rvert \ge \lvert \mathbb{E}X - \mathbb{E}Y \rvert$。相同的两个论据得出$W_2(\nu, \mu)^2 = (a - b)^2 = 2D(\nu \Vert \mu)$，因此@eq:lsi-otto-villani中成立等号。
:::

::: solution exr:lsi-quadratic
由于$\operatorname{Var} g = 1$、$\operatorname{Var} g^2 = 2$和$\mathbb{E}g^3 = 0$，方差是$\alpha^2 + 2\beta^2$。右边是$\mathbb{E}(\alpha + 2\beta g)^2 = \alpha^2 + 4\beta^2$。它们仅在$\beta = 0$时相等。
:::

::: solution exr:lsi-two-points
1. 左边只依赖$\lvert a \rvert$和$\lvert b \rvert$，还依赖$\lvert \lvert a \rvert - \lvert b \rvert \rvert \le \lvert a - b \rvert$。两边关于$a$和$b$对称且连续，因此由$b > 0$可得$b = 0$。
2. 设$q = \frac12(a^2 + b^2)$。则$\operatorname{Ent} = \frac12(a^2 \log a^2 + b^2 \log b^2) - q \log q$，且$\frac{dq}{da} = a$。所以熵的导数为$a \log a^2 + a - a \log q - a = a \log u$，其中$u = a^2/q$。因此$h'(a) = a - b - a \log u$，且当$\frac{du}{da} = \frac{2a}q - \frac{a^3}{q^2} = \frac ua(2 - u)$时
$$ h''(a) = 1 - \log u - (2 - u) = u - 1 - \log u \ge 0 . $$
对于$a = b$我们有$u = 1$和$h = h' = 0$。所以$h$在$[b, \infty)$和$h \ge 0$上是凸的。
3. 当$a > b > 0$时，有$u > 1$和$h'' > 0$，所以$h(a) > 0$。当$a > b = 0$时，两边分别是$\frac12a^2 \log 2$和$\frac12a^2$。一般而言，等号需要$\lvert a \rvert = \lvert b \rvert$和$\lvert a - b \rvert = 0$。
:::

::: solution exr:lsi-poincare-from-log
梯度和方差在减去一个常数时不会改变，因此设 $\mathbb{E}f(Y) = 0$。对于小的 $x$，有 $(1 + x)^2 \log (1 + x)^2 = 2x + 3x^2 + O(\lvert x \rvert^3)$。当 $x = sf(Y)$ 和 $f$ 有界时，其期望值为 $3s^2 \, \mathbb{E}f(Y)^2 + O(s^3)$。$(1 + sf(Y))^2$ 的期望值为 $1 + s^2 \, \mathbb{E}f(Y)^2$，且 $y \log y = (y - 1) + O((y - 1)^2)$ 在 $y = 1$ 附近成立。所以
$$ \operatorname{Ent}\big( (1 + sf(Y))^2 \big) = 2s^2 \, \mathbb{E}f(Y)^2 + O(s^3) \le 2v s^2 \, \mathbb{E}\lvert \nabla f(Y) \rvert^2 . $$
除以$2s^2$，令$s \to 0$。
:::

::: solution exr:lsi-variational
设$\ell = \log \int e^f d\mu$和$T = f - \ell$。则$T$有界且$\int e^T d\mu = 1$。若$D(\nu \Vert \mu) = \infty$，该表达式为$-\infty$。否则$\nu$具有密度$h$，且@thm:lsi-entropy-dual给出$\int f \, d\nu - \ell = \int hT \, d\mu \le \operatorname{Ent}_\mu(h) = D(\nu \Vert \mu)$。对于$h = e^T$，有$D(\nu \Vert \mu) = \int T \, d\nu = \int f \, d\nu - \ell$，因此成立等式。
:::

::: solution exr:lsi-different-values
1. 设$N_i$为不含$X_i$的不同取值个数。则$N - N_i$为$1$，当取值$X_i$仅出现一次时；否则为$0$。因此$\sum (N - N_i)^2$是仅出现一次的取值个数。使用@eq:lsi-leave-out。
2. 某个值缺失的概率是$(1 - \frac1m)^n$，所以$\mathbb{E}N = m - m(1 - \frac1m)^n$。该界为$n(1 - \frac1m)^{n-1}$，因为每个$X_i$恰好取到其对应值的概率为$(1 - \frac1m)^{n-1}$。当$m = n = 100$时，这两个值是$63.4$和$37.0$。
:::

::: solution exr:lsi-covariance
1. 设$A = \Sigma^{1/2}$和$h(x) = f(Ax)$。则$\nabla h(x) = A^{\mathsf T} \nabla f(Ax)$和$\lvert \nabla h(x) \rvert^2 = \langle AA^{\mathsf T} \nabla f(Ax), \nabla f(Ax) \rangle$。用@thm:lsi-gauss表示$h$。
2. 函数$h$的Lipschitz常数为$L \lVert A \rVert$，且$\lVert A \rVert^2 = \lVert \Sigma \rVert$。由@thm:lsi-herbst可知，事件$f(Y) - \mathbb{E}f(Y) \ge t$的概率至多为$\exp\big( -\frac{t^2}{2L^2 \lVert \Sigma \rVert} \big)$。
:::

::: solution exr:lsi-lean-sign
符号法则的积分是两个值之和的一半。则该命题是对两个实数成立的恒等式。

```lean
open MeasureTheory

example (f : ℝ → ℝ) (hf : Measurable f) :
    ProbabilityTheory.variance f
        ((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = (f 1 - f (-1)) ^ 2 / 4 := by
  have h : ∀ (u : ℝ → ℝ) (a : ℝ), Integrable u ((1 / 2 : ENNReal) • Measure.dirac a) :=
    fun u a => (integrable_dirac (by simp)).smul_measure (by simp)
  have key : ∀ u : ℝ → ℝ, ∫ x, u x
        ∂((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = (u 1 + u (-1)) / 2 := by
    intro u
    rw [integral_add_measure (h u 1) (h u (-1)), integral_smul_measure,
      integral_smul_measure, integral_dirac, integral_dirac]
    simp
    ring
  rw [ProbabilityTheory.variance_eq_integral hf.aemeasurable, key, key]
  ring
```
:::

::: solution exr:lsi-best-constant
1. 对于该指标，商为$\frac14 \log 4 = 0.347$。对于$s$的三个值，其结果分别为$0.389$、$0.496$和$0.49996$。
2. 取$200{,}000$个随机函数，在一个顶点处取值为$1$，其余顶点处取独立的均匀值$[-1, 1]$。表现最好的函数，其商为$0.4998$。它的四个值分别是$1$、$0.968$、$0.942$和$0.911$。函数越接近常数，其值越大。
3. 由@thm:lsi-cube可知，商至多为$\frac12$。对于$1 + sf$，当$\mathbb{E}f = 0$时，方程@exr:lsi-poincare-from-log的解给出$\operatorname{Ent} = 2s^2 \operatorname{Var} f + O(s^3)$。对于$f = x_1 + x_2$，有$\operatorname{Var} f = 2$和$\Delta = 8s^2$，因此商趋于$\frac12$。上确界是$\frac12$。但它不是最大值，因为在@lem:lsi-two-points中，只有当取值相等时才成立等号。
:::

::: solution exr:lsi-subadditivity
1. 设$N_i$为$S_i$和$N = N_1 \cdots N_n$的元素个数。$p$在均匀分布下的密度为$Y = Np$，均值为$1$，且为$\operatorname{Ent}(Y) = \sum_x p(x) \log (Np(x)) = \log N - H(X)$。$Y$在坐标$i$上的均值是$X^{(-i)}$在其余因素上均匀分布下的密度。所以
$$ \mathbb{E} \operatorname{Ent}^{(i)}(Y) = \big( \log N - H(X) \big) - \big( \log \tfrac N{N_i} - H(X^{(-i)}) \big) = \log N_i - \big( H(X) - H(X^{(-i)}) \big) . $$
求和$i$。该定理给出$\log N - H(X) \le \log N - \sum_i (H(X) - H(X^{(-i)}))$。
2. 对于$n = 2$这是$2H(X) - H(X_2) - H(X_1) \le H(X)$。对于较大的$n$，将$(X_1, \ldots, X_{n-1})$视为一个坐标并使用归纳法。
:::

::: solution exr:lsi-transport-product
设$D(\nu \Vert \mu) < \infty$。仿照@thm:lsi-marton的证明，设$\nu_k$为在给定$x_1, \ldots, x_{k-1}$时，$\nu$下$x_k$的分布律，并设$D_k = D(\nu_k \Vert \mu_k)$。有限集上两个分布律的耦合构成紧集，所以存在代价最小的耦合。逐步构造$(X, Y)$：给定历史时，$(X_k, Y_k)$的分布是$\nu_k$与$\mu_k$之间代价最小的耦合的分布。于是$X$服从分布$\nu$，$Y$服从分布$\mu$，且$\mathbb{E}d_k(X_k, Y_k) \le \mathbb{E}\sqrt{2vD_k}$。由柯西-施瓦茨不等式
$$ \mathbb{E} \sum_{k=1}^n d_k(X_k, Y_k) \le \sum_{k=1}^n \big( 2v \, \mathbb{E}D_k \big)^{1/2} \le \Big( 2nv \sum_{k=1}^n \mathbb{E}D_k \Big)^{1/2} = \big( 2nv \, D(\nu \Vert \mu) \big)^{1/2} . $$
:::

::: solution exr:lsi-convex-potential
1. 当$s \ge 0$时，泰勒公式给出$V(y + s) \ge V(y) + \sqrt\kappa \, bs + \frac\kappa2 s^2$。取$r = \sqrt\kappa \, s$
$$ 1 - F(y) \le \frac{p(y)}{\sqrt\kappa} \int_0^\infty e^{-br - r^2/2} \, dr = \frac{p(y)}{\sqrt\kappa} \cdot \frac{1 - \Phi(b)}{\varphi(b)} . $$
同样地，$V(y - s) \ge V(y) - \sqrt\kappa \, bs + \frac\kappa2 s^2$给出了第二个界限。
2. 上述积分表明$\frac{1 - \Phi(b)}{\varphi(b)}$在$b$上递减，且由对称性可知$\Phi/\varphi$递增。令$y = T(x)$，则有$F(y) = \Phi(x)$和$T'(x) = \varphi(x)/p(y)$。若$b \ge x$，第一个界限给出$1 - \Phi(x) \le \frac{p(y)}{\sqrt\kappa} \cdot \frac{1 - \Phi(x)}{\varphi(x)}$，因此得$\varphi(x) \le p(y)/\sqrt\kappa$。若$b \le x$，第二个界限也给出相同结果。
3. 在直线上对$f \circ T$使用@thm:lsi-gauss。它在$g_1$处的导数的平方为$f'(T(g_1))^2 \, T'(g_1)^2 \le \frac1\kappa f'(T(g_1))^2$。
:::

::: solution exr:lsi-exponential-law
我们有$\int e^{ax} d\mu = \frac1{1 - a}$和$\int ax \, e^{ax} d\mu = \frac a{(1 - a)^2}$。所以$\operatorname{Ent}_\mu(f^2) = \frac{1}{1 - a} \big( \frac a{1 - a} + \log(1 - a) \big)$和$\int f'^2 d\mu = \frac{a^2}{4(1 - a)}$。当$a \to 1$时，商$\frac4{a^2} \big( \frac a{1 - a} + \log(1 - a) \big)$趋于$\infty$。
:::

::: solution exr:lsi-hypercontractive
1. 由于$\lvert P_s f \rvert \le P_s \lvert f \rvert$，可以取$f \ge 0$。取$f + \delta$并令$\delta \to 0$，表明$f > 0$是充分的。于是$P_sf > 0$。函数$P_sf$关于$f$是线性的，因此只需验证关于乘积$f(x) = \prod_{i \in I} x_i$的等式，这些乘积张成所有函数。对于这些乘积，$P_s f = e^{-s \lvert I \rvert} f$，右边为$-\lvert I \rvert P_s f$。
2. 设 $a > b$。则 $a^{q/2} - b^{q/2} = \frac q2 \int_b^a t^{q/2 - 1} dt$。由柯西-施瓦茨不等式可知其平方至多为 $\frac{q^2}4 (a - b) \int_b^a t^{q-2} dt$，即右边。
3. 设 $\psi = \mathbb{E}u^q$，是 $s$ 的函数。则 $\psi' = q' \, \mathbb{E}[u^q \log u] + q \, \mathbb{E}[u^{q-1} \frac{du}{ds}]$。由于 $\log \lVert u \rVert_q = \frac1q \log \psi$，其导数乘以 $q^2 \psi$ 等于 $q\psi' - q' \psi \log \psi$，这就是公式。符号的翻转 $i$ 不改变 $\varepsilon$ 的规律。因此，结合 $u = u(\varepsilon)$ 和 $u_i = u(\varepsilon^{(i)})$
$$ \mathbb{E}\Big[ u^{q-1} \frac{du}{ds} \Big] = -\frac14 \Theta , \qquad \Theta = \sum_{i=1}^n \mathbb{E}\big[ (u^{q-1} - u_i^{q-1})(u - u_i) \big] . $$
由@thm:lsi-cube对$u^{q/2}$及第2部分得$\operatorname{Ent}(u^q) \le \frac{q^2}{8(q - 1)} \Theta$。由于$q' = 2(q - 1)$，该和至多为$\frac{q^2}4 \Theta - \frac{q^2}4 \Theta = 0$。所以$\lVert P_sf \rVert_{q(s)}$不会增加，且在$s = 0$时其值为$\lVert f \rVert_p$。
:::

::: solution exr:lsi-gaussian-matrix
写出$r_{ij} = g_{ij}$，其中$i < j$且$r_{ii} = \sqrt2 \, g_{ii}$，$g$是标准高斯向量，共有$\frac12n(n + 1)$个坐标。对于两个向量$g$和$g'$，这些矩阵满足
$$ \sum_{i,j} (r_{ij} - r_{ij}')^2 = 2 \sum_{i < j} (g_{ij} - g_{ij}')^2 + 2 \sum_i (g_{ii} - g_{ii}')^2 = 2 \lvert g - g' \rvert^2 . $$
设$v$是$\lambda_1(R)$的单位特征向量，则$\lambda_1(R) - \lambda_1(R') \le v^{\mathsf T}(R - R')v$。由柯西-施瓦茨不等式，这至多是上式和式的平方根。所以$\lambda_1$是$g$的$\sqrt2$-Lipschitz函数。使用@thm:lsi-poincare和@thm:lsi-herbst。
:::

::: solution exr:lsi-superconcentration
1. 符号翻转使$S_1$变化$2m^{-1/2}$，最大值的变动不超过这个量。所以$\lvert D \rvert \le m^{-1/2}$。若$S_1 < \max_{k \ge 2} S_k - 2m^{-1/2}$，则翻转前后$S_1$都低于最大值，且$D = 0$。
2. 设 $p = \mathbb{P}(D \ne 0) > 0$。则 $\lVert D \rVert_2^2 \le p/m$。由柯西-施瓦茨不等式 $\lVert D \rVert_1 \le \sqrt p \, \lVert D \rVert_2$，所以对数至少为 $\frac12 \log \frac1p$。该项至多为 $\frac pm / (1 + \frac12 \log \frac1p)$，且随 $p$增大而增大。由对称性，对所有 $nm$的符号也成立。
3. 由中心极限定理，$(S_1, \ldots, S_n)$依分布收敛于$g$。$g_1 - \max_{k \ge 2} g_k$的分布无点质量，因此$p_m \to \mathbb{P}(g_1 \ge \max_{k \ge 2} g_k) = \frac1n$。此外，$M$依分布收敛于$\max_k g_k$，且$\mathbb{E}M^4 \le \sum_k \mathbb{E}S_k^4 \le 3n$。所以$\mathbb{E}M$和$\mathbb{E}M^2$也收敛（@prop:wconv-ui-means）。极限为$\operatorname{Var} \max_k g_k \le C / (1 + \frac12 \log n) \le \frac{2C}{\log n}$。
:::
