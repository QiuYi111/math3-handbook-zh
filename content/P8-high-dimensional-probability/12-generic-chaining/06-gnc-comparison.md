---
title: 与高斯过程的比较
---

上界对次高斯增量成立，下界对高斯过程成立。两个界合起来可以比较两个过程，而无需计算$\gamma_2$。

::: theorem thm:gnc-comparison (比较) {lean="none: it rests on thm:gnc-majorizing"}
设$(X_t)_{t \in T}$为中心化过程，$(Y_t)_{t \in T}$为中心化高斯过程，$K \ge 0$为数，且
$$ \lVert X_s - X_t \rVert_{\psi_2} \le K \, \big( \mathbb{E} (Y_s - Y_t)^2 \big)^{1/2} \qquad (s, t \in T) . $$ {#eq:gnc-comparison-increments}
那么，存在通用常数$C$，使得
$$ \mathbb{E} \sup_{t \in T} X_t \le C K \, \mathbb{E} \sup_{t \in T} Y_t . $$ {#eq:gnc-comparison}
如果$(X_t)$不中心化，$\mathbb{E} \sup_{s, t \in T} \lvert X_s - X_t \rvert \le C K \, \mathbb{E} \sup_{t \in T} Y_t$仍然成立。
:::

::: proof
设$d$为$(Y_t)$的典范度量。由@eq:gnc-comparison-increments可知，$(X_t)$关于$d$具有次高斯增量，常数为$K$。因此，由@thm:gnc-upper和@thm:gnc-majorizing的下界可得$\mathbb{E} \sup_t X_t \le 3.5 \, K \, \gamma_2(T, d) \le (3.5/c) \, K \, \mathbb{E} \sup_t Y_t$。对于非中心化的过程，使用@eq:gnc-upper-pairs。
:::

对于高斯过程$(X_t)$，苏达科夫与费内克的定理指出，其结论中的常数为$1$。

::: example ex:gnc-signs (符号与高斯变量)
设$T \subseteq \mathbb{R}^n$有界，设$\varepsilon_1, \ldots, \varepsilon_n$为独立的随机符号，$X_t = \sum_i \varepsilon_i t_i$，$Y_t = \sum_i g_i t_i$。由@prop:sgv-sum可知，增量满足@eq:gnc-comparison-increments，其中$K$为通用常数。因此@eq:gnc-comparison成立。损失有多大？

*球面。* 对于$T = S^{n-1}$，上确界就是两个向量的长度。符号给出$\sqrt n$，高斯均值在$\sqrt{n - 1}$和$\sqrt n$之间。没有损失。

*坐标向量。* 对于$T = \{e_1, \ldots, e_n\}$，随机符号的最大值的均值为$1 - 2^{1-n} < 1$。高斯最大值以$\sqrt{2 \log n}$的量级增长。因此@eq:gnc-comparison没有逆命题。
:::

@fig:gnc-comparison展示了两个集合。

::: figure fig:gnc-comparison {fig=p8-gnc-comparison width=1.0 panels=2}
上确界的均值随维度$n$的变化：随机符号（虚线）和高斯变量（实线）。（a）单位球面，两条曲线几乎重合。（b）坐标向量，随机符号始终低于$1$。图（b）的横轴为对数刻度。
:::

## 切维不等式用于亚高斯矩阵

@thm:gcp-chevet的证明使用了高斯矩阵的精确协方差。比较定理只需要增量的上界，因此也适用于其他元素。如同第8章一样，$r(T) = \sup_{x \in T} \lvert x \rvert$。

::: corollary cor:gnc-chevet (切维不等式用于亚高斯矩阵) {lean="none: it rests on thm:gnc-comparison"}
设$A$为一个$m \times n$矩阵，各元素$a_{ij}$相互独立，均值为$0$，且$\lVert a_{ij} \rVert_{\psi_2} \le K$。设$T \subseteq \mathbb{R}^n$和$S \subseteq \mathbb{R}^m$有界且非空。则
$$ \mathbb{E} \sup_{x \in T, \, y \in S} \langle Ax, y \rangle \le C K \big( r(S) \, w(T) + r(T) \, w(S) \big) . $$ {#eq:gnc-chevet}
:::

证明时，与$Y_{x,y} = r(S) \langle g, x \rangle + r(T) \langle h, y \rangle$作比较，其中$g$和$h$是独立的标准高斯向量（@exr:gnc-chevet）。与@thm:gcp-chevet不同，不需要对点$0$或球面附加任何条件。当两个集合都是单位球面时，@eq:gnc-chevet仍为$\mathbb{E} \lVert A \rVert \le CK(\sqrt n + \sqrt m)$。

::: example ex:gnc-sparse (稀疏向量的范数)
设$n = 10{,}000$，$m = 100$，设$T$为$\mathbb{R}^n$中满足下列条件的单位向量组成的集合：至多有$s = 5$个元素不为$0$；且设$S = S^{m-1}$。由@prop:gcp-width-table得$w(T) \le \sqrt s + \sqrt{2 s \log(en/s)} < 11.6$。因此，对于随机符号矩阵，$\mathbb{E} \sup_{x \in T} \lvert Ax \rvert \le CK (11.6 + 10)$，而$\mathbb{E} \lVert A \rVert$的数量级为$\sqrt n + \sqrt m = 110$。
:::

## 小变量的凸包

在第12.1节中，该过程是标准差像$1/\sqrt{\log k}$那样递减的变量序列。每一个有界的高斯过程都源自这样的序列。

::: proposition prop:gnc-hull (序列的凸包) {lean="none: it rests on thm:gnc-majorizing"}
设$(X_t)_{t \in T}$为中心化高斯过程，对某个点$t_0$有$X_{t_0} = 0$，且$M = \mathbb{E} \sup_t X_t < \infty$。存在变量$Y_1, Y_2, \ldots$，它们与该过程联合高斯，均值为$0$，使得
$$ \lVert Y_k \rVert_{L^2} \le \frac{CM}{\sqrt{1 + \log k}} \qquad (k \ge 1) , $$ {#eq:gnc-hull}
且每个$X_t$都是$0, Y_1, Y_2, \ldots$的凸组合在$L^2$中的极限
:::

若没有关于$t_0$的假设，该结论对差值$X_t - X_{t_0}$成立。变量$Y_k$是链中经过缩放的连接项，$X_t$是其所有连接项之和（@exr:gnc-hull）。反之，设@eq:gnc-hull成立。凸包上的上确界等于序列上的上确界，因此由@prop:chn-gap的并界可得$\mathbb{E} \sup_t X_t \le \mathbb{E} \sup_k \lvert Y_k \rvert \le 2.1 \, CM$。

::: check chk:gnc-comparison
1. 在@thm:gnc-comparison中，让$T$有两个点。那么@eq:gnc-comparison是什么不等式？
2. 过程$(X_t)$只满足$\mathbb{E}(X_s - X_t)^2 \le \mathbb{E}(Y_s - Y_t)^2$，没有其他条件时，@thm:gnc-comparison是否成立？进行检验：取$n$个独立变量，以概率为$\mathbb{P}(X_i = \sqrt n) = \frac1n$取该值，否则取$X_i = 0$，两种情况都减去各自的均值。
:::
