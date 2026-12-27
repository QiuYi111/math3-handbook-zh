---
title: 混沌意味着什么
---

逻辑斯蒂映射 $L(x) = 4x(1 - x)$ 在单个变量中展现了与洛伦兹系统相同的效应。@fig:chao-sensitive 追踪两条初始相距 $10^{-10}$ 的轨道。它们的距离平均每步加倍，所以约 $32$ 步后就与区间一样大。存储 $16$ 位数字的计算机每步丢失一个二进制位的初始信息，过 $53$ 步后便一位不剩。

::: figure fig:chao-sensitive {fig=n10-chao-sensitive panels=1 width=0.8}
轨道 $x_0 = 0.3$ 与 $y_0 = 0.3 + 10^{-10}$ 在 $L(x) = 4x(1 - x)$ 下距离 $|x_n - y_n|$ 的对数图，其中 $0 \le n \le 45$，用 $60$ 位小数计算。虚线是 $10^{-10} \cdot 2^n$。该距离大致沿虚线变化，有时略低于它；直到接近 $n = 32$ 时达到 $0.4$，之后便在 $1$ 以下游走。
:::

敏感依赖本身并不是混沌。实数轴上的映射 $x \mapsto 2x$ 会把任何两条轨道分开，然而除 $0$ 外，每条轨道都以最有秩序的方式趋于无穷。混沌需要轨道返回并混合。Devaney 的定义要求两种返回。设 $f \colon X \to X$ 是度量空间上的连续映射。若存在 $\delta > 0$，使得对每个 $x \in X$ 和每个 $\varepsilon > 0$，都存在点 $y$ 满足 $d(x, y) < \varepsilon$，以及 $n \ge 0$ 满足 $d(f^n(x), f^n(y)) \ge \delta$，则称该映射对初始条件敏感依赖。这就是把 N4 中的 @def:dep-sensitive 里的时间 $t$ 换成步 $n$。

::: definition def:chao-devaney (Devaney 意义下的混沌)
度量空间上的连续映射 $f \colon X \to X$ 称为 **Devaney 意义下的混沌**，如果

1. $f$是拓扑传递的（@def:symb-transitive）。
2. $f$的周期点在$X$中是稠密的，且
3. $f$对初值有敏感依赖性。
:::

第一个条件说明轨道可以从每一个区域传递到其他所有区域，因此空间不能被分成两个不相交的不变部分。第二个条件提供了一个稠密而有序的轨道骨架。第三个条件使得轨道在固定精度下无法预测。后来发现，第三个条件是由前两个条件所推导出的。

::: theorem thm:chao-banks (Banks、Brooks、Cairns、Davis 和 Stacey)
设$X$为一个无限度量空间，设$f \colon X \to X$是连续的、拓扑传递的且具有稠密的周期点。则$f$对初值具有敏感依赖性。
:::

::: proof
$X$的一个有限稠密子集将是闭集，因此它就是整个$X$。所以$f$有无穷多个周期点，其中两个周期点$q_1$和$q_2$具有不相交的轨道$O_1$和$O_2$。令$\delta_0 = d(O_1, O_2) > 0$为$O_1$中一点到$O_2$中一点的最小距离。对每一个$x \in X$，由三角不等式可知，两个轨道中的一个距离$x$至少为$\delta_0/2$。令$\delta = \delta_0/8$。

设$x \in X$和$0 < \varepsilon < \delta$，设$U$是以$x$为中心、半径为$\varepsilon$的球。取一个周期为$n$的周期点$p \in U$，以及一个轨道与$x$的距离至少为$4\delta$的周期点$q$。该集合
$$ V = \bigcap_{i = 0}^{n} f^{-i}\bigl(B(f^i(q), \delta)\bigr) $$
是开放的，并且包含$q$。由传递性可知，存在一个$y \in U$和一个$k \ge 1$，满足$f^k(y) \in V$。选取一个$j$，使其满足$0 \le nj - k \le n$，并令$m = nj$。则$f^m(p) = p$成立，且$f^m(y) = f^{m - k}(f^k(y))$位于$\delta$之内$f^{m - k}(q)$的邻域中。现在$d(p, f^{m - k}(q)) \ge 4\delta - \varepsilon > 3\delta$，所以
$$ d(f^m(p), f^m(y)) \ge d(p, f^{m - k}(q)) - d(f^{m - k}(q), f^m(y)) > 2\delta . $$
因此，$f^m(x)$ 到 $f^m(p)$ 或 $f^m(y)$ 的距离至少为 $\delta$，且 $p$ 和 $y$ 到 $x$ 的距离都小于 $\varepsilon$。
:::

该定理使定义的检验变得简单：只需验证前两个条件。

::: proposition prop:chao-examples (混沌映射)
以下映射在 Devaney 意义下是混沌的：对 $N \ge 2$，$\Sigma_N$ 上的移位映射 $\sigma$；$[0, 1]$ 上的帐篷映射 $T$ 和逻辑映射 $L = f_4$；以及 $T^2$ 上的猫映射 $f_A$。
:::

::: proof
由@thm:chao-banks，我们需要传递性和稠密的周期点。对移位映射，由@thm:symb-shift知周期点稠密，由@prop:symb-dense-orbit知存在稠密轨道，因此 $\sigma$ 是传递的。

对于帐篷映射，$T^n$ 在每个区间 $I_{n,j} = [j 2^{-n}, (j + 1) 2^{-n}]$ 上是线性的，斜率为 $\pm 2^n$，并将 $I_{n,j}$ 映射到 $[0, 1]$。因此，$T^n(x) - x$ 在 $I_{n,j}$ 上变号，从而在 $n$ 处保持一个周期点，由 @thm:intermediate-value 实现。每个开集都包含某些 $I_{n,j}$，因此周期点是稠密的，且 $T^n$ 将开集映射到 $[0, 1]$，所以 $T$ 是遍历的。

@prop:orb-tent-logistic 的共轭 $h$ 是一个同胚，满足 $h \circ T = L \circ h$。它把周期点映为周期点，把开集映为开集，因此这两个性质都从 $T$ 传到 $L$。

对于猫映射，由@prop:sst-cat-periodic知周期点稠密。令 $e_u$ 为 $A$ 对应于特征值 $\lambda = \frac{3 + \sqrt5}{2}$ 的单位特征向量。由@prop:sst-cat-dense-lines和 $T^2$ 的紧致性，对任意 $r > 0$，存在长度 $\ell_r$，使得每个线段 $\{ z + t e_u : 0 \le t \le \ell_r \}$ 都与每个半径为 $r$ 的球相交。开集 $U$ 包含一个线段 $\{ z + t e_u : 0 \le t \le \ell \}$，$f_A^n$ 把它映为同方向、长度为 $\lambda^n \ell$ 的线段。一旦 $\lambda^n \ell \ge \ell_r$，这个线段就与每个半径为 $r$ 的球相交，因此 $f_A$ 是传递的。
:::

倍增映射也是混沌的（@exr:chao-doubling-devaney）。紧致空间之间的共轭保持敏感依赖性，但在其他空间上未必如此（@exr:chao-banks-finite）。上述证明通过仅将前两个条件迁移过去，避免了这一问题。

::: pitfall pit:chao-li-yorke
“混沌”一词有多种含义。李和约克用它来指有混乱集的映射（@def:logi-scrambled），@thm:logi-li-yorke由周期为 3 的点给出了一个这样的映射。按这种意义混沌的映射可以有一个吸引周期轨，几乎每条轨道都趋向它，如逻辑映射在 $\mu = 3.835$ 处。Devaney 的定义涉及整个 $X$，因此排除了这种情况。其他作者则要求正的拓扑熵，这是下一节的主题。
:::

::: check chk:chao-definition
1. 由 $\alpha$ 给出的无理旋转 $R_\alpha$ 在 Devaney 意义下是混沌的吗？哪些条件成立？
2. 证明$T \circ T$恰好有$4$个不动点，并求出它们。
3. 在证明@thm:chao-banks时，为什么两个周期轨道必须不相交，而不仅是两个不同的点？
:::
