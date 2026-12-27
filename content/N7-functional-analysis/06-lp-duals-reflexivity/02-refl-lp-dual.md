---
title: $L^p$ 的对偶，其中 $1 < p < \infty$
---

N3 证明了 $L^1[a, b]$ 是完备的（@thm:leb-l1-complete），N6 将这一结果推广到空间 $L^p(\mu)$。本节求它们的对偶空间。N6 在 @exr:lsp-riesz-dual 中处理了一个情形：对 $[0, 1]$ 上的 $1 < p \le 2$，泛函由 $L^2$ 通过 Riesz-Fréchet 定理给出，如 Riesz 1910 年论文 [@riesz1910] 所述。这里我们用 Radon-Nikodym 定理，对所有 $p$ 和所有测度成立。

::: theorem thm:refl-lp-dual ($L^p$的对偶)
设 $\mu$ 为测度，并设 $1 < p < \infty$。对每个 $\varphi \in L^p(\mu)^*$，存在唯一的 $g \in L^q(\mu)$ 满足 $\varphi = \varphi_g$，且 $\lVert g \rVert_q = \lVert \varphi \rVert$。因此 $g \mapsto \varphi_g$ 是 $L^q(\mu)$ 到 $L^p(\mu)^*$ 上的等距同构。
:::

::: lean thm:refl-lp-dual
:::

思路是在指示函数上求 $\varphi$ 的值。集函数 $\nu(A) = \varphi(\mathbf{1}_A)$ 是广义测度，它关于 $\mu$ 的密度是函数 $g$。@ex:refl-volterra-density 对一个泛函演示这些步骤。

::: proof
由@prop:refl-holder-norm可知，$g \mapsto \varphi_g$保持范数，因此若存在，则$g$是唯一的。我们分三步求得$g$。

*第一步：$\mu$ 有限。* 则对每个 $A \in \mathcal{A}$ 都有 $\mathbf{1}_A \in L^p$，我们令 $\nu(A) = \varphi(\mathbf{1}_A)$。由于 $\varphi$ 是线性的，$\nu$ 是有限可加的，且 $\nu(\varnothing) = 0$。设 $A$ 为互不相交的集合 $A_1, A_2, \ldots$ 的并，并令 $B_n = A_1 \cup \dots \cup A_n$。则
$$ \lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_p = \mu(A \setminus B_n)^{1/p} \to 0 , $$
因为 $p < \infty$。所以 $\nu(B_n) \to \nu(A)$。集合 $A_k$ 无论以何种顺序求并都得到 $A$，因此级数 $\sum_k \nu(A_k)$ 无论以何种顺序都收敛于 $\nu(A)$。由黎曼重排定理，各重排都收敛的实数级数绝对收敛。所以 $\nu$ 是广义测度。若 $\mu(A) = 0$，则 $\mathbf{1}_A = 0$ 在 $L^p$ 中成立，所以 $\nu(A) = 0$，且 $\nu \ll \mu$。由 @thm:radn-radon-nikodym 可知，存在可积函数 $g$，使对每个 $A$ 都有 $\varphi(\mathbf{1}_A) = \int_A g \, d\mu$。由线性性，对每个简单函数 $s$ 都有 $\varphi(s) = \int s g \, d\mu$。

设 $f$ 有界且可测。存在简单函数 $s_k$ 满足 $|s_k| \le |f|$，并一致收敛于 $f$。由于 $\mu$ 有限，$s_k \to f$ 属于 $L^p$，因此 $\varphi(s_k) \to \varphi(f)$。又由控制收敛定理，$\int s_k g \to \int f g$，控制函数为 $\lVert f \rVert_\infty |g|$。因此对每个有界 $f$ 都有 $\varphi(f) = \int f g \, d\mu$。

现在我们证明 $g \in L^q$。设 $E_n = \{ |g| \le n \}$ 和 $f_n = |g|^{q - 1} \operatorname{sgn} g \, \mathbf{1}_{E_n}$，是一个有界函数。由于 $(q - 1) p = q$，
$$ \int_{E_n} |g|^q \, d\mu = \varphi(f_n) \le \lVert \varphi \rVert \lVert f_n \rVert_p = \lVert \varphi \rVert \Big( \int_{E_n} |g|^q \, d\mu \Big)^{1/p} . $$
左边的积分有限。两边除以它的 $1/p$ 次幂，得到 $\big( \int_{E_n} |g|^q \big)^{1/q} \le \lVert \varphi \rVert$。由单调收敛定理得 $\lVert g \rVert_q \le \lVert \varphi \rVert$。泛函 $\varphi$ 和 $\varphi_g$ 有界，且在简单函数上相等。由 @thm:lsp-dense，简单函数在 $L^p$ 中稠密，所以 $\varphi = \varphi_g$。

*第二步：$\mu$ 是 $\sigma$-有限的。* 设 $\Omega_1 \subseteq \Omega_2 \subseteq \cdots$ 为测度有限的集合，其并为 $\Omega$。在 $\Omega_n$ 外为零的 $L^p$ 中函数构成 $L^p(\Omega_n)$ 的一个副本。第一步给出 $\Omega_n$ 上的 $g_n$，对这些 $f$ 满足 $\varphi(f) = \int f g_n$，且 $\lVert g_n \rVert_q \le \lVert \varphi \rVert$。由唯一性，$g_{n + 1} = g_n$ 在 $\Omega_n$ 上几乎处处成立。所以存在一个 $g$，使得对每个 $\Omega_n$ 有 $g = g_n$，且由单调收敛定理得 $\lVert g \rVert_q \le \lVert \varphi \rVert$。对 $f \in L^p$，由控制收敛定理，$f \mathbf{1}_{\Omega_n} \to f$ 在 $L^p$ 中成立。所以 $\varphi(f) = \lim \int_{\Omega_n} f g = \int f g$。

*第三步：$\mu$ 任意。* 若集合 $E \in \mathcal{A}$ 是可数个有限测度集合的并，就称它是 $\sigma$-有限的。对这种 $E$，第二步给出 $E$ 上的 $g_E$，对在 $E$ 外为零的每个 $f$，有 $\varphi(f) = \int f g_E$。若 $E \subseteq F$，则 $g_F = g_E$ 在 $E$ 上几乎处处成立。令 $s \le \lVert \varphi \rVert^q$ 为 $\lVert g_E \rVert_q^q$ 在所有 $\sigma$-有限集合 $E$ 上的上确界。选取 $E_n$ 使 $\lVert g_{E_n} \rVert_q^q \to s$，并令 $E$ 为它们的并。则 $E$ 是 $\sigma$-有限的，且 $\lVert g_E \rVert_q^q = s$，因为 $E$ 包含每个 $E_n$。令 $g = g_E$ 在 $E$ 上，（$g = 0$ 在 $E$ 外。）

对于 $\sigma$-有限的 $F \supseteq E$，有 $\lVert g_F \rVert_q^q = s + \int_{F \setminus E} |g_F|^q \le s$，所以 $g_F = 0$ 在 $F \setminus E$ 上几乎处处成立。现在令 $f \in L^p$。每个集合 $\{ |f| > 1/k \}$ 的测度有限，因为 $\mu\{|f| > 1/k\} \le k^p \lVert f \rVert_p^p$。所以 $F = E \cup \{ f \ne 0 \}$ 是 $\sigma$-有限的，且 $\varphi(f) = \int f g_F = \int f g$。
:::

证明用 $p < \infty$ 来证明 $\nu$ 的可数可加性。当 $p = \infty$ 时，只要 $\mu(A \setminus B_n) > 0$ 成立就有 $\lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_\infty = 1$，所以 $\nu$ 不一定可数可加，第6.3节表明定理不成立。第三步再次用到 $p < \infty$，即界 $\mu\{ |f| > 1/k \} \le k^p \lVert f \rVert_p^p$。@exr:refl-lp-dual-convex 用一致凸性给出了第二种证明，不需要 Radon-Nikodym 定理。对 $\mathbb{N}$ 上的计数测度，该定理就是 @thm:bop-dual-ellp。

## 一个泛函及其密度

::: example ex:refl-volterra-density (迭代积分的密度)
设 $1 < p < \infty$，并令
$$ \varphi(f) = \int_0^1 \Big( \int_0^t f(s) \, ds \Big) dt \qquad (f \in L^p[0, 1]) . $$
由于 $\big| \int_0^t f \big| \le \lVert f \rVert_1 \le \lVert f \rVert_p$，$\varphi$ 有界。@thm:refl-lp-dual 的证明在指示函数上求 $\varphi$ 的值。对于 $A = [0, x]$，
$$ F(x) = \nu([0, x]) = \int_0^1 \min(t, x) \, dt = x - \tfrac12 x^2 . $$
由@thm:ldiff-ftc可知密度为$g = F'$，因此$g(s) = 1 - s$。菲比定理证实了$\varphi(f) = \int_0^1 f(s) (1 - s) \, ds$，因为点$s$位于$[0, t]$内且对$t \in [s, 1]$成立。由@prop:refl-holder-norm，
$$ \lVert \varphi \rVert = \lVert 1 - s \rVert_q = (q + 1)^{-1/q} . $$
对于$p = 2$，这是$3^{-1/2} \approx 0.577$。
:::

@fig:refl-density展示了函数$F$，以及在长度为$\frac14$和$\frac18$的区间上$F$的差商。在$[a, a + h]$上，差商等于$1 - a - \frac{h}{2}$，即$g$在中点处的值。当$h$减小时，这些阶梯函数趋近于$g$。

::: figure fig:refl-density {fig=n7-refl-density width=0.95}
左：@ex:refl-volterra-density的泛函对应的$F(x) = \nu([0, x]) = x - \frac12 x^2$，以及在四个长度为$\frac14$的区间上作的弦。右：密度$g(s) = 1 - s$，以及在长度为$\frac14$和$\frac18$的区间上弦的斜率（以阶梯函数表示）。
:::

::: check chk:refl-lp-dual
1. 设$\varphi(f) = \int_0^{1/2} f - 2 \int_{1/2}^1 f$定义在$L^3[0, 1]$上。求@thm:refl-lp-dual给出的函数$g$，以及$\varphi$的范数。
2. 在第一步中，证明在哪里用到了$\mu$是有限的这一点？
3. 设$\varphi(f) = \int_0^{1/2} \big( \int_0^t f(s) \, ds \big) dt$定义在$L^3[0, 1]$上。按@ex:refl-volterra-density中的方法，求$\varphi$的密度$g$，并求$\lVert \varphi \rVert$。
:::
