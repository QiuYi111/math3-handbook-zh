---
title: 一个区间上的动量
---

设 $\mathcal{H} = L^2(0, 1)$，设 $A_c = -i \frac{d}{dx}$，其定义域为 $C_c^\infty(0, 1)$，在 $\mathcal{H}$ 中稠密。这等于 $-i$ 乘以算子 $A_c$ 的 @eq:ubd-four-domains，我们沿用第一章中的名称。对于 $u, v \in C_c^\infty(0, 1)$，分部积分没有边界项，所以
$$ \langle v, A_c u \rangle = \int_0^1 \overline{v} \, (-i u') \, dx = \int_0^1 \overline{(-i v')} \, u \, dx = \langle A_c v, u \rangle . $$ {#eq:sadj-momentum-symmetric}
具有这种性质的算子称为对称算子。$A_c$是否像对称矩阵一样，拥有由正交归一特征向量构成的基？

它根本没有特征向量：如果$-i u' = z u$，则$u = c e^{izx}$，且这个函数在$(0, 1)$上具有紧支集，仅当$c = 0$。问题出在定义域上。让我们将其扩展到不必在端点处消失的函数。固定$\theta \in [0, 2\pi)$，令$A_\theta = -i \frac{d}{dx}$在
$$ D(A_\theta) = \{ u \in H^1(0, 1) : u(1) = e^{i\theta} u(0) \} . $$ {#eq:sadj-momentum-theta}
对于$u, v \in D(A_\theta)$，分部积分得$\langle v, A_\theta u \rangle - \langle A_\theta v, u \rangle = -i \big( \overline{v(1)} u(1) - \overline{v(0)} u(0) \big) = -i \, \overline{v(0)} u(0) \big( |e^{i\theta}|^2 - 1 \big) = 0$。因此$A_\theta$也是对称的，且$A_c \subset A_\theta$（$C_c^\infty(0, 1)$中的函数在两端点处为零）。现在$-i u' = \lambda u$与$u(1) = e^{i\theta} u(0)$在$u = e^{i\lambda x}$上成立当且仅当$e^{i\lambda} = e^{i\theta}$。特征值是$\lambda_k = \theta + 2\pi k$、$k \in \mathbb{Z}$，对应的特征函数是$e^{i(\theta + 2\pi k)x} = e^{i\theta x} e^{2\pi i k x}$。乘以$e^{i\theta x}$在$L^2(0, 1)$上是酉算子，且函数$e^{2\pi i k x}$构成一个完备正交归一系（由N8可知）。因此$A_\theta$的特征函数构成一个完备正交归一系，且$A_\theta$是对角矩阵，其实特征值为$\theta + 2\pi k$。@fig:sadj-opening展示了这些特征值随$\theta$的变化情况。

进一步扩大定义域，涵盖整个$H^1(0, 1)$，并称该算子为$A_{\max}$。那么每一个$z \in \mathbb{C}$都是特征值，对应的特征函数为$e^{izx}$。对于$z = i$，特征函数$e^{-x}$给出$\langle e^{-x}, A_{\max} e^{-x} \rangle = i \lVert e^{-x} \rVert^2$，其结果不是实数，因此$A_{\max}$不是对称的。

我们有一个由三个相同公式构成的算子链$A_c \subset A_\theta \subset A_{\max}$。通过@exr:ubd-boundary-spectrum与$\alpha = e^{-i\theta}$相乘，$A_\theta$的谱为$\theta + 2\pi \mathbb{Z}$，且$\sigma(A_{\max}) = \mathbb{C}$由@prop:ubd-spectrum-examples得到。算子$A_c$不是闭算子（@ex:ubd-cc-not-closed）。它的闭包$\bar A_c$的定义域为$H^1_0(0, 1)$，即$u \in H^1(0, 1)$在$u(0) = u(1) = 0$下的定义域（@exr:ubd-closure-cc），其谱为$\mathbb{C}$，因为$\bar A_c - z$的像与$e^{i \bar z x}$正交。

$A_\theta$ 中哪个算符是粒子在 $[0, 1]$ 上的动量？每个算符都描述如下：$A_\theta$ 描述一个粒子在环上的情形，其中穿过环的磁通量会在每圈上叠加相位 $e^{i\theta}$。数学无法在它们之间做出选择，但它可以告诉我们，存在恰好一个圆圈的选择。最小算符 $A_c$ 有两个“缺陷”，@ex:sadj-momentum-indices 通过缺陷指数 $(1, 1)$ 来计数，而 @sec:sadj-extensions 将这些缺陷转化为一组条件。

::: check chk:sadj-opening
1. $A_\pi$的特征值是什么？其中绝对值最小的是哪一个？
2. $\frac{1}{2}$是$\bar A_c$的特征值吗？它在$\bar A_c$的谱中吗？
:::
