---
title: 在临界值之间
---

水升高时若没有越过任何临界点，就不会有任何变化。证明中沿一个使$f$递增的向量场把下半部分向上推。这个向量场还在每个临界点处给出两个圆盘，后续各章节会经常用到它们。

## 向上的场

::: definition def:mrse-gradient-like (梯度型向量场) {lean="none: Mathlib has no Morse functions"}
设$f$是流形$X$上的一个莫尔斯函数。$f$的**梯度型向量场**是定义在$X$上的一个光滑向量场$\xi$，具有两个性质。

1. 在每一点，只要该点不是临界点，就有$\xi f > 0$。
2. 在每个临界点处都有一个莫尔斯坐标图@eq:mrse-normal-form，在其中原点附近$\xi = (-x_1, \dots, -x_\lambda, x_{\lambda+1}, \dots, x_n)$。
:::

在性质2的坐标图中，关于欧几里得度量$f$的梯度是$2\xi$。关于任意黎曼度量的梯度也具有性质1。性质2只是一个方便之处：有了它，我们就确切知道临界点附近的流。记$\theta_t$为$\xi$的流。在临界点附近，若用$\mathbf{x} \in \mathbb{R}^\lambda$表示前$\lambda$个坐标，用$\mathbf{y} \in \mathbb{R}^{n-\lambda}$表示其余坐标，则
$$ \theta_t(\mathbf{x}, \mathbf{y}) = (e^{-t}\mathbf{x}, e^t \mathbf{y}) , \qquad f = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 , \qquad \xi f = 2|\mathbf{x}|^2 + 2|\mathbf{y}|^2 . $$ {#eq:mrse-local-flow}

::: lemma lem:mrse-gradient-like (存在梯度类场) {lean="none: Mathlib has no Morse functions"}
$X$上每个只有有限个临界点的莫尔斯函数$f$都有梯度型向量场。
:::

::: proof
在每个临界点$p_i$处取一个定义域为$U_i$的 Morse 坐标卡，并在其中取$p_i$周围的一个闭球$B_i$。使这些$U_i$足够小，以至两两不交。在$U_i$上，令$\xi_i$为性质 2 的场。每个非临界点$q$都有一个开邻域$O_q$，它不与任何$B_i$相交，并且在$O_q$上有一个场$\xi_q$，使得$\xi_q f > 0$。为此，取一个坐标卡，使得$f$在$q$处的某个偏导数不是$0$，并取符号正确的坐标场。这在边界点处也成立。令$\xi$为这些场以从属于所有$U_i$和$O_q$的单位分解为权的和。在$B_i$上只有一个权不是$0$，所以在那里$\xi = \xi_i$。在非临界点处，$\xi f$是若干项之和，这些项至少为$0$，并且其中一项是正的。
:::

若$f$在每个$\partial X$的连通分支上为常数，则$\xi$从不与边界相切，因为在那里$\xi f > 0$。因此，对于@cor:mrse-cobordism中的函数，该场沿$V$指向内部，沿$V'$指向外部。

## 产品结构

对$X$上的函数$f$，记$X_a$为集合$\{ f \leq a \}$。若$a$是正则值，则称它为**次水平流形**：当$\partial X = \emptyset$时，它是边界为$f^{-1}(a)$的流形，边界由@prop:msrd-sublevel给出。

::: theorem thm:mrse-regular-interval (无临界值，无变化) {lean="none: Mathlib has no deformation of sublevel sets by a flow"}
设$f \colon X \to \mathbb{R}$光滑且$a < b$。假设$W = f^{-1}([a, b])$是紧致的，并且不含$f$的临界点。

1. 设$\partial X = \emptyset$，或设$\partial X \cap W$是$\partial X$的若干连通分支的并集。在第二种情形下，每个分支具有两种性质之一：$f = a$在其上且$f \geq a$在其附近，或$f = b$在其上且$f \leq b$在其附近。则存在微分同胚$\Phi \colon f^{-1}(a) \times [a, b] \to W$，将$\Phi(q, a) = q$与$f(\Phi(q, t)) = t$对应，且$X_a$是$X_b$的变形退化。
2. 设$U$是$W$的一个邻域，且满足$U \cap \partial X = \emptyset$。则存在$X$的一个微分同胚，将其映射到$X_a$上并映射到$X_b$，且在$U$之外为恒等映射。

若$\xi$是$f$的梯度型场，则可选择$\Phi$，使得曲线$t \mapsto \Phi(q, t)$沿$\xi$的流线运行。
:::

::: proof
设$\xi$为梯度类场，或任何在$W$上满足$\xi f > 0$的场，例如梯度场。在$W$的邻域内有$\xi f > 0$，并在该邻域内定义$\eta = \xi/(\xi f)$。则$\eta f = 1$：沿$\eta$，$f$的值以速度$1$增长。

第一部分用于$\partial X \cap W = \emptyset$。取一个在$W$邻域内的光滑函数$\beta \colon X \to [0, 1]$，满足$\beta = 1$。设其支撑集是紧致的，并且位于$\xi f > 0$成立的邻域内，且位于$X \setminus \partial X$内部。场$\beta\eta$经$0$延拓后，在$X \setminus \partial X$内具有紧支撑。因此它是完备的（@thm:vff-compact-complete）。设$\sigma_t$为其流。当曲线处于$W$时，$f$的值以速度$1$增长。因此，从$q \in f^{-1}(a)$出发的曲线在$0 \leq t \leq b - a$时间内仍保持在$W$内；而从$p \in W$出发的曲线在时间$f(p) - a$后到达$a$水平。故此
$$ \Phi(q, t) = \sigma_{t-a}(q) , \qquad \Phi^{-1}(p) = \bigl( \sigma_{a - f(p)}(p), f(p) \bigr) $$ {#eq:mrse-phi}
是互为逆映射的光滑映射。

*有边界的情形。* 集合$W$是带边界$f^{-1}(a) \sqcup f^{-1}(b)$的紧致流形。在$X$的边界上的点附近，这是假设。在其他点附近，这是@prop:msrd-sublevel的论证。设$D$是$W$的加倍（@def:tubn-double），它是一个闭流形，包含$W$作为带边子流形。利用坐标卡和单位分解，把$f|_W$和$\eta|_W$延拓为$D$上的光滑函数与光滑场。该场是完备的。在$f^{-1}(a)$的点处，有$df \neq 0$，且在$W$上有$f \geq a$。因此在这一点附近，$W$是$D$中的集合$f \geq a$。$\eta$中从此处出发的曲线在起点处满足$f' = 1$，因此它进入$W$。在$W$中，$f$的值以速度$1$增长，因此曲线停留在$W$中，直到到达水平$b$。倒向时间时，交换$b$和$a$，同样的论证也成立。因此@eq:mrse-phi再次给出了微分同胚。

*收缩。* 设$r_s(p) = p$对$p \in X_a$和$r_s(\Phi(q, t)) = \Phi(q, (1 - s)t + sa)$成立。两个公式在$f^{-1}(a)$上一致，并且$X_a$与$W$是闭集。因此$r_s$是连续的。它在$s = 0$上是恒等映射，固定$X_a$，而$r_1$把$X_b$映入$X_a$。

*第 2 部分。* 如前选取$\beta$，并且使其支撑集也在$U$中。沿着$\beta\eta$的流$\sigma_t$，$f$的值以$[0, 1]$中的速度增长。因此$\sigma_{b-a}$把$X_a$映入$X_b$。倒向时间时，$W$中的点以速度$1$减小该值，直到落在水平$a$上，此后$f$不再增长。因此$\sigma_{a-b}$把$X_b$映入$X_a$。于是$\sigma_{b-a}(X_a) = X_b$。
:::

$W$的紧致性是必需的。从$a$与$b$之间的一个水平集中去掉一点$q$。此时仍然没有临界点，但趋于$q$的流线无法到达水平$b$。图@fig:mrse-flow(a) 显示了$W$及其流线。

::: figure fig:mrse-flow {fig=g9-mrse-flow width=0.95}
环面上梯度类场的流线。(a) 两个鞍点之间，$[a, b]$内不含临界值，流线给出乘积结构。(b) 鞍点$p$处的莫尔斯坐标卡，其中下降盘（这里是一条终止于水平$a$的线段）和上升盘（终止于水平$b$）。
:::

::: example ex:mrse-cobordism-product (没有临界点的配边)
设$X$紧致，且$\partial X = V \sqcup V'$，并假设@cor:mrse-cobordism的函数$f$没有临界点。则对$a = 0$和$b = 1$有$W = X$，且$X$与$V \times [0, 1]$微分同胚。特别地，$V \cong V'$。因此，要证明一个流形是乘积，只需去掉一个函数的临界点。第 9 章正是这样做的。
:::

## 临界点的两个圆盘

::: definition def:mrse-discs (下降盘与上升盘) {lean="none: Mathlib has no Morse functions"}
设$f$是$X$上的莫尔斯函数，并带有梯度类场$\xi$，设$p$是值为$c$的临界点。设$a < c < b$满足：$f^{-1}([a, b])$是紧致的，不与$\partial X$相交，或只按@thm:mrse-regular-interval的第 1 部分与它相交，并且只包含水平$c$上的临界点。

- **下降盘**$D_-(p)$下至水平$a$，是$p$以及所有满足当$t \to \infty$时$\theta_t(q) \to p$的$q \in f^{-1}([a, c])$组成的集合。
- **上升盘**$D_+(p)$上至水平$b$，是$p$以及所有满足当$t \to -\infty$时$\theta_t(q) \to p$的$q \in f^{-1}([c, b])$组成的集合。
:::

::: proposition prop:mrse-discs (这些盘是圆盘) {lean="none: Mathlib has no Morse functions"}
设$p$的指数为$\lambda$，且$n = \dim X$。

1. $D_-(p)$是光滑嵌入$D^\lambda \to X$的像，该嵌入将中心映射到$p$，并将$S^{\lambda-1}$映射到嵌入于$f^{-1}(a)$中的球面$S_-(p)$。只有$S_-(p)$上的点位于水平面$a$上。同样地，$D_+(p)$是一个维度为$n - \lambda$的嵌入盘，其边界球面$S_+(p)$位于$f^{-1}(b)$中。
2. 两个圆盘仅在$p$处相交，且在该处是横截的。海森矩阵在$T_pD_-(p)$上为负定，在$T_pD_+(p)$上为正定。
3. 同类型但属于水平$c$上不同临界点的盘互不相交。
:::

::: proof
取$p$处的莫尔斯坐标卡，如@eq:mrse-local-flow所示，并取$\varepsilon > 0$，使其中包含球$|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$且$c - \varepsilon > a$。当$t \to \infty$时趋于$p$的流线从某个时刻起位于这个球内。由@eq:mrse-local-flow，它在那里有$\mathbf{y} = \mathbf{0}$。因此对$f \geq c - \varepsilon$，下降盘是集合$\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$，而它其余的点都位于经过球面$|\mathbf{x}|^2 = \varepsilon$的流线上。

现在沿这些线向下走。对单位向量$u \in \mathbb{R}^\lambda$和$0 < s \leq \sqrt{c - a}$，设$\Psi(su)$是经过$(\sqrt{\varepsilon}\, u, \mathbf{0})$且值为$c - s^2$的流线上的点，并设$\Psi(\mathbf{0}) = p$。对$s^2 \leq \varepsilon$，这是坐标卡中的点$(su, \mathbf{0})$，因此$\Psi$在中心附近是光滑嵌入。对$s^2 > \varepsilon/2$，有$\Psi(su) = \Phi\bigl(\Sigma(u), c - s^2\bigr)$，其中$\Phi$是@thm:mrse-regular-interval在$a$到$c - \varepsilon/2$各水平之间沿$\xi$的流线给出的微分同胚。这里$\Sigma(u) \in f^{-1}(a)$是位于$(\sqrt{\varepsilon}\, u, \mathbf{0})$下方的点。映射$\Sigma$是球面的嵌入，因为沿流线从一个水平移到较低水平是微分同胚。因此$\Psi$是紧致圆盘的单射浸入，从而是嵌入。它的像是$D_-(p)$。对$D_+(p)$，把$f$换成$-f$，把$\xi$换成$-\xi$。

在$D_-(p)$上有$f \leq c$，在$D_+(p)$上有$f \geq c$，且都只在$p$处取等号。因此在坐标卡中可直接看出第 2 部分：$p$处的切空间是$\mathbf{y} = \mathbf{0}$和$\mathbf{x} = \mathbf{0}$。当$t \to \infty$时，一条流线至多有一个极限，这就给出第 3 部分。
:::

对指数为$0$的临界点，下降盘是点$p$，而$S_-(p)$是空集。对指数$n$，它是$p$的一个邻域。图@fig:mrse-flow(b) 显示情形$n = 2$，$\lambda = 1$。第 7 章把下降盘加厚，第 9 章在水平中移动$S_-(p)$，直到它与另一个临界点的上升球交于一点。

## 两个临界点

::: theorem thm:mrse-reeb (雷布球面定理) {lean="none: Mathlib has no Morse functions"}
设$M$为一个维度为$n$的闭流形，其上存在一个具有恰好两个临界点的Morse函数。则$M$同胚于$S^n$。
:::

这是**雷布球面定理**。

::: proof
当$n = 0$时，流形$M$由两个点组成，$S^0$也是如此。设$n \geq 1$。则$f$不是常数，所以临界点是一个极小点$p$和一个极大点$q$，且$f(p) = a$和$f(q) = b$。它们的指数分别是$0$和$n$。

在$p$处的莫尔斯坐标卡中，有$f = a + |\mathbf{y}|^2$。坐标卡定义域的补集是紧致的，在其上$f > a$。因此对小的$\varepsilon > 0$，集合$M_{a+\varepsilon}$位于坐标卡内，且它就是盘$|\mathbf{y}|^2 \leq \varepsilon$。同样地，$\{ f \geq b - \varepsilon \}$是盘$D_2$。由@thm:mrse-regular-interval，集合$D_1 = M_{b-\varepsilon}$与$M_{a+\varepsilon}$微分同胚，因此它也是盘。故$M = D_1 \cup D_2$，并且这两个盘（@fig:mrse-reeb）恰好交于它们的公共边界$f^{-1}(b - \varepsilon)$。

设$g_1 \colon D_1 \to D^n$和$g_2 \colon D_2 \to D^n$为微分同胚。映射$h = g_1 \circ g_2^{-1}$是$S^{n-1}$的一个微分同胚，定义在$S^{n-1}$上。把它延拓到锥面上：对$u \in S^{n-1}$和$0 \leq t \leq 1$，令$H(tu) = t\,h(u)$。这是$D^n$的一个同胚。于是$g_1$在$D_1$上与$H \circ g_2$在$D_2$上在$D_1 \cap D_2$上一致。我们把第一个圆盘看作$S^n$的下半部分，把第二个圆盘看作上半部分。因此，这两个映射合起来构成紧空间$M$到$S^n$的连续双射，从而是同胚。
:::

::: figure fig:mrse-reeb {fig=g9-mrse-reeb width=0.9}
@thm:mrse-reeb的证明。(a) 两个圆盘，它们边界之间有一个微分同胚$h$。(b) 把$h$延拓为$H(tu) = t\,h(u)$，延拓到整个圆盘上。半径的像是直线；网格的像在中心处一般有角点。
:::

映射$H$在中心之外是光滑的。在中心处它只有$h$是某个线性映射的限制时才有导数。所以定理说的是“同胚”而不是“微分同胚”，这并不是证明中的漏洞。第10.3节中有$7$维流形上的函数，这些函数有两个临界点，但流形不与$S^7$微分同胚。如果两个临界点可以退化，定理仍然成立，但此时莫尔斯引理无法说明$M_{a+\varepsilon}$是圆盘，证明也更难[@milnor1963，第4节]。

::: check chk:mrse-regular
1. 哪一个梯度型场属于$f(x, y) = x^2 - y^2$？$f$的梯度在@def:mrse-gradient-like的意义下是梯度型的吗？
2. 设$M = \mathbb{R}^2 \setminus \{ \mathbf{0} \}$，$f(x, y) = x$。$M_{-1}$和$M_1$是否微分同胚？@thm:mrse-regular-interval需要什么条件，而这里不满足？
3. 站立环面的四个临界点的下降圆盘，到下一个更低的临界水平为止各是什么？
:::
