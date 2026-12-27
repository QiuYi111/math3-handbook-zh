---
title: 本章小结
---

- 梯度下降沿下降方向，即负梯度，移动。步长可以是固定的、精确的，或由线搜索求得。对于$L$-光滑函数，固定步长$t$至少能降低$f$$t(1 - Lt/2) \lVert \nabla f \rVert^2$，因此在$(0, 2/L)$中的每一步都使$f$下降，而$t = 1/L$给出最好的界（@def:gdes-descent-direction，@def:gdes-step-size，@prop:gdes-one-step，@alg:gdes-fixed）。
- 对于凸的$L$-光滑函数，取步长$1/L$时，迭代点不会远离极小值点，且$f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2 / (2k)$，这是亚线性速率。证明把一步不等式对各步相加，和式伸缩。没有凸性时，最小平方梯度按$1/k$的速度下降（@prop:gdes-monotone-distance，@thm:gdes-convex-rate，@thm:gdes-nonconvex-rate）。
- 在强凸性下，差距每步缩小$1 - \mu/L$倍。该步是收缩步，最优固定步长$2/(\mu + L)$使距离缩小$(\kappa - 1)/(\kappa + 1)$倍，约需$\kappa \log(1/\varepsilon)$步达到容差$\varepsilon$（@thm:gdes-strong-rate，@prop:gdes-contraction，@prop:gdes-optimal-step，@cor:gdes-iteration-count）。
- 对于最小二乘法 $L = \sigma_{\max}^2$ 和 $\mu = \sigma_{\min}^2$，因此该问题的条件数是矩阵条件数的平方。梯度下降法即为Landweber迭代法，在病态问题中若数据含有噪声，则提前停止比精确解能得到更好的结果（@prop:gdes-least-squares-constants）。
- 在二次函数上，精确线搜索使差距缩小$((\kappa - 1)/(\kappa + 1))^2$倍。回溯法配合Armijo条件能找到至少为$\min(t_0, \beta/L)$的步长，并把速率中的$L$换成$L/\beta$后仍然成立，无需知道$L$（@prop:gdes-exact-line-search，@def:gdes-armijo，@alg:gdes-backtracking，@prop:gdes-armijo-step-bound，@thm:gdes-backtracking）。
- 在闭凸集上，投影梯度法在每一步之后把点投影回该集合。梯度映射代替梯度，无约束方法的速率依然成立。Frank-Wolfe 方法只需要在集合上做线性最小化，速率为 $2LD^2/(k + 2)$（@def:gdes-projected-gradient，@alg:gdes-projected，@def:gdes-gradient-mapping，@prop:gdes-gradient-mapping，@thm:gdes-projected-rate，@alg:gdes-frank-wolfe，@prop:gdes-frank-wolfe）。
- 一个小梯度限制了强凸性下的差距。缩放会改变$\kappa$，且收缩的舍入误差不会累积。在二次函数上进行随机坐标下降，每步可将期望差距降低$1 - \mu/(n L_{\max})$倍，循环扫描相当于高斯-赛德尔法的一步（@alg:gdes-coordinate，@prop:gdes-coordinate）。
- 带有固定步长的梯度下降法在线性系统中等价于Richardson迭代，而使用精确一维搜索时则对应C1的最陡下降法。共轭梯度法达到因子$(\sqrt\kappa - 1)/(\sqrt\kappa + 1)$，第七章对一般强凸函数也达到了该因子。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\kappa$ | $L/\mu$ 的条件数，适用于 $L$-光滑、$\mu$-强凸函数 | @sec:gdes-strong |
| $G_t(x)$ | 投影梯度法的梯度映射 $(x - P_C(x - t \nabla f(x)))/t$ | @sec:gdes-projected |
