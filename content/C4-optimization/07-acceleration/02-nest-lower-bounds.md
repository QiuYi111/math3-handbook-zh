---
title: 一阶方法的下界
---

梯度下降法在k步内能对一个凸L-光滑函数达到间隙$\varepsilon$，k约为$1/\varepsilon$（@thm:gdes-convex-rate），而Nesterov的@sec:nest-method约需$1/\sqrt{\varepsilon}$步。我们固定由Nemirovski和Yudin [@nemirovski1983] 提出的仅使用梯度的方法模型，并构造一个函数，使每个这类方法在该函数上都收敛缓慢。

## 一阶方法的模型

一阶方法仅通过它所选择点处的梯度来了解$f$，我们以计算梯度的次数来衡量其工作量。

::: definition def:nest-first-order-model (一阶方法)
设$f : \mathbb{R}^n \to \mathbb{R}$可微。若一种方法从$x_0$出发，且在点$y_0 = x_0, y_1, y_2, \dots$处计算梯度，并且对每个$k \ge 1$，查询点$y_k$与迭代点$x_k$均位于
$$ x_0 + \operatorname{span} \{ \nabla f(y_0), \dots, \nabla f(y_{k-1}) \} . $$ {#eq:nest-krylov}
组合的系数可以以任意方式依赖于该方法所获得的所有信息。
:::

::: lean def:nest-first-order-model
:::

步长任意的梯度下降都符合定义，此时$y_k = x_k$；@def:nest-heavy-ball的重球法和Nesterov方法也符合。预条件方法不符合，但Nemirovski和Yudin对一切只使用函数值和梯度的确定性方法证明了同阶的界[@nemirovski1983]。

对于梯度为$A x - b$的二次函数，集合@eq:nest-krylov是$x_0$加上残差$r_0 = b - A x_0$的Krylov子空间$\mathcal{K}_k(A, r_0)$（@def:nla-krylov-subspace）。共轭梯度法在A-范数下选取该集合中的最优点（@thm:nla-cg-optimal）。

固定一类函数，比如极小点与$x_0$的距离不超过$R$的凸L-光滑函数。某个方法经$k$步后的最坏情况，是该类中函数的最大间隙$f(x_k) - f^*$。关于$k$的一个函数，如果对于每个一阶方法，它都低于该方法的最坏情况，就称为该类函数的**下复杂度界**。如果一个方法的上界与之同阶（只差一个常数因子），那么它对该函数类是最优的。

## 最差的函数

这个界来自一条链：每个坐标只与相邻的两个坐标耦合，而只有第一个坐标受到线性项的作用。

::: proposition prop:nest-worst-function (最差的函数) {lean="none: the eigenvalue bounds and the formula for the minimizer of this quadratic need long matrix algebra"}
设$L > 0$和$n \ge 1$，且设
$$ f_n(x) = \frac{L}{4} \Big( \frac12 \Big( x_1^2 + \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 + x_n^2 \Big) - x_1 \Big) , \qquad x \in \mathbb{R}^n . $$ {#eq:nest-worst}
1. $f_n(x) = \frac12 x^{\mathsf T} A_n x - b^{\mathsf T} x$，其中$A_n = \frac{L}{4} T_n$，矩阵$T_n$是三对角矩阵，主对角线上为$2$，相邻次对角线上为$-1$，且$b = \frac{L}{4} e_1$。
2. $0 \le x^{\mathsf T} A_n x \le L \lVert x \rVert^2$ 对所有 $x$ 成立，因此 $f_n$ 是凸函数且 L-光滑。
3. 唯一极小点为$x^*_i = 1 - \frac{i}{n+1}$，其中$i = 1, \dots, n$，且$f_n^* = \frac{L}{8} \big( \frac{1}{n+1} - 1 \big)$。
4. $\lVert x^* \rVert^2 = \frac{n(2n+1)}{6(n+1)} \le \frac{n+1}{3}$.
5. 若$k < n$和$x_{k+1} = \dots = x_n = 0$，则$f_n(x) = f_k(x_1, \dots, x_k)$。因此，这些向量上$f_n$的最小值为$f_k^*$。
:::

::: proof
1. 展开平方：$x_1^2 + \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 + x_n^2 = 2 \sum_{i=1}^n x_i^2 - 2 \sum_{i=1}^{n-1} x_i x_{i+1} = x^{\mathsf T} T_n x$。线性项为$\frac{L}{4} x_1 = b^{\mathsf T} x$。
2. 形式$x^{\mathsf T} T_n x$是平方和，因此至少为$0$，而$(s - t)^2 \le 2s^2 + 2t^2$得出$x^{\mathsf T} T_n x \le 4 \lVert x \rVert^2$。@exr:nest-worst-smooth证明这使得$f_n$为凸函数且L-光滑。
3. 形式$x^{\mathsf T} T_n x$仅当$x_1 = 0$且$x_i = x_{i+1}$对所有$i$成立时为零，因此$T_n$是正定的，最小值点是$T_n x = e_1$的唯一解。令$x^*_i = 1 - i/(n+1)$也适用于$i = 0$和$i = n + 1$。这些元素关于$i$是线性的，因此$-x^*_{i-1} + 2x^*_i - x^*_{i+1} = 0$对$1 \le i \le n$成立，且$x^*_0 = 1$、$x^*_{n+1} = 0$将这些方程化为$T_n x^* = e_1$。由于$A_n x^* = b$，其值为$f_n^* = -\frac12 b^{\mathsf T} x^* = -\frac{L}{8} x^*_1 = \frac{L}{8} \big( \frac{1}{n+1} - 1 \big)$。
4. 令$j = n + 1 - i$，则$\lVert x^* \rVert^2 = \sum_{j=1}^n \frac{j^2}{(n+1)^2} = \frac{n(n+1)(2n+1)}{6(n+1)^2} = \frac{n(2n+1)}{6(n+1)}$。由于$n(2n+1) = 2n^2 + n \le 2(n+1)^2$，此值至多为$\frac{n+1}{3}$。
5. 当$x_{k+1} = \dots = x_n = 0$时，平方项$(x_k - x_{k+1})^2$为$x_k^2$，后面各平方项及$x_n^2$均为$0$，于是@eq:nest-worst成为$f_k$的公式。
:::

::: algorithm alg:nest-worst (最差函数及其最小化点) {lean="none: the routine builds the matrix and the minimizer in floating point, and Mathlib has no specification for its output"}
输入一个维度 $n$ 和一个常数 $L > 0$。
1. 令$A$为$n \times n$零矩阵
2. 对$i = 1, \dots, n$：
3. | 构造集合 $A_{ii} = L/2$，并在这些条目存在时构造 $A_{i,i-1} = A_{i,i+1} = -L/4$
4. 设 $b = (L/4) e_1$
5. 对$i = 1, \dots, n$：令$x^*_i = 1 - i/(n+1)$
6. 设 $f^* = (L/8)(1/(n+1) - 1)$
7. 返回$A$、$b$、$x^*$和$f^*$
:::

`examples/C4/accel/`中的函数`Worst`和`WorstMin`都按该算法执行。测试`TestWorst`对$n = 201$和$L = 1$进行检查，看$x^*$处的梯度是否为零，并看$f(x^*) = f^*$是否成立。

## 每个梯度一个坐标

::: proposition prop:nest-krylov-zeros (每个梯度揭示一个坐标) {lean="none: the proof needs the band structure of the matrix with the span condition, which is long to write in Lean"}
设$f = f_n$为函数@eq:nest-worst，一个一阶方法从$x_0 = 0$出发。则对每个$k < n$，点$y_k$和$x_k$在坐标$k + 1, \dots, n$上的分量为零。
:::

::: proof
设$V_j$为所有从坐标$j$之后的分量均为零的向量的集合，因此$V_0 = \{0\}$。矩阵$A_n$的第$i$行仅在列$i - 1$、$i$和$i + 1$中有非零元素。所以如果$x \in V_j$与$j < n$，则$A_n x \in V_{j+1}$，且由于$b \in V_1$，也必有$\nabla f_n(x) = A_n x - b \in V_{j+1}$。

我们对$k$作归纳，证明$y_k \in V_k$。当$k = 0$时，$y_0 = x_0 = 0 \in V_0$。假设对所有$j < k$都有$y_j \in V_j$，则由$j < k$可得$\nabla f_n(y_j) \in V_{j+1} \subseteq V_k$，所以@eq:nest-krylov中的张成空间包含于$V_k$。由于$x_0 = 0$，点$y_k$和$x_k$属于$V_k$。
:::

换句话说，$\mathcal{K}_k(A_n, b) = V_k$：信息沿着链传播，每求一次梯度就前进一个链接，不论方法如何使用这些信息（@fig:nest-lower-bound）。

::: figure fig:nest-lower-bound {fig=c4-nest-lower-bound width=0.8}
Nesterov 方法的各个分量$x_k(i)$（@sec:nest-method）是在最坏函数$f_{20}$上，取$L = 1$、从$x_0 = 0$出发得到的；图中横轴为下标$i$，分别对应$k = 2$、$5$和$10$。圆点表示最小值点$x^*_i = 1 - i/21$。每个迭代点在坐标$k$之后都为零，例如$x_2 = (0.375, 0.0625, 0, \dots, 0)$；而$x^*$在所有$20$个坐标上都是正的。差值$f(x_k) - f^*$分别为$0.0556$、$0.0304$和$0.0154$，且每个差值都至少为$f_k^* - f_{20}^*$。
:::

`TestWorst`对 Nesterov 方法在$f_{201}$上、$k \le 100$时的这些零点进行检验。

## 凸函数的界

::: theorem thm:nest-lower-convex (凸函数的下界) {lean="none: Mathlib has no lower complexity bounds for first order methods"}
设$L > 0$，设$k \ge 1$和$n \ge 2k + 1$，并设$x_0 \in \mathbb{R}^n$。存在一个在$\mathbb{R}^n$上的凸 L-光滑函数$f$，其最小值点为$x^*$，使得从$x_0$出发的每一种一阶方法均满足
$$ f(x_k) - f^* \ge \frac{3L \lVert x_0 - x^* \rVert^2}{32 (k + 1)^2} . $$ {#eq:nest-lower-convex}
:::

这是@nesterov2018定理2.1.7。该函数依赖于$k$，但与方法无关。

::: proof
设 $m = 2k + 1$ 和 $f(x) = f_m(P(x - x_0))$，其中 $P$ 保持前 $m$ 个坐标。由 @prop:nest-worst-function，$f$ 是凸函数且 L-光滑，在 $x^* = x_0 + (x^*_1, \dots, x^*_m, 0, \dots, 0)$ 处满足 $f^* = f_m^*$。证明分为三个步骤。

1. 零点。如同@prop:nest-krylov-zeros所示，$x_k - x_0$在坐标$k + 1, \dots, n$处为零。
2. 值。由@prop:nest-worst-function的第5部分可知，$f(x_k) \ge f_k^* = \frac{L}{8} \big( \frac{1}{k+1} - 1 \big)$。
3. 比较。取$m = 2k + 1$，第 3、4 部分给出$f_k^* - f_m^* = \frac{L}{16 (k+1)}$和$\lVert x_0 - x^* \rVert^2 \le \frac{m+1}{3} = \frac{2(k+1)}{3}$，由这两个结论可得@eq:nest-lower-convex。

@exr:nest-lower-convex-proof进行每一步的代数运算。
:::

Nesterov 方法满足$f(x_k) - f^* \le 2L \lVert x_0 - x^* \rVert^2 / (k+1)^2$（@thm:nest-convex-rate）。这两个界相差因子$64/3$，因此 Nesterov 方法在该类函数上是最优的，只差这个因子。梯度下降法用@thm:gdes-convex-rate中的界$L R^2 / (2k)$，其中$R = \lVert x_0 - x^* \rVert$，要等到大约$L R^2 / (2\varepsilon)$步之后才能保证差值降到$\varepsilon$以下，而 Nesterov 方法只需阶$\sqrt{L R^2 / \varepsilon}$的步数。

$n \ge 2k + 1$的条件很重要：在关于$\mathbb{R}^n$的二次函数上，共轭梯度法最多在$n$步内达到$x^*$（@thm:nla-cg-optimal）。该定理涉及前$n/2$步，当$n$达到百万量级时，这些正是我们所能负担的全部步骤。

## 强凸函数的界

对强凸函数，把同一条链平移一个单位矩阵的倍数，就得到匹配的界。它的最小值点有无穷多个非零项，因此我们在$\ell^2$中讨论实序列$x = (x_1, x_2, \dots)$，这些序列满足$\sum x_i^2 < \infty$。

::: theorem thm:nest-lower-strong (强凸函数的下界) {lean="none: Mathlib has no lower complexity bounds for first order methods"}
设$0 < \mu < L$、$\kappa = L/\mu$和$q = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$。在$\ell^2$上存在一个强凸函数$f$，其模为$\mu$，是L-光滑的，最小值点为$x^*$，使得从$x_0 = 0$出发的每一种一阶方法，对所有$k \ge 0$都满足，
$$ \lVert x_k - x^* \rVert^2 \ge q^{2k} \lVert x_0 - x^* \rVert^2 , \qquad f(x_k) - f^* \ge \frac{\mu}{2} q^{2k} \lVert x_0 - x^* \rVert^2 . $$ {#eq:nest-lower-strong}
:::

这是@nesterov2018定理 2.1.13；我们仅给出其思路。该函数是
$$ f(x) = \frac{L - \mu}{8} \Big( x_1^2 + \sum_{i \ge 1} (x_i - x_{i+1})^2 - 2x_1 \Big) + \frac{\mu}{2} \lVert x \rVert^2 . $$
它的海森矩阵是 $\frac{L - \mu}{4} T + \mu I$，具有无穷三对角矩阵 $T$，因此其谱位于 $[\mu, L]$。方程 $\nabla f(x) = 0$是一个常系数递推关系，其解为 $x^*_i = q^i$，其中 $q$是 $q^2 - 2 \frac{\kappa + 1}{\kappa - 1} q + 1 = 0$下方的根 $1$。如同 @prop:nest-krylov-zeros，$x_k$在坐标 $k$之后为零，因此 $\lVert x_k - x^* \rVert^2 \ge \sum_{i > k} q^{2i} = q^{2k} \lVert x^* \rVert^2$。间隙的上界由 @eq:cvxf-strong-lower在 $x^*$处得出。

因子$q$是@thm:nest-heavy-ball-quadratic中重球法的速率，所以在二次函数上重球法是最优的。由于$-\log q \approx 2/\sqrt{\kappa}$，要有$\frac{\sqrt{\kappa}}{4} \log \frac{1}{\varepsilon}$步才能达到差值$\varepsilon \mu R^2 / 2$，而梯度下降法约需$\kappa \log \frac{1}{\varepsilon}$步（@cor:gdes-iteration-count），两者相差约$400$倍（取$\kappa = 10^4$）。@sec:nest-strong对每个强凸且 L-光滑的函数都能弥补这一差距。

::: check chk:nest-lower-bounds
取@eq:nest-worst中的$L = 4$和$n = 3$。写出矩阵$A_3$和向量$b$，求出最小化点$x^*$和$f_3^*$，并验证@prop:nest-worst-function的公式。然后让一阶方法从$x_0 = 0$开始。$x_1$中的哪些项可以非零？$x_1$所能取得的最小值$f_3$是多少？
:::
