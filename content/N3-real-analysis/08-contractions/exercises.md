---
title: 练习
---

::: exercise exr:cmap-constants {level=1}
判断哪些映射是压缩映射。对于每一个压缩映射，给出压缩常数和不动点。

1. 映射$f(x) = \tfrac12 \sin x + 1$，定义在$\mathbb{R}$上。
2. $f(x) = 1/(1 + x)$ 在 $[0, \infty)$ 上的映射，以及在 $[\tfrac12, 1]$ 上的相同映射。
3. 映射$f(x, y) = (y/2, \, x/3 + 1)$，定义在$\mathbb{R}^2$上，并赋予最大范数。
4. $f(x) = \sqrt{x}$ 在 $[1, \infty)$ 上的映射，以及在 $[0, 1]$ 上的相同映射。
:::

::: exercise exr:cmap-cosine {level=1}
设$x_0 = 0$和$x_{n+1} = \cos x_n$，如@fig:cmap-opening所示。

1. 求$x_1, \dots, x_5$至四位小数。
2. 使用@eq:cmap-apriori与$L = \sin 1$求得一个$n$，具有$|x_n - p| \le 10^{-6}$。
3. 用@prop:cmap-a-posteriori中的后验界终止迭代。比较两种方法的步数。
:::

::: exercise exr:cmap-neumann-matrix {level=1}
设矩阵$T$的行分别为$(a, b)$和$(0, a)$，其中$|a| < 1$。

1. 用数学归纳法证明$T^k$的两行分别是$(a^k, \, k a^{k-1} b)$和$(0, a^k)$。
2. 求诺伊曼级数的和，并验证这个和是$I - T$的逆。
3. 设$a = \tfrac12$，$b = 4$。证明在$\mathbb{R}^2$的最大范数下$\lVert T \rVert > 1$，而$\sum_k \lVert T^k \rVert < \infty$。这里满足@prop:cmap-neumann的哪条假设？
:::

::: exercise exr:cmap-jacobi-practice {level=1}
考虑方程组$4x + y + z = 6$、$x + 5y + 2z = 8$、$x + 2y + 6z = 9$，其解为$(1, 1, 1)$。

1. 求雅可比迭代法在最大范数下的常数$L$。
2. 对$0$进行三次雅可比迭代。比较先验误差界、后验误差界和真实误差。
3. 从$0$开始做三步高斯-赛德尔迭代，每一步中，新算出的坐标立即用于后面的方程。
4. 设$A$按行严格对角占优，其雅可比常数为$L$。证明：高斯-赛德尔迭代法的一步在最大范数下是收缩的，收缩常数为$L$。
:::

::: exercise exr:cmap-a-posteriori {level=2}
设$f$是完备度量空间的一个压缩映射，压缩常数为$L$，不动点为$p$，迭代序列为$x_n$。

1. 证明 $d(x_n, p) \ge d(x_n, x_{n+1})/(1 + L)$。
2. 证明后验界$L \, d(x_{n-1}, x_n)/(1 - L)$从不超过@eq:cmap-apriori中的先验界。
3. 对于$f(x) = Lx$在$\mathbb{R}$上，以$0 < L < 1$和$x_0 = 1$为条件，求$d(x_n, p)$以及两个界限。哪些界限是精确的？
:::

::: exercise exr:cmap-volterra-sine {level=2}
考虑$[0, b]$上的 Volterra 方程$f(t) = t - \int_0^t (t - s) f(s) \, ds$。

1. 从$f_0 = 0$出发求迭代值$f_1$、$f_2$和$f_3$。
2. 根据迭代值猜测解，并加以验证。
3. 证明：对于$f \in C^2[0, b]$，该方程等价于$f'' = -f$，其中满足$f(0) = 0$和$f'(0) = 1$。
:::

::: exercise exr:cmap-segment-square {level=2}
设$S$为从$(0, 0)$到$(1, 0)$的线段，设$Q = [0, 1]^2$为单位正方形，设$V$为$Q$的四个顶点组成的集合。使用欧几里得距离。

1. 求$d_H(S, Q)$、$d_H(S, V)$和$d_H(V, Q)$。
2. 求$Q$到其边界的豪斯多夫距离。
3. 证明：满足$A \subseteq B_\varepsilon$和$B \subseteq A_\varepsilon$的最小的$\varepsilon \ge 0$是$d_H(A, B)$。
:::

::: exercise exr:cmap-no-fixed-point {level=2}
设$f(x) = x + 1/x$定义在$X = [1, \infty)$上。

1. 证明：$f$把$X$映入自身，并且对所有$x \ne y$∈$X$，有$|f(x) - f(y)| < |x - y|$。
2. 证明$f$没有不动点。@thm:cmap-banach的哪条假设不成立？@prop:cmap-edelstein的哪条假设不成立？
3. 证明：从$x_0 = 1$出发得到的迭代值满足$x_n^2 \ge 2n$，从而$x_n \to \infty$。
:::

::: exercise exr:cmap-grid-constant {level=2}
本题证明@alg:cmap-picard中的常数$q$。设$K = 2L$，并设$t_i = a + ih$，再对$\mathbb{R}^n$中的向量$v = (v_0, \dots, v_m)$设$\lVert v \rVert_K = \max_i e^{-K(t_i - a)} |v_i|$。

1. 证明：在单个小区间$[t_{j-1}, t_j]$上，用梯形公式计算$e^{Ks}$的积分，所得结果超过积分值的倍数为$\tfrac12 Kh \coth(\tfrac12 Kh) = Lh \coth(Lh)$。
2. 设第5步把$y$映到$z$，把$y'$映到$z'$。证明$\lVert z - z' \rVert_K \le q \lVert y - y' \rVert_K$，其中$q = \tfrac12 Lh \coth(Lh)$。
3. 证明：当$h \to 0$时，$q \to \tfrac12$；并且当$Lh \le \tfrac12$时，$q < 0.55$。
:::

::: exercise exr:cmap-ode-dependence {level=2}
设$P$是紧度量空间，$f \colon [a, b] \times \mathbb{R}^n \times P \to \mathbb{R}^n$连续。对于所有$t$、$y$、$z$和$\mu$，有$|f(t, y, \mu) - f(t, z, \mu)| \le L |y - z|$。设$y_\mu$是$y' = f(t, y, \mu)$、$y(a) = y_0$的解。

1. 对固定的$y \in C([a, b], \mathbb{R}^n)$，证明$\mu \mapsto \Phi_\mu y$在最大范数下连续，其中$\Phi_\mu$是$f(\cdot, \cdot, \mu)$的皮卡算子。
2. 利用@prop:cmap-parameter证明$\mu \mapsto y_\mu$是从$P$到$C([a, b], \mathbb{R}^n)$的连续映射。
3. 对于$y' = \mu y$、$[0, 1]$上的$y(0) = 1$、$P = [0, 1]$，证明@thm:cmap-dependence不能按原样应用。直接估计$|y_\mu(t) - y_\nu(t)|$的上界。
:::

::: exercise exr:cmap-ifs-compute {level=2 compute=true}
1. 编写@alg:cmap-chaos-game和@alg:cmap-set-iteration的程序，并用这两种方法绘制谢尔宾斯基三角形和蕨类植物。
2. 在$2^k \times 2^k$像素的网格上，对顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$的谢尔宾斯基三角形进行集合迭代。分别以整个网格中的一个像素和单个像素为单位，统计结果中的像素数。
3. 在以$98 \times 200$为像素格的网格上绘制蕨类植物，标出混沌游戏中的点，再从这些点出发进行集合迭代。比较两种结果的像素数。
:::

::: exercise exr:cmap-lean {level=2 lean=true}
用 Lean 4 和 Mathlib 表述这些事实。在 Mathlib 中，映射$f$以常数$K$压缩，其中$K$的类型是`NNReal`时，记作`ContractingWith K f`。

1. 非空完备度量空间上的压缩映射有不动点`ContractingWith.fixedPoint f hf`，且不动点唯一。
2. 先验界为@eq:cmap-apriori。
3. 设$g$是从$[0, 1]$到自身的映射，取值$\cos x$。假设已证明`ContractingWith K g`，推出：恰有一个$p \in [0, 1]$，使得$\cos p = p$。
4. 在完备赋范环中，当$\lVert x \rVert < 1$时，$(1 - x) \sum_k x^k = 1$。
:::

::: lean exr:cmap-lean
:::

::: exercise exr:cmap-power-contraction {level=3}
设$X$是非空完备度量空间，设$f \colon X \to X$是映射，使得对某个$m \ge 1$，$f^m$是压缩映射。

1. 证明$f$恰有一个不动点$p$。提示：证明$f$把$f^m$的不动点映到$f^m$的一个不动点。
2. 证明：对每个$x_0 \in X$，都有$f^n(x_0) \to p$。
3. 对@thm:cmap-picard-lindelof的皮卡算子，证明$\lVert \Phi^m y - \Phi^m z \rVert_\infty \le \dfrac{(L(b - a))^m}{m!} \lVert y - z \rVert_\infty$。由此推出以最大范数代替加权范数的定理。
:::

::: exercise exr:cmap-attractor-points {level=3}
设$F$是迭代函数系统$f_1, \dots, f_m$的吸引子，压缩常数为$L$。对每个词$w = i_1 \cdots i_k$，令$f_w = f_{i_1} \circ \cdots \circ f_{i_k}$，并设$p_w$为$f_w$的不动点。

1. 证明$f_w$是压缩映射，压缩常数为$L^k$，且$p_w \in F$。
2. 证明$F$是所有长度为$k$的词对应的集合$f_w(F)$的并集，且每个集合的直径至多为$L^k \operatorname{diam} F$。
3. 由此推出$F$是点集$p_w$的闭包。
4. 求$\mathbb{R}$上系统$x/2$、$x/2 + \tfrac12$的点$p_w$。
:::

::: exercise exr:cmap-cantor-ifs {level=3}
设$f_1(x) = x/3$和$f_2(x) = x/3 + \tfrac23$是$\mathbb{R}$上的映射，设$C$是康托尔集，其各阶段为$C_n$。

1. 利用@prop:cpt-cantor-digits的三进制数字证明$f_1(C) \cup f_2(C) = C$。由此推出$C$是该系统的吸引子。
2. 证明$H^n([0, 1]) = C_n$，并比较@thm:cmap-hutchinson与@ex:cmap-hausdorff-cantor。
3. 用点的$4$进制数字描述系统$x/4$、$x/4 + \tfrac34$的吸引子，并与@exr:cpt-box-dimension中的集合$D$进行比较。
:::

::: exercise exr:cmap-edelstein-iterates {level=3}
设$X$、$f$和$p$如@prop:cmap-edelstein，并设$x_n = f^n(x_0)$。

1. 证明数列$d(x_n, p)$递减，并设其极限为$r$。
2. 设子列$x_{n_k}$收敛于$q$。证明$d(q, p) = r$和$d(f(q), p) = r$。
3. 由此推出$r = 0$，从而$x_n \to p$。
4. 对$[0, 1]$上的$f = \sin$，证明不存在数$L < 1$是$f$在$[0, 1]$上的压缩常数。
:::

::: exercise exr:cmap-bielecki {level=4 source=bielecki1956}
设$k$在$\Delta \times \mathbb{R}$上连续，其中$\Delta = \{ (t, s) : a \le s \le t \le b \}$，且满足$|k(t, s, u) - k(t, s, v)| \le L |u - v|$。设$g \in C[a, b]$，考虑非线性 Volterra 方程
$$ f(t) = g(t) + \int_a^t k(t, s, f(s)) \, ds . $$

1. 证明：对每个$f \in C[a, b]$，右端$Ff$是连续函数。
2. 证明：在范数$\lVert \cdot \rVert_K$下，$F$是压缩映射，压缩常数为$\tfrac12$，其中$K = 2L$。由此推出该方程在$C[a, b]$中恰有一个解。
3. 证明：对每个$b > 0$，方程$f(t) = t + \int_0^t e^{s - t} \arctan f(s) \, ds$在$[0, b]$上恰有一个连续解。
4. 证明：@thm:cmap-picard-lindelof在$n = 1$时是第2部分的一个特例。
:::

::: exercise exr:cmap-self-similar {level=4 source=hutchinson1981}
设$f_1, \dots, f_m$是$\mathbb{R}^n$上的相似变换，相似比为$r_1, \dots, r_m$∈$(0, 1)$，因此$|f_i(x) - f_i(y)| = r_i |x - y|$。

1. 证明存在唯一的数$s \ge 0$满足$r_1^s + \cdots + r_m^s = 1$。这个数就是该系统的相似维数。
2. 求康托尔集、谢尔宾斯基三角形、Koch 曲线的四个比例为$\tfrac13$的映射，以及比例为$\tfrac12$和$\tfrac14$的两个映射的$s$。
3. 设$F$为顶点是$(0, 0)$、$(1, 0)$和$(0, 1)$的谢尔宾斯基三角形，设$N(s)$是覆盖$F$的边长为$s$的正方形的最小个数。证明$3^k/4 \le N(2^{-k}) \le 3^k$。由此推出$F$的盒维数等于其相似维数。
4. 求$\mathbb{R}$上系统$x/2$、$x/2 + \tfrac14$、$x/2 + \tfrac12$的相似维数和吸引子。为什么这里两个维数不同？
:::
