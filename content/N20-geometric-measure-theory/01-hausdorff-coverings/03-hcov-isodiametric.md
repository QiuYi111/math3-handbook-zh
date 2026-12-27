---
title: 等直径不等式
---

N6 给出了豪斯多夫测度与体积之间的精确常数，但未给出证明。缺失的步骤是一个关于一个集合的定理。证明的过程是逐步使该集合变得更为圆润。

## 直径为 d 的点集不一定能包含在一个直径为 d 的球内。

::: pitfall pit:hcov-ball (错误的证明)
一个直径为$d$的集合位于直径为$d$的球内，因此其体积至多等于该球的体积。前半句是错误的。边长为$1$的等边三角形的直径为$1$。能包含它的最小圆盘的半径是$\frac{1}{\sqrt3} = 0.577$，而不是$\frac12$。
:::

对满足$A = -A$的集合$A$，这个命题成立。若$x \in A$，则$-x \in A$，所以$2|x| \le \operatorname{diam} A$。因此计划是：把一个集合换成对称的集合，体积不变，直径不增大。

::: definition def:hcov-steiner (斯坦纳对称化)
设$e \in \mathbb{R}^n$为单位向量，设$e^\perp$为垂直于$e$的所有向量构成的空间，设$A \subset \mathbb{R}^n$为一个博雷尔集。对$x \in e^\perp$，有$A_x = \{ t \in \mathbb{R} : x + te \in A \}$。$A$在方向$e$上的**斯坦纳对称化**是
$$ A^s = \big\{ x + te : x \in e^\perp , \ A_x \ne \varnothing , \ |t| \le \tfrac12 |A_x| \big\} . $$ {#eq:hcov-steiner}
:::

每条平行于$e$的直线与$A$的交集是一段。对称化把这段换成长度相同的线段，其中点位于$e^\perp$。这里字母$s$表示“对称化”，它不是一个维数。

::: example ex:hcov-triangle (一个三角形在两个方向上)
设$T$为顶点分别为$(0, 0)$、$(4, 0)$和$(1, 3)$的三角形。它的面积是$6$，直径是$\sqrt{18} = 4.243$。在方向$(0, 1)$上，弦$x$的长度为$3x$（当$0 \le x \le 1$时）和$4 - x$（当$1 \le x \le 4$时）。因此$T^s$是顶点为$(0, 0)$、$(1, \pm\frac32)$和$(4, 0)$的风筝形。它的面积是$6$，直径是$4$。

现在沿方向$(1, 0)$对风筝形作对称化。高度为$y$处的弦长为$4 - \frac83 |y|$，其中$|y| \le \frac32$。结果是一个顶点为$(\pm 2, 0)$和$(0, \pm\frac32)$的菱形，面积仍是$6$，直径是$4$。它关于原点对称，所以包含在以原点为圆心、半径为$2$的圆盘内。@fig:hcov-steiner画出了第一步。
:::

::: figure fig:hcov-steiner {fig=n20-hcov-steiner width=0.95}
沿竖直方向作斯坦纳对称化。三角形在$x = 2$处的弦长为$2$。它沿所在的直线移动，直到其中点落在水平轴上。直径从$4.243$降到$4$。
:::

::: lemma lem:hcov-steiner (体积与直径)
设$A \subset \mathbb{R}^n$为紧集，设$e$为单位向量。则

1. $A^s$是紧致的且$|A^s| = |A|$；
2. $\operatorname{diam} A^s \le \operatorname{diam} A$;
3. $A^s$ 关于 $e^\perp$ 的反射是对称的。如果 $A$ 关于 $v^\perp$ 的反射以与 $e$ 正交的单位向量 $v$ 为对称轴，则 $A^s$ 也具有这种对称性。
:::

::: proof
*第一部分.* 我们取 $A \ne \varnothing$。设 $P \subset e^\perp$为满足 $A_x \ne \varnothing$ 的所有 $x$ 构成的集合。它是 $A$ 的正交投影，因此是紧集。所有集合 $A_x$ 都包含在同一个有界区间 $J$ 内。设 $x_k \to x$ 在 $P$ 中。若有无穷多个 $k$ 使 $t \in A_{x_k}$ 成立，则 $x + te \in A$，因为 $A$ 是闭集。所以 $\limsup_k 1_{A_{x_k}} \le 1_{A_x}$ 在 $J$ 上成立。对 $J$ 上的函数 $1 - 1_{A_{x_k}} \ge 0$ 应用 Fatou 引理，
$$ \limsup_{k \to \infty} |A_{x_k}| \le |A_x| . $$ {#eq:hcov-usc}
现在设 $x_k + t_k e \in A^s$ 收敛到 $x + te$。那么 $x \in P$ 且 $|t| = \lim_k |t_k| \le \limsup_k \frac12 |A_{x_k}| \le \frac12 |A_x|$。所以 $A^s$ 是闭集，并且有界。按沿 $e^\perp$ 和 $e$ 的坐标，由托内利定理（@thm:fub-tonelli），两个体积都是 $\int_P |A_x| \, dx$。

*第二部分.* 设$x + te$和$y + ue$是$A^s$中的两点。设$a$和$b$分别是$A_x$中最小的数和最大的数，设$c$和$d$分别是$A_y$中最小的数和最大的数。则$|t| \le \frac12 (b - a)$和$|u| \le \frac12 (d - c)$，因此
$$ |t - u| \le \tfrac12 \big( (b - a) + (d - c) \big) = \tfrac12 \big( (b - c) + (d - a) \big) \le \max(b - c, d - a) . $$ {#eq:hcov-chords}
假设最大值是$b - c$。点$x + be$和$y + ce$属于$A$，因此$|x - y|^2 + (t - u)^2 \le |x - y|^2 + (b - c)^2 \le (\operatorname{diam} A)^2$。如果最大值是$d - a$，则用$x + ae$和$y + de$。

*第三部分.* 第一个命题由@eq:hcov-steiner推出。设$R$是关于$v^\perp$的反射。它把$e^\perp$映射到自身，并保持$e$不变。若$R(A) = A$，则对所有$x \in e^\perp$有$A_{Rx} = A_x$，因此$R(A^s) = A^s$。
:::

## 定理

::: theorem thm:hcov-isodiametric (等直径不等式)
对于每一个集合 $A \subset \mathbb{R}^n$，
$$ |A| \le \omega_n \Big( \frac{\operatorname{diam} A}{2} \Big)^n , $$
其中 $|A|$ 是外勒贝格测度，且 $\operatorname{diam} \varnothing = 0$。
:::

::: proof
对于空集以及无界集，无需证明。否则，集合$A$的闭包$K$是紧集，具有相同的直径，且$|A| \le |K|$。将$K$在方向$e_1$上对称化，得到在方向$e_2$上的结果，依此类推，直到$e_n$。由@lem:hcov-steiner可知，最后的集合$K'$是紧集，具有$|K'| = |K|$和$\operatorname{diam} K' \le \operatorname{diam} K$。每一步都保持此前步骤的对称性，因此$K'$对所有$n$次反射$x_i \mapsto -x_i$都是对称的。它们共同构成$K' = -K'$。所以$2|x| \le \operatorname{diam} K'$对每一个$x \in K'$成立，且$K'$位于以$0$为中心、半径为$\frac12 \operatorname{diam} K$的球内。故得$|A| \le |K'| \le \omega_n (\frac12 \operatorname{diam} A)^n$。
:::

这就是**等直径不等式**：在直径给定的所有集合中，球的体积最大。在紧凸集里，只有球能取到等号（@exr:hcov-isodiametric-equality）。

::: example ex:hcov-reuleaux (勒洛三角形)
画一个边长为 $1$ 的等边三角形，在每个角上放置一个半径为 $1$ 的圆盘。这三个圆盘的交集称为“雷诺三角形”。它由三角形和三个圆弧帽组成。每个圆盘的扇形角为 $\frac\pi3$，面积为 $\frac\pi6$，因此每个圆弧帽的面积为 $\frac\pi6 - \frac{\sqrt3}4$，总面积为 $\frac{\sqrt3}4 + 3 ( \frac\pi6 - \frac{\sqrt3}4 ) = \frac{\pi - \sqrt3}2 = 0.7048$。它的直径为 $1$，两条相互平行且与其相切的直线之间的距离恒为 $1$。该圆盘具有相同的两个性质，面积为 $\frac\pi4 = 0.7854$。它的数量 $d^2/a$ 在 @ex:hcov-four-numbers 中为 $1/0.7048 = 1.419$。
:::

@fig:hcov-isodiametric比较了六个图形。角的个数多不一定好：正五边形的面积比正六边形大。

::: figure fig:hcov-isodiametric {fig=n20-hcov-isodiametric width=0.95}
六组直径为$1$的图形及其面积。雷诺三角形在各个方向上的宽度均为$1$，但其面积仅占圆盘面积的$90$%。
:::

::: check chk:hcov-isodiametric
1. 把从$(0, 0)$到$(1, 1)$的线段沿方向$(0, 1)$对称化。对称前后，线段的长度和直径各是多少？
2. 为什么@thm:hcov-isodiametric的证明先过渡到闭包？
3. 平面上的一个集合面积是$1$。它的直径最小可能是多少？
4. 在@eq:hcov-chords中，为什么最大值至少是$0$？
:::
