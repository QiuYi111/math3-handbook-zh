---
title: 链接：lasso 与岭回归
---

P2 讨论岭回归，它是 lasso 较早的“近亲”。本节通过近端算子比较这两种惩罚项。后续章节不依赖本节内容。

## 同一拟合下的两种惩罚项 {#sec:prox-link-ridge link=P2}

岭回归（@def:ols-ridge）最小化 $\lVert \mathbf{Y} - X\mathbf{b} \rVert^2 + \lambda \lVert \mathbf{b} \rVert^2$。两边除以 $2$，就得到本章的$\frac12 \lVert X\mathbf{b} - \mathbf{Y} \rVert^2 + \frac{\lambda}{2} \lVert \mathbf{b} \rVert^2$问题：设计矩阵 $X$ 代替了 $A$，响应变量 $\mathbf{Y}$ 代替了 $b$。它也叫 Tikhonov 正则化。Lasso @eq:prox-lasso 用 $\lambda \lVert \mathbf{b} \rVert_1$ 代替了平方 2-范数。两者都把系数拉向 $0$。只有 Lasso 会把其中一些系数恰好设为 $0$。

当$X$的列是正交归一时，差异最明显，即$X^{\mathsf T} X = I$。此时$\frac12 \lVert X\mathbf{b} - \mathbf{Y} \rVert^2 = \frac12 \lVert \mathbf{b} - X^{\mathsf T} \mathbf{Y} \rVert^2 + \frac12 \lVert \mathbf{Y} \rVert^2 - \frac12 \lVert X^{\mathsf T} \mathbf{Y} \rVert^2$，每个惩罚问题都是其惩罚项在最小二乘估计 $\hat{\boldsymbol{\beta}} = X^{\mathsf T} \mathbf{Y}$ 处的近端算子：
$$ \hat{\boldsymbol{\beta}}_{\text{ridge}} = \frac{1}{1 + \lambda} \hat{\boldsymbol{\beta}} , \qquad \hat{\boldsymbol{\beta}}_{\text{lasso}} = S_\lambda(\hat{\boldsymbol{\beta}}) . $$ {#eq:prox-ridge-lasso}
第一个是@eq:prox-quadratic，其中$A = I$，$b = 0$。第二个是@prop:prox-soft-thresholding。岭回归把每个系数都乘以同一个因子。系数原本不是 $0$，就不会变成 $0$。Lasso 把每个系数向 $0$ 移动相同的量 $\lambda$，并把满足$\lvert \hat\beta_j \rvert \le \lambda$的每个系数设为 $0$。因此，Lasso 选择变量，岭回归不选择变量。@fig:prox-opening中，拟合的椭圆在顶点处接触 1-范数的菱形，在光滑点处接触圆球。

对于一般的$X$，@prop:ols-ridge-svd在奇异坐标下给出相同的图景：岭回归把沿$\mathbf{v}_j$的分量乘以$d_j^2/(d_j^2 + \lambda)$。这些坐标混合了所有变量，因此岭回归估计通常没有零分量。1-范数在旋转下不保持不变，Lasso 的零值出现在变量的坐标中。

两条路径显示出相同的差异。@fig:ols-ridge-path的岭路径在$\lambda$中是光滑的，所有系数只在极限中趋于 $0$。@fig:prox-lasso-path的 Lasso 路径在$\lambda$中是分段线性的：当$\lambda \ge \lambda_{\max}$时它为 $0$，其中@prop:prox-lasso-zero；随着$\lambda$减小，变量逐个进入。在该图中，八个变量中有两个在$\lambda_{\max}/100$时还没有进入。

*弹性网的惩罚项。* 惩罚项$\lambda_1 \lVert \mathbf{b} \rVert_1 + \frac{\lambda_2}{2} \lVert \mathbf{b} \rVert^2$的近端算子$S_{\lambda_1}(v)/(1 + \lambda_2)$逐分量作用：先阈值，再收缩。当$X$的两列几乎相等时，Lasso 往往只选中其中一列，而这个惩罚项让两列分担权重。

*$\lambda$的选择。* 两种方法都需要一个权重。P2 用交叉验证（@def:ols-loocv）来选择它。岭估计是$\mathbf{Y}$的线性函数，所以留一交叉验证要为每个$\lambda$做一次拟合。Lasso 估计不是$\mathbf{Y}$的线性函数，因此这个捷径失效。实践中把数据分成$K$份，通常是$K = 10$，每留出一份就拟合一次 Lasso 路径@alg:prox-lasso-path。借助热启动，整条路径的代价只是单次拟合的几倍。

*稀疏恢复。* 设 $\mathbf{Y} = X \boldsymbol{\beta} + \text{noise}$，其中未知数多于观测值，就像@sec:prox-fista中的 Lasso。$\boldsymbol{\beta}$无法由最小二乘求出，因为方程有无穷多个解。当$\boldsymbol{\beta}$的非零项很少，且$X$的列在小集合上接近正交时，Lasso 可以求出它。压缩感知理论阐明了这一点。

从贝叶斯的角度看，岭回归是$\boldsymbol{\beta}$上正态先验的后验众数，Lasso 是拉普拉斯先验的后验众数。
