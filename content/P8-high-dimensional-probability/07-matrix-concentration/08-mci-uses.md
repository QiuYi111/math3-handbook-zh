---
title: 三种应用
---

在每种应用中，我们看到的矩阵都是独立矩阵之和，而它的期望正是我们想要的矩阵。

*一个随机图。*设图有$n$个顶点，各条边$\{i, j\}$相互独立，概率为$p_{ij}$；令$A$为邻接矩阵。在$G(n, p)$中，所有$p_{ij}$都等于$p$，期望度数为$d = (n - 1)p$。

::: proposition prop:mci-graph (邻接矩阵接近它的期望) {lean="none: rests on the matrix Bernstein inequality"}
设$d > 0$为最大的期望度，$d = \max_i \sum_j p_{ij}$，并设$0 < \delta \le 1$。则
$$ \mathbb{P}\big( \lVert A - \mathbb{E} A \rVert \ge \delta d \big) \le 2n \, e^{-3 \delta^2 d/8} . $$ {#eq:mci-graph}
所以如果$d \ge \frac{16}{3} \delta^{-2} \log n$，则$\lVert A - \mathbb{E} A \rVert < \delta d$以至少$1 - \frac2n$的概率成立。
:::

::: proof
对于$i < j$，设$B_{ij} = e_i e_j^{\mathsf T} + e_j e_i^{\mathsf T}$，并设$a_{ij}$为$A$的元素。矩阵$X_{ij} = (a_{ij} - p_{ij}) B_{ij}$相互独立，均值为$0$，其和为$A - \mathbb{E} A$，且$\lVert X_{ij} \rVert \le 1$。由于$B_{ij}^2 = e_i e_i^{\mathsf T} + e_j e_j^{\mathsf T}$，矩阵$\sum_{i<j} \mathbb{E} X_{ij}^2$是对角矩阵，其元素为$\sum_j p_{ij} (1 - p_{ij}) \le d$。因此$\sigma^2 \le d$。对于$\sigma = 0$，我们有$A = \mathbb{E} A$几乎必然成立。否则，@thm:mci-bernstein（其中$t = \delta d$）的指数为$-\frac{\delta^2 d}{2(1 + \delta/3)} \le -\frac38 \delta^2 d$。
:::

需要给出$d$的一个下界。由@prop:sgv-degrees可知，对固定的$d$和每个整数$k \ge 0$，图$G(n, p)$中某个顶点$i$的度为$k$的概率趋近于$1$。因此$\lVert A \rVert \ge \lvert A e_i \rvert = \sqrt k$，尽管$\lVert \mathbb{E} A \rVert = d$。所以$\lVert A - \mathbb{E} A \rVert \ge \sqrt k - d$，当$k$足够大时，它大于$\delta d$。在@fig:mci-graph的模拟中，这个界介于平均值的$2$倍到$2.4$倍之间。

::: figure fig:mci-graph {fig=p8-mci-graph width=0.85}
$\lVert A - \mathbb{E} A \rVert / d$对预期度$d$的图：横轴为对数坐标，点为$20$个随机图$G(400, p)$（每个图各一个）的平均值。实线为$2/\sqrt d$。虚线为@eq:mci-expectation，其中$\sigma^2 = d$、$M = 1$，再除以$d$；顶部被截断。
:::

一个抽样的产品。设$B$为一个$m \times K$矩阵，其列向量为$b_k$，$C$为一个$K \times n$矩阵，其行向量为$c_k^{\mathsf T}$，两者均非$0$。则有$BC = \sum_k b_k c_k^{\mathsf T}$。对于较大的$K$，我们从$K$项中随机抽取样本，其中长向量具有更大的概率。
$$ p_k = \frac12 \Big( \frac{\lvert b_k \rvert^2}{\lVert B \rVert_F^2} + \frac{\lvert c_k \rvert^2}{\lVert C \rVert_F^2} \Big) . $$ {#eq:mci-sampling}

::: proposition prop:mci-product (一个从样本得到的乘积) {lean="none: rests on the matrix Bernstein inequality"}
设$J_1, \ldots, J_N$相互独立，且$\mathbb{P}(J_i = k) = p_k$，并设$P = \frac1N \sum_{i \le N} b_{J_i} c_{J_i}^{\mathsf T} / p_{J_i}$。设$r$为$r(BB^{\mathsf T})$与$r(CC^{\mathsf T})$中的较大者，且$L = \log(m + n)$。则$\mathbb{E} P = BC$，且
$$ \mathbb{E} \lVert P - BC \rVert \le \Big( \sqrt{\frac{4rL}{N}} + \frac{2rL}{3N} \Big) \lVert B \rVert \lVert C \rVert . $$ {#eq:mci-product}
:::

::: proof
设 $Z = b_J c_J^{\mathsf T}/p_J$。$Z$的平均值为 $\sum_{p_k > 0} b_k c_k^{\mathsf T} = BC$。由两平均数不等式 $p_k \ge \lvert b_k \rvert \lvert c_k \rvert / (\lVert B \rVert_F \lVert C \rVert_F)$，得 $\lVert Z \rVert \le \lVert B \rVert_F \lVert C \rVert_F \le r \lVert B \rVert \lVert C \rVert$。接下来，$p_k \ge \lvert c_k \rvert^2/(2 \lVert C \rVert_F^2)$给出
$$ \mathbb{E} ZZ^{\mathsf T} = \sum_{p_k > 0} \frac{\lvert c_k \rvert^2}{p_k} b_k b_k^{\mathsf T} \preceq 2 \lVert C \rVert_F^2 \, BB^{\mathsf T} , $$
其范数至多为$2r \lVert B \rVert^2 \lVert C \rVert^2$，且$\mathbb{E} Z^{\mathsf T} Z$有相同的上界。矩阵$X_i = \frac1N (Z_i - BC)$满足$\lVert X_i \rVert \le \frac{2r}{N} \lVert B \rVert \lVert C \rVert$，以及$\mathbb{E} X_i X_i^{\mathsf T} \preceq \frac{1}{N^2} \mathbb{E} ZZ^{\mathsf T}$。因此，$\sigma^2 \le \frac{2r}{N} \lVert B \rVert^2 \lVert C \rVert^2$在@cor:mci-rectangular中成立。
:::

因此，如果$N$至少是$r \log(m + n)/\eta^2$的常数倍，那么对于$0 < \eta \le 1$，平均误差至多为$\eta \lVert B \rVert \lVert C \rVert$。数字$K$不会出现。

::: example ex:mci-columns ($1{,}000$列的样本)
设$B$有$100$行，取$C = B^{\mathsf T}$，并设$BB^{\mathsf T}$的有效秩为$5$。对于$N = 1{,}000$和$L = \log 200$，该界为$0.3255 + 0.0177 = 0.3432$乘以$\lVert B \rVert^2$。
:::

@fig:mci-product显示了这类样本的误差随$N$增大的变化。

::: figure fig:mci-product {fig=p8-mci-product width=0.85}
误差$\lVert P - BB^{\mathsf T} \rVert / \lVert B \rVert^2$对$N$的图，两轴均为对数坐标，针对一个$100 \times 2{,}000$矩阵$B$，其有效秩为$5$。点表示$20$个样本的平均值。虚线为界@eq:mci-product。
:::

这些平均值比这个界小，差一个介于$3.8$和$4.4$之间的倍数。

一个带有缺失项的表格。设$A$为一个$m \times n$矩阵，秩为$r \ge 1$，其元素为$\lvert a_{ij} \rvert \le a$。其中$r$是秩，而非有效秩。我们看到每个元素的概率为$q$，且彼此独立。设$Y$在可见位置上的元素为$a_{ij}/q$，在其他位置上的元素为$0$。则$\mathbb{E} Y = A$成立。设$\hat A$为矩阵$Y$的奇异值分解中前$r$项的和。

::: proposition prop:mci-completion (由部分条目构成的低秩矩阵) {lean="none: rests on the matrix Bernstein inequality"}
设$0 < q \le 1$，$L = \log(m + n)$，且$n \ge m$。则
$$ \mathbb{E} \lVert \hat A - A \rVert_F \le 2 \sqrt{2r} \, a \Big( \sqrt{\frac{2nL}{q}} + \frac{L}{3q} \Big) . $$ {#eq:mci-completion}
:::

::: proof
矩阵$X_{ij} = (y_{ij} - a_{ij}) e_i e_j^{\mathsf T}$相互独立，均值为$0$，其和为$Y - A$。它们的范数至多为$a/q$。$(y_{ij} - a_{ij})^2$的均值为$a_{ij}^2 (\frac1q - 1) \le a^2/q$，因此$\sum X_{ij} X_{ij}^{\mathsf T}$和$\sum X_{ij}^{\mathsf T} X_{ij}$的均值是对角矩阵，其元素至多为$na^2/q$。由@cor:mci-rectangular可知，$\mathbb{E} \lVert Y - A \rVert$不超过@eq:mci-completion中的数$a(\cdots)$。由@thm:eckart-young可知，$\hat A$是离$Y$最近的秩至多为$r$的矩阵，因此$\lVert \hat A - A \rVert \le \lVert \hat A - Y \rVert + \lVert Y - A \rVert \le 2 \lVert Y - A \rVert$。矩阵$Y$只有有限个取值，所以不论怎样选择分解，$\hat A$都是随机的。矩阵$\hat A - A$的秩至多为$2r$，因此其弗罗贝尼乌斯范数至多为其范数的$\sqrt{2r}$倍。
:::

对于$m = n$，除以$n$。对于$nq \ge L$，各元素误差的均方根的平均值至多为$Ca \sqrt{rL/(nq)}$。当看到元素的平均数目$qn^2$远大于$rn \log n$时，这个值相对于$a$来说很小。秩为$r$的矩阵大约有$2rn$个自由参数。该命题不能精确地找出$A$。只凭少量元素，任何方法都不能找出$A = e_1 e_1^{\mathsf T}$，而精确结果的假设排除了这样的矩阵[@candes2009]。

::: check chk:mci-uses
1. 对于$G(n, \frac12)$，@thm:mci-bernstein中的$M$和$\sigma^2$是多少，$\lVert \mathbb{E} A \rVert$又是多少？
2. 为什么界@eq:mci-product中不含$K$并不是缺陷？
3. 对于$q = 1$，$Y$和$\hat A$是什么？与界作比较。
:::
