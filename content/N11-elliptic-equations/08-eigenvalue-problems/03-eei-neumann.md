---
title: 诺伊曼特征值
---

## 一个自由边界

让膜的边缘自由运动，或使加热房间的墙壁绝缘。则边界条件为$\partial_\nu u = 0$。在弱形式中它不会出现，如@def:ewk-neumann所示：我们只需取更多的测试函数。设$U$为一个连通的利普希茨域。数$\mu$是$-\Delta$在$U$中的**诺伊曼特征值**，如果存在函数$u \ne 0$属于$H^1(U)$，且
$$ \int_U \nabla u \cdot \nabla v \, dx = \mu \int_U u v \, dx \qquad \text{for all } v \in H^1(U) . $$ {#eq:eei-neumann-weak}
常数函数满足这个条件，其中$\mu = 0$。

::: proposition prop:eei-neumann (诺伊曼特征值)
设$U$为一个连通的利普希茨域。

1. 诺伊曼特征值构成一个序列 $0 = \mu_1 < \mu_2 \le \mu_3 \le \cdots$，其中 $\mu_k \to \infty$，每个特征值出现的次数等于其特征子空间的有限维数。存在 $\mu_k$ 的特征函数 $\psi_k$，它们构成 $L^2(U)$ 的一个完备正交归一系，并且
$$ \mu_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{\lVert \nabla u \rVert^2}{\lVert u \rVert^2} , $$ {#eq:eei-neumann-minmax}
其中$E$遍历$H^1(U)$的维数为$k$的子空间。
2. $\mu_k \le \lambda_k$ 对所有 $k$ 成立，其中 $\lambda_k$ 是 Dirichlet 特征值。
3. 对于所有$u \in H^1(U)$，其均值为$u_U$
$$ \lVert u - u_U \rVert \le \frac{1}{\sqrt{\mu_2}} \, \lVert \nabla u \rVert , $$ {#eq:eei-best-constant}
且不可能有更小的常数。
:::

证明是@exr:eei-neumann-proof。它对形式$\int \nabla u \cdot \nabla v + \int uv$重复了@thm:eei-spectrum。定义域必须是利普希茨域，因为我们需要$H^1(U)$在$L^2(U)$中的紧嵌入，而具有许多小房间的域可能会失去这一性质。

因此，对于$p = 2$，Poincaré-Wirtinger 不等式（@thm:esm-poincare-wirtinger）中的最佳常数为$\mu_2^{-1/2}$。当$U = (0, \pi)$时，我们有$\mu_2 = 1$，特征函数为$\cos x$，这是@ex:esm-wirtinger发现的。

数字$\mu_2$在加热房间中具有意义。温度$v$满足$v_t = \Delta v$，且墙壁是绝热的。对于初始值$\sum_k c_k \psi_k$，它为
$$ v(x, t) = \sum_k c_k \, e^{-\mu_k t} \, \psi_k(x) . $$
第一项是平均温度，它不会改变。其余部分的范数至多是其在$t = 0$时范数的$e^{-\mu_2 t}$倍。在两个房间之间有一条宽度为$w$的窄走廊时，@ex:esm-dumbbell表明$\mu_2 < 2w$。热量在两个房间之间传递的速度可以任意慢。

## 较大的房间可能更快。

对于狄利克雷特征值，较小的区域具有更高的音调。许多读者会期待这里也是如此。

::: example ex:eei-rectangles (一个矩形在一个正方形内)
矩形$(0, l) \times (0, h)$的特征函数为$\cos \frac{j \pi x}{l} \cos \frac{k \pi y}{h}$，对应的诺伊曼特征值为
$$ \pi^2 \Big( \frac{j^2}{l^2} + \frac{k^2}{h^2} \Big) , \qquad j, k = 0, 1, 2, \dots $$ {#eq:eei-rectangle}
(@exr:eei-neumann-rectangle)。因此$\mu_2 = \pi^2 / \max(l, h)^2$：只取决于较长的一边。单位正方形有$\mu_2 = \pi^2 = 9.870$。边长为$1.3$和$0.1$、旋转了$45$度的矩形能放进这个正方形，因为$\frac{1.3 + 0.1}{\sqrt2} = 0.990 < 1$。它的$\mu_2 = \frac{\pi^2}{1.69} = 5.840$。较小的集合具有*较低*的特征值（@fig:eei-neumann）。
:::

::: figure fig:eei-neumann {fig=n11-eei-neumann width=0.95}
(a) 单位正方形内有一个旋转过的矩形，边长为$1.3$和$0.1$。这些线是矩形第二个诺伊曼特征函数的等值线。(b) 两个集合的前五个特征值，圆点表示正方形，圆环表示矩形。在$2$处，较大的集合取值较大，为$9.870$，而另一个为$5.840$。
:::

::: pitfall pit:eei-neumann-monotone (零延拓)
域单调性的证明将试探函数作$0$延拓。一个属于$H^1(\tilde U)$、但在边界上不满足$0$的函数，经过这一步后会产生跳跃，不再属于$H^1(U)$。因此，@cor:eei-monotone第3部分的证明对@eq:eei-neumann-minmax不成立；由@ex:eei-rectangles可知，其结论是错误的。
:::

::: check chk:eei-neumann
1. 为什么对于连通区域有$\mu_2 > 0$？两个不相交圆盘的并集的$\mu_2$是什么？
2. 证明特征函数$\psi_k$（其中$k \ge 2$）的平均值为$0$。
3. 正方形$(0, a)^2$（其中$a < 1$）位于单位正方形内。比较$\mu_2$。这是否与@ex:eei-rectangles矛盾？
4. 利用两个极值公式证明@prop:eei-neumann的第2部分。
:::
