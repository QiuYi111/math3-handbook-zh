---
title: KAM定理
---

柯尔莫哥洛夫在1954年宣布，大多数不变环面在微小扰动下仍然存在[@kolmogorov1954]。阿诺德对解析哈密顿函数给出了证明[@arnold1963]，莫泽对圆环上的光滑映射证明了一个定理[@moser1962]。我们陈述这个定理，解释它的假设，并说明证明的思路。

## 定理陈述

这个定理保住的是频率，不是作用量。我们固定一个良好的频率向量，再去找具有这个频率向量的环面。为此，频率必须随作用量变化。

::: definition def:kam-nondegenerate (柯尔莫哥洛夫非退化条件)
如果可积哈密顿函数$H_0(I)$在$D$上满足**柯尔莫哥洛夫非退化条件**，即
$$ \det\frac{\partial^2H_0}{\partial I^2}(I) \ne 0 \qquad \text{for all } I \in D . $$ {#eq:kam-nondegenerate}
:::

::: lean def:kam-nondegenerate
:::

该矩阵是频率映射$\nu = \partial H_0/\partial I$的导数。所以由@thm:inverse-function可知，这个映射是局部微分同胚，并且在每个频率向量附近，都有属于某个环面的丢番图频率向量。

::: theorem thm:kam-kam (KAM定理) {lean="none: the book quotes the theorem without a proof, and Mathlib does not have it"}
设$D \subseteq \mathbb{R}^n$是开集，设$H_0$在$D$上实解析，$H_1$在$T^n \times D$上实解析，并设$H_0$满足条件@eq:kam-nondegenerate。设$D_0 \subset D$是紧集，$\tau > n - 1$，$\gamma > 0$。则存在$\varepsilon_0 > 0$，使得当$0 < \varepsilon < \varepsilon_0$时，对$H = H_0 + \varepsilon H_1$有下面的结论成立。

1. 设$I_* \in D_0$有一个频率向量$\nu_* = \nu(I_*)$，它满足@eq:kam-diophantine，参数为$\gamma$和$\tau$。于是$H$有一个不变环面，它是$T^n$的解析像。在环面上合适的角坐标$\theta$下，运动是$\theta' = \nu_*$。当$\varepsilon \to 0$时，这个环面趋于$T^n \times \{I_*\}$。
2. 现在让$\gamma > 0$的每个值都按结论1取。随着$\varepsilon \to 0$，$T^n \times D_0$中不在这些不变环面上的所有点所成集合的测度趋于$0$。
:::

这就是**KAM定理**，以柯尔莫哥洛夫、阿诺德和莫泽命名。我们在这里不证明它。证明见[@arnold1963]，圆环上映射的证明见[@moser1962]。综述及许多推广见[@arnold1989, 附录8]。

慢慢读这个陈述。它说的是所有时间，从$-\infty$到$\infty$。在存活的环面上，作用量永远保持在$I_*$附近，运动是准周期的。所以对于大多数初始点，我们第二个问题的答案是：不会发生剧烈变化。这个定理对其他点什么也没说。这些点构成一个测度很小的集合。但对固定的$\gamma$，结论1中的环面构成一个没有内点的闭集，所以其余部分是开的、稠密的。

@prop:kam-diophantine-measure说明了为什么结论2在想法上可以由结论1推出。当$\gamma$很小时，大多数频率向量在$\gamma$和$\tau$下是丢番图的；由非退化条件，大多数作用量的频率向量也是如此。

## 哪些系统是非退化的？

::: example ex:kam-degenerate (四个可积系统)
- 对自由转子，$H_0 = \frac12\sum I_j^2$，矩阵是单位矩阵。条件成立。
- 对谐振子，$H_0 = \sum\nu_jI_j$，矩阵是$0$。所有环面的频率都相同，定理不起作用。
- 对空间中的开普勒问题，由@prop:hjac-delaunay可知，$H_0$只依赖于一个作用量。矩阵的秩为$1$。所以定理不能直接用于行星。阿诺德为此推广了这个定理[@arnold1963b]。
- 对周期力，$\hat H_0 = H_0(I) + P$在@eq:kam-extended中，矩阵有一行是零。这里定理的一个变体只需要$\det(\partial^2H_0/\partial I^2) \ne 0$，因为第二个频率是$1$，从不改变。当$n = 1$时，这就是@thm:kam-twist。
:::

## 证明为什么成立

这一部分只是提纲，不是证明。柯尔莫哥洛夫并没有变换整个函数$H$。他只看一个环面，想要得到下面这种形式
$$ H(\varphi, I) = E + \langle\nu_*, I\rangle + O(\lvert I\rvert^2) $$ {#eq:kam-normal-form}
其中最后一项可以依赖于$\varphi$。如果$H$具有这种形式，那么环面$I = 0$是不变的，它的频率向量是$\nu_*$。开始时，$H$与这种形式相差大小为$\varepsilon$的项，即一个关于$\varphi$的函数和一个关于$I$的线性部分。

一步是辛变量变换，它消除了阶数为$\varepsilon$的这些项。这一步使用了三样东西。

1. 解齐次方程两次，对固定向量$\nu_*$。它损失了来自小除数的一个因子以及部分光滑性，但@eq:kam-diophantine控制了这一损失。
2. 动作的一点微小调整。它使频率保持在$\nu_*$，此时非退化条件起作用。
3. 使用辛映射而非形式代入。因此新系统再次是哈密顿系统，且此步骤可以重复进行。

你执行一步@exr:kam-kolmogorov。新误差的大小为$\varepsilon^2$，而非$\varepsilon$。因此该方法的行为类似于牛顿法。

::: example ex:kam-newton (牛顿法战胜小除数)
在步骤$j$中，小除数带来一个按$b^j$增长的因子，因为每一步的定义域都在缩小。于是误差满足$\varepsilon_{j + 1} \le Cb^j\varepsilon_j^2$，其中$C \ge 1$且$b > 1$。设$e_j = Cb^{j + 1}\varepsilon_j$。那么
$$ e_{j + 1} = Cb^{j + 2}\varepsilon_{j + 1} \le C^2b^{2j + 2}\varepsilon_j^2 = e_j^2 . $$ {#eq:kam-newton}
若$e_0 = Cb\,\varepsilon_0 < 1$，则$e_j \le e_0^{2^j}$，误差趋于$0$的速度比任意幂$b^{-kj}$都快。对线性方法，$\varepsilon_{j + 1} \le Cb^j\varepsilon_{j}\,\varepsilon_0$，最终$b^j$这个因子会占上风。
:::

::: pitfall pit:kam-theorem (该定理没有说明的内容)
一般证明中给出的数$\varepsilon_0$远低于自然界中的实际值。该定理并不能证明太阳系是稳定的。另外，存活的环面并不构成一个开集。从实验得到的精确数值出发，也无法判断它究竟位于环面上，还是位于空隙中。
:::

::: check chk:kam-theorem
1. $H_0 = \frac12I_1^2 + I_2$是否满足条件@eq:kam-nondegenerate？$H_0 = \frac12I_1^2 - \frac12I_2^2$呢？
2. 当$H_1 = 0$时，所有环面都存活。@thm:kam-kam的结论1给出了其中哪些？
3. 设$n = 1$。不借助该定理，证明所有满足$\nu \ne 0$的轨道都存活。
:::
