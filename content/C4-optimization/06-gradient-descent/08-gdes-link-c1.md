---
title: 链接：最速下降法与共轭梯度法
---

C1 和 C3 用迭代法求解对称正定方程组$Ax = b$，换句话说，这些方法就是本章的方法。本节把这两种看法放在一起对照，并说明共轭梯度带来的好处。后面的章节不依赖本节。

## 线性系统作为最小化问题 {#sec:gdes-link-cg link=C1,C3}

设$A$为对称正定矩阵。根据C1中的@prop:itm-quadratic，二次型@eq:itm-quadratic、$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$的梯度为$Ax - b = -r$，即残差的负值。其最小化点是解$x^* = A^{-1} b$，且满足$f(x) - f^* = \frac12 \lVert x - x^* \rVert_A^2$。其常数为$\mu = \lambda_{\min}(A)$和$L = \lambda_{\max}(A)$，因此$\kappa$是$A$在2范数下的条件数。

| 本章 | C1 和 C3 |
| --- | --- |
| 梯度 $\nabla f(x)$ | 减去残差， $-r = Ax - b$ |
| 差距 $f(x) - f^*$ | $\frac12 \lVert e \rVert_A^2$ 与 $e = x^* - x$ |
| 固定步长的梯度下降法 $t$ | Richardson 迭代法 with $\alpha = t$ |
| 精确线搜索 | 最速下降法 |
| 循环坐标下降法 | 高斯-赛德尔迭代法 |
| 以$\mathrm{diag}(A)^{-1/2}$乘以$t = 1$ | Jacobi迭代法 |

固定步长的梯度下降法是$x_{k+1} = x_k + t r_k$，C3的理查森迭代法（@def:cit-richardson）。其在@prop:cit-richardson-optimal中的最优步长为$2/(\lambda_{\min} + \lambda_{\max})$，谱半径为$(\kappa - 1)/(\kappa + 1)$。这相当于@prop:gdes-optimal-step与$\mu = \lambda_{\min}$及$L = \lambda_{\max}$。进行精确线搜索时，梯度下降法是C1的最陡下降法（@def:itm-steepest-descent），其步长@eq:itm-line-search在$p = r$下等于函数`Exact`的步长。然后@thm:itm-descent-rate得到$\lVert e_{k+1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A$。由于$f - f^* = \frac12 \lVert e \rVert_A^2$，A范数下的收敛速率$q$等于间隙的收敛速率$q^2$，且这为@prop:gdes-exact-line-search。@fig:itm-zigzag显示了与@fig:gdes-opening相同的锯齿状行为。

### 共轭梯度法

梯度下降会遗忘：$x_{k+1}$依赖于$x_k$，且不依赖更早的任何内容。共轭梯度法保留一个额外的向量——前一个方向，并使每一个新方向与所有先前的方向关于A共轭。由@thm:nla-cg-optimal，结合$x_0 = 0$，迭代值$x_k$在Krylov空间$\mathcal{K}_k(A, b)$上最小化A范数的误差，因此也最小化了$f$。梯度下降法无论采用何种步长$t_0, \dots, t_{k-1}$，都具有$e_k = (I - t_{k-1} A) \cdots (I - t_0 A) e_0$，其$x_k$位于同一空间内。因此，在第$k$步时，共轭梯度法至少不逊于采用最优$k$步长的梯度下降法。

界限 @thm:itm-cg-chebyshev 是
$$ \lVert e_k \rVert_A \le 2 \Bigl( \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} \Bigr)^k \lVert e_0 \rVert_A , $$
界限 @eq:itm-cg-bound。步长因子约为 $1 - 2/\sqrt\kappa$，而梯度下降法（最优固定步长）为 $1 - 2/\kappa$。两种方法每一步均需一次与 $A$ 的乘法运算。下表给出了界限所需步数，以使 A-范数的误差减少至因子 $10^{-6}$。

| $\kappa$ | 第$1/L$步，因子$1 - 1/\kappa$ | 最优步长或最陡下降法 | 共轭梯度法 |
| --- | --- | --- | --- |
| $10^2$ | $1375$ | $691$ | $73$ |
| $10^4$ | $138\,149$ | $69\,078$ | $726$ |

增益约为一个因子$\sqrt\kappa$。第七章对一般的$L$光滑强凸函数，以$\sqrt\kappa$替代$\kappa$。C3的切比雪夫迭代（@thm:cit-chebyshev-semi）最接近这一结果：其固定系数需要$\lambda_{\min}$和$\lambda_{\max}$，而第七章则需要$\mu$和$L$。共轭梯度法通过内积计算其系数，无需这些条件。

C3 再次证明了该界限（@cor:cgm-kappa-bound），并将其应用于预处理（$M$），其中$\kappa(M^{-1} A)$替代了$\kappa(A)$。@sec:gdes-practice的缩放思想与梯度下降相同。步骤@eq:gdes-scaled结合$DD^{\mathsf T} = \mathrm{diag}(A)^{-1}$和$t = 1$是$x_{k+1} = x_k + \mathrm{diag}(A)^{-1} r_k$，即C1的雅可比迭代（@def:itm-jacobi）。由@eq:gdes-contraction-factor及@exr:gdes-quadratic-steps的论证可知，当且仅当$\mathrm{diag}(A)^{-1} A$的所有特征值均小于$2$时，该雅可比迭代从任意初始值都收敛。因此，对于对称正定矩阵$A$，雅可比迭代可能失效：其步长$1$可能过长。

### 最小二乘法

对于$f(x) = \frac12 \lVert Ax - b \rVert^2$，梯度是$A^{\mathsf T}(Ax - b)$。梯度下降是正常方程$A^{\mathsf T} A x = A^{\mathsf T} b$的理查森迭代法@thm:normal-equations。这是@sec:gdes-least-squares的兰德韦伯迭代法，以$\kappa(f) = \kappa(A)^2$由@prop:gdes-least-squares-constants实现。在不显式形成$A^{\mathsf T} A$的情况下运行正常方程上的共轭梯度法，称为CGNR；CGLS（@alg:cgm-cgls）是一种谨慎运行该方法的方式。通过@prop:cgm-cgnr-rate，每步的因子是$(\kappa - 1)/(\kappa + 1)$与$\kappa = \kappa(A)$。因此，CGLS需要数量级为$\kappa(A)$的步数，而兰德韦伯迭代法需要数量级为$\kappa(A)^2$的步数。LSQR（@alg:cgm-lsqr）在精确算术中给出相同的迭代序列（@thm:cgm-lsqr-cgls），并在浮点运算中表现更佳。CGLS和LSQR也展示了@fig:gdes-least-squares的半收敛性，提前停止使它们成为正则化方法[@hansen2010]。

对于一个小而密集的矩阵$A$，分解方法更优。QR分解在残差较小时误差为阶$\kappa(A) u$，而正规方程给出的是阶$\kappa(A)^2 u$。舍入误差@eq:gdes-rounding与$\kappa(f) = \kappa(A)^2$的组合为二阶，因此兰兰迭代法的最佳精度仅能达到正规方程的水平。

梯度法在以下四种情况下仍是合适的工具。

- 矩阵很大且稀疏，或者仅以一个计算 $Av$ 和 $A^{\mathsf T} w$ 的程序形式给出。因分解需要太多内存。
- 精度不必很高，或者早停就是正则化。
- 变量被约束于某个盒子或单纯形内。投影梯度（@sec:gdes-projected）能够处理这类集合，而共轭梯度法不能。
- 该函数不是二次函数。本章所要求的只是光滑性和凸性，而共轭梯度法是用于二次函数的方法。共轭梯度法存在非线性变体@nocedal2006。

### 坐标下降法与高斯-赛德尔法

在循环顺序中，对$f$进行坐标下降法一步，设定$(Ax - b)_i = 0$。
$$ x_i \leftarrow \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j \ne i} a_{ij} x_j \Bigr) $$
使用其他坐标的新值。一次迭代是一次高斯-赛德尔迭代@eq:itm-gauss-seidel。C1 通过研究特征值，证明了对每一个对称正定$A$（@prop:itm-gauss-seidel-spd）都收敛。本章解释为何无需对步长做任何限制：每一步都是沿一条直线的精确最小化，并使$f$减少$g_i^2 / (2 a_{ii})$，减少@eq:gdes-coordinate-decrease。雅可比迭代是一种缩放的梯度步，可能过长。

逐次超松弛法符合相同的框架。它将每一步坐标乘以一个因子 $\omega$，而与 @eq:gdes-coordinate-decrease 相同的计算得到
$$ f\Bigl( x - \omega \frac{g_i}{a_{ii}} e_i \Bigr) = f(x) - \omega (2 - \omega) \frac{g_i^2}{2 a_{ii}} . $$
每一步都恰好降低$f$，当且仅当$0 < \omega < 2$，即C1类的Ostrowski-Reich定理的条件（@thm:itm-ostrowski-reich）。

::: check chk:gdes-link-c1
设$A$为$3 \times 3$矩阵，对角线元素为$1$，其余元素均为$0.9$。证明$A$是正定矩阵。求$\mathrm{diag}(A)^{-1} A$的特征值，并判断雅可比迭代法对任意初值是否收敛。高斯-赛德尔迭代法是否收敛？
:::
