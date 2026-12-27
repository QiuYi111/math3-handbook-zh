---
title: 由求和得出的精确面积
---

@sec:are-rectangles的表格表明，$x^2$从 0 到 1 下方的面积是$\frac13$。正如第八章所提醒的，表格不能证明这一点。但由 S20 的平方和公式，$x^2$的和$L_n$与$R_n$有闭式表达，然后第八章的极限结论就完成了证明。

## 幂函数下的面积

由@prop:gau-first-n、@thm:sqc-squares和@thm:sqc-cubes可知，前$n$个自然数、平方数、立方数的和分别为：
$$ \sum_{k=1}^{n} k = \frac{n(n + 1)}{2}, \qquad \sum_{k=1}^{n} k^2 = \frac{n(n + 1)(2n + 1)}{6}, \qquad \sum_{k=1}^{n} k^3 = \left(\frac{n(n + 1)}{2}\right)^2. $$

::: theorem thm:are-powers (x、x 的平方和 x 的立方下方的面积)
设$b > 0$。从 0 到$b$，$x$、$x^2$和$x^3$下方的面积分别是
$$ \frac{b^2}{2}, \qquad \frac{b^3}{3} \qquad \text{and} \qquad \frac{b^4}{4}. $$
:::

::: proof
我们证明中间的一种。设$A$为$x^2$从 0 到$b$下方的面积。取$n$个条带，$\Delta x = \frac{b}{n}$，$x_k = \frac{kb}{n}$。右和为
$$ R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{k^2 b^2}{n^2} = \frac{b^3}{n^3} \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{b^3}{6}\left(1 + \frac1n\right)\left(2 + \frac1n\right). $$
左和取$k = 0, \dots, n - 1$的那些项。它的第一项是$f(0)\,\Delta x = 0$，所以它就是右和去掉最后一项$\frac{b}{n} \cdot b^2$：
$$ L_n = R_n - \frac{b^3}{n} = \frac{b^3}{6}\left(1 - \frac1n\right)\left(2 - \frac1n\right). $$
最后一步是简短的运算：两边都等于$\frac{b^3}{6}\left(2 - \frac3n + \frac{1}{n^2}\right)$。由于$\frac1n \to 0$，由@thm:sql-rules得
$$ L_n \to \frac{b^3}{6} \cdot 1 \cdot 2 = \frac{b^3}{3} \qquad \text{and} \qquad R_n \to \frac{b^3}{3}. $$
由@prop:are-between可知，对每个$n$都有$L_n \le A \le R_n$。常数列$A, A, A, \dots$被两个极限为$\frac{b^3}{3}$的数列夹住，所以由@thm:sql-squeeze可知，它的极限$A$等于$\frac{b^3}{3}$。

对于$x^3$，同样的步骤得到$R_n = \frac{b^4}{n^4} \cdot \frac{n^2(n + 1)^2}{4} = \frac{b^4}{4}\left(1 + \frac1n\right)^2 \to \frac{b^4}{4}$和$L_n = R_n - \frac{b^4}{n} \to \frac{b^4}{4}$。对于$x$，该区域是一个底边为$b$、高为$b$的三角形，求和结果为相同的答案$\frac{b^2}{2}$（@exr:are-line）。
:::

所以@fig:are-opening中阴影部分的面积恰好是$\frac13$：抛物线占单位正方形的三分之一，它上方的区域占三分之二。这个定理的规律很清楚：对于$m = 1, 2, 3$，$x^m$从 0 到$b$下方的面积是$\frac{b^{m+1}}{m + 1}$。它对每个整数$m$都成立，而@exr:are-fourth证明了$m = 4$时也成立。

其他区间上的面积，可由“各部分的面积相加”这一规则推出。从 0 到 2 在$x^2$下方的区域，由 0 到 1 的部分和 1 到 2 的部分组成。所以从 1 到 2 的面积是$\frac83 - \frac13 = \frac73$。同样，对于$0 \le a < b$，
$$ \text{the area under } x^2 \text{ from } a \text{ to } b \text{ is } \frac{b^3 - a^3}{3}. $$
抛物线关于$y$轴对称，因此$x^2$从$-1$到$0$的面积等于从0到1的面积，即$\frac13$。由此可知，公式$\frac{b^3 - a^3}{3}$对每一个$a < b$成立，即使$a$为负数（@exr:are-negative）。

## 阿基米德的抛物线弓形

与抛物线相交于两点的直线截出一个*抛物线弓形*：弦与抛物线弧之间的区域。阿基米德用关于三角形的冗长论证求出了它的面积。有了$x^2$下方面积的公式，几行就能得到它。

::: proposition prop:are-archimedes (阿基米德定理)
设$a < b$，从$(a, a^2)$到$(b, b^2)$的弦截出抛物线$y = x^2$的一个弓形。则弓形的面积是$\frac{(b - a)^3}{6}$。以弦的两端和抛物线上$m = \frac{a + b}{2}$处的点为顶点的三角形，面积是$\frac{(b - a)^3}{8}$。所以弓形是这个三角形的$\frac43$。
:::

::: proof
$a$到$b$的弦下方的区域是一个梯形，两条平行边为$a^2$和$b^2$，宽为$b - a$。弓形是这个梯形减去抛物线下的区域。所以它的面积是
$$ \frac{(b - a)(a^2 + b^2)}{2} - \frac{b^3 - a^3}{3} = (b - a)\left(\frac{a^2 + b^2}{2} - \frac{a^2 + ab + b^2}{3}\right) = (b - a) \cdot \frac{a^2 - 2ab + b^2}{6} = \frac{(b - a)^3}{6}, $$
这里用了$b^3 - a^3 = (b - a)(a^2 + ab + b^2)$。对于这个三角形，竖直线$x = m$与弦相交于高度$\frac{a^2 + b^2}{2}$，即两端高度的平均值；它与抛物线相交于高度$m^2 = \frac{(a + b)^2}{4}$。两者之间那段竖直线段的长度为
$$ \frac{a^2 + b^2}{2} - \frac{(a + b)^2}{4} = \frac{2a^2 + 2b^2 - a^2 - 2ab - b^2}{4} = \frac{(b - a)^2}{4}. $$
它把这个三角形分成两个以这条公共边为边的三角形。它们的高（横向丈量）分别是$m - a$和$b - m$，两者相加等于$b - a$。所以三角形的面积是$\frac12 \cdot \frac{(b - a)^2}{4} \cdot (b - a) = \frac{(b - a)^3}{8}$。最后$\frac{(b - a)^3}{6} = \frac43 \cdot \frac{(b - a)^3}{8}$。
:::

@fig:are-parabola展示了$a = -1$和$b = 2$的情形。弦下方的梯形面积是$\frac{3(1 + 4)}{2} = \frac{15}{2}$，抛物线下的区域面积是$\frac{8 - (-1)}{3} = 3$，弓形的面积是$\frac{15}{2} - 3 = \frac92 = \frac{3^3}{6}$。弓形的面积只取决于宽度$b - a$，别的都不取决于。一条宽度为 3 的弦，无论放在抛物线的哪里，截出的面积都是$\frac92$。

::: figure fig:are-parabola {fig=s24-are-parabola width=0.45}
$y = x^2$被$(-1, 1)$到$(2, 4)$的弦截出的抛物线弓形。虚线三角形的第三个顶点在抛物线上$x = \frac12$处。弓形的面积是$\frac92$，三角形的面积是$\frac{27}{8}$，并且$\frac92 = \frac43 \cdot \frac{27}{8}$。
:::

## 1/x 下方的面积

幂的和给出了精确公式。对于$[1, 2]$上的$f(x) = \frac1x$，对$\sum \frac{1}{1 + k/n}$没有这样的公式，但这些和仍然能确定面积。函数是递减的，所以由@prop:are-between得$R_n \le A \le L_n$；用与@prop:are-gap相同的论证，间隙是$\frac{(1 - \frac12) \cdot 1}{n} = \frac{1}{2n}$。@fig:are-one-over-x展示了$n = 5$时的和。

::: figure fig:are-one-over-x {fig=s24-are-one-over-x width=0.5}
$y = \frac1x$从 1 到 2 下方的区域，取五个条带。阴影矩形组成右和$R_5 = 0.6456$，虚线矩形组成左和$L_5 = 0.7456$。
:::

电子表格给出更多结果：

| $n$ | $R_n$ | $L_n$ |
|---:|---:|---:|
| 5 | 0.645\,635 | 0.745\,635 |
| 10 | 0.668\,771 | 0.718\,771 |
| 100 | 0.690\,653 | 0.695\,653 |
| 1000 | 0.692\,897 | 0.693\,397 |

所以面积介于$0.6928$和$0.6934$之间。计算器给出$\ln 2 = 0.693\,147\ldots$，即 S18 的自然对数。这并非偶然。

::: proposition prop:are-stretch (拉伸 1/x 下方的区域)
设$c > 0$，$t > 1$。则$\frac1x$从$c$到$ct$下方的面积，等于$\frac1x$从 1 到$t$下方的面积。
:::

::: proof
取两个区域各用$n$个条带时的右和。从 1 到$t$的区域，宽度是$\Delta x = \frac{t - 1}{n}$，分点是$x_k = 1 + k\,\Delta x$。从$c$到$ct$的区域，宽度是$c\,\Delta x$，分点是$c x_k$。第二个和的第$k$个矩形，面积是
$$ \frac{1}{c x_k} \cdot c\,\Delta x = \frac{1}{x_k}\,\Delta x, $$
和第一个和的第$k$个矩形相同。所以对每个$n$，两个右和都相等，两个左和也都相等。两个面积都介于同一对数之间，它们的间隙$\frac{(1 - 1/t)(t - 1)}{n}$趋于 0。所以两个面积相等。
:::

在图中，伸缩关系很清楚：所有宽度都乘以$c$，所有高度都除以$\frac1c$，面积不变。现在设从1到$t$函数$\frac1x$下的面积为$F(t)$。从1到$st$的区域由从1到$s$的区域和从$s$到$st$的区域组成。由@prop:are-stretch，后一个区域的面积为$F(t)$。因此
$$ F(st) = F(s) + F(t). $$
这是对数的乘积法则@thm:logl-product。例如$F(4) = 2F(2) = 1.386$，而确实有$\ln 4 = 1.386\,29\ldots$。在N1中我们证明了对每个$t > 1$都有$F(t) = \ln t$：从1到$e$函数$\frac1x$下的面积恰好是1。这里我们根据表格的证据接受这一点，并在@sec:are-area-function中使用它。

::: check chk:are-sums
1. 求$x^2$从0到3及从2到3的曲线下面积。
2. 求从 1 到 2 在 $x^3$ 下的面积。
3. 求直线$y = 2x + 3$从$y = x^2$所截出的弓形的面积。（先求直线与抛物线的交点。）
4. 用@prop:are-stretch说明：从3到6函数$\frac1x$下的面积等于从1到2的面积。
:::
