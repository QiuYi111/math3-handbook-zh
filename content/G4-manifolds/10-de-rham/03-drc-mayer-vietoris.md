---
title: 迈耶-维托里斯序列
---

圆周是两个开弧$U$和$V$的并。每条弧都与区间微分同胚，所以在次数$1$上没有上同调。重叠部分$U \cap V$有两个连通分支。$S^1$上的闭形式在$U$和$V$上都是恰当的，而这两个原函数在$U \cap V$的每个连通分支上相差一个常数。如果两个常数不同，原函数就不能粘合。该形式的类就是这个差值。本节把这个论证变成正合序列，用它由各部分的上同调计算并集的 de Rham 群。

## 形式的短正合序列

设$M = U \cup V$，其中$U$和$V$是开集。限制给出线性映射
$$ 0 \to \Omega^k(M) \xrightarrow{\ \alpha\ } \Omega^k(U) \oplus \Omega^k(V) \xrightarrow{\ \beta\ } \Omega^k(U \cap V) \to 0 , $$ {#eq:drc-short-exact}
$$ \alpha(\omega) = (\omega|_U, \ \omega|_V), \qquad \beta(\mu, \nu) = \nu|_{U \cap V} - \mu|_{U \cap V} . $$

::: lemma lem:drc-short-exact (恰当性) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
序列@eq:drc-short-exact是正合的，且$\alpha$和$\beta$与$d$可交换。
:::

::: proof
限制与$d$可交换，因为$d$是局部的。若$\alpha(\omega) = 0$，则在$U$和$V$上都有$\omega = 0$，所以$\omega = 0$。接着$\beta \circ \alpha = 0$。若$\beta(\mu, \nu) = 0$，则$\mu$和$\nu$在$U \cap V$上一致，可粘合为$M$上的形式$\omega$，满足$\alpha(\omega) = (\mu, \nu)$。所以序列在中间项处正合。对最后一项，取单位分解$\{\rho_U, \rho_V\}$，满足$\operatorname{supp} \rho_U \subseteq U$和$\operatorname{supp} \rho_V \subseteq V$（@thm:pou-partition-exists）。令$\sigma \in \Omega^k(U \cap V)$。形式$\rho_V \sigma$在$U \setminus V$的每一点附近都是$0$，所以以$0$延拓得到$U$上的光滑形式。同样，$\rho_U \sigma$以$0$延拓到$V$。则
$$ \beta(-\rho_V \sigma, \ \rho_U \sigma) = \rho_U \sigma + \rho_V \sigma = \sigma , $$
且$\beta$是满射。
:::

注意下标是交叉的：支集在$V$中的函数$\rho_V$乘以$\sigma$，得到$U$上的形式。

## 连接映射

设$\sigma$是$U \cap V$上的闭$k$-形式。按证明中的做法提升它：$\beta(-\rho_V\sigma, \rho_U\sigma) = \sigma$。作用$d$。配对$\big( -d(\rho_V\sigma), \ d(\rho_U\sigma) \big)$在$\beta$下的像是$d\sigma = 0$。所以由正合性，它是一个$M$上的形式$\omega$的像。在$U \cap V$上，$d\rho_V = -d\rho_U$因为$\rho_U + \rho_V = 1$，所以
$$ \omega = \begin{cases} d\rho_U \wedge \sigma & \text{on } U \cap V , \\ 0 & \text{outside } U \cap V . \end{cases} $$ {#eq:drc-connecting}
确实$d(\rho_U\sigma) = d\rho_U \wedge \sigma$，而且$d\rho_U$在$\operatorname{supp}\rho_U \cap \operatorname{supp}\rho_V \subseteq U \cap V$之外为$0$。形式$\omega$是闭的，因为$\alpha(d\omega) = 0$。

::: definition def:drc-connecting-map (连接映射) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
覆盖$\{U, V\}$的连接映射是由$\delta[\sigma] = [\omega]$给出的线性映射$\delta \colon H^k(U \cap V) \to H^{k+1}(M)$，其中$\omega$是形式@eq:drc-connecting。
:::

这是同调代数中连接同态的一个情形（@thm:exsq-long-exact）。类$[\omega]$不依赖于所做的选择。$\sigma$的任意提升与$(-\rho_V\sigma, \rho_U\sigma)$相差$\alpha(\tau)$，其中$\tau$是$M$上的形式，这使$\omega$改变一个恰当形式$d\tau$。若$\sigma = d\lambda$是恰当的，则对$d(-\rho_V\lambda, \rho_U\lambda)$是$\sigma$的提升，其$d$为$0$。于是$\omega$是恰当的，且$\delta[\sigma] = 0$。

## 长正合序列

::: theorem thm:drc-mayer-vietoris (Mayer-Vietoris序列) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$M = U \cup V$，且$U$与$V$为开集。序列
$$ \cdots \to H^k(M) \xrightarrow{\ \alpha^*\ } H^k(U) \oplus H^k(V) \xrightarrow{\ \beta^*\ } H^k(U \cap V) \xrightarrow{\ \delta\ } H^{k+1}(M) \xrightarrow{\ \alpha^*\ } \cdots $$ {#eq:drc-mayer-vietoris}
是正合的。它从$0 \to H^0(M)$开始，$\alpha^*$、$\beta^*$是$\alpha$和$\beta$诱导的映射。
:::

这就是**Mayer-Vietoris序列**。正合序列就是@def:quo-exact-sequence中的那些：每个映射的像等于下一个映射的核。@fig:drc-staircase把该序列画成阶梯形，每个次数对应一级台阶。

::: proof
1. 在$H^k(U) \oplus H^k(V)$处。由于$\beta \circ \alpha = 0$，$\alpha^*$的像包含于$\beta^*$的核中。设$(\mu, \nu)$在$U \cap V$上闭合且满足$\beta(\mu, \nu) = d\lambda$。由@lem:drc-short-exact写出$\lambda = \beta(\lambda_U, \lambda_V)$。则$(\mu - d\lambda_U, \nu - d\lambda_V)$是闭形式，并且在$\beta$下的像是$0$。因此它是$M$上的闭形式$\omega$的$\alpha(\omega)$，且$\alpha^*[\omega] = [(\mu, \nu)]$。
2. 在$H^k(U \cap V)$处。若$\sigma = \beta(\mu, \nu)$且$\mu, \nu$是闭形式，就取这个提升。其$d$是$0$，因此$\omega = 0$且$\delta[\sigma] = 0$。反之，设$\delta[\sigma] = 0$，则@eq:drc-connecting的形式$\omega$等于$d\tau$。于是这对$(-\rho_V\sigma, \rho_U\sigma) - \alpha(\tau)$是闭的，并且在$\beta$下的像是$\sigma$。
3. 在$H^{k+1}(M)$处。对@eq:drc-connecting中的$\omega$，$\alpha(\omega) = d(-\rho_V\sigma, \rho_U\sigma)$是正合的，因此$\alpha^* \circ \delta = 0$。反之，设$\omega$是闭形式且满足$\alpha(\omega) = d(\mu, \nu)$。则$\sigma = \beta(\mu, \nu)$满足$d\sigma = \beta(\alpha(\omega)) = 0$。取$\sigma$的提升$(\mu, \nu)$，连接映射就还原出$\omega$，因此$\delta[\sigma] = [\omega]$。
4. 在$H^0(M)$处。$M$上的函数若在$U$和$V$上都为$0$，它就是$0$。
:::

::: figure fig:drc-staircase {fig=g4-drc-staircase width=1.0}
$S^2 = U \cup V$的Mayer-Vietoris序列，其中$U$和$V$分别是去掉北极和南极的球面。每一行对应一个次数，包含$H^k(S^2)$、$H^k(U) \oplus H^k(V)$和$H^k(U \cap V)$，连接映射$\delta$向下走到下一行。各维数写在方框中。从$H^1(U \cap V) \cong \mathbb{R}$到$H^2(S^2)$的一步是同构。
:::

## 回到圆周

设$U$和$V$是分别去掉点$(0, -1)$和点$(0, 1)$后的圆周。则$U \cap V = A \sqcup B$，其中$A$是开的右半圆弧，$B$是开的左半圆弧，如@fig:drc-mayer-vietoris所示。$U$和$V$各是一段弧，都微分同胚于$\mathbb{R}$，所以其上同调在次数$0$处为$\mathbb{R}$，在次数$1$处为$0$。该序列为
$$ 0 \to H^0(S^1) \to \mathbb{R}^2 \xrightarrow{\ \beta^*\ } \mathbb{R}^2 \xrightarrow{\ \delta\ } H^1(S^1) \to 0 . $$
映射$\beta^*$将常数对$(a, b)$送至函数$b - a$，该函数定义在$A$和$B$上，因此其像为对角线，维数为$1$。由精确性可知$\delta$是满射，其核的维数为$1$，且$H^1(S^1) \cong \mathbb{R}^2 / \text{diagonal} \cong \mathbb{R}$。这与@prop:drc-circle一致。

::: figure fig:drc-mayer-vietoris {fig=g4-drc-mayer-vietoris width=1.0}
圆周的连接映射。（a）两段弧$U$和$V$及其交集，交集的两个连通分支是右侧的$A$和左侧的$B$。（b）单位分解的函数$\rho_U$随角度的变化。它在最低点附近为$0$，在$A$上上升到$1$，再在$B$上回落到$0$。（c）对应于函数$\sigma$的形式$\omega = d\rho_U \wedge \sigma$，该函数在$A$上取$1$，在$B$上取$0$。它是位于$A$上的鼓包形式，积分值为$1$。
:::

连接映射可以算出来。设$\sigma$在$A$上为$1$，在$B$上为$0$，它是$U \cap V$上的闭$0$形式。由@eq:drc-connecting，$\delta[\sigma]$是$A$上的$1$形式$d\rho_U$的类，并按$0$延拓。函数$\rho_U$在最低点附近为零，而该点不在$U$中。由于$\rho_U = 1 - \rho_V$，它在最高点附近等于$1$，而该点不属于$V$。沿$A$逆时针走，$\rho_U$从最低点附近的$0$上升到最高点附近的$1$。因此
$$ \int_{S^1} \delta[\sigma] = \int_A d\rho_U = 1 - 0 = 1 , $$
且由@prop:drc-circle得到$\delta[\sigma] = \frac{1}{2\pi}[d\theta]$。积分值为$1$的鼓包形式生成$H^1(S^1)$，正如$d\theta$一样。

::: check chk:drc-mayer-vietoris
1. 在圆周的例子中，直接求出$\delta$在$H^0(U \cap V) \cong \mathbb{R}^2$中的核。
2. 设$M = U \sqcup V$是不交并。Mayer-Vietoris序列说明什么？
3. 为什么@lem:drc-short-exact的证明要把$\sigma$乘以$\rho_V$，而不是乘以$\rho_U$，来得到$U$上的形式？
:::
