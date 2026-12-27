---
title: Calderón-Zygmund 定理
---

@thm:hcz-weak从对$L^2$的限制开始。对于卷积，我们现在从核函数本身找出这个限制。设$K$是定义在$\mathbb{R}^n \setminus \{0\}$上的博雷尔函数，且$A > 0$。我们使用三个条件。
$$ |K(x)| \le A \, |x|^{-n} \qquad (x \ne 0) , $$ {#eq:hcz-size}
$$ \int_{|x| > 2|y|} |K(x - y) - K(x)| \, dx \le A \qquad (y \in \mathbb{R}^n) , $$ {#eq:hcz-smooth}
$$ \bigg| \int_{r < |x| < R} K(x) \, dx \bigg| \le A \qquad (0 < r < R) . $$ {#eq:hcz-cancel}
第一个条件控制大小，第二个是 Hörmander 条件。第三个是消去条件。由@eq:hcz-log可知，它对$|x|^{-n}$不成立；若$K$在以$0$为中心的每个球面上的平均值都是$0$，则它成立。

$K(y) f(x - y)$的积分不绝对收敛，因此我们去掉围绕$0$的一个球。对于$0 < \varepsilon < R$令
$$ T_{\varepsilon,R} f(x) = \int_{\varepsilon < |y| < R} K(y) f(x - y) \, dy , \qquad T_\varepsilon f(x) = \int_{|y| > \varepsilon} K(y) f(x - y) \, dy . $$ {#eq:hcz-truncation}
这些是与 $K$ 的卷积截断。$T_{\varepsilon,R}$ 的核包含在 $L^1$ 中，因此 $T_{\varepsilon,R}$ 将每个 $L^p$ 映射到自身。杨不等式给出的范数增长类似于 $\log \frac R\varepsilon$。对于 $f \in L^p$ 与 $1 \le p < \infty$，$T_\varepsilon f(x)$ 在每个 $x$ 上绝对收敛，这是由霍尔德不等式得出的，因为 $|y|^{-n} 1_{\{|y| > \varepsilon\}}$ 有界且属于 $L^{p'}$。

## $L^2$的上界

一次切割会使核发生跳跃。这次跳跃仅消耗一个常数，因为它位于半径比有界的各种壳层中。

::: lemma lem:hcz-truncated (截断核函数) {lean="none: new; Mathlib has no conditions on singular kernels"}
设$K$满足@eq:hcz-size和@eq:hcz-smooth，并设$k = K 1_{\{\varepsilon < |x| < R\}}$，其中$0 < \varepsilon < R$。则
$$ \int_{|x| > 2|y|} |k(x - y) - k(x)| \, dx \le (1 + 2 n \omega_n \log 3) \, A \qquad (y \in \mathbb{R}^n) . $$
:::

::: proof
设$|x| > 2|y|$，因此$\frac12 |x| < |x - y| < \frac32 |x|$。若$x$和$x - y$均位于壳层$S = \{\varepsilon < |x| < R\}$内，则被积函数为$|K(x - y) - K(x)|$，这些$x$最多贡献$A$。若两者均不在$S$中，则被积函数为$0$。

只让$x$在$S$中。则$|x - y| \le \varepsilon$或$|x - y| \ge R$，所以$\varepsilon < |x| < 2 \varepsilon$或$\frac23 R < |x| < R$。由@eq:hcz-size和@eq:hcz-log可知，这些$x$的贡献至多为$A n \omega_n (\log 2 + \log \frac32) = A n \omega_n \log 3$。只让$w = x - y$在$S$中。则$|x| \le \varepsilon$或$|x| \ge R$，所以$\varepsilon < |w| < \frac32 \varepsilon$或$\frac12 R < |w| < R$。其贡献再次至多为$A n \omega_n \log 3$。
:::

::: lemma lem:hcz-l2 ($L^2$的截断) {lean="none: new; Mathlib has no singular integrals"}
设$K$满足@eq:hcz-size、@eq:hcz-smooth和@eq:hcz-cancel。则对所有$0 < \varepsilon < R$和$\xi \in \mathbb{R}^n$
$$ \bigg| \int_{\varepsilon < |x| < R} K(x) \, e^{-2\pi i x \cdot \xi} \, dx \bigg| \le C_n A . $$ {#eq:hcz-l2}
所以对所有$f \in L^2(\mathbb{R}^n)$，$\lVert T_{\varepsilon,R} f \rVert_2 \le C_n A \lVert f \rVert_2$。
:::

证明是@exr:hcz-l2。积分在$|x| = \frac{1}{|\xi|}$处切开，即波的一个周期的长度。当$|x|$较小时，波几乎为$1$，适用@eq:hcz-cancel。当$|x|$较大时，平移$z = \frac{\xi}{2|\xi|^2}$会改变波的符号。因此，该积分等于含$k(x) - k(x - z)$的积分的一半，而@lem:hcz-truncated给出它的界。条件@eq:hcz-size控制$|x|$较小时的误差，也控制平移后剩余的部分。

$L^2$上的界由 Plancherel 定理得出，因为$T_{\varepsilon,R}$有乘子@eq:hcz-l2。条件@eq:hcz-cancel也是必要的。它的积分是此乘子在$\xi = 0$处的值，所以其绝对值不超过$T_{\varepsilon,R}$在$L^2$上的范数（@exr:fpde-multiplier-norm）。

## 定理

::: theorem thm:hcz-main (Calderón-Zygmund 定理) {lean="none: new; the Carleson project bounds truncated operators, but Mathlib has no singular integrals"}
设$K$是$\mathbb{R}^n \setminus \{0\}$上的 Borel 函数，它满足@eq:hcz-size、@eq:hcz-smooth和@eq:hcz-cancel，常数为$A$。

1. 对于所有 $\varepsilon > 0$、$\alpha > 0$ 和 $1 < p < \infty$，
$$ \lVert T_\varepsilon f \rVert_p \le C_n \, A \max(p, p') \, \lVert f \rVert_p \quad (f \in L^p) , \qquad |\{|T_\varepsilon f| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1 \quad (f \in L^1) . $$ {#eq:hcz-main}
同样的界对$0 < \varepsilon < R$的$T_{\varepsilon,R}$成立。
2. 假设极限$L = \lim_{\varepsilon \to 0} \int_{\varepsilon < |x| < 1} K(x) \, dx$存在。则对所有$1 \le p < \infty$的$L^p(\mathbb{R}^n)$的和，存在一个线性算子$T$，使得$T_\varepsilon f \to Tf$在$L^p$中成立（对$f \in L^p$、$1 < p < \infty$），并且对$f \in L^1$几乎处处成立$T_\varepsilon f \to Tf$。它满足界@eq:hcz-main。
3. 在第2部分的条件下，$T$在对角线外有核$K(x - y)$，且对$h \in \mathbb{R}^n$有$T(f(\cdot - h))(x) = (Tf)(x - h)$。对紧支集的$f \in C^1(\mathbb{R}^n)$，$T_\varepsilon f(x)$在每个$x$处收敛，且关于$x$一致收敛。
:::

::: proof
第一部分，运算子$T_{\varepsilon,R}$的核为$k(x - y)$，具有$k = K 1_{\{\varepsilon < |x| < R\}}$，且有界。由@lem:hcz-truncated和@lem:hcz-l2可知，@thm:hcz-weak的假设成立，常数为$C_n A$。核$k(y - x)$属于函数$k(-x)$，该函数满足相同的条件，因此该定理的第3部分也适用。由杨不等式可知，$T_{\varepsilon,R}$在每个$L^p$、$1 \le p < \infty$上连续。因此，它正是@thm:hcz-weak所指的延拓，且其界为@eq:hcz-main。

对于$f \in L^p$和$R \to \infty$，在每个$x$处有$T_{\varepsilon,R} f(x) \to T_\varepsilon f(x)$。把Fatou引理用于$|T_{\varepsilon,R} f|^p$，得到$T_\varepsilon$的强界。在满足$|T_\varepsilon f(x)| > \alpha$的点，对所有充分大的$R$有$|T_{\varepsilon,R} f(x)| > \alpha$。因此，把Fatou引理用于指示函数，就得到弱界。

第二部分，好的函数。设$f \in C^1(\mathbb{R}^n)$具有紧支集，且设$0 < \varepsilon < 1$。则
$$ T_\varepsilon f(x) = \int_{|y| \ge 1} K(y) f(x - y) \, dy + \int_{\varepsilon < |y| < 1} K(y) \big( f(x - y) - f(x) \big) \, dy + f(x) \int_{\varepsilon < |y| < 1} K(y) \, dy . $$ {#eq:hcz-three-parts}
在第二个积分中，被积函数至多为$A \sup |\nabla f| \, |y|^{1-n}$，它在$\{|y| < 1\}$上可积。因此当$\varepsilon \to 0$时，第二项和第三项一致收敛，且对$x$一致。若$x$到$f$的支集的距离至少为$1$，则它们为$0$。因此$T_\varepsilon f$在每个$x$处收敛，且对$x$一致收敛，而差$T_\varepsilon f - T_{\varepsilon'} f$在每个$L^p$（其中$1 \le p \le \infty$）中趋于$0$。设$Tf$为极限。由@eq:hcz-main及Fatou引理，$Tf$满足相同的界。

第二部分，所有函数。设$1 < p < \infty$、$f \in L^p$和$s > 0$。由@prop:lsp-mollify和@thm:lsp-dense可知，存在具有紧支集的函数$h \in C^1$，且满足$\lVert f - h \rVert_p < s$。则
$$ \lVert T_\varepsilon f - T_{\varepsilon'} f \rVert_p \le 2 C_n A \max(p, p') \, s + \lVert T_\varepsilon h - T_{\varepsilon'} h \rVert_p . $$
所以$T_\varepsilon f$是$L^p$中的柯西族，在$L^p$中有极限$Tf$。这个界也成立。

对于$p = 1$，算子$T$在$L^1 \cap L^2$上满足弱估计：若$f$在该空间中且$T_\varepsilon f \to Tf$属于$L^2$，则存在一个子列几乎处处收敛，我们像之前一样使用Fatou引理。由@lem:hcz-extension可知，它可延拓至$L^1$。对于$f \in L^1$，$s > 0$和$h$如上，其中$\lVert f - h \rVert_1 < s$，使$|T_\varepsilon f - Tf| > 3\alpha$成立的集合的测度至多为
$$ |\{|T_\varepsilon (f - h)| > \alpha\}| + |\{|T_\varepsilon h - Th| > \alpha\}| + |\{|T(h - f)| > \alpha\}| \le \frac{2 C_n A}{\alpha} s + |\{|T_\varepsilon h - Th| > \alpha\}| . $$
当$\varepsilon \to 0$时，最后一项趋于$0$。因此$T_\varepsilon f \to Tf$依测度成立。设$f = \sum_j f_j$是有限多个$L^{p_j}$中函数的和，令$Tf = \sum_j Tf_j$。它在每个有限测度集上是$T_\varepsilon f = \sum_j T_\varepsilon f_j$依测度的极限，因此与$f_j$的选择无关。

第三部分。设$f \in L^2$在紧集$E$外为$0$，并设$x \notin E$。对每个小于$x$到$E$的距离的$\varepsilon$，有$T_\varepsilon f(x) = \int K(x - y) f(y) \, dy$。$T_\varepsilon f$的一个子列几乎处处收敛于$Tf$，由此得到@eq:hcz-off-diagonal。每个$T_\varepsilon$都与平移可交换，因此$T$也与平移可交换。
:::

这是**Calderón-Zygmund定理**。运算子$T_\varepsilon$和$T$称为奇异积分。如果$K(x - y)$是Calderón-Zygmund核，则由@eq:hcz-kernel-hormander可知，@eq:hcz-size和@eq:hcz-smooth以更大的常数成立。因此，这样的$K$若满足@eq:hcz-cancel并有极限$L$，就给出一个Calderón-Zygmund运算子。

对于$n = 1$和$K(x) = \frac{1}{\pi x}$，@eq:hcz-cancel中的积分为$0$。这里$T = H$：两者在$L^2$上连续；且对紧支集的$f \in C^1(\mathbb{R})$，两者在几乎每个$x$处都是$T_\varepsilon f(x)$的极限（@prop:plch-principal-value）。因此再次得到M. Riesz定理（@thm:hht-riesz），而无需使用解析函数。我们还需要这一点：
$$ H_\varepsilon f(x) = \frac1\pi \int_{|y| > \varepsilon} \frac{f(x - y)}{y} \, dy \ \to \ Hf \quad \text{in } L^p(\mathbb{R}) , \qquad \lVert H_\varepsilon f \rVert_p \le h_p \lVert f \rVert_p , $$ {#eq:hcz-hilbert}
对于$1 < p < \infty$，存在一个与$\varepsilon$和$f$无关的常数$h_p$。

## 当截断不收敛

@eq:hcz-cancel并不表示这些积分有极限。

::: example ex:hcz-imaginary-power (虚数幂)
设$s \ne 0$为实数，且在$\mathbb{R}^n$上$K(x) = |x|^{-n + is}$。则$|K(x)| = |x|^{-n}$和$|\nabla K(x)| = |{-n} + is| \, |x|^{-n-1}$，所以前两个条件成立（@exr:hcz-gradient）。用极坐标计算，
$$ \int_{r < |x| < R} |x|^{-n + is} \, dx = n \omega_n \int_r^R t^{is - 1} \, dt = \frac{n \omega_n}{is} \big( R^{is} - r^{is} \big) . $$ {#eq:hcz-imaginary}
它的绝对值至多为$\frac{2 n \omega_n}{|s|}$。因此截断在每个$L^p$（$1 < p < \infty$）上有界。但当$\varepsilon \to 0$时，$\varepsilon^{is} = e^{is \log \varepsilon}$绕单位圆旋转，没有极限。在@eq:hcz-three-parts中，最后一项为$\frac{n \omega_n}{is} (1 - \varepsilon^{is}) f(x)$，另外两项收敛。因此对紧支集的$f \in C^1(\mathbb{R}^n)$，没有$f(x) \ne 0$的$x$能使$T_\varepsilon f(x)$收敛：它趋近于半径$\frac{n \omega_n}{|s|} |f(x)|$的圆并在圆上转动。@fig:hcz-truncations显示了这一点。
:::

::: figure fig:hcz-truncations {fig=n13-hcz-truncations width=0.95}
截断$T_\varepsilon f(0) = \int_{\varepsilon < |y| < 1} |y|^{-1 + is} dy$在$n = 1$、$s = 1$和$f = 1_{[-1, 1]}$下。左图：实部（实线）与虚部（虚线）随$\log \frac1\varepsilon$变化，两者周期均为$2\pi$。右图：同样的取值在复平面上，位于以$-2i$为圆心、$2$为半径的圆上。四个点分别在$\log \frac1\varepsilon = 0$、$\frac\pi2$、$\pi$和$\frac{3\pi}{2}$处，之后取值重复。
:::

对于这样的核，仍可选一个序列$\varepsilon_j \to 0$，使截断沿它收敛（@exr:hcz-sequence）。不同的序列可给出不同的算子，它们的差是恒等算子的倍数。

::: check chk:hcz-main
1. 对$|x|^{-n}$，三个条件中哪一个不成立？对$|x|^{-n} \sin |x|$又是哪一个？
2. 设$K$满足三个条件，常数为$A$。证明对每个$t > 0$，$K_t(x) = t^{-n} K(x / t)$也满足这些条件。
3. 设 $K(-x) = -K(x)$。证明 @eq:hcz-cancel 成立，并且 $L = 0$。
:::
