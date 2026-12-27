---
title: 马尔可夫划分
---

对于超过$4$的逻辑斯蒂映射，编码是共轭。对于把整个区间映到自身的映射，比如倍增映射和帐篷映射，编码只是半共轭：可数个点，也就是二进制有理数，有两个编码。本节用一个区间划分来编码映射，划分中的每一块都被映到若干块的并集上，并把同样的想法用于第4章中环面上的猫映射。

## 倍增映射

设$D(x) = 2x \bmod 1$是圆$\mathbb{R}/\mathbb{Z}$上的倍增映射，并设
$$ \pi(s) = \sum_{k = 0}^{\infty} \frac{s_k}{2^{k+1}} \bmod 1 $$
其中$s \in \Sigma_2$，它是二进制数字为$s_0 s_1 s_2 \ldots$的数。那么$\pi(\sigma(s)) = 2 \pi(s) - s_0 \equiv D(\pi(s)) \pmod 1$，即@eq:orb-doubling-binary。映射$\pi$是连续的，因为位于同一长度为$n$的柱形集中的序列，对应的数彼此相差不超过$2^{-n}$。它是满射，因为每个数都有二进制展开。它是一一的，除了圆上的二进制有理数$j/2^m$处，这些数有两个展开，比如$\frac12$有$0111\ldots$和$1000\ldots$两个展开，$0$有$\overline{0}$和$\overline{1}$两个展开。因此，按@def:orb-conjugacy的意义，$\pi$是从$\Sigma_2$上的移位到$D$的半共轭，而不是共轭：圆是连通的，而$\Sigma_2$不是。符号$s_k$记录$D^k(x)$位于$[0, \frac12]$还是$[\frac12, 1]$。

## 区间上的马尔可夫分割

::: definition def:symb-markov-partition (马尔可夫分割)
设$f \colon [0, 1] \to [0, 1]$连续，并设$0 = c_0 < c_1 < \cdots < c_m = 1$，其中各区间为$J_i = [c_{i-1}, c_i]$。如果$f$在每个$J_i$上严格单调，且$f$把集合$\{ c_0, \ldots, c_m \}$映到自身，那么区间$J_1, \ldots, J_m$构成$f$的一个**马尔可夫划分**。其转移矩阵$M$在$J_j \subseteq f(J_i)$时$M_{ij} = 1$，否则$M_{ij} = 0$。
:::

由于$f$在$J_i$上单调，并把两端映到点$c_p$和$c_q$，像$f(J_i)$就是$c_p$与$c_q$之间的区间，也就是满足$M_{ij} = 1$的区间$J_j$的并。如果存在$c > 1$，使得只要$x$和$y$位于同一个$J_i$中就有$|f(x) - f(y)| \ge c\, |x - y|$，那么该映射在划分上是扩张的。

::: proposition prop:symb-markov-semiconjugacy (马尔可夫划分的编码)
设$J_1, \ldots, J_m$是$f$的一个马尔可夫划分，其转移矩阵为$M$，且$f$在其上是扩张的，并设$\Sigma_M$是@eq:symb-sigma-a在符号$1, \ldots, m$上的子移位。对每个$s \in \Sigma_M$，恰有一个点$\pi(s)$，使得对所有$n \ge 0$都有$f^n(\pi(s)) \in J_{s_n}$。映射$\pi \colon \Sigma_M \to [0, 1]$连续且满射，并且$\pi \circ \sigma = f \circ \pi$。点$x$在$\pi$下的原像恰有一个，除非它的轨道遇到某个点$c_j$。
:::

::: proof
设$s \in \Sigma_M$和$n \ge 0$。令$K_n = J_{s_n}$，并对$k = n - 1, \ldots, 0$设$K_k$为满足$f(x) \in K_{k+1}$的$x \in J_{s_k}$的集合。由于$K_{k+1} \subseteq J_{s_{k+1}} \subseteq f(J_{s_k})$和$f$是从$J_{s_k}$到$f(J_{s_k})$的同胚，每个$K_k$都是非空闭区间，被$f$映满$K_{k+1}$，且$|K_k| \le |K_{k+1}|/c$。因此，满足$f^k(x) \in J_{s_k}$（对$k \le n$）的点$K^{(n)}(s) = K_0$组成的集合是一个闭区间，长度至多为$c^{-n}$。这些区间随$n$嵌套，所以它们恰好交于一点$\pi(s)$。如果$s$和$t$在第$n$位之前都相同，那么$\pi(s)$和$\pi(t)$都在$K^{(n)}(s)$中，彼此相差不超过$c^{-n}$，所以$\pi$是连续的。点$f(\pi(s))$对所有$n$都满足$f^n(f(\pi(s))) \in J_{s_{n+1}}$，所以由唯一性可知它就是$\pi(\sigma(s))$。

设$x \in [0, 1]$。选择满足$x \in J_{s_0}$的$s_0$。一旦选定满足$f^n(x) \in J_{s_n}$的$s_n$，点$f^{n+1}(x)$就落在满足$M_{s_n j} = 1$的区间之并$f(J_{s_n})$（即$J_j$）中，因此我们可以在这些区间中选出满足$f^{n+1}(x) \in J_{s_{n+1}}$的$s_{n+1}$。这就得到满足$\pi(s) = x$的$s \in \Sigma_M$。如果$x$的轨道不与任何$c_j$相交，那么每个$f^n(x)$都恰好位于一个$J_i$内部，因此这些选择是被迫的。
:::

对于帐篷映射$T(x) = 1 - |2x - 1|$，取点$0, \frac12, 1$，两个区间都被映满$[0, 1]$，转移矩阵中只有$1$，且$T$是扩张的，$c = 2$。所以编码映射$\pi$是从$\Sigma_2$上的全移位到$T$上的半共轭，并通过@prop:orb-tent-logistic映到参数$\mu = 4$的逻辑斯蒂映射。点$0, \frac12, \frac23, 1$给出更细的马尔可夫划分，因为$T(\frac12) = 1$、$T(1) = 0$和$T(\frac23) = \frac23$。它画在@fig:symb-markov中。

::: figure fig:symb-markov {fig=n10-symb-markov panels=2 width=1.0}
帐篷映射的一个马尔可夫划分。（a）$T$的图像，点$0, \frac12, \frac23, 1$标在两个坐标轴上，它们把$[0, 1]$分成$J_1 = [0, \frac12]$、$J_2 = [\frac12, \frac23]$和$J_3 = [\frac23, 1]$。于是$T(J_1) = J_1 \cup J_2 \cup J_3$，$T(J_2) = J_3$，$T(J_3) = J_1 \cup J_2$。（b）@eq:symb-tent-matrix的转移矩阵$M$的图像。
:::

转移矩阵是
$$ M = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix} . $$ {#eq:symb-tent-matrix}
三个区间的长度$(\frac12, \frac16, \frac13)$是$M$的属于特征值$2$的特征向量，因为$T$将每个$J_i$的长度加倍，而$(M\ell)_i$是$T(J_i)$的长度。$M$的特征值为$2$、$-1$和$0$，因此$\operatorname{tr} M^n = 2^n + (-1)^n$。帐篷映射有$2^n$个点具有$T^n(x) = x$，这是一个不同的数值。差异来自其轨道经过划分点的那些点。固定点$\frac23$位于$J_2$和$J_3$中，由于$M_{22} = M_{33} = 0$，其编码为$\overline{23}$和$\overline{32}$，对应两个周期为$2$的点，且无不动点。半共轭在一小部分点上改变了周期点的计数，而@exr:symb-tent-markov记录了这种变化。

## 猫映射

第4章的猫映射是环面$\mathbb{R}^2/\mathbb{Z}^2$上由矩阵$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$给出的映射。它的特征值是$\lambda = \varphi^2 = 2.618$和$\lambda^{-1}$，对应的单位特征向量是$u = (\varphi, 1)/\nu$和$v = (-1, \varphi)/\nu$，其中$\nu = \sqrt{\varphi^2 + 1}$。该映射沿$u$拉伸$\lambda$，沿$v$压缩$\lambda^{-1}$。Adler 和 Weiss 找到了它到两个矩形的一个马尔可夫划分，矩形的边分别沿$u$和$v$[@adler1970]。设$R_1$为以$0$为角点、边沿$(\varphi/\nu) u$和$(\varphi/\nu) v$的正方形，设$R_2$为以$(\varphi/\nu) v$为角点、边沿$(1/\nu) u$和$(1/\nu) v$的正方形。它们的面积之和为$(\varphi^2 + 1)/\nu^2 = 1$，它们画在@fig:symb-cat-markov中。

::: figure fig:symb-cat-markov {fig=n10-symb-cat-markov panels=2 width=1.0}
猫映射的马尔可夫划分。（a）正方形$R_1$和$R_2$，其边沿不稳定方向$u$和稳定方向$v$，旁边是单位正方形；它们合起来构成$\mathbb{Z}^2$的一个基本域。（b）像$A(R_1)$和$A(R_2)$，是沿$u$的细长矩形，画在由$R_1$和$R_2$的平移铺成的平面之上。像$A(R_1)$从一侧到另一侧横穿$R_1$的两个平移和$R_2$的一个平移，而$A(R_2)$各横穿一个。
:::

$R_1$和$R_2$的$\mathbb{Z}^2$平移铺满平面，所以这两个正方形投影成环面的一个划分。如@fig:symb-cat-markov所示，每个像$A(R_i)$都沿$u$从一侧到另一侧完整地横穿投影矩形$R_j$，共穿过$M_{ij}$条带。
$$ M = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix} . $$
这就是二维的马尔可夫性质：像沿扩张方向完全穿过各块。用轨道在正向和反向时间上经过的条带序列来编码一个点。这给出$M$的双侧边移位（@exr:symb-edge-shift），它的五条边对应五个条带。它还给出到环面的一个半共轭，在边界轨道之外是一一的[@adler1970]。证明与@prop:symb-markov-semiconjugacy的证明相同，只是在两个方向上进行，用嵌套矩形代替嵌套区间；第9章给出了马蹄映射的证明。$M^n$的迹是$\lambda^n + \lambda^{-n}$，而猫映射有$\lambda^n + \lambda^{-n} - 2$个满足$A^n x = x$的点；与帐篷映射一样，差异来自边界。

::: check chk:symb-markov
1. 求行程为$s = \overline{01}$的点$\pi(s)$，并验证$D$把它映到$\pi(\overline{10})$。
2. 把$[0, 1]$用点$0, \frac13, 1$划分，这是帐篷映射的马尔可夫划分吗？
3. 计算矩阵 @eq:symb-tent-matrix的 $\operatorname{tr} M^2$，并列出其计数为 $T^2(x) = x$的点的编号。
:::
