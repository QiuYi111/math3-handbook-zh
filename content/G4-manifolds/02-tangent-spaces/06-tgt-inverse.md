---
title: 流形上的反函数定理
---

N2证明了$\mathbb{R}^n$的开集之间映射的反函数定理。由于流形在图册中看起来像$\mathbb{R}^n$的开集，这个定理无需新的工作就能搬过来。本节陈述它，把它用于射影平面，并兑现第1章的两个承诺。

## 定理

::: theorem thm:tgt-inverse-function (流形上的反函数定理) {lean="none: Mathlib has the inverse function theorem only for maps of normed spaces"}
设$F \colon M \to N$是维数同为$n$的流形之间的光滑映射，且$p \in M$。若$dF_p \colon T_pM \to T_{F(p)}N$是同构，则存在开集$U \ni p$和$V \ni F(p)$，使得$F|_U \colon U \to V$是微分同胚。
:::

::: proof
在$p$处取坐标图$(U_0, \varphi)$，在$F(p)$处取坐标图$(V_0, \psi)$，且$F(U_0) \subseteq V_0$，并令$\hat{F} = \psi \circ F \circ \varphi^{-1}$。由@eq:tgt-differential-coordinates可知，雅可比矩阵$D\hat{F}(\varphi(p))$是$dF_p$的矩阵，因此可逆。由 N2 的反函数定理（@thm:inverse-function），存在开集$W \ni \varphi(p)$和$W' \ni \psi(F(p))$，使得$\hat{F} \colon W \to W'$是双射且逆映射光滑。令$U = \varphi^{-1}(W)$和$V = \psi^{-1}(W')$。则$F|_U = \psi^{-1} \circ \hat{F} \circ \varphi$是微分同胚的复合$U \to W \to W' \to V$。
:::

光滑映射$F$是局部微分同胚，是指$M$的每一点都有一个开邻域$U$，使得$F(U)$是开集且$F|_U \colon U \to F(U)$是微分同胚。这是 N2 中的概念，只是用流形代替了开集。由@thm:tgt-inverse-function和链式法则可知，$F$是局部微分同胚当且仅当$dF_p$在每个点$p$处是同构。局部微分同胚是开映射，因为它把每个小的开集映成开集。

局部微分同胚不必是一一对应的。从$\mathbb{R}$到$S^1$的映射$\theta \mapsto (\cos\theta, \sin\theta)$是一个局部微分同胚，它将直线无限次地缠绕在圆周上。一个双射的局部微分同胚是微分同胚，因为它的逆在每一点附近都是光滑的。

## 射影平面的二重覆盖

::: proposition prop:tgt-double-cover (球面二重覆盖射影平面) {lean="none: the statement uses the smooth structure of the projective plane, which this library has not defined yet"}
商映射$\pi \colon S^2 \to \mathbb{R}P^2$是局部微分同胚。每个点$[\mathbf{x}]$恰有两个原像$\pm\mathbf{x}/\lVert \mathbf{x} \rVert$。每个仿射坐标图域$U_i = \{ x^i \ne 0 \}$的原像是$\{ x^i > 0 \} \cup \{ x^i < 0 \}$，即两个开半球面，且$\pi$将每个半球面微分同胚地映到$U_i$上。
:::

::: proof
两个原像来自@def:smf-real-projective-space。取$i = 3$，则$U_3 = \{ z \ne 0 \}$，坐标图为$\varphi_3[x : y : z] = (x/z, y/z)$。在开的上半球面$H_+ = \{ z > 0 \}$上，映射$\varphi_3 \circ \pi$是$(x, y, z) \mapsto (x/z, y/z)$，它是光滑的。它的逆是$\mathbf{a} \mapsto (\mathbf{a}, 1)/\sqrt{1 + \lVert \mathbf{a} \rVert^2}$，即$H_+$中过$(\mathbf{a}, 1)$的直线上的点。这个逆映射映入$\mathbb{R}^3$时是光滑的，因此在每个球极投影坐标图中映入$S^2$也是光滑的。所以$\pi|_{H_+} \colon H_+ \to U_3$是微分同胚。$H_- = \{ z < 0 \}$的情形相同，其逆为$\mathbf{a} \mapsto -(\mathbf{a}, 1)/\sqrt{1 + \lVert \mathbf{a} \rVert^2}$。其余仿射坐标图类似，六个开半球面覆盖$S^2$。
:::

我们也可以从局部表达式@eq:tgt-quotient-local（其中$\hat{\pi}(\mathbf{u}) = 2\mathbf{u}/(s - 1)$，$s = \lVert \mathbf{u} \rVert^2$）看出这一点。它的雅可比矩阵为
$$ D\hat{\pi}(\mathbf{u}) = \frac{2}{s - 1} \, I - \frac{4}{(s - 1)^2} \, \mathbf{u}\mathbf{u}^{\mathsf T} . $$
向量$\mathbf{u}$是特征向量，其特征值为$2/(s - 1) - 4s/(s - 1)^2 = -2(s + 1)/(s - 1)^2$；与$\mathbf{u}$正交的向量，其特征值为$2/(s - 1)$。所以
$$ \det D\hat{\pi}(\mathbf{u}) = -\frac{4(s + 1)}{(s - 1)^3} , $$ {#eq:tgt-double-cover-det}
它在$s \ne 1$处永不为零。在$\mathbf{u} = (2, 0)$处它为$-20/27$，在$\mathbf{u} = (0.5, 0)$处它为$320/27$。程序包`examples/G4/tangent`按@alg:tgt-pushforward计算雅可比矩阵，得到$-0.740741$和$11.851852$，两者精确到小数点后六位。

行列式的符号在坐标图$\varphi_N$的两个半球$s < 1$和$s > 1$上发生变化，分别为南半球和北半球。对跖映射把一个半球映到另一个半球，而$\pi$无法区分它们。第9章将此转化为$\mathbb{R}P^2$不可定向的证明。@fig:tgt-double-cover展示了关于$\mathbf{p}$和$-\mathbf{p}$的两个小圆盘，它们都映到$\mathbb{R}P^2$的同一个圆盘上。

::: figure fig:tgt-double-cover {fig=g4-tgt-double-cover width=1.0}
二重覆盖$S^2 \to \mathbb{R}P^2$。（a）$S^2$上关于对跖点$\mathbf{p}$和$-\mathbf{p}$的两个小圆盘，每个圆盘上标有一个方向。（b）它们在$\mathbb{R}P^2$的仿射坐标图$\varphi_3$中的共同像。两个标出的方向以相反的方向出现，因为对跖映射反转球面的定向。
:::

## 维数不变性与边界的不变性

第一章用了两个未证明的事实。第一个是光滑流形的维数是明确定义的。第二个是带边流形的任一点不能既是内点又是边界点。两者都可由微分的线性代数推出。

::: theorem thm:tgt-invariance (维数不变性与边界的不变性) {lean="none: this library has not stated it yet"}
1. 若$\mathbb{R}^m$的一个非空开集与$\mathbb{R}^n$的一个开集微分同胚，则$m = n$。所以非空光滑流形只有一个维数。
2. 设$M$为带边界的光滑流形。$M$中没有点既是内点又是边界点。因此$M$是$\operatorname{Int} M$与$\partial M$的不相交并集。
:::

::: proof
1. 设$F \colon U \to V$是一个微分同胚，且$\mathbf{a} \in U$。由@thm:tgt-chain-rule可知，$dF_{\mathbf{a}} \colon T_{\mathbf{a}}U \to T_{F(\mathbf{a})}V$是同构。由@thm:tgt-basis知，这两个空间的维数分别为$m$和$n$，因此$m = n$。若一个流形在某一点上有到$\mathbb{R}^m$和$\mathbb{R}^n$的坐标图，则其过渡映射将是$\mathbb{R}^m$与$\mathbb{R}^n$之间非空开集上的微分同胚。

2. 假设$p$有一个坐标图$(U, \varphi)$，它在开集$\{ x^n > 0 \}$中取值为$\varphi(p)$；另有一个坐标图$(V, \psi)$，取值为$\psi(p) \in \partial\mathbb{H}^n$。缩小$U$，使得$U \subseteq V$和$\varphi(U) \subseteq \{ x^n > 0 \}$成立。那么$\varphi(U)$在$\mathbb{R}^n$中是开集。映射$\tau = \psi \circ \varphi^{-1} \colon \varphi(U) \to \mathbb{H}^n$是光滑的，取值为$\mathbb{H}^n$中的值。它的逆映射$\sigma = \varphi \circ \psi^{-1}$在$\psi(U)$上是光滑的，其“光滑”的意义与第一章相同：在$\psi(p)$附近，它能延拓为$\mathbb{R}^n$的一个开集上的光滑映射$\tilde{\sigma}$。由$\tilde{\sigma} \circ \tau = \mathrm{id}$在$\varphi(p)$附近成立，再结合链式法则，得$D\tilde{\sigma}(\psi(p)) \, D\tau(\varphi(p)) = I_n$。因此方阵$D\tau(\varphi(p))$可逆。由@thm:inverse-function可知，$\tau$把$\varphi(p)$的一个邻域映射到$\mathbb{R}^n$的一个开集，且该开集包含$\psi(p)$。$\mathbb{R}^n$的任一开集，只要它包含满足$x^n = 0$的点，就包含满足$x^n < 0$的点。但$\tau$的取值在$\mathbb{H}^n$中，矛盾。
:::

对于拓扑流形而言，这两个命题也成立，但没有微分可用。G5 用同调证明了它们。上述光滑证明展示了微分的典型用途：一个关于映射的问题转化为一个关于线性映射的问题，而线性代数给出了答案。

::: check chk:tgt-inverse
1. 在哪些点上，$F(x, y) = (e^x \cos y, e^x \sin y)$是$\mathbb{R}^2$的局部微分同胚？它是否是其像集上的微分同胚？
2. 证明：在复数表示下，映射$S^1 \to S^1$、$z \mapsto z^2$是局部微分同胚；并求每个点的原像个数。
3. @thm:tgt-invariance的第1部分讨论的是微分同胚。为什么它的证明不适用于$\mathbb{R}^m$与$\mathbb{R}^n$的开集之间的同胚？
:::
