---
title: 几乎处处的值
---

对于$f \in L^p$算子$T$在@thm:hcz-main上的作用是一个$L^p$中的极限。我们希望在几乎每一个点上取极限，为此我们需要一个对所有截断同时成立的界。设$T$为具有核$K$的Calderón-Zygmund算子。对于$f \in L^p(\mathbb{R}^n)$、$1 \le p < \infty$以及每个$x$，令
$$ T_\varepsilon f(x) = \int_{|x - y| > \varepsilon} K(x, y) f(y) \, dy , \qquad T^* f(x) = \sup_{\varepsilon > 0} |T_\varepsilon f(x)| . $$ {#eq:hcz-maximal-truncation}
该积分绝对收敛，如第4.4节。对固定的$x$，它作为$\varepsilon$的函数右连续，所以在有理数$\varepsilon$上的上确界相同，且$T^* f$是博雷尔函数。

::: pitfall
在本节中，$T^*$是最大截断。它不是$T$的伴随算子。它不是线性的，但它是次线性的。
:::

对希尔伯特变换，第3章证明了科特拉不等式$H^* f \le C (M(Hf) + Mf)$（@thm:hht-cotlar）。它在那里是从幂次为$\frac12$的形式推出的，而这里允许幂次$r < 1$。这个幂次的不等式对$f \in L^1$也有用，那里$M(Tf)$可以处处为无穷大。

::: theorem thm:hcz-cotlar (科特拉不等式) {lean="none: new; the Carleson project proves a form of it, but Mathlib does not"}
设$T$为一个卡尔德隆-齐格蒙德算子，其常数为$A$和$\delta$。

1. 设 $0 < r < 1$。存在一个仅依赖于 $n$、$\delta$ 和 $r$ 的常数 $C$，使得对 $f \in L^p(\mathbb{R}^n)$、$1 \le p < \infty$ 及每一个 $x$ 成立。
$$ T^* f(x) \le C \Big( \big( M(|Tf|^r)(x) \big)^{1/r} + A \, Mf(x) \Big) . $$ {#eq:hcz-cotlar}
2. 存在一个仅依赖于$n$和$\delta$的常数$C$，使得
$$ \lVert T^* f \rVert_p \le C A \max(p, p') \lVert f \rVert_p \quad (1 < p < \infty) , \qquad |\{T^* f > \alpha\}| \le \frac{C A}{\alpha} \lVert f \rVert_1 . $$ {#eq:hcz-maximal-bounds}
:::

思路是在点$w$附近（$x$为参考点）比较$T_\varepsilon f(x)$与$Tf$。设$f_2$为$f$中位于$B_\varepsilon(x)$外的部分。则$T_\varepsilon f(x)$是$Tf_2$在点$x$处的积分，由$K$的光滑性可知，它几乎就是$Tf_2(w)$。$f$在$x$附近的部分由其平均值控制。

::: proof
第一部分：设$f_1 = f$在$\{|x - y| \le \varepsilon\}$上，$f_1 = 0$在其他地方，且$f_2 = f - f_1$。设$B = B_{\varepsilon/2}(x)$。由@prop:hcz-kernel-formula可知，几乎每一个$w \in B$都满足$Tf_2(w) = \int K(w, y) f_2(y) \, dy$。对于$|x - y| > \varepsilon$，我们有$|x - y| > 2|x - w|$，因此@def:hcz-kernel的条件3给出
$$ |T_\varepsilon f(x) - Tf_2(w)| \le A \Big( \frac\varepsilon2 \Big)^\delta \int_{|x - y| > \varepsilon} \frac{|f(y)|}{|x - y|^{n + \delta}} \, dy \le \frac{2^n \omega_n}{2^\delta - 1} \, A \, Mf(x) . $$
最后一步将定义域分成壳层$2^k \varepsilon < |x - y| \le 2^{k+1} \varepsilon$。在这样的壳层上，积分至多为$(2^k \varepsilon)^{-n-\delta} \, \omega_n (2^{k+1} \varepsilon)^n \, Mf(x)$。函数$f_1$属于$L^1 \cap L^p$，且$T$的两个延拓在此处一致，正如我们在@thm:hcz-weak之后所见。由于$Tf_2 = Tf - Tf_1$，对几乎每一个$w \in B$可得
$$ |T_\varepsilon f(x)| \le |Tf(w)| + |Tf_1(w)| + C A \, Mf(x) . $$
取$r$次幂（该运算对$r < 1$具有次可加性），并对$w \in B$取平均。第一项至多为$M(|Tf|^r)(x)$。第二项可由@prop:hmx-kolmogorov以及$f_1 \in L^1$的弱界来控制：
$$ \frac{1}{|B|} \int_B |Tf_1|^r \, dw \le \frac{1}{1 - r} \Big( \frac{C A}{|B|} \lVert f_1 \rVert_1 \Big)^r \le \frac{1}{1 - r} \big( 2^n C A \, Mf(x) \big)^r . $$
现在取$\frac1r$次幂。常数与$\varepsilon$无关。

*第二部分。* 设$r = \frac12$和$h = |Tf|^{1/2}$。对于$p > 1$，在$L^{2p}$上的极大不等式（@ex:hip-maximal）的常数仅依赖于$n$，因为$2p \ge 2$。所以$\lVert (Mh)^2 \rVert_p = \lVert Mh \rVert_{2p}^2 \le C_n \lVert h \rVert_{2p}^2 = C_n \lVert Tf \rVert_p$。结合@eq:hcz-weak-lp和$\lVert Mf \rVert_p \le C_n p' \lVert f \rVert_p$，可得第一个界。

设$p = 1$和$N = C A \lVert f \rVert_1$，则由弱界得$|\{h > t\}| \le N t^{-2}$。由于$h \le h 1_{\{h > t\}} + t$，由@thm:ldiff-maximal-inequality可得
$$ |\{Mh > 2t\}| \le \frac{3^n}{t} \int_{\{h > t\}} h \, dx = \frac{3^n}{t} \Big( t \, |\{h > t\}| + \int_t^\infty |\{h > s\}| \, ds \Big) \le \frac{2 \cdot 3^n N}{t^2} . $$
所以$(Mh)^2$满足一个弱界，其常数为$8 \cdot 3^n N$；$Mf$也满足一个弱界，其常数为$3^n \lVert f \rVert_1$。现在@eq:hcz-cotlar给出了第二个界。
:::

对于$1 < p < \infty$，赫尔德不等式把带$r = \frac12$的@eq:hcz-cotlar化为$T^* f \le C (M(Tf) + A \, Mf)$，即第三章的形式。

::: corollary cor:hcz-pointwise (奇异积分几乎处处收敛) {lean="none: new; Mathlib has no singular integrals"}
设$K(x - y)$为一个Calderón-Zygmund核，设$K$满足@eq:hcz-cancel，且假设$\int_{\varepsilon < |x| < 1} K \, dx$在$\varepsilon \to 0$上极限存在。设$f \in L^p(\mathbb{R}^n)$满足$1 \le p < \infty$。则对几乎每一个$x$有$T_\varepsilon f(x) \to Tf(x)$。
:::

::: proof
由@thm:hcz-main，$T$是 Calderón-Zygmund 算子，且两部分的截断相同。设$\Lambda f(x)$为$|T_\varepsilon f(x) - Tf(x)|$在$\varepsilon \to 0$时的上极限。对紧支集的$h \in C^1(\mathbb{R}^n)$，由第3部分@thm:hcz-main得$\Lambda h = 0$几乎处处成立。所以$\Lambda f \le T^*(f - h) + |T(f - h)|$几乎处处成立。由@eq:hcz-maximal-bounds、@eq:hcz-main及马尔可夫不等式
$$ |\{\Lambda f > 2\alpha\}| \le \Big( \frac{C}{\alpha} \lVert f - h \rVert_p \Big)^p , $$
其中$C$与$h$无关。这样的$h$在$L^p$中是稠密的，因此对每个$\alpha > 0$，$\{\Lambda f > 2\alpha\}$都是一个零测集。
:::

所以对里斯变换而言，极限@eq:hcz-riesz-transform对几乎每个$x$都存在，对$f \in L^1$也成立。当$n = 1$时，这就是@cor:hht-pointwise。不是卷积的 Calderón-Zygmund 算子也满足界@eq:hcz-maximal-bounds，但它的截断不一定收敛。

::: check chk:hcz-truncations
1. 对于恒等式$T = I$，$T_\varepsilon$和$T^*$分别是什么？
2. 第1部分的证明中，哪一步对$r = 1$和$f \in L^1$不成立？
3. 在@cor:hcz-pointwise的假设下，证明$|Tf| \le T^* f$几乎处处成立。
:::
