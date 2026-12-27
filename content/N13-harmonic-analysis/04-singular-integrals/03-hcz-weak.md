---
title: 核与弱估计
---

核必须满足什么条件，才能使坏部分不造成损害？设$b$是立方体$Q$上的函数，其中心为$z$，且$\int b \, dy = 0$。在远离$Q$的地方，我们可以从核中减去一个常数：
$$ \int_Q K(x, y) \, b(y) \, dy = \int_Q \big( K(x, y) - K(x, z) \big) \, b(y) \, dy . $$ {#eq:hcz-subtract}
所以只有$K$在立方体上的变化量起作用。对于直线上的$K(x, y) = \frac{1}{\pi (x - y)}$，核在远离$0$处的大小为$\frac{1}{|x|}$，但它在$[-1, 1]$上的变化量大小为$\frac{1}{|x|^2}$。第二个函数在区间外可积，而第一个不可积。@fig:hcz-cancellation对一个$b$展示了这一点。

::: figure fig:hcz-cancellation {fig=n13-hcz-cancellation width=0.95}
左图：函数$b$在$[-1, 0)$上取值$1$，在$[0, 1)$上取值$-1$，以及它的希尔伯特变换。右图采用对数坐标：$|Hb(x)|$，以及对于块$|b| = 1_{[-1, 1)}$、$|H|b|(x)|$在没有抵消的情形。当$x$很大时，它们的行为分别像$\frac{1}{\pi x^2}$和$\frac{2}{\pi x}$，所以斜率分别为$-2$和$-1$。
:::

从现在起，核是一个博雷尔函数$K$，定义在$\mathbb{R}^n \times \mathbb{R}^n$中的点对$(x, y)$的集合上，满足$x \ne y$，并且对每个$d > 0$，它在满足$|x - y| \ge d$的集合上有界。那么，如果$f \in L^1$在紧集$E$之外等于$0$，且满足$x \notin E$，则$\int |K(x, y) f(y)| \, dy < \infty$。

::: definition def:hcz-hormander (赫曼德条件) {lean="none: Mathlib has no conditions on singular kernels"}
如果下面的条件成立，则称核$K$满足**赫曼德条件**，常数为$A$：
$$ \int_{|x - z| > 2|y - z|} |K(x, y) - K(x, z)| \, dx \le A \qquad \text{for all } y, z \in \mathbb{R}^n . $$ {#eq:hcz-hormander}
:::

对于$K(x, y) = k(x - y)$，通过平移令$z = 0$。那么条件变为：对所有$y$，有$\int_{|x| > 2|y|} |k(x - y) - k(x)| \, dx \le A$。在大多数例子中，我们在每个点验证更强的界。

::: definition def:hcz-kernel (Calderón-Zygmund 核) {lean="none: Mathlib has no singular kernels; the Carleson project defines them"}
如果下面的条件成立，则称核$K$是以$A$和$\delta$为常数（其中$0 < \delta \le 1$）的**卡尔德隆-齐格蒙德核**：

1. $|K(x, y)| \le A \, |x - y|^{-n}$ 对所有 $x \ne y$；
2. $|K(x, y) - K(x, z)| \le A \, \frac{|y - z|^\delta}{|x - z|^{n + \delta}}$若 $|x - z| > 2 |y - z|$；
3. $|K(x, y) - K(w, y)| \le A \, \frac{|x - w|^\delta}{|x - y|^{n + \delta}}$若 $|x - y| > 2 |x - w|$。
:::

由@prop:cvar-power-integrable，取$r = |y - z|$，条件2给出
$$ \int_{|x - z| > 2r} |K(x, y) - K(x, z)| \, dx \le A \, r^\delta \, \frac{n \omega_n}{\delta} (2r)^{-\delta} = \frac{n \omega_n}{2^\delta \delta} \, A . $$ {#eq:hcz-kernel-hormander}
所以，卡尔德隆-齐格蒙德核满足赫曼德条件；由条件3，核$K(y, x)$也满足。如果函数$k \in C^1(\mathbb{R}^n \setminus \{0\})$满足$|k(x)| \le A |x|^{-n}$和$|\nabla k(x)| \le A |x|^{-n-1}$，那么由@exr:hcz-gradient，$k(x - y)$是卡尔德隆-齐格蒙德核，且$\delta = 1$。

::: definition def:hcz-operator (在对角线外有核的算子) {lean="none: Mathlib has no singular kernels; the Carleson project has a related definition"}
设$T$是$L^2(\mathbb{R}^n)$上的有界线性算子，并设$K$是一个核。如果对每个紧集$E$和每个$f \in L^2(\mathbb{R}^n)$，只要$f = 0$在$E$之外成立，则在$T$在对角线外具有核$K$。
$$ Tf(x) = \int K(x, y) f(y) \, dy \qquad \text{for almost every } x \notin E . $$ {#eq:hcz-off-diagonal}
如果$K$是以$A$和$\delta$为常数的卡尔德隆-齐格蒙德核，并且对所有$f$有$\lVert Tf \rVert_2 \le A \lVert f \rVert_2$，那么$T$是以$A$和$\delta$为常数的**卡尔德隆-齐格蒙德算子**。
:::

::: pitfall
核并不决定$T$。恒等算子$I$在对角线外有核$K = 0$，与任何有界函数相乘也是如此。对$L^2$的界是一个单独的假设，它不能由条件1到3推出：参见@ex:hcz-no-cancellation。
:::

## 从$L^2$到$L^1$

在稠密集上有弱估计，就足以定义$T$在整个$L^1$上的作用。空间弱$L^1$没有范数，所以我们直接证明这一点。

::: lemma lem:hcz-extension (利用弱估计进行延拓) {lean="none: new; Mathlib has no weak Lp spaces"}
设$T$是从$L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$到可测函数的线性映射，对所有$f$和$\alpha > 0$都有$|\{|Tf| > \alpha\}| \le \frac{M}{\alpha} \lVert f \rVert_1$。那么$T$可以唯一地线性延拓到$L^1(\mathbb{R}^n)$，并保持这个估计。如果$f_i \to f$在$L^1$中，则$Tf_i \to Tf$依测度成立。
:::

::: proof
设$f \in L^1$。选取$f_i \in L^1 \cap L^2$，使$\lVert f_i - f \rVert_1 \le 4^{-i}$成立，并令$h_i = f_{i+1} - f_i$，于是$\lVert h_i \rVert_1 \le 2 \cdot 4^{-i}$。集合$|Th_i| > 2^{-i}$的测度至多为$2M \cdot 2^{-i}$，而这些数之和有限。由@prop:mct-borel-cantelli，几乎每个$x$只属于有限多个这样的集合。所以$Tf = Tf_1 + \sum_i Th_i$几乎处处收敛。在测度至多为$4M \cdot 2^{-i}$的集合之外，有$|Tf - Tf_i| \le \sum_{j \ge i} 2^{-j} = 2^{1-i}$，因此$Tf_i \to Tf$依测度成立。

设$f_i'$是另一个这样的序列。则$f_i - f_i' \to 0$在$L^1$中，所以由弱估计，$T(f_i - f_i') \to 0$依测度成立，并且两个序列给出相同的$Tf$。因此$Tf$是良定义的，它对$f$是线性的，并且对$f \in L^1 \cap L^2$而言就是原来的$Tf$。对于$0 < s < 1$，
$$ |\{|Tf| > \alpha\}| \le |\{|Tf_i| > (1 - s) \alpha\}| + |\{|Tf - Tf_i| > s \alpha\}| . $$
先令$i \to \infty$，再令$s \to 0$，就得到常数为$M$的估计。最后一个结论由$T(f_i - f)$的估计推出，它表明只有一个延拓。
:::

::: theorem thm:hcz-weak (由一个$L^2$上的估计得到其他估计) {lean="none: new; the Carleson project has a weak bound for truncated operators, but Mathlib does not"}
设$T$是$L^2(\mathbb{R}^n)$上的线性算子，满足$\lVert Tf \rVert_2 \le A \lVert f \rVert_2$，并且在对角线外有核$K$，它在同样的常数$A$下满足赫曼德条件。

1. 对于$f \in L^1 \cap L^2$和$\alpha > 0$，
$$ |\{|Tf| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1 , \qquad C_n = 2^{n+2} + (2 \sqrt n)^n + 4 . $$ {#eq:hcz-weak}
所以由@lem:hcz-extension，$T$在$L^1(\mathbb{R}^n)$上被定义，并满足同样的估计。
2. 对于$1 < p < 2$，存在常数$C(n, p)$，使得对$f \in L^p(\mathbb{R}^n)$有$\lVert Tf \rVert_p \le C(n, p) \, A \, \lVert f \rVert_p$。
3. 假设$K(y, x)$在常数$A$下也满足赫曼德条件。那么对每个满足$1 < p < \infty$的$p$，
$$ \lVert Tf \rVert_p \le C_n \, A \max(p, p') \, \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) , $$ {#eq:hcz-weak-lp}
其中常数$C_n$更大。因此$T$在$L^p(\mathbb{R}^n)$上恰有一个连续延拓。
:::

在第2部分中，$Tf$是有定义的，因为$L^p \subseteq L^1 + L^2$：到$L^1$的延拓和在$L^2$上的算子在$L^1 \cap L^2$上一致，所以$T(f_1 + f_2) = Tf_1 + Tf_2$不依赖于两部分的选取。第1至第3部分中的延拓在$L^p \cap L^q$上一致，其中$1 \le p, q < \infty$。对于同时在两个空间中的$f$，令$f_i = f$，其中在$|x| \le i$和$|f(x)| \le i$处成立，其他地方令$f_i = 0$。则$f_i \in L^2$，且$f_i \to f$在两种范数下都成立。所以$Tf_i$依测度趋于$Tf$的两个值。我们统一记作$Tf$。

在第1部分中，好部分用$L^2$上的估计处理。对于坏部分，我们去掉立方体周围的一个集合，这个集合很小，在这个集合之外我们使用@eq:hcz-subtract。

::: proof
我们可以将$T$和$K$除以$A$。因此设$A = 1$。

*第一部分.* 设$f = g + b$为@thm:hcz-decomposition在高度$\alpha$处的分解。则$Tf = Tg + Tb$，且
$$ |\{|Tf| > \alpha\}| \le |\{|Tg| > \tfrac\alpha2\}| + |\{|Tb| > \tfrac\alpha2\}| . $$
对于好部分，$L^2$上的估计给出
$$ |\{|Tg| > \tfrac\alpha2\}| \le \frac{4}{\alpha^2} \lVert Tg \rVert_2^2 \le \frac{4}{\alpha^2} \lVert g \rVert_2^2 \le \frac{2^{n+2}}{\alpha} \lVert f \rVert_1 . $$

*一个坏部分。* 设$z_k$是$Q_k$的中心，$\ell_k$是其边长。设$Q_k^*$是以$z_k$为中心、边长为$2 \sqrt n \, \ell_k$的闭立方体。对于$y \in Q_k$和$x \notin Q_k^*$，我们有$|y - z_k| \le \frac{\sqrt n}{2} \ell_k$和$|x - z_k| > \sqrt n \, \ell_k$，所以$|x - z_k| > 2 |y - z_k|$。由于$f \in L^2$，@thm:hcz-decomposition的第4部分表明$b_k \in L^2$。此外$b_k = 0$位于$Q_k$的闭包之外，而该闭包是紧集且包含在$Q_k^*$中。因此，@eq:hcz-off-diagonal对几乎每个$x \notin Q_k^*$的$b_k$成立。我们减去$K(x, z_k) \int b_k \, dy = 0$并使用 Tonelli 定理：
$$ \int_{\mathbb{R}^n \setminus Q_k^*} |Tb_k| \, dx \le \int_{Q_k} |b_k(y)| \int_{|x - z_k| > 2|y - z_k|} |K(x, y) - K(x, z_k)| \, dx \, dy \le \lVert b_k \rVert_1 . $$ {#eq:hcz-bad-part}

*所有坏部分。* 由@thm:hcz-decomposition的第4部分，和$b = \sum_k b_k$在$L^2$中收敛。所以$Tb = \sum_k Tb_k$在$L^2$中成立，且部分和的一个子列几乎处处收敛到$Tb$（@prop:lsp-riesz-subsequence）。因此$|Tb| \le \sum_k |Tb_k|$几乎处处成立。令$G = \bigcup_k Q_k^*$。则
$$ |G| \le (2 \sqrt n)^n \sum_k |Q_k| \le \frac{(2 \sqrt n)^n}{\alpha} \lVert f \rVert_1 , \qquad \int_{\mathbb{R}^n \setminus G} |Tb| \, dx \le \sum_k \lVert b_k \rVert_1 \le 2 \lVert f \rVert_1 . $$
所以$\{|Tb| > \frac\alpha2\}$中位于$G$外部的部分测度至多为$\frac4\alpha \lVert f \rVert_1$。三个界之和就是第1部分。

*第2部分。* $T$在$L^1 + L^2$上是线性的。它是弱类型$(1, 1)$的，常数为$C_n$，是$(2, 2)$型的，常数为$1$。现在@thm:hip-marcinkiewicz结合$p_0 = q_0 = 1$和$p_1 = q_1 = 2$得到$\lVert Tf \rVert_p \le C(n, p) \lVert f \rVert_p$，其中
$$ C(n, p) = 2 C_n \Big( \frac{p}{p - 1} + \frac{p}{2 - p} \Big)^{1/p} = 2 C_n \Big( \frac{p}{(p - 1)(2 - p)} \Big)^{1/p} . $$ {#eq:hcz-constant}
对于$1 < p \le \frac32$，最后一个括号至多为$\frac{3}{p - 1}$，所以$C(n, p) \le \frac{6 C_n}{p - 1} \le 6 C_n \, p'$。

*第三部分.* $T'$ 是 $T$ 在 $L^2$ 上的转置算子。
$$ \int (Tf) \, h \, dx = \int f \, (T'h) \, dx \qquad (f, h \in L^2) . $$ {#eq:hcz-transpose}
它是 $T'h = \overline{T^{\mathsf a} \bar h}$ 与伴随算子 $T^{\mathsf a}$ 的组合，因此其在 $L^2$ 上的范数至多为 $1$。设 $h \in L^2$ 在紧集 $E$ 外等于 $0$，且设 $F$ 为一个紧集满足 $F \cap E = \emptyset$。对于每个 $f \in L^2$ 在 $F$ 外等于 $0$，@eq:hcz-transpose 两边均为 $\int_F f(y) \int_E K(x, y) h(x) \, dx \, dy$，因为 $K$ 在 $E \times F$ 上有界，且可应用菲比尼定理。因此 $T'h(y) = \int K(x, y) h(x) \, dx$ 几乎对所有 $y \in F$ 成立。$E$ 的补集是这样一些集合 $F$ 的可数并。因此 $T'$ 的核在非对角线上为 $K(y, x)$，且第1、第2部分对 $T'$ 成立。

设 $p \ge 3$，则 $p' \le \frac32$。对于 $f \in L^2 \cap L^p$ 和一个简单函数 $h$，该函数在有限测度集合外满足 $0$。
$$ \Big| \int (Tf) \, h \, dx \Big| = \Big| \int f \, (T'h) \, dx \Big| \le \lVert f \rVert_p \lVert T'h \rVert_{p'} \le \frac{6 C_n}{p' - 1} \lVert f \rVert_p \lVert h \rVert_{p'} . $$
由@lem:hip-converse，$\lVert Tf \rVert_p \le 6 C_n (p - 1) \lVert f \rVert_p$。由于$L^2 \cap L^p$在$L^p$中是稠密的，因此可延拓至$L^p$，且延拓存在且唯一（@thm:cmpl-extension）。

对于$\frac32 < p < 3$我们再次进行插值。$T$在$L^{4/3} + L^4$上是线性的（在高度处截断$f$：若$f$成立，则两部分均属于$L^2$）；在$L^{4/3} \cap L^4$上，它位于$L^2$中，$T$的两个定义都是作用于$L^2$上的算子。由上述情形可知，$T$属于类型$(\frac43, \frac43)$且属于类型$(4, 4)$，常数为$24 C_n$。因此@thm:hip-marcinkiewicz给出常数$2 \big( \frac{p}{p - 4/3} + \frac{p}{4 - p} \big)^{1/p} \cdot 24 C_n$。该常数对这些$p$至多为$2 \cdot 12 \cdot 24 C_n$。
:::

第3部分中的常数在两端都具有正确的量级。对于$H$，块$1_{[0, 1]}$表明，当$p \to 1$时，它必须至少以$\frac{1}{p - 1}$的速率增长，因为$|H 1_{[0, 1]}| \ge \frac{1}{\pi x}$在$x > 1$和$\big( \int_1^\infty x^{-p} dx \big)^{1/p} = (p - 1)^{-1/p}$处成立。由对偶性可知，它在$p \to \infty$时至少以$p$的速率增长。

后续章节常使用带核函数的公式，用于仅在$L^p$中定义且没有紧支集的函数。

::: proposition prop:hcz-kernel-formula ($L^p$函数的核) {lean="none: new; Mathlib has no operators with singular kernels"}
设 $T$ 是一个 Calderón-Zygmund 算子，其核为 $K$。设 $1 \le p < \infty$ 且 $f \in L^p(\mathbb{R}^n)$ 在开集 $U$ 上几乎处处等于 $0$。那么对于几乎每一个 $x \in U$，积分 $\int K(x, y) f(y) \, dy$ 绝对收敛且等于 $Tf(x)$。
:::

::: proof
设 $f_i = f$，其中 $|x| \le i$ 和 $|f(x)| \le i$，其余情况为 $f_i = 0$。函数 $f_i$ 属于 $L^2$，在紧集 $\{|x| \le i\} \setminus U$ 外几乎处处为 $0$。由 @eq:hcz-off-diagonal 知，几乎每一个 $x \in U$ 满足 $Tf_i(x) = \int K(x, y) f_i(y) \, dy$ 对所有 $i$ 成立。设 $x$ 为这样的点，且令 $d > 0$ 满足 $B_d(x) \subseteq U$。函数 $y \mapsto |x - y|^{-n}$ 在 $\{|x - y| \ge d\}$ 上有界，且属于 $L^{p'}$。因此 $\int |K(x, y)| |f(y)| \, dy < \infty$ 由霍尔德不等式得出，且占优收敛给出 $Tf_i(x) \to \int K(x, y) f(y) \, dy$。另一方面 $f_i \to f$ 在 $L^p$ 中成立。所以 $Tf_i \to Tf$ 在 $L^p$ 中对 $p > 1$ 成立，且在测度意义下对 $p = 1$ 成立，存在一个子列几乎处处收敛。
:::

::: check chk:hcz-weak
1. 第1部分的证明用到一次$\int b_k \, dx = 0$。在哪里用到？如果没有它，对$k$求和会得到什么？
2. 设$T$是乘以有界函数$a$的算子。求$K$，并手动验证@thm:hcz-weak的第1部分。
3. 证明为何从$f \in L^1 \cap L^2$开始，而不是从$f \in L^1$开始？
:::
