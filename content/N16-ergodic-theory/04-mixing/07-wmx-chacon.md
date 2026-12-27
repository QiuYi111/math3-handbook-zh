---
title: 弱混合与非混合
---

对马尔可夫移位和环面映射，弱混合与混合是等价的。为了区分二者，我们用区间构造一个映射：把一座塔切成若干列，再把这些列一层层叠起来，就像叠一摞卡片那样。

::: definition def:wmx-cutting-stacking (切割与堆叠)
高度为$h$的塔是一列长度相同、互不相交的区间$L_0, \dots, L_{h-1}$，称为塔的层，每个层都具有形式$[a, b)$。塔的映射通过平移把 $L_i$ 移到 $L_{i+1}$，其中 $i < h - 1$。它在最顶层$L_{h-1}$上没有定义。

**切割与堆叠**的一步把所有层都切成$c$等份，于是塔分成$c$列。它可以在某些列的顶部添加长度相同的新区间，称为间隔区间。然后从左到右把各列依次叠起来，每一列放在前一列的上面。新塔的映射是旧映射的延拓。
:::

取 $L_0 = [0, \frac23)$ 作为第一座塔，高度 $h_0 = 1$。每一步都切成三列，并在中间列上加一个间隔区间：$[\frac23, 1)$ 中尚未使用的最左边、长度合适的那个区间（@fig:wmx-chacon-towers）。所以
$$ h_{n+1} = 3 h_n + 1 , \qquad h_n = \tfrac12 (3^{n+1} - 1) = 1, 4, 13, 40, 121, \dots , $$ {#eq:wmx-heights}
塔 $n$ 的层长为 $w_n = \frac23 \cdot 3^{-n}$。由于 $h_n w_n = 1 - 3^{-n-1}$，塔 $n$ 填满区间 $[0, 1 - 3^{-n-1})$。所有塔的映射的共同延拓 $T$ 称为 **Chacon 映射**。

::: figure fig:wmx-chacon-towers {fig=n16-wmx-chacon-towers width=0.95}
Chacon 映射的前三座塔。灰色层是间隔区间。
:::

塔$n$的第$i$层被分成三部分，成为塔$n + 1$的第$i$、$h_n + i$和$2h_n + 1 + i$层。所以$T^{h_n}$将每一层的左三分之一移到其中间三分之一，而$T^{h_n + 1}$将中间三分之一移到右三分之一（@fig:wmx-chacon-return）。

::: figure fig:wmx-chacon-return {fig=n16-wmx-chacon-return width=0.9}
在$n + 1$内的塔$n$中，关于$L$的层，对于$n = 1$而言：左三分之一在$h_n = 4$步后回到$L$，中间三分之一在$h_n + 1 = 5$步后折返。
:::

::: lemma lem:wmx-full-level (几乎满的层级)
设$m(A) > 0$和$0 < \varepsilon < 1$。对每个足够大的$n$，存在塔$n$的一层$L$，满足$m(A \cap L) > (1 - \varepsilon) \, m(L)$。
:::

::: proof
设$\mathcal{F}_n$为有限 σ-代数，其原子是塔$n$的各层和余下的部分$R_n = [1 - 3^{-n-1}, 1)$。$\mathcal{F}_n$ 的每个原子都是 $\mathcal{F}_{n+1}$ 的若干原子的并。原子的长度趋于$0$，所以这些 σ-代数共同生成博雷尔集。由@lem:indep-approximation，存在$D_n \in \mathcal{F}_n$，满足$m(A \mathbin{\triangle} D_n) \to 0$。假设塔$n$的任何一层都不具有该性质。则$m(A \cap D_n) \le (1 - \varepsilon) m(D_n) + m(R_n)$，并且$m(A) \le m(A \setminus D_n) + (1 - \varepsilon) m(D_n) + m(R_n)$。若这对无穷多个$n$成立，取极限得$m(A) \le (1 - \varepsilon) m(A)$，这是错的。
:::

::: theorem thm:wmx-chacon (查孔)
Chacon 映射$T$是从$[0, 1)$到$(0, 1)$的一一映射，且保持$m$。该系统是遍历的、弱混合的，但不是混合的。
:::

::: proof
*映射。* 塔$n + 1$的顶层是塔$n$顶层的右三分之一。所以顶层是区间$[\frac23 - w_n, \frac23)$，没有点属于所有这些区间。这些塔填满$[0, 1)$，所以$T$在每一点都有定义。同样，底层是$[0, w_n)$，所以除$0$以外每个点都在像中。两个不同的点位于某个塔顶层以下的两个不同位置，所以$T$是单射。它在可数多个区间上都是平移，所以可测且$m(T^{-1}E) = m(E)$。

*遍历性。* 设 $T^{-1}A = A$，$m(A) > 0$，$\varepsilon > 0$。取引理中塔 $n$ 的一层 $L$。$T$ 的某个幂通过平移把 $L$ 映到任意另一层 $L'$，并把 $A \cap L$ 映到 $A \cap L'$。所以对所有层都有 $m(A \cap L') > (1 - \varepsilon) m(L')$，且 $m(A) > (1 - \varepsilon)(1 - 3^{-n-1})$。由 $n \to \infty$ 和 $\varepsilon \to 0$ 得 $m(A) = 1$。

*弱混合。* 设 $f \circ T = \lambda f$。由 @prop:wmx-eigenvalue-group，可设 $\lvert f \rvert = 1$。设 $\varepsilon > 0$。圆周被有限多个半径为 $\varepsilon$ 的圆盘覆盖，所以存在数 $c$，使 $A = \{ \lvert f - c \rvert < \varepsilon \}$ 的测度为正。取高度为 $h = h_n$ 的塔 $n$，以及它的一层 $L$，满足 $m(L \setminus A) < \frac13 m(L)$。设 $L^1, L^2, L^3$ 是 $L$ 的三等份。集合 $L^1 \setminus A$ 和 $T^{-h}(L^2 \setminus A)$ 的测度之和小于 $\frac13 m(L) = m(L^1)$。所以存在一个测度为正的点集 $x \in L^1$，其中 $x \in A$ 且 $T^h x \in A$。对其中几乎所有点，有 $f(T^h x) = \lambda^h f(x)$，所以 $\lvert \lambda^h - 1 \rvert = \lvert f(T^h x) - f(x) \rvert < 2 \varepsilon$。对 $L^2$，$L^3$ 和 $T^{h+1}$ 作同样的论证，得 $\lvert \lambda^{h+1} - 1 \rvert < 2 \varepsilon$。因此 $\lvert \lambda - 1 \rvert = \lvert \lambda^{h+1} - \lambda^h \rvert < 4 \varepsilon$。这对每个 $\varepsilon > 0$ 都成立，所以 $\lambda = 1$。因为 $T$ 是遍历的，$f$ 是常数。由 @thm:wmx-eigenfunctions，$T$ 是弱混合的。

*不是混合。* 设$A$为塔$1$的一层，$m(A) = \frac29$。对$n \ge 1$，它是塔$n$的若干层的并，每一层的左三分之一经过$h_n$步回到同一层。所以对每个$n \ge 1$，有$m(A \cap T^{-h_n}A) \ge \frac13 m(A) = \frac{2}{27}$。但$m(A)^2 = \frac{4}{81} < \frac{2}{27}$。
:::

两个返回时间相差 $1$ 可以排除特征值，一个正比例的返回时间可以排除混合性。

::: example ex:wmx-chacon (高峰)
设$B = [0, \frac23)$为第一座塔。它在塔$n$中的点是那些不是间隔区间的层。从下往上读，在$B$中的层记作$0$，间隔区间记作$1$。这些词是$B_0 = 0$，$B_1 = 0010$和$B_{n+1} = B_n B_n 1 B_n$。

$T^{h_n}$对塔$n$的一层$L$做了什么？$L$中的点经过塔$n$的顶部一次。如果在那里没有遇到间隔区间，它就回到$L$。如果遇到一个，它就到达$L$的下方，那是塔$n$的一层或那个间隔区间。设$p_n$为$L$中没有遇到间隔区间的比例。左三分之一没有遇到，中间三分之一遇到一个，右三分之一经过塔$n + 1$的顶部。所以对每个$n$都有$p_n = \frac13 + \frac13 p_{n+1}$，并且$p_n = \frac13 + \frac19 + \frac1{27} + \cdots = \frac12$。

词$B_n$中有$3^n$个零和$\frac12 (3^n - 1)$个一。它以$0$开头并结尾，且没有两个一相邻。因此数对$00$在其中出现$3^n - 1 - \frac12(3^n - 1) = \frac12 (3^n - 1)$次。我们得到
$$ m(B \cap T^{-h_n}B) = \tfrac12 w_n \Big( 3^n + \tfrac12 (3^n - 1) \Big) = \tfrac12 - \frac{1}{2 \cdot 3^{n+1}} . $$ {#eq:wmx-peaks}
对于$h_n = 1, 4, 13, 40$，这些值是$0.3333$、$0.4444$、$0.4815$、$0.4938$。极限是$\frac12$，不是$m(B)^2 = \frac49$。
:::

::: check chk:wmx-chacon
1. 写出单词$B_2$，并数一数它的零和一。
2. 改变构造：完全不加间隔。新映射的特征值是哪些数 $\lambda$？
3. 弱混合性证明中为何使用间隔？
:::
