---
title: 其他用途
---

本节把 Arzelà-Ascoli 定理应用于另外三处。

## 序列空间中的紧集

一个序列空间可以是定义在紧集上的连续函数的空间。设
$$ K = \{ 0 \} \cup \{ 1/n : n \ge 1 \} , $$
$\mathbb{R}$ 的紧子集。给序列 $x \in c_0$ 指定 $K$ 上的函数 $f_x$，满足 $f_x(1/n) = x_n$ 且满足 $f_x(0) = 0$。函数 $f_x$ 在孤立点 $1/n$ 处连续，并且它在 $0$ 处连续，因为 $x_n \to 0$。反之，每个满足 $f(0) = 0$ 的 $f \in C(K)$ 都来自 $c_0$ 中的序列 $x_n = f(1/n)$。映射 $x \mapsto f_x$ 是线性的，并保持上确界范数。因此它将 $c_0$ 与子空间 $\{ f \in C(K) : f(0) = 0 \}$ 等同起来，而该子空间在 $C(K)$ 中是闭的。

::: proposition prop:asc-c0-compact ($c_0$的紧集)
集合$A \subseteq c_0$相对紧，当且仅当它有界且尾部一致地小：对每个$\varepsilon > 0$，存在$N$，使得对所有$n > N$和所有$x \in A$都有$|x_n| < \varepsilon$。
:::

::: proof
对应$c_0$的$C(K)$的子空间是闭的，所以$c_0$中的集合在$c_0$中相对紧，当且仅当它的像在$C(K)$中相对紧。由@thm:asc-arzela-ascoli可知，这等价于像有界且等度连续。点$1/n$在$K$中有一个球，它不含$K$的其他点，所以每个函数族在$1/n$处都等度连续。在点$0$处，等度连续要求：对每个$\varepsilon > 0$，存在$\delta > 0$，使得对所有$t \in K$和所有满足$t < \delta$的$x \in A$，都有$|f_x(t)| < \varepsilon$。取$N \ge 1/\delta$，这也就是说对所有$n > N$和所有$x \in A$都有$|x_n| < \varepsilon$。
:::

设$c_n \ge 0$，且$c_n \to 0$。满足对每个$n$都有$|x_n| \le c_n$的$x \in c_0$所成的集合是闭的，被$\max c_n$界住，且其尾部小于$\sup_{n > N} c_n$。所以它是紧的。在$\ell^2$中，同一集合仅在$\sum c_n^2$收敛（@exr:cpt-l2-tails）时才是紧的。$c_0$的单位向量$e_k$构成一个有界集，但它们的尾部不小，因为$e_k$在第$k$个位置上有元素$1$。这与@cor:nsp-compact-ball一致。

在$\ell^p$（$1 \le p < \infty$）中，用$\sum_{n > N} |x_n|^p$衡量尾部时同样的判别法成立。集合$A \subseteq \ell^p$相对紧，当且仅当它有界且对每个$\varepsilon > 0$存在$N$，使得对所有$x \in A$都有$\sum_{n > N} |x_n|^p < \varepsilon^p$。用全有界性的证明见@exr:asc-lp-compact。空间$\ell^p$并不是空间$C(K)$，所以这个判别法不能由 Arzelà-Ascoli 定理推出。

## 最短长度的曲线

设$\gamma \colon [0, 1] \to \mathbb{R}^n$连续。其长度为
$$ \ell(\gamma) = \sup \Big\{ \sum_{i = 1}^{m} |\gamma(t_i) - \gamma(t_{i-1})| : 0 = t_0 < t_1 < \dots < t_m = 1 \Big\} , $$ {#eq:asc-length}
取值于$[0, \infty]$。一条具有$|\gamma(s) - \gamma(t)| \le L |s - t|$的曲线有$\ell(\gamma) \le L$，因为每个和至多为$L \sum (t_i - t_{i-1})$。长度在一致收敛下不连续。从$(0, 0)$到$(1, 1)$的阶梯线，有$m$步，每步大小为$1/m$，其长度为$2$，而这些阶梯线一致收敛于对角线，对角线长度为$\sqrt2$当$m \to \infty$趋于无穷。长度在一致极限下可能减小，但不会增大。

::: lemma lem:asc-length-lsc (长度是下半连续的)
设 $\gamma_j$ 和 $\gamma$ 是连续曲线 $[0, 1] \to \mathbb{R}^n$ 且 $\gamma_j \to \gamma$ 均匀地。则 $\ell(\gamma) \le \liminf_j \ell(\gamma_j)$。
:::

::: proof
固定一个分割 $0 = t_0 < \dots < t_m = 1$。@eq:asc-length中的每一项依赖于分割点 $m + 1$ $\gamma(t_i)$，因此是连续的。
$$ \sum_{i = 1}^m |\gamma(t_i) - \gamma(t_{i-1})| = \lim_{j \to \infty} \sum_{i = 1}^m |\gamma_j(t_i) - \gamma_j(t_{i-1})| \le \liminf_{j \to \infty} \ell(\gamma_j) . $$
对所有划分的上确界即为结论。
:::

::: theorem thm:asc-shortest-curve (最短长度的曲线)
设$K \subseteq \mathbb{R}^n$是紧集，设$p, q \in K$和$L > 0$。设$\Gamma$为满足$\gamma \colon [0, 1] \to K$且具有$\gamma(0) = p$、$\gamma(1) = q$和$|\gamma(s) - \gamma(t)| \le L |s - t|$的所有曲线的集合，对任意$s, t$成立。若$\Gamma$非空，则$\Gamma$中某条曲线在$\Gamma$的所有曲线中长度最小。
:::

::: proof
将$\Gamma$视为$C([0, 1], \mathbb{R}^n)$的子集，赋以上确界范数。它是有界的，因为所有函数值都落在有界集$K$内。它是一致等度连续的，其中每条曲线都满足$\delta = \varepsilon/L$。它是闭集：$\Gamma$中曲线一致收敛的极限$\gamma$取值于闭集$K$，具有相同的端点，并满足利普希茨界，因为$|\gamma_j(s) - \gamma_j(t)| \le L|s - t|$在取极限后仍成立。由@thm:asc-arzela-ascoli可知，取值于$\mathbb{R}^n$的集合$\Gamma$是紧集。

设 $\lambda = \inf_{\gamma \in \Gamma} \ell(\gamma)$，是 $[0, L]$ 中的一个数。选取 $\gamma_j \in \Gamma$，满足 $\ell(\gamma_j) \to \lambda$。一个子列一致收敛于某个 $\gamma \in \Gamma$，且 @lem:asc-length-lsc 给出 $\ell(\gamma) \le \lambda$。因此 $\ell(\gamma) = \lambda$。
:::

$L$的界限对答案限制不大。一条有限长度的曲线$\ell$可以以恒定速度重复描画，参数与弧长成正比。这样得到的曲线具有相同的像，且利普希茨常数为$\ell$。此处不证明这一点。设$L$至少等于从$p$到$q$在$K$中的一条曲线的长度。那么该定理将在$K$中所有有限长度的曲线中找到从$p$到$q$的最短路径。

::: example ex:asc-shortest-curve (绕过障碍物)
设$K$为去掉原点处半径为$\tfrac12$的开圆盘的正方形$[-1, 1]^2$，并设$p = (-1, -1)$和$q = (1, 1)$。从$p$到$q$的线段穿过该圆盘，因此不在$K$中。由@thm:asc-shortest-curve可知存在长度最短的曲线。可以证明，最短曲线沿一条与圆相切的线段，再沿圆弧，然后沿另一条与圆相切的线段。存在两条这样的曲线，分别位于圆盘的两侧，且反射$(x, y) \mapsto (y, x)$将二者互换。因此，长度最短的曲线不一定唯一。
:::

证明并未说明如何寻找最短曲线。它只表明，极小化序列有一个收敛的子序列。这是变分法中的直接方法：由Arzelà-Ascoli定理得到紧性，并利用需要最小化的量的下半连续性。

## 正常族

在复分析中，开集$U \subseteq \mathbb{C}$上的一族全纯函数称为正规族，是指其中每个序列都有子序列，该子序列在$U$的每个紧子集上一致收敛。N5中的Montel定理指出：在$U$的每个紧子集上有界的函数族是正规族。Cauchy积分公式可以在较小的紧集上给出函数导数的界，因此该族在这个较小的紧集上一致等度连续。再由Arzelà-Ascoli定理，并沿一个递增的紧集序列进行对角线论证，即可得到该子序列。N5中的Riemann映射定理通过与@thm:asc-shortest-curve的证明相同的方式，把这样的子序列的极限作为共形映射。

::: check chk:asc-uses
1. 集合$(1, \tfrac12, \dots, \tfrac1k, 0, 0, \dots)$（$k \ge 1$）在$c_0$中是否相对紧？在位置$k$和$k + 1$处的两个分量都是$1$的序列$(0, \dots, 0, 1, 1, 0, \dots)$所成的集合呢？
2. 求从$(0, 0)$到$(1, 1)$的、共有$m$级的楼梯的长度，以及楼梯上某点到对角线的最大距离。
3. 在@thm:asc-shortest-curve中，证明为何处使用了$K$是闭的这一性质？
:::
