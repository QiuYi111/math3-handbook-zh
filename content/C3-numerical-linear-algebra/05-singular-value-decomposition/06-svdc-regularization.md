---
title: 病态问题与正则化
---

回到@sec:svdc-opening的模糊信号。函数`Problem`取信号$x$，它在$(0.2, 0.45)$上取一个矩形、在0.7处有一个光滑凸起。它用模糊矩阵@eq:svdc-blur和范数为$10^{-3} \lVert A x \rVert = 3.98 \cdot 10^{-3}$的噪声$e$计算$b = A x + e$。

## 为何朴素解法失效

矩阵非奇异，所以$A^{-1} b$存在。在SVD$A = U \Sigma V^{\mathsf T}$中，它表示为
$$ A^{-1} b = \sum_{i = 1}^{n} \frac{u_i^{\mathsf T} b}{\sigma_i} v_i = x + \sum_{i = 1}^{n} \frac{u_i^{\mathsf T} e}{\sigma_i} v_i . $$ {#eq:svdc-naive}
噪声没有偏好方向，因此其系数$u_i^{\mathsf T} e$大小约为$\lVert e \rVert / \sqrt{64} = 5.0 \cdot 10^{-4}$。除以$\sigma_i$，该值低于$10^{-16}$，会淹没$x$。绘制$\lvert u_i^{\mathsf T} b \rvert$与$\sigma_i$的关系图可显示数据所能支持的内容（@fig:svdc-picard）。

::: figure fig:svdc-picard {fig=c3-svdc-picard width=0.9}
模糊问题的Picard图：$\sigma_i$（黑线）、$\lvert u_i^{\mathsf T} b \rvert$（强调色点）及其比值（圆圈），对数尺度。虚线为噪声水平$\lVert e \rVert / 8 = 5.0 \cdot 10^{-4}$。系数随$\sigma_i$下降，降到该水平后大致保持，比值则增大到$10^{12}$以上。
:::

当$i$较小时，系数$u_i^{\mathsf T} b$比$\sigma_i$下降得快，比值也下降，在$i = 17$处最小。值$\sigma_i$在$i = 29$处穿过噪声水平。此后，$u_i^{\mathsf T} b$主要是噪声，$i > 30$上的中位数为$4.0 \cdot 10^{-4}$，比值按$1/\sigma_i$增长。Hansen把使第一部分成立的精确数据所具有的性质命名为@hansen1990。

::: definition def:svdc-picard (离散皮卡条件)
设$A = U \Sigma V^{\mathsf T}$，$b_{\mathrm{ex}} = A x_{\mathrm{ex}}$为精确的右端项。若系数$\lvert u_i^{\mathsf T} b_{\mathrm{ex}} \rvert$平均而言比奇异值$\sigma_i$衰减得快，只要$\sigma_i$高于噪声水平，则数据满足**离散Picard条件**。
:::

在此条件下，@eq:svdc-naive的前几项承载信号，后几项承载噪声。好的方法保留前几项，并抑制其余项。

## 滤波器

滤波解的形式为
$$ x_\varphi = \sum_{i = 1}^{n} \varphi_i \, \frac{u_i^{\mathsf T} b}{\sigma_i} \, v_i $$ {#eq:svdc-filtered}
其中滤波因子为$0 \le \varphi_i \le 1$。秩$k$的截断SVD在$i \le k$时取$\varphi_i = 1$，超出时取$\varphi_i = 0$，所以$x_k$是用$A_k$代替$A$后问题$A_k^{+} b$的解。对模糊信号，最佳秩为$k = 23$，相对误差为$\lVert x_k - x \rVert / \lVert x \rVert = 0.157$。第二个滤波器是光滑的。

::: definition def:svdc-tikhonov (Tikhonov正则化)
设$A$为实$m \times n$矩阵，$b \in \mathbb R^{m}$和$\lambda > 0$。在**Tikhonov正则化**中，解$x_\lambda$最小化
$$ \lVert A x - b \rVert_2^{2} + \lambda^{2} \lVert x \rVert_2^{2} . $$ {#eq:svdc-tikhonov}
数字$\lambda$是正则化参数。
:::

Tikhonov于1963年为积分方程提出该方法[@tikhonov1963]。在统计学中，同一方法称为岭回归[@hoerl1970]。

::: proposition prop:svdc-tikhonov-stacked (Tikhonov作为最小二乘)
当$\lambda > 0$时，$x_\lambda$是下列问题的唯一最小二乘解：
$$ \min_x \, \Bigl\lVert \begin{pmatrix} A \\ \lambda I \end{pmatrix} x - \begin{pmatrix} b \\ 0 \end{pmatrix} \Bigr\rVert_2 , $$ {#eq:svdc-stacked}
且它满足$(A^{\mathsf T} A + \lambda^{2} I) x = A^{\mathsf T} b$。
:::

::: proof
@eq:svdc-stacked中范数的平方是$\lVert A x - b \rVert^{2} + \lVert \lambda x \rVert^{2}$，即@eq:svdc-tikhonov。堆叠矩阵的列包含$\lambda I$，所以最小二乘解唯一，并满足正规方程（@thm:normal-equations）。它的Gram矩阵是$A^{\mathsf T} A + \lambda^{2} I$，与$(b, 0)$的乘积为$A^{\mathsf T} b$。
:::

所以，对$(m + n) \times n$的堆叠矩阵作Householder QR分解，可算出$x_\lambda$，而无需形成$A^{\mathsf T} A$（@exr:svdc-stacked）。

::: theorem thm:svdc-filter (Tikhonov是一种滤波器)
设$A = U \Sigma V^{\mathsf T}$为奇异值分解，奇异值为$\sigma_1, \dots, \sigma_n$，$m \ge n$，且$\lambda > 0$。则$x_\lambda$是滤波解@eq:svdc-filtered，其中
$$ \varphi_i = \frac{\sigma_i^{2}}{\sigma_i^{2} + \lambda^{2}} , $$ {#eq:svdc-tik-filter}
当$\sigma_i = 0$时该项为0。记$c_i = u_i^{\mathsf T} b$，$b_\perp$为$b$在$u_1, \dots, u_n$张成空间之外的部分，
$$ \lVert x_\lambda \rVert_2^{2} = \sum_{\sigma_i > 0} \Bigl( \frac{\varphi_i c_i}{\sigma_i} \Bigr)^{2} , \qquad \lVert A x_\lambda - b \rVert_2^{2} = \sum_{i = 1}^{n} \bigl( (1 - \varphi_i) c_i \bigr)^{2} + \lVert b_\perp \rVert_2^{2} . $$ {#eq:svdc-lnorms}
:::

::: proof
记$x = V y$。由于$V$正交，$\lVert x \rVert = \lVert y \rVert$，且$U^{\mathsf T}(A x - b)$在$i \le n$时第i个分量为$\sigma_i y_i - c_i$，超出部分为$-U^{\mathsf T} b_\perp$的分量。所以@eq:svdc-tikhonov等于
$$ \sum_{i = 1}^{n} \bigl( (\sigma_i y_i - c_i)^{2} + \lambda^{2} y_i^{2} \bigr) + \lVert b_\perp \rVert^{2} . $$
每一项只依赖一个$y_i$，其导数$2 \sigma_i (\sigma_i y_i - c_i) + 2 \lambda^{2} y_i$在$y_i = \sigma_i c_i / (\sigma_i^{2} + \lambda^{2}) = \varphi_i c_i / \sigma_i$处为零。该项是严格凸二次函数，所以此处是它的最小值。于是$\sigma_i y_i - c_i = -(1 - \varphi_i) c_i$，由此得@eq:svdc-lnorms。
:::

@fig:svdc-filter比较了两个滤波器。Tikhonov保留满足$\sigma_i \gg \lambda$的分量，把满足$\sigma_i \ll \lambda$的分量乘以约$\sigma_i^{2} / \lambda^{2}$。于是噪声项$\varphi_i (u_i^{\mathsf T} e) / \sigma_i$约为$\sigma_i (u_i^{\mathsf T} e) / \lambda^{2}$，很小。

::: figure fig:svdc-filter {fig=c3-svdc-filter width=0.8}
以$\lambda = 10^{-3}$为例，滤波因子作为$\sigma$的函数。保留$\sigma_i > \lambda$的截断SVD是阶跃（黑线）。Tikhonov正则化是光滑曲线（强调色），在$\sigma = \lambda$处等于$\tfrac12$，在$\sigma \ge 10 \lambda$时大于0.99，在$\sigma \le \lambda / 10$时小于0.01。
:::

## L曲线

若$\lambda$太小，噪声占主导，$\lambda = 10^{-6}$时误差$\lVert x_\lambda - x \rVert / \lVert x \rVert$超过98。若$\lambda$太大，信号会被磨平。随$\lambda$增大，残差范数增大，解的范数减小（@exr:svdc-lcurve）。两者在对数尺度上互相对画，形成**L曲线**，因形状得名。Hansen提出把拐角（曲率最大的点）作为参数[@hansen1992]。

::: algorithm alg:svdc-tikhonov (用L曲线作Tikhonov正则化)
1. 计算 SVD $A = U \Sigma V^{\mathsf T}$ 和 $c = U^{\mathsf T} b$
2. 在网格$\lambda_1 < \dots < \lambda_N$上，$\log \lambda$均匀分布的$\lambda$：
3. | $\varphi_i \leftarrow \sigma_i^{2} / (\sigma_i^{2} + \lambda^{2})$，以及$\rho_j$、$\eta_j \leftarrow$，@eq:svdc-lnorms的两个范数
4. 用差分求$p = \log \rho$和$q = \log \eta$关于$\log \lambda$的导数
5. $j^{*} \leftarrow$最大曲率$(p' q'' - p'' q') / (p'^{2} + q'^{2})^{3/2}$的索引
6. 返回 $\lambda_{j^{*}}$ 和 $x_{\lambda_{j^{*}}} = \sum_i \varphi_i (c_i / \sigma_i) v_i$
:::

SVD之后，每个$\lambda$需要$O(n)$次浮点运算，因此细密网格很便宜。函数`LCurve`和`Corner`执行第2到第5行。

在@fig:svdc-lcurve中，拐角处相对误差为0.205。网格上最佳$\lambda$为$5.37 \cdot 10^{-3}$，相对误差0.162；最佳截断SVD为0.157。后两者需要精确的$x$，实际问题中并没有。拐角只是启发式方法，曲线没有明显拐角时会失效。

::: figure fig:svdc-lcurve {fig=c3-svdc-lcurve width=0.85}
模糊问题的L曲线，601个$\lambda = 10^{-6 + j/100}$：对数尺度下$\lVert x_\lambda \rVert$对$\lVert A x_\lambda - b \rVert$。拐角（强调色）在$\lambda = 9.77 \cdot 10^{-4}$，残差$3.05 \cdot 10^{-3}$，$\lVert x_\lambda \rVert = 4.46$，相对误差0.205。空心圆标出误差最小的$\lambda$。
:::

::: check chk:svdc-regularization
1. 为什么@fig:svdc-picard中的系数$\lvert u_i^{\mathsf T} b \rvert$在接近$5 \cdot 10^{-4}$时停止下降？
2. $\sigma = 3 \lambda$的Tikhonov因子是什么？
3. 对许多$\lambda$值，哪种更省：做一次SVD，还是对每个$\lambda$对@eq:svdc-stacked做一次QR？
:::
