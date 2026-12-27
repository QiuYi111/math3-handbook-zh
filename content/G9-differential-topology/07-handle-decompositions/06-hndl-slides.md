---
title: 幻灯片
---

连接映射的同伦不会改变流形（@prop:hndl-isotopy）。一个柄的连接球也可以移到同一指标的另一个柄上，再从另一侧下来。这就是滑动。在矩阵中，这相当于把一列加到另一列上。

## 滑动的作用

我们使用一个有序分解，其中$\lambda$-柄$h_1, \dots, h_c$，$\lambda \geq 1$，用映射$\varphi_1, \dots, \varphi_c$同时附着到$W_{(\lambda-1)}$的上边界上。固定$i$。令$Y$为$W_{(\lambda-1)}$去掉除$h_i$外的所有$\lambda$-柄，并令$N$为$Y$的上边界。它包含$j \neq i$的腰带球面$B_j$。令$\varphi_i^r$（$0 \leq r \leq 1$）为$N$中连接映射的同伦，它从$\varphi_i$出发，终止于一个像不与其它柄相交的映射$\varphi_i'$。连接球的*轨迹*是
$$ F \colon [0, 1] \times S^{\lambda-1} \to N , \qquad F(r, u) = \varphi_i^r(u, 0) . $$ {#eq:hndl-track}
轨迹的两端都不与腰带球面相交。所以定义了数$m_j = I(F, B_j)$，其乘积定向为$[0, 1] \times S^{\lambda-1}$；保持端点固定的同伦不会改变这些数。

::: definition def:hndl-slide (柄滑动) {lean="none: Mathlib has no handle decompositions"}
设轨迹恰好在一个点处横穿腰带球面$B_j$，不穿过其他腰带球面。则说带连接映射$\varphi_i'$的柄$h_i'$是由$h_i$经对$h_j$的**柄滑动**得到的。它的*符号*是$m_j = \pm 1$。
:::

@fig:hndl-slide展示了维度$2$中的情形$\lambda = 1$。$h_i$的附着球是一对点，其中一点在移动。

::: figure fig:hndl-slide {fig=g9-hndl-slide width=1.0}
一个表面上的滑动。（a）盘面上的两条带状区域$h_i$和$h_j$。（b）$h_i$的一端沿$h_j$的边缘向上移动，穿过$h_j$的带球面，该带球面由其两边中点构成。（c）末端下降至$h_j$的另一端旁侧。
:::

一般地，$\varphi_i'$的形式如下。穿过之前不久，球面$S_i$的一小圆片位在$h_j$的纤维$D^\lambda \times w_0$中部附近的一侧。穿过之后，我们沿径向将它推离该柄，如@thm:hndl-rearrangement的证明中那样。于是它覆盖了除一小圆片外的球面$S^{\lambda-1} \times w_0$。所以$S_i'$是$S_i$，由一根细管连到一个与$S_j$平行的副本。

::: proposition prop:hndl-slide (滑动是列运算) {lean="none: Mathlib has no handle decompositions"}
在上述情形中，设$E_{ji}$是位于第$j$行第$i$列、元素为$1$、其余位置为$0$的矩阵，且设
$$ P = I + \sum_{j \neq i} m_j E_{ji} . $$ {#eq:hndl-slide-matrix}

1. $W_{(\lambda)}$与将$h_i$换成$h_i'$的流形$W_{(\lambda)}'$微分同胚。该微分同胚在$h_i \to h_i'$上恒等，并在$N$的一个邻域外恒等。后面的柄通过对应旧映射的映射附着到$W_{(\lambda)}'$上，结果得到$W$。
2. 新分解的矩阵是
$$ D_\lambda' = D_\lambda P , \qquad D_{\lambda+1}' = P^{-1} D_{\lambda+1} , $$ {#eq:hndl-slide-action}
其余的不变。所以$D_\lambda$的第$i$列变为第$i$列加上$\sum_j m_j \cdot$倍第$j$列，并且对每个$j \neq i$，$D_{\lambda+1}$的第$j$行变为第$j$行减去$m_j \cdot$倍第$i$行。
3. 设$\gamma$是$N$中的嵌入弧，起点在$S_i$上，终点在$B_j$上，除起点外不与$S_i$相交，也不与任何腰带球面相交，且在两端不与$S_i$和$B_j$相切。则存在$h_i$沿$\gamma$对$h_j$的滑动。对$2 \leq \lambda \leq n - 2$，两种符号都可能；存在这样的弧，当且仅当$S_i$和$B_j$位于$N$的同一个连通分支中。
:::

::: proof
*第一部分。* 由@thm:tubn-isotopy-extension，存在$N$的环境同伦$\Psi_r$，满足$\varphi_i^r = \Psi_r \circ \varphi_i$。取$N$在$Y$中的领圈$\kappa$，以及光滑函数$\chi$，它在$0$附近为$1$，且当$s \geq \delta$时取$0$，令
$$ \alpha(\kappa(p, s)) = \kappa(\Psi_{\chi(s)}(p), s) \ \text{ on } Y , \qquad \alpha = \mathrm{id} \colon h_i \to h_i' . $$
由@lem:hndl-side，这是一个微分同胚$\alpha \colon Y \cup h_i \to Y \cup h_i'$。若$\psi$是某个后续柄的连接映射，我们通过$\alpha \circ \psi$将它附着到$W_{(\lambda)}'$上。

*第二部分，矩阵$D_\lambda$。* 轨迹是$Y$中的同伦。将其两端推入$W_{(\lambda-1)}$后，它定义了$H_\lambda(Y, W_{(\lambda-1)})$中的类$[F]$，其边界是$[S_i'] - [S_i]$，因为$1$是终点，$0$是$[0, 1]$的起点。该群有基$e_j$，$j \neq i$。如@thm:hndl-boundary-operator的证明中那样，在$e_j$处的系数是$c_j \circ F$的次数，其中$c_j$收缩$h_j$外的所有东西，这就是$I(F, B_j) = m_j$。所以$[F] = \sum_j m_j e_j$，并且在$H_{\lambda-1}(W_{(\lambda-1)})$中
$$ [S_i'] = [S_i] + \sum_{j \neq i} m_j [S_j] . $$ {#eq:hndl-slide-class}
这些类在$C_{\lambda-1}$中的像是$D_\lambda'$和$D_\lambda$的列。

*第二部分，矩阵$D_{\lambda+1}$。* 我们把$\alpha$与一个不移动$Y$的映射比较。设$g \colon Y \cup h_i \to Y \cup h_i'$在$Y$上是恒等，而在$h_i$上是
$$ g(x, y) = (2x, y) \in h_i' \ \text{ for } |x| \leq \tfrac12 , \qquad g(x, y) = \varphi_i^{2 - 2|x|}\bigl( \tfrac{x}{|x|}, y \bigr) \in N \ \text{ for } |x| \geq \tfrac12 . $$ {#eq:hndl-slide-map}
两个公式在$|x| = \frac12$处一致，对于$|x| = 1$，我们得到$\varphi_i$。映射$g$和$\alpha$同伦。对于$a \in [0, 1]$，在$Y$上使用$\kappa(p, s) \mapsto \kappa(\Psi_{a\chi(s)}(p), s)$。在$h_i$上，设内部区域（满足$|x| \leq \frac{1+a}{2}$）通过改变半径映射到$h_i'$，其余部分通过$\varphi_i^{r}$把$r$从$1$向下映到$a$。对于$a = 0$，这是$g$；对于$a = 1$，则是$\alpha$。

所以$\alpha$和$g$在同调中诱导相同的映射。映射$g$将$W_{(\lambda-1)}$映到自身，将$e_j$映到$e_j$（当$j \neq i$时），并将$e_i$映到新核心的类加上反向轨迹的类。因此$g_* e_i = e_i' - \sum_j m_j e_j$。映射$g_*$在这两组基下的矩阵是$P^{-1}$。如果$S_\beta$是某个$(\lambda+1)$-柄的附着球面，那么新的附着球面是$\alpha(S_\beta)$。它在$C_\lambda' = H_\lambda(W_{(\lambda)}', W_{(\lambda-1)})$中的类是旧类的$g_*$倍。这就是关于$D_{\lambda+1}'$的断言。

*第三部分。* 选择$\gamma$的一根管状邻域，即在$\gamma$附近的坐标$(t, v, w) \in \mathbb{R} \times \mathbb{R}^{\lambda-1} \times \mathbb{R}^{n-\lambda-1}$，满足$|v|, |w| < 3$和
$$ \gamma = \{ (t, 0, 0) : 0 \leq t \leq 1 \} , \qquad S_i = \{ t = 0, w = 0 \} , \qquad B_j = \{ t = 1, v = 0 \} . $$ {#eq:hndl-finger-chart}
这样的管状邻域存在：弧的法丛是平凡的，而且在其端点处我们可以指定标架，使得$v$属于$S_i$、$w$属于$B_j$。设$\chi \colon [0, \infty) \to [0, 1]$光滑，满足$\chi(0) = 1$，当$a > 0$时$\chi(a) < 1$，当$a \geq 1$时$\chi(a) = 0$。该同伦
$$ (0, v, 0) \mapsto (\tfrac32 r \chi(|v|^2), v, 0) , \qquad 0 \leq r \leq 1 , $$ {#eq:hndl-finger}
$S_i$只在$v = 0$和$r = \frac23$处与$B_j$相交。那里的速度是$\partial/\partial t$的正倍数，方向$v$与运动的球面相切，所以交叉是横截的。由@thm:tubn-isotopy-extension，同伦可延拓到$\varphi_i$。最后，球面不再与腰带球面相交。如同@thm:hndl-rearrangement的证明，我们把附着映射变细，并将它推离所有柄$h_j$，且不穿过腰带球面。由此得到$\varphi_i'$。

符号为$+1$当且仅当$(\partial/\partial t, v)$在终点处具有$h_j$核心的定向，其中$v$是在起点处对$S_i$为正的标架。设$2 \leq \lambda \leq n - 2$。则$v$和$w$各至少有一个坐标。如果在$\gamma$的终点改变$v$的一个方向和$w$的一个方向，标架仍留在$\mathrm{GL}_{n-2}(\mathbb{R})$的同一连通分支中。因此它仍可与起点处的标架相连，符号就变为另一个。腰带球面在$N$中的余维数为$\lambda \geq 2$，$S_i$的余维数为$n - \lambda \geq 2$。流形$N$的维数为$n - 1 \geq 3$。假设$S_i$和$B_j$位于$N$的同一连通分支中。那么存在从$S_i$到$B_j$的路径，其两端是短的嵌入弧，且不与$S_i$和$B_j$相切。保持路径接近其两端。正如@prop:trnv-discs及其证明后的注记所说，作一个小的同伦，就能使它成为一条嵌入弧$\gamma$，只在端点处与$S_i$和腰带球面相交。
:::

$N$的条件成立，如果$W_{(\lambda-1)}$的上边界连通且$2 \leq \lambda \leq n - 2$。因为添加柄会去掉余维数至少为$2$的球面的管状邻域，并粘入连通的块$D^\lambda \times S^{n-\lambda-1}$。对于$\lambda = 1$，滑动的符号取决于$h_i$的两端中哪一端移动，以及它沿$h_j$跑过时走的方向。

::: pitfall pit:hndl-slide-row (哪一行发生了变化？)
如果$h_i$滑过$h_j$，那么$D_\lambda$的第$i$列发生变化；但在$D_{\lambda+1}$中，变化的是第$j$行，而不是第$i$行。原先跑过$h_i$的板现在跑过$h_i'$，并且必须折回到$h_j$上。它们跑过$h_i$的次数保持不变。
:::

::: example ex:hndl-slide-klein (两个半转)
取一个圆盘，上面并排有两条带$h_1$、$h_2$，两条各带一个半转，再取一个盖子。这个曲面是克莱因瓶，$\mathbb{R}P^2 \# \mathbb{R}P^2$。如同@ex:hndl-projective-plane，盖子沿每条带沿同一方向绕两次，所以
$$ D_1 = \begin{pmatrix} 0 & 0 \end{pmatrix} , \qquad D_2 = \begin{pmatrix} 2 \\ 2 \end{pmatrix} . $$
将$h_1$以符号$+1$滑过$h_2$。然后第$2$行变为第$2$行减去第$1$行，并且$D_2' = \begin{pmatrix} 2 \\ 0 \end{pmatrix}$。我们读出$H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$。新带$h_1'$经过两个半转，即它自身的一个和$h_2$的一个，所以它是一条普通带。
:::

## 分解的矩阵

滑动通过初等列变换和行变换改变矩阵。核心的新编号和新定向会置换矩阵并改变符号。设$2 \leq \lambda \leq n - 2$，并设$W_{(\lambda-1)}$的上边界连通。那么用这些步骤，对每个$P \in \mathrm{GL}_c(\mathbb{Z})$，我们可以将$D_\lambda$从右乘以$P$，将$D_{\lambda+1}$从左乘以$P^{-1}$，因为这些矩阵生成这个群。所以 Smith 标准形的步骤就是柄的移动。@sec:hndl-computing保存了这样一系列步骤。

还缺少一种矩阵运算。对于$1 \leq \lambda \leq n - 2$，我们可以向$D_{\lambda+1}$添加一行和一列，在交叉处填入$1$，其余位置填入$0$。这是一对相互抵消的柄。

::: proposition prop:hndl-standard-pair (标准对) {lean="none: Mathlib has no Morse functions"}
设$W$是边界紧致的$n$维流形，$q$是$\partial W$上的一点，$U$是$q$在$W$中的一个邻域，且$0 \leq \lambda \leq n - 1$。那么$W$与$W \cup h \cup h'$微分同胚，其中$h$是$\lambda$-柄，$h'$是$(\lambda+1)$-柄，二者都附着在$U$内部。$h'$的附着球面与$h$的腰带球面恰好横截地相交于一点。该微分同胚在$U$之外是恒等映射。
:::

::: proof
粘上一个外领。于是我们考虑$N \times \mathbb{R}$，其中$N = \partial W$，坐标为$t$；并考虑$N$在$q$附近的坐标$z = (x, y) \in \mathbb{R}^\lambda \times \mathbb{R}^{n-1-\lambda}$。通过改变尺度，我们可以假设这些坐标对所有$|z| \leq R$都存在，其中数$R$我们将在下面选取。

*一个没有临界点的函数。* 设$\rho$是$|z|^2$的光滑函数，在$|z| \leq R/2$附近$\rho = 1$，在$|z| = R$附近$\rho = 0$；并设$F_0 = t + \rho \cdot (|y|^2 - |x|^2)$，再用$t$延拓。由于$\partial F_0/\partial t = 1$，所以没有临界点。

*两个临界点。* 设$u \colon \mathbb{R} \to \mathbb{R}$是光滑函数，当$|t| \leq 2$时$u(t) = t^3/3 - t$，当$|t| > 1$时$u' > 0$，当$|t| \geq 3$时$u(t) = t$。设$c$是$|u(t) - t|$的最大值。设$\chi$是$\sigma = |z|^2$的光滑函数，当$\sigma$较小时取值$1$，当$\sigma \geq R^2/4$时取值$0$，且$|\chi'| \leq 8/R^2$。我们选取$R$，使$8c/R^2 < 1$。令
$$ F = F_0 + \chi(|z|^2) \cdot (u(t) - t) . $$ {#eq:hndl-pair-function}
在$\chi$的支集之外，有$\partial F/\partial t = 1$。在支集上$\rho = 1$，且当$b = \chi'(|z|^2) (u(t) - t)$时，$|b| < 1$，
$$ \frac{\partial F}{\partial x} = 2(b - 1) \, x , \qquad \frac{\partial F}{\partial y} = 2(b + 1) \, y . $$
所以临界点满足$z = 0$，在那里$\partial F/\partial t = u'(t)$。临界点是$p = (t, z) = (1, 0)$和$p' = (-1, 0)$。在它们附近$F = u(t) - |x|^2 + |y|^2$。在$p$处，函数$u$取得最小值，值为$-\frac23$，所以$p$的指标为$\lambda$。在$p'$处，它取得最大值，值为$\frac23$，所以$p'$的指标为$\lambda + 1$。

*柄。* 函数$F - t$有界。选取足够大的$L$，使所有集合$\{ F = \pm L \}$都落在$\chi(u - t) = 0$成立的区域中。在那里它们是$N$上的图。所以$W$连同外领$\{ t \geq -2L \}$的部分$\{ F \leq -L \}$，以及部分$\{ F \leq L \}$，沿$\partial/\partial t$推一下，就微分同胚于$W$。两个水平之间的部分有两个临界点；由@thm:hndl-morse，第二个流形是从第一个流形先附上一个$\lambda$-柄$h$、再附上一个$(\lambda+1)$-柄$h'$得到的。对于$|z| \geq R$，有$F = t$和向量场$\partial/\partial t$，所以两个流形都是$W$配上相同的乘积领。把领压回去，就得到在$U$之外是恒等映射的微分同胚。

*横截。* 我们需要一个类梯度场。在$z = 0$附近取$\xi = (v(t), -x, y)$，使得当$t \neq \pm 1$时$v(t) u'(t) > 0$，并且在使$u$为$\pm$一个平方加一个常数的坐标下，$v$在$\pm 1$附近是线性的。在其他地方取$F$在这些坐标下的梯度，在外面取$\partial/\partial t$，并在$t$和$|z|^2$中使用单位分解。所有函数在$\mathrm{O}(\lambda) \times \mathrm{O}(n - 1 - \lambda)$下对称，所以$\xi$与$\{ x = 0 \}$和$\{ y = 0 \}$相切。从$p$的上升盘从方向$t$和$y$出发，所以它位于$\{ x = 0 \}$中。出于同样的理由，$p'$的下降盘位于$\{ y = 0 \}$中。它们的公共点位于轴$z = 0$上。在轴上，$\xi$在$p$与$p'$之间沿$t$下降，在$t > 1$处上升，在$t < -1$处上升。所以$p$的上升盘包含轴上满足$t > -1$的点，而$p'$的下降盘包含轴上满足$t < 1$的点。在水平集$F = 0$上，恰好是点$t = 0$同时属于两者。在该点附近，水平集的坐标为$z$，带球面为$\{ x = 0 \}$，附着球面为$\{ y = 0 \}$。所以它们横截相交。
:::

对于$\lambda = 0$这是带有特殊1柄的@ex:hndl-ball-pair。这一对可以在分解的任意位置放置。令$1 \leq \lambda \leq n - 2$。那么我们可以将小球置于所有索引不超过$n - 1$的附着映射之外。因此，对于核心$D_{\lambda+1}$的适当定向，其在交叉处获得一个新的行和一个新的列，交叉处的元素为$1$，其余位置为$0$。相邻的矩阵会获得一列或一行零。这样的配对也可以再次取出。

::: check chk:hndl-slides
1. 在@fig:hndl-slide中，设$h_i$为平的，$h_j$有一个半转。那么$h_i'$是什么？
2. 证明$D_\lambda' D_{\lambda+1}'= 0$由@eq:hndl-slide-action推出。
3. 为何$2 \leq \lambda \leq n - 2$中两个符号都可能出现？
4. 一个闭流形获得新的标准索引对$1$和$2$。矩阵$D_1$、$D_2$和$D_3$如何变化？
:::
