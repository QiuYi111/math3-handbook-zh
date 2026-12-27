---
title: 水平平面与和乐
---

联络也是总空间$E$中的一个平面场。这个图景解释了曲率（@fig:lcc-horizontal），并引出对所有平坦丛的描述。

## 水平面

设$e \in E$位于$p$之上。在$e$处的竖直向量是纤维$E_p$的切向量。它们构成空间$V_e$，且$V_e = E_p$，因为纤维是向量空间。设$H_e$是所有这样的向量组成的集合：这些向量是在$e$处的速度，来源于沿通过$p$且在该点取值为$e$的曲线方向的平行截面。

::: figure fig:lcc-horizontal {fig=g8-lcc-horizontal width=1.0}
以水平平面场表示的联络，适用于线丛$\mathbb{R}^2 \times \mathbb{R}$，其中有$\omega = \frac{1}{2}(x^1 dx^2 - x^2 dx^1)$和$\Omega = dx^1 \wedge dx^2$。(a) 位于圆上某些点$e$上方的平面$H_e$，该圆围住区域$1$。(b) 圆上的平行截面。它从高度$1$出发，到高度$e^{-1} = 0.37$结束，因此不闭合。
:::

::: proposition prop:lcc-horizontal (水平面与曲率)
设$\nabla$是$\pi \colon E \to M$上的一个联络，其中$n = \dim M$。

1. $H_e$是维数为$n$的向量空间，且$T_eE = V_e \oplus H_e$。因此，$M$上的每个向量场$X$都有唯一的水平提升$X^h$，即$E$上的场，其取值属于$H$，并满足$d\pi(X^h) = X$。
2. 沿曲线的截面是平行的，当且仅当它在每一点的速度都是水平的。
3. $[X^h, Y^h]$在$e$处的竖直部分是$-R(X, Y) e$。因此，$H$是对合的当且仅当$\nabla$是平坦的。
:::

::: proof
在纤维上作工作，纤维上的坐标为$y^i$，坐标为$\eta = dy + \omega y$，如@eq:lcc-eta所示。通过@eq:lcc-along-curve可知，沿曲线的截面平行当且仅当$\eta$在其速度上消失。因此$H_e \subseteq \ker \eta_e$。在$V_e$上，映射$\eta$是$\dot{y} \mapsto \dot{y}$，即$E_p$的恒等映射。所以$\eta_e$是满射，其核的维数为$n$，且是$V_e$的一个补空间。反之，设$w \in \ker \eta_e$。取一条在$p$处速度为$d\pi(w)$的曲线，并取其通过$e$的平行截面，该截面的速度为$w'$。则$w - w'$是竖直的且属于$\ker \eta_e$，故$w = w' \in H_e$。因此$H_e = \ker \eta_e$，这给出了1和2。向量的竖直部分是其在$\eta$下的值。由@eq:dfm-invariant-formula和@eq:lcc-d-eta知$\eta([X^h, Y^h]) = -d\eta(X^h, Y^h) = -\Omega(X, Y) \, y$，因为$\eta$在$X^h$上消失且$Y^h$。$TM$的框架场的提升在每一点张成$H$。因此$H$恰为可积当且仅当所有这些值均为$0$。这就是3。
:::

## 完整群

设$\mathcal{C}_p$为起点和终点均为$p$的$M$中的分段光滑曲线集合。

::: definition def:lcc-holonomy (完整群)
$\nabla$在$p$处的**完整群**是由线性映射$E_p \to E_p$构成的群$\operatorname{Hol}_p(\nabla) = \{ P_c : c \in \mathcal{C}_p \}$。
:::

这是一个群：因为$P_{c_1} P_c$属于$c$接续$c_1$，且$P_c^{-1}$属于反向曲线。从$p$到$q$的曲线$c$给出$\operatorname{Hol}_q(\nabla) = P_c \operatorname{Hol}_p(\nabla) P_c^{-1}$。对于度量联络，它由正交映射或酉映射组成。在球面上，@eq:lcc-latitude-angle取遍$0$到$2\pi$之间的所有值，因此每个点的和乐群都是完整的旋转群$\mathrm{SO}(2)$。

Ambrose–Singer 定理 [@ambrosesinger1953] 通过曲率计算该群。对于单连通的$M$，它是一个李群，其李代数由映射$P_c^{-1} R(u, v) P_c$张成，其中 \(c\) 遍历从$p$出发的所有曲线$c$（@exr:lcc-ambrose-singer）。

## 平坦丛与基本群

::: lemma lem:lcc-homotopy (平坦传输与同伦)
设$\nabla$为平坦的。若$c$与$c_1$在端点固定的情况下同伦，则$P_c = P_{c_1}$。
:::

::: proof
在连通开集$U$上，若存在平行标架，则一个截面是平行的，当且仅当它的分量为常数。因此，$E|_U$是所有平行截面的像在$U$上的不交并。给$E$赋予更细的拓扑，使所有局部平行截面的像都是开集。于是$\pi \colon E \to M$是一个覆叠映射，而曲线的提升就是沿该曲线的平行截面。由@cor:covr-path-homotopy可知，从同一点出发的互相同伦的曲线，其提升有相同的终点。
:::

设$M$连通，设$q \colon \tilde{M} \to M$为其万有覆叠（@thm:covr-universal），并选取$\tilde{p}$中位于$p$上方的一点。由@thm:covr-deck-group可知，每个$\gamma = [c] \in \pi_1(M, p)$给出一个覆叠变换，记作$x \mapsto \gamma x$。它把$\tilde{p}$映到从$\tilde{p}$出发的$c$的提升的终点。设$\rho \colon \pi_1(M, p) \to \mathrm{GL}(r)$是群同态。该群通过以下方式作用在$\tilde{M} \times \mathbb{R}^r$上：
$$ \gamma \cdot (x, v) = (\gamma x, \rho(\gamma) v) , \qquad E_\rho = (\tilde{M} \times \mathbb{R}^r) / \pi_1(M, p) . $$ {#eq:lcc-flat-bundle}

传输需要一条分段光滑曲线。每条路径在端点固定的条件下都同伦于这样一条曲线：把它分成有限多段，每段都位于某个坐标球的范围内，再把每段换成它所在坐标图中的线段。因此，下面我们都在所有同伦类中取分段光滑曲线。

::: theorem thm:lcc-flat-bundles (平坦丛)
设$M$连通且$p \in M$。

1. $E_\rho$是$M$上的向量丛，而$\tilde{M} \times \mathbb{R}^r$上的平凡联络在它上面给出一个平坦联络。
2. 设$\nabla$是$E$上的平坦联络。于是$\rho([c]) = P_c^{-1}$定义了一个同态$\pi_1(M, p) \to \mathrm{GL}(E_p)$。取$E_p$的一个基，就把它化为到$\mathrm{GL}(r)$的同态；并且存在同构$E_\rho \to E$，把$E_\rho$的联络映为$\nabla$。
3. $E_\rho$和$E_\sigma$作为带联络的丛同构，当且仅当对某个$h \in \mathrm{GL}(r)$有$\sigma = h \rho h^{-1}$。
:::

第2部分中的逆元之所以出现，是因为$c \mapsto P_c$会把乘积的顺序反过来。同样的定理对$\mathbb{C}^r$也成立。

::: proof
第1部分。设$U \subseteq M$连通且被均匀覆盖，并取其中一个叶$\tilde{U}$。每个位于$U$上方的轨道在$\tilde{U} \times \mathbb{R}^r$中恰有一个点。这给出一个双射$E_\rho|_U \to U \times \mathbb{R}^r$。另一叶$\gamma \tilde{U}$通过常数矩阵$\rho(\gamma)$把它改变。所以这些双射是向量丛的局部平凡化，并且所有过渡矩阵都是局部常数的。由@eq:lcc-change-of-frame以及$da = 0$可知，平凡联络彼此一致。它们的曲率是$0$。

第2部分。由@lem:lcc-homotopy可知，$\rho$是良定义的，并且是同态。对于$x \in \tilde{M}$，取一条从$\tilde{p}$到$x$的路径，并令$c_x$为它在$M$中的像。所有这样的路径都同伦，因此$\Phi(x, v) = P_{c_x} v$是良定义的映射$\tilde{M} \times E_p \to E$。对固定的$v$，它在每一点附近是平行截面与$q$的复合。所以$\Phi$是光滑的，并把平凡联络映到$\nabla$。对于$\gamma = [c]$，从$\tilde{p}$到$\gamma x$的路径是先提升$c$，再对通向$x$的路径应用$\gamma$。因此$\Phi(\gamma x, \rho(\gamma) v) = P_{c_x} P_c \, \rho(\gamma) v = P_{c_x} v = \Phi(x, v)$，并且$\Phi$在轨道上为常数。$q$的纤维就是轨道，并且每个$P_{c_x}$都是同构。所以$\Phi$给出一个双射$E_\rho \to E$，它在纤维上是线性的，并把平行标架映到平行标架。

第3部分。在$E_\rho$中，从$(\tilde{p}, v)$的类出发沿$c$的平行截面，终点是$(\gamma \tilde{p}, v)$的类，也就是$(\tilde{p}, \rho(\gamma)^{-1} v)$的类。所以传输是$\rho(\gamma)^{-1}$。保持联络的同构与传输可交换。它在$p$处的取值$h$满足$h \rho(\gamma)^{-1} = \sigma(\gamma)^{-1} h$。反过来，$(x, v) \mapsto (x, hv)$可传递到商上。
:::

::: example ex:lcc-circle (圆上的平坦丛)
这里$\pi_1 = \mathbb{Z}$，而$\rho$由一个矩阵$\rho(1)$给出。对于带有度量联络的实线丛，$\rho(1) = \pm 1$，如@fig:lcc-flat-bundle所示。带$\nabla = d + ia \, d\theta$的复线丛@pit:lcc-local-only有平行截面$y_0 e^{-ia\theta}$。所以它的和乐是$e^{-2\pi ia}$，且$\rho(1) = e^{2\pi ia}$。这两个联络同构，当且仅当数$a$相差一个整数。
:::

::: figure fig:lcc-flat-bundle {fig=g8-lcc-flat-bundle width=1.0}
圆上两个带度量的平坦线丛。(a) 圆柱面，其中$\rho(1) = 1$。平行截面闭合。(b) 莫比乌斯带，其中$\rho(1) = -1$。平行截面从高度$0.6$出发，回到高度$-0.6$。
:::

在单连通流形上，每个平坦丛都是平凡的（见第2部分）。因此，$S^2$的切丛没有平坦联络，因为$S^2$上的每个向量场都有零点（@thm:ggb-poincare-hopf）。

## 比安基恒等式

::: proposition prop:lcc-bianchi (比安基恒等式)
设$\nabla$是实或复向量丛$E$上的一个联络。

1. 在每个标架下都有$d\Omega = \Omega \wedge \omega - \omega \wedge \Omega$。
2. $2$-形式$\operatorname{tr} \Omega$不依赖于标架的选取，且是闭形式。
3. 如果 $\nabla' = \nabla + A$，那么 $\operatorname{tr} \Omega' - \operatorname{tr} \Omega = d(\operatorname{tr} A)$。
:::

::: proof
对于1，取@eq:lcc-structure的$d$。于是$d\Omega = d\omega \wedge \omega - \omega \wedge d\omega$。令$d\omega = \Omega - \omega \wedge \omega$，则含三个$\omega$因子的项相互抵消。

对于2，$\operatorname{tr}(a^{-1} \Omega a) = \operatorname{tr} \Omega$。一个$2$-形式与一个$1$-形式可交换，所以$\operatorname{tr}(\Omega \wedge \omega) = \Omega^i_j \wedge \omega^j_i = \omega^j_i \wedge \Omega^i_j = \operatorname{tr}(\omega \wedge \Omega)$，由1得$d \operatorname{tr} \Omega = 0$。对于3，两个$1$-形式反交换，所以$\operatorname{tr}(\omega \wedge \omega) = -\operatorname{tr}(\omega \wedge \omega) = 0$。因此在每个标架下都有$\operatorname{tr} \Omega = d \operatorname{tr} \omega$。$\nabla'$的矩阵是$\omega + A$。形式$\operatorname{tr} A$在整个$M$上都有定义，因为$A$取值于$\operatorname{End} E$。
:::

由第3部分可知，$\operatorname{tr} \Omega$在 de Rham 上同调中的类属于丛，而不属于联络。对实丛，这个类是$0$：度量联络在正交标架下的矩阵$\Omega$是反对称的，所以$\operatorname{tr} \Omega = 0$。对复丛，它未必是$0$。对典范丛，由@eq:lcc-tautological-integral第3部分及@thm:stk-stokes可知，对每个联络，$\Omega$的积分都是$2\pi i$。因此这个丛没有平坦联络。

::: check chk:lcc-holonomy
1. 平凡联络的和乐群是什么？@fig:lcc-flat-bundle中的莫比乌斯带的和乐群是什么？
2. 对哪些实数$a$，$d + ia \, d\theta$在圆上的和乐群是有限的？
3. 基本群$\mathbb{R}P^2$有两个元素。在$\mathbb{R}P^2$上，秩为$r$的实平坦丛在保持联络的同构意义下有多少个？
:::
