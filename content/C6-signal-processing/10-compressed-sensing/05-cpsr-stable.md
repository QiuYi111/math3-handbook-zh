---
title: 噪声与不精确的稀疏性
---

实际数据存在误差，真实信号也仅近似稀疏。图片的小波系数大多较小，但很少有它们恰好等于$0$。假设的微小改变是否会仅仅略微影响答案？

设 $y = Ax + e$，误差 $e$ 的大小为 $\lVert e \rVert \le \varepsilon$，其中已知 $\varepsilon$ 但未知 $e$。此时方程 $Az = y$ 过于严格，我们允许所有能解释数据且误差不超过 $\varepsilon$ 的 $z$：
$$ \text{minimize } \lVert z \rVert_1 \quad \text{subject to} \quad \lVert Az - y \rVert \le \varepsilon . $$ {#eq:cpsr-noisy}
当$\varepsilon = 0$时，这就是基追踪。数$\sigma_k(x)_1$来自@sec:sprs-opening，它衡量$x$离一个$k$-稀疏向量有多远：它除最大的$k$项外，其余各项大小之和。

::: theorem thm:cpsr-stable-recovery (稳定恢复) {lean="none: the stable recovery bound needs the robust null space property with the constants C_0 and C_1 and a block decomposition of the error, which has no short proof from Mathlib"}
设$2k \le N$和$\delta = \delta_{2k} < \sqrt2 - 1$。设$x \in \mathbb{K}^N$为任一向量，设$\lVert Ax - y \rVert \le \varepsilon$，且设$z$是@eq:cpsr-noisy的一个解。则
$$ \lVert z - x \rVert \le C_0 \frac{\sigma_k(x)_1}{\sqrt k} + C_1 \varepsilon , $$ {#eq:cpsr-stable}
其中，记$\rho = \frac{\sqrt2 \, \delta}{1 - \delta} < 1$，则
$$ C_0 = \frac{2(1 + \rho)}{1 - \rho} , \qquad C_1 = \frac{4 \sqrt{1 + \delta}}{(1 - \delta)(1 - \rho)} . $$ {#eq:cpsr-constants}
:::

::: proof
我们遵循 Candès [@candes2008] 的方法。设 $h = z - x$。设 $S_0$ 包含 $k$ 个 $x$ 中最大的元素，将 $h$ 的其余部分划分为若干块：$S_1$ 包含 $k$ 个 $h$ 中除 $S_0$ 外最大的元素，$S_2$ 包含接下来的 $k$ 个，依此类推。设 $T = S_0 \cup S_1$，并记作 $a = \frac{1}{\sqrt k} \lVert h_{S_0^c} \rVert_1$ 和 $b = \frac{1}{\sqrt k} \sigma_k(x)_1$。

*第1步：分块。* 如@eq:cpsr-blocks所示，现在从$S_1$开始，得到$\sum_{j \ge 2} \lVert h_{S_j} \rVert \le a$。

*第二步：1-范数。* 公式$x$和公式$z$都满足约束条件，因此得到$\lVert x \rVert_1 \ge \lVert x + h \rVert_1$。我们将右边拆开：
$$ \lVert x \rVert_1 \ge \lVert x_{S_0} \rVert_1 - \lVert h_{S_0} \rVert_1 + \lVert h_{S_0^c} \rVert_1 - \lVert x_{S_0^c} \rVert_1 . $$
由于$\lVert x_{S_0^c} \rVert_1 = \sigma_k(x)_1$，这就意味着$\lVert h_{S_0^c} \rVert_1 \le \lVert h_{S_0} \rVert_1 + 2 \sigma_k(x)_1$。由$\lVert h_{S_0} \rVert_1 \le \sqrt k \, \lVert h_{S_0} \rVert$可得
$$ a \le \lVert h_{S_0} \rVert + 2b \le \lVert h_T \rVert + 2b . $$ {#eq:cpsr-cone}

*第3步：数据。* 我们有$\lVert Ah \rVert \le \lVert Az - y \rVert + \lVert y - Ax \rVert \le 2\varepsilon$。由于$h_T$是$2k$-稀疏的，
$$ (1 - \delta) \lVert h_T \rVert^2 \le \lVert A h_T \rVert^2 = \langle A h_T, Ah \rangle - \sum_{j \ge 2} \langle A h_T, A h_{S_j} \rangle . $$
第一项至多为$\sqrt{1 + \delta} \, \lVert h_T \rVert \cdot 2\varepsilon$。在其余各项中，利用$h_T = h_{S_0} + h_{S_1}$和@lem:cpsr-disjoint把每个乘积都界定为不超过$\delta (\lVert h_{S_0} \rVert + \lVert h_{S_1} \rVert) \lVert h_{S_j} \rVert \le \sqrt2 \, \delta \lVert h_T \rVert \lVert h_{S_j} \rVert$。若$h_T = 0$，则下一个界显然成立。否则，除以$(1 - \delta) \lVert h_T \rVert$，并用第1步：
$$ \lVert h_T \rVert \le \alpha \varepsilon + \rho a , \qquad \alpha = \frac{2 \sqrt{1 + \delta}}{1 - \delta} . $$

*第4步：收尾。* 我们把@eq:cpsr-cone代入上一个界，并解出$\lVert h_T \rVert$。这是可行的，因为$\rho < 1$，由此得到$\lVert h_T \rVert \le \frac{\alpha\varepsilon + 2\rho b}{1 - \rho}$。最后
$$ \lVert h \rVert \le \lVert h_T \rVert + \sum_{j \ge 2} \lVert h_{S_j} \rVert \le \lVert h_T \rVert + a \le 2 \lVert h_T \rVert + 2b \le \frac{2\alpha}{1 - \rho} \varepsilon + \frac{2(1 + \rho)}{1 - \rho} b . $$
:::

如果$x$是$k$-稀疏的且$\varepsilon = 0$，则@eq:cpsr-stable的右边为$0$。因此该定理包含了精确恢复，并且在较弱条件$\delta_{2k} < 0.4142$（@exr:cpsr-stable-exact）下也成立。

::: example ex:cpsr-constants ($\delta = 0.2$的常数)
设 $\delta_{2k} = 0.2$。则 $\rho = \frac{0.2 \sqrt2}{0.8} = 0.35355$，且
$$ C_0 = \frac{2 \cdot 1.35355}{0.64645} = 4.1877 , \qquad C_1 = \frac{4 \sqrt{1.2}}{0.8 \cdot 0.64645} = 8.4728 . $$
大小为$0.001$的数据误差使一个$k$-稀疏向量的重构偏差至多为$0.0085$。若已知支撑集，用这些列做最小二乘法，误差至多为$\frac{\varepsilon}{\sqrt{1 - \delta}} = 1.118 \, \varepsilon$。所以未知支撑集的代价只是一个常数因子。@fig:cpsr-constants显示了这些常数如何随$\delta_{2k}$增大。
:::

::: figure fig:cpsr-constants {fig=c6-cpsr-constants width=0.7}
@thm:cpsr-stable-recovery中的常数$C_0$（实线）和$C_1$（虚线）。当$\delta_{2k}$趋近$\sqrt2 - 1$时，两者都趋于$\infty$；在$\delta_{2k} = 0$处，它们分别为$2$和$4$。
:::

第一项是什么意思？设$x$中各项的大小按降序排列为$1, \frac14, \frac19, \dots$。则$\sigma_k(x)_1 \le \sum_{j > k} \frac{1}{j^2} \le \frac1k$，而定理把$\varepsilon = 0$的误差界定为$C_0 k^{-3/2}$。用$k$项的最佳逼近必须知道$x$，它的误差也是$k^{-3/2}$阶。因此基追踪几乎和直接看到信号的人一样好。

::: example ex:cpsr-noise (带有噪声的运行向量)
我们取前面用过的向量$x$和@ex:cpsr-vector中的矩阵，给$64$个数据各加一个均值为零、标准差为$0.05$的正态误差。误差向量的范数为$\varepsilon = 0.368$。@eq:cpsr-noisy的解$z$有$33$个非零项，误差为$\lVert z - x \rVert = 0.771$，即$2.1 \, \varepsilon$。如同@sec:cpsr-isometry中的随机搜索，该矩阵得到$\delta_{16} \ge \delta_8 \ge 1.1$。因此定理的假设不成立，这里给不出数值。

$z$在$8$个正确位置上的项大小至少为$1.00$，而错误位置上最大的项大小为$0.12$。所以$z$的图显示了支撑集。若现在只用这$8$列解最小二乘问题，误差降至$0.171$。第一个解的大项偏小，因为1-范数要为此付出代价。第二步纠正了这一点。
:::

## 最佳条件

这个数$\sqrt2 - 1$属于证明，而不属于问题。蔡和张证明了$\delta_{2k} < \frac{1}{\sqrt2} \approx 0.707$足以实现稳定恢复，并且不存在更大的常数对所有$k$都成立[@caizhang2014]。@exr:cpsr-sharp涉及第二部分。

## 套索

人们常用套索（@def:prox-lasso）代替@eq:cpsr-noisy求解，其中$\frac12 \lVert Az - y \rVert^2 + \lambda \lVert z \rVert_1$。这两个问题密切相关。若$z$对某个$\lambda > 0$解了套索，则$z$也解@eq:cpsr-noisy，其中$\varepsilon = \lVert Az - y \rVert$。因为若$\lVert Aw - y \rVert \le \varepsilon$，则$\lambda \lVert w \rVert_1 \ge \lambda \lVert z \rVert_1$，这是因为$z$的和最小。所以只要这个$\varepsilon$不小于误差$e$的大小，定理就适用于$z$。

::: check chk:cpsr-stable
1. 哪一步证明使用了$z$是@eq:cpsr-noisy的解，哪些步骤对每一个$z$都成立？
2. 如果我们把$\varepsilon$取得大十倍，界会怎样变化？如果它取得太小，会出什么问题？
3. 设$x$有$100$项大小为$1$，其余为$0$，并设$k = 25$。当$C_0 = 4.1877$时，@eq:cpsr-stable的第一项多大？
:::
