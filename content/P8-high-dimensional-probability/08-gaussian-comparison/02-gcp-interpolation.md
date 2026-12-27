---
title: 两个高斯向量之间的路径
---

我们希望比较两个中心化高斯向量在$\mathbb{R}^n$中的$\mathbb{E} f(X)$和$\mathbb{E} f(Y)$。我们用一条高斯向量路径把它们连接起来，并沿路径计算均值的导数。函数及其导数不能增长过快。如果对所有$x$都有$\lvert f(x) \rvert \le a e^{b \lvert x \rvert}$，其中$a$和$b$为常数，我们就说$f : \mathbb{R}^n \to \mathbb{R}$具有*适度增长*。于是对每个高斯向量$X$，$f(X)$都可积，因为$e^{b \lvert X \rvert} \le \prod_i (e^{b X_i} + e^{-b X_i})$的均值有限。

第一个工具，**高斯分部积分**，将因子$X_i$替换为导数。

::: lemma lem:gcp-parts (高斯分部积分) {lean="none: Mathlib has integration by parts on the line, but not this formula for a Gaussian vector"}
设$X$是$\mathbb{R}^n$中的中心化高斯向量，协方差矩阵为$\Sigma$。设$f : \mathbb{R}^n \to \mathbb{R}$连续可微，且$f$及其一阶偏导数具有适度增长。则对每个$i$，
$$ \mathbb{E} [ X_i f(X) ] = \sum_{j=1}^n \Sigma_{ij} \, \mathbb{E} \, \partial_j f(X) . $$ {#eq:gcp-parts}
:::

对单个标准变量，结论是$\mathbb{E} g f(g) = \mathbb{E} f'(g)$。密度$\varphi(x) = e^{-x^2/2}/\sqrt{2\pi}$满足$\varphi'(x) = -x \varphi(x)$，所以这就是分部积分。@exr:gcp-parts把这一结论推广到每个$\Sigma$。矩阵$\Sigma$可能是奇异矩阵，此时$X$在$\mathbb{R}^n$上没有密度。所以证明不需要用到$X$的密度。

现在设$X$和$Y$是$\mathbb{R}^n$中相互独立的中心化高斯向量，协方差矩阵分别为$\Sigma^X$和$\Sigma^Y$。对$0 \le u \le 1$，我们令
$$ Z_u = \sqrt u \, X + \sqrt{1 - u} \; Y . $$ {#eq:gcp-path}
这是协方差矩阵为$u \Sigma^X + (1 - u) \Sigma^Y$的中心化高斯向量。路径从$Z_0 = Y$到$Z_1 = X$，@fig:gcp-path画出了这条路径。研究$\mathbb{E} f(Z_u)$作为$u$的函数，称为**高斯插值**。

::: figure fig:gcp-path {fig=p8-gcp-path width=1.0 panels=4}
$Z_u = \sqrt u \, X + \sqrt{1-u} \; Y$的同一组$300$个样本，分别对应$u = 0$、$\frac13$、$\frac23$和$1$。$Y$与$X$的坐标方差为$1$，相关系数为$-0.6$和$0.9$。椭圆的方程为$\langle z, \Sigma_u^{-1} z \rangle = 4$，其中$\Sigma_u$是$Z_u$的协方差矩阵。
:::

::: lemma lem:gcp-interpolation (高斯插值) {lean="none: not in Mathlib"}
设$f : \mathbb{R}^n \to \mathbb{R}$二阶连续可微，且$f$及其$1$阶和$2$阶偏导数具有适度增长。则$\phi(u) = \mathbb{E} f(Z_u)$在$[0, 1]$上连续，在$(0, 1)$上可导，且
$$ \phi'(u) = \frac12 \sum_{i,j=1}^n \big( \Sigma^X_{ij} - \Sigma^Y_{ij} \big) \, \mathbb{E} \, \partial_i \partial_j f(Z_u) . $$ {#eq:gcp-interpolation}
:::

::: proof
对所有$u$，都有$\lvert f(Z_u) \rvert \le a e^{b(\lvert X \rvert + \lvert Y \rvert)}$，且这个界可积。因此由控制收敛定理（@thm:mct-dominated），$\phi$连续。

设 $0 < \delta < \frac12$ 和 $\delta < u < 1 - \delta$。链式法则给出
$$ \frac{d}{du} f(Z_u) = \sum_{i=1}^n \partial_i f(Z_u) \Big( \frac{X_i}{2 \sqrt u} - \frac{Y_i}{2 \sqrt{1 - u}} \Big) . $$ {#eq:gcp-chain}
其绝对值至多为$C_\delta \, e^{b'(\lvert X \rvert + \lvert Y \rvert)}$，其中常数与$u$无关。因此可以在均值号下求导（@thm:mct-parameter-derivative），且$\phi'(u)$是@eq:gcp-chain右端的均值。

向量对$(X, Y)$是$\mathbb{R}^{2n}$中的中心化高斯向量，且$\mathbb{E} X_i Y_j = 0$。对它和函数$(x, y) \mapsto \partial_i f(\sqrt u \, x + \sqrt{1 - u} \; y)$应用@lem:gcp-parts。它关于$x_j$的导数是$\sqrt u \, \partial_j \partial_i f$，关于$y_j$的导数是$\sqrt{1 - u} \; \partial_j \partial_i f$。所以
$$ \mathbb{E} X_i \, \partial_i f(Z_u) = \sqrt u \sum_j \Sigma^X_{ij} \, \mathbb{E} \, \partial_i \partial_j f(Z_u) , \qquad \mathbb{E} Y_i \, \partial_i f(Z_u) = \sqrt{1 - u} \sum_j \Sigma^Y_{ij} \, \mathbb{E} \, \partial_i \partial_j f(Z_u) . $$
将此式代入@eq:gcp-chain。根号项相消，得@eq:gcp-interpolation。
:::

这个公式把比较转化成了关于符号的问题。如果对每一对$(i, j)$，数$\Sigma^X_{ij} - \Sigma^Y_{ij}$和$\partial_i \partial_j f$同号，那么$\phi$递增，从而$\mathbb{E} f(Y) \le \mathbb{E} f(X)$（@thm:mean-value）。接下来的三节将选取$f$。

::: check chk:gcp-interpolation
1. 计算 $\mathbb{E} g^4$，代入 $g \sim N(0, 1)$，使用 @eq:gcp-parts。
2. 设$f$如@lem:gcp-interpolation所示为凸函数，且$\Sigma^X - \Sigma^Y$为半正定矩阵。$\mathbb{E} f(X)$与$\mathbb{E} f(Y)$中哪一个更大？
:::
