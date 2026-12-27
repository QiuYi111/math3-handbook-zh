---
title: 切比雪夫多项式
---

第3章的误差公式（@thm:itp-error）含有节点多项式$\ell(x) = (x - x_0) \cdots (x - x_n)$，它是次数为$n + 1$的首一多项式。要让误差界对每个光滑的$f$都小，节点应当选得使$\lVert \ell \rVert_\infty$尽可能小。于是问题变成：次数为$n$的首一多项式中，哪一个在$[-1, 1]$上的最大范数最小？@fig:bap-monic比较了两个5次的候选多项式。

::: figure fig:bap-monic {fig=c1-bap-monic width=0.75}
$[-1, 1]$上的两个5次首一多项式。零点等距的多项式$x(x^2 - 1)(x^2 - \frac{1}{4})$（黑色）在两端附近达到$0.1135$。多项式$2^{-4} T_5$（强调色）保持在虚线$\pm \frac{1}{16}$之间，并在六个点（圆点）处与它们交替接触。
:::

答案是第二个，一个缩放的切比雪夫多项式。N3在魏尔斯特拉斯定理的证明中遇到这些多项式（@def:sw-chebyshev-polynomial）；在这里我们需要它们的代数性质。

## 定义与递推关系

::: definition def:bap-chebyshev-t (切比雪夫多项式)
当$n \ge 0$时，切比雪夫多项式$T_n$是$[-1, 1]$上的函数，定义如下：
$$ T_n(\cos \theta) = \cos n\theta \qquad (0 \le \theta \le \pi) . $$ {#eq:bap-chebyshev-t}
:::

::: lean def:bap-chebyshev-t
:::

所以 $T_0 = 1$ 和 $T_1 = x$。恒等式 $\cos (n + 1)\theta + \cos (n - 1)\theta = 2 \cos \theta \cos n\theta$ 给出递推关系
$$ T_{n + 1}(x) = 2x \, T_n(x) - T_{n - 1}(x) \qquad (n \ge 1) . $$ {#eq:bap-chebyshev-rec}
由归纳法可知，对$n \ge 1$，$T_n$是次数为$n$的多项式，首项系数为$2^{n - 1}$；且$T_n$是偶函数还是奇函数取决于$n$。前几项为
$$ T_2 = 2x^2 - 1 , \qquad T_3 = 4x^3 - 3x , \qquad T_4 = 8x^4 - 8x^2 + 1 . $$
递推关系也可用来计算一点处的$T_0(x), \dots, T_n(x)$：

```go file=examples/C1/approx/approx.go region=chebyshev-recurrence
t := make([]float64, n+1)
t[0] = 1
if n > 0 {
    t[1] = x
}
for k := 1; k < n; k++ {
    t[k+1] = 2*x*t[k] - t[k-1]
}
return t
```

该测试包在五个角度处检查：$n \le 20$时，$T_n(\cos \theta) = \cos n\theta$与$10^{-13}$是否相符。

## 零点、极值与正交性

由@eq:bap-chebyshev-t可知，$T_n$有$n$个零点
$$ \xi_j = \cos \frac{(2j - 1)\pi}{2n} \qquad (j = 1, \dots, n) , $$ {#eq:bap-chebyshev-zeros}
在$[-1, 1]$上，它在$n + 1$个点$\eta_j = \cos(j\pi/n)$、$j = 0, \dots, n$（其中$T_n(\eta_j) = (-1)^{j}$）处取极值$\pm 1$。这些$\eta_j$就是第 3 章中的切比雪夫点（@def:itp-chebyshev-points）。@fig:bap-chebyshev-t展示了$T_1, \dots, T_5$以及$T_5$的零点和极值点。

::: figure fig:bap-chebyshev-t {fig=c1-bap-chebyshev-t width=0.75}
切比雪夫多项式$T_1, \dots, T_4$（灰色）和$T_5$（强调色）在$[-1, 1]$上的图像。空心圆是$T_5$的五个零点，实心点表示它的六个极值点；在这些点上，函数取值$\pm 1$，符号交替。
:::

代入$x = \cos \theta$、$dx = -\sin \theta \, d\theta$，可将权重$(1 - x^2)^{-1/2}$转化为$d\theta$：
$$ \int_{-1}^{1} \frac{T_j(x) T_k(x)}{\sqrt{1 - x^2}} \, dx = \int_0^{\pi} \cos j\theta \cos k\theta \, d\theta = \begin{cases} 0 , & j \ne k , \\ \pi/2 , & j = k \ge 1 , \\ \pi , & j = k = 0 . \end{cases} $$ {#eq:bap-chebyshev-orth}
所以，$T_k$是权$(1 - x^2)^{-1/2}$在$(-1, 1)$上的正交多项式，而@eq:bap-chebyshev-rec是它们的三项递推关系（@thm:bap-three-term），只差一个比例因子。如@prop:bap-zeros-real所预言，零点@eq:bap-chebyshev-zeros是实数、互不相同，且都在$(-1, 1)$内部。

在$[-1, 1]$之外，余弦定义失效，但多项式依然有定义。对于$\lvert x \rvert \ge 1$，
$$ T_n(x) = \frac{1}{2} \Bigl( \bigl( x + \sqrt{x^2 - 1} \bigr)^{n} + \bigl( x - \sqrt{x^2 - 1} \bigr)^{n} \Bigr) , $$ {#eq:bap-chebyshev-outside}
因为两边都满足同一个递推关系，且$T_0$与$T_1$相同。所以$T_n(1.1) \approx \frac{1}{2} (1.558)^{n}$：在区间外，多项式呈指数增长。第 8 章利用这种增长来估计共轭梯度法的误差。

## 极小性质

::: theorem thm:bap-chebyshev-minimal (切比雪夫多项式的极小性质) {lean="none: Mathlib has the Chebyshev polynomials, but not their minimal property in the maximum norm"}
设$n \ge 1$。每一个次数为$n$的首一多项式$p$都满足
$$ \max_{-1 \le x \le 1} \lvert p(x) \rvert \ge 2^{1 - n} , $$
当且仅当$p = 2^{1 - n} T_n$时取等。
:::

::: proof
多项式$t = 2^{1 - n} T_n$是首一的，且$\lVert t \rVert_\infty = 2^{1 - n}$。假设一个首一多项式$p$满足$\lVert p \rVert_\infty < 2^{1 - n}$，并令$q = t - p$。由于两者都是首一的，所以$\deg q \le n - 1$。在极值点处，$t(\eta_j) = (-1)^{j} 2^{1 - n}$，而$\lvert p(\eta_j) \rvert < 2^{1 - n}$，因此$q(\eta_j)$不为零，且符号为$(-1)^{j}$。符号在$n + 1$个点$\eta_0 > \eta_1 > \dots > \eta_n$处交替变化，所以由介值定理可知，$q$在$n$个相邻点之间的每个区间内都有一个零点。次数不超过$n - 1$的多项式若在$0$处有$n$个零点，则必有$t = p$，这与$\lVert p \rVert_\infty < \lVert t \rVert_\infty$矛盾。
:::

该定理说明$2^{1 - n} T_n$是范数最小的首一多项式。而且它唯一：@sec:bap-minimax表明最大范数下的最佳逼近是唯一的，而$x^{n} - 2^{1 - n} T_n$是$x^{n}$在$\mathcal{P}_{n - 1}$中的最佳逼近。在区间$[a, b]$上，作代换$x = \frac{a + b}{2} + \frac{b - a}{2} s$，最小范数为$2 \bigl( \frac{b - a}{4} \bigr)^{n}$。

对于节点多项式，该定理给出$\lVert \ell \rVert_\infty \ge 2^{-n}$，其中节点是$[-1, 1]$中任意$n + 1$个点。当节点取$T_{n + 1}$的零点时取等号，此时$\ell = 2^{-n} T_{n + 1}$。用这些节点时，@thm:itp-error给出
$$ \lVert f - p_n \rVert_\infty \le \frac{\lVert f^{(n + 1)} \rVert_\infty}{2^{n} (n + 1)!} , $$ {#eq:bap-chebyshev-nodes}
这是这种形式的最佳界。第 3 章中的极值点$\eta_j$给出$\lVert \ell \rVert_\infty \le 2^{1 - n}$，最多相差 2 倍，即最多损失 1 比特。对等距节点，$\lVert \ell \rVert_\infty$会大一个因子，该因子随$n$指数增长；当$n = 4$时，它已经是$0.1135/0.0625 = 1.8$。一个反例：该定理只涉及最大范数。在$[-1, 1]$上取$w = 1$时，范数最小的首一多项式是勒让德多项式$P_n$的倍数，依据是@prop:bap-unique-2-norm。

::: pitfall pit:bap-chebyshev-leading
多项式$T_n$本身不是首一的：它的最高次项系数是$2^{n - 1}$。说法“$T_n$是$[-1, 1]$上的最小多项式”是错误的，因为$\lVert T_n \rVert_\infty = 1$以及零多项式更小。最小性性质比较的是首一多项式，或者等价地说，是最高次项系数相同的多项式。
:::

::: check chk:bap-chebyshev
1. 由@eq:bap-chebyshev-rec计算$T_5$，并验证$T_5(\cos \frac{\pi}{5}) = -1$。
2. 在所有三次首一多项式$p$中，$\lVert p \rVert_\infty$在$[0, 2]$上的最小值是多少？
3. 利用@eq:bap-chebyshev-nodes估计在$[-1, 1]$上以$T_6$的 6 个零点为节点插值$\sin$时的误差。
:::
