---
title: 共轭有多光滑？
---

哈特曼-格罗布曼定理仅给出一个同胚，而没有更多。本节说明，更光滑的共轭可能不存在，原因有两个。同胚会遗忘特征值，而微分同胚则不会。即使特征值相匹配，它们之间若存在共振，也会阻止存在$C^2$类的共轭。

## 共轭会丢掉特征值

$f(x) = x/2$与$g(x) = x/4$是$\mathbb{R}$上的拓扑共轭映射。同胚$h(x) = x |x|$满足
$$ h(f(x)) = \frac{x}{2} \cdot \frac{|x|}{2} = \frac{h(x)}{4} = g(h(x)) . $$
它是$C^1$，但$h'(0) = 0$，其反函数$\operatorname{sign}(y) \sqrt{|y|}$在$0$处不可导。没有微分同胚能做得更好。若$k$在$0$附近是微分同胚，且具有$k(0) = 0$和$k \circ f = g \circ k$，则在$0$处的链式法则给出$k'(0)/2 = k'(0)/4$，因此$k'(0) = 0$。

同样的论证适用于任何维数。若$k$是$C^1$微分同胚，且$k(p) = q$、$k \circ f = g \circ k$，则$Dk(p) \, Df(p) = Dg(q) \, Dk(p)$，所以$Df(p)$和$Dg(q)$是相似矩阵。同胚只保持稳定子空间和不稳定子空间的维数；对映射而言，还保持$A$在每个子空间上保持还是反转定向。@exr:hgr-classify对线性映射做了详细说明。

所以问题变成：$f$能否被一个光滑映射共轭到$Df(p)$本身？这里出现了一个新的障碍。

## 共振

::: definition def:hgr-resonance (共振特征值)
设$\lambda_1, \ldots, \lambda_n$是矩阵$A$的特征值，按重数列出。*阶为$m$的共振*是如下关系
$$ \lambda_i = \lambda_1^{m_1} \lambda_2^{m_2} \cdots \lambda_n^{m_n} , $$ {#eq:hgr-resonance}
其中$m_j \ge 0$，$m_1 + \cdots + m_n = m \ge 2$。若某个阶的共振存在，这些特征值就称为**共振特征值**。
:::

特征值$2$和$4$是共振的，因为$4 = 2^2$。特征值$\frac12$和$3$不满足共振：由唯一分解定理，每个满足$m_1 + m_2 \ge 2$的乘积$2^{-m_1} 3^{m_2}$都与$\frac12$和$3$不同。正如下一命题所示，正是共振使得$f$中的二次项在任何多项式坐标变换下都保留下来。

::: proposition prop:hgr-no-c2 (没有$C^2$线性化的共振映射)
设 $f(x, y) = (2x, \, 4y + x^2)$ 和 $A = \operatorname{diag}(2, 4)$。

1. 映射$h(x, y) = (x, \, y + g(x))$，其中$g(x) = -\dfrac{x^2 \log|x|}{4 \log 2}$且$g(0) = 0$，是平面上的一个$C^1$微分同胚，且满足$h \circ f = A \circ h$。
2. 在$0$附近不存在满足$k(0) = 0$的$C^2$微分同胚$k$，使得$k \circ f = A \circ k$在$0$附近成立。
:::

::: proof
1. 方程$h \circ f = A \circ h$等价于$4y + x^2 + g(2x) = 4y + 4g(x)$，即$g(2x) = 4g(x) - x^2$。取$c = -1/(4 \log 2)$，
$$ g(2x) = 4 c x^2 (\log 2 + \log|x|) = 4 g(x) + 4 c \log 2 \cdot x^2 = 4 g(x) - x^2 . $$
对$x \ne 0$，$g'(x) = c (2x \log|x| + x)$；当$x \to 0$时，它趋于$0$。又$(g(x) - g(0))/x = c x \log|x| \to 0$，所以$g'(0) = 0$，且$g$是$C^1$。映射$h$有$C^1$逆映射$(x, y) \mapsto (x, y - g(x))$。

2. 设$k$是这样的映射。泰勒定理将它写成$k(z) = Lz + Q(z) + o(|z|^2)$，其中$L = Dk(0)$可逆，$Q$是二次映射。$k \circ f = A \circ k$中一阶项给出$LA = AL$。由于$A$是对角的，且对角元互不相同，$L = \operatorname{diag}(a, d)$，其中$a d \ne 0$。二阶项给出
$$ L \begin{pmatrix} 0 \\ x^2 \end{pmatrix} + Q(2x, 4y) = A \, Q(x, y) . $$
将$Q$的第二分量写成$\alpha x^2 + \beta x y + \gamma y^2$。方程的第二分量为$d x^2 + 4 \alpha x^2 + 8 \beta x y + 16 \gamma y^2 = 4 \alpha x^2 + 4 \beta x y + 4 \gamma y^2$。$x^2$的系数给出$d = 0$，矛盾。
:::

第二部分说明了共振出现的位置。坐标变换的系数$\alpha$在左边乘以$2^2$，来自$Q(Ax)$，在右边乘以$4$，来自$AQ$。这两个数相等，因为$4 = 2^2$，所以$\alpha$被抵消，无法吸收项$d x^2$。没有共振时，可以解出$\alpha$。@fig:hgr-resonance画出了本节的共轭关系。

::: figure fig:hgr-resonance {fig=n10-hgr-resonance panels=2 width=1.0}
(a) 共轭映射$h(x) = x|x|$从$x/2$到$x/4$，其在$0$处的斜率为$0$。(b) 对于共振映射$f(x, y) = (2x, 4y + x^2)$，曲线$y = c + x^2 \log_2|x| / 4$使得$C^1$的共轭映射@prop:hgr-no-c2将它们映为直线$y = c$。它们在$0$处的弯曲方式如同$x^2 \log|x|$，而后者在该处没有二阶导数。
:::

## 光滑线性化

当特征值不共振时，可以逐个消去每一个多项式项，而 Sternberg 证明了，对于光滑映射，这一过程收敛到一个光滑共轭 [@sternberg1957]。

::: theorem thm:hgr-sternberg (Sternberg定理对压缩算子的版本)
设$f$是固定点$p$附近的$C^\infty$映射，$A = Df(p)$的特征值满足$0 < |\lambda_i| < 1$且不共振。则在$p$附近存在一个$C^\infty$微分同胚$k$，满足$k(p) = 0$和$k \circ f = A \circ k$。
:::

我们不证明@thm:hgr-sternberg。Sternberg 后来将其推广到每一个双曲不动点。在一维情形中，共振意味着$\lambda = \lambda^m$，其中$m \ge 2$，这对$0 < |\lambda| < 1$是不可能的。@sec:hgr-koenigs完整地证明了一维情形，并给出了共轭的公式。

::: check chk:hgr-not-smooth
1. 找出$\mathbb{R}$的一个同胚，它把$x \mapsto 2x$共轭为$x \mapsto 8x$。
2. 特征值$\frac13$和$\frac19$共振吗？$\frac12$和$\frac13$呢？
3. 证明$f(x, y) = (2x, 3y + x^2)$可以通过$h(x, y) = (x, y + c x^2)$与$\operatorname{diag}(2, 3)$共轭，其中$c$是某个常数。
:::
