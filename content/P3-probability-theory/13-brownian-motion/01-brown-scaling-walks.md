---
title: 从远处看随机游走
---

设 $\xi_1, \xi_2, \ldots$ 相互独立，且 $\mathbb{P}(\xi_k = 1) = \mathbb{P}(\xi_k = -1) = \frac12$，设 $S_0 = 0$ 和 $S_k = \xi_1 + \cdots + \xi_k$。对于 $n \ge 1$，缩放后的随机游走是
$$ W_n(t) = \frac{S_{\lfloor nt \rfloor}}{\sqrt{n}} \qquad (t \ge 0) . $$ {#eq:brown-rescaled}
时间快了 $n$ 倍，空间缩小了 $\sqrt{n}$ 倍。只有因子 $\sqrt{n}$ 使方差 $\operatorname{Var} W_n(1) = 1$ 保持不变。因子 $n^{-a}$ 且 $a > \frac12$ 时，将 $W_n(1)$ 变为 $0$；而因子 $a < \frac12$ 使其方差无界增长。

Go 函数 `RescaledWalk` 从种子 $1$ 出发，运行 $100\,000$ 条 $n = 100$ 的游走。 $W_n(0.3)$ 与 $W_n(0.7)$ 的样本方差分别为 $0.3004$ 和 $0.6998$，其样本协方差为 $0.3016$。确切地说，对于 $j \le k$，
$$ \operatorname{Cov}(S_j, S_k) = \operatorname{Var}(S_j) + \operatorname{Cov}(S_j, S_k - S_j) = j , $$
因为 $S_k - S_j$ 与 $S_j$ 独立。所以 $\operatorname{Cov}(S_j, S_k) = \min(j, k)$ 成立；当 $ns$ 和 $nt$ 为整数时，$\operatorname{Cov}\big(W_n(s), W_n(t)\big) = \min(s, t)$ 成立。一般情况下是 $\min(\lfloor ns \rfloor, \lfloor nt \rfloor)/n$，它与 $\min(s, t)$ 的差小于 $1/n$。

## 有限维分布的极限

一次$t$时，中心极限定理给出$W_n(t) \Rightarrow N(0, t)$：$S_{\lfloor nt \rfloor} / \sqrt{\lfloor nt \rfloor}$趋近于$N(0, 1)$，且$\sqrt{\lfloor nt \rfloor / n} \to \sqrt{t}$。多次时，我们使用第六章的Cramér-Wold方法。

::: proposition prop:brown-walk-fdd (随机游走的有限维极限)
设 $0 \le t_1 < t_2 < \cdots < t_m$。则
$$ \big(W_n(t_1), \ldots, W_n(t_m)\big) \Rightarrow N(0, \Sigma) , \qquad \Sigma_{ij} = \min(t_i, t_j) . $$
:::

::: proof
设$t_0 = 0$，且设$D_n = (D_{n,1}, \ldots, D_{n,m})$满足$D_{n,i} = W_n(t_i) - W_n(t_{i-1})$。增量$D_{n,i}$是$m_i = \lfloor nt_i \rfloor - \lfloor nt_{i-1} \rfloor$步之和，除以$\sqrt{n}$，而$m$个步骤块互不相交。因此$D_{n,i}$相互独立，且对$u \in \mathbb{R}^m$，
$$ \mathbb{E}\big[e^{i \langle u, D_n \rangle}\big] = \prod_{i=1}^{m} \cos\Big(\frac{u_i}{\sqrt{n}}\Big)^{m_i} . $$
如$n \to \infty$、$m_i / n \to t_i - t_{i-1}$和$\log \cos x = -\frac{x^2}{2} + O(x^4)$。所以$m_i \log \cos(u_i / \sqrt{n}) \to -\frac12 u_i^2 (t_i - t_{i-1})$，且乘积趋于$\exp\big(-\frac12 \sum_i u_i^2 (t_i - t_{i-1})\big)$。这是向量$D$的特征函数，其坐标$D_i \sim N(0, t_i - t_{i-1})$相互独立。由Cramér-Wold定理的第3部分（@thm:chf-cramer-wold），得$D_n \Rightarrow D$。

向量$\big(W_n(t_i)\big)_i$等于$A D_n$，其中$A$是所有元素都为1的下三角矩阵。映射$x \mapsto Ax$是连续的，因此由映射定理（@thm:wconv-mapping）可得$A D_n \Rightarrow AD$。由@prop:lind-gaussian-linear的第2部分，得$AD \sim N(0, A \Lambda A^{\mathsf T})$，其中$\Lambda = \operatorname{diag}(t_i - t_{i-1})$，且
$$ (A \Lambda A^{\mathsf T})_{ij} = \sum_{k \le \min(i, j)} (t_k - t_{k-1}) = \min(t_i, t_j) . $$
:::

该证明只通过$\log \cos x \approx -x^2/2$用到步长的均值$0$和方差$1$。若改用第6章的中心极限定理代替这一计算，则对均值$0$、方差$1$的任意步长，同样的极限仍成立。这个极限不再依赖步长的分布。这种普遍性正是这个极限对象之所以重要的原因之一。

## 巴舍利埃与爱因斯坦

这个极限有两次独立的发现。1900年，巴舍利埃把巴黎交易所的债券价格建模为公平博弈的极限。他发现增量服从正态分布，方差与$t$成正比，并得到价格在时间$t$之前达到$a$的概率公式$2\,\mathbb{P}(X_t \ge a)$@bachelier1900。1905年，爱因斯坦用分子碰撞解释了1827年布朗观察到的水中花粉颗粒的运动。他推导出颗粒密度的热方程，由此得出时间$t$时的位移服从正态分布，方差为$2Dt$@einstein1905。1908年，佩兰测得$D$，并由此算出了阿伏伽德罗数。两人研究的都只是有限多个时刻上的分布规律。直到1923年维纳才提出了随机连续路径的模型。

@prop:brown-walk-fdd只确定了有限多时刻上的分布。它没有说明整条路径的情况。开头的表格问的是$\max_{t \le 1} W_n(t)$，它取决于所有时刻。在@sec:brown-paths和@sec:brown-martingales中，我们将回到最大值。

::: check chk:brown-scaling-walks
1. 求$\operatorname{Cov}\big(W_n(0.25), W_n(0.75)\big)$，分别取$n = 100$和$n = 10$。
2. 为什么$\big(W_n(\frac12), W_n(1) - W_n(\frac12)\big)$趋向于一对独立的$N(0, \frac12)$变量？
3. 设步长$\xi_k$服从分布$N(0, 1)$。（$\big(W_n(t_1), \ldots, W_n(t_m)\big)$的）分布对每个$n$都是精确的高斯分布吗？其协方差恰好是$\min(t_i, t_j)$吗？
:::
