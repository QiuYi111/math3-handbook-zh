---
title: 从速度到动量
---

拉格朗日方程的形式为$\frac{d}{dt}(\partial L/\partial v^i) = \partial L/\partial q^i$。左边给出其变化率的量并不是速度。它是$L$对速度的导数，而@pit:lagm-canonical-momentum 称之为正则动量。

## 动量是一个余向量

设$L$为定义在$n$维流形$Q$上的拉格朗日量（@def:lagm-lagrangian）。在切空间$T_qQ$上，函数$v \mapsto L(q, v)$是向量空间上的光滑函数。它在$v$处的导数是线性映射$T_qQ \to \mathbb{R}$，也就是@def:tgt-cotangent-space的余切空间$T_q^*Q$中的一个元素。

::: definition def:hmec-legendre-map (勒让德映射)
拉格朗日量$L$在$Q$上的**勒让德映射**，是满足下列条件的映射$\mathbb{F}L \colon TQ \to T^*Q$：
$$ \mathbb{F}L(q, v)(w) = \frac{d}{ds}L(q, v + sw)\Big|_{s = 0} , \qquad v, w \in T_qQ . $$ {#eq:hmec-legendre-map}
协变向量$p = \mathbb{F}L(q, v)$是$(q, v)$处的**共轭动量**。在自然坐标系中，其分量为
$$ p_i = \frac{\partial L}{\partial v^i}(q, v) , \qquad i = 1, \dots, n . $$ {#eq:hmec-momentum}
如果$L$依赖于$t$，则每个时间对应一个这样的映射。
:::

这个定义仅使用向量空间$T_qQ$，因此与坐标系无关。分量也体现了这一点。在坐标变换$\tilde{q} = \tau(q)$下，速度会按$\tilde{v} = D\tau(q)v$改变。链式法则给出$p = D\tau(q)^{\mathsf T}\tilde{p}$，这就是协矢的规则@eq:tgt-covector-change。速度和动量不属于同一类向量，只有在给出$L$时才能进行比较。

::: example ex:hmec-polar-momentum (极坐标中的动量)
对于平面内质量为$m$的自由质点，有$L = \frac12m(r'^2 + r^2\theta'^2)$。因此$p_r = mr'$和$p_\theta = mr^2\theta'$。第二个@eq:nwtn-m-polar的角动量。它不是质量乘以速度的某个分量，其单位与$p_r$不同。乘积$p_r \cdot r' + p_\theta \cdot \theta'$具有能量的单位，这一点在每张图中都成立。
:::

## 正则与超正则拉格朗日量

用$(q, p)$代替$(q, v)$时，我们必须能够逆向推导。在自然坐标系中，让$W = (\partial^2L/\partial v^i\partial v^j)$为@prop:lagm-second-order-field的矩阵。$\mathbb{F}L$在坐标$(q, v)$和$(q, p)$下的导数是
$$ \begin{pmatrix} I & 0 \\ * & W \end{pmatrix} , \qquad \text{with the determinant} \quad \det W . $$ {#eq:hmec-fl-derivative}

::: definition def:hmec-hyperregular (正则与超正则拉格朗日量)
$Q$上的拉格朗日量$L$称为正则的，如果$W$在$TQ$上的每一点都可逆。若$\mathbb{F}L \colon TQ \to T^*Q$是微分同胚，则称其为**超正则拉格朗日量**。如果$L$依赖于$t$，则此性质必须在每一时刻成立。
:::

由@eq:hmec-fl-derivative及逆函数定理（@thm:inverse-function）可知，$L$正则当且仅当$\mathbb{F}L$是局部微分同胚。因此，超正则的$L$是正则的，但反之不成立。

::: example ex:hmec-three-lagrangians (直线上的三个拉格朗日量)
1. 对于$L = \frac12mv^2 - U(q)$与$m > 0$，我们有$p = mv$。这个$L$是超正则的。
2. 对于$L = e^v$我们有$p = e^v$和$W = e^v > 0$。这个$L$是正则的。但仅出现动量$p > 0$，所以$L$不是超正则的。
3. 对于$L = \frac14v^4$我们有$p = v^3$。这个映射是双射，但$W = 3v^2$在$v = 0$处$0$，其反函数$v = p^{1/3}$在那里不光滑。所以$L$不是正则的。
:::

在力学系统中，动能是一个黎曼度量，因此一切性质都良好。

::: proposition prop:hmec-natural-legendre (拉格朗日映射的一个自然系统)
设$L = \frac12\langle v, v\rangle_q - U(q)$为自然力学系统的拉格朗日量。则$L$是超正则的，且
$$ \mathbb{F}L(q, v) = \langle v, \cdot\,\rangle_q . $$
在自然图中$p = W(q)v$，其中$W(q) = (g_{ij}(q))$是度量矩阵。因此$\mathbb{F}L$是每个切空间上的线性同构$T_qQ \to T_q^*Q$，由度量给出。
:::

::: proof
我们有$L(q, v + sw) = L(q, v) + s\langle v, w\rangle_q + \frac12s^2\langle w, w\rangle_q$。在$s = 0$处的导数是$\langle v, w\rangle_q$。在局部坐标下，它是$\sum g_{ij}(q)v^iw^j$，所以$p = W(q)v$，且@def:hmec-hyperregular的矩阵是$W(q)$。它是正定的，所以$v = W(q)^{-1}p$。因此$\mathbb{F}L$是双射，且其逆映射的各分量光滑，因为$W(q)^{-1}$的各元素光滑。
:::

@fig:hmec-legendre-map展示了椭圆上一个珠子的这种映射。配置空间是一个圆，而$TQ$和$T^*Q$都是圆柱体。但$TQ$中速度恒定的圆，并不是$T^*Q$中动量恒定的圆。

::: figure fig:hmec-legendre-map {fig=c8-hmec-legendre-map width=1.0}
质量为$1$的自由珠子在椭圆上运动时的勒让德映射，位置在$(1.3\cos q, 0.7\sin q)$处。(a) 切丛中的曲线$v = 0$、$v = \pm\frac12$和$v = \pm1$。(b) 它们在余切丛中的像，以及$p = (1.69\sin^2q + 0.49\cos^2q)\,v$。每条竖直线经线性映射变为同一$q$处的竖直线，且比例因子依赖于$q$。
:::

对于单摆来说，这个因子是常数：$p = m\ell^2v$。这就是为什么它的两个相图看起来相同。

::: check chk:hmec-opening
1. 求 $L = \frac12m\ell^2v^2 + bv$ 在常数 $b$ 下的共轭动量。$L$ 是超正则的吗？
2. 一个点以$L = -mc_0^2\sqrt{1 - v^2/c_0^2}$运动了$\lvert v\rvert < c_0$。证明$v \mapsto p$是$(-c_0, c_0)$到$\mathbb{R}$的双射，并从$p$求出$v$。
3. 在极坐标中，用$x$、$y$、$p_x$和$p_y$表示$p_r$和$p_\theta$。
:::
