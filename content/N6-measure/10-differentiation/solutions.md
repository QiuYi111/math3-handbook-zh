---
title: 答案与解法
---

## 自我检测

::: answer chk:ldiff-averages
1. $A_r f(x) = \frac{1}{2r} \int_{x - r}^{x + r} y^2 \, dy = x^2 + \frac{r^2}{3}$.
2. 半平面恰好包含圆盘 $B(0, r)$ 的一半，所以对每个 $r$ 都有 $A_r f(0) = \frac12$，而 $f(0) = 1$。
3. 是的。它在$\{ |x| \ge 1 \}$和$\int_{-1}^{1} |x|^{-1/2} \, dx = 4$上是有界的。因此它在每个有界集合上的积分都是有限的。
:::

::: answer chk:ldiff-vitali-lemma
1. 半径分别是 $1.5$、$1$ 和 $0.5$，所以顺序是 $(1, 4)$、$(0, 2)$、$(3.5, 4.5)$。它选取 $(1, 4)$，另外两个都与它相交。然后 $3B = (-2, 7)$ 包含并集 $(0, 4.5)$，并且 $4.5 \le 3 \cdot 3 = 9$。
2. 取$I = (0, 1)$和$J = (0, 10)$。若$I$在前，则$J$与$I$相交而未被选取，但$J$不在$3I = (-1, 2)$中。
:::

::: answer chk:ldiff-maximal
1. $B(3, 3) = (0, 6)$ 把 $[0, 1]$ 抬升到点 $0$，因此 $f$ 在该区间上的平均值是 $\frac16$。所以是 $Mf(3) \ge \frac16$。
2. 由@prop:ldiff-continuous-averages，当 $r \to 0$ 时，有 $A_r |f|(x) \to |f(x)|$，且对每个 $r$ 都有 $Mf(x) \ge A_r |f|(x)$。
3. 在中间点时，窗口 $k = 0$ 给出 $3$。在两端时，窗口 $k = 1$ 给出 $\frac33 = 1$，更大的窗口给出 $\frac{3}{2k + 1} \le 1$。所以 $Ma = (1, 3, 1)$。
:::

::: answer chk:ldiff-theorem
1. 除$0$和$1$外的每一个点。在其他点附近，$f$是常数。在$0$和$1$处，当 $r \le 1$ 时，$|f - f(x)|$在$B(x, r)$上的平均值是$\frac12$。
2. 否：$f(0) = 1$，且对几乎每一个$y$有$|f(y) - 1| = 1$，因此均值为$1$。对于函数$0$，点$0$是勒贝格点。
3. $g$的连续性通过@eq:ldiff-average-error给出$\Omega g = 0$。范数$\lVert h \rVert_1$很小时，由@thm:ldiff-maximal-inequality和@prop:lint-markov可知集合$\{ Mh > \alpha \}$和$\{ |h| > \alpha \}$也很小。
:::

::: answer chk:ldiff-nicely
1. 是的。区间$(x + h, x + 2h)$包含于$B(x, 2h)$，其长度$h$是球$4h$长度的$\frac14$。所以 $r = 2h$ 且 $\kappa = \frac14$。
2. 是的，两者都成立。对于$B(x, h^2)$，取$r = h^2$和$\kappa = 1$。圆盘$B(x + (h, 0), h)$包含在$B(x, 2h)$内，其面积是圆盘$B(x, 2h)$面积的$\frac14$，所以 $\kappa = \frac14$。
:::

::: answer chk:ldiff-ftc
1. $F(x) = \min(x, \frac12)$。于是，在每个$x \in (0, 1)$处都有$F'(x) = f(x)$，但在$\frac12$除外；$F$在这些点上没有导数。这些点是$f$在$(0, 1)$中的勒贝格点。
2. 在一个区间上，$k = 1$，定义说明绝对连续函数是连续的。
3. 否。利普希茨函数是绝对连续的，而$c$不是（@prop:ldiff-cantor）。例如，$c$在$[0, 3^{-j}]$上增加了$2^{-j}$，且$(3/2)^j \to \infty$。
:::

::: answer chk:ldiff-monotone
1. 对每个 $x \ne \frac12$ 都有 $F' = 0$。所以 $\int_0^1 F' = 0 < 1 = F(1) - F(0)$。
2. $F' = 1 + c' = 1$ 几乎处处成立，所以 $\int_0^1 F' = 1$，而 $F(1) - F(0) = 2$。
3. 第一部分需要一个有限的球族。为了得到它，@thm:ldiff-maximal-inequality的证明在可测集内取一个紧集。但我们尚未知道$F_\alpha$是可测的。第二部分则取整个无限球族，并直接对外测度$m^*(F_\alpha)$进行界定。
:::

## 练习题

::: solution exr:ldiff-indicator-maximal
对$0 < x < 1$，以$x$为中心的球都在$[0, 1]$中，所以$Mf(x) = 1$，这是最大值。设$x \le 0$，$s = |x|$。当$r \le s$时，在$(x - r, x + r)$上的平均值为$0$。当$s \le r \le s + 1$时，平均值为$\frac{r - s}{2r}$，它随$r$增大。当$r \ge s + 1$时，平均值为$\frac{1}{2r}$，它是递减的。所以$Mf(x) = \frac{1}{2(1 + s)}$。情形$x \ge 1$由关于$\frac12$的对称性同理可得，所以
$$ Mf(x) = 1 \text{ on } (0, 1) , \qquad Mf(x) = \frac{1}{1 + |2x - 1|} \text{ otherwise} . $$
在$0$和$1$处，值为$\frac12$，尽管那里$f = 1$。集合$\{ Mf > \alpha \}$在$\alpha \ge 1$时为空集，在$\frac12 \le \alpha < 1$时为$(0, 1)$，在$\alpha < \frac12$时为开区间$|2x - 1| < \frac1\alpha - 1$。所以$Mf$是下半连续的。由于$x \le -1$时$Mf(x) \ge \frac{1}{4|x|}$成立，所以$Mf$不可积。
:::

::: solution exr:ldiff-step-points
令$c_0 = c_{k+1} = 0$，则在$t_i$附近，$t_i$左侧$f = c_i$，在$t_i$处及其右侧$f = c_{i+1}$。不属于$t_0, \dots, t_k$的每个点都有邻域，使$f$在其上为常值，所以它是勒贝格点。在$t_i$处，对小的$r$，$|f - f(t_i)|$在$B(t_i, r)$上的平均值为$\frac12 |c_i - c_{i+1}|$。所以$t_i$是勒贝格点，当且仅当$c_i = c_{i+1}$。
:::

::: solution exr:ldiff-square-corner
设$r < \frac12$。在角点处，$E \cap B(x, r)$是圆盘的四分之一，所以比值为$\frac14$。在$(\frac12, 0)$处，是圆盘的一半，所以比值为$\frac12$。
:::

::: solution exr:ldiff-sqrt
函数$f(t) = \frac{1}{2\sqrt{t}}$属于$L^1[0, 1]$，积分为$1$，且$\sqrt{x} = \int_0^x f$。这种形式的积分是绝对连续的。但当$h \to 0$时，$\frac{\sqrt{h} - \sqrt{0}}{h} = h^{-1/2}$趋于$\infty$，所以不存在利普希茨常数成立。
:::

::: solution exr:ldiff-maximal-log
对$0 < y < 1$，$-\frac{1}{\log t}$的导数是$\frac{1}{t \log^2 t}$，所以对$y \le \frac12$有$\int_0^y f = \frac{1}{|\log y|}$。特别地$\lVert f \rVert_1 = \frac{1}{\log 2}$。对$0 < x < \frac14$，球$B(x, x) = (0, 2x)$给出
$$ Mf(x) \ge \frac{1}{2x} \int_0^{2x} f = \frac{1}{2x \lvert \log 2x \rvert} \ge \frac{1}{2x \lvert \log x \rvert} , $$
因为$|\log 2x| = |\log x| - \log 2$。$\frac{1}{2x |\log x|}$在$(0, \frac14)$上的积分是无穷大，因为$-\frac12 \log |\log x|$是一个原函数，且当$x \to 0$时它趋于$-\infty$。所以$Mf$在有界集$(0, \frac14)$上不可积。
:::

::: solution exr:ldiff-two-indicators
该函数关于$\frac32$对称。在$\frac32$处，半径为$r$的球包含质量$0$（当$r \le \frac12$），质量$2(r - \frac12)$（当$\frac12 \le r \le \frac32$），以及质量$2$（对更大的$r$）。平均值$\frac{r - 1/2}{r}$递增，到$r = \frac32$时达到$\frac23$，之后$\frac1r$递减。所以$Mf(\frac32) = \frac23$。

设$x \ge 3$。只触及$[2, 3]$的最佳球是$B(x, x - 2)$，平均值为$\frac{1}{2(x - 2)}$。同时触及两个区间的最佳球是$B(x, x)$，平均值为$\frac1x$。包含某个区间一部分的球，可以扩大到包含整个区间，且平均值更大。所以
$$ Mf(x) = \max\Big( \frac{1}{2(x - 2)}, \frac1x \Big) , $$
它在$[3, 4]$上等于$\frac{1}{2(x - 2)}$，在$x \ge 4$上等于$\frac1x$。在$[0, 3]$上，有$Mf \ge \frac12$。所以对$\alpha \le \frac14$，$\{ Mf > \alpha \} = (3 - \frac1\alpha, \frac1\alpha)$，长度为$\frac2\alpha - 3$。@thm:ldiff-maximal-inequality的界是$\frac{3}{\alpha} \lVert f \rVert_1 = \frac6\alpha$，约大三倍。
:::

::: solution exr:ldiff-window-average
我们有$\varphi_\varepsilon(x - y) = \frac{1}{2\varepsilon}$用于$|x - y| \le \varepsilon$，否则为$0$。所以
$$ f * \varphi_\varepsilon(x) = \frac{1}{2\varepsilon} \int_{x - \varepsilon}^{x + \varepsilon} f(y) \, dy = A_\varepsilon f(x) , $$
因为两个端点构成零测集。对$f = \mathbf{1}_{[0, 1]}$和$\varepsilon \le 1$，$f * \varphi_\varepsilon(0) = \frac12$，所以极限为$\frac12 \ne f(0)$。
:::

::: solution exr:ldiff-ac-bv
取 $\delta$ 作为 $\varepsilon = 1$，将 $[a, b]$ 分成 $j$ 个长度小于 $\delta$ 的区间。设 $P$ 为一个划分，并将其 $j - 1$ 个分割点加入其中。这不会使 $V(F, P)$ 变小。新划分中位于一个 $j$ 区间内的各部分互不相交，总长度小于 $\delta$，因此它们的和小于 $1$。所以 $V(F, P) < j$，且 $V_a^b(F) \le j$。

函数$\mathbf{1}_{[1/2, 1]}$在$[0, 1]$上的变差为$1$，但它不连续，所以不是绝对连续的。
:::

::: solution exr:ldiff-half-density
假设$m(E) > 0$。由@thm:ldiff-density，$E$的几乎每个点都是$E$的密度点，所以存在这样的点$x$。于是$m(E \cap (x - r, x + r)) / 2r \to 1$，所以对小$r$，该比值大于$\frac12$。这与假设矛盾，因此$m(E) = 0$。
:::

::: solution exr:ldiff-jump-derivative
函数$J$递增且右连续，且$J(x) \le \sum_k d_k$。其勒贝格-斯蒂尔杰斯测度$\mu_J$在每个$x_k$处给质量$d_k$，因为它给$(s, t]$质量$\sum_{s < x_k \le t} d_k$。测度$\mu_J$集中在可数集$\{ x_1, x_2, \dots \}$上，而该集是零测集，所以$\mu_J \perp m$，且在@prop:ldiff-measure-derivative中$g = 0$。区间$(x, x + h]$和$(x - h, x]$良好地缩减到$x$，且$\mu_J$分别给它们质量$J(x + h) - J(x)$和$J(x) - J(x - h)$。所以对几乎每个$x$，两个单侧差商都趋于$0$，且$J'(x) = 0$。
:::

::: solution exr:ldiff-vitali-proof
设$R$为这些半径的上确界，对$j \ge 0$，令$\mathcal{F}_j$为半径在$(2^{-j-1} R, 2^{-j} R]$中的$\mathcal{F}$中球的集合。由佐恩引理，设$\mathcal{G}_0$是$\mathcal{F}_0$的一个极大不相交子族。对$j \ge 1$，设$\mathcal{G}_j$是$\mathcal{F}_j$中不与$\mathcal{G}_0 \cup \dots \cup \mathcal{G}_{j-1}$的任何球相交的球构成的极大不相交子族。令$\mathcal{G}$为所有$\mathcal{G}_j$的并集。它们的球两两不相交。

设$B = B(x, r)$属于$\mathcal{F}_j$。若$B$不与$\mathcal{G}_0 \cup \dots \cup \mathcal{G}_j$的任何球相交，就可以把它加入$\mathcal{G}_j$。所以$B$与$\mathcal{G}_i$中的某个球$B' = B(x', r')$相交，且$i \le j$成立。于是$r' > 2^{-i-1} R \ge 2^{-j-1} R \ge \frac{r}{2}$，所以$r \le 2r'$。点$y \in B$满足$|y - x'| < 2r + r' \le 5r'$，所以$B \subseteq 5B'$。

不相交的球包含具有有理坐标的不同点，所以$\mathcal{G}$是可数的。
:::

::: solution exr:ldiff-dyadic-maximal
集合$\{ M_d f > \alpha \}$是满足$\frac{1}{m(Q)} \int_Q |f| > \alpha$的二进区间$Q$的并集。这样的$Q$满足$m(Q) < \lVert f \rVert_1 / \alpha$。包含给定$Q$的二进区间构成一条长度成倍的链，所以其中只有有限多个具有这一性质，且$Q$位于其中最大的一个里。两个二进区间要么不相交，要么一个包含另一个。所以最大的区间$Q_1, Q_2, \dots$两两不相交，并且覆盖该集合。于是
$$ m\{ M_d f > \alpha \} = \sum_j m(Q_j) \le \sum_j \frac{1}{\alpha} \int_{Q_j} |f| \le \frac{1}{\alpha} \lVert f \rVert_1 . $$
:::

::: solution exr:ldiff-lp-points
对每个有理数$q$，$|f - q|^p \le 2^{p-1} (|f|^p + |q|^p)$是局部可积的。由@thm:ldiff-lebesgue-differentiation，存在零测集$Z_q$，在它之外$A_r(|f - q|^p)(x) \to |f(x) - q|^p$。所有$Z_q$的并集$Z$是零测集。设$x \notin Z$和$\varepsilon > 0$，取有理数$q$使$|f(x) - q| < \varepsilon$成立。在$B(x, r)$上，以测度$m / m(B(x, r))$计，@thm:lsp-minkowski给出
$$ \big( A_r(|f - f(x)|^p)(x) \big)^{1/p} \le \big( A_r(|f - q|^p)(x) \big)^{1/p} + |q - f(x)| . $$
当$r \to 0$时，右边趋于$2 |f(x) - q| < 2\varepsilon$。所以左边趋于$0$。
:::

::: solution exr:ldiff-ftc-proof
由@thm:ldiff-ftc，$F(t) - F(s) = \int_s^t F'$。对于一个划分$P$，
$$ V(F, P) = \sum_i \Big| \int_{x_{i-1}}^{x_i} F' \Big| \le \int_a^b |F'| , $$
所以$V_a^b(F) \le \int_a^b |F'|$。@thm:ldiff-ftc的证明表明变差函数$v$是绝对连续的，且递增。所以$v(b) - v(a) = \int_a^b v'$，其中$v(a) = 0$和$v(b) = V_a^b(F)$。对$h > 0$，$[a, x + h]$的划分$\{ a, x, x + h \}$给出$|F(x + h) - F(x)| \le v(x + h) - v(x)$。所以在两个导数都存在处$|F'(x)| \le v'(x)$，而这是几乎处处成立的。于是$\int_a^b |F'| \le \int_a^b v' = V_a^b(F)$。
:::

::: solution exr:ldiff-hardylittlewood1930
设$G(x) = \int_0^x |f| - \alpha x$，它是连续函数，其中积分对$x < 0$带符号。点$x$满足$M^+ f(x) > \alpha$，当且仅当对某个$y > x$有$G(y) > G(x)$。设$O$为这些点的集合。它是开集，因为$G$连续。

当$x \to \infty$时，$G(x) \le \lVert f \rVert_1 - \alpha x \to -\infty$；当$x \to -\infty$时，$G(x) \ge \alpha |x| - \lVert f \rVert_1 \to \infty$。设$(a, b)$是$O$中尽可能大的连通部分。若$b = \infty$，取$x > a$及点$z \ge x$，使$G$在$[x, \infty)$上最大。则$z \in O$，矛盾。所以$b$有限，且$b \notin O$，即对所有$y > b$有$G(y) \le G(b)$。

这是升日引理：$G \le G(b)$在$(a, b)$上。假设$G(x) > G(b)$对某个$x \in (a, b)$成立，设$z$是$G$在$[x, b]$上的最大值点。则$z < b$且$z \in O$，所以存在某个$y > z$使得$G(y) > G(z) \ge G(x) > G(b)$。于是$y > b$，这不可能。

由于在$-\infty$处$G \to \infty$，所以$a$有限。于是$a \notin O$给出$G(b) \le G(a)$，连续性给出$G(a) \le G(b)$。所以$G(a) = G(b)$，即$\int_a^b |f| = \alpha (b - a)$。对$O$的不相交部分$(a_k, b_k)$求和，
$$ m\{ M^+ f > \alpha \} = \sum_k (b_k - a_k) = \frac{1}{\alpha} \sum_k \int_{a_k}^{b_k} |f| \le \frac{1}{\alpha} \lVert f \rVert_1 . $$
:::

::: solution exr:ldiff-vitali1908
设$U$为一个有界开区间，包含$E$。位于$U$内的$\mathcal{V}$的区间仍构成$E$的一个维塔利覆盖，因此我们仅使用这些区间。选取$I_1$。若已选定的$I_1, \dots, I_k$未能覆盖$E$，令$s_k$为与它们均不相交的$\mathcal{V}$区间长度的上确界。位于$E$且在闭集$I_1 \cup \dots \cup I_k$之外的点必属于这样的区间，故$0 < s_k \le m(U)$。在这些区间中选取$I_{k+1}$，其长度大于$\frac12 s_k$。若该选择过程终止，则$E$已被覆盖。否则，这些$I_k$互不相交且位于$U$内，故$\sum_k m(I_k) \le m(U)$，且$m(I_k) \to 0$。

固定 $j$，让 $x \in E$在 $I_1 \cup \dots \cup I_j$之外。存在 $I \in \mathcal{V}$，它包含 $x$且不与任何 $I_1, \dots, I_j$相交。若 $I$不与任何 $I_k$相交，则对每一个 $k$都有 $m(I) \le s_k < 2 m(I_{k+1})$，从而得到 $m(I) = 0$，这不可能。设 $k > j$是满足 $I \cap I_k \ne \emptyset$的第一个下标。则 $I$不与任何 $I_1, \dots, I_{k-1}$相交，因此有 $m(I) \le s_{k-1} < 2 m(I_k)$。一个与 $I_k$相交且长度小于两倍的区间，位于 $5 I_k$内，即以相同中心、长度为 $5$倍的区间中。所以
$$ m^*\Big( E \setminus \bigcup_k I_k \Big) \le \sum_{k > j} 5 \, m(I_k) , $$
当$j \to \infty$趋近于某值时，它趋向于$0$。
:::

::: solution exr:ldiff-compute
该序列有$13$个 1，因此$\sum_j |a_j| = 13$，且没有两个 1 相邻。计数如下：

| $\alpha$ | $\#\{ Ma > \alpha \}$ | $\frac{3}{\alpha} \sum_j \lvert a_j \rvert$ |
| --- | --- | --- |
| $0.05$ | $255$ | $780$ |
| $0.1$ | $119$ | $390$ |
| $0.25$ | $39$ | $156$ |
| $0.5$ | $13$ | $78$ |

在$j$处有一个单独的 1 时得到$Ma(i) \ge \frac{1}{2|i - j| + 1}$，当没有其他 1 靠近时取等号。对于$\alpha = \frac12$，只有$13$个 1 被计入；对于$\alpha = \frac14$，每个 1 加上其$2$个邻点，$3 \cdot 13 = 39$。对于$\alpha = 0.1$，距离$|i - j| \le 4$给出$9 \cdot 13 = 117$个点。从$0$开始计数，位于$245$和$253$的 1 共享点$249$。位于$879$和$891$的 1 加入它们范围之间的$3$个点，因为$\frac{2}{13} > 0.1$。所以总数为$119$。
:::

::: solution exr:ldiff-lean
由`MeasureTheory.setAverage_const`，常数在有限正测度集合上的平均值`⨍ x in s, c`就是该常数。我们用 Lean 4.36.0 和 Mathlib 验证了这一点。

```lean
import Mathlib.MeasureTheory.Integral.Average
import Mathlib.MeasureTheory.Covering.Differentiation
import Mathlib.MeasureTheory.Measure.Lebesgue.Basic

open MeasureTheory

theorem average_const_ball (x : ℝ) {r : ℝ} (hr : 0 < r) (c : ℝ) :
    ⨍ _ in Metric.ball x r, c = c :=
  setAverage_const (Metric.measure_ball_pos volume x hr).ne' measure_ball_lt_top.ne c

#check @VitaliFamily.ae_tendsto_average
```

`#check` 打印出关于维塔利族`v`的定理，Mathlib 把这种选择称为围绕每个点的一组集合，它们收缩到该点并具有覆盖性质。如果`f`是局部可积的，那么对几乎每一个`x`，平均值`⨍ y in a, f y ∂μ`沿着`v.filterAt x`趋于`f x`。
:::
