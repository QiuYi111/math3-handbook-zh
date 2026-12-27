---
title: 紧空间
---

## 分区上的平均值

设$\mathcal{P}$是把$[0, 1]$划分成博雷尔集$S_1, \dots, S_k$的有限划分，并设$W$是一个图元。设$W_{\mathcal{P}}$是这样的函数：它在$S_i \times S_j$上的取值是$W$在该集合上的平均值，若$\lvert S_i \rvert \lvert S_j \rvert = 0$则取0。它也是一个图元。它正是$W$关于把正方形划分为集合$S_i \times S_j$（@prop:cexp-partition）的条件期望。@fig:glim-martingale给出了区间划分时的情形。

::: figure fig:glim-martingale {fig=d7-glim-martingale width=1}
图元$W(x, y) = \min(x, y) / \max(x, y)$在边长为$\frac{1}{2}$、$\frac{1}{4}$和$\frac{1}{8}$的正方形上的平均值，以及$W$本身。一个正方形的灰度是其四个象限在下一张图中的灰度的平均值。因此这些图构成一个鞅。
:::

第4章的弱正则性引理对图元也有同样的形式，证明相同。@exr:glim-weak就要求用到这一点。

::: lemma lem:glim-weak (图元的弱正则性引理)
设$W$是一个图元，$0 < \varepsilon \le 1$，并设$\mathcal{P}_0$是把$[0, 1]$划分成$m_0$个博雷尔集的划分。则$\mathcal{P}_0$有一个细化$\mathcal{P}$，它至多有$m_0 \, 4^{1/\varepsilon^2}$部分，且满足$\lVert W - W_{\mathcal{P}} \rVert_\square \le \varepsilon$。
:::

部分的数量不依赖于$W$。这就是图元序列有极限的原因：在误差$\varepsilon$以内，每个成员都可由有界个实数描述，而有界的实数序列有收敛子列。

## 定理

::: theorem thm:glim-compactness (兰兰与塞吉德)
每个图元序列$W_1, W_2, \dots$都有一个子序列$(W_{n_j})$和一个图元$U$，使得$\delta_\square(W_{n_j}, U) \to 0$。
:::

所以，等价图元的类所成的度量空间是紧的。

::: proof
思路：用嵌套划分上的平均值逼近每个$W_n$，在第$k$步的误差是$\frac{1}{k}$。重排$[0, 1]$，使各部分变成区间。选一个子序列，使得对每个$k$，平均值都收敛。这些平均值的极限构成一个鞅，其极限是$U$。

*第一步：嵌套划分。* 存在一些不依赖于 $n$ 的整数 $1 = m_0 \le m_1 \le m_2 \le \dots$，对于每一个 $n$，将 $[0, 1]$ 划分为 $\mathcal{P}_{n,0}, \mathcal{P}_{n,1}, \dots$。划分 $\mathcal{P}_{n,0}$ 只有一个部分。对于 $k \ge 1$，划分 $\mathcal{P}_{n,k}$ 细化了 $\mathcal{P}_{n,k-1}$，有 $m_k$ 个部分，并满足
$$ \lVert W_n - (W_n)_{\mathcal{P}_{n,k}} \rVert_\square \le \frac{1}{k} \qquad (k \ge 1) . $$ {#eq:glim-nested}
这由@lem:glim-weak和$\varepsilon = \frac{1}{k}$推出。我们允许空部分，并添加空部分，使$\mathcal{P}_{n,k-1}$的每一部分都分成同样多的$r_k$个部分，且$m_k = r_k m_{k-1}$。我们用$1, \dots, m_k$给$\mathcal{P}_{n,k}$的部分编号：前$r_k$个部分位于$\mathcal{P}_{n,k-1}$的第1部分，接下来的$r_k$个位于第2部分，依此类推。

*第二步：区间。* 固定$n$，并按此编号对$\mathcal{P}_{n,n}$用@lem:glim-rearrange的第3部分。每个$\mathcal{P}_{n,k}$中满足$k \le n$的部分都是$\mathcal{P}_{n,n}$的若干连续部分的并。因此，对$[0, 1]$作一次重排，就能把所有满足$k \le n$的$\mathcal{P}_{n,k}$按编号顺序变成区间，至多相差零测集。这次重排不改变$W_n$所属的类，也不改变@eq:glim-nested。所以从现在起，我们可以假设对所有$k \le n$，$\mathcal{P}_{n,k}$都由按此顺序排列的区间组成。我们取这些区间为半开区间$[a, b)$，并去掉点1。

*第三步：子列。* 对$k \le n$，阶梯函数$W_{n,k} = (W_n)_{\mathcal{P}_{n,k}}$由$m_k - 1$个区间端点和$m_k^2$个值给出，它们都在$[0, 1]$中。对$k = 1$，有一个子列使这些数收敛。从中取对$k = 2$的子列，依此类推。对角子列对每个$k$都收敛。为少用一个下标，我们仍称它为$W_1, W_2, \dots$。对每个$k$，这些数的极限定义了一个划分$\mathcal{Q}_k$，把$[0, 1)$分成$m_k$个区间（有些可能为空），并定义一个阶梯函数$U_k$。因为对所有$n$，$\mathcal{P}_{n,k}$都以相同编号细化$\mathcal{P}_{n,k-1}$，所以$\mathcal{Q}_k$也细化$\mathcal{Q}_{k-1}$。如果$(x, y)$不在$\mathcal{Q}_k$的某个块的边界上，那么当$n \to \infty$时，$W_{n,k}(x, y) \to U_k(x, y)$。由@cor:mct-bounded
$$ \lVert W_{n,k} - U_k \rVert_1 \to 0 \qquad (n \to \infty) \quad \text{for each } k . $$ {#eq:glim-step-limit}

*第4步：一个鞅。* 设$R$是$\mathcal{Q}_k$的一个块，且具有正面积，设$R_n$是$\mathcal{P}_{n,k}$中具有相同编号的块。对于$n > k$，函数$W_{n,k}$和$W_{n,k+1}$是$W_n$在这些块上的平均值，而$R_n$是两个类型块的并集。因此有$\int_{R_n} W_{n,k+1} = \int_{R_n} W_n = \int_{R_n} W_{n,k}$。$R_n \mathbin{\triangle} R$的面积趋于0，结合@eq:glim-step-limit可得$\int_R U_{k+1} = \int_R U_k$。在$R$上，函数$U_k$是常数。由@prop:cexp-partition可知，序列$U_1, U_2, \dots$是关于平方上的勒贝格测度的鞅，对应于$\mathcal{Q}_1, \mathcal{Q}_2, \dots$中所有正面积块所生成的有限σ-代数。（我们忽略每一步中的有限个零测块。）其取值属于$[0, 1]$。由@prop:mconv-lp及$p = 2$可知，存在一个函数$U$，满足$U_k \to U$几乎处处成立且属于$L^2$，因而也属于$L^1$。函数$U_k$是对称的，且取值在$[0, 1]$中，因此在零测集上作改变后，$U$是一个图核。

*第5步：距离。* 对于 $k \le n$
$$ \delta_\square(W_n, U) \le \lVert W_n - W_{n,k} \rVert_\square + \lVert W_{n,k} - U_k \rVert_1 + \lVert U_k - U \rVert_1 . $$
第一项至多为$\frac{1}{k}$。当$n \to \infty$时，第二项趋于0。所以对每个$k$，$\limsup_n \delta_\square(W_n, U) \le \frac{1}{k} + \lVert U_k - U \rVert_1$，而当$k \to \infty$时，右边趋于0。
:::

证明像一台有两个部件的机器。弱引理对每个$k$给出有限个数，鞅把不同$k$的极限合在一起。关于部分个数的界并没有用到细节。它只需对所有$n$都相同。

同样的陈述对$L^1$范数而言是错误的，即使进行了重排（@exr:glim-not-l1-compact）。如果省略重排，该陈述也仍然不成立：见下面第二个问题。

::: check chk:glim-compactness
1. 设$W(x, y) = xy$，$\mathcal{P}$由$[0, 1]$的两个半区组成。求$W_{\mathcal{P}}$，并验证$W$与$W_{\mathcal{P}}$的边密度相同。
2. 若$x$和$y$的第$n$位二进制数字相同，设$W_n(x, y) = 1$，否则取0。求$\delta_\square(W_n, W_1)$，并证明当$n \ne m$时，$\lVert W_n - W_m \rVert_\square \ge \frac{1}{16}$。
3. 证明在哪里用到了图极限取值于有界区间？
:::
