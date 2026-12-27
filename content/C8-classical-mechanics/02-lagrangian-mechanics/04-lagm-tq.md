---
title: TQ 上的拉格朗日系统
---

在@sec:lagm-equations中，流形$Q$位于$\mathbb{R}^d$内，而$L$来源于质量和力。方程中并未使用这些内容。它们需要一个流形$Q$以及一个关于位置和速度的函数，即定义在@def:tgt-tangent-bundle的切丛$TQ = \{(p, v) : p \in Q, \, v \in T_pQ\}$上的函数 [@arnold1989, §19]。

## 拉格朗日量

::: definition def:lagm-lagrangian (拉格朗日函数)
设$Q$为一个光滑流形。$Q$上的**拉格朗日量**是一个光滑函数$L \colon TQ \to \mathbb{R}$。依赖于时间的拉格朗日量是一个光滑函数$L \colon TQ \times J \to \mathbb{R}$，其定义域为开区间$J$。
:::

::: lean def:lagm-lagrangian
:::

$q = (q^i)$是$Q$的一个坐标图，它给出$TQ$的自然坐标图$(q, v) = (q^1, \dots, q^n, v^1, \dots, v^n)$（@eq:tgt-natural-chart）。在这个坐标图中，$L$是$2n + 1$个变量的函数$L(q, v, t)$。$Q$中的光滑曲线$\gamma$在$TQ$中有提升$t \mapsto (\gamma(t), \gamma'(t))$，其坐标为$(q(t), q'(t))$。

::: definition def:lagm-lagrangian-system (拉格朗日系统)
**拉格朗日系统**是二元组$(Q, L)$，由流形$Q$和$Q$上的拉格朗日量$L$组成。系统的运动是$Q$中的一条光滑曲线，它在所经过的每个坐标图里都满足拉格朗日方程@eq:lagm-lagrange。
:::

::: lean def:lagm-lagrangian-system
:::

::: pitfall pit:lagm-partial (两种导数)
在$\partial L/\partial q^i$和$\partial L/\partial v^i$中，字母$q$和$v$是$TQ$的独立坐标。先求偏导数，再代入$v = q'(t)$，最后沿曲线求$d/dt$。对于$L = q^2 v$，两边分别是$\frac{d}{dt}(q^2) = 2qq'$和$2qq'$，所以任意曲线都是运动。
:::

::: definition def:lagm-natural-system (自然机械系统)
设$g$是$Q$上的黎曼度量（@def:tlie-riemannian-metric），且$U \colon Q \to \mathbb{R}$光滑。如下拉格朗日系统
$$ L(p, v) = T - U = \tfrac12 \langle v, v \rangle_g - U(p) , \qquad L(q, v) = \tfrac12\sum_{i,j} g_{ij}(q)v^i v^j - U(q) , $$ {#eq:lagm-natural}
是一个**自然机械系统**，其动能为$T = \frac12\lvert v\rvert_g^2$，势能为$U$。
:::

::: lean def:lagm-natural-system
:::

具有定常（不随时间变化）完整约束的质点系，若其力有势能$U(\mathbf{x})$，就属于这一类。对$\mathbf{v}, \mathbf{w} \in T_{\mathbf{x}}Q$取$\langle\mathbf{v}, \mathbf{w}\rangle_g = \mathbf{v} \cdot m\mathbf{w}$。因为所有质量都为正，所以该式正定，且$g_{ij} = \partial\mathbf{X}/\partial q^i \cdot m \, \partial\mathbf{X}/\partial q^j$。因此动能就是构型空间上的度量，质量成为几何的一部分。对球面单摆，@eq:lagm-spherical-l给出单位球面度量$m\ell^2$倍。自然系统的拉格朗日方程为
$$ \sum_j g_{ij}\,(q^j)'' + \sum_{j,k}\Bigl( \frac{\partial g_{ij}}{\partial q^k} - \frac12\frac{\partial g_{jk}}{\partial q^i} \Bigr)(q^j)'(q^k)' = -\frac{\partial U}{\partial q^i} . $$ {#eq:lagm-natural-equations}

## 坐标图无关紧要

运动的定义要求在每个坐标图中都满足方程。下一个定理说明，只用在每点附近的一个坐标图就足够了。

::: theorem thm:lagm-coordinate-free (两个坐标图中的拉格朗日方程)
设$q$和$\tilde{q} = \tau(q)$是$Q$的两个坐标图的坐标，过渡映射为$\tau$；设$L(q, v, t)$和$\tilde{L}(\tilde{q}, \tilde{v}, t)$是同一个拉格朗日量在这两个自然坐标图中的表达式。对于公共定义域内的一条光滑曲线，令
$$ \mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i} , \qquad \tilde{\mathcal{E}}_j = \frac{d}{dt}\frac{\partial\tilde{L}}{\partial\tilde{v}^j} - \frac{\partial\tilde{L}}{\partial\tilde{q}^j} $$
沿该曲线。则
$$ \mathcal{E}_i = \sum_{j=1}^n \frac{\partial\tilde{q}^j}{\partial q^i} \, \tilde{\mathcal{E}}_j , \qquad i = 1, \dots, n . $$ {#eq:lagm-covector}
这条曲线在一张坐标图中满足拉格朗日方程，当且仅当它在另一张坐标图中也满足这些方程。
:::

::: lean thm:lagm-coordinate-free
:::

由链式法则（@thm:tgt-chain-rule），$L(q, v, t) = \tilde{L}(\tau(q), D\tau(q)v, t)$。证明对此式求导，你会用到@exr:lagm-coordinate-free。最后一句由@eq:lagm-covector得出，因为矩阵$D\tau$可逆。规则@eq:lagm-covector就是协向量的变换规则@eq:tgt-covector-change。因此在每条曲线上，数$\mathcal{E}_i$是$Q$上协向量的分量，减去已知力和惯性力之和。

牛顿方程没有这一性质。在极坐标下，$r'' = 0$不是自由质点的方程。自由拉格朗日量$\frac12 m(r'^2 + r^2\theta'^2)$给出$r'' = r\theta'^2$，其中多出的项恰好正确。

## 方程作为向量场

对不含$t$的$L$，在拉格朗日方程中计算导数$d/dt$：
$$ \sum_{j=1}^n \frac{\partial^2 L}{\partial v^i \partial v^j}(q^j)'' = \frac{\partial L}{\partial q^i} - \sum_{j=1}^n \frac{\partial^2 L}{\partial v^i \partial q^j}(q^j)' . $$ {#eq:lagm-expanded}
当矩阵$W(q, v) = (\partial^2 L/\partial v^i \partial v^j)$可逆时，我们可以解出加速度。

::: proposition prop:lagm-second-order-field ($TQ$上的向量场)
设$L$是$Q$上不依赖于$t$的拉格朗日量，并设$W$在$TQ$的每一点都可逆（在某点的自然坐标图中判断）。那么存在唯一的光滑向量场$Z$，定义在$TQ$上，其积分曲线是$(Q, L)$的运动的提升。在自然坐标图中
$$ Z = \sum_{i=1}^n v^i\frac{\partial}{\partial q^i} + \sum_{i=1}^n a^i(q, v)\frac{\partial}{\partial v^i} , $$ {#eq:lagm-second-order}
其中$a = (a^i)$满足$\sum_j W_{ij}a^j = \partial L/\partial q^i - \sum_j (\partial^2 L/\partial v^i\partial q^j)v^j$。对每个$(p, v) \in TQ$，恰好存在一个最大运动，满足$\gamma(0) = p$和$\gamma'(0) = v$。
:::

::: proof
在两个自然坐标图$L(q, v) = \tilde{L}(\tau(q), D\tau(q)v)$中，有$W = D\tau^{\mathsf T}\,\tilde{W}\,D\tau$，且该假设与坐标图无关。由克拉默法则，$a(q, v)$光滑。因此@eq:lagm-second-order在每个自然坐标图的定义域上给出一个光滑向量场。其积分曲线满足$(q^i)' = v^i$和$(v^i)' = a^i(q, v)$。第一组方程说明曲线是$q(t)$的提升，第二组则是@eq:lagm-expanded。因此该坐标图中的积分曲线就是该坐标图中运动的提升。

设两个自然坐标图包含$(p, v)$。设$\gamma$是第一个坐标图中经过$(p, v)$的运动。由@thm:lagm-coordinate-free，它在第二个坐标图中也是运动。因此它的提升是两个向量场的积分曲线，且两个向量场在$(p, v)$处的值都是$\frac{d}{dt}(\gamma, \gamma')$。两个向量场在公共定义域上一致，于是构成$TQ$上的一个向量场$Z$。它是唯一的，因为它经过每点的积分曲线都已给定。最后一句是@thm:vff-integral-curves对$Z$的应用。
:::

形如@eq:lagm-second-order的场是二阶向量场：它在$(p, v)$处向$Q$投影为$v$。对于自然系统，$W = (g_{ij})$正定，所以命题成立。于是初始位置和速度确定了运动。对于双摆
$$ W = \begin{pmatrix} 2 & \cos\Delta \\ \cos\Delta & 1 \end{pmatrix} , \qquad \det W = 2 - \cos^2\Delta \ge 1 . $$ {#eq:lagm-double-matrix}
对于$L = q^2 v$的@pit:lagm-partial，$W = 0$，初始值什么也确定不了。当$L$依赖于$t$时，同样的步骤得到右端含$t$的方程组，而@thm:exu-picard-lindelof给出唯一运动。

::: check chk:lagm-tq
1. 求双摆动能在坐标$\theta_1, \theta_2$中的度量$g$，其中$m\ell^2 = 1$。
2. 对$Q = \mathbb{R}$和$L = \frac14 v^4$，$W$在哪里可逆？求出相应的运动。
3. 一个点在直线上自由运动。以坐标$s$和$x = e^s$写出其拉格朗日量，并用$x'' = 0$验证$s$方程。
:::
