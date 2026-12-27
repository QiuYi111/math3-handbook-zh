---
title: 投影
---

对于$\theta \in [0, \pi)$，设$p_\theta(x) = x \cdot (\cos \theta, \sin \theta)$为沿方向$\theta$的直线上的投影。它具有利普希茨常数$1$，因此对任意集合$A \subset \mathbb{R}^2$
$$ \dim_H p_\theta(A) \le \min(\dim_H A, 1) . $$ {#eq:mdns-projection-above}
一段在某一方向上的影子具有维度$0$。Marstrand证明了紧集仅在零测度的方向上损失维度。我们遵循Kaufman[@kaufman1968]的证明。

## 几乎每一个方向

::: theorem thm:mdns-projections (马尔斯坦德投影定理)
设$A \subset \mathbb{R}^2$为紧集。

1. 对勒贝格几乎每个$\theta \in [0, \pi)$，都有$\dim_H p_\theta(A) = \min(\dim_H A, 1)$。
2. 若$\dim_H A > 1$，则$p_\theta(A)$在几乎每一个$\theta \in [0, \pi)$处具有正长度。
:::

这就是**Marstrand投影定理**[@marstrand1954]。我们不需要知道$\theta \mapsto \dim_H p_\theta(A)$是否可测，因为零测集来自一个测度的能量。

::: proof
设$\mu$是$A$上的有限测度，$\mu_\theta(B) = \mu(p_\theta^{-1}(B))$是它在直线上的像测度。它定义在紧集$p_\theta(A)$上，总质量不变。对$z = |z| (\cos \alpha, \sin \alpha)$，有$p_\theta(z) = |z| \cos(\theta - \alpha)$。

*第一部分.* 由@eq:mdns-projection-above，只需证明下界。设$0 < t < \min(\dim_H A, 1)$。由@cor:mdns-energy-dimension知，存在$A$上的非零有限测度$\mu \ne 0$，满足$I_t(\mu) < \infty$。Tonelli定理（@thm:fub-tonelli）给出
$$ \int_0^\pi I_t(\mu_\theta) \, d\theta = \int \int \int_0^\pi \frac{d\theta}{|p_\theta(x - y)|^t} \, d\mu(x) \, d\mu(y) = c_t \, I_t(\mu) , \qquad c_t = \int_0^\pi \frac{d\theta}{|\cos \theta|^t} . $$
这里$|\cos \theta| \ge \frac{2}{\pi} |\theta - \frac{\pi}{2}|$在$[0, \pi]$上成立，所以$c_t \le \frac{\pi}{1 - t} < \infty$。这里我们要用到$t < 1$。所以对几乎每个$\theta$，都有$I_t(\mu_\theta) < \infty$，再由@cor:mdns-energy-dimension得$\dim_H p_\theta(A) \ge t$。取一个趋于$\min(\dim_H A, 1)$的数列$t$，并取这些零测集的并。

*第二部分.* 现在有$A$上的非零有限测度$\mu \ne 0$，满足$I_1(\mu) < \infty$。对$z \ne 0$和$r > 0$，满足$|p_\theta(z)| \le r$的$\theta \in [0, \pi)$组成的集合，其测度至多为$\pi r/|z|$，由同样的余弦界可得。对$r_j = \frac1j$，Fatou引理和Tonelli定理给出
$$ \int_0^\pi \int \liminf_{j \to \infty} \frac{\mu_\theta(\overline{B}(u, r_j))}{2 r_j} \, d\mu_\theta(u) \, d\theta \le \liminf_{j \to \infty} \frac{1}{2 r_j} \int \int \frac{\pi r_j}{|x - y|} \, d\mu(x) \, d\mu(y) = \frac{\pi}{2} I_1(\mu) , $$
因为$\mu_\theta(\overline{B}(p_\theta(x), r))$是满足$|p_\theta(x - y)| \le r$的点$y$的$\mu$-测度。所以对几乎每个$\theta$，由勒贝格测度度量的$\mu_\theta$的下导数，在$\mu_\theta$-几乎每个$u$点处有限。固定这样的一个$\theta$，设$N$是直线上的一个零测集。对$k \ge 1$，设$N_k$是满足下导数不超过$k$的$u \in N$组成的集合。由@lem:hcov-derivative-bounds，$\mu_\theta(N_k) \le k \, |N_k| = 0$。因此$\mu_\theta(N) = 0$。所以每个零测集对$\mu_\theta$的测度都是$0$。但$\mu_\theta(p_\theta(A)) = \mu(A) > 0$，而$p_\theta(A)$不是零测集。
:::

::: example ex:mdns-product (康托尔集的乘积)
*维数$1$.* @def:rcfb-four-corner的四角集是$F = C_4 \times C_4$，其中$C_4$是以$4$为底，数字为$0$和$3$的康托尔集。两个相似比为$\frac14$的相似映射构造出$C_4$，所以$\dim_H C_4 = \log 2/\log 4 = \frac12$，且$\dim_H F = 1$。由@thm:mdns-projections，$F$的几乎每个投影的维数都是$1$。由@thm:rcfb-four-corner，几乎每个投影的长度为$0$，所以对维数为$1$的集合，第二部分不成立。在方向$\theta = 0$上得到$p_0(F) = C_4$，其维数为$\frac12$。

*维数大于$1$.* 两个中间三分之一康托尔集的乘积$C \times C$是四个相似比为$\frac13$的相似映射的吸引子。它的维数是$\log 4/\log 3 = 1.2619$。所以几乎每个投影都有正长度。但$p_0(C \times C) = C$的维数是$0.6309$。对$\theta = \frac{\pi}{4}$，投影是$\frac{1}{\sqrt2} (C + C)$。因为$\frac{x + y}{2}$中的$x, y \in C$在$3$进制下可以包含任意数字$0$、$1$、$2$，所以得到$C + C = [0, 2]$，投影是长度为$\sqrt2$的区间。@fig:mdns-projection说明了这两个方面。
:::

::: figure fig:mdns-projection {fig=n20-mdns-projection width=0.65}
$C \times C$的第三阶段及其投影。对于$\theta = 0$，影子是康托尔集的一个阶段，对于$\theta = \frac{\pi}{4}$，它是区间。
:::

## 有多少例外方向？

方向集合的零测集仍可能有很大的维数。若把$d\theta$换成例外集上的测度，Kaufman的方法能给出一个界。

::: proposition prop:mdns-kaufman (Kaufman的界)
设$A \subset \mathbb{R}^2$为紧集且$0 < u \le \min(\dim_H A, 1)$。则
$$ \dim_H \{ \theta \in [0, \pi) : \dim_H p_\theta(A) < u \} \le u . $$ {#eq:mdns-kaufman}
:::

方向集合未必是紧集，所以我们在它周围的一个开集上使用@lem:mdns-greedy。

::: proof
对于$0 < t < u$设$S_t = \{ \theta \in [0, \pi) : \mathcal{H}^t(p_\theta(A)) = 0 \}$。若$\dim_H p_\theta(A) < u$，则$\theta \in S_t$对有理数$t$成立，且满足$\dim_H p_\theta(A) < t < u$。可数并集具有维度的上确界（@prop:haus-countable-stability）。因此只需证明$\dim_H S_t \le t$。

假设$\dim_H S_t > t$。则存在$\tau$，满足$t < \tau \le 1$和$\mathcal{H}^\tau(S_t) > 0$。与@thm:mdns-frostman中一样，这一步对每个集合都成立，所以$h = \mathcal{H}^\tau_\infty(S_t) > 0$。由于$t < \dim_H A$，存在$A$上的测度$\mu$，质量为$M > 0$，且$I_t(\mu) < \infty$。设$\varepsilon > 0$。

*一个开集.* 设$G$是满足$\mathcal{H}^t_\infty(p_\theta(A)) < \varepsilon$的$\theta \in (0, \pi)$组成的集合。它包含$S_t$，至多点$0$例外，所以$\mathcal{H}^\tau_\infty(G) \ge h$。且$G$是开集。因为若$\theta \in G$，我们可以把覆盖中的集稍微扩大，使它们成为开集，并且总和仍小于$\varepsilon$。它们覆盖紧集$p_\theta(A)$，也覆盖$p_{\theta'}(A)$，只要$\theta'$充分接近$\theta$，因为$|p_\theta(x) - p_{\theta'}(x)| \le |x| \, |\theta - \theta'|$。

*$G$上的测度.* 集合$G$是$[0, 4)$中它包含的二进区间的并，因此是其中极大区间的不交并。设$\lambda$是这些区间的@lem:mdns-greedy测度，取$n = 1$和指数$\tau$。它定义在$G$上，并取$\kappa = 2^\tau/\omega_\tau$
$$ \kappa h \le \lambda(G) \le 4^\tau \le 4 . $$ {#eq:mdns-lambda-mass}
长度为$r$的区间至多与两个边长为$\ell \in (r, 2r]$的二进区间相交。所以它的测度$\lambda$至多为$2 (2r)^\tau \le 4 r^\tau$，与@thm:mdns-frostman证明中一样。

*关于$\lambda$的平均.* 设$z \ne 0$。对$0 < \varrho < |z|$，满足$|p_\theta(z)| \le \varrho$的$\theta \in [0, \pi)$组成的集合，至多由两个长度不超过$\pi \varrho/|z|$的区间组成。所以它的测度至多为$8 (\pi \varrho/|z|)^\tau$。用$\varrho = v^{-1/t}$的分层公式给出
$$ \int \frac{d\lambda(\theta)}{|p_\theta(z)|^t} \le \int_0^{|z|^{-t}} 4 \, dv + \int_{|z|^{-t}}^\infty \frac{8 \pi^\tau}{|z|^\tau} v^{-\tau/t} \, dv = \Big( 4 + \frac{8 \pi^\tau t}{\tau - t} \Big) \frac{1}{|z|^t} . $$
设$c$为括号内的常数。由托内利定理得$\int I_t(\mu_\theta) \, d\lambda(\theta) \le c \, I_t(\mu)$。因此存在$\theta \in G$，使得$I_t(\mu_\theta) \le c \, I_t(\mu)/\lambda(G)$。由@eq:mdns-energy-content和@eq:mdns-lambda-mass
$$ \varepsilon > \mathcal{H}^t_\infty(p_\theta(A)) \ge \frac{\omega_t}{2^t} \cdot \frac{M^2 \, \kappa h}{4 c \, I_t(\mu)} . $$
右边为正，且与$\varepsilon$无关。当$\varepsilon$较小时，这会导致矛盾。
:::

对于$u = 1$，这个界没有提供任何信息，因为每个方向集合的维数至多为$1$。对于$u < 1$，这是新的信息。最好的界是五十多年后才找到的，下一节会讲到。

::: check chk:mdns-projections
1. 在证明@thm:mdns-projections的第一部分时，哪里用到了$t < 1$？
2. 设$A$为一条线段。哪些方向对$u = 1$是例外的？@prop:mdns-kaufman对$u < 1$说了什么？
3. 定理的第二部分说$p_\theta(A)$包含一个区间吗？
:::
