---
title: 旋转的随机游走
---

拿一个球，标记其北极。随机选择球面上的一点作为轴，绕该轴旋转$90^\circ$。然后选择一个新的轴，再次进行旋转。每次旋转都是$SO(3)$中的一个随机元素，经过$n$次旋转后，球的位置是旋转的乘积$g_n \cdots g_2g_1$。

转动一次后，我们对位置已经了解很多。它是一次绕某条轴转动 $90^\circ$ 的旋转，并且标记点不可能位于球面的下半部分。事实上，如果 $\mathbf{n}$ 是轴，那么转动后的极点 $R(\mathbf{n}, 90^\circ)\mathbf{e}_3$ 的高度为
$$ \langle \mathbf{e}_3, R(\mathbf{n}, 90^\circ)\mathbf{e}_3 \rangle = n_3^2 \ge 0 . $$ {#eq:pewe-first-height}
这是$R(\mathbf{n}, \theta)v = (\cos\theta)v + (1 - \cos\theta)\langle \mathbf{n}, v \rangle\mathbf{n} + (\sin\theta)\,\mathbf{n} \times v$式，用于$\theta = 90^\circ$和$v = \mathbf{e}_3$。

经过两轮后，下半部分不再空置，经过四轮后，云朵在各处看起来相同（@fig:pewe-opening）。因此，路径忘记了它从哪里开始。速度是多少？

::: example ex:pewe-two-turns (两轮)
设$q_i = \cos 45^\circ + \sin 45^\circ \, \mathbf{n}_i$为两个转动的单位四元数（@thm:lgp-su2-so3）。$q_2q_1$的实部为$\frac12(1 - \langle \mathbf{n}_1, \mathbf{n}_2 \rangle)$。轴相互独立，因此$s = \langle \mathbf{n}_1, \mathbf{n}_2 \rangle$在$[-1, 1]$上是均匀分布的，根据球面上带状区域面积的阿基米德定理。故$\cos\frac\theta2 = \frac12(1 - s)$在$[0, 1]$上对乘积的角度$\theta \in [0, \pi]$是均匀分布的。
$$ \text{the density of } \theta \text{ after two turns is } \tfrac12\sin\tfrac\theta2 , \qquad 0 \le \theta \le \pi . $$ {#eq:pewe-two-turns}
它的期望值是 $\int_0^\pi \frac\theta2\sin\frac\theta2 \, d\theta = 2$ 弧度，约等于 $114.59^\circ$。对于哈尔测度，密度为 $(1 - \cos\theta)/\pi$，其期望值为 $126.48^\circ$（@eq:lhaa-angle）。因此，两圈并不够。
:::

更多轮次时直接计算很困难。第$n$轮之后的规律是群$SO(3)$上的$n$重卷积。在圆上我们已知该如何处理。设$\mu$为随机角度$\varphi$的分布律，设$c_m$为$e^{im\varphi}$的期望。对于$n$个独立角度的和，其期望$e^{im\varphi}$为$c_m^n$。因此傅里叶级数将卷积转化为乘积，而数字$c_m^n$与$m \ne 0$说明了该分布与均匀分布之间的偏差程度。

对于圆群，函数$e^{im\varphi}$执行两件事。每个都是一个同态，$e^{im(\varphi + \psi)} = e^{im\varphi}e^{im\psi}$，且它们共同构成$L^2$的一个正交归一基。但$SO(3)$只有恒等同态映射到圆群，因为每个旋转都是一个交换子：它是两个半转$A$和$PAP^{-1}$的乘积。解决方法是让数$e^{im\varphi}$变为矩阵。所有$d$的同态$SO(3) \to U(d)$都执行同样的两件事。这是彼得-韦伊定理对于$SO(3)$的内容。

在第7.9节中，我们再次回到球的问题。其中我们证明，经过四次移动后最终位置的任何检验，其概率上最多只能以$0.0191$的优势将行走过程与哈尔测度区分开。

::: check chk:pewe-opening
1. 旋转$90^\circ$后，若轴线为水平方向，标记点可能的位置在哪里？
2. 一个随机轴旋转后，标记点的平均高度为$90^\circ$。
3. 两轮之后，总角度不超过$90^\circ$的概率是多少？与哈尔测度相比如何？
:::
