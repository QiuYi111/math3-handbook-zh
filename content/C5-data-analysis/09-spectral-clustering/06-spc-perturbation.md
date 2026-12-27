---
title: 接近理想情形
---

实际图是连通的，高斯图总是如此，所以@thm:spc-ideal要求的连通分量并不存在，它不适用。但若少数轻边连接各组，图就只比有连通分量的图改变一点。本节用C3的sin θ定理界定特征向量的变化。我们用$L$来处理，这时变化是一个拉普拉斯矩阵。

## 把组间边作为扰动

固定把$V$分成各组$A_1, \dots, A_k$。将权重拆为$W = W_0 + W_1$，其中$W_0$保留组内的边，$W_1$保留组间的边。拉普拉斯矩阵关于权重是线性的，所以$L = L_0 + E$，其中$L_0$是$W_0$的拉普拉斯矩阵，$E$是$W_1$的拉普拉斯矩阵。两者都半正定。设
$$ d_{\mathrm{out}} = \max_i \sum_{j \text{ in another group}} w_{ij} $$
是顶点发往其他组的最大权重。

::: theorem thm:spc-perturbation (接近理想情形时的特征向量) {lean="none: Mathlib has the Laplacian matrix of a simple graph, but not the canonical angles between two subspaces or the Davis-Kahan theorem"}
在此设定下，设每组在$W_0$中都连通，且$Z$的列为$\mathbf{1}_{A_j} / \sqrt{\lvert A_j \rvert}$。设$\hat U$是$n \times k$矩阵，其列标准正交，且是$L$对应于$\lambda_1(L), \dots, \lambda_k(L)$的特征向量。则$\lVert E \rVert \le 2 d_{\mathrm{out}}$，$\lambda_k(L) \le \lVert E \rVert$。若
$$ \delta = \lambda_{k + 1}(L_0) - \lambda_k(L) > 0, $$
则$Z$与$\hat U$的列空间之间的标准角满足
$$ \lVert \sin \Theta(Z, \hat U) \rVert \le \frac{\lVert E \rVert}{\delta} \le \frac{2 d_{\mathrm{out}}}{\delta} . $$
:::

::: proof
$E$是图$W_1$的拉普拉斯矩阵，其最大度为$d_{\mathrm{out}}$。由@prop:spc-spectrum-range可知，它的特征值都在$[0, 2 d_{\mathrm{out}}]$中，所以$\lVert E \rVert \le 2 d_{\mathrm{out}}$。

每组都是$W_0$的一个连通分量。由@thm:spc-laplacians可知，$L_0$的零空间维数为$k$，其标准正交基是$Z$的列，且$\lambda_k(L_0) = 0$。由Weyl不等式（@cor:man-weyl）可知，$\lambda_k(L) \le \lambda_k(L_0) + \lVert E \rVert = \lVert E \rVert$。

现在将@thm:ept-davis-kahan与$A = L_0$、$A + E = L$、$\hat X = \hat U$和$X_1 = Z$一起应用。$L$在$\hat U$下的特征值位于$[a, b] = [0, \lambda_k(L)]$内。$L_0$的其他特征值至少为$\lambda_{k + 1}(L_0) = b + \delta$，因此位于$(a - \delta, b + \delta)$之外。该定理给出$\lVert \sin \Theta(Z, \hat U) \rVert \le \lVert E \rVert / \delta$。
:::

差距$\delta$比较两件事。$\lambda_{k + 1}(L_0)$通过@sec:spc-cheeger来衡量每个群体内部的凝聚力。$\lambda_k(L) \le \lVert E \rVert$衡量群体之间的连接强度。根据韦伊的观点，$\delta \ge \lambda_{k + 1}(L_0) - \lVert E \rVert$。因此，当群体间的权重远小于群体内部的连通性时，该界限是有用的。

一个小角度意味着对于某个正交矩阵 $Q$，$\hat U$ 接近于 $Z Q$（以 Frobenius 范数 @exr:spc-perturbation-rows 衡量）。$Z Q$ 的行是 @thm:spc-ideal 的理想行 $q_j / \sqrt{\lvert A_j \rvert}$，因此 $\hat U$ 的少数行可能远离其理想行。在行上进行 k-means 可以找到这些组，最多只有少数几个点。Ng、Jordan 和 Weiss 为 $L_{\mathrm{sym}}$ 及其缩放后的行 [@ngjordanweiss2002] 证明了此类界限。对于 $L_{\mathrm{sym}}$，该论证不够清晰，因为组间边也会改变 $D^{-1/2}$ 中的度数。

## 一条从理想情况出发的路径

@fig:spc-perturbation展示了@fig:spc-spectrum的三个模拟分组随组间边增多而如何变化。我们取高斯图，设$\sigma = 0.7$，按真实分组划分，并将组间权重乘以$t$：$W(t) = W_0 + t W_1$。在$t = 0$时，图有三个连通分量，且$\lambda_4(L_0) = 1.7174$。在$t = 1$时，它是高斯图。

::: figure fig:spc-perturbation {fig=c5-spc-perturbation width=0.95}
对于权重$W_0 + t W_1$，@fig:spc-spectrum的三个模拟分组的指示向量与$L$的三个最小特征向量之间的最大标准角的正弦，以@thm:spc-perturbation的界$\lVert E \rVert / \delta$为上界。在$t = 0.05$时，正弦为$0.0181$，界为$0.1399$。界在$t = 0.3$与$t = 0.35$之间超过1。在$t = 1$时，正弦为$0.1572$，而$\lVert E \rVert = 4.7626$、$\delta = 1.5488$。
:::

该界在20个值$t = 0.05, 0.1, \dots, 1$处均成立，且是真值正弦的7.7到19.6倍。在$t = 1$时，最大的组间度数为$d_{\mathrm{out}} = 4.3203$，因此$2 d_{\mathrm{out}} = 8.6406$是$\lVert E \rVert = 4.7626$的一个宽松上界。间隙从$1.7174$处的$t = 0$缩小到$1.5488$处的$t = 1$。该界使用整个空间中$E$最不利的方向，而只有它在$\hat U$上的作用才重要，正如@eq:ept-davis-kahan中的中间项所示。

该界并不精确，但显示了正确的变化趋势。角度随组间权重增大而增大，$L_0$的间隙决定其尺度。在$t = 1$时，角度仍然很小；当@alg:spc-njw将150个点中的一个放错位置时，这一个点与k-means错放的是同一个。

::: check chk:spc-perturbation
1. 为什么$L = L_0 + E$中的$E$是$W_1$的拉普拉斯矩阵？
2. $\lambda_{k + 1}(L_0)$衡量什么？为什么它必须足够大，该界才有用？
3. $t = 1$的界限超过1。它对此角意味着什么？
:::
