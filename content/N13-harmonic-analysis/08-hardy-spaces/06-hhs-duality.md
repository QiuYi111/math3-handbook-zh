---
title: 对偶空间
---

函数$b \in L^\infty$给出$L^1$上的泛函$f \mapsto \int fb$。在较小的空间$H^1$上，更多函数$b$给出有界泛函。若$a$是$Q$上的原子，则$\int a = 0$，且对$b \in \mathrm{BMO}$，
$$ \Big| \int a b \, dx \Big| = \Big| \int_Q a (b - b_Q) \, dx \Big| \le \frac{1}{|Q|} \int_Q |b - b_Q| \, dx \le \lVert b \rVert_{\mathrm{BMO}} . $$ {#eq:hhs-atom-pairing}
因此对所有原子都有一个上界。如第8.3节所述，这还不足以给出$H^1$上的泛函。此外，对$f \in H^1$，$fb$不一定可积。

::: example ex:hhs-divergent (不可积的乘积)
在直线上令 $b(x) = \log |x|$, $r_j = e^{-2^j}$ 和 $a_j = \frac{1}{2 r_j} \operatorname{sgn}(x) \, 1_{\{|x| < r_j\}}$ 为 $j \ge 1$。$a_j$ 是原子。而 $f = \sum_j 2^{-j} a_j$ 属于 $H^1$。所有 $a_j$ 在每个 $x$ 处符号相同。且 $|b|$ 在 $(-r_j, r_j)$ 上的平均值为 $1 + 2^j$。因此 $\int |f b| \, dx = \sum_j 2^{-j} (1 + 2^j) = \infty$。但对每个 $j$，有 $\int a_j b = 0$。因为 $a_j$ 是奇数，而 $b$ 是偶数。所以该泛函在 $f$ 处的值应为 $0$。
:::

::: theorem thm:hhs-duality ($H^1$与BMO的对偶性) {lean="none: new; Mathlib has no BMO and no Hardy spaces of functions on the space"}
1. 对于每一个$b \in \mathrm{BMO}(\mathbb{R}^n)$，在$H^1(\mathbb{R}^n)$上存在唯一的有界线性泛函$\ell_b$，对所有原子的有限线性组合$f$满足$\ell_b(f) = \int f b \, dx$。其范数至多为$2 \lVert b \rVert_{\mathrm{BMO}}$。对于每一个原子分解$f = \sum_j c_j a_j$
$$ \ell_b(f) = \sum_{j=1}^\infty c_j \int a_j b \, dx . $$ {#eq:hhs-pairing}
如果$f \in H^1$和$fb \in L^1$，那么$\ell_b(f) = \int fb \, dx$。
2. $H^1(\mathbb{R}^n)$ 上的每个有界线性泛函 $\ell$ 都是某个 $b \in \mathrm{BMO}$ 的 $\ell_b$。函数 $b$ 除相差一个常数外唯一确定，且 $\lVert b \rVert_{\mathrm{BMO}} \le 12 \cdot 2^n \lVert \ell \rVert$。
:::

这是 $H^1$ 与 BMO 的**对偶性**。常数 $b = 1$ 对应的泛函是 $0$。因为对 $f \in H^1$，有 $\int f = 0$。

@eq:hhs-pairing 的右边会不会依赖于分解？对每个有界的 $b$，它不会。因为此时它就是 $\int fb$。所以我们把 $b$ 截断为有界函数。为此需要一个与截断高度无关的界。

::: proof
*第一部分，有界的 $b$。* 设 $b \in L^\infty$，且 $f \in H^1$。对每个原子分解，该级数都在 $L^1$ 中收敛到 $f$。所以 $\int fb = \sum_j c_j \int a_j b$，并且由 @eq:hhs-atom-pairing 得 $|\int fb| \le \lVert b \rVert_{\mathrm{BMO}} \sum_j |c_j|$。对一切分解取下确界，得到
$$ \Big| \int f b \, dx \Big| \le \lVert b \rVert_{\mathrm{BMO}} \, \lVert f \rVert_{H^1} \qquad (b \in L^\infty, \; f \in H^1) . $$ {#eq:hhs-bounded-pairing}

*第一部分，一般的 $b$。* 对 $N > 0$，令 $\varphi_N(w) = w$（当 $|w| \le N$ 时），并令 $\varphi_N(w) = N \frac{w}{|w|}$（当 $|w| > N$ 时）。这是 $\mathbb{C}$ 到圆盘上的投影，所以 $|\varphi_N(w) - \varphi_N(w')| \le |w - w'|$。令 $b_N = \varphi_N \circ b$。由 @eq:hbm-lipschitz 得 $\lVert b_N \rVert_{\mathrm{BMO}} \le 2 \lVert b \rVert_{\mathrm{BMO}}$，且 $|b_N| \le \min(N, |b|)$。令 $f \in H^1$，且 $fb \in L^1$。则由控制收敛定理，有 $\int f b_N \to \int fb$。并且，对 $b_N$，由 @eq:hhs-bounded-pairing 得到
$$ \Big| \int f b \, dx \Big| \le 2 \lVert b \rVert_{\mathrm{BMO}} \, \lVert f \rVert_{H^1} \qquad (f \in H^1, \; fb \in L^1) . $$ {#eq:hhs-general-pairing}
原子倍数构成的有限和 $f$ 有界且具有紧支撑，并且 $b \in L^1_{\mathrm{loc}}$。因此 $fb \in L^1$。映射 $f \mapsto \int fb$ 在这些 $f$ 构成的空间上是线性的，而且只依赖于函数 $f$。@prop:hhs-complete 表明该空间在 $H^1$ 中稠密。因此由 @eq:hhs-general-pairing 和 @thm:cmpl-extension 可知，恰好存在唯一一个有界延拓 $\ell_b$。由于级数 $\sum_j c_j a_j$ 在 $H^1$ 中收敛，且 $\ell_b$ 连续，对每个分解都有 @eq:hhs-pairing。

现在令 $f \in H^1$，且 $fb \in L^1$。由 @eq:hhs-bounded-pairing 可知，泛函 $\ell_{b_N}$ 的范数至多为 $2 \lVert b \rVert_{\mathrm{BMO}}$。对每个原子 $a$，都有 $\ell_{b_N}(a) = \int a b_N \to \int ab = \ell_b(a)$。而原子倍数的有限和是稠密的。因此 $\ell_{b_N}(f) \to \ell_b(f)$。但 $\ell_{b_N}(f) = \int f b_N$ 趋于 $\int fb$。

*第二部分，一个立方体。* 对立方体 $Q$，令 $X_Q$ 为 $f \in L^2(\mathbb{R}^n)$ 中满足以下条件的闭子空间：在 $Q$ 外 $f = 0$，且 $\int f = 0$。若 $f \in X_Q$ 且 $\lVert f \rVert_2 = |Q|^{-1/2}$，则 $f$ 是 $L^2$ 原子。所以由 @prop:hhs-l2-atoms 得
$$ |\ell(f)| \le \lVert \ell \rVert \, \lVert f \rVert_{H^1} \le 12 \cdot 2^n \, |Q|^{1/2} \, \lVert \ell \rVert \, \lVert f \rVert_2 \qquad (f \in X_Q) . $$
因此 $\ell$ 在希尔伯特空间 $X_Q$ 上有界。由 @thm:hilb-riesz-frechet 可知，恰好存在唯一的 $\beta_Q \in X_Q$，使得对 $f \in X_Q$ 有 $\ell(f) = \int f \beta_Q$，且 $\lVert \beta_Q \rVert_2 \le 12 \cdot 2^n |Q|^{1/2} \lVert \ell \rVert$。

*第二部分，一个函数。* 设 $Q \subseteq R$ 为立方体。令 $m$ 为 $\beta_R$ 在 $Q$ 上的平均值。则 $(\beta_R - m) 1_Q$ 属于 $X_Q$。且对 $f \in X_Q$，有 $\int f (\beta_R - m) = \int f \beta_R = \ell(f)$。由唯一性，在 $Q$ 上 $\beta_R - m = \beta_Q$。所以 $\beta_R$ 与 $\beta_Q$ 在 $Q$ 上相差一个常数。如同 @thm:hbm-singular 的证明一样，取立方体 $R_i = [-i, i]^n$ 和常数 $m_i$，使得在 $R_1$ 上 $\beta_{R_i} - m_i = \beta_{R_1}$。函数 $\beta_{R_i} - m_i$ 在共同的定义域上相等，从而给出一个函数 $b \in L^2_{\mathrm{loc}}(\mathbb{R}^n)$。每个立方体 $Q$ 都包含在某个 $R_i$ 中，所以 $b - \beta_Q$ 在 $Q$ 上为常数。由于 $\beta_Q$ 的平均值为 $0$，这就给出在 $Q$ 上 $b - b_Q = \beta_Q$。$|b - b_Q|$ 在 $Q$ 上的平均值至多为 $|Q|^{-1/2} \lVert \beta_Q \rVert_2 \le 12 \cdot 2^n \lVert \ell \rVert$。因此 $b \in \mathrm{BMO}$。$Q$ 上的原子 $a$ 属于 $X_Q$，且 $\ell(a) = \int a \beta_Q = \int ab$。泛函 $\ell$ 与 $\ell_b$ 在原子上相等，所以由第一部分可知它们相等。若 $\ell_b = \ell_{b'}$，则对每个有界函数 $f \in X_Q$ 和每个立方体 $Q$，都有 $\int f (b - b') = 0$。因此 $b - b'$ 在每个立方体上为常数。
:::

该定理给出了 $H^1$ 中范数的下界。对 $f_N = 1_{[0, 1]} - 1_{[N, N+1]}$ 和 $b = \log |x|$，有 $\int_0^1 \log x \, dx = -1$ 和 $\int_N^{N+1} \log x \, dx \ge \log N$。因此 $|\ell_b(f_N)| \ge 1 + \log N$。结合 @ex:hhs-telescoping 可知，当 $N = 2^m - 1$、$m \ge 1$ 时，$\lVert f_N \rVert_{H^1}$ 介于 $1 + \log N$ 的两个倍数之间。空间 $H^1$ 不是自反的（@exr:hhs-not-reflexive）。

::: check chk:hhs-duality
1. 求 $b = \operatorname{sgn}$ 和 $f = 1_{[0, 1]} - 1_{[-3, -2]}$ 对应的 $\ell_b(f)$。
2. 证明对每个 $f \in H^1$，都有 $\ell_b(f) = \lim_{N \to \infty} \int f b_N \, dx$，其中 $b_N$ 取自该证明。在 @ex:hhs-divergent 中计算两边。
3. 第二部分在哪里用到 $L^2$ 原子？为什么 $H^1$ 原子不适用于那里？
:::
