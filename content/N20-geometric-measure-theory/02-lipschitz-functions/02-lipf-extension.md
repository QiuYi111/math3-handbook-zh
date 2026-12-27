---
title: 延拓
---

你只知道函数在某些点的值，还知道斜率的一个界。那么它在其他点的值可能是多少？对实值函数，有最大和最小的答案，而且两者都有公式。

## 实函数

::: theorem thm:lipf-mcshane (实值利普希茨函数的延拓)
设$X$为一个度量空间，其距离为$d$，设$A \subseteq X$非空，且$f \colon A \to \mathbb{R}$具有常数$L \ge 0$。则
$$ F^+(x) = \inf_{a \in A} \big( f(a) + L \, d(x, a) \big) , \qquad F^-(x) = \sup_{a \in A} \big( f(a) - L \, d(x, a) \big) $$ {#eq:lipf-mcshane}
$L$上的两个实值函数的常数都是$X$，且它们在$A$上都等于$f$。任何定义在$X$上、常数为$L$且在$A$上等于$F = f$的函数$F$，都满足$F^- \le F \le F^+$。
:::

::: proof
固定$a_0 \in A$。对$a \in A$和$x \in X$，有$f(a) \ge f(a_0) - L \, d(a, a_0)$和$d(x, a) \ge d(a, a_0) - d(x, a_0)$。因此$f(a) + L \, d(x, a) \ge f(a_0) - L \, d(x, a_0)$。右边与$a$无关，所以下确界$F^+(x)$是一个实数。

对每个$a$，函数$x \mapsto f(a) + L \, d(x, a)$的常数为$L$，这由三角不等式得出。因此，对所有$a$都有$F^+(x) \le f(a) + L \, d(x, a) \le f(a) + L \, d(y, a) + L \, d(x, y)$。右边对$a$取下确界，得到$F^+(x) \le F^+(y) + L \, d(x, y)$。将$x$与$y$互换，结论同样成立。

设$x \in A$。取$a = x$得$F^+(x) \le f(x)$，且对所有$a \in A$有$f(a) + L \, d(x, a) \ge f(x)$，于是得到另一不等式。若$F$是以常数$L$延拓得到的映射，则对所有$a$有$F(x) \le F(a) + L \, d(x, a) = f(a) + L \, d(x, a)$，所以$F \le F^+$。

$F^-$上的结论可由$F^+$上的结论推出，只需对函数$-f$应用即可。
:::

取相同常数的扩张称为$f$的**McShane 扩张**。满足$F^-(x) \le s \le F^+(x)$的每个数$s$都可以是某个这样的扩张在$x$处的值：对在$x$处取值为$s$的数据应用该定理。

::: example ex:lipf-three-points (直线上的三个点)
设$A = \{0, 1, 3\}$，取值为$0$、$1$、$0$。各点之间的斜率是$1$、$-\frac12$和$0$，所以$\operatorname{Lip}(f) = 1$。取$L = 1$得$F^+(x) = \min \big( |x|, \; 1 + |x - 1|, \; |x - 3| \big)$。在$[0, 1]$上，两条扩张相等，因为数据在此处的斜率为$1$。在$[1, 3]$上，最大的扩张以斜率$1$继续延伸，到$x = \frac32$处达到$\frac32$，之后下降；最小的扩张下降到$x = \frac52$处的$-\frac12$。在$x = 2$处，从$0$到$1$之间的每个数都取得到。@fig:lipf-mcshane画出了两条扩张。
:::

::: figure fig:lipf-mcshane {fig=n20-lipf-mcshane width=0.8}
@ex:lipf-three-points的数据（圆点），以及常数$1$下最大的扩张$F^+$（上方的线）和最小的扩张$F^-$（下方的线）。每个以常数$1$扩张的函数的图像都在阴影区域内。
:::

## 到欧几里得空间的映射

现在令 $f \colon A \to \mathbb{R}^N$。你可以扩展每个坐标。如果 $f$具有常数 $L$，那么每个坐标也具有该常数，且扩展后的映射 $F$满足 $|F(x) - F(y)| \le \Big( \sum_{i=1}^{N} L^2 d(x, y)^2 \Big)^{1/2} = \sqrt N \, L \, d(x, y)$。这个常数变大了，这是方法的缺陷，而不是估计的错误。

::: example ex:lipf-coordinates (坐标扩张会损失一个因子)
设$A = \{0, e_1, e_2\} \subset \mathbb{R}^2$，其中$e_1$和$e_2$是单位向量，并设$f(a) = a$。坐标函数$f_1$和$f_2$的常数为$1$。它们的最大扩张是
$$ F_1^+(x) = \min \big( |x|, \, 1 + |x - e_1|, \, |x - e_2| \big) , \qquad F_2^+(x) = \min \big( |x|, \, |x - e_1|, \, 1 + |x - e_2| \big) . $$
当$|x| \le \frac12$时，有$|x - e_i| \ge \frac12 \ge |x|$，所以两者都等于$|x|$。映射$(F_1^+, F_2^+)$在该处把$x$映成$(|x|, |x|)$，其常数为$\sqrt2$。平面的恒等映射的常数为$1$，也是一种扩张。
:::

要保持常数不变，必须同时选取各个坐标。对一个新点$x$，我们寻找$y \in \mathbb{R}^N$，使对所有$a \in A$都有$|y - f(a)| \le L|x - a|$，也就是找一组闭球的公共点。以$a$中各点为中心、半径相同（差一个因子$L$）的这些球，公共点是$x$。

::: lemma lem:lipf-balls (一起移动的球)
设非空集合$I$（有限或无限）的指标$i$满足$x_i \in \mathbb{R}^n$、$y_i \in \mathbb{R}^N$和$r_i \ge 0$。假设
$$ |y_i - y_j| \le |x_i - x_j| \qquad \text{for all } i, j \in I . $$ {#eq:lipf-balls}
如果闭球$\overline{B}(x_i, r_i)$有公共点，那么闭球$\overline{B}(y_i, r_i)$也有公共点。
:::

::: proof
*有限指标集$I$。* 平移各点$x_i$，使$0$成为第一批球的公共点。于是对所有$i$有$|x_i| \le r_i$。

如果对某个$i$有$x_i = 0$，就取$y = y_i$。则对所有$j$有$|y - y_j| \le |x_i - x_j| = |x_j| \le r_j$。

如果所有 $x_i \ne 0$，考虑函数
$$ M(y) = \max_{i \in I} \frac{|y - y_i|}{|x_i|} , \qquad y \in \mathbb{R}^N . $$ {#eq:lipf-ball-function}
它连续，且当$|y| \to \infty$时趋于无穷，所以有最小值$\lambda$。平移各点$y_i$，使最小点在$y = 0$处取得。我们证明$\lambda \le 1$。于是对所有$i$有$|0 - y_i| \le \lambda |x_i| \le r_i$，并且$0$是第二批球的公共点。

设$J$为满足$|y_i| = \lambda |x_i|$的指标组成的集合。点$y_i$和$i \in J$（其中【5'】cancel）的凸包$H$包含$0$。为此，反设不然，令$v$为紧凸集$H$中离$0$最近的点。则对所有$i \in J$有$\langle v, y_i \rangle \ge |v|^2 > 0$。当$t > 0$很小时，对所有$i \in J$有$|tv - y_i|^2 = |y_i|^2 - 2t \langle v, y_i \rangle + t^2 |v|^2 < |y_i|^2$。对其余指标，$|tv - y_i| < \lambda |x_i|$仍然成立。于是$M(tv) < \lambda$，这是不可能的。

因此有$0 = \sum_{i \in J} t_i y_i$，其中$t_i \ge 0$且$\sum_{i \in J} t_i = 1$。对$i, j \in J$，由假设可得
$$ 2 \langle y_i, y_j \rangle = |y_i|^2 + |y_j|^2 - |y_i - y_j|^2 \ge \lambda^2 |x_i|^2 + \lambda^2 |x_j|^2 - |x_i - x_j|^2 = (\lambda^2 - 1) \big( |x_i|^2 + |x_j|^2 \big) + 2 \langle x_i, x_j \rangle . $$
乘以$t_i t_j$，并对$i, j \in J$求和：
$$ 0 = 2 \Big| \sum_{i \in J} t_i y_i \Big|^2 \ge 2 (\lambda^2 - 1) \sum_{i \in J} t_i |x_i|^2 + 2 \Big| \sum_{i \in J} t_i x_i \Big|^2 \ge 2 (\lambda^2 - 1) \sum_{i \in J} t_i |x_i|^2 . $$ {#eq:lipf-balls-sum}
最后一个和为正，所以$\lambda^2 \le 1$。

*无限指标集$I$。* 闭球$\overline{B}(y_i, r_i)$是紧的，且由第一部分，其中任意有限个都有公共点。所以它们全都有公共点。
:::

证明中用内积把距离转化为数$\langle y_i, y_j \rangle$。换用其他范数时，这个引理可能不成立。@exr:lipf-maxnorm给出了平面上最大范数的一个反例，点为$x_i$。

::: theorem thm:lipf-kirszbraun (具有相同常数的延拓)
设$A \subseteq \mathbb{R}^n$为任意集合，设$f \colon A \to \mathbb{R}^N$对于$\mathbb{R}^n$与$\mathbb{R}^N$的欧几里得范数具有常数$L \ge 0$。则存在映射$F \colon \mathbb{R}^n \to \mathbb{R}^N$，具有常数$L$，且在$A$上满足$F = f$。
:::

::: proof
若$A$为空，取$F = 0$。若$L = 0$，则$f$是常数，$F$也是常数。否则，用$\frac1L f$代替$f$，并设$L = 1$。

单点情形。设$x \notin A$。球$\overline{B}(a, |x - a|)$与$a \in A$有公共点$x$。由@lem:lipf-balls可知，存在一点$y$，使得对一切$a \in A$都有$|y - f(a)| \le |x - a|$。在$x$处取值为$y$时，映射$f$在$A \cup \{x\}$上具有常数$1$。

稠密集情形。设$x_1, x_2, \dots$为$\mathbb{R}^n$中有有理坐标的点。我们逐个加入这些点，跳过已在$A$中的点。这样就得到一个在$A' = A \cup \{x_1, x_2, \dots\}$上具有常数$1$的映射，因为每一对点经过有限步后都会落在定义域中。

全部点。设$x \in \mathbb{R}^n$，令$z_k \in A'$趋于$x$。则$|F(z_k) - F(z_l)| \le |z_k - z_l|$，所以$F(z_k)$有极限。由于两个序列可以交错混合，这个极限对所有这样的序列都相同。我们称之为$F(x)$。对$x \in A'$，它就是原来的值。不等式$|F(x) - F(y)| \le |x - y|$是$A'$上同一不等式取极限得到的。
:::

这是**基尔兹布伦定理**。

::: example ex:lipf-triangle (中心的像)
设$x_1, x_2, x_3$为等边三角形的顶点，其中心$0$到每个顶点的距离为$1$。边长为$\sqrt3 = 1.732\ldots$。设$y_1 = (0, 0)$、$y_2 = (1.5, \, 0)$和$y_3 = (0, \, 0.8)$，它们到中心的距离分别为$1.5$、$0.8$和$1.7$。映射$x_i \mapsto y_i$的常数小于$1$，因此它可以保持常数$1$进行延拓。

$0$可以放在哪里？围绕$y_i$的单位圆盘的任何公共点都可以。证明选取最长边的中点$(0.75, \, 0.4)$，它到三个点的距离均为$\lambda = 0.85$。@fig:lipf-balls展示了这些圆盘。
:::

::: figure fig:lipf-balls {fig=n20-lipf-balls width=0.95}
(a) 围绕等边三角形三个顶点的三个单位圆盘有一个公共点，即它的中心。(b) 各中心两两靠得更近了。这些圆盘仍有公共点：阴影区域，其中包含证明中的点$(0.75, \, 0.4)$。
:::

::: check chk:lipf-extension
1. @thm:lipf-mcshane的证明在哪里用到$A$非空？
2. 设$f$是某函数限制在$A = \{0, 1\}$上得到的，该函数在$\mathbb{R}$上具有常数$1$，并设$f(0) = 0$、$f(1) = 1$。对哪些$x$，具有常数$1$的延拓是唯一的？
3. 在@lem:lipf-balls中，令$y_i = y_j$对所有$i$和$j$成立。你立刻看到哪个公共点？
:::
