---
title: 三个拉普拉斯算子
---

A1 定义了无权图的拉普拉斯矩阵$D - A$（@def:graph-laplacian）。带有权重时，我们用$W$代替$A$。它的两种归一化形式分别给出@sec:spc-algorithm的方法和@sec:spc-cheeger的界。

::: definition def:spc-normalized-laplacian (归一化拉普拉斯矩阵)
设$W$为一个所有度数均为正的相似性图。其拉普拉斯矩阵为$L = D - W$。其**归一化拉普拉斯矩阵**及其**随机游走拉普拉斯矩阵**为
$$ L_{\mathrm{sym}} = D^{-1/2} L D^{-1/2} = I - D^{-1/2} W D^{-1/2}, \qquad L_{\mathrm{rw}} = D^{-1} L = I - D^{-1} W . $$
:::

::: lean def:spc-normalized-laplacian
:::

$L$ 和$L_{\mathrm{sym}}$ 是对称的。$L_{\mathrm{rw}}$ 一般不对称。矩阵$P = D^{-1} W$ 的元素非负，每行之和为 1，所以它的转置$P^{\mathsf T}$ 在@def:stochastic-matrix 的意义下是随机矩阵。它以概率$w_{ij} / d_i$ 把随机游走者从$i$ 移动到$j$；并且$L_{\mathrm{rw}} = I - P$。当所有度数都等于$d$时，例如在$d$-正则图上，$L_{\mathrm{sym}} = L_{\mathrm{rw}} = L / d$。

::: proposition prop:spc-quadratic-forms (二次型)
对于每一个$f \in \mathbb{R}^n$，
$$ f^{\mathsf T} L f = \frac12 \sum_{i, j = 1}^n w_{ij} (f_i - f_j)^2, \qquad f^{\mathsf T} L_{\mathrm{sym}} f = \frac12 \sum_{i, j = 1}^n w_{ij} \Big( \frac{f_i}{\sqrt{d_i}} - \frac{f_j}{\sqrt{d_j}} \Big)^2 . $$
:::

::: proof
写出$f^{\mathsf T} L f = \sum_i d_i f_i^2 - \sum_{i, j} w_{ij} f_i f_j$。由于$d_i = \sum_j w_{ij}$，且$W$ 是对称的，所以$\sum_i d_i f_i^2 = \sum_{i, j} w_{ij} f_i^2 = \sum_{i, j} w_{ij} f_j^2$。因此，
$$ f^{\mathsf T} L f = \frac12 \sum_{i, j} w_{ij} \big( f_i^2 - 2 f_i f_j + f_j^2 \big) = \frac12 \sum_{i, j} w_{ij} (f_i - f_j)^2 . $$
对于第二种形式，取$g = D^{-1/2} f$，有$f^{\mathsf T} L_{\mathrm{sym}} f = g^{\mathsf T} L g$；第一种形式适用于$g$。
:::

::: lean prop:spc-quadratic-forms
:::

每个点对在二重求和中出现两次，所以第一种形式也等于$\sum_{i < j} w_{ij} (f_i - f_j)^2$。对于无权图，它就是@prop:laplacian-form 中的形式。当$f$ 在每条权重大的边的两端取值接近时，这个值较小。

## 谱

::: theorem thm:spc-laplacians (三个拉普拉斯算子的性质)
设$W$为一个所有度均为正的相似性图。

1. $L$和$L_{\mathrm{sym}}$都是半正定的。
2. 对于$\lambda \in \mathbb{R}$ 和$u \ne 0$，以下条件等价：$L_{\mathrm{rw}} u = \lambda u$；$L_{\mathrm{sym}} (D^{1/2} u) = \lambda D^{1/2} u$；$L u = \lambda D u$。所以$L_{\mathrm{rw}}$ 和$L_{\mathrm{sym}}$ 具有相同的特征值，且这些特征值都是实数且非负。
3. $L \mathbf{1} = 0$，$L_{\mathrm{rw}} \mathbf{1} = 0$和$L_{\mathrm{sym}} D^{1/2} \mathbf{1} = 0$。
4. 设图的连通分量为$A_1, \dots, A_k$。则 0 是这三个矩阵的特征值，重数均为$k$。$L$ 和$L_{\mathrm{rw}}$ 的零空间分别由$\mathbf{1}_{A_1}, \dots, \mathbf{1}_{A_k}$ 张成，$L_{\mathrm{sym}}$ 的零空间由$D^{1/2} \mathbf{1}_{A_1}, \dots, D^{1/2} \mathbf{1}_{A_k}$ 张成。
:::

::: proof
第一部分由@prop:spc-quadratic-forms得出，因为两者都是非负项的和。

对于第 2 部分，将$L_{\mathrm{rw}} u = \lambda u$ 左乘可逆矩阵$D$，得到$L u = \lambda D u$。令$u = D^{-1/2} v$，再左乘$D^{-1/2}$，得到$D^{-1/2} L D^{-1/2} v = \lambda v$。每一步都可以反过来做。因此$L_{\mathrm{rw}} = D^{-1/2} L_{\mathrm{sym}} D^{1/2}$ 与$L_{\mathrm{sym}}$ 相似，它们有相同的特征值；由第 1 部分可知，这些特征值是实数且非负。

对于第 3 部分，$L \mathbf{1}$ 的第$i$ 行是$d_i - \sum_j w_{ij} = 0$。因此$L_{\mathrm{rw}} \mathbf{1} = D^{-1} L \mathbf{1} = 0$，再由第 2 部分取$u = \mathbf{1}$，就得到第三个结论。

对于第 4 部分，设$L f = 0$。则$0 = f^{\mathsf T} L f = \frac12 \sum_{i, j} w_{ij} (f_i - f_j)^2$，所以只要$w_{ij} > 0$，就有$f_i = f_j$。沿着路径走，值保持不变，所以$f$ 在每个连通分量上都是常数，因而$f$ 是$\mathbf{1}_{A_m}$ 的线性组合。反过来，每个$\mathbf{1}_{A_m}$ 在每条边上都满足$(f_i - f_j)^2 = 0$，而半正定矩阵在$f^{\mathsf T} L f = 0$ 时有$L f = 0$。$k$ 这些指示向量的支集互不相交，所以它们线性无关。由于$L$ 是对称的，0 的重数等于其零空间的维数$k$。由第 2 部分，同一个零空间经$D^{1/2}$ 对应到$L_{\mathrm{sym}}$，再对应到$L_{\mathrm{rw}}$。矩阵$L_{\mathrm{rw}}$ 与对称矩阵$L_{\mathrm{sym}}$ 相似，所以可对角化，0 的重数也是$k$。
:::

::: lean thm:spc-laplacians
:::

第四部分是带权重的@thm:laplacian-components。这是全章的核心事实：零空间在没有边连接它们时，知晓这些群体的存在。

我们把特征值从小到大编号：$0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$。符号$\lambda_j$ 始终指某个指定矩阵的特征值。由第 2 部分，$D^{1/2} \mathbf{1}$ 是$L_{\mathrm{sym}}$ 的属于特征值$\lambda_1 = 0$ 的特征向量。极小极大原理（@thm:man-courant-fischer）告诉我们，$\lambda_2(L_{\mathrm{sym}})$ 是$v^{\mathsf T} L_{\mathrm{sym}} v / v^{\mathsf T} v$ 在所有满足$v \ne 0$ 且与$D^{1/2} \mathbf{1}$ 正交的向量上的最小值。令$v = D^{1/2} g$。则
$$ \lambda_2(L_{\mathrm{sym}}) = \min \Big\{ R(g) : g \ne 0, \ g^{\mathsf T} D \mathbf{1} = 0 \Big\}, \qquad R(g) = \frac{g^{\mathsf T} L g}{g^{\mathsf T} D g} = \frac{\sum_{i < j} w_{ij} (g_i - g_j)^2}{\sum_i d_i g_i^2} . $$ {#eq:spc-lambda2}

约束$g^{\mathsf T} D \mathbf{1} = \sum_i d_i g_i = 0$说明，$g$ 在每个顶点按其度数计权时的均值为 0。最小值在$L_{\mathrm{rw}}$ 属于特征值$\lambda_2$ 的特征向量处取得。我们称$R(g)$ 为$g$ 关于该图的瑞利商。

::: proposition prop:spc-spectrum-range (谱的范围)
$L_{\mathrm{sym}}$ 和$L_{\mathrm{rw}}$ 的特征值都在$[0, 2]$ 内。$L$ 的特征值在$[0, 2 d_{\max}]$ 内，其中$d_{\max}$ 是最大度数。
:::

::: proof
对任意实数，都有$(a - b)^2 \le (a - b)^2 + (a + b)^2 = 2a^2 + 2b^2$。把这一不等式用于@prop:spc-quadratic-forms 中第一种形式的每一项：
$$ g^{\mathsf T} L g \le \frac12 \sum_{i, j} w_{ij} (2 g_i^2 + 2 g_j^2) = 2 \sum_i d_i g_i^2 = 2 g^{\mathsf T} D g . $$
所以对每个$g \ne 0$，都有$R(g) \le 2$。对称矩阵$L_{\mathrm{sym}}$ 的最大特征值等于$v^{\mathsf T} L_{\mathrm{sym}} v / v^{\mathsf T} v = R(D^{-1/2} v)$（@thm:rayleigh）的最大值，因此至多为 2。下界由@thm:spc-laplacians 的第 1 部分给出，而$L_{\mathrm{rw}}$ 有相同的特征值。对于$L$，有$g^{\mathsf T} L g \le 2 g^{\mathsf T} D g \le 2 d_{\max} g^{\mathsf T} g$。
:::

::: lean prop:spc-spectrum-range
:::

2 的界限在图的某个分量为二部图时恰好达到（@exr:spc-bipartite）。对于卡特俱乐部，矩阵 $L_{\mathrm{sym}}$ 的特征值从 $0$、$0.1323$ 和 $0.2870$ 开始，最大特征值为 $1.7146$。矩阵 $L$ 的最大特征值 $18.1367$ 远低于上界 $2 \cdot 17 = 34$。矩阵 $L$ 和 $L_{\mathrm{sym}}$ 的特征值不同，因为俱乐部中节点的度数范围从 1 到 17。

## 谱数出群体的个数

当没有边连接各组时，零特征值的个数就是组的个数。当有少量权重小的边连接各组时，@sec:spc-perturbation 表明特征值只会略有变动。因此，如果谱中有$k$ 个很小的特征值，随后出现一次跳跃，就说明可能有$k$ 个组。@fig:spc-spectrum 用分布在三组中的 150 个模拟点展示了这一点。

::: figure fig:spc-spectrum {fig=c5-spc-spectrum width=0.95}
这是$L_{\mathrm{sym}}$ 的高斯图在 150 个模拟点上的六个最小特征值。这 150 个点分别有 50 个围绕$(0, 0)$、$(4, 0)$ 和$(2, 3.4)$ 分布，标准差为 0.7（随机种子 20261902）。图中给出$\sigma$ 的四个取值。当$\sigma = 0.7$ 时，特征值依次为$0$、$0.0025$、$0.0099$，然后是$0.4600$。当$\sigma = 2$ 时，第三个特征值是$0.3972$，第四个是$0.9049$，所以跳跃变小了。
:::

$\sigma$ 较小时，组之间的边权重小，$\lambda_3$ 之后的间隙很明显。$\sigma$ 较大时，各组之间的连接变强，$\lambda_2$ 和$\lambda_3$ 都上升。取使$\lambda_{k + 1} - \lambda_k$ 最大的$k$，作为分组的个数，这就是特征间隙规则。它适用于距离较远、分离明显的组，如本例；但对数字数据会失效，因为其特征值一直上升，在 10 处没有明显的跳跃（@sec:spc-algorithm）。

::: check chk:spc-laplacians
1. 证明 $L_{\mathrm{rw}} = D^{-1/2} L_{\mathrm{sym}} D^{1/2}$。
2. 一个图有三个连通分量。$L_{\mathrm{sym}}$的零空间的维数是多少？@thm:spc-laplacians给出了它的什么基？
3. 为什么$\lambda_2(L_{\mathrm{sym}}) > 0$适用于连通图？
:::
