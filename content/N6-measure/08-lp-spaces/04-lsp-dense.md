---
title: 密集类
---

函数$f(x) = x$在$[0, 1]$上，就$L^1$而言，接近于分段常数函数$s$，该函数在$[\frac{i}{n}, \frac{i + 1}{n})$上定义为$\frac{i}{n}$。在每一段上，$f - s$从$0$上升到$\frac1n$，因此$\lVert f - s \rVert_1 = n \cdot \frac{1}{2n^2} = \frac{1}{2n}$。本节说明，每一个定义在$L^p(\mathbb{R}^n)$上、具有$p < \infty$的函数都可以通过这种方式进行逼近。

## 密集类

在$\mathbb{R}^n$上的分段常数函数是有限个$\sum_i c_i \mathbf{1}_{B_i}$的和，其中每个$B_i$为有界矩形。当一个函数在有界集合之外为$0$时，称该函数具有紧支集。

::: theorem thm:lsp-dense (密集类)
设 $1 \le p < \infty$。

1. 简单函数$s$与$\mu\{s \ne 0\} < \infty$在$L^p(\mu)$中是稠密的。
2. 分段常数函数在$L^p(\mathbb{R}^n)$中是稠密的，具有紧支撑的连续函数也是稠密的。
:::

::: proof
1. 设 $f \in L^p$。$f^+$与$f^-$（@thm:mfn-simple-approx）的阶梯函数给出具有 $s_k \to f$ 的简单函数 $|s_k| \le |f|$。每个非零值 $c$ 的 $|s_k|$ 在 $\{|f| \ge c\}$ 的一个子集上取到，该子集的测度有限，由 Markov 不等式应用于 $|f|^p$ 可得。由于 $|s_k - f|^p \le 2^p |f|^p$，控制收敛定理给出 $\lVert s_k - f \rVert_p \to 0$。
2. 由第1部分及闵可夫斯基不等式可知，只需用$m(E) < \infty$逼近$\mathbf{1}_E$。令$\varepsilon > 0$。由@thm:omeas-regularity可知，在$\mathbb{R}^n$（@sec:omeas-rn）中成立，存在一个开集$U \supseteq E$，满足$m(U \setminus E) < \varepsilon$。集合$U$是若干个具有有理顶点的开方块$B_1, B_2, \dots$的并集。由@thm:salg-continuity可知，存在一个$K$，使得对$V = B_1 \cup \dots \cup B_K$有$m(U \setminus V) < \varepsilon$。集合$V$可以像证明@prop:omeas-box一样被分割为有限多个互不相交的方块，因此$\mathbf{1}_V$是一个分段常数函数。由于$|\mathbf{1}_E - \mathbf{1}_V|$是$(U \setminus E) \cup (U \setminus V)$的一个子集的指示函数，故得$\lVert \mathbf{1}_E - \mathbf{1}_V \rVert_p^p < 2 \varepsilon$。

对于一个盒子$B$和$\delta > 0$，函数$g(x) = \max\big(0, 1 - \delta^{-1} \operatorname{dist}(x, B)\big)$是连续的，具有紧支集，并且位于$\mathbf{1}_B$与$\mathbf{1}_{B_\delta}$之间，其中$B_\delta$是距离$B$不超过$\delta$的所有点的集合。因此$\lVert g - \mathbf{1}_B \rVert_p^p \le m(B_\delta \setminus B)$，当$\delta \to 0$趋近于$0$时，因为$B_\delta$趋于闭合盒子，其边界是一个零测集。
:::

当$p = \infty$时，定理不成立。阶梯函数$s$在某个有界集之外为$0$，所以对常数$1$，在$\mathbb{R}$上有$\lVert 1 - s \rVert_\infty \ge 1$。

## N3的$L^1$空间

*@thm:leb-l1-complete的证明。* 首先，N3的空间$L^1[a, b]$是$L^1$上勒贝格测度的$[a, b]$。由@sec:lint-riemann，N3上每一个勒贝格可积函数都属于$L^1[a, b]$，且积分相同。反之，设$f \in L^1[a, b]$。将$f$由$0$延拓到$\mathbb{R}$，并将@thm:lsp-dense的阶梯函数截断至$[a, b]$。由@thm:lsp-riesz-fischer的证明，得到在$[a, b]$上的阶梯函数$t_k$，其满足$\lVert t_{k+1} - t_k \rVert_1 \le 2^{-k}$且几乎处处为$t_k \to f$。将
$$ u_k = t_1^+ + \sum_{j < k} (t_{j+1} - t_j)^+ , \qquad v_k = t_1^- + \sum_{j < k} (t_{j+1} - t_j)^- . $$
这些都是随$k$增加的分段常数函数，其积分至多为$\int |t_1| + 1$。因此它们的极限$u$和$v$是上函数（@def:leb-upper-function），且在$f = u - v$几乎处处成立。所以$f$在N3意义下是勒贝格可积的（@def:leb-integrable）。

两个空间相同，所以@thm:lsp-riesz-fischer说明$L^1[a, b]$对$d_1(f, g) = \lVert f - g \rVert_1$是完备的，而@thm:lsp-dense说明$[a, b]$上的阶梯函数在其内是稠密的。因此$L^1[a, b]$是阶梯函数（@def:cmpl-completion）的完备化，正如N3所述。$\square$

## 翻译是持续进行的。

对于$h \in \mathbb{R}^n$，设$\tau_h f$为函数$x \mapsto f(x + h)$。由@prop:lint-translation应用于$|f|^p$，得$\lVert \tau_h f \rVert_p = \lVert f \rVert_p$。对$\mathbb{R}$取$f = \mathbf{1}_{[0, 1]}$。则$\tau_h f = \mathbf{1}_{[-h, 1 - h]}$，且对于$|h| \le 1$，两个区间相差两段长度为$|h|$的部分。所以
$$ \lVert \tau_h f - f \rVert_p = (2 |h|)^{1/p} \to 0 \quad (h \to 0), \qquad \lVert \tau_h f - f \rVert_\infty = 1 \quad (h \ne 0) . $$

::: proposition prop:lsp-translation (平移的连续性)
设$1 \le p < \infty$和$f \in L^p(\mathbb{R}^n)$。则$\lVert \tau_h f - f \rVert_p \to 0$作为$h \to 0$。
:::

::: proof
设$g$连续，且在球$|x| \le R$之外为$0$。它一致连续，所以当$\delta \to 0$时$\omega(\delta) = \sup \{ |g(x) - g(y)| : |x - y| \le \delta \} \to 0$。当$|h| \le 1$时，函数$\tau_h g - g$在球$B = \{|x| \le R + 1\}$之外为$0$，且$|\tau_h g - g| \le \omega(|h|)$。所以$\lVert \tau_h g - g \rVert_p \le \omega(|h|) \, m(B)^{1/p} \to 0$。现在设$\varepsilon > 0$，并取这样的$g$，使$\lVert f - g \rVert_p < \varepsilon$（@thm:lsp-dense）。由 Minkowski 不等式，
$$ \lVert \tau_h f - f \rVert_p \le \lVert \tau_h (f - g) \rVert_p + \lVert \tau_h g - g \rVert_p + \lVert g - f \rVert_p < 2 \varepsilon + \lVert \tau_h g - g \rVert_p , $$
这小于$3 \varepsilon$，当$|h|$较小时。
:::

::: check chk:lsp-dense
1. 对于$f(x) = x$上的$[0, 1]$，第一段中分段函数需要多少个片段来表示$\lVert f - s \rVert_1 \le 0.01$？
2. 求 $\lVert \tau_h f - f \rVert_1$ 对 $f = \mathbf{1}_{[0, 2]}$ 和 $|h| \le 2$ 的导数。
3. 在@thm:leb-l1-complete的证明中，为何是$u_k - v_k = t_k$？
:::
