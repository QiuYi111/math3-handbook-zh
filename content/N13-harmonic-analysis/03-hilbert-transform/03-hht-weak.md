---
title: 弱界
---

可积函数的变换在$L^1$中没有统一的上界，即使在有界集合上也是如此。设$f(y) = \frac{1}{y \log^2 y}$在$(0, \frac12)$上成立，其余地方为$f = 0$。则$\int_0^x f \, dy = \frac{1}{|\log x|}$对$0 < x < \frac12$成立，因此$f \in L^1$。设$f_\delta = f$在$(\delta, \frac12)$上成立，其余地方为$f_\delta = 0$。这些函数属于$L^1 \cap L^2$，且@lem:hht-away对$\delta < x < \frac12$成立。
$$ |H f_\delta(-x)| = \frac1\pi \int_\delta^{1/2} \frac{f(y)}{x + y} \, dy \ge \frac{1}{2 \pi x} \int_\delta^x f(y) \, dy = \frac{1}{2 \pi x} \Big( \frac{1}{|\log x|} - \frac{1}{|\log \delta|} \Big) . $$ {#eq:hht-not-integrable}
对于$\delta \to 0$，右边增加到$\frac{1}{2 \pi x |\log x|}$，在$0$附近不可积。因此，$|H f_\delta|$在$(-\frac12, 0)$上的积分趋于$\infty$，而$\lVert f_\delta \rVert_1 \le \lVert f \rVert_1$。在$p = 1$处，我们寻求弱$L^1$（@def:hmx-weak-lp）中的有界性。首先需要考虑核在支撑集外的情况。

::: lemma lem:hht-away (远离支撑集的取值) {lean="none: Mathlib has no Hilbert transform"}
设$1 < p < \infty$，设$f \in L^p(\mathbb{R})$，且设$f = 0$几乎处处在开集$J$上成立。则
$$ Hf(x) = \frac1\pi \int_{\mathbb{R}} \frac{f(y)}{x - y} \, dy \qquad \text{for almost every } x \in J . $$ {#eq:hht-away}
该积分对每一个$x \in J$都绝对收敛。
:::

::: proof
设$x \in J$，且设$(x - \delta, x + \delta) \subseteq J$。在集合$|x - y| \ge \delta$上，函数$\frac{1}{x - y}$属于$L^{p'}$。因此，由霍尔德不等式可知该积分收敛，且在$f$关于$L^p$连续。

先看$f \in L^1 \cap L^2$。对于$\varepsilon < \delta$，函数@prop:plch-principal-value在$x$处的截断积分是积分@eq:hht-away在$|x - y| < \frac1\varepsilon$上的值。因此，它对每一个$x \in J$都收敛于完整的积分。它也在$L^2$中收敛于$Hf$，所以存在一个子列几乎处处收敛于$Hf$。

一般地，设 $f_k = f$，其中 $|f| \le k$ 和 $|x| \le k$，其余情况为 $f_k = 0$。则 $f_k \to f$ 在 $L^p$ 中成立。这些积分对每一个 $x \in J$ 都收敛，且 $Hf_k \to Hf$ 在 $L^p$ 中成立，因此对某个子列而言几乎处处成立。
:::

## 柯尔莫哥洛夫定理

::: theorem thm:hht-kolmogorov (柯尔莫哥洛夫) {lean="none: Mathlib has no weak bound for the Hilbert transform"}
1. 对所有复数 $f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$ 和 $\alpha > 0$
$$ |\{ |Hf| > \alpha \}| \le \frac{9}{\alpha} \, \lVert f \rVert_1 . $$ {#eq:hht-weak}
2. 存在从$L^1(\mathbb{R})$到可测函数的唯一线性算子$H$，它对所有$f \in L^1(\mathbb{R})$满足@eq:hht-weak，且在$L^1 \cap L^2$上与希尔伯特变换一致。当$1 < p < \infty$时，它在$L^1 \cap L^p$上与@thm:hht-riesz的算子一致，且@lem:hht-away对$p = 1$也成立。
:::

思路是把$f$分成好部分$g$和坏部分$b$。好部分被$\alpha$控制，可以$L^2$范数来控制它。坏部分集中在一个小集合上，这个集合是若干区间的并集，且坏部分在每个区间上的积分是$0$。积分$0$使得每一块在远离其区间的地方，变换值很小。

::: proof
*第一步：分解部分。* 我们将上升太阳引理（@lem:hmx-rising-sun）应用于$f$和$\alpha$。它给出一组不相交的有界开区间$I_j$，其并集为$E$且
$$ \frac{1}{|I_j|} \int_{I_j} |f| \, dx = \alpha , \qquad |E| = \sum_j |I_j| \le \frac1\alpha \lVert f \rVert_1 . $$
这里 $E = \{ M_+ f > \alpha \}$，而 $M_+ f(x)$是 $|f|$在区间 $(x, x + h)$上的平均值的上确界，其中满足 $h > 0$。在 $E$之外，有 $M_+ f \le \alpha$，因此在 $|f| \le \alpha$几乎处处成立，由 @thm:ldiff-lebesgue-differentiation可知。设 $m_j$为 $f$在 $I_j$上的平均值，所以 $|m_j| \le \alpha$。令
$$ g = f \text{ outside } E , \quad g = m_j \text{ on } I_j , \qquad b_j = (f - m_j) 1_{I_j} , \quad b = \sum_j b_j = f - g . $$
然后 $|g| \le \alpha$ 和 $\lVert g \rVert_1 \le \lVert f \rVert_1$。也 $\int b_j = 0$ 和 $\lVert b_j \rVert_1 \le 2 \int_{I_j} |f|$。@fig:hht-pieces 给出一个例子。由于 $f$ 和 $g$ 在 $L^2$ 中，且区间互不相交，因此 $b_j$ 的级数在 $L^2$ 中收敛。如果 $|Hf| > \alpha$，则 $|Hg| > \frac\alpha2$ 或 $|Hb| > \frac\alpha2$。

*第二步：好部分。* 根据马尔可夫不等式
$$ |\{ |Hg| > \tfrac\alpha2 \}| \le \frac{4}{\alpha^2} \lVert Hg \rVert_2^2 = \frac{4}{\alpha^2} \lVert g \rVert_2^2 \le \frac{4}{\alpha^2} \, \alpha \lVert g \rVert_1 \le \frac4\alpha \lVert f \rVert_1 . $$

*第三步：坏的部分。* 设$c_j$为$I_j$的中心，$2 r_j$为其长度，$2 I_j$是中心为$c_j$、长度为$4 r_j$的区间。$2 I_j$的并集的测度至多为$2 |E| \le \frac2\alpha \lVert f \rVert_1$。对几乎每一个$x \notin 2 I_j$，由@lem:hht-away和$\int b_j = 0$可得，
$$ |H b_j(x)| = \Big| \frac1\pi \int_{I_j} b_j(y) \Big( \frac{1}{x - y} - \frac{1}{x - c_j} \Big) dy \Big| \le \frac1\pi \int_{I_j} |b_j(y)| \frac{|y - c_j|}{|x - y| \, |x - c_j|} \, dy \le \frac{2 r_j}{\pi |x - c_j|^2} \lVert b_j \rVert_1 , $$ {#eq:hht-cancel}
因为 $|y - c_j| < r_j$ 和 $|x - y| \ge \frac12 |x - c_j|$。函数 $2 r_j |x - c_j|^{-2}$ 在 $|x - c_j| > 2 r_j$ 上的积分是 $2$。所以
$$ \int_{\mathbb{R} \setminus 2 I_j} |H b_j| \, dx \le \frac2\pi \lVert b_j \rVert_1 \le \frac4\pi \int_{I_j} |f| \, dx . $$
$b_j$的级数在$L^2$中收敛于$b$，因此$\sum H b_j$的部分和有一个子列几乎处处收敛于$Hb$。所以$|Hb| \le \sum_j |H b_j|$几乎处处成立，且$|Hb|$在$\bigcup_j 2 I_j$外的积分至多为$\frac4\pi \lVert f \rVert_1$。马尔可夫不等式给出
$$ |\{ |Hb| > \tfrac\alpha2 \}| \le \frac2\alpha \lVert f \rVert_1 + \frac{8}{\pi \alpha} \lVert f \rVert_1 . $$
所有项的和是 $\big( 6 + \frac8\pi \big) \frac1\alpha \lVert f \rVert_1$，且 $6 + \frac8\pi < 9$。

*第4步：延拓。* 设 $f \in L^1$，设 $f_n \in L^1 \cap L^2$，其中 $\lVert f_{n+1} - f_n \rVert_1 \le 4^{-n}$ 和 $f_n \to f$ 在 $L^1$ 中成立。由第1部分可知，满足 $|H f_{n+1} - H f_n| > 2^{-n}$ 的集合的测度至多为 $9 \cdot 2^{-n}$。因此，由 @prop:mct-borel-cantelli 可知，序列 $H f_n$ 几乎处处收敛于一个函数 $Hf$。在测度至多为 $18 \cdot 2^{-n}$ 的集合外，有 $|Hf - H f_n| \le 2^{1-n}$，所以该序列也依测度收敛。若 $f_n'$ 是另一个这样的序列，则由第1部分可知 $H(f_n - f_n') \to 0$ 依测度收敛，因此 $Hf$ 与所选序列无关，且 $H$ 是线性的。对于 $0 < \delta < \alpha$
$$ |\{ |Hf| > \alpha \}| \le |\{ |H f_n| > \alpha - \delta \}| + |\{ |Hf - H f_n| > \delta \}| . $$
我们先令 $n \to \infty$，然后令 $\delta \to 0$，得到 @eq:hht-weak。具有第2部分性质的算子满足 $H f_n \to Hf$ 依测度成立，因此它是唯一的。

对于$f \in L^1 \cap L^p$以及@lem:hht-away的断言，我们使用该引理证明中的函数$f_k$。这些函数在$L^1$中收敛于$f$；若$f \in L^p$成立，则在$L^p$中也收敛。对于$x \in J$，核函数$\frac{1}{x - y}$在$|x - y| \ge \delta$上有界，因此积分收敛。
:::

::: figure fig:hht-pieces {fig=n13-hht-pieces width=0.95}
高度为$\alpha = 2$的两部分。左：阶梯函数$f$，在$[0, 8)$上取值为$0, 0, 1, 4, 0, 0, 3, 0$，上升太阳引理的区间$(1.5, 4)$和$(5.5, 7)$（轴上较粗的部分）。中：良好部分，具有$\lVert g \rVert_2^2 = 16 = \alpha \lVert f \rVert_1$。右：不良部分。其在每个区间的积分是$0$。
:::

::: remark rem:hht-l1 ($L^1$中剩下的是什么)
对于$f \in L^1$，函数$Hf$几乎处处有限，且由@prop:hmx-kolmogorov可知，幂$|Hf|^q$在每个有界集合上关于$0 < q < 1$可积。对于函数$f$在@eq:hht-not-integrable处，$|Hf(-x)| \ge \frac{1}{2 \pi x |\log x|}$在$0$附近成立，因此$q = 1$不被允许。$H$是弱型$(1, 1)$且强型$(2, 2)$。所以@thm:hip-marcinkiewicz再次证明了@thm:hht-riesz对$1 < p < 2$成立，对偶性给出$p > 2$。第四章沿此路径在$\mathbb{R}^n$中展开，其中没有平方的恒等式。
:::

::: check chk:hht-weak
1. 证明中在哪里使用了$\int b_j = 0$？
2. 使用块 $1_{[0,1]}$来证明 @eq:hht-weak 中的数 $9$ 无法被小于 $\frac2\pi$ 的数替代。
3. 在证明中，函数$f$可能是复数函数。升日引理看到的是哪个函数？
:::
