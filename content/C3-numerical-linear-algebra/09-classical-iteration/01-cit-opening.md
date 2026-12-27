---
title: 重新回到模型问题
---

本章中，$A = D - L - U$是一个方阵，其对角部分$D$可逆，严格下三角部分为$-L$，严格上三角部分为$-U$。C1的三种经典方法是分裂$A = M - N$（@def:itm-splitting），其迭代矩阵为
$$ G_J = D^{-1}(L + U) , \qquad G_{GS} = (D - L)^{-1} U , \qquad G_\omega = (D - \omega L)^{-1} \bigl( (1 - \omega) D + \omega U \bigr) $$ {#eq:cit-three}
关于雅可比法、高斯-赛德尔法和超松弛法（@def:itm-sor）。每种方法在任意初始值下均收敛的条件是其矩阵的谱半径小于1（@thm:itm-splitting-converges）。

## 模型问题

我们的测试矩阵是 $m \times m$ 网格的 5 点矩阵 $A$，其点按行编号。对角线上为 4，每对邻点对应 $-1$，因此该矩阵等于 $h^{2}$ 乘以 @def:itm-discrete-laplacian 的离散拉普拉斯矩阵 $A_2$，乘以 $h = 1/(m + 1)$。缩放不会改变任何迭代过程。由 @prop:itm-laplacian-eigen 可知，$A$ 的特征值为 $4 - 2\cos k\pi h - 2\cos l\pi h$（对应 $1 \le k, l \le m$）。这里 $D = 4I$，因此 $G_J = I - A/4$ 的特征值为
$$ \mu_{kl} = \tfrac{1}{2} (\cos k\pi h + \cos l\pi h) , \qquad \rho(G_J) = \cos \pi h . $$ {#eq:cit-jacobi-eig}
@fig:cit-jacobi-spectrum展示了它们的$m = 7$。

::: figure fig:cit-jacobi-spectrum {fig=c3-cit-jacobi-spectrum width=0.85}
$G_J$在$7 \times 7$网格上的49个特征值$\mu_{kl}$，$h = 1/8$。一列点表示具有更高重数的特征值，0的重数为7。该集合关于0对称，$\rho(G_J) = \cos(\pi/8) = 0.924$。
:::

谱是对称的：$\mu_{m + 1 - k, m + 1 - l} = -\mu_{kl}$。@sec:cit-young表明，这种对称性适用于一大类矩阵，并且它确定了SOR的特征值。

## 四种速率

C1 给出了模型问题的雅可比法和高斯-赛德尔法速率（@prop:itm-model-rates），以及最佳SOR参数（@prop:itm-optimal-omega）。@sec:cit-chebyshev补充了切比雪夫加速。取$d = 6$位数字时，@eq:itm-steps预测需要$6 \ln 10 / (-\ln \rho)$步，我们向上取整。对于$m = 31$：

| 方法 | $\rho$ | 用于 $h = 1/32$ | 预测值 | 测量值 |
| --- | --- | --- | --- | --- |
| 雅可比 | $\cos \pi h$ | 0.99518 | 2,863 | 2,825 |
| 高斯-赛德尔 | $\cos^{2} \pi h$ | 0.99039 | 1,432 | 1,414 |
| 逐次超松弛法，$\omega_{\mathrm{opt}} = 1.8215$ | $\omega_{\mathrm{opt}} - 1$ | 0.8215 | 71 | 94 |
| 切比雪夫 | $\sqrt{\omega_{\mathrm{opt}} - 1}$ | 0.9063 | 141 | 147 |

预测值很接近，除了SOR方法。在$\omega_{\mathrm{opt}}$处，$G_\omega$的两个特征值相遇，且$G_\omega$存在若尔当块，因此误差表现为$k \rho^{k}$，而非$\rho^{k}$。间隙$1 - \rho$对于雅可比法和高斯-赛德尔法的阶为$h^{2}$，而对于另外两种方法则为$h$。当$h$减半时，前两种方法需要4倍的迭代步数，后两种方法需要2倍的迭代步数。

本章的安排如下。@sec:cit-m-matrices和@sec:cit-regular证明了雅可比法和高斯-赛德尔法对一大类矩阵均收敛，且高斯-赛德尔法收敛更快。@sec:cit-young证明了超松弛法与雅可比法之间的关系。@sec:cit-chebyshev说明了切比雪夫收敛速率，@sec:cit-ssor讨论了对称型和块型的变体。

::: check chk:cit-opening
1. $G_J$的$3 \times 3$网格的最大与最小特征值是多少？
2. 大约需要多少个雅可比步骤，才能使$63 \times 63$网格达到六位数字的精度？
3. 为什么高斯-赛德尔法大约只需要雅可比法一半的步数？
:::
