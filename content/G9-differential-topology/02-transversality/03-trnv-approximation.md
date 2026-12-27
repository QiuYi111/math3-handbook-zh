---
title: 连续映射变为光滑映射
---

一条直线上的连续函数可以被一个光滑函数在附近替代：取平均值。在弯曲流形$N$上，不存在平均值，因为$N$上两个点的和没有意义。解决方法是将$N$嵌入到欧几里得空间中，在那里取平均值，然后将结果映射回$N$。这个映射称为退化，本节首先构建它。

## 小函数。

@thm:pou-partition-exists的证明对带边界的流形$X$同样成立：在半空间坐标卡中，使用$\mathbb{R}^m$上隆起函数（bump function）的限制。因此$X$具有光滑单位分解，并且像@prop:pou-cutoff那样，对闭集有截断函数。下一个引理把局部界转化为一个光滑界。

::: lemma lem:trnv-small-function (由局部界得到一个界。) {lean="none: Mathlib has the partitions of unity that the proof uses, and no statement in this form"}
设$(V_i)$是$X$的一个开覆盖，并对每个$i$给定一个数$c_i > 0$。则存在光滑函数$\eta \colon X \to (0, \infty)$，使得每个$x \in X$都有指标$i$，满足$x \in V_i$和$\eta(x) \leq c_i$。
:::

::: proof
设$(\psi_i)$是从属于$(V_i)$的光滑单位分解，并设$\eta = \sum_i c_i \psi_i$。在$x$处，只有有限多个$\psi_i(x)$不为$0$，而$\eta(x)$是这些数$c_i$的加权平均。因此$\eta(x)$至多是这些$c_i$中最大的一个，并且对这个$i$有$x \in V_i$。
:::

## 带收缩的邻域。

由@thm:msrd-whitney，我们可取$N$为某个$\mathbb{R}^K$的子流形，且是闭集。本章中$|y - y'|$表示$\mathbb{R}^K$中的距离。@fig:trnv-retraction显示了我们要的邻域。

::: figure fig:trnv-retraction {fig=g9-trnv-retraction width=0.95}
平面上由两个分支组成的子流形$N$——$x$轴和曲线$y = 2/x$（其中$x > 0$）——在原点附近及其右侧的情形。阴影邻域$U$由短的法线段组成。收缩$\rho$把每条线段映到它在$N$上的点；这里将点$u$映到$\rho(u)$。两个分支在无穷远处彼此靠近，因此那里的线段必须变短。
:::

::: lemma lem:trnv-retraction (光滑收缩。) {lean="none: Mathlib has no tubular neighbourhoods"}
设$N \subseteq \mathbb{R}^K$是嵌入子流形，无边界。存在开集$U \subseteq \mathbb{R}^K$，满足$N \subseteq U$；又存在光滑映射$\rho \colon U \to N$，使得对每个$y \in N$有$\rho(y) = y$，并且$\rho$是淹没。
:::

::: proof
*计划。* 正规丛$NN$上的映射$E(y, v) = y + v$沿零截面是局部微分同胚。我们找到一个随$y$变化的半径，使得$E$是单射。然后取$\rho$为$E$的逆，再复合到$N$的投影。对于紧致的$N$，这就是@thm:vbd-tubular。

正规丛$NN = \{ (y, v) : y \in N, \ v \perp T_yN \}$是维数为$K$的流形（@prop:vbd-normal-subbundle）。在$(y, \mathbf{0})$处，$E$的微分在$T_yN$上以及在法空间上都是恒等映射，因此是同构。对$y \in N$和$c > 0$，令$V_c(y)$为满足$|y' - y| < c$和$|v'| < c$的二元组$(y', v') \in NN$的集合。由@thm:tgt-inverse-function，当$c$足够小时，$E$把$V_c(y)$微分同胚地映到一个开集上。令$R(y)$为所有这样的$c \leq 1$的上确界。那么$E$在$V_{R(y)}(y)$上也是微分同胚，因为该集合是较小集合的并。

若$|y - y'| < R(y)$，则$V_c(y') \subseteq V_{R(y)}(y)$对$c = R(y) - |y - y'|$成立。因此$R(y') \geq R(y) - |y - y'|$。当$|y - y'| \geq R(y)$时此式也成立。故$|R(y) - R(y')| \leq |y - y'|$，并且$R$连续。

设$D = \{ (y, v) \in NN : |v| < R(y)/2 \}$，这是包含零截面的开集。我们证明$E$在$D$上是单射。设$y + v = y' + v'$，其中两对都在$D$中，并设$R(y') \leq R(y)$。则$|y - y'| = |v' - v| < R(y)$，所以两对都位于$V_{R(y)}(y)$中，而$E$在其中是单射。因此$(y, v) = (y', v')$。于是$E$把$D$微分同胚地映到开集$U \supseteq N$上。令$\rho = \pi \circ (E|_D)^{-1}$，其中$\pi(y, v) = y$。该映射光滑；由于$\pi$是淹没，它也是淹没，并且$\rho(y) = \pi(y, \mathbf{0}) = y$。
:::

若$N$是紧的，则一个半径适用于所有点。一般情形下没有常数半径适用，如@fig:trnv-retraction所示。

## 逼近定理

::: lemma lem:trnv-euclidean (欧几里得空间中的近似) {lean="none: Mathlib has it as Continuous.exists_contMDiff_approx_and_eqOn"}
设$A \subseteq X$为闭集。设$f \colon X \to \mathbb{R}^K$连续，且在开集$O \supseteq A$上光滑。设$\delta \colon X \to (0, \infty)$连续。存在光滑映射$g \colon X \to \mathbb{R}^K$，使得对所有$x$有$|g(x) - f(x)| < \delta(x)$，并且在$A$的一个邻域上$g = f$。
:::

::: proof
选取开集$O'$，满足$A \subseteq O' \subseteq \overline{O'} \subseteq O$。每个点$x_0 \in X \setminus \overline{O'}$都有一个开邻域$V_{x_0} \subseteq X \setminus \overline{O'}$，在其上$|f(x_0) - f(x)| < \delta(x)$，因为两边关于$x$都是连续的。集合$O$和$V_{x_0}$覆盖$X$。设$\psi_O$和$\psi_{x_0}$是从属于该覆盖的光滑单位分解，并且
$$ g = \psi_O \, f + \sum_{x_0} \psi_{x_0} \, f(x_0) . $$
此映射光滑，因为$\psi_O$的支集包含在$O$内，而$f$在其上是光滑的。在$O'$上所有$\psi_{x_0}$都为$0$，所以那里有$g = f$。在每个$x$处，我们有$|g(x) - f(x)| \leq \sum \psi_{x_0}(x) \, |f(x_0) - f(x)|$。它小于$\delta(x)$，因为每个满足$\psi_{x_0}(x) \neq 0$的项都有$x \in V_{x_0}$。
:::

通过这个收缩，就得到了映到流形上的映射的**怀特尼近似定理**。

::: theorem thm:trnv-whitney-approximation (怀特尼近似定理) {lean="none: Mathlib has the theorem for maps into a vector space, which is the lemma above, and not for a manifold as the target"}
设$X$为带边界或不带边界的流形，设$N \subseteq \mathbb{R}^K$为无边界的子流形，作为子集是闭集，设$A \subseteq X$为闭集，可能为空集。设$f \colon X \to N$连续，且在$A$的邻域上光滑；设$\delta \colon X \to (0, \infty)$连续。则存在光滑映射$g \colon X \to N$和同伦$H \colon X \times [0, 1] \to N$，从$f$到$g$，使得

1. 对所有$x$和$t$，$|H(x, t) - f(x)| < \delta(x)$；
2. 对所有$t$以及$A$的某个邻域内的所有$x$，$H(x, t) = f(x)$；因此在那里也有$g = f$。
:::

::: proof
设$\rho \colon U \to N$是@lem:trnv-retraction的收缩映射。集合
$$ O = \{ (x, u) \in X \times U : |\rho(u) - f(x)| < \delta(x) \} $$ {#eq:trnv-good-pairs}
在$X \times \mathbb{R}^K$中是开集，且对每个$x$都包含$(x, f(x))$。因此每个$x_0$都有一个开邻域$V$和一个$c > 0$，使得只要$x \in V$且$|u - f(x)| \leq c$，就有$(x, u) \in O$。由@lem:trnv-small-function可知，存在光滑的$\eta \colon X \to (0, \infty)$，使得
$$ (x, u) \in O \qquad \text{whenever } |u - f(x)| \leq \eta(x) . $$ {#eq:trnv-eta}
由@lem:trnv-euclidean可知，存在光滑的$g_0 \colon X \to \mathbb{R}^K$，满足$|g_0 - f| < \eta$，且在$A$附近有$g_0 = f$。点$(1 - t) f(x) + t g_0(x)$与$f(x)$的距离小于$\eta(x)$，因此我们可以定义
$$ H(x, t) = \rho\bigl( (1 - t) f(x) + t \, g_0(x) \bigr) , \qquad g = \rho \circ g_0 . $$ {#eq:trnv-straight-homotopy}
这个$H$是连续的，$H(x, 0) = \rho(f(x)) = f(x)$，而$g$是光滑的。陈述1是$O$的定义。在$A$附近有$g_0 = f$，所以$H(x, t) = \rho(f(x)) = f(x)$。
:::

集合$A$是$X$中我们不希望改变的部分。仅要求$f$作为$A$上的映射是光滑的还不够：函数$f(x) = |x|$在$\mathbb{R}$上，在$A = \{0\}$上为常数，而不存在光滑函数$g$在$0$附近与$f$一致。

对于带边界的流形，映射$X \to N$的光滑同伦是光滑映射$H \colon X \times \mathbb{R} \to N$，如@def:pou-smooth-homotopy中所定义。乘积$X \times [0, 1]$在$\partial X \times \{0, 1\}$上有角点，而$X \times \mathbb{R}$没有：它是以$\partial X \times \mathbb{R}$为边界的流形。

::: corollary cor:trnv-smooth-homotopy (同伦的光滑映射是光滑同伦的) {lean="none: Mathlib has no smooth homotopies between maps of manifolds"}
设$f_0, f_1 \colon X \to N$光滑且同伦。则存在一个光滑映射$G \colon X \times \mathbb{R} \to N$，使得$G(x, t) = f_0(x)$在$t \leq 0$处成立，且$G(x, t) = f_1(x)$在$t \geq 1$处成立。若同伦在$t$方向上于闭集$A \subseteq X$的邻域内为常量，则$G$可选取为在$t$方向上于$A$附近为常量。
:::

::: proof
设$H \colon X \times [0, 1] \to N$是从$f_0$到$f_1$的同伦，设$h$是@lem:pou-step的光滑阶梯。映射$H'(x, t) = H(x, h(3t - 1))$在$X \times \mathbb{R}$上连续。当$t \leq 1/3$时它等于$f_0(x)$，当$t \geq 2/3$时它等于$f_1(x)$。所以它在包含闭集$X \times \bigl( (-\infty, 0] \cup [1, \infty) \bigr)$的某个开集上光滑。若$H$在开集$V \supseteq A$上关于$t$为常数，则取$A$的一个闭邻域$A'$，使得$A' \subseteq V$。于是$H'(x, t) = f_0(x)$在$V \times \mathbb{R}$上成立，所以$H'$在$A' \times \mathbb{R}$附近也光滑。把@thm:trnv-whitney-approximation应用于流形$X \times \mathbb{R}$、映射$H'$以及这些闭集的并。新的映射是$G$。它在$A' \times \mathbb{R}$上等于$H'$，所以它在那里关于$t$为常数。
:::

所以光滑映射$X \to N$的光滑同伦类与连续映射的同伦类相同。这一点和下面的@thm:trnv-homotopy证明了 G4 在@prop:pou-approximation中所述的内容。

## 围绕紧致子流形的管状邻域

收缩映射也给出流形内部的邻域。设$Z$是$M \subseteq \mathbb{R}^K$的子流形。它在$M$中的法丛是
$$ \nu_Z = \{ (z, v) : z \in Z, \ v \in T_zM, \ v \perp T_zZ \} . $$ {#eq:trnv-normal}
它是一个底为$Z$的向量丛，其秩等于$Z$在$M$中的余维数，并且同构于$TM|_Z$模$TZ$的商。对$c > 0$，设$D_c\nu_Z$是满足$|v| < c$的二元组所成的集合。

::: lemma lem:trnv-injective-near (在紧集附近是单射的) {lean="none: a combination of compactness facts of Mathlib, not a single statement"}
设$E \colon P \to M$是流形上的连续映射，在紧集$C \subseteq P$上是单射的。若$C$的每一点都有一个邻域，使得$E$在此邻域上是单射，则$E$在$C$的某个邻域上是单射的。
:::

::: proof
设$C_1 \supseteq C_2 \supseteq \dots$是$C$的一列紧邻域，它们的交集是$C$。若命题不成立，则对每个$j$，存在$p_j \neq q_j$属于$C_j$，满足$E(p_j) = E(q_j)$。取子列后，有$p_j \to p$和$q_j \to q$，且两个极限都在$C$中。由连续性得$E(p) = E(q)$，所以$p = q$。当$j$充分大时，点$p_j$和$q_j$都在$p$的某个邻域内，而$E$在该邻域上是单射，这就得出矛盾。
:::

::: lemma lem:trnv-compact-tube (紧致子流形的管状邻域) {lean="none: Mathlib has no tubular neighbourhoods"}
设$Z$是$M$的无边界紧致子流形。对足够小的$c > 0$，存在一个从$D_c\nu_Z$到$M$中$Z$的一个开邻域的微分同胚$e$，使得对所有$z \in Z$都有$e(z, \mathbf{0}) = z$。对于在$z$上的$v \in \nu_Z$，$t \mapsto e(z, tv)$在$t = 0$处的导数是$v$。
:::

::: proof
设$M \subseteq \mathbb{R}^K$是闭子集，并带有@lem:trnv-retraction的收缩映射$\rho \colon U \to M$。由于$Z$是紧致的，对所有满足$|v|$很小的$(z, v) \in \nu_Z$，都有$z + v \in U$。令$e(z, v) = \rho(z + v)$。由于$\rho$在$M$上是恒等映射，映射$d\rho_z$在$T_zM$上是恒等映射。所以$de$在$(z, \mathbf{0})$处是$T_zZ$上的恒等映射，并且在法向量上也是恒等映射。它们张成$T_zM$，且维数相同，所以$de$在那里是同构。由反函数定理，$e$在零截面的每一点都是局部微分同胚，而零截面是紧致的，并且$e$在其上是单射。由@lem:trnv-injective-near，$e$在零截面的一个邻域上是单射，在更小的邻域上它也是局部微分同胚。由紧致性，该邻域包含某个$c > 0$的$D_c\nu_Z$。单射的局部微分同胚是到开集上的微分同胚。
:::

第五章对每个是闭子集的子流形证明了这一点，并证明管状邻域在同痕意义下是唯一的。

::: check chk:trnv-approximation
1. 对于$N = S^{n-1} \subset \mathbb{R}^n$，法线段是什么？最大可能的$U$是什么？映射$\rho$是什么？
2. @cor:trnv-smooth-homotopy的证明在哪里用到了阶跃函数$h$？
3. 映射$E \colon \mathbb{R} \to S^1$、$E(t) = (\cos t, \sin t)$在每一点附近是单射。映射@lem:trnv-injective-near适用于哪些紧区间$C$？
:::
