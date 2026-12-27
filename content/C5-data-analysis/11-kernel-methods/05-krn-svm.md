---
title: 支持向量机
---

C4章针对点$x_i \in \mathbb{R}^p$（其中$a_i$）和标签$y_i \in \{-1, +1\}$推导了支持向量机。它的软间隔形式@eq:ldual-soft-margin在$y_i (\langle w, x_i \rangle + \beta) \ge 1 - \xi_i$和$\xi \ge 0$的约束下最小化$\frac12 \lVert w \rVert^2 + C \sum_i \xi_i$。它的对偶问题是@eq:ldual-svm-dual，带有盒约束$0 \le \lambda_i \le C$（@prop:ldual-svm-dual），而@alg:ldual-svm-coordinate每次求解对偶问题的两个乘子。本节把这种方法推广到再生核希尔伯特空间，并证明核只通过对偶问题的格拉姆矩阵进入。

## 铰链损失

分类器$g = f + \beta$根据$g(x)$的符号预测$x$的标签。在带标签的点$(x, y)$上，它的*间隔*是$m = y \, g(x)$：符号正确时为正；点离正确一侧越远，间隔越大。

::: definition def:krn-hinge (铰链损失)
对间隔$m \in \mathbb{R}$，**铰链损失**为$\max(0, 1 - m)$。
:::

::: lean def:krn-hinge
:::

铰链损失位于0-1损失之上。0-1损失在$m \le 0$时为1，在$m > 0$时为0，因此所有铰链损失之和是训练错误数的上界。@fig:krn-hinge把它与另外两种替代0-1损失的凸损失进行比较。

::: figure fig:krn-hinge {fig=c5-krn-hinge width=0.95}
四类损失函数相对于边际 $m$：0-1 损失、铰链损失 $\max(0, 1 - m)$、逻辑损失 $\log_2(1 + e^{-m})$（在 $m = 0$ 处为 1），以及平方损失 $(1 - m)^2$，其在 $m > 1$ 后再次增长。后三种损失函数均位于 0-1 损失之上。
:::

软间隔其实就是铰链损失。固定$w$和$\beta$后，目标函数随$\xi_i$增大而增大，因此最优的$\xi_i$是其两个下界$1 - y_i (\langle w, x_i \rangle + \beta)$和0中较大的那个，也就是$x_i$的间隔的铰链损失。消去$\xi$后，问题@eq:ldual-soft-margin变成对$\frac12 \lVert w \rVert^2 + C \sum_i \max(0, 1 - y_i (\langle w, x_i \rangle + \beta))$的无约束最小化。

## 核形式

在线性核的再生核希尔伯特空间中，$\langle w, \cdot \rangle$的范数是$\lVert w \rVert$（@sec:krn-rkhs），这给出了通用形式。

::: definition def:krn-soft-svm (软间隔支持向量机)
设$k$是定义在$\mathcal{X}$上的正定核，其再生核希尔伯特空间为$\mathcal{H}$。设$(x_i, y_i)$（$i = 1, \dots, n$）是带标签的点，其中$y_i \in \{-1, +1\}$，再设$C > 0$。**软间隔支持向量机**最小化
$$ \frac12 \lVert f \rVert_{\mathcal{H}}^2 + C \sum_{i = 1}^n \max\big(0, \, 1 - y_i (f(x_i) + \beta)\big) $$ {#eq:krn-soft-svm}
其中$f \in \mathcal{H}$、$\beta \in \mathbb{R}$。它用$f(x) + \beta$的符号对$x$进行分类。
:::

::: lean def:krn-soft-svm
:::

::: theorem thm:krn-svm-dual (核对偶) {lean="none: this library has weak duality and the uniqueness of the minimizer, but not strong duality"}
在@def:krn-soft-svm中，设两个标签都出现，并设$K$为这些点的格拉姆矩阵。

1. 问题@eq:krn-soft-svm有最小值点$(f^*, \beta^*)$，且$f^*$是唯一的。
2. 对偶问题
$$ \text{maximize } \sum_i \lambda_i - \frac12 \sum_{i, l} \lambda_i \lambda_l \, y_i y_l \, K_{il} \quad \text{subject to} \quad 0 \le \lambda_i \le C , \quad \sum_i \lambda_i y_i = 0 $$ {#eq:krn-svm-dual}
存在最大值点，其值等于@eq:krn-soft-svm的最小值，并且对每个最大值点$\lambda^*$
$$ f^*(x) + \beta^* = \sum_{i = 1}^n \lambda^*_i y_i \, k(x, x_i) + \beta^* . $$
:::

::: proof
*格拉姆矩阵相同的点。* 由谱定理，$K = \sum_j \mu_j u_j u_j^{\mathsf T}$，其中$\mu_j \ge 0$。设$a_i \in \mathbb{R}^n$的各元素为$\sqrt{\mu_j} \, u_{ji}$，则$\langle a_i, a_l \rangle = K_{il}$。

*化为C4。* 目标函数形如@eq:krn-penalized（带一个偏移项，且$\Omega(t) = t^2 / 2$），因此由@thm:krn-representer，可取$f = \sum_l c_l k(\cdot, x_l)$。令$w = \sum_l c_l a_l$。由@eq:krn-finite，有$f(x_i) = (K c)_i = \langle w, a_i \rangle$和$\lVert f \rVert_{\mathcal{H}}^2 = c^{\mathsf T} K c = \lVert w \rVert^2$。因此在这些$f$上，该目标函数等于带标签点$a_i$的软间隔问题的目标函数：消去$\xi$，并取$w$在$a_i$张成的空间内。张成空间外的向量$w$可写成它在张成空间上的投影与一个垂直于所有$a_i$的部分之和。后者不改变$\langle w, a_i \rangle$，只会增大$\lVert w \rVert^2$。所以两个问题最小值相同，位于$\mathbb{R}^n$中的极小点$w^*$必在张成空间内，并给出极小点$f^*$。

*存在性。* 点$w = 0$、$\beta = 0$、$\xi_i = 2$是可行点，目标值为$2 C n$。在目标值不超过$2 C n$的可行点中，有$\lVert w \rVert^2 \le 4 C n$和$0 \le \xi_i \le 2 n$。由$y_i = 1$得$\beta \ge 1 - \xi_i - \langle w, a_i \rangle$；由$y_l = -1$得$\beta \le \xi_l - 1 - \langle w, a_l \rangle$。所以这个集合是有界闭集，连续的目标函数在它上面取得最小值。目标函数关于$w$是严格凸的，所以$w^*$唯一。在由$k(\cdot, x_i)$张成的$S$中的极小点里，$f^*$也唯一。由于$\Omega(t) = t^2 / 2$在$t \ge 0$上严格递增，@thm:krn-representer的第2部分把每个极小点都放进$S$，所以$f^*$唯一。

*对偶性。* 同一点给出严格不等式$y_i (\langle w, a_i \rangle + \beta) = 0 > 1 - \xi_i = -1$和$\xi_i > 0$，因此它满足斯拉特条件。由@thm:ldual-strong-duality，对偶问题有最大值点，且最大值相同。软间隔问题的对偶问题是带盒约束的@eq:ldual-svm-dual，而$\lVert \sum_i \lambda_i y_i a_i \rVert^2 = \sum_{i, l} \lambda_i \lambda_l y_i y_l K_{il}$把它变成@eq:krn-svm-dual。若$\lambda^*$是最大值点，则极小点$(w^*, \beta^*, \xi^*)$在参数取$\lambda^*$时最小化拉格朗日函数（@thm:kkt-convex-slater）。拉格朗日函数是$\frac12 \lVert w \rVert^2 - \sum_i \lambda^*_i y_i \langle w, a_i \rangle$加上与$w$无关的项，因此$w^* = \sum_i \lambda^*_i y_i a_i$。于是$f^*(x) = \sum_i \lambda^*_i y_i k(x, x_i)$，这正是结论。
:::

决策函数需要$k(x, x_i)$来计算带$\lambda^*_i > 0$的点，也就是支持向量。C4的互补松弛条件能告诉我们它们是哪些点。

::: proposition prop:krn-support-vectors (支持向量与KKT条件)
设$(f^*, \beta^*)$和$\lambda^*$如@thm:krn-svm-dual所述，且设$m_i = y_i (f^*(x_i) + \beta^*)$。则
$$ \lambda^*_i = 0 \Rightarrow m_i \ge 1 , \qquad 0 < \lambda^*_i < C \Rightarrow m_i = 1 , \qquad \lambda^*_i = C \Rightarrow m_i \le 1 . $$
所以，满足$m_i > 1$的点有$\lambda^*_i = 0$；满足$m_i < 1$的点有$\lambda^*_i = C$；对每个满足$0 < \lambda^*_i < C$的$i$，都有$\beta^* = y_i - f^*(x_i)$。
:::

::: proof
设$\eta_i \ge 0$是$\xi_i \ge 0$的乘子。和C4一样，关于$\xi_i$的平稳条件给出$\lambda^*_i + \eta^*_i = C$，而@thm:kkt-convex-slater的互补松弛条件给出$\lambda^*_i (1 - \xi^*_i - m_i) = 0$和$\eta^*_i \xi^*_i = 0$。若$\lambda^*_i < C$，则$\eta^*_i > 0$，于是$\xi^*_i = 0$，再由可行性得$m_i \ge 1$。若$\lambda^*_i > 0$，则$m_i = 1 - \xi^*_i \le 1$。当$0 < \lambda^*_i < C$时这两条都成立，所以$m_i = 1$，再由$y_i^2 = 1$得$f^*(x_i) + \beta^* = y_i$。
:::

::: lean prop:krn-support-vectors
:::

## 序列最小优化

写出$G_i = 1 - y_i \sum_l \lambda_l y_l K_{il}$中$\lambda_i$的对偶目标的偏导数。然后$f(x_i) = y_i (1 - G_i)$，而$m_i \ge 1$表示为$y_i \beta \ge G_i$。按$y_i$的符号对@prop:krn-support-vectors的条件进行排序。它们在某些$\beta$上成立，当且仅当$\beta \ge y_i G_i$对$i$成立。
$$ I_{\mathrm{up}} = \{i : y_i = 1, \lambda_i < C\} \cup \{i : y_i = -1, \lambda_i > 0\} , $$
将$\beta \le y_i G_i$代入$i$于$I_{\mathrm{low}}$中，得到与$C$和$0$互换的相同集合。这些是$\lambda_i$在小$t > 0$情况下可沿$+y_i t$或$-y_i t$移动的索引。因此，一个可行的$\lambda$恰好满足KKT条件当且仅当$\max_{I_{\mathrm{up}}} y_i G_i \le \min_{I_{\mathrm{low}}} y_i G_i$。

普拉特的方法每次改变两个乘子 [@platt1998]。让$\lambda_r$移动$y_r t$，$\lambda_s$移动$-y_s t$，这就保持$\sum_i \lambda_i y_i$不变。对偶目标沿这条直线变化，在$t = 0$处的斜率为$y_r G_r - y_s G_s$，二阶导数为$-(K_{rr} + K_{ss} - 2 K_{rs})$。C4依次遍历每一对；这里我们选违反条件最严重的一对：令$r$为$I_{\mathrm{up}}$中$y_i G_i$最大的指标，$s$为$I_{\mathrm{low}}$中最小的指标。

::: algorithm alg:krn-svm-smo (核对偶的SMO算法)
输入：格拉姆矩阵$K$，标签$y$，界$C$，容差$\tau > 0$。
1. $\lambda \leftarrow 0$, $G \leftarrow \mathbf{1}$
2. 重复：
3. $\quad r \leftarrow \arg\max_{i \in I_{\mathrm{up}}} y_i G_i$, $\; s \leftarrow \arg\min_{i \in I_{\mathrm{low}}} y_i G_i$, $\; \delta \leftarrow y_r G_r - y_s G_s$
4. $\quad$若 $\delta \le \tau$：停止
5. $\quad t \leftarrow \delta / (K_{rr} + K_{ss} - 2 K_{rs})$，分母为0时取$+\infty$；将步长截到一个值，使$\lambda_r + y_r t$和$\lambda_s - y_s t$都落在$[0, C]$中
6. $\quad \lambda_r \leftarrow \lambda_r + y_r t$，$\; \lambda_s \leftarrow \lambda_s - y_s t$，并对所有$i$更新$\; G_i \leftarrow G_i - t \, y_i (K_{ir} - K_{is})$
7. $\beta \leftarrow$在$i$上关于$y_i G_i$的均值（条件为$0 < \lambda_i < C$）；若没有可行值，则取两个端点的中点
:::

`kernel`包中的`SMO`函数就是按这个算法实现的。它的第6步是：

```go file=examples/C5/kernel/smo.go region=krn-svm-smo
lam[r] += y[r] * t
lam[s] -= y[s] * t
for i := 0; i < n; i++ {
    G[i] -= t * y[i] * (K[i][r] - K[i][s])
}
```

每步耗费$O(n)$次运算，并使对偶目标增大。程序始终不构造$w$，而是保留$G$代替它。

## 三个例子

@fig:krn-svm 使用线性核方法，$C = 1$ 在两个重叠云中的40个模拟点上运行，找到 $w = (1.1726, 0.8966)$、$\beta = -2.9080$ 和8个支持向量。其中3个具有 $0 < \lambda_i < C$，位于带状区域的边缘；在5个具有 $\lambda_i = C$ 的点中，4个位于带状区域内部，1个位于错误一侧。

::: figure fig:krn-svm {fig=c5-krn-svm width=0.95}
使用线性核与$C = 1$的软间隔支持向量机在40个模拟点上的结果：20个标记为$-1$的点在$(0, 0)$附近（空心），20个标记为$+1$的点在$(2.5, 2.5)$附近（实心）。实线为$\langle w, x \rangle + \beta = 0$，虚线为等值线$\pm 1$，形成一个宽度为$2 / \lVert w \rVert = 1.355$的带状区域。8个支持向量被圈出。有一个未圈出的实心点稍微位于带状区域之外，间隔为1.216。
:::

@fig:krn-svm-rings使用宽度为1的高斯核与$C = 10$重新回到环形数据。当$\delta \le 10^{-9}$时SMO停止；从$K$重新检查时，KKT条件满足到$10^{-6}$。共有23个支持向量，其中没有满足$\lambda_i = C$的，因此该分类器能分开训练环。它在300个测试点上没有错误，而线性核在@sec:krn-opening中有104个错误。

::: figure fig:krn-svm-rings {fig=c5-krn-svm-rings width=0.95}
宽度为1且$C = 10$的高斯核支持向量机在模拟环上的结果。实线曲线是边界$f(x) + \beta = 0$，离中心的距离为1.75到2。虚线是等值线$\pm 1$：等值线$+1$沿内环的外边缘，等值线$-1$紧贴外环内侧，并在外环之外再次出现成弧。23个支持向量被圈出。
:::

第五章的肿瘤是569个乳腺肿瘤，其中212个恶性，357个良性，数据来自影像测量[@street1993]。如同第五章，我们使用名称以`_mean`结尾的10项测量指标，并把恶性肿瘤标记为$+1$。随机划分（种子20261111）把400个肿瘤放入训练集，169个放入测试集，其中59个为恶性。每项测量值用训练集的均值和标准差标准化（@def:dmx-standardized）。

@fig:krn-tumours展示了宽度和惩罚项的25组组合的测试误差。最佳组合是$\sigma = 2$和$C = 1$，它产生5个错误：3个恶性肿瘤被判为良性，2个良性肿瘤被判为恶性。它有118个支持向量，其中69个满足$C$。使用$C = 1$的线性核产生11个错误。直接从测试集读出的组合偏乐观；@exr:krn-tumour-cv用交叉验证选择组合。

::: figure fig:krn-tumours {fig=c5-krn-tumours width=0.95}
高斯核支持向量机在169个测试肿瘤上的测试误差，宽度$\sigma = 0.5, 1, 2, 4, 8$为行，惩罚项$C = 0.1, 1, 10, 100, 1000$为列。颜色越深的格子错误越少。最少为5个错误，在$\sigma = 2$和$C = 1$处。位于$\sigma = 0.5$和$C = 0.1$的格子把59个恶性肿瘤全都判为良性。
:::

::: check chk:krn-svm
1. 求边距 $-1$、$0.5$ 和 $2$ 的铰链损失。
2. 在@fig:krn-svm中，哪些点若稍微移动会改变解？
3. 为什么@alg:krn-svm-smo在每一步都保持方程$\sum_i \lambda_i y_i = 0$成立？
:::
