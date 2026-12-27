---
title: 非均匀的鼓
---

## 质量与张力

覆盖在$U$上的膜，在点$x$处具有质量$\rho(x)$和张力$A(x)$。若其高度为$u(x) \cos \omega t$，则膜以一个频率振动。此时运动方程给出
$$ -\operatorname{div}(A \nabla u) = \lambda \rho u \ \text{ in } U , \qquad u = 0 \ \text{ on } \partial U , \qquad \lambda = \omega^2 . $$ {#eq:eei-drum}
如果我们把两种材料粘合在一起，$A$和$\rho$会发生跳跃。我们将它们视为有界且可测的，如同第3章所述。

对于$A = I$和$\rho = 1$，这是 N9 第7章的问题。在那里，特征值构成趋于$\infty$的序列，特征函数是完备的，而区域越大的音调越低。这些事实中哪些需要用到拉普拉斯算子？

::: example ex:eei-string (一根带重端的绳子)
设$U = (0, 1)$，$A = 1$，且$\rho = 1$在$(0, \frac12)$上，$\rho = 4$在$(\frac12, 1)$上。若$\lambda = \omega^2$为解，则其在左侧是$\sin \omega x$的倍数，在右侧是$\sin 2\omega(1 - x)$的倍数。在$x = \frac12$处，函数及其导数连续。设$s = \frac\omega2$。我们将斜率条件除以函数值条件：
$$ \cot s = -2 \cot 2s = -\frac{\cot^2 s - 1}{\cot s} , \qquad \text{so} \quad \tan^2 s = 2 . $$ {#eq:eei-string}
如果中间的两个正弦值都是 $0$，那么 $s$ 是 $\pi$ 的倍数，这也给出一个解。因此，$\omega = 2s$ 与 $s = 0.9553$、$\pi - 0.9553$、$\pi$ 以及以此类推，
$$ \lambda_1 = 3.6505 , \qquad \lambda_2 = 19.119 , \qquad \lambda_3 = 39.478 . $$
密度为$1$和$4$的均匀弦，其值为$\lambda_1 = \pi^2 = 9.870$和$\frac{\pi^2}{4} = 2.467$。拼接后的弦的值介于两者之间，且低于$\frac{\pi^2}{2.5} = 3.948$，即相同质量均匀分布时弦的值。
:::

所以这个列表是存在的，数值也落在我们预期的位置。但质量的位置很重要。靠近一端的质量移动得少，作用也小。@fig:eei-opening展示了方形鼓上的同样效果，此时$\lambda_1 = 6.888$。

@sec:eei-symmetric表明，对称性和紧致性就足以保证列表存在。@sec:eei-principal在不假设对称性的情况下保持了第一特征值；@sec:eei-ground-state则在方程非线性时用来替代瑞利商。

::: check chk:eei-opening
1. 在@ex:eei-string中，左边取$\rho = 4$，右边取$\rho = 1$。特征值如何变化？
2. 在弦上靠近$x = \frac12$的一小段，或靠近$x = 0$的一小段，放上质量$M$。哪一种情况使$\lambda_1$降得更多？
3. 证明：对于@eq:eei-drum的每个特征值，都有$\lambda > 0$。
:::
