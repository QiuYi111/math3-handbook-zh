---
title: 球面处的光滑截断
---

## 平均算子

怎样由$\hat f$还原出$f$？我们可以在球$|\xi| < R$上对$e^{2\pi i x \cdot \xi} \hat f(\xi)$积分，再令$R \to \infty$。球面上的硬截断对应的核衰减很慢。更光滑的截断对应的核更好。

::: definition def:hrs-bochner-riesz (Bochner-Riesz 平均) {lean="none: Mathlib has no Bochner-Riesz means"}
设$a \ge 0$，$R > 0$。对$f \in \mathcal{S}(\mathbb{R}^n)$，阶为$a$的 **Bochner-Riesz 平均**为
$$ B_R^a f(x) = \int_{|\xi| < R} e^{2\pi i x \cdot \xi} \, \Big( 1 - \frac{|\xi|^2}{R^2} \Big)^a \, \hat f(\xi) \, d\xi . $$ {#eq:hrs-bochner-riesz}
:::

当$a = 0$时，这就是硬截断。设$|\xi| < 1$时$m_a(\xi) = (1 - |\xi|^2)^a$，$|\xi| \ge 1$时$m_a(\xi) = 0$。则$B_1^a f = f * K_a$，其中$K_a$是$m_a$的逆变换。伸缩变换$x \mapsto Rx$把$B_R^a$变成$B_1^a$。所以，界$\lVert B_1^a f \rVert_p \le C \lVert f \rVert_p$可推出对所有$B_R^a$都有同样的界，常数$C$也相同。

假设对某个$p < \infty$有这样的界。则对所有$f \in L^p$，在$L^p$中都有$B_R^a f \to f$。对于满足$\hat f \in C_c^\infty(\mathbb{R}^n)$的函数$f$，这成立，因为$(1 - \frac{|\xi|^2}{R^2})^a \hat f(\xi) \to \hat f(\xi)$在$\mathcal{S}(\mathbb{R}^n)$中。这些函数在$L^p$中稠密，其余由这个界得到。

::: lemma lem:hrs-kernel (核的大小估计) {lean="none: Mathlib has no Bochner-Riesz means"}
设$n \ge 2$，$a \ge 0$。则$|K_a(x)| \le C (1 + |x|)^{-(n+1)/2 - a}$。
:::

::: proof
函数$m_a$有界且具有紧支集，所以$K_a$有界。设$|x| \ge 1$。我们把$m_a$在球面附近分成薄层。设$\varphi \in C_c^\infty((\frac12, 2))$，其中$\sum_{k \ge 0} \varphi(2^k s) = 1$对$0 < s \le 1$成立，并设$\tilde\varphi(s) = s^a \varphi(s)$。那么
$$ m_a(\xi) = \sum_{k \ge 0} 2^{-ka} \, \varphi_k(\xi) , \qquad \varphi_k(\xi) = \tilde\varphi\big( 2^k (1 - |\xi|^2) \big) . $$ {#eq:hrs-shells}
含$k = 0$和$k = 1$的项都在$C_c^\infty$中，所以它们的逆变换衰减比任何幂次都快。对于$k \ge 2$，函数$\varphi_k$位于$\frac12 \le |\xi| \le 1$中厚度为$C 2^{-k}$的壳层里。在极坐标下，它的逆变换为$\int_{1/2}^1 \tilde\varphi(2^k(1 - r^2)) \, \hat\sigma(rx) \, r^{n-1} \, dr$。由@thm:hos-surface-decay，它不超过$C \, 2^{-k} |x|^{-(n-1)/2}$。函数$\Delta^N \varphi_k$也是径向的，位于同一壳层中，并且不超过$C_N 2^{2Nk}$。它的逆变换是$\varphi_k$的逆变换的$(-4\pi^2|x|^2)^N$倍。所以，记逆变换为$\check\varphi_k$，有
$$ |\check\varphi_k(x)| \le C_N \, 2^{-k} \, |x|^{-(n-1)/2} \, \min\Big( 1, \frac{2^{2Nk}}{|x|^{2N}} \Big) . $$ {#eq:hrs-shell-kernel}
取$2N > a + 1$，并对$k$求和$2^{-ka} |\check\varphi_k(x)|$。各项在$2^k = |x|$之前像等比数列一样增长，之后像等比数列一样衰减。所以这个和不超过$C |x|^{-(n-1)/2} |x|^{-(1 + a)}$。
:::

若$a > \frac{n-1}{2}$，则$K_a \in L^1$，且$B_1^a$在每个$L^p$上有界。当$a$更小时，指数$p$必须接近$2$。核说明了要多接近。在@exr:hrs-critical中我们证明：对某个$p < 2$有$\lVert B_1^a f \rVert_p \le C \lVert f \rVert_p$需要$K_a \in L^p$，而这正是条件$a > \frac np - \frac{n+1}{2}$。这个数
$$ a(p) = n \, \Big| \frac1p - \frac12 \Big| - \frac12 $$ {#eq:hrs-critical}
称为*临界指数*。

## 定理

::: theorem thm:hrs-bochner-riesz (Bochner-Riesz 平均与限制) {lean="none: Mathlib has no Bochner-Riesz means"}
设 $n \ge 2$，且设 $1 \le p \le \frac{2(n+1)}{n+3}$ 或 $\frac{2(n+1)}{n-1} \le p \le \infty$。若 $a > a(p)$，则存在常数 $C$，使得对所有 $f \in \mathcal{S}(\mathbb{R}^n)$ 和 $R > 0$，有 $\lVert B_R^a f \rVert_p \le C \lVert f \rVert_p$。
:::

思路是这样的。我们把核切成环。半径为$2^j$的环对应于球面附近厚度为$2^{-j}$的壳层。在$L^2$中，限制定理对壳层中的每个球面给出$\hat f$的界。这个环只把质量移动距离$2^{j+1}$，所以在一个边长为$2^j$的立方体上，Hölder 不等式把$L^2$转成$L^p$。

::: proof thm:hrs-bochner-riesz
我们可以取 $R = 1$。先取 $p \le \frac{2(n+1)}{n+3}$，并写出 $K = K_a$。

*环分解。* 设$\eta \in C_c^\infty(\{\frac12 < |x| < 2\})$和$\eta_0 \in C_c^\infty(\{|x| < 2\})$是径向函数，满足$\eta_0(x) + \sum_{j \ge 1} \eta(2^{-j}x) = 1$。设$\kappa_0 = \eta_0 K$和$\kappa_j(x) = \eta(2^{-j}x) K(x)$。函数$\kappa_0$有界且具有紧支集，所以由 Young 不等式，与$\kappa_0$的卷积在$L^p$上有界。对于$j \ge 1$，@lem:hrs-kernel给出
$$ \lVert \kappa_j \rVert_2^2 \le C \, 2^{jn} \, 2^{-j(n + 1 + 2a)} = C \, 2^{-j(1 + 2a)} . $$ {#eq:hrs-ring-mass}

*从$L^p$到$L^2$。* 我们断言：对具有有界支撑的$f \in L^p$，
$$ \lVert f * \kappa_j \rVert_2 \le C \, 2^{-j(1/2 + a)} \, \lVert f \rVert_p . $$ {#eq:hrs-ring-bound}
设$f \in \mathcal{S}(\mathbb{R}^n)$。函数$\hat\kappa_j$是径向的，我们在$|\xi| = r$上把它记为$\hat\kappa_j(r)$。由 Plancherel 定理和极坐标，
$$ \lVert f * \kappa_j \rVert_2^2 = \int_0^\infty |\hat\kappa_j(r)|^2 \Big( \int_{S^{n-1}} |\hat f(r\omega)|^2 \, d\sigma(\omega) \Big) r^{n-1} \, dr . $$ {#eq:hrs-polar}
函数$\omega \mapsto \hat f(r\omega)$是$r^{-n} f(\frac{x}{r})$的变换限制在$S^{n-1}$上所得的函数。这个函数在$L^p$中的范数是$r^{-n/p'} \lVert f \rVert_p$。由@thm:hrs-stein-tomas，内层积分不超过$C r^{-2n/p'} \lVert f \rVert_p^2$。当$r \ge \frac12$时，因子$r^{-2n/p'}$有界。所以这部分积分不超过
$$ C \lVert f \rVert_p^2 \int_{1/2}^\infty |\hat\kappa_j(r)|^2 r^{n-1} \, dr \le C \lVert f \rVert_p^2 \, \lVert \kappa_j \rVert_2^2 , $$
而@eq:hrs-ring-mass给出了该结论。

*$r < \frac12$部分。* 这里$\hat\kappa_j$很小，因为$m_a$在$|\xi| < 1$上是光滑的。我们有
$$ \hat\kappa_j(\xi) = \int_{\mathbb{R}^n} m_a(\xi - \zeta) \, 2^{jn} \hat\eta(2^j\zeta) \, d\zeta . $$
函数$\eta$在原点附近是$0$的，因此$\int \zeta^\beta \, \hat\eta(\zeta) \, d\zeta = 0$对所有$\beta$成立。我们从$m_a(\xi - \zeta)$中减去其关于$\zeta$的次数为$N - 1$的泰勒多项式。该多项式的系数在$|\xi| < \frac12$时有界。当$|\zeta| \le \frac14$时，差值至多为$C|\zeta|^N$。当$|\zeta| \ge \frac14$时，差值也至多为$C |\zeta|^N$，因为$m_a$有界且该多项式的次数小于$N$。函数$|\zeta|^N 2^{jn} |\hat\eta(2^j\zeta)|$的积分是$C 2^{-jN}$。因此$|\hat\kappa_j(r)| \le C_N 2^{-jN}$对所有$r < \frac12$成立。函数$r^{n-1-2n/p'}$在$(0, \frac12)$上的积分是有限的，因为$p' > 2$。借助$N \ge \frac12 + a$，结论对$f \in \mathcal{S}(\mathbb{R}^n)$成立。对于$f \in L^p$且具有有界支撑的情形，我们使用光滑化函数和Fatou引理。

*立方体。* 我们将 $\mathbb{R}^n$ 切割为边长为 $2^j$ 的立方体 $Q$，并记为 $f = \sum_Q f 1_Q$。函数 $(f 1_Q) * \kappa_j$ 的支撑集位于中心相同、边长为 $5 \cdot 2^j$ 的立方体 $Q^*$ 内。每个点最多属于 $C$ 个立方体 $Q^*$。因此由霍尔德不等式和 @eq:hrs-ring-bound
$$ \lVert f * \kappa_j \rVert_p^p \le C \sum_Q \lVert (f1_Q) * \kappa_j \rVert_p^p \le C \sum_Q \Big( |Q^*|^{\frac1p - \frac12} \lVert (f1_Q) * \kappa_j \rVert_2 \Big)^p \le C \Big( 2^{jn(\frac1p - \frac12)} \, 2^{-j(\frac12 + a)} \Big)^p \sum_Q \lVert f1_Q \rVert_p^p . $$ {#eq:hrs-cubes}
最后一个和是 $\lVert f \rVert_p^p$。括号是 $2^{-j(a - a(p))}$。对于 $a > a(p)$，关于 $j$ 的和收敛，这证明了该定理对 $p \le \frac{2(n+1)}{n+3}$ 成立。

*大指数。* 核函数$K$是实数且为偶函数，因此$\int (f * K) \, \overline g \, dx = \int f \, \overline{g * K} \, dx$对$f, g \in \mathcal{S}(\mathbb{R}^n)$成立。由霍尔德不等式的逆定理，$p$的界可推出$p'$的界，且$a(p') = a(p)$成立。
:::

::: example ex:hrs-bochner-riesz-three ($\mathbb{R}^3$中的指数)
对于$n = 3$，该定理涵盖$p \le \frac43$和$p \ge 4$。在$p = \frac43$处，临界指数为$3 \cdot \frac14 - \frac12 = \frac14$。在$p = 1$处，它为$1$。对于$p = 2$，每项$a \ge 0$都是允许的，因为$0 \le m_a \le 1$。

在$\frac43$与$2$之间，我们在每个环上进行插值。令$0 < a \le 1$。则$|m_a(\xi - \zeta) - m_a(\xi)| \le C |\zeta|^a$，且$\int \hat\eta(\zeta) \, d\zeta = 0$。因此，最后证明中$\hat\kappa_j$的公式给出$\sup |\hat\kappa_j| \le C 2^{-ja}$，这界定了$L^2$上的环。在$L^{4/3}$上，其范数至多为$C 2^{-j(a - 1/4)}$（由@eq:hrs-cubes）。根据Riesz-Thorin定理，其在$L^p$上的范数至多为$C 2^{-j(a - \frac1p + \frac12)}$，且对$j$的求和在$a > \frac1p - \frac12$时收敛。对于$a > 1$，核属于$L^1$。所推测的范围$a > \max(a(p), 0)$更大（@rem:hrs-conjectures）。
:::

$a = 0$ 情况是球的乘子 $1_{\{|\xi| < 1\}}$。在 $L^p$ 上有界乘子是指函数 $m$，其 $f \mapsto$（$m \hat f$ 的逆变换）在 $L^p$ 上有界。是否存在某个 $p \ne 2$ 使得球的指示函数为 1？对于 $n \ge 2$ 来说，答案是否定的。第 12.7 节通过平面中包含许多方向上细长三角形的集合证明了这一点。

::: check chk:hrs-bochner-riesz
1. 对于$n = 1$，核函数$K_0$是$\frac{\sin(2\pi x)}{\pi x}$。对于哪些$p$，$B_1^0$在$L^p(\mathbb{R})$上有界？
2. $\lVert B_1^a \rVert$在$L^2(\mathbb{R}^n)$中是什么？
3. @thm:hrs-bochner-riesz的证明中哪里用到了$p \le \frac{2(n+1)}{n+3}$？
:::
