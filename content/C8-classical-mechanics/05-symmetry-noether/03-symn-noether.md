---
title: 诺特定理
---

一个单参数对称群给出一个积分，并且有公式可求 [@noether1918; @arnold1989, §20]。不需要特殊的坐标图。

## 向量场的积分

对$TQ$上的一点$(p, v)$和向量$w \in T_pQ$，定义
$$ \Bigl\langle\frac{\partial L}{\partial v}(p, v), w\Bigr\rangle = \frac{d}{ds}\Big|_{s=0} L(p, v + sw) = \sum_i \frac{\partial L}{\partial v^i}(q, v)\,w^i . $$ {#eq:symn-fiber}
中间项不依赖坐标图，所以右边在每个自然坐标图中都是同一个数。余向量$\partial L/\partial v$的分量是广义动量$p_i$。

::: definition def:symn-noether-integral (诺特积分)
设$X$是定义在$Q$上的光滑向量场。它给出一个函数
$$ I_X(p, v) = \Bigl\langle\frac{\partial L}{\partial v}(p, v), X(p)\Bigr\rangle $$ {#eq:symn-noether-integral}
在$TQ$上。如果$X$的流$h_s$保持$L$，则$I_X$是$h_s$的诺特积分。
:::

::: lean def:symn-noether-integral
:::

::: theorem thm:symn-noether (诺特定理)
设$(Q, L)$是拉格朗日系统，设$h_s$是单参数对称群，生成元为$X$。则
$$ I_X = \Bigl\langle\frac{\partial L}{\partial v}, \frac{d}{ds}\Big|_{s=0} h_s\Bigr\rangle $$
在每一条运动过程中保持不变。如果$h_s$仅仅是场$X$的局部流，且保持$L$，则同样成立。若$L$与$t$无关，且矩阵$W$在$TQ$上可逆，则$I_X$是运动在$TQ$上的场$Z$的一个一阶积分。
:::

::: lean thm:symn-noether
:::

这是**诺特定理**在力学中的表述。我们给出两个证明。第一个是简短的计算。第二个说明常数的来源。

::: proof
思路：沿任意曲线计算$I_X$的导数，然后使用运动方程。

设$q(t)$是坐标图中的光滑曲线，并设沿曲线有$\mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i}$。乘积法则给出
$$ \frac{d}{dt}I_X(q, q') = \sum_i \mathcal{E}_iX^i + \Bigl( \sum_i X^i\frac{\partial L}{\partial q^i} + \sum_{i,j} \frac{\partial X^i}{\partial q^j}(q^j)'\frac{\partial L}{\partial v^i} \Bigr) . $$ {#eq:symn-identity}
这对每条曲线都成立。如果$X$保持$L$，则由@eq:symn-infinitesimal括号中的量为$0$。如果该曲线是一条运动，则所有$\mathcal{E}_i$都为$0$。因此$I_X$在每个坐标图中的导数为$0$，并且它沿整条运动保持不变。最后一句由@prop:lagm-second-order-field得出，因为$TQ$的每一点都是某条运动的起点。
:::

证明仅在提升曲线的点上使用该条件。它不需要对所有$s$都存在$h_s$。恒等式@eq:symn-identity也涉及非运动的曲线，诺特正是以这种形式陈述了她的定理。

## 哈密顿原理的证明

曲线$\gamma \colon [a, b] \to Q$的作用量是$L$沿其提升的积分。第三章证明了哈密顿原理：端点固定时，一条曲线是运动，当且仅当它的作用是稳定的。映射$h_s$保持作用量，但会移动端点。所以我们不能把$h_s \circ \gamma$直接代入该原理。第二个证明在区间内把对称变换逐渐引入再逐渐撤去。

::: proof
设$\gamma$是区间上的运动，$t_0$是区间内一个时刻，$[a, b]$是包含$t_0$的小区间，且其像位于一个坐标图中。设$\eta$是$[a, b]$上的光滑函数，它在$a$附近和$b$附近都等于$0$。对小的$s$，定义曲线
$$ \gamma_s(t) = h_{s\eta(t)}(\gamma(t)) . $$ {#eq:symn-cutoff}
它们在端点附近与$\gamma$相同，因此这是允许的变分。在$s = 0$处取$\delta q = \partial\gamma_s/\partial s$。则$\delta q = \eta X$，并且
$$ \frac{d}{ds}\Big|_{s=0}\int_a^b L(\gamma_s, \gamma_s', t)\,dt = \int_a^b \sum_i\Bigl( \frac{\partial L}{\partial q^i}\delta q^i + \frac{\partial L}{\partial v^i}(\delta q^i)' \Bigr)dt = -\int_a^b \sum_i \mathcal{E}_i\,\delta q^i\,dt = 0 . $$ {#eq:symn-stationary}
分部积分没有端点项，因为$\delta q$在$a$和$b$附近为$0$。这就是我们需要的哈密顿原理的部分。

现在用对称变换计算同一个导数。由$t$中的链式法则，取$\sigma = s\eta(t)$，
$$ \gamma_s'(t) = d(h_\sigma)(\gamma'(t)) + s\eta'(t)\,X(\gamma_s(t)) . $$
若去掉最后一项，$L$将变为$L(Th_\sigma(\gamma, \gamma')) = L(\gamma, \gamma')$，这与$s$无关。最后一项通过$s\eta'(t)\,I_X(\gamma, \gamma')$使$L$变为关于$s$的一阶项，通过@eq:symn-fiber。因此@eq:symn-stationary表示
$$ \int_a^b \eta'(t)\,I_X(\gamma(t), \gamma'(t))\,dt = 0 , \qquad \text{hence} \qquad \int_a^b \eta\,\frac{d}{dt}I_X(\gamma, \gamma')\,dt = 0 $$ {#eq:symn-eta}
对每个这样的$\eta$都成立。如果$I_X$的导数在$t_0$处不是$0$，那么它在$t_0$附近会保持一个符号。若某个函数$\eta \ge 0$满足$\eta(t_0) > 0$，并且在这部分以外为$0$，就会给出一个非零积分。因此导数在$t_0$处为$0$，而$t_0$是区间内任意时刻。
:::

第二个证明说明了这个积分的含义。对称变换把整条曲线移动而不付出代价。把$s$改变 Delta 的代价在时间中是$\eta' I_X$，而在一条运动上，这一代价对每个$\eta$都必须抵消。所以$I_X$不能变化。

## 螺旋场

一根导线绕$z$轴缠成螺旋线，每转一圈升高$2\pi\beta$。它的力场在螺旋变换下不变
$$ h_s(\mathbf{x}) = R_s\mathbf{x} + \beta s\,\mathbf{e}_3 , \qquad X(\mathbf{x}) = \mathbf{e}_3 \times \mathbf{x} + \beta\mathbf{e}_3 , $$ {#eq:symn-screw}
其中$R_s$是绕$z$轴旋转角度$s$的旋转。它在旋转下会变，在平移下也会变。

::: example ex:symn-screw (螺旋场的积分)
设$L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$，且$U \circ h_s = U$。映射$h_s$是等距变换，所以由@prop:symn-natural它们是对称变换。诺特积分是
$$ I = m\mathbf{x}' \cdot (\mathbf{e}_3 \times \mathbf{x}) + \beta mz' = M_z + \beta p_z , $$ {#eq:symn-screw-integral}
因为$\mathbf{x}' \cdot (\mathbf{e}_3 \times \mathbf{x}) = \mathbf{e}_3 \cdot (\mathbf{x} \times \mathbf{x}')$。一般来说，$M_z$和$p_z$都会发生变化。在$M_z$上有所损失，却在$\beta p_z$上获得补偿。
:::

@fig:symn-noether展示了一个位于半径为$1$的圆柱面上的点，该点处于该场中。其坐标是角度$\varphi$和高度$z$。由$m = 1$、$\beta = \frac12$和$U = \cos(\varphi - 2z)$可得$L = \frac12(\varphi'^2 + z'^2) - U$。该群的轨道是斜率为$\frac12$的直线，即圆柱面上的螺旋线，以及$I = \varphi' + \frac12z'$。

::: figure fig:symn-noether {fig=c8-symn-noether width=0.95}
(a) 把圆柱面剪开。灰色线是螺旋映射的轨道，$U$在每条轨道上取常值。这条曲线是从$\varphi = 0$、$z = 0.2$出发，初值为$\varphi' = 1$、$z' = 0.8$的运动。(b) 沿这个运动，$\varphi'$和$\frac12z'$会变化，它们的和保持值$1.4$。
:::

## 点与映射群

::: example ex:symn-shift-rotation ($N$点的平移与旋转)
设 $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x}_1, \dots, \mathbf{x}_N)$。若 $U$在所有点平移$s\mathbf{b}$时不变，则生成元为 $X = (\mathbf{b}, \dots, \mathbf{b})$且
$$ I_X = \sum_i m_i\mathbf{v}_i \cdot \mathbf{b} = \mathbf{P} \cdot \mathbf{b} . $$
如果$U$在所有点绕单位向量$\mathbf{n}$旋转时不变，则$X = (\mathbf{n} \times \mathbf{x}_i)_i$和
$$ I_X = \sum_i m_i\mathbf{v}_i \cdot (\mathbf{n} \times \mathbf{x}_i) = \mathbf{n} \cdot \sum_i \mathbf{x}_i \times m_i\mathbf{v}_i = \mathbf{M} \cdot \mathbf{n} . $$
这里$\mathbf{P}$是线性动量（@def:nwtn-linear-momentum），$\mathbf{M}$是总角动量。
:::

第一行又是@prop:nwtn-momentum的第2部分。对称性也可能只在某一个方向上成立。在重力场$U = \sum_i m_igz_i$中，不变量是$P_x$、$P_y$和$M_z$。

在黎曼流形$L = \frac12\lvert v\rvert_g^2$上的自由运动中，每个 Killing 场$X$都给出不变量$\langle X, v\rangle_g$。在以到轴线的距离$r$描述的旋转曲面上，它是$r^2\varphi'$。它是$r$与垂直于子午线方向的速度的乘积。

::: pitfall pit:symn-family (一个对称性无法产生积分)
势能$U = x^4 + y^4$在旋转四分之一圈下具有对称性。角动量不是常量，因为力不是中心力。该定理需要对所有小的$s$都有映射$h_s$，而有限群没有生成元。
:::

::: check chk:symn-noether
1. 设$L = \frac12(x'^2 + y'^2) - U(x - y)$。求一个单参数对称群及其不变量。
2. 一个点在母线竖直的光滑圆锥面上受重力场作用而运动。哪个不变量来自对称性？
3. 在第二个证明中，在整个$[a, b]$上取$\eta = 1$，并取一条端点会移动的曲线。那么计算说明了什么？
:::
