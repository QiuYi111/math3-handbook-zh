---
title: 用于判断标准映射的测试方法
---

我们现在用三种语言描述同一个性质：形式、括号和矩阵。本节证明它们是一致的，然后找出两族大的典范映射。

## 三个检验

::: theorem thm:cano-characterization (典范映射的检验)
设$\Phi \colon N \to \bar{N}$是两个同维数$2n$的辛流形之间的光滑映射。则$\Phi$是典范的，当且仅当它保持所有括号，
$$ \{f \circ \Phi, g \circ \Phi\} = \{f, g\} \circ \Phi \qquad \text{for all smooth } f, g \text{ on } \bar{N} . $$ {#eq:cano-keeps-brackets}
设$N$和$\bar{N}$被典范坐标覆盖，如同余切丛那样。记$D$为$\Phi$在这些坐标下的偏导数矩阵，记$(Q^1, \dots, Q^n, P_1, \dots, P_n)$为$\Phi$的分量。则以下各项在所有点处以及对于覆盖的坐标，也彼此等价：

1. $D^{\mathsf T}JD = J$;
2. $DJD^{\mathsf T} = J$;
3. $\{Q^i, Q^j\} = 0$、$\{P_i, P_j\} = 0$和$\{Q^i, P_j\} = \delta^i_j$对所有$i, j$成立。
:::

你将在@exr:cano-characterization中证明这一点。第三个检验是用来手算的。对于$n = 1$，它是单个方程$\{Q, P\} = 1$。例如，$Q = \sqrt{2p}\,\sin q$和$P = \sqrt{2p}\,\cos q$在$p > 0$上满足
$$ \{Q, P\} = \sqrt{2p}\cos q \cdot \frac{\cos q}{\sqrt{2p}} + \frac{\sin q}{\sqrt{2p}} \cdot \sqrt{2p}\sin q = 1 . $$
这是@ex:cano-polar中的映射换用其他字母写出的形式。

该定理并未说明这样的映射是一一对应的，@ex:cano-polar仍是例子。它说明$D$可逆，所以每一点附近都存在逆映射，且逆映射也是典范的。

## 哈密顿流

由@thm:dfm-hamiltonian-flow，$X_H$的流$\theta_t$满足$\theta_t^*\omega = \omega$。因此，每个$\theta_t$都是从这样一些点的开集到其像的典范微分同胚：这些点的解存续到时间$t$。若$X_H$完备，该集合就是整个$N$。若不完备，它可能更小，对某些$t$甚至为空。

因此，运动本身是一族典范映射。@ex:cano-shears的剪切是$U(q)$和$T(p)$在时刻$a$的流。$M_3$的流是$\mathbf{q}$和$\mathbf{p}$一起绕第三轴的旋转，因为由@eq:cano-angular，变化率为$\{q^1, M_3\} = -q^2$、$\{q^2, M_3\} = q^1$、$\{q^3, M_3\} = 0$，对$\mathbf{p}$也是如此。

并非每个典范映射都是流映射。映射$z \mapsto Pz$取$P = \operatorname{diag}(-2, -\frac12)$时是典范的。假设它是平面上某个$H$的流在$\theta_1$时的映射。则$\theta_1$与所有$\theta_t$交换，所以$\theta_t(0)$是$\theta_1$的不动点。唯一的不动点是$0$，所以$0$是静止点。于是由@thm:dep-differentiable，对线性化场的矩阵$B$有$P = e^B$。因此$P$是实矩阵$e^{B/2}$的平方；该矩阵与$P$交换，因此是对角的。但$-2$不是实数的平方。

## 配置空间上映射的提升

坐标$q$的改变也会改变动量。余向量规则@eq:tgt-covector-change说明了如何改变。

::: definition def:cano-cotangent-lift (余切提升)
设$h \colon Q \to \bar{Q}$为一个微分同胚。其**余切提升**是映射$\hat{h} \colon T^*Q \to T^*\bar{Q}$，其中
$$ \hat{h}(q, p) = \bigl( h(q), \; p \circ (dh_q)^{-1} \bigr) . $$ {#eq:cano-lift}
:::

在坐标下，新的动量为$\bigl( Dh(q)^{-1} \bigr)^{\mathsf T}p$。逆映射是必需的，因为在$q$处的余向量必须作用于在$h(q)$处的向量。所以$h$至少必须是局部微分同胚。

::: proposition prop:cano-cotangent-lift (提升是典范的)
余切提升$\hat{h}$是微分同胚。它保持典范一形式，即$\hat{h}^*\bar\lambda = \lambda$，因此是典范的。此外$\widehat{h_1 \circ h_2} = \hat{h}_1 \circ \hat{h}_2$。
:::

::: proof
坐标公式表明$\hat{h}$是光滑的。复合的规则由链式法则得出，它表明$h^{-1}$的提升是$\hat{h}$的逆。设$\pi$和$\bar\pi$为投影。则$\bar\pi \circ \hat{h} = h \circ \pi$。对于$\xi = (q, p) \in T^*Q$和$v \in T_\xi(T^*Q)$，@def:dfm-tautological-form给出
$$ (\hat{h}^*\bar\lambda)_\xi(v) = \bar\lambda_{\hat{h}(\xi)}(d\hat{h}\,v) = p\bigl( (dh_q)^{-1}\,d\bar\pi\,d\hat{h}\,v \bigr) = p\bigl( (dh_q)^{-1}\,dh_q\,d\pi\,v \bigr) = p(d\pi\,v) = \lambda_\xi(v) . $$
由$\omega = -d\lambda$和@thm:dfm-pullback-d得$\hat{h}^*\bar\omega = \omega$。
:::

@fig:cano-cotangent-lift展示了圆映射$h(q) = q + \frac12\sin q$的提升，即$\hat{h}(q, p) = \bigl( h(q), p/(1 + \frac12\cos q) \bigr)$。在$h$拉伸圆的地方，动量变小，而面积不变。

::: figure fig:cano-cotangent-lift {fig=c8-cano-cotangent-lift width=1.0}
圆映射及其到圆柱面$T^*S^1$的提升，在$q = \pm\pi$处剪开。(a) $h(q) = q + \frac12\sin q$的图像。(b) 一个带状区域$0 \le p \le 1$，有十二个等宽的单元。(c) 带状区域的像。在$h$拉伸处它较低，在$h$将点压紧处它较高。每个单元保持其面积$\pi/6$。
:::

映射$(q, p) \mapsto (q, p - U'(q))$若$U'$不恒为$0$，则是典范映射，但不是提升，因为恒等映射的提升就是恒等映射。

## 对称性及其函数

设李群$G$从左作用于$Q$且作用光滑，设$\mathfrak{g}$为其李代数。对$\xi \in \mathfrak{g}$，设$\xi_Q$是由@eq:lgp-generator在$Q$上得到的生成元。映射$q \mapsto g \cdot q$的提升构成$G$在$T^*Q$上的作用。

::: proposition prop:cano-momentum-map (动量映射)
对$\xi \in \mathfrak{g}$，令
$$ M_\xi(q, p) = \langle p, \xi_Q(q) \rangle . $$ {#eq:cano-momentum-map}
那么：

1. 提升作用的生成元是哈密顿场$X_{M_\xi}$；
2. 对$\xi, \eta \in \mathfrak{g}$有$\{M_\xi, M_\eta\} = M_{[\xi, \eta]}$；
3. 若$H$是$T^*Q$上的函数，在提升作用下不变，则每个$M_\xi$都是$X_H$的首次积分。
:::

::: proof
1. 设$Y$是$\xi$的提升作用的生成元。它的流由提升组成，因此保持$\lambda$和$\mathcal{L}_Y\lambda = 0$。由@thm:dfm-cartan，$0 = d(\lambda(Y)) + i_Yd\lambda$，所以$i_Y\omega = d(\lambda(Y))$。因为$d\pi(Y) = \xi_Q$，我们有$\lambda(Y) = \langle p, \xi_Q(q) \rangle = M_\xi$。

2. 对$Q$上的场$X$，记$\langle p, X \rangle = \sum p_iX^i(q)$。由@eq:cano-bracket-coordinates
$$ \{\langle p, X \rangle, \langle p, Y \rangle\} = \sum_{i, j}p_i\Bigl( \frac{\partial X^i}{\partial q^j}Y^j - \frac{\partial Y^i}{\partial q^j}X^j \Bigr) = -\langle p, [X, Y] \rangle . $$ {#eq:cano-linear-functions}
对于固定的$q$，映射$g \mapsto g \cdot q$将$\xi$的右不变场映射到$\xi_Q$，因为$\exp(t\xi)g \cdot q = \exp(t\xi) \cdot (g \cdot q)$。由@exr:lgp-right-invariant及@thm:vff-bracket-jacobi的第4部分，得$[\xi_Q, \eta_Q] = -[\xi, \eta]_Q$。两个符号相互抵消。

3. $H$沿$X_{M_\xi}$的流是常数。所以$\{H, M_\xi\} = 0$，因而@prop:cano-first-integral适用。
:::

函数$M_\xi$合起来是@def:symn-momentum-map的动量映射，现在定义在$T^*Q$上：其中存在$p$，即$\partial L/\partial v$。第 3 部分用括号的语言表述为@thm:symn-noether。对于$G = SO(3)$上的$\mathbb{R}^3$和旋转向量$\mathbf{a}$，生成元是$\mathbf{a} \times \mathbf{q}$。因此$M_{\mathbf{a}} = \mathbf{p} \cdot (\mathbf{a} \times \mathbf{q}) = \mathbf{a} \cdot \mathbf{M}$，而第 2 部分在@prop:lgp-so3-cross下写作
$$ \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{M}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{M} . $$ {#eq:cano-rotation-brackets}
这是@prop:cano-angular-brackets再次出现。

::: check chk:cano-tests
1. $(q, p) \mapsto (q + p^2, p)$是标准的吗？$(q, p) \mapsto (qp, p)$在$p > 0$上是标准的吗？
2. 求$h(q) = q^3$在$q > 0$上的余切提升。为何$h$在$\mathbb{R}$的全部定义域上没有提升？
3. 求对应于$\mathbb{R}^3$的平移$\mathbf{q} \mapsto \mathbf{q} + s\mathbf{a}$和缩放$\mathbf{q} \mapsto e^s\mathbf{q}$的$M_\xi$。
:::
